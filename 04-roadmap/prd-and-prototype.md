# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> This sprint scopes the top “Now” workflow from the RouteLogic Velocity backlog and records the simplified PRD for prototyping.

## Responses

- **The “Now” feature I'm scoping (name + one-line core description):** **Publish revised plan to affected drivers (RL-02).** After a dispatcher approves a route revision, provide one clear workflow to publish the effective plan to the drivers whose routes changed.
- **My finalized Must-Haves (after overriding the AI):**
  1. Identify and display the affected drivers and jobs from the approved route revision.
  2. Show the proposed route version and a concise before/after change summary before publishing.
  3. Require explicit dispatcher confirmation; never publish an unreviewed route automatically.
  4. Publish one consistent, versioned plan to all selected affected drivers in a single action.
  5. Show a clear success or failure state and record the publish time so the pilot can measure communication within 10 minutes of the trigger.
  6. Prevent a stale plan from being published if the route has changed since review; require refresh and re-review.
- **What I demoted from Must → Should/Won't, and why:** Driver acknowledgement and detailed delivery status are **Should Have**: useful to verify receipt, but not required for the first workflow to send the approved plan. Automated route optimization, real traffic/weather integrations, configurable dashboards, extra route filters, and login are **Won’t Have (Now)**: they expand scope beyond the communication bottleneck or are outside the prototype constraints.
- **One thing my PRD makes explicit that a vague brief would have missed:** “Communicated within 10 minutes” is measured from an eligible route-change trigger to the publish/communication timestamp, and the published version must be the same reviewed version for every selected affected driver. The prototype simulates publishing; it does not send real messages.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** Prototype has not yet been built or tested. I made the stale-plan case an explicit block-and-review-again behavior in the PRD rather than implying the dispatcher can publish a route that changed after review.
- **My shareable prototype URL:** Not created yet — add the share link after building the high-fidelity prototype.

## MoSCoW scope

### MUST HAVE — first-sprint core

- Display the affected drivers and jobs for the approved route revision, with a way to verify who will receive it.
- Show the route version/effective time and a concise summary of what changed before the dispatcher acts.
- Require deliberate dispatcher confirmation before publication.
- Publish the exact approved version to all selected affected drivers as one workflow, avoiding separate manual messages.
- Record trigger and publish times, version, recipients, and outcome in the prototype's local state so the 10-minute pilot metric can be evaluated.
- If the route changes after review, block publication of the stale version and prompt the dispatcher to refresh and review again.
- Provide clear success, partial/failure, and retry feedback; do not imply delivery succeeded when it did not.

### SHOULD HAVE — if capacity allows

- Per-driver received/acknowledged status and a list of drivers still needing follow-up (RL-04).
- A short reason label for the change (traffic, weather, or job-priority change) to help dispatchers communicate context.
- A compact audit history of recent published route versions.

### COULD HAVE — V2 polish

- Keyboard shortcuts and bulk selection refinements.
- Optional notification preview and configurable message wording.
- Additional filters for large fleets, after pilot evidence establishes the need.

### WON’T HAVE (NOW) — explicit exclusions

- Automatic route optimization or autonomous publication; dispatchers retain review and approval control.
- Live integrations to traffic, weather, mapping, driver devices, SMS, or fleet-management systems; the prototype uses representative local sample data only.
- Customizable analytics/reporting dashboards (RL-06) or broad route settings (RL-07).
- User accounts, permissions, or login in the prototype.
- A guarantee of actual driver receipt or acknowledgement; this prototype records a simulated publish result only.

## Simplified PRD

**Title:** RouteLogic Velocity — Publish an Approved Route Revision  
**Author:** Me  
**Status:** Draft  
**Target:** High-Fidelity Prototype

### 1. THE BIG PICTURE

#### Vision
Help mid-sized delivery and service fleet dispatchers communicate an approved route change to every affected driver in one verified workflow, reducing the time spent checking disconnected tools and sending separate messages.

#### Press release
When traffic, weather, or job priorities change, dispatchers currently reconcile disconnected information, adjust plans manually, and message drivers separately. RouteLogic Velocity brings the approved revision and affected-driver list into one review-and-publish flow, so dispatch can act without losing track of which plan is current.

Before publishing, the dispatcher sees the affected jobs and drivers, the route version, and a concise change summary. The dispatcher confirms the update once, then sees whether the publish action succeeded and when it happened. The pilot will test whether this workflow increases the share of eligible route-change events communicated within 10 minutes by at least 20 percentage points, while protecting on-time completion.

#### Success metrics
- **Primary:** By the end of the 8-week pilot, increase by at least **20 percentage points** from baseline the share of eligible route-change events with a revised route communicated to affected drivers within **10 minutes**.
- **Guardrail:** On-time job completion must not decline by more than **2 percentage points** versus baseline. Also monitor safety incidents, route-plan overrides, and data accuracy.
- **Leading indicator:** Reduce median time from route-change trigger to driver communication by at least **30%** from baseline.

### 2. THE DETAILS

#### User stories

1. **As a dispatcher**, I want to see which drivers and jobs are affected by an approved route revision, **so that** I can verify the recipients before I communicate a change.
   - Acceptance criteria: The review screen lists each affected driver and job from the sample revision; the selected recipient count is visible; no recipient is silently added or removed.
2. **As an operations manager**, I want to review the route version and a concise change summary before publication, **so that** drivers receive the intended, approved plan rather than an ambiguous update.
   - Acceptance criteria: The version and effective time are visible; the summary distinguishes the previous and proposed plan; publication requires an explicit confirmation action.
3. **As a dispatcher**, I want one publish action and a clear outcome, **so that** I can communicate a consistent revision quickly and know whether follow-up is required.
   - Acceptance criteria: One confirmation publishes the same version to all selected affected drivers in the prototype; success shows recipient count and timestamp; failure is explicit and offers a safe retry without recording a false success.

#### Screens to Build (exactly 3)

1. **Entry point — Route-change queue**
   - Queue of eligible route-change events with trigger time and change reason.
   - Affected route/driver count and a visible “Review update” action.
   - Relative elapsed time and a clear indication of items approaching the 10-minute target.
2. **Feature core — Review & publish**
   - Affected drivers and jobs, selectable recipient list, and recipient count.
   - Previous/proposed route version, effective time, and concise change summary.
   - Stale-version warning/block state; explicit publish confirmation; no automatic sending.
3. **Success/confirmation — Publish result**
   - Success or failure status, route version, recipient count, and publish timestamp.
   - Per-driver simulated outcome; unresolved/failed recipients and safe retry action.
   - Link back to the queue. Do not claim real delivery or acknowledgement.

#### Functional Requirements

1. For each sample eligible event, show its trigger timestamp, change reason, route version, and affected driver/job list.
2. Display the exact selected recipient count and allow dispatcher review before publishing.
3. Show both the proposed version and a concise description of the change before confirmation.
4. Require an explicit confirmation for every publish action; no automatic publication is permitted.
5. A publish action applies one route version to all selected recipients and records the event ID, version, recipient set, outcome, and timestamp in local prototype state.
6. If the current route version differs from the reviewed version, block the action and require the dispatcher to refresh and review the current revision.
7. On success, show the version, recipient count, and publish time; on failure, identify affected recipients and provide a retry path without marking them successful.
8. The prototype must calculate elapsed time from trigger to simulated communication/publish and label whether it met the 10-minute threshold; it must not present simulated results as live fleet data.

#### Smart Behaviors

| Situation | Outcome |
|---|---|
| Eligible route-change event is opened | Show trigger time, affected drivers/jobs, and the current proposed version; preserve the event's source data. |
| Dispatcher selects all affected drivers | Display recipient count and change summary; selection remains editable until confirmation. |
| Route version changed after review | Disable publishing, explain that the reviewed plan is stale, and require refresh/re-review. |
| Dispatcher confirms a current reviewed revision | Simulate one publish operation for the exact version and selected recipients; record timestamp and result. |
| Some simulated recipients fail | Mark only those recipients as failed, show them clearly, and allow retry; never report all-success. |
| No affected recipients or required route data is missing | Disable publish and explain what data needs correction; do not invent recipients or route details. |
| Change data is ambiguous or conflicts with the approved version | Stop publication and request dispatcher review; do not infer a route or make safety-critical recommendations. |

#### Technical Constraints

- Prototype only: no external APIs, no real messaging, no live route optimization, and no login.
- Use local representative sample data and React `useState` only for interaction/state; no backend or persistence is required.
- Simulate publish outcomes transparently and label them as simulated. Do not claim a driver received or acknowledged a real update.
- Keep dispatcher approval as the safety boundary; the system must not invent route changes or publish stale/unreviewed data.

### 3. THE LOGISTICS

#### Features Out

- Automatic route generation, re-optimization, or autonomous dispatch.
- Live traffic/weather/maps, driver-device, SMS, or fleet-platform integrations.
- Customizable reporting dashboards and additional broad route filters/settings.
- Real driver delivery confirmation or acknowledgement in this prototype.
- Accounts, authentication, permissions, and persistent backend storage.

#### Edge Cases

- **No affected drivers:** Disable publish and explain there are no recipients; do not create a dummy recipient.
- **Missing or conflicting route version/data:** Block publish and request correction/review; never fill gaps by guessing.
- **Stale route after review:** Block the old version and require refresh and renewed confirmation.
- **Partial simulated failure:** Keep successful and failed outcomes distinct; offer retry only for failed recipients and avoid duplicate success claims.
- **Double-click/retry:** Treat the same simulated event/version/recipient action as one operation in the prototype; show an in-progress state to prevent accidental duplicate publication.
- **Safety/hallucination guard:** No generated route advice. Only display supplied sample route data; uncertain, incomplete, or conflicting data must stop publication and surface the issue for human review.

#### Decision Log

1. **Scope is publication, not route optimization:** RL-02 is the Now workflow tied directly to the primary communication metric. Route adjustment is assumed to have been reviewed and approved before entering this flow; adding optimization would increase risk and blur the first-sprint outcome.
2. **A publish timestamp is not proof of receipt:** The prototype records a simulated publish action for measurement, but real delivery/acknowledgement requires later integration and validation. This avoids overstating the pilot metric.

#### Evals

1. **Recipient/version accuracy:** In representative prototype scenarios, **100%** of publish actions must target only the displayed, selected affected drivers and the reviewed route version; any stale-version publish is a release-blocking failure.
2. **Time-on-task / metric alignment:** In dispatcher usability tests, at least **80%** of participants should complete the review-and-publish task in **2 minutes or less**. The pilot outcome remains the agreed **+20 percentage-point** improvement in eligible events communicated within 10 minutes; the leading-indicator target is **30%** lower median time versus baseline.
3. **Safety and guardrails:** **Zero** simulated publishes may proceed with missing/conflicting data or a stale version; measure real-pilot on-time completion against the **−2 percentage-point** guardrail and review safety incidents and overrides before expansion.
