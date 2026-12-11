# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1a · One-Click Compliance Checklist (v1): all required checks for the shift on one screen, pre-filled from route, driver and stop records, each check needing an explicit confirm, editable in place. The reason-required "cannot complete" flag is **not** in the test arm — it was demoted from Must to Should in the M4 scope audit and is deferred to v1.1. |
| Persona | Live-ops coordinator (dispatcher) running a regional fleet in real time, day or night shift, at a mid-size 3PL or enterprise account |
| Expected outcome | More coordinators finish the compliance step inside RouteLogic instead of abandoning the in-product workflow after route assignment |
| Primary success metric | Share of coordinator-shifts where the compliance step is submitted in-product (denominator: all shifts assigned to the arm) |
| Baseline rate | 48% (compliance completion today; 14.6 min median vs. 3 min benchmark) |
| Guardrail metric | Compliance record completeness (share of required checks logged per shift) |
| Guardrail boundary | Variant completeness must not fall more than 2 pts below control. Any auto-confirmation or inferred value is a hard stop, whatever the size. |
| Second guardrail | **Deferred with the feature it measures.** The intended guardrail — "cannot complete" flag rate must not rise more than 3 pts vs. control, catching coordinators using the flag as an escape hatch — cannot run in v1, because the exception path is not in the test arm. It activates when v1.1 ships. For v1 the equivalent risk (coordinators entering a placeholder value to clear the empty-field guard on checks 3 and 7) is watched qualitatively, not as a numeric boundary. |
| Minimum Detectable Effect | +12 pts (48% → 60%) |
| Sample size per arm | 270 coordinators — correct for +12 pts at 95% / 80% power (266.9 rounded up). **Open question:** the M3 decision window specifies "at least 30 coordinators," which is 18× smaller and would only detect a ~36 pt lift. The primary metric's denominator is coordinator-*shifts*, and 30 coordinators over 6 weeks yields roughly 900 shifts per arm, so the test is likely powered if the unit of analysis is shifts with a cluster adjustment for coordinator. Resolve before launch: either restate this row in shifts, recruit to 534 coordinators, or accept a larger MDE and say so. |
| Traffic split | 50 / 50, randomized by coordinator and stratified by account and by day/night shift |
| Test duration | 6 weeks (6 weekly cycles; covers day and night rotations; matches the M3 decision window) |
| Significance threshold | p < 0.05 (95%), two-sided |

## Control vs. Variant
- **Control (A):** The current compliance logging flow. Core actions sit two to three levels deep after feature additions (BUG-2079, UXR-11), and the coordinator retypes values RouteLogic already holds in the route, driver and stop records. Logging takes a median of 14.6 minutes vs. a 3-minute benchmark. Only 48% of coordinators complete it, down from 71% at route assignment, and Coordinator Compliance CSAT is 2.2/5. Coordinators who drop out finish on paper or in WhatsApp ("the real system," UXR-02) and reconcile later or never, which leaves daily report completion at 18%. Known gap: M2 has no direct coordinator quote about compliance logging.
- **Variant (B):** Replace the compliance logging flow with the One-Click Compliance Checklist (v1), covering the top recurring check types.

Screen 1, entry point: shift header (route ID, driver, date, shift), the count of required checks and how many are pre-fillable, an elapsed-vs-benchmark indicator, a "Start compliance checks" button, and a resume state.
Screen 2, checklist: one row per required check, showing the label, the pre-filled value with its source, and Confirm and Edit-in-place controls. A sticky n-of-m counter, a timer, and Submit, which is never disabled — tapping it with any check unconfirmed blocks, scrolls to the first one and names it. Rows whose source value records a shortfall carry a needs-review marker.
Screen 3, confirmation: the record is filed; time-on-task vs. 7 min and 14.6 min; counts of confirmed and edited checks; the exceptions list (rows confirmed as accurate but recording a shortfall); Return to dispatch.

Requirements: FR1 to FR8. No check completes without an explicit confirm, and Confirm is unavailable on an empty field. Pre-fill is retrieval only, never inference, and an empty source means an empty field. Confirm attests the value is accurate, not that the check passed. Progress persists within the same session.
- **Held constant (isolation check):** Same app version and release train for both arms
B5 Step Progress Indicator is live in both arms. It's in the Now lane and targets the same 71% → 48% transition. Ship it to everyone at least one week before the test starts, then re-baseline control, because B5 alone may move the 48%.
Same set of required check types and required fields (no per-account configuration, which is B1, Next)
Same daily report flow (B2 not shipped), same dispatch board and route optimizer, no driver alerts (B6 not shipped)
Same instrumentation for completion, completeness and flags in both arms
Same comms and training: the variant gets only a neutral in-product intro, and no arm gets extra coaching
Accounts and shifts balanced across arms through stratification
Nothing else ships to the compliance step during the 6 weeks, and nothing changes mid-flight

## Hypothesis
> I believe that B1a · One-Click Compliance Checklist (v1): all required checks for the shift on one screen, pre-filled from route, driver and stop records, each check needing an explicit confirm, editable in place, for Live-ops coordinator (dispatcher) running a regional fleet in real time, day or night shift, at a mid-size 3PL or enterprise account will result in More coordinators finish the compliance step inside RouteLogic instead of abandoning the in-product workflow after route assignment, as measured by a +12 pts (48% → 60%) change in Share of coordinator-shifts where the compliance step is submitted in-product (denominator: all shifts assigned to the arm) within 6 weeks (6 weekly cycles; covers day and night rotations; matches the M3 decision window). We will protect Compliance record completeness (share of required checks logged per shift) throughout the test.

## Shipping criteria
> We will **ship** if Share of coordinator-shifts where the compliance step is submitted in-product (denominator: all shifts assigned to the arm) improves by ≥ +12 pts (48% → 60%) at p < 0.05 (95%), two-sided and Compliance record completeness (share of required checks logged per shift) stays within its guardrail boundary — not more than 2 pts below control, with any auto-confirmation or inferred value a hard stop whatever its size — after 6 weeks (6 weekly cycles; covers day and night rotations; matches the M3 decision window).
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 6 weeks (6 weekly cycles; covers day and night rotations; matches the M3 decision window), no results reviewed before this date.
