# Veegal CRM (Celesta Glow / portal.veegal.com) — PRD

## Original Problem Statement
Clone https://github.com/shadnazar/Portal1.git and build/match the live portal.veegal.com Celesta Glow CRM. Then implement a comprehensive 6-phase upgrade:
1. Sales Manager + District Manager order parity (edit, pagination, date filter, team-scope)
2. Delhivery auto-sync (status auto-update from API)
3. Shipping label PDF (1/4 A4 = A6, single + 4-up sheets) for all orders, all roles
4. Admin Employee 360° tracking section (futuristic, deep employee data with AI summary)
5. Forecasting + Daily reports auto-emailed to shadnazar123@gmail.com + per-employee report downloads
6. HR Manager Efficiency module — per-employee daily snapshot with AI-summarized activity

## Stack
- React 19 + Tailwind + Shadcn UI + Axios + Recharts
- FastAPI + Motor (async MongoDB) + bcrypt + PyJWT
- reportlab + python-barcode (PDF labels & reports)
- APScheduler + asyncio (background Delhivery sync + daily auto-email)
- Emergent LLM Key (Claude/OpenAI/Gemini via emergentintegrations)
- SMTP Gmail (user-provided), Delhivery API (user will add at deploy)

## Production
- Deployed at https://portal.veegal.com (user-managed)
- Preview: https://veegal-stage.preview.emergentagent.com

## Implemented — Phase 1-6 Upgrade (May 2026 session)

### Phase 1 — Order Module Parity
- Reusable `OrdersPanel` component (date-range chips, from/to picker, status filter, per-page selector, multi-select, pagination 1-2-3-…, edit, label print, ship/approve actions)
- New backend `/api/v2/orders` with team-strict scoping for SM and DM
- PUT `/api/orders/{id}` now uses `can_edit_order_strict` (team-id based, not just role) — verified SM blocked from non-team orders, DM blocked from telecaller orders
- Shipped orders are now editable (only delivered/rejected/cancelled are locked)
- `/api/v2/leads` with date range and team scope

### Phase 2 — Delhivery Auto-Sync
- Background scheduler (`asyncio.create_task` 5-min loop) polls Delhivery for every order with AWB
- Maps Delhivery status → internal (Delivered, RTO, Cancelled, In Transit, etc.)
- Auto-credits commission + auto-bumps lead status on delivery confirmation
- Adds `not_delivered` order status
- Admin endpoints: `POST /api/admin/delhivery/sync-now`, `GET /api/admin/delhivery/sync-status`
- Currently OFF (no API key) — engine ready; user will add `DELHIVERY_API_KEY` at deploy time

### Phase 3 — Shipping Label PDF
- `GET /api/orders/{oid}/label.pdf?sheet=single|a4` — A6 label or 4-up A4
- `POST /api/orders/labels/bulk` — multi-page PDF for selected orders
- Reusable `LabelPrintButton` + `BulkLabelButton` components plugged into OrdersPanel
- Layout: Celesta Glow header, FROM/TO blocks, address, phone, order ID, AWB, payment type, total

### Phase 4 — Admin Employee 360°
- New Admin tab "👥 Employees" — grid grouped by role
- Click any card → `EmployeeDetailDrawer` opens with: 8-stat KPI grid (leads, calls, orders, conversion, revenue, commission, days present, late hours), attendance heatmap, leaves, advances, today's tasks, payroll history
- AI Performance Summary button (Emergent LLM Key) generates 4-5 sentence sharp summary
- Download PDF Report button for any employee (last 30 days)
- Backend: `GET /api/admin/employees`, `GET /api/admin/employee/{uid}/360`, `POST /api/admin/employee/{uid}/ai-summary`

### Phase 5 — Forecasting + Daily Reports
- Admin "📈 Forecast" tab: revenue forecast (linear regression on 90d delivered orders) for next 30/60/90 days, with avg/day, trend/day, projected total
- `DailyReportButton` (in Admin/SM/DM/HR headers): download today's PDF (scoped) or email it to anyone
- Backend: `GET /api/reports/daily.pdf`, `GET /api/reports/employee/{uid}.pdf`, `POST /api/reports/daily/send`
- Auto-scheduler emails admin daily at 9 PM IST (15:30 UTC) to `shadnazar123@gmail.com` (needs SMTP env vars)
- Report contains: KPIs, status distribution, per-employee performance, HR section (candidates added, calls, hired today)

### Phase 6 — HR Efficiency Module
- New `HrEfficiencyPanel` in HR Manager dashboard "Efficiency" tab + same component reused in Admin "⚡ Efficiency" tab
- Per-employee card: joining date, salary, leaves taken, half-days, attendance status (PRESENT/ABSENT/LATE/ON LEAVE), pending advances warning
- AI Summary button per employee (Emergent LLM via gpt-4o-mini)
- Backend: `GET /api/hr/efficiency?d=YYYY-MM-DD`

## Architecture Notes
- New backend module `/app/backend/upgrades.py` (1060 lines) — mounted via `init_upgrades()` from server.py to share db, COMPANY, COMMISSION_RATES, EMERGENT_LLM_KEY without breaking existing 7000-line server.py
- 8 new reusable React components — none of the 16,000 lines of existing dashboards rewritten; minimal surgical search_replace edits
- 100% backend tests passing (37/37 via testing_agent_v3, iteration_22)

## Test Credentials
See `/app/memory/test_credentials.md`

## Email Recipient
Daily auto-reports → `shadnazar123@gmail.com` (configurable via `DAILY_REPORT_EMAIL` env var)

## Required at Deploy
- `DELHIVERY_API_KEY` — for Phase 2 auto-sync (user will add)
- `SMTP_EMAIL` + `SMTP_PASSWORD` — for daily auto-emails to take effect
- `EMERGENT_LLM_KEY` — for AI summaries (Universal Key works)

## Backlog / Roadmap
- **P1** Split `upgrades.py` (1060 lines) into upgrades_orders.py, upgrades_employee.py, upgrades_reports.py
- **P1** Migrate scheduler from custom asyncio loop to APScheduler (already installed) for cron-style triggers
- **P2** N+1 query optimisation in `/api/hr/efficiency` and `/api/admin/employees`
- **P2** Sankey funnel chart (Leads→Calls→Orders→Delivered→Revenue) in Employee 360°
- **P3** WYSIWYG rich-text editor in HR document templates

