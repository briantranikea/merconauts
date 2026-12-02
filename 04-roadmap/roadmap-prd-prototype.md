# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> This is the roadmap-slide summary of the scoped RouteLogic Velocity feature. The detailed MoSCoW scope and simplified PRD are in `prd-and-prototype.md`.

## High-level product roadmap

### RouteLogic Velocity — 8-week pilot direction

1. **Discover and instrument:** Confirm eligible route-change event definitions, baseline, fleet cohort, data availability, and guardrail monitoring. Capture trigger and communication timestamps (RL-05).
2. **Prototype and validate:** Test the route-change impact/review experience with dispatchers using representative traffic, weather, and job-priority changes (RL-03 and RL-01).
3. **Pilot the Now workflow:** Provide a single dispatcher workflow to review and publish an approved revised plan to affected drivers (RL-02). Keep the first release focused on recipients, version review, explicit confirmation, publish outcome, and timing.
4. **Evaluate before expanding:** Measure the primary metric and guardrails by fleet and change type. Add acknowledgement/status (RL-04) only if needed to verify communication and capacity permits; defer dashboards and extra settings absent evidence.

## PRD snippets

- **Persona:** Operations managers and dispatchers at mid-sized delivery and service fleets.
- **Moment of misery:** Traffic, weather, or job-priority changes send dispatchers across disconnected tools to manually adjust routes and message drivers separately, causing delays and uncertainty about which plan is current.
- **Feature in scope:** **Publish revised plan to affected drivers (RL-02)** — after approval, communicate the same reviewed route version to affected drivers in one dispatcher-controlled workflow.
- **Primary metric:** By the end of the 8-week pilot, increase by at least **20 percentage points** the share of eligible route-change events with a revised route communicated to affected drivers within **10 minutes**.
- **Leading indicator:** Reduce median time from route-change trigger to driver communication by at least **30%** from baseline.
- **Guardrail:** On-time job completion must not decline by more than **2 percentage points** versus baseline; also monitor safety incidents, route-plan overrides, and data accuracy.
- **Scope boundary:** Dispatcher approval stays explicit; the prototype simulates publication and does not integrate with live routing, messaging, or driver systems.

## Wireframes / prototype

Three-screen high-fidelity prototype plan: **Route-change queue → Review & publish → Publish result**. Include affected jobs/drivers, reviewed route version and change summary, stale-version blocking, explicit confirmation, and clear success/failure states.

**Prototype URL:** Not created yet — add the share link after building the high-fidelity prototype.

**Detailed PRD and MoSCoW:** [`04-roadmap/prd-and-prototype.md`](prd-and-prototype.md).
