# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** The live-ops coordinator (dispatcher) running a regional delivery fleet in real time, on day or night shift, at a mid-size 3PL or enterprise account. Their goal is to run the day's fleet from RouteLogic without leaving it.
- **Primary success metric (M3), your leading indicator:** The share of coordinators who complete the compliance step in-product rises from 48% to 60%, a 25% relative increase. Supporting diagnostic: median compliance logging time falls from 14.6 minutes to 7 minutes or less.
- **Moment of misery (M2), the specific friction blocking the goal:** Logging required compliance checks takes 14.6 minutes vs. a 3-minute benchmark (about 5x longer). Only 48% of coordinators reach the compliance step, down from 71% at assignment, and Coordinator Compliance CSAT is 2.2/5. Coordinators abandon the in-product workflow at that step and finish the shift elsewhere or not at all.
- **Guardrail metric (M3), what must not drop or break:** Compliance record completeness (share of required checks logged per shift) must not fall; faster logging cannot come from skipped checks. Secondary guardrail: Manager Reporting CSAT (4.5) must not drop.

## Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** B1 · One-Click Compliance Checklist. This is my top pick because it targets the exact step my metric measures. Compliance logging takes 14.6 minutes vs. a 3-minute benchmark, only 48% of coordinators reach it (down from 71% at assignment), and it scores 2.2 CSAT. Cutting that time should directly raise in-product compliance completion toward my 60% target. Pre-filled fields still need confirmation so record completeness, my guardrail, holds.

B5 · Step Progress Indicator. A low-effort quick win on the same funnel leak. Showing coordinators that compliance is the next step, and how much of the workflow is left, could reduce abandonment between assignment and compliance. My evidence points more to the step being slow than to coordinators getting lost, so I see this as a secondary lever alongside B1, not a replacement for it.

B2 · Smart Daily Report Auto-Fill. It addresses the 82% drop at the daily report, which is a lagging result I'm watching rather than my decision metric. It depends on B1, because the report can only auto-fill from compliance data logged in-product, so I'd sequence it right after B1 proves out.

## Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):** Changed the sequencing for smart daily report from later to next - this is clearly a big advantage for the coordinator persona.

Updated values for mobile dashboard and driver alerts based on the UX research.

Shift handoff wizard still a fillin.
- **Did Claude over-value a Sales/Eng request your M2 interviews don’t support?:** Yes: B4, Mobile-First Coordinator Dashboard, at Value 4. No interview puts a coordinator on a phone. Claude did handle the other likely Sales and buyer requests correctly.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, B2. The 82% loss at file-daily-report is the steepest drop in the M3 workflow, and only 18% complete the daily report. Claude treated it purely as a lagging metric.

## Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:** Major project: B1a, One-Click Compliance Checklist (v1). It ships a single-screen checklist for the top recurring check types, pre-filled from the route, driver, and shift data RouteLogic already holds. Every pre-filled value stays editable, and each required check needs an explicit confirm. It attacks the 14.6-minute step directly. It's done when median logging time is 7 minutes or less and compliance record completeness is flat or up across 3 pilot accounts.

Quick win: B5, Step Progress Indicator. It ships a persistent progress bar across dispatch, assignment, compliance, and daily report, with a resume affordance for shifts picked up mid-flow. It targets the drop from 71% at assignment to 48% at compliance. It also instruments that transition, so the 48% baseline is measured rather than inferred. It goes live for all pilot coordinators by week 2.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** The Now lane is 100% Core, 0% Adjacent, 0% Explore (B1a and B5), and that matches what I intend to ship. The miss is deliberate. A 2-engineer, 6-week pilot on one broken core step has no room for a bet that doesn't move 48% to 60%. The only Explore item in the backlog (B7) scored Value 2, below the high-impact bar. Adjacent returns in Later through B4. Explore is empty this quarter on purpose: a product coming off a 30-point NPS drop, with complexity cited in 4 of 5 churned accounts, earns an Explore bet by fixing its core first.
- **What I cut, and the “no” I’m protecting the scope from:** B7 · Contextual AI ETA Display: 11% adoption and no mechanism linking it to compliance completion. The "no": AI features that add guardrail risk without moving the metric.
B8 · Fleet Analytics Manager View: Manager Reporting CSAT is already 4.5; that's the guardrail, not a gap. The "no": building for the buyer while the daily user abandons the product, which is the pattern behind the NPS collapse.
B10 · In-App Coordinator Training: Teaching coordinators to tolerate a 14.6-minute flow treats the symptom. The "no": working around the broken step instead of fixing it.
- **My Later backlog: explore bets and requests I’m parking, and where each came from:** Explore bets: none this quarter. The only Explore item, B7, was cut.

Item	Outcome	Source
B4 · Mobile-First Coordinator Dashboard (Adjacent)	A coordinator reaches dispatch, compliance, and handoff in two taps on a phone. Unproven: no evidence yet that coordinators work from phones.	UXR-04; BUG-2079 and UXR-11 are driver evidence
B9 · Compliance Audit Trail Export (Fill-In)	A manager pulls an audit-ready compliance trail without a support ticket.	Enterprise/regulatory stakeholders; manager rating 3.9
B3 · Shift Handoff Wizard (Fill-In)	Day-to-night handoff takes less of the coordinator's shift.	M3 workflow, 6.8 min/day
Route assignment speed (follow-on bet)	Assignment time drops toward benchmark, and fewer coordinators are lost at that step.	M3 workflow: 2× benchmark, 94% to 71%; pilot +34%
Saved local route overrides	Drivers stop correcting the same closures and access constraints daily.	BUG-2068, UXR-05
Proof-of-delivery upload confirmation	Drivers know a POD photo landed without retaking it.	BUG-2061, UXR-07
Shift scheduling (open question)	Learn where coordinators actually schedule.	M3 adoption 42%; no M2 evidence

## Roadmap

**Scenario:** RouteLogic Velocity · **Persona:** live-ops coordinator (dispatcher), day or night shift, mid-size 3PL or enterprise account.
**Primary metric:** compliance step completed in-product, 48% → 60% (25% relative). Diagnostic: median compliance logging time 14.6 → ≤7 min.
**Guardrail:** compliance record completeness must not fall. Secondary: Manager Reporting CSAT (4.5) must not drop.
**Capacity this cycle:** 2 engineers + 1 designer, 6-week pilot across 3+ accounts and 30+ coordinators, day and night shifts.

### Scoring

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1, top check types) | 5 | 3 | Major Project | 70 Core | Now | The only item that attacks the 14.6-min step directly; v1 is the smallest slice that can move 48% → 60% inside 6 weeks. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | All check types plus per-account configurable fields; too wide for a 2-engineer cycle, and v1 has to prove the time drop first. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 70 Core | Next | The 82% drop at file-daily-report is the next largest leak after compliance; scoped now so it can start the moment B1a proves the pre-fill pattern is safe for the guardrail. |
| B3 | Shift Handoff Wizard | 3 | 2 | Fill-In | 70 Core | Later | 6.8 min/day is a genuine saving, but on handoff rather than the compliance step — cheap enough to be a Fill-In, not urgent enough to compete with the primary metric. |
| B4 | Mobile-First Coordinator Dashboard | 2 | 5 | Time Sinker | 20 Adjacent | Later | A full new channel for a persona whose confirmed pain is one step inside an existing flow: multi-cycle cost, unproven payoff against 48% → 60%. |
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | 70 Core | Now | A third of coordinators vanish between assignment (71%) and compliance (48%); showing the step that remains is the cheapest intervention on that exact drop. |
| B6 | Driver Alert Notifications | 4 | 2 | Quick Win | 70 Core | Next | Closes the BUG-2044 no-notification gap and carries compliance flags, but the 48% → 60% move does not depend on it. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | 11% adoption, no link to compliance completion, and ETA accuracy adds guardrail risk for no primary-metric gain. |
| B8 | Fleet Analytics Manager View | 3 | 4 | Time Sinker | 20 Adjacent | Cut | Manager Reporting CSAT is already 4.5 — the guardrail we protect, not a gap to fix. Serves the buyer, not the persona. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Supports the regulatory value managers rate 3.9, but it is a Fill-In: nothing in it changes whether a coordinator finishes the step. |
| B10 | In-App Coordinator Training | 3 | 3 | Time Sinker | 70 Core | Cut | Onboarding pain is real (UXR-08, BUG-2090), but training coordinators to survive a 14.6-minute flow treats the symptom. Fix the flow first. |

### Now

**B1a · One-Click Compliance Checklist (v1)** — Major Project, first shippable version. *70 Core.*
Ships: a single-screen checklist covering the top recurring check types, pre-filled from the route, driver and shift data RouteLogic already holds. Every pre-filled value stays editable, and each required check needs an explicit confirm — the pre-fill proposes, the coordinator attests.
Schedule: design and baseline instrumentation weeks 1–2 (designer), build weeks 2–5 (2 engineers), pilot measurement weeks 5–6.
Done when: median compliance logging time is ≤7 minutes for pilot coordinators **and** compliance record completeness is flat or up, measured across 3 pilot accounts.

**B5 · Step Progress Indicator** — Quick Win. *70 Core.*
Ships: a persistent progress bar across dispatch → assignment → compliance → daily report, showing the current step, what remains, and a resume affordance for a shift picked up mid-flow.
Schedule: live for all pilot coordinators by end of week 2.
Done when: it is in front of every pilot coordinator and the assignment → compliance transition is instrumented, so the 48% baseline is measurable rather than inferred.

### Next

**B1 · One-Click Compliance Checklist (full rollout)** — all remaining check types, per-account configurable required fields, and bulk logging for multi-stop shifts.
**B2 · Smart Daily Report Auto-Fill** — AI pre-populates the daily report from the shift's already-logged events; the coordinator reviews and submits in one action, with the same attest-don't-assume rule as B1a.
**B6 · Driver Alert Notifications** — push on route change and on compliance flag, closing BUG-2044's missing notification on the engineering-quality track.

### Later

**B3 · Shift Handoff Wizard** — Outcome: a coordinator hands a shift over in one guided pass instead of the next shift reconstructing it. Requested by: the M3 workflow snapshot, where handoff carries a 6.8 min/day saving.
**B4 · Mobile-First Coordinator Dashboard** — Outcome: a coordinator reaches dispatch, compliance and handoff in two taps on a phone. Unproven: no evidence yet that coordinators work from phones. Requested by: UXR-04. (BUG-2079 and UXR-11 are *driver* evidence, not coordinator evidence.)
**B9 · Compliance Audit Trail Export** — Outcome: a manager pulls an audit-ready compliance trail without raising a support ticket. Requested by: enterprise and regulatory stakeholders, who rate that value 3.9.

Parked requests, not scored in `### Scoring` because they are not backlog rows B1–B10:

**Route assignment speed (follow-on bet)** — Outcome: assignment time drops toward benchmark and fewer coordinators are lost at that step. Requested by: the M3 workflow snapshot — 2× benchmark, 94% → 71%, and the pilot's +34%.
**Saved local route overrides** — Outcome: drivers stop re-correcting the same closures and access constraints every day. Requested by: BUG-2068, UXR-05.
**Proof-of-delivery upload confirmation** — Outcome: a driver knows a POD photo landed without retaking it. Requested by: BUG-2061, UXR-07.
**Shift scheduling (open question)** — Outcome: learn where coordinators actually schedule. Requested by: M3 adoption at 42%, with no M2 evidence either way.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B7 | Contextual AI ETA Display | 11% adoption, no mechanism linking it to compliance completion, and ETA accuracy introduces guardrail risk for no gain on the primary metric. |
| B8 | Fleet Analytics Manager View | Manager Reporting CSAT is 4.5 and is the guardrail we are protecting, not a problem to solve. Building for the buyer while the daily user abandons the product is the exact pattern that caused the NPS collapse. |
| B10 | In-App Coordinator Training | UXR-08 and BUG-2090 are real, but teaching coordinators to tolerate a 14.6-minute flow is symptom management. If B1 works, most of this training has nothing left to teach. |

### Now lane mix (70 / 20 / 10)

**100% Core · 0% Adjacent · 0% Explore** (B1a Core, B5 Core).

This cycle deliberately misses the 70/20/10 target, and the miss is the decision. The primary metric is a single broken step in the existing core product, and both Now slots are spent on it; a 2-engineer, 6-week pilot has no room for an Adjacent or Explore bet that does not move 48% → 60%. The lane rule permits an Explore bet in the second slot only at Value 4–5, and the one Explore item in the backlog (B7, Contextual AI ETA) scores Value 2.

The balance returns across the wider plan: Adjacent appears in Later as B4 (mobile, a new channel), and Explore is deliberately empty this quarter — a portfolio recovering from a 30-point NPS drop and complexity-driven churn in 4 of 5 accounts earns the right to an Explore bet by fixing its core first.

## PRD snippets

**One-Click Compliance Checklist (v1)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. THE BIG PICTURE

**Vision.** A coordinator finishes their shift's required compliance checks in under seven minutes without leaving RouteLogic, because the product already knows most of the answers and only asks them to confirm.

**Press release.** Today a RouteLogic coordinator spends 14.6 minutes on a compliance step that benchmarks at 3. Only 48% of them reach it at all — down from 71% at route assignment — and the ones who do rate it 2.2 out of 5. The step asks them to retype information RouteLogic already has, in the middle of a shift where disruptions arrive by the minute. So a third of them stop, finish on paper or in WhatsApp, and reconcile later or never. The reporting their managers bought the product for degrades as a direct result.

The One-Click Compliance Checklist puts every required check for the shift on one screen, pre-filled from the route, driver and stop records RouteLogic already holds. Nothing is auto-submitted: each required check still needs an explicit confirm, because the coordinator is attesting, not rubber-stamping. Anything wrong is editable in place; anything impossible can be flagged with a reason instead of being faked or skipped. The target is a step that takes seven minutes or less and that coordinators actually finish inside the product — without a single compliance record becoming less complete than it is today.

**Success metrics.**
- **Primary:** share of coordinators completing the compliance step in-product rises 48% → 60% (25% relative), across 3+ pilot accounts and 30+ coordinators over 6 weeks. Diagnostic: median time-on-task 14.6 → ≤7 min.
- **Guardrail:** compliance record completeness (required checks logged per shift) must not fall below its pre-pilot baseline. Not a tiebreaker — a completeness drop stops the rollout regardless of the completion gain.

### 2. THE DETAILS

**User stories.**

1. *As a coordinator mid-shift, I want the checks pre-filled from what RouteLogic already recorded, so that I confirm facts instead of retyping them.*
   **Acceptance:** every check whose data exists in the route, driver or stop record renders pre-filled on load; each pre-filled value shows its source; no pre-filled check is counted as complete until confirmed; confirming attests that the value is accurate, not that the check passed.
2. *As a coordinator interrupted by a disruption, I want my partial progress kept, so that an interruption costs me seconds rather than the whole step.*
   **Acceptance:** confirmed checks and edits survive leaving and returning to the screen **within the same session**; returning restores scroll position to the first unconfirmed check. Cross-device and cross-login resume is out of v1 scope.
3. *As a coordinator who spots a wrong pre-filled value, I want to correct it in place and have my confirmation withdrawn, so that I never attest to something inaccurate just because the system suggested it.*
   **Acceptance:** any pre-filled value is editable in its own row without leaving the screen; editing a confirmed check returns it to unconfirmed and requires a fresh confirm; an edited row is marked coordinator-entered and loses its "pre-filled" provenance.

**Screens to build (3).**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point** — shift compliance summary | Shift header (route ID, driver, date, shift); count of required checks and how many are pre-fillable; elapsed-vs-benchmark indicator (target ≤7 min); primary button "Start compliance checks"; resume state if a session is already open |
| 2 | **Feature core** — the single-screen checklist | One row per required check: label, pre-filled value, source note, **Confirm** control, inline **Edit** control; sticky progress counter (*n* of *m* confirmed); running timer; sticky **Submit** button, **always enabled** — tapping it with unconfirmed checks blocks, scrolls to the first one and names it; **needs-review** marker on rows whose value records a shortfall. *(A **Cannot complete** control is specified as a Should, not v1 — see Edge cases.)* |
| 3 | **Success / confirmation** | Confirmation that the shift's compliance record is filed; time-on-task against the 7-minute target and the 14.6-minute baseline; counts of confirmed and edited checks; **exceptions list** — rows confirmed as accurate but recording a shortfall, for the manager's view; **Return to dispatch** |

**Functional requirements (from MUST HAVE).**

1. All required checks for the shift render on one screen; no required check sits behind navigation, a tab, or a modal.
2. Any check with a corresponding value in the route, driver or stop record loads pre-filled; the screen reports how many of *m* checks were pre-filled.
3. Every pre-filled value is editable in place, in the same row, without opening another view.
4. No check reaches "complete" without an explicit per-check confirm action, **and Confirm is unavailable while the field is empty**. Loading, viewing, or scrolling past a check never completes it. In v1, an empty required check is resolved only by entering a value; once the v1.1 exception path ships, flagging with a reason becomes the second route.
5. **Submit is never disabled.** Tapping it while any required check is unconfirmed blocks submission, scrolls to the first unconfirmed check, and names it. A disabled control cannot deliver that message, so disabling it would silently remove the explanation the coordinator needs.
6. Confirmations and edits persist across leaving and re-entering the screen **within the same session**. Cross-device and cross-login resume is explicitly out of v1.
7. Time-on-task is measured from entry-point start to successful submit and reported on screen 3.
8. **Confirm attests that the displayed value is accurate — not that the check passed.** A row whose source value records a shortfall is marked for review, and is reported on screen 3 as an exception rather than counted among the checks that passed.

**Smart behaviors.**

| Situation | Outcome |
|---|---|
| Source record holds a value for a check | Pre-fill the field, show its origin ("from stop record, 14:02"), leave it unconfirmed |
| Source record is missing or ambiguous | Render the check empty and unconfirmed — never guess a value |
| Coordinator taps Confirm on an empty field | Confirm is unavailable; the row cannot complete until a value is entered (v1.1: or flagged with a reason) |
| Source value records a shortfall (e.g. "18 of 19 stops") | Pre-fill it and mark the row **needs review**. Confirming attests the value is accurate, not that the check passed; report it on screen 3 as an exception |
| Coordinator edits a pre-filled value | Drop the "pre-filled" marker, mark the row as coordinator-entered, require confirm |
| Coordinator edits a flagged check *(v1.1)* | Clear the flag and return the row to unconfirmed — the same rule as editing a confirmed check |
| Coordinator taps Submit with unconfirmed checks | Block, scroll to the first unconfirmed check, name it in the message. Submit is never disabled |
| Coordinator leaves mid-step and returns in the same session | Restore all state; land on the first unconfirmed check |
| Elapsed time passes 7 minutes | Keep working; mark the session over target for the diagnostic — never rush, truncate, or auto-confirm |
| Every required check is confirmed | Enable Submit; state how many were confirmed and edited before filing |

**Technical constraints — what not to build.** No external APIs; pre-fill data is local fixture data standing in for route/driver/stop records. No login, no auth, no roles. `useState` only — no router, no global store, no backend, no persistence beyond in-memory session state. No design system or component library. No animation beyond instant state changes; the point is speed.

### 3. THE LOGISTICS

**Features out (from WON'T HAVE).** All remaining check types, per-account configurable required fields, and multi-stop bulk logging → B1, Next. Daily report auto-fill → B2, Next. Mobile-native surface → B4, Later (Value 2; no coordinator evidence places them on a phone). Audit-trail export → B9, Later. AI ETA surfacing → B7, Cut. In-app training → B10, Cut. Offline mode is driver-side (BUG-2050) and out of this persona's scope.

**Edge cases.**

- Source record missing for every check → the screen degrades to a plain manual checklist rather than failing; the coordinator still finishes, just without the time saving.
- Coordinator edits a value, then reverts it to the original → treated as coordinator-entered, not pre-filled; it still requires confirm.
- **A pre-filled value is accurate but records a compliance shortfall** (e.g. proof-of-delivery at "18 of 19 stops") → the row is marked needs-review and reported on screen 3 as an exception. Confirming it attests the number is right; it does not assert the check passed. Without this split, an accurate record of a failure files as a clean compliance record.
- **Confirm on an empty field** → unavailable. Without this, a check with no source record could be confirmed blank and counted as a completed compliance record — speed bought by hollowing out the guardrail.
- **Coordinator faces a check they genuinely cannot complete** → in v1 the submit stays blocked and the coordinator resolves it the way they do today, outside the product. This is the deliberate gap: a "cannot complete with a reason" exception path was **demoted from Must to Should** in the scope audit, because it introduces a new compliance-record state and changes how record completeness is calculated — the very guardrail being measured. Adding a state to the metric in the same six weeks you are measuring it is the risk being avoided; coordinators have no exception path today, so v1 does not regress the 48% baseline, it simply leaves this case unfixed. First candidate for v1.1.
- Returning after the session has ended → state is not restored across sessions or devices; the coordinator starts clean rather than attesting to stale shift data.
- **Safety / hallucination guard:** pre-fill is retrieval, never inference. A value appears only when it exists verbatim in a source record. The system never derives, estimates, or infers a compliance value, and never pre-confirms. If a source is absent or ambiguous, the field stays empty — an empty field costs seconds, a fabricated compliance record is a regulatory event.

**Decision log.**

1. **Pre-fill proposes; it never submits.** The fastest design would auto-confirm everything with a source value and ask only for exceptions — and it would almost certainly beat 7 minutes. Rejected: the guardrail is record completeness and truthfulness, and auto-confirmation converts a speed metric into an attestation the coordinator never actually made. Speed that costs the guardrail is a failed pilot, not a win.
2. **v1 covers top recurring check types only.** Full coverage is B1 in Next. Scoping v1 to the recurring set is what makes a 6-week, 2-engineer build with a measurable result possible; widening it now would push the result past the decision window and leave the hypothesis untested.

**Evals.**

1. **Pre-fill accuracy ≥98%** — of checks rendered pre-filled, the share whose value matches the source record exactly. Anything below 98% erodes trust and pushes coordinators back to manual entry. Zero fabricated values is a hard pass/fail, not a percentage.
2. **Median time-on-task ≤7 minutes**, measured entry-to-submit across 30+ coordinators on both day and night shifts, against the 14.6-minute baseline. Reported as a median, not a mean, so one pathological shift cannot flatter the result.
3. **Safety triggers: zero auto-confirmations and zero inferred values**, counted across the pilot. Any single instance of a check completing without an explicit coordinator action, or a value appearing that is not verbatim in a source record, halts the rollout pending a fix.

## Wireframes / prototype

**[`04-roadmap/prototype.html`](prototype.html)** — a working single-screen compliance checklist: 8 required checks, 6 pre-filled from fixture source records and 2 deliberately left empty because no source exists, with per-check confirmation, in-place editing that withdraws the attestation, a reason-required "cannot complete" path, a submit blocked by name on the first unresolved check, and a live timer measured against the 7-minute target and the 14.6-minute baseline.

**[`04-roadmap/roadmap.html`](roadmap.html)** — the clickable Now / Next / Later roadmap generated from the `### Scoring` data above.
