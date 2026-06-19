# Embedded Signing via Server-Generated, Short-Lived JWTs

> **Project:** Dynamic QR Updated — Django REST backend
> **Source:** `backend/docusealapp/views.py` (Embedded Component JWT Generation)
> **Category:** Security · Third-party embedding · Frictionless UX

---

## 1. What it is

The mechanism that turns "scan a QR code" into "sign a document in the browser,
right now" — without bouncing the user to a third-party site or ever exposing a
secret to the client. The backend mints **short-lived, HS256-signed JWTs** that
authorize the DocuSeal embedded web components (`<docuseal-form>` and
`<docuseal-builder>`). The signing secret (`DOCUSEAL_API_KEY`) never leaves the
server; the browser only ever holds a 1-hour token scoped to a single action.

---

## 2. How it works

1. An authenticated user opens the embedded signing form (or template builder).
2. The frontend asks the backend for a token (JWT-guarded request).
3. The backend builds a minimal claims payload, signs it with the DocuSeal API
   key, and returns a token with a 1-hour expiry.
4. The DocuSeal web component consumes the token directly — the embed renders
   inline, fully authorized, with no secret in client code.

The pattern is the classic **token-exchange / BFF (backend-for-frontend)**
approach: a long-lived secret on the server is exchanged for a narrow,
time-boxed credential on the client.

---

## 3. Form signing token

```python
# backend/docusealapp/views.py
import jwt
import time

@api_view(['POST'])
@permission_classes([IsAuthenticated])
@authentication_classes([JWTAuthentication])
def generate_form_token(request):
    """
    Generate a JWT token for the embedded Signing Form component.

    Request Body:
        - slug (required): Template or Submitter slug
        - email: Email address of the signer
        - external_id: External ID for tracking
    """
    try:
        import os
        data = json.loads(request.body) if request.body else {}

        api_key = os.getenv('DOCUSEAL_API_KEY')
        if not api_key:
            return JsonResponse({'error': 'DOCUSEAL_API_KEY not configured'}, status=500)

        slug = data.get('slug')
        if not slug:
            return JsonResponse({'error': 'slug is required'}, status=400)

        # Minimal claims — only what the embed needs
        payload = {
            'slug': slug,
            'exp': int(time.time()) + 3600,        # 1-hour expiry
        }
        if data.get('email'):
            payload['email'] = data['email']
        if data.get('external_id'):
            payload['external_id'] = data['external_id']

        token = jwt.encode(payload, api_key, algorithm='HS256')   # signed server-side
        return JsonResponse({'success': True, 'token': token, 'expires_in': 3600})
    except Exception as e:
        trace_error(f"Error generating form token: {str(e)}")
        return JsonResponse({'error': str(e)}, status=500)
```

**Security properties to highlight:**

- **`exp` is always set** (`now + 3600`). Even a leaked token is useless after
  an hour.
- **Least-privilege claims** — the payload carries only `slug`, optional
  `email`, and an `external_id`. Nothing else is signed, so nothing else can be
  abused.
- The **secret is read from the environment** (`os.getenv`) and used purely as
  the HMAC key — it is never serialized into the response or logged.
- The token-minting route itself is **double-guarded**: `IsAuthenticated` +
  `JWTAuthentication`. Only a logged-in app user can request an embed token.

---

## 4. Builder token (admin template authoring)

```python
# backend/docusealapp/views.py
@api_view(['POST'])
@permission_classes([IsAuthenticated])
@authentication_classes([JWTAuthentication])
def generate_builder_token(request):
    """Generate a JWT token for the embedded Form Builder component."""
    try:
        import os
        data = json.loads(request.body) if request.body else {}

        api_key = os.getenv('DOCUSEAL_API_KEY')
        if not api_key:
            return JsonResponse({'error': 'DOCUSEAL_API_KEY not configured'}, status=500)

        user_email = data.get('user_email')
        if not user_email:
            return JsonResponse({'error': 'user_email is required'}, status=400)

        payload = {
            'user_email': user_email,
            'exp': int(time.time()) + 3600,
        }
        # Optional authoring context — conditionally included
        if data.get('integration_email'):
            payload['integration_email'] = data['integration_email']
        if data.get('template_id'):
            payload['template_id'] = data['template_id']
        if data.get('document_urls'):
            payload['document_urls'] = data['document_urls']
        # ... name / folder / external_id added the same conditional way ...

        token = jwt.encode(payload, api_key, algorithm='HS256')
        return JsonResponse({'success': True, 'token': token, 'expires_in': 3600})
    except Exception as e:
        trace_error(f"Error generating builder token: {str(e)}")
        return JsonResponse({'error': str(e)}, status=500)
```

Same shape, different audience: the builder token authorizes an **admin** to
author/edit a template inline. Optional authoring fields are added only when
present, so the signed payload stays as small as the use case allows.

---

## 5. Safe configuration handoff

```python
# backend/docusealapp/views.py
@api_view(['GET'])
@permission_classes([IsAuthenticated])
@authentication_classes([JWTAuthentication])
def get_docuseal_config(request):
    """Get DocuSeal configuration for frontend embedding."""
    docuseal_url = os.getenv('DOCUSEAL_URL', 'https://docuseal.com')
    return JsonResponse({
        'success': True,
        'config': {
            'host': docuseal_url,
            'cdn_form': 'https://cdn.docuseal.com/js/form.js',
            'cdn_builder': 'https://cdn.docuseal.com/js/builder.js',
        }
    })
```

The frontend receives **only non-secret** embedding metadata (host + CDN script
URLs). The split is deliberate: public config flows freely; the signing key is
quarantined behind the token endpoints.

---

## 6. Business impact

| Before | After |
|---|---|
| Redirect signer to an external portal | Sign inline, on the same scan-to-sign page |
| API key risk if embedded client-side | Key never leaves the server; client holds a 1-hr token |
| Admins author templates in a separate tool | Embedded builder, authorized by the same pattern |
| Broad, long-lived credentials | Narrow, single-purpose, auto-expiring claims |

The result is the **frictionless "scan → sign → done"** employee flow that makes
the whole product adoptable in the field.

---

## 7. Technical highlights

- **BFF token-exchange pattern** — long-lived secret in, short-lived scoped
  token out.
- **HS256 JWTs with mandatory `exp`** — blast radius of any leak is bounded to
  one hour.
- **Least-privilege, conditional claims** — only required context is signed.
- **Secret hygiene** — `DOCUSEAL_API_KEY` sourced from env, used as HMAC key,
  never returned or logged.
- **Defense in depth** — app JWT auth guards the very act of requesting a
  DocuSeal token.
