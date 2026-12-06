# Flocci Timesheets

**Time tracking with approval built in.**

![Cover](cover.png)

Flocci Timesheets turns logged hours into auditable, approved records for reporting and payroll. Track time via live timer or manual entry, route approvals through real manager reporting lines, manage leave, generate payroll from approved hours only, and sync two-way with Flocci Workspaces, all with zero per-seat fees for core tracking.

- **Live App:** [https://timesheets.flocci.in](https://timesheets.flocci.in)
- **Live Documentation (GitHub Pages):** [https://heyafsar.github.io/flocci-timesheets/](https://heyafsar.github.io/flocci-timesheets/)
- **Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **Plans & Pricing (Free to Start):** [https://account.flocci.in/plans](https://account.flocci.in/plans) (includes 1,000-credit founder gift and 500 free monthly credits)
- **Built as an alternative to:** Harvest, Clockify

---

## Showcase

![Showcase](hero.png)

---

## A Day Inside Flocci Timesheets

**Before Flocci Timesheets:**
It is Friday afternoon and payroll is due Monday morning. Your team logged hours in a free-for-all time tracker that charges per seat the moment you add a contractor. Half the entries are unverified drafts, someone edited last week's hours after invoicing, and any manager can accidentally approve anyone else's team. Finance ends up exporting three CSVs, cross-checking leave requests in email, and manually reconciling who actually worked what.

**After Flocci Timesheets:**
At 9:05 AM, a developer starts a live timer from **Flocci Workspaces** or directly in `https://timesheets.flocci.in`, tagged to a billable project and task. By 5:30 PM, they submit their week. Every entry enters the strict **Draft -> Pending -> Approved / Rejected** lifecycle and routes automatically to their assigned reporting-line manager, not to an unrelated department head.

If you are a solo consultant, Timesheets automatically runs in **solo self-managed mode**: your submissions land as Approved immediately without an empty approval queue, and the moment you invite a second teammate, full manager review activates automatically.

On Friday afternoon, the engineering manager opens their approval queue, sees only their direct reports, bulk-approves verified hours, and flags one entry for correction (editing a rejected entry auto-resubmits it). Once approved, entries are **locked**. Finance opens Payroll, runs a payroll cycle that computes payslips strictly from **Approved** hours and each member's hourly rate, and checks the statistical analytics dashboard for overtime trends and anomaly alerts. When leadership wants the story behind the numbers, one click generates an **AI-narrated executive briefing** via Flocci Intelligence.

---

## Exhaustive Functional Guide

### 1. Live Timer & Manual Time Tracking
- **Single-Timer-Per-Person Flow:** Start and stop a live timer tagged to any billable or non-billable project and task, or create manual time entries.
- **Immutability After Approval:** Once a time entry reaches `APPROVED`, it is locked from further edits or deletion to preserve audit integrity.

### 2. Strict Approval State Machine & Reporting-Line Scoping
- **Draft -> Pending -> Approved / Rejected:** New entries start as `DRAFT`. Members submit by entry ID or date range; editing a `REJECTED` entry automatically resubmits it for review.
- **Manager Reporting Lines (`managerId`):** Managers can review, approve, or reject time and leave requests **only** for their direct reports, enforced at the data layer across single, team-view, and bulk endpoints. Admins and Owners retain full org-wide control.
- **Solo Self-Managed Mode:** One-person workspaces skip the approval queue automatically so solo operators move fast without friction. Inviting a second member restores the Pending approval flow automatically.
- **Approval Integrity Invariant:** Only `APPROVED` time entries are ever counted in operational reports, statistical analytics aggregates, or payroll payslip generation.

### 3. Leave Management & Payroll Runs
- **Leave Policies & Requests:** Configure custom leave policies (allowance, accrual period, or unlimited flag) with the same manager-scoped approval flow.
- **Payroll Runs:** Generate payslips strictly from `APPROVED` hours multiplied by each organization member's configured hourly rate.

### 4. Operational Reports & Statistical Analytics
- **Operational Reports & CSV Export:** Team view with CSV export, dashboard summaries, productivity, project summary, overtime, and utilization reports.
- **Statistical Analytics Engine (Admin/Owner):** Built-in linear regression trend analysis, multi-model forecasting, severity-scored anomaly detection, multi-dimensional performance scoring, and cost/ROI analysis.

### 5. Hybrid Auth & Multi-Org Workspace Switcher
- **Standalone or Unified Flocci SSO:** Sign in with local email/password or via Flocci Identity (`account.flocci.in`) with Google SSO.
- **Multi-Organization Memberships:** Hold independent roles, hourly rates, and reporting lines across multiple organizations and switch cleanly from the sidebar workspace switcher.

---

## Flocci Ecosystem Perspective

Flocci Timesheets is the auditable time, leave, and payroll layer of the **Flocci Work Apps Suite**.

### Sibling Products
- **Flocci Workspaces (`workspaces.flocci.in`):** Two-way sync connects Workspaces Kanban boards and cards directly to Timesheets projects and tasks (`KanbanBoard <-> Project`, `KanbanTask <-> Task`). Tracked hours roll back onto Kanban cards automatically (`actualHours`), and team members can start or stop timers right from the Workspaces hub.
- **Flocci Projects (`projects.flocci.in`):** Approved historical time entries can serve as read-only, privacy-preserving planning evidence without inflating future capacity or story points.
- **Flocci Calendar (`calendar.flocci.in`), Library (`library.flocci.in`), Notes (`notes.flocci.in`), & Infinity (`infinity.flocci.in`):** Unified navigation and shared Flocci SSO connect daily execution, docs, scheduling, and visual workshops under one roof.

### Flocci Graph & Flocci Graph Search
- **Hybrid Architecture:** Timesheets maintains its own standalone operational database while participating in the Flocci ecosystem through **Flocci Identity**, **Flocci Payments**, **Flocci Intelligence**, and **two-way Workspaces sync**.
- **Privacy-Preserving Evidence:** Approved own-work time summaries can surface as read-only planning evidence across the suite under strict membership and role verification.

### Flocci Intelligence
- **AI-Narrated Executive Briefings:** Pair the self-contained statistical engine (trend regression, forecasting, anomaly detection) with Flocci Intelligence to generate clear, human-readable executive analytics briefings from your approved workforce metrics.

### Unified Flocci Account & Plans
- **Zero Per-Seat Fees for Core Tracking:** Time tracking, projects, tasks, reporting-line approvals, leave management, and payroll runs are free at any team size.
- **Shared Credit Wallet:** Metered Flocci credits apply only to AI-narrated analytics briefings. Every Flocci account includes a **1,000-credit founder gift** and **500 free monthly credits** at [https://account.flocci.in/plans](https://account.flocci.in/plans).

---

## Competitor Comparison: Flocci Timesheets vs Harvest & Clockify

| Capability | Flocci Timesheets | Harvest | Clockify |
|---|---|---|---|
| **Core Time Tracking & Approvals** | Free at any team size, zero per-seat fee | Per-seat paid plans above 1 seat | Approvals locked to paid per-seat tiers |
| **Reporting-Line Enforcement** | Data-layer `managerId` scoping on time & leave | Basic project-manager permissions | Paid tier admin/manager roles |
| **Approved-Only Payroll & Reports** | Enforced invariant: only Approved hours count | Manual export & invoice prep | Paid timesheet locking |
| **Built-In Leave & Payslips** | Native leave policies + payslip generation | No native payroll or leave | Paid PTO add-ons, no payslips |
| **Statistical Forecasting & Anomalies** | Built-in regression, forecast & anomaly engine | Basic budget charts | Paid summary reports |
| **Two-Way Workspaces Sync** | Native Kanban board/card sync + hub timer | External integrations only | Browser extension / external |

---

## Get Started

Launch **Flocci Timesheets** at [https://timesheets.flocci.in](https://timesheets.flocci.in), read the live showcase at [https://heyafsar.github.io/flocci-timesheets/](https://heyafsar.github.io/flocci-timesheets/), or manage your plan at [https://account.flocci.in/plans](https://account.flocci.in/plans).
