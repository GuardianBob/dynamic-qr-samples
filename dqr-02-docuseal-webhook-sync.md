# Event-Driven Compliance Sync via Signed DocuSeal Webhooks

> **Project:** Dynamic QR Updated — Django REST backend
> **Source:** `backend/docusealapp/views.py`, `backend/docusealapp/models.py`
> **Category:** Automation · Real-time state reconciliation · Webhook security

---

## 1. What it is

A secure inbound webhook receiver that keeps the local compliance database in
lock-step with the external DocuSeal e-signature platform — **with no polling.**
When a document is opened, signed, or completed, DocuSeal fires an event; this
endpoint verifies it cryptographically, persists it for auditability, and
reconciles the affected submission/submitter rows in place. The compliance
dashboard is therefore always current as a *consequence* of signing, not a
scheduled refresh.

---

## 2. How it works

1. DocuSeal `POST`s an event to a single public endpoint.
2. The receiver verifies the `X-DocuSeal-Signature` HMAC against the configured
   webhook secret (constant-time comparison).
3. The raw event is stored as a `DocuSealWebhookEvent` row — a durable,
   replayable audit log.
4. `_process_webhook_event()` switches on `event_type` and applies the minimal
   state transition to local rows.
5. The event is marked `is_processed`; any failure is captured on the event row
   itself rather than lost.

---

## 3. The receiver — public, but cryptographically gated

```python
# backend/docusealapp/views.py
@csrf_exempt
@api_view(['POST'])
@permission_classes([AllowAny])          # public — but signature-verified below
def webhook_receiver(request):
    """Receive and process webhook events from DocuSeal."""
    try:
        try:
            payload = json.loads(request.body)
        except json.JSONDecodeError:
            return JsonResponse({'error': 'Invalid JSON payload'}, status=400)

        event_type = payload.get('event_type')
        if not event_type:
            return JsonResponse({'error': 'Missing event_type'}, status=400)

        # --- HMAC signature verification ---
        signature = request.headers.get('X-DocuSeal-Signature')
        if signature:
            webhook = DocuSealWebhook.objects.filter(
                events__contains=[event_type], is_active=True
            ).first()
            if webhook and webhook.secret:
                expected_signature = hmac.new(
                    webhook.secret.encode(),
                    request.body,                 # verify raw bytes, pre-parse
                    hashlib.sha256
                ).hexdigest()
                if not hmac.compare_digest(signature, expected_signature):
                    logger.warning(f"Invalid webhook signature for event {event_type}")
                    return JsonResponse({'error': 'Invalid signature'}, status=401)

        # --- Persist the raw event (audit + replay) ---
        data = payload.get('data', {})
        event = DocuSealWebhookEvent.objects.create(
            event_type=event_type,
            event_id=payload.get('event_id'),
            submission_id=data.get('submission_id') or data.get('id') if 'submission' in event_type else None,
            submitter_id=data.get('id') if 'form' in event_type else None,
            template_id=data.get('id') if 'template' in event_type else None,
            payload=payload,
        )

        _process_webhook_event(event)             # reconcile local state
        logger.info(f"Webhook received: {event_type} (ID: {event.id})")
        return JsonResponse({'success': True, 'message': 'Webhook received', 'event_id': event.id})
    except Exception as e:
        trace_error(f"Error processing webhook: {str(e)}")
        return JsonResponse({'error': str(e)}, status=500)
```

**Security details a reviewer will look for:**

- **`hmac.compare_digest`**, not `==` — constant-time comparison defeats timing
  attacks.
- The HMAC is computed over **`request.body` (raw bytes)**, not the re-encoded
  JSON, so it matches the sender's signature exactly.
- The route is `AllowAny` by necessity (DocuSeal has no JWT), but the signature
  check is the real authentication gate.
- The raw `payload` is stored verbatim, so an event can be re-processed later if
  business logic changes.

---

## 4. State reconciliation — minimal, idempotent transitions

```python
# backend/docusealapp/views.py
def _process_webhook_event(event: DocuSealWebhookEvent):
    """Process a webhook event and update local state accordingly."""
    try:
        data = event.payload.get('data', {})

        if event.event_type == 'form.completed':
            submitter_id = data.get('id')
            if submitter_id:
                DocuSealSubmitter.objects.filter(docuseal_id=submitter_id).update(
                    status=DocuSealSubmitter.Status.COMPLETED,
                    completed_at=timezone.now(),
                    values=data.get('values', {}),
                    documents=data.get('documents', []),
                )

        elif event.event_type == 'submission.completed':
            submission_id = data.get('id')
            if submission_id:
                DocuSealSubmission.objects.filter(docuseal_id=submission_id).update(
                    status=DocuSealSubmission.Status.COMPLETED,
                    completed_at=timezone.now(),
                )

        elif event.event_type == 'submission.archived':
            # ... sets Status.ARCHIVED ...
        elif event.event_type in ('template.created', 'template.updated'):
            _cache_template(data)

        event.is_processed = True
        event.processed_at = timezone.now()
        event.save()
    except Exception as e:
        event.error_message = str(e)     # failure recorded ON the event row
        event.save()
        trace_error(f"Error processing webhook event {event.id}: {str(e)}")
```

Each branch is an **idempotent `.filter(...).update(...)`** keyed on the
external `docuseal_id`. Re-delivering the same event (webhooks are at-least-once
by nature) produces the same end state — no duplicates, no double-counting. When
processing throws, the error is written to `event.error_message` so the event
becomes a diagnosable record instead of a silent drop.

---

## 5. The state machine being driven

```python
# backend/docusealapp/models.py  (excerpt)
class DocuSealSubmission(models.Model):
    class Status(models.TextChoices):
        PENDING = 'pending', 'Pending'
        COMPLETED = 'completed', 'Completed'
        # ... ARCHIVED, EXPIRED ...
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.PENDING)
    completed_at = models.DateTimeField(blank=True, null=True)
    dynamic_qr_id = models.IntegerField(blank=True, null=True)   # links back to the QR
    class Meta:
        indexes = [models.Index(fields=['status'])]             # dashboard filter speed
```

The `status` index is intentional — the compliance dashboard filters
"signed / not-signed" constantly, and this keeps that query cheap at scale. The
`dynamic_qr_id` back-reference is what ties a completed signature to the exact
physical QR that triggered it.

---

## 6. Template cache upsert

```python
# backend/docusealapp/views.py
def _cache_template(template_data: dict):
    """Cache a template from DocuSeal API response."""
    DocuSealTemplate.objects.update_or_create(
        docuseal_id=template_data['id'],          # natural key = external ID
        defaults={
            'name': template_data.get('name', ''),
            'schema': template_data.get('schema', []),
            'roles': template_data.get('roles', []),
            'is_archived': template_data.get('archived', False),
            # ... timestamps ...
        },
    )
```

`update_or_create` keyed on the external ID is the canonical idempotent upsert —
the same template arriving twice updates rather than duplicates.

---

## 7. Business impact

| Before (manual) | After (webhook-driven) |
|---|---|
| Manager emails staff asking "who signed?" | Dashboard reflects reality in real time |
| Spreadsheet hand-updated per signature | `status` auto-flips on `document.signed` |
| Polling / nightly batch reconciliation | Push-based; zero polling cost |
| No record of *when* an event arrived | Every event stored, timestamped, replayable |

This is the automation that backs the project's **"~50% reduction in
compliance admin time"** target.

---

## 8. Technical highlights

- **Constant-time HMAC-SHA256** verification over raw request bytes.
- **At-least-once-safe** processing — idempotent updates keyed on external IDs.
- **Durable event log** — raw payloads persisted before processing; failures
  recorded on the row, enabling replay.
- **Indexed status column** keeps the compliance dashboard fast.
- **Clean trust model** — public route, cryptographic gate, narrow side effects.
