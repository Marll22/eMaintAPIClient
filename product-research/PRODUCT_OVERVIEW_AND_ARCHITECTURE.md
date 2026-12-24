# eMaint CMMS (Fluke Reliability) — Product Overview & Architecture

**Target @Marll22 Repository:** `Marll22/eMaintAPIClient`
**Category:** Configurable Enterprise CMMS / Reliability Platform (Fluke Reliability)
**Primary Industries:** Manufacturing, Life Sciences / Pharma (21 CFR Part 11), Healthcare, Energy, Fleet, Facilities

## 1. Core Architecture & Data Model
eMaint (available in X4 and X5 generations, backed by Fluke Reliability) is renowned for extreme database/form configurability—customers can customize tables, fields, forms, workflows, and validation rules without writing code—combined with deep Fluke condition-monitoring/vibration sensor integration.

### Primary Entities (verified from `api.x4.emaint.com`)
- **Work Orders & Work Order Requests:** Configurable work order tables, status transitions, labor/craft assignments, failure codes, and requester portals.
- **Assets & Equipment:** Hierarchical asset/equipment records, interactive floor plans/CAD mapping, meter/condition readings, and Fluke IIoT vibration/thermal sensor feeds.
- **Inventory & Purchase Orders:** Parts/inventory management, storerooms, reorder thresholds, purchase requisitions, and POs.
- **Generic Table Access (`/GetAnyData` & General Operations):** Because eMaint instances have heavily customized schemas, its API exposes generic single-record and multi-record CRUD operations plus `/GetAnyData` with **related-table joins**.
- **Compliance & Audit:** Electronic signatures, audit trails, and FDA 21 CFR Part 11 validation packages for life sciences/healthcare.

## 2. Standout Differentiators for Nuvolo Bot to Study
1. **Schema-Agnostic Generic API (`/GetAnyData` with Joins):** Supporting both domain-specific endpoints (Work Orders, Inventory, POs) and generic table/join queries cleanly accommodates heavily customized customer tables.
2. **Fluke Condition-Based Maintenance (CBM) Ecosystem:** Direct integration from Fluke vibration/thermal/ultrasonic sensors into predictive work order triggers.
3. **JWT Paired with `Xt-UserAgent` Header:** 7-day JWT tokens bound to the requesting client's user-agent string.

## Verified Sources
- https://api.x4.emaint.com/
- https://www.emaint.com/emaint-api-integration
- https://www.emaint.com/emaint-integrations-your-cmms-connected/