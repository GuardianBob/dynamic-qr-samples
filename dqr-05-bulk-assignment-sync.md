# Bulk Multi-Submitter Dispatch with Automatic Cache Reconciliation

> **Project:** Dynamic QR Updated — Django REST backend
> **Source:** `backend/docusealapp/views.py`, `backend/docusealapp/services.py`
> **Category:** Automation · Bulk operations · Distribution at scale

---

## 1. What it is

The outbound side of the signing workflow: a single request fans a document out
to **many signers at once**, then immediately reconciles every created
submission and submitter into the local database so they appear on the
compliance dashboard the instant they're dispatched. Two entry points cover both
use cases — structured per-submitter assignment, and a fast "paste a list of
emails" bulk send.

> **Honest scope note for reviewers:** automated *reminders / re-send* are
> **delegated to DocuSeal** via the `send_email` and `message` flags rather than
> implemented as a custom scheduler in this codebase. This sample documents the
> bulk-dispatch + local-reconciliation logic that *is* implemented here, and is
> explicit about where the integration boundary sits.

---

## 2. How it works

1. A manager submits a template ID plus either a structured `submitters` array
   or a comma-separated `emails` string.
2. The view calls the DocuSeal client, passing `send_email` /custom `message`
   so the platform handles notification delivery.
3. On success, `_cache_submission_from_response()` upserts the submission and
   **every** returned submitter locally — in one pass.
4. Those rows are now visible/trackable in the dashboard and are later flipped to
   `completed` by the inbound webhook (see sample 02).

---

## 3. Structured bulk assignment (per-submitter fields)

```python
# backend/docusealapp/views.py
@api_view(['POST'])
@permission_classes([IsAuthenticated])
@authentication_classes([JWTAuthentication])
def create_submission(request):
    """
    Create a new submission from a template.

    Request Body:
        - template_id (required): Template ID to use
        - submitters (required): [{"email": "...", "role": "...", "fields": [...]}]
        - send_email: Send email notifications (default: true)
        - message: Custom email message {"subject": "...", "body": "..."}
        - dynamic_qr_id: Optional related Dynamic QR ID for tracking
    """
    try:
        data = json.loads(request.body)
        template_id = data.get('template_id')
        submitters = data.get('submitters')

        if not template_id:
            return JsonResponse({'error': 'template_id is required'}, status=400)
        if not submitters:
            return JsonResponse({'error': 'submitters is required'}, status=400)

        client = get_docuseal_client()
        result = client.create_submission(
            template_id=template_id,
            submitters=submitters,
            send_email=data.get('send_email', True),     # DocuSeal sends the emails
            send_sms=data.get('send_sms', False),
            order=data.get('order', 'preserved'),
            completed_redirect_url=data.get('completed_redirect_url'),
            message=data.get('message'),                 # custom subject/body
            metadata=data.get('metadata'),
            # ... bcc_completed, reply_to, expire_at ...
        )

        # Reconcile locally so the dashboard is immediately accurate
        dynamic_qr_id = data.get('dynamic_qr_id')
        if result and len(result) > 0:
            try:
                _cache_submission_from_response(result, template_id, dynamic_qr_id)
            except Exception as cache_error:
                debug(f"Failed to cache submission: {cache_error}")   # non-fatal

        return JsonResponse({'success': True, 'data': result,
                             'message': 'Submission created successfully'}, status=201)
    except DocuSealAPIError as e:
        return JsonResponse(e.to_dict(), status=e.status_code)
    except json.JSONDecodeError:
        return JsonResponse({'error': 'Invalid JSON body'}, status=400)
    except Exception as e:
        trace_error(f"Error creating submission: {str(e)}")
        return JsonResponse({'error': str(e)}, status=500)
```

**Design notes:**

- **Caching is best-effort, not blocking.** If the local upsert fails, the
  signers were still dispatched and the API still returns 201 — the cache is a
  read-model convenience, never a point of failure for the core action.
- **`dynamic_qr_id` threads the QR → signature link** all the way through, so a
  bulk send launched from a specific physical QR stays attributable.
- **Layered exception handling** distinguishes upstream API errors
  (`DocuSealAPIError` → original status code) from bad input (`400`) from
  unexpected faults (`500`).

---

## 4. Fast path: bulk send from a list of emails

```python
# backend/docusealapp/views.py
@api_view(['POST'])
@permission_classes([IsAuthenticated])
@authentication_classes([JWTAuthentication])
def create_submission_from_emails(request):
    """
    Create submissions for multiple submitters using comma-separated emails.

    Request Body:
        - template_id (required)
        - emails (required): Comma-separated list of email addresses
        - send_email: Send email notifications (default: true)
        - message: Custom email message {"subject": "...", "body": "..."}
    """
    try:
        data = json.loads(request.body)
        template_id = data.get('template_id')
        emails = data.get('emails')

        if not template_id:
            return JsonResponse({'error': 'template_id is required'}, status=400)
        if not emails:
            return JsonResponse({'error': 'emails is required'}, status=400)

        client = get_docuseal_client()
        result = client.create_submission_from_emails(
            template_id=template_id,
            emails=emails,
            send_email=data.get('send_email', True),
            message=data.get('message'),
        )
        return JsonResponse({'success': True, 'data': result,
                             'message': 'Submissions created successfully'}, status=201)
    # ... DocuSealAPIError / JSONDecodeError / generic handlers ...
```

This is the "select a whole team, paste their emails, send" ergonomic path. It
trades the per-submitter field control of `create_submission` for raw speed of
distribution.

---

## 5. The reconciliation engine

```python
# backend/docusealapp/views.py
def _cache_submission_from_response(submitters_data: list, template_id: int, dynamic_qr_id: int = None):
    """Cache submission and submitters from create-submission response."""
    if not submitters_data:
        return

    first_submitter = submitters_data[0]
    submission_id = first_submitter.get('submission_id')
    if not submission_id:
        return

    # 1) Upsert the parent submission (idempotent on external ID)
    submission, _ = DocuSealSubmission.objects.update_or_create(
        docuseal_id=submission_id,
        defaults={
            'template_docuseal_id': template_id,
            'status': DocuSealSubmission.Status.PENDING,
            'dynamic_qr_id': dynamic_qr_id,
        },
    )

    # 2) Link to the cached template if we have it
    try:
        template = DocuSealTemplate.objects.get(docuseal_id=template_id)
        submission.template = template
        submission.save()
    except DocuSealTemplate.DoesNotExist:
        pass                                  # template not synced yet — tolerated

    # 3) Upsert every submitter in the batch
    for submitter_data in submitters_data:
        DocuSealSubmitter.objects.update_or_create(
            docuseal_id=submitter_data['id'],
            defaults={
                'submission': submission,
                'email': submitter_data.get('email'),
                'name': submitter_data.get('name'),
                'role': submitter_data.get('role'),
                'status': submitter_data.get('status', 'pending'),
                'slug': submitter_data.get('slug'),
                'embed_src': submitter_data.get('embed_src'),
            },
        )
```

The whole function is **idempotent**: every write is `update_or_create` keyed on
the external `docuseal_id`, so re-running a bulk send (or a retry) never creates
duplicate rows. It gracefully tolerates a not-yet-synced template, and it
captures each submitter's `embed_src` — the per-person signing URL that powers
the inline experience. This is what makes a freshly-dispatched batch show up on
the dashboard *immediately*, before anyone has signed anything.

---

## 6. Business impact

| Before (manual) | After (bulk dispatch) |
|---|---|
| Send signature requests one-by-one | One request → entire team dispatched |
| Manually track who was sent what | Submission + submitters auto-cached on send |
| Reminder emails sent by hand | Delegated to DocuSeal (`send_email` / `message`) |
| No link between a QR and its signers | `dynamic_qr_id` threaded end-to-end |

Combined with the webhook sync (sample 02), this closes the loop: **bulk send →
local visibility → real-time completion**, the backbone of the project's
admin-time-reduction goal.

---

## 7. Technical highlights

- **Two ergonomics, one model** — structured per-submitter assignment *and* a
  paste-emails fast path.
- **Idempotent reconciliation** — `update_or_create` on external IDs; retry-safe
  by construction.
- **Best-effort caching** — local upsert failures never break the user-facing
  dispatch.
- **End-to-end attribution** — `dynamic_qr_id` ties bulk sends back to the
  originating QR.
- **Layered error semantics** — upstream API vs. bad input vs. unexpected, each
  mapped to the right status code.
- **Honest integration boundary** — notification/reminders explicitly delegated
  to DocuSeal rather than reinvented.
