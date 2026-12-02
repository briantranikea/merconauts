# RouteLogic Velocity — Feature Backlog

> Proposed backlog synthesized from the product strategy and journey artifacts. These are candidate features, not previously committed roadmap items. Effort scores are directional because the repo does not document team size, architecture, or integration constraints.

## Strategic anchors

- **Persona:** Operations managers and dispatchers at mid-sized delivery and service fleets.
- **Primary metric:** Increase by at least 20 percentage points the share of eligible route-change events with a revised route communicated to affected drivers within 10 minutes by the end of the pilot.
- **Leading indicator:** Reduce median time from route-change trigger to driver communication by at least 30% from baseline.
- **Moment of misery:** When traffic, weather, or job priorities change, dispatchers check disconnected tools, manually rebuild or adjust routes in spreadsheets, and message drivers separately—causing delayed responses and leaving teams without one current plan.
- **Guardrail:** On-time job completion must not decline by more than 2 percentage points versus baseline. Also monitor safety incidents, route-plan overrides, and data accuracy.
- **Planning constraint:** The analytics artifact specifies an 8-week pilot. Team size and technical capacity are not documented; validate estimates before committing dates.

## Scoring guide

- **Value:** 1 = negligible impact; 5 = directly moves the primary metric.
- **Effort:** 1 = days of engineering; 5 = months or high complexity.
- **Quadrant:** Quick Win = high value / low effort; Major Project = high value / high effort; Fill-In = lower value / low effort; Time Sinker = lower value / high effort. For this directional sort, effort 1–2 is low and 3–5 is high; value 4–5 is high and 1–3 is lower.

## Backlog

| ID | Feature / outcome | Value | Effort | Quadrant | Priority | Rationale / scope notes |
|---|---|---:|---:|---|---|---|
| RL-01 | **Assisted route adjustment:** Let a dispatcher revise affected routes when traffic, weather, or job priorities change, with proposed changes visible for review before application. | 5 | 5 | Major Project | Now — pilot core | Directly removes spreadsheet replanning and can reduce trigger-to-update time; keep human review and the on-time/safety guardrails in scope. |
| RL-02 | **Publish revised plan to affected drivers:** Provide a single workflow to communicate the approved route change and its effective version to affected drivers. | 5 | 3 | Major Project | Now — pilot core | Directly targets the 10-minute communication metric and reduces fragmented dispatch texts; delivery channel and integration effort need technical discovery. |
| RL-03 | **Route-change impact view:** Show the dispatcher the affected jobs, routes, and drivers for a recorded change so they can assess what needs replanning. | 4 | 3 | Major Project | Now — validate in pilot | Reduces time spent checking disconnected planning tools before acting; start with the minimum data needed for pilot change types. |
| RL-04 | **Driver acknowledgement and change status:** Show whether affected drivers received and acknowledged the latest published plan, and surface unresolved updates to dispatch. | 4 | 3 | Major Project | Should — pilot if capacity allows | Helps close the documented communication and follow-up gap, but should follow a reliable publish workflow rather than become a standalone messaging project. |
| RL-05 | **Pilot metric instrumentation:** Capture eligible change trigger time, revised-route publish time, affected-driver communication time, and the agreed outcome/guardrail measures. | 4 | 2 | Quick Win | Now — measurement prerequisite | Makes the primary and guardrail metrics measurable during the 8-week pilot; align definitions and baseline cohort before implementation. |
| RL-06 | **Customizable reporting dashboard:** Let users configure operational reports and views. | 1 | 3 | Time Sinker | Later / deprioritize | The repo explicitly notes this is not a 12-week priority unless reporting is shown to cause dispatch delays or churn; it does not itself remove manual replanning. |
| RL-07 | **Additional route filters and settings:** Expand route filtering and configuration options. | 2 | 2 | Fill-In | Later / deprioritize | More configuration is not the core problem unless evidence shows a specific setting materially speeds response to changing conditions. |

## Suggested pilot sequence

1. Confirm the change-event definitions, baseline, participating fleet cohort, data availability, and guardrail monitoring; scope RL-05 alongside discovery.
2. Prototype and validate RL-03 through RL-01 with dispatchers using representative traffic, weather, and job-priority changes.
3. Pilot the smallest safe end-to-end workflow for reviewing, adjusting, and publishing an updated route (RL-01 and RL-02); add RL-04 only if it is needed to verify communication and capacity permits.
4. Review the primary metric and guardrails by fleet and change type; do not expand into dashboards or extra settings unless pilot evidence supports them.

## Source artifacts

- `01-product-thinking/problem-hook.md` — chosen scenario, persona, core pain, and value proposition.
- `02-discovery/competitive-and-journey.md` — user workflow, manual workarounds, and journey friction.
- `03-analytics/hypothesis-and-metrics.md` — pilot window, primary metric, leading indicator, and guardrail.
- `01-product-thinking/strategic-map.md` — rationale for deprioritizing customizable dashboards and extra filters/settings absent evidence.
