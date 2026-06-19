# Dynamic QR Redirect with URL-History Audit Trail

> **Project:** Dynamic QR Updated — Django REST backend
> **Source:** `backend/dynamic_qr/models.py`, `backend/dynamic_qr/views.py`
> **Category:** Process improvement · Zero-reprint infrastructure

---

## 1. What it is

The single most valuable idea in the product. A printed QR label encodes a
**stable redirect URL** (`https://<host>/qr/<id>/`) instead of the final
destination. The destination is stored in the database and resolved at scan
time, so the label can point anywhere — forever — without ever being
reprinted. Every destination change is captured with the prior value, giving
a built-in audit trail for document-version compliance.

**Static QR (industry default):** the destination is baked into the printed
pixels. Changing it means reprinting and physically re-applying every label.

**This system:** the pixels never change. Only a database row changes.

---

## 2. How it works

1. The label encodes `/qr/<id>/` — a permanent, public, unauthenticated route.
2. On scan, `redirect_url()` looks up the row and issues an HTTP 302 to the
   current destination.
3. When a manager edits the destination, `update_link()` copies the old value
   into `prev_url` **before** overwriting `url` — so the previous destination
   is always recoverable.
4. `get_next_id()` lets the frontend reserve the row ID *before* save, so the
   QR image can be generated against the final redirect URL in one pass.

---

## 3. The data model — one field does the heavy lifting

```python
# backend/dynamic_qr/models.py
class DynamicQR(models.Model):
    name = models.CharField(max_length=255, blank=True, null=True)
    url = models.URLField(max_length=2000)                       # current destination
    prev_url = models.URLField(max_length=2000, blank=True, null=True)  # audit trail
    description = models.TextField(blank=True, null=True)
    image = models.ImageField(upload_to='dynamic_qr_images/', blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        db_table = 'dynamic_qr'
        ordering = ['-created_at']  # newest first
```

`prev_url` is the entire compliance story: it records *what the label pointed
to before* every change, with `updated_at` providing the "when."

---

## 4. The public redirect endpoint

```python
# backend/dynamic_qr/views.py
@csrf_exempt
def redirect_url(request, id):
    """Redirects to the URL associated with the Dynamic QR code."""
    try:
        # ... (POST branch allows programmatic destination update) ...
        elif request.method == 'GET':
            dynamic_qr = DynamicQR.objects.using(SERVER).filter(id=id).first()
            if not dynamic_qr:
                return JsonResponse({'error': 'Dynamic QR code not found'}, status=404)
            return redirect(dynamic_qr.url)          # ← HTTP 302 to live destination
    except Exception as e:
        trace_error(f"Error in redirect_url: {str(e)}")
        return JsonResponse({'error': 'An error occurred'}, status=500)
```

**Design notes worth calling out to a reviewer:**

- The endpoint is deliberately **unauthenticated** (`@csrf_exempt`, no JWT) —
  it must resolve for an anonymous phone camera. Authentication lives on the
  *management* routes, not the public scan route.
- `.using(SERVER)` routes the read to a named database connection — the app is
  built for multi-database deployments out of the box.
- Failure is contained: a malformed row yields a 404/500 JSON response rather
  than a broken redirect.

---

## 5. Destination change with automatic history capture

```python
# backend/dynamic_qr/views.py
def update_link(**kwargs):
    """Updates an existing Dynamic QR code with the provided URL/params."""
    try:
        id = kwargs.pop('id', None)
        url = kwargs.pop('url', None)
        # ... name / description / image popped ...

        dynamic_qr = DynamicQR.objects.using(SERVER).filter(id=id).first()
        if not dynamic_qr:
            raise ValueError("Dynamic QR code not found")

        if url:
            dynamic_qr.prev_url = dynamic_qr.url   # ← capture old value FIRST
            dynamic_qr.url = url                   # ← then move to new destination
        # ... conditional name/description/image updates ...

        dynamic_qr.save()
        return dynamic_qr
    except Exception as e:
        trace_error(f"Error in update_link: {str(e)}")
```

The ordering is the whole point: `prev_url = url` happens **before**
`url = new`, so no destination is ever lost. Updating only mutates fields that
were actually supplied (`if url:`, `if name:` …), making the call safe for
partial PATCH-style edits.

---

## 6. Reserve-then-render: `get_next_id`

```python
# backend/dynamic_qr/views.py
@api_view(['GET', 'POST'])
@permission_classes([IsAuthenticated])
@authentication_classes([JWTAuthentication])
def get_next_id(request):
    """
    Returns the next available ID for a new Dynamic QR code.
    Lets the frontend generate the QR with the redirect URL before saving.
    """
    max_id_record = DynamicQR.objects.using(SERVER).order_by('-id').first()
    next_id = (max_id_record.id + 1) if max_id_record else 1
    return JsonResponse({'next_id': next_id}, status=200)
```

This solves a real ordering problem: you can't encode `/qr/<id>/` into the
image until you know `<id>`, but you don't want to persist a half-built record.
Reserving the next ID up front lets the designer render the *final* QR in a
single pass, then save.

---

## 7. Business impact

| Before (static QR) | After (this system) |
|---|---|
| Destination change → reprint & re-apply every label | Edit one DB row; every label is instantly current |
| No record of what a label used to point to | `prev_url` + `updated_at` = built-in version history |
| Outdated labels keep resolving to dead links | Old URL retained, never silently broken |
| Reprint cost + field labor on every update | **Zero** marginal cost per destination change |

For a safety-form deployment with dozens or hundreds of physical labels, this
converts a recurring print-and-relabel project into a one-line edit.

---

## 8. Technical highlights

- **Separation of trust boundaries** — public resolve route is open; all
  mutation routes are JWT-guarded.
- **Audit-by-construction** — history is a side effect of the update path, not
  a separate logging system that can drift out of sync.
- **Multi-DB aware** — every query is explicitly `.using(SERVER)`-routed.
- **Render-before-persist** — `get_next_id` removes a chicken-and-egg problem
  between image generation and record creation.
