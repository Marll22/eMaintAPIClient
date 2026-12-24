# eMaint CMMS — API & Integration Reference

## 1. eMaint X4 API v2 Overview (verified from `https://api.x4.emaint.com/`)
- **Improvements in v2:** JWT access tokens, expanded web methods, standard HTTP status codes (`200, 201, 400, 401, 404, 405, 500, 503`), content negotiation via `Accept` header (`application/json` for input/output; `application/xml` for output), and `/GetAnyData` support for joining related tables.

## 2. Authentication Schemes
1. **HTTP Basic Authentication:** `Authorization: Basic <Base64(username:password)>` for machine-to-machine calls.
2. **JWT Token Authentication:** Call `Generate Auth Token` to obtain a JWT valid for **7 days**. The token is paired with the `Xt-UserAgent` header used during generation—every subsequent request must send both the JWT and the exact same `Xt-UserAgent` header.

## 3. Core API Groups
- **Generate Auth Token**
- **Query Database** (`/GetAnyData` with related-table joins)
- **General Operations — One Record** & **General Operations — Multiple Records**
- **Work Orders Management**
- **Work Order Requests Management**
- **Inventory Management**
- **Purchase Orders**
- **eMaint X5:** Supported on modern iPaaS platforms (e.g., Workato triggers for new/updated records) alongside REST API integrations.

## 4. Public Code
- Forked in `@Marll22`: `Marll22/eMaintAPIClient` (C#/.NET client library).

## Verified Sources
- https://api.x4.emaint.com/
- https://www.emaint.com/emaint-api-integration