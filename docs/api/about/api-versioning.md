---
title: Versioning
description: How Hookline versions the API, how to pin a version, and what to do when a version reaches end of life.
sidebar_position: 4
displayed_sidebar: apiSidebar
depends_on:
  - src/config.js
  - src/app.js
---

# Versioning

The path carries the major version, such as `/v2/events`. The `Hookline-Version` header carries a dated version that controls smaller changes.

## Pinning

```text
Hookline-Version: 2026-04-01
```

Every account has a default version. Set the header on each request to pin a version, or let the account default apply when you omit it.

## What a version changes

A new dated version ships when a change alters behavior your code can observe. That covers new required fields, changed defaults, and renamed response properties.

These changes never need a version.

- Adding an optional request field.
- Adding a response field.
- Adding an event type.
- Fixing a bug that returned the wrong status code.

## V1 to the current version

| Area | v1 | Current |
| --- | --- | --- |
| Envelope | `{ event, payload }` | `{ id, type, created, data }` |
| Signature header | `X-Hookline-Signature` | `Hookline-Signature` |
| Timestamp | Not included | Included as `t` in the header |
| Endpoints | `/v1/hooks` | `/v2/endpoints` |
| Retry limit | 24 hours, 4 attempts | 24 hours, 6 attempts |
| Event names | `invoice_paid` | `invoice.paid` |

A v1 hook and a current endpoint are separate objects with separate secrets, so both can exist side by side until you remove the old one. [Migrate from v1](../../guides/migrate-from-v1.md) covers the order of work.

## Deprecation

Hookline supports the current version and the previous version. When a new dated version ships, the oldest version leaves the supported list. A request that pins a version outside the list returns `400 invalid_version`.

```json
{
  "error": {
    "code": "invalid_version",
    "message": "Version 2026-02-10 is not supported.",
    "request_id": "req_5b1c"
  }
}
```

## Checking your version

Call `GET /v2/account` and read `api_version`. If it differs from the version your code expects, set the header explicitly before you change anything else. See [Retrieve the account](../account/retrieve.md).

## Related

- [Changelog](../../changelog.md)
- [Migrate from v1](../../guides/migrate-from-v1.md)
- [Errors and status codes](./api-errors.md)
