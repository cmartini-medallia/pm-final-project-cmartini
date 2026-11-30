# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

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
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 70 Core | Later | 82% drop at file-daily-report is real, but it is a lagging metric, and AI auto-fill puts the completeness guardrail at risk before B1 has proven anything. |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Cut | 6.8 min/day is a genuine saving, but on handoff, not the compliance step; it cannot move the primary metric this quarter. |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | 20 Adjacent | Later | Fixes the buried-core-actions problem (BUG-2079, UXR-11), but a new channel is a multi-cycle bet, not a 6-week pilot. |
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
**B6 · Driver Alert Notifications** — push on route change and on compliance flag, closing BUG-2044's missing notification on the engineering-quality track.

### Later

**B2 · Smart Daily Report Auto-Fill** — Outcome: coordinators finish the daily report inside RouteLogic instead of reconstructing it off-platform. Requested by: the M3 workflow snapshot, where 82% are lost at file-daily-report.
**B4 · Mobile-First Coordinator Dashboard** — Outcome: a coordinator reaches dispatch, compliance and handoff in two taps on a phone. Requested by: UXR-11 and BUG-2079, where Start Route is used ~30× a day and buried under unused features.
**B9 · Compliance Audit Trail Export** — Outcome: a manager pulls an audit-ready compliance trail without raising a support ticket. Requested by: enterprise and regulatory stakeholders, who rate that value 3.9.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B3 | Shift Handoff Wizard | Saves 6.8 min/day, but on handoff rather than the compliance step. Strong candidate next quarter once B1 has landed; it cannot move 48% → 60% now. |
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
