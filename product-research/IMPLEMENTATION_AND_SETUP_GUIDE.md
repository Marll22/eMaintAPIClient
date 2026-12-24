# eMaint CMMS — Implementation & Setup Guide

## 1. Implementation Phases
1. **Schema & Workflow Design:** Leverage eMaint's configurability to define custom fields, table relationships, work order types, priority/failure codes, and 21 CFR Part 11 audit requirements (if regulated).
2. **Data Migration:** Clean and import Equipment/Assets, Locations, Parts/Inventory, Vendors, PM Schedules, and Users.
3. **Sensor & ERP Integration:**
   - Configure REST API access (HTTP Basic or JWT via `Generate Auth Token` paired with `Xt-UserAgent`).
   - Connect ERP systems (SAP, Oracle, Sage, ADP) and Fluke Reliability IIoT/SCADA/BMS sensors (or iPaaS like Workato for eMaint X5).
4. **Validation, Training & Go-Live:** Execute UAT (and IQ/OQ/PQ for FDA-regulated environments), train technicians on mobile/offline workflows, and deploy site-by-site.

## Verified Sources
- https://api.x4.emaint.com/
- https://www.emaint.com/emaint-api-integration
- https://www.workato.com/integrations/emaint-x5~oracle-fusion-cloud-(soap)