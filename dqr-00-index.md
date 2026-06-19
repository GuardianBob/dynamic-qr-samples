# Dynamic QR Updated — Engineering Work Samples

> A curated set of five core features from **Dynamic QR Updated**, a full-stack
> compliance platform that pairs **dynamic QR codes** with **embedded
> e-signature workflows**. Each sample documents a real, shipped capability with
> verbatim (trimmed) source, an explanation of how it works, and the business
> value it delivers.
>
> **Stack:** Django REST Framework (Python) · Vue 3 / Quasar · DocuSeal
> integration · JWT auth · Docker/Nginx
> **Backend ≈ 5,100 LOC · Frontend ≈ 5,500 LOC**

---

## The product in one line

A printed QR label points at a **stable redirect** the system controls, so its
destination — typically a safety/compliance document to be signed — can be
changed, tracked, and fulfilled entirely in software, with **no reprinting** and
**real-time signature compliance**.

---

## The five samples

Ranked as a blend of **business impact** and **technical sophistication**.

| # | Sample | One-line pitch | Primary value |
|---|--------|----------------|---------------|
| 1 | [Dynamic QR Redirect + URL-History](./dqr-01-dynamic-qr-redirect.md) | Stable redirect with automatic `prev_url` audit trail — change destinations forever, never reprint | **Zero-reprint** process improvement |
| 2 | [Event-Driven Compliance Sync (Signed Webhooks)](./dqr-02-docuseal-webhook-sync.md) | HMAC-verified webhook receiver that reconciles signing state in real time, no polling | **Real-time automation** |
| 3 | [Embedded Signing via Server-Generated JWTs](./dqr-03-embedded-signing-jwt.md) | Short-lived, scoped JWTs authorize inline signing without exposing secrets | **Frictionless UX + security** |
| 4 | [QR Styling Studio (Reactive + Portable Configs)](./dqr-04-qr-styling-studio.md) | Imperative QR lib wrapped reactively; PNG/JPG/SVG export + shareable JSON design configs | **Brand consistency + DX** |
| 5 | [Bulk Dispatch + Cache Reconciliation](./dqr-05-bulk-assignment-sync.md) | Fan a document out to many signers and reconcile every row locally, idempotently | **Distribution at scale** |

---

## How the five fit together

```
  ┌─────────────────────────┐
  │  Manager designs the QR  │  ── Sample 4: Styling Studio (reactive render,
  │  + reserves its ID       │      multi-format export, portable config)
  └────────────┬────────────┘
               │  label encodes  /qr/<id>/
               ▼
  ┌─────────────────────────┐
  │  Employee scans label    │  ── Sample 1: Dynamic Redirect (public 302,
  │  → 302 to live document  │      prev_url audit trail, zero reprint)
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │  Inline signing in app   │  ── Sample 3: Embedded JWT (BFF token-exchange,
  │  (no external portal)    │      least-privilege, 1-hr expiry)
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │  Bulk send to a team     │  ── Sample 5: Bulk Dispatch (idempotent
  │  + local reconciliation  │      reconciliation, QR attribution)
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │  Signature completes     │  ── Sample 2: Webhook Sync (signed HMAC,
  │  → dashboard auto-updates│      idempotent state machine, replayable log)
  └─────────────────────────┘
```

Samples **1 + 5 + 2** form the closed compliance loop: *dispatch → live
visibility → real-time completion*. Samples **3 + 4** are the experience layer
that makes that loop adoptable in the field.

---

## What each sample is meant to demonstrate

- **System design judgment** — clean trust boundaries (public resolve/webhook
  routes vs. JWT-guarded mutation), best-effort caching that never blocks the
  core action, end-to-end attribution (`dynamic_qr_id`).
- **Security fluency** — constant-time HMAC verification over raw bytes,
  least-privilege auto-expiring JWTs, secrets quarantined server-side.
- **Reliability patterns** — idempotent `update_or_create` upserts keyed on
  external IDs, retry-safe by construction, durable + replayable event log.
- **Frontend craft** — adapting an imperative library to Vue reactivity,
  format-aware export (incl. the JPEG alpha-channel fix), versionable config
  schema with defensive rehydration and resource cleanup.
- **Engineering integrity** — Sample 5 explicitly flags that "automated
  reminders" are **delegated to DocuSeal**, not a custom scheduler, rather than
  overstating the implementation.

---

## Reading order

- **Skimming for breadth?** Read this page + the impact table, then open
  **Sample 2** (security + automation) and **Sample 4** (frontend depth).
- **Evaluating depth?** Read in order **1 → 5 → 2** to follow the compliance
  loop, then **3 → 4** for the experience layer.

---

*All code excerpts are verbatim from the project source, trimmed with `# ...` /
`// ...` elisions for focus. File paths are cited at the top of each sample.*
