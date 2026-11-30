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

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
