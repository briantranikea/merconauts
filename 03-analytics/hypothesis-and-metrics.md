# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on the problem-hook and journey-map evidence that dispatchers at mid-sized delivery and service fleets manually rebuild or adjust routes in Google Sheets and coordinate changes through texts when traffic, weather, or job priorities shift, I believe that providing real-time, intelligent route adjustment for operations managers and dispatchers will reduce the time required to publish an updated route by at least 30% from the measured pre-pilot baseline. I will protect on-time job completion, which must not decline by more than 2 percentage points versus baseline, and make a go/no-go decision after an 8-week pilot against a comparable baseline period.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Share of eligible route-change events with a revised route communicated to affected drivers within 10 minutes | North-star | Increase by at least 20 percentage points from the pre-pilot baseline by the end of the 8-week pilot | Measures whether the workflow helps dispatchers respond and coordinate quickly when conditions or priorities change. |
| Median time from a recorded route-change trigger to communicating the revised route to affected drivers | Leading indicator | Reduce by at least 30% from the pre-pilot baseline by the end of the 8-week pilot | Directly tests whether real-time adjustment reduces manual re-planning and coordination delays. |
| On-time job completion rate | Guardrail | No decline greater than 2 percentage points versus the pre-pilot baseline | Faster replanning must not come at the cost of reliable service. Monitor safety incidents and route-plan overrides as additional qualitative safeguards; do not trade safety for speed. |

## Measurement notes

- Establish the baseline before the pilot using the same definitions, fleet cohort, and comparable operating weeks. Record route-change trigger time and when the updated plan was communicated to drivers.
- Report results by fleet and change type (traffic, weather, or job-priority change) as well as overall, so an aggregate improvement does not hide a poor outcome for a subgroup.
- The targets above are proposed pilot decision thresholds, not results from existing quantitative research. Validate feasibility with the participating fleets before launch.
- `02-discovery/ai-synthesis.md` currently lists streaming-video problems (browsing, playback state, and buffering), which do not match RouteLogic. Those items should not be treated as evidence for this hypothesis unless the source file is corrected or the product scenario is clarified.
