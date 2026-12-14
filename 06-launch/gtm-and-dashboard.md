# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of my submission.
> It becomes the **GTM Strategy & Success Dashboard** slide of the Module 6 final deck.

---

## Go-to-market summary

**B1a · One-Click Compliance Checklist (v1)** launches as a **tier-M targeted launch** to existing RouteLogic users, behind a feature flag, to 3 pilot accounts (30+ live-ops coordinators across day and night shifts) for a 6-week beta, with a fixed go/no-go read at the end of week 10.

The goal is **engagement, not awareness**. 71% of coordinators reach route assignment and only 48% reach the compliance step; the ones who get there spend 14.6 minutes on it against a 3-minute benchmark and rate it 2.2/5. Those coordinators are already inside the product. An awareness push would drive more traffic to a step that is still broken, so there is no paid channel and no new-market motion.

Three channels, in order of how much of the target segment each actually reaches:

1. **In-app at the drop point (owned).** The B5 step progress indicator fires a resume prompt for any coordinator with an assigned shift and no compliance submission. This is the only asset that reaches the ~23 points of coordinators who never arrive at the compliance screen. A first-run walkthrough on the checklist entry screen is secondary — it only reaches coordinators who already get there.
2. **CSM → ops manager → coordinator (owned).** On a B2B shift floor, the manager's endorsement carries more weight than any message from us, and managers own the compliance record. Each pilot account's CSM briefs its ops manager on how attestation works and that nothing is auto-submitted.
3. **Champion demo at shift handoff (earned).** One named coordinator champion per account *per rotation* — day and night — demos the checklist at handoff.

The feature itself: the top recurring compliance check types on one screen, pre-filled from the route, driver and stop records RouteLogic already holds. Every value is editable in place, every required check needs an explicit confirm, and no value is ever inferred or auto-confirmed. **Pre-fill proposes; the coordinator attests.**

Revenue impact is **indirect** — it protects at-risk accounts (complexity was cited in 4 of 5 churned accounts) rather than opening new ones. Lower churn is a lagging result of engagement, not the launch goal.

---

## Scope reconciliation (read this before the plan below)

The draft GTM plan described a **"cannot complete" flag with a required reason** as part of v1, in six places. It is not in v1.

The exception path was **demoted from Must to Should in the M4 scope audit** and deferred to v1.1, because it introduces a new compliance-record state and changes how record completeness is calculated — the very guardrail the experiment measures. Adding a state to the metric inside the six weeks it is being measured is the risk being avoided. Coordinators have no exception path today, so v1 does not regress the 48% baseline; it leaves that case unfixed.

Everything below has been corrected to match [`04-roadmap/roadmap-prd-prototype.md`](../04-roadmap/roadmap-prd-prototype.md) and [`05-experimentation/experimentation-plan.md`](../05-experimentation/experimentation-plan.md):

| Draft said | v1 reality |
|---|---|
| "any check can be flagged *cannot complete* with a reason" | Not in v1. First candidate for v1.1. |
| "Submit stays blocked until every check is confirmed or flagged" | Submit is **never disabled**. Tapping it with a check unconfirmed blocks, scrolls to the first one and names it. In v1 the only resolution is entering a value. |
| "new *cannot complete* flag … shows up in the manager view" | Not in v1. The manager view shows **needs-review markers** on rows whose value records a shortfall. |
| Manager one-pager on "attestation and flagged exceptions" | One-pager on **attestation and needs-review exceptions**. |
| Phase 3 tracks "the flag rate" | Not measurable in v1. Replaced by the placeholder-value watch (below). |
| Bad signal: "*cannot complete* flags spike" | Replaced by its v1 equivalent: completeness falls, or placeholder values appear on the two checks with no source record. |

---

## Launch tier

**Tier M · Targeted.** Reach: existing users only, on one step of an existing workflow, behind a flag, to 3 pilot accounts first. Revenue impact: indirect.

**Why not S.** Staying silent is risky. Coordinators who already gave up on the step will not rediscover it on their own — that is the entire 23-point problem. And managers who hear "pre-filled compliance" without context may read it as auto-attestation and block it outright.

**Why not L.** There is no new market, and earned or paid reach adds nothing for users who are already inside the product.

**Revisit trigger (not a vibe).** Move to tier L when **both** hold: B1 (full check-type coverage) is committed for the next quarter, **and** the week-10 pilot read cleared +12 pts with the completeness guardrail intact. At that point the pilot becomes a retention story worth earned reach.

**The honest risk is capacity, not tier.** This is a tier-M launch with seven assets, zero incremental budget and no PMM. The tier is right-sized; the staffing against it is not. See the cut line under *Enablement & assets*.

---

## Audience

**Primary: live-ops coordinators (dispatchers)** at mid-size 3PL and enterprise accounts, day and night shifts, starting with the 3 pilot accounts (30+ coordinators).

The specific target is the third of coordinators who reach assignment and drop before compliance, then finish on paper or WhatsApp.

**How that segment is actually addressed** (the draft named the segment but not the mechanism): B5 instruments the assignment → compliance transition from week 2, so from beta start the segment is operationally identifiable — *a coordinator with an assigned shift and no compliance submission in the same session*. The resume prompt fires against exactly that condition. Without B5 live, this audience is a description, not a target.

**Secondary: fleet and ops managers** at those accounts. They own the compliance record, and **Manager Reporting CSAT (4.5) is their guardrail** — which is why it appears in the success dashboard below. A guardrail named in the audience section but absent from the dashboard is not a guardrail. Coordinators will only trust a pre-filled attestation once their manager has endorsed it.

---

## Channels

### 1 · Owned · In-app, at the point of drop-off

Two assets, correctly weighted:

- **Resume prompt (primary).** Fires via the B5 progress indicator when a coordinator has an assigned shift and no compliance submission. This reaches the dropped segment.
- **First-run walkthrough, 3 steps (secondary).** Runs on the checklist entry screen on first arrival.

**The weighting matters.** The draft led with the walkthrough. A walkthrough on the checklist entry screen cannot reach coordinators who never reach that screen — it lands on the 48% who already complete the step. The resume prompt is the only in-app asset that touches the 23 points being recovered.

### 2 · Owned · CSM → ops manager → coordinator

A briefing from each pilot account's CSM to that account's ops manager, plus an email to ops managers. The CSM covers how attestation works, what a needs-review row looks like in the manager view, and that nothing is auto-submitted.

**This is a two-hop relay, so it needs a completion test.** The briefing is not "done" when the CSM has delivered it. It is done when the manager has told their coordinators — recorded as a named date per account and confirmed in that week's CSM check-in. Three dates, three accounts, by end of week 4.

### 3 · Earned · Champion demo at shift handoff

One named coordinator champion **per account per rotation** (day and night) — six champions across three accounts, not three. Shift handoff is the right moment precisely because both rotations are present, but only if each rotation has someone to run it.

**The customer story is not a launch channel.** It is scheduled correctly (after the read date, for the customer advisory board, QBRs and the release note) but it reaches managers and prospects, not the coordinators this launch is trying to recover. It is a post-launch marketing asset. Labelling it a launch channel inflates the apparent reach of the plan.

### No paid channel

Paid reach cannot get to users who are already inside the product better than in-app can. This is correct and needs no revisiting at this tier.

---

## Enablement & assets

**What CS, Support and Sales need to know:**

| | |
|---|---|
| **What it is** | A one-screen, pre-filled compliance checklist for the top recurring check types. |
| **How it works** | Pre-fill proposes; the coordinator confirms each check. Submit is always tappable — tapping it with a check unconfirmed blocks, scrolls to that check and names it. |
| **What's changing** | Logging gets faster. Rows whose value records a shortfall carry a needs-review marker that is visible in the manager view. |
| **What's not changing** | The required checks, the record format, and the audit data. |

**Objection handling:**

- *"Is this auto-attesting?"* — No. Every check needs an explicit confirm, and Confirm is unavailable while the field is empty. Zero auto-confirmations is a hard stop on the rollout, not a preference.
- *"What if the data is wrong?"* — It is editable in place, and editing a confirmed check withdraws the attestation and returns the row to unconfirmed. Missing data is left empty, never guessed.
- *"Does it cover all check types?"* — Not yet. Full coverage is B1, which is next. Two of the eight v1 checks have no source record and ship deliberately empty.
- *"What if a coordinator genuinely cannot complete a check?"* — In v1 they resolve it the way they do today, outside the product. The exception path is v1.1. **Say this plainly in the briefing rather than letting a manager discover it in week 6.**

**Assets, with a cut line:**

| Asset | Owner | Needed by | Gate |
|---|---|---|---|
| In-app walkthrough (3 steps) | Product designer | Week 4 | **Beta gate** |
| Resume prompt copy | PM | Week 2 (ships with B5) | **Beta gate** |
| CSM talk track and FAQ | PM drafts, lead CSM reviews | Week 3 | **Beta gate** |
| Manager one-pager (attestation, needs-review) | PM drafts, designer reviews | Week 3 | **Beta gate** |
| Support KB article + macro | Support lead | Week 4 | **Beta gate** |
| Demo video (60–90s, from the prototype) | Product designer | Week 4 | **Can slip** |
| Release note | PM | Week 10 | Launch gate |
| Pilot results one-pager | PM | Week 11 | Post-read |

**Asset gap, surfaced:** there is no PMM. The PM drafts the copy, one-pager and FAQ with AI assistance; the designer and lead CSM review before anything reaches a customer. No unreviewed AI copy goes to a pilot account.

**Capacity conflict, surfaced with a resolution:** the single designer is also building B1a. The demo video is therefore the named slip item — if B1a design work runs over in weeks 3–4, the video moves to post-beta and **the CSM briefing proceeds using the working prototype as the demo**. The briefing does not wait on the video. Every other asset is a hard beta gate: beta does not start with any of them missing.

**Sales:** briefed by the PM in week 3 on coverage limits, so nobody over-promises full check-type coverage. No sales deck until B1.

---

## Ownership, budget & timeline

| Owner | Accountable for |
|---|---|
| **Me (PM)** | The GTM plan, the enablement brief, the sales briefing, the release note, the pilot dashboard, and the week-10 go/no-go read. |
| **Product designer** | The in-app walkthrough and the demo video. |
| **Eng lead** | The feature flag, B5 instrumentation of the assignment → compliance transition, and the daily pre-fill accuracy and auto-confirm safety checks. |
| **Eng lead (named kill-switch holder)** | **Flipping the flag off** without waiting for a meeting, on any auto-confirmation, any inferred value, or pre-fill accuracy below 98% on a weekly audit. PM is informed, not consulted — the hard stops are hard. |
| **One named CSM per pilot account** | The manager briefing (with a recorded delivery date), recruiting a champion **on each rotation**, and a weekly feedback check-in. |
| **Support lead** | The KB article, the macro, and tagging checklist tickets so volume is countable at the read. |

**Budget:** no incremental spend. No media buys; all assets made in-house. The real cost is the designer's week-4 capacity, which is why the video carries a named slip path rather than an assumption.

### Timeline

**Prep — weeks 1–4 (during build)**
- Confirm the 3 pilot accounts and a champion per rotation at each (6 champions).
- **B5 live by end of week 2**, so the 48% baseline is *measured, not inferred*.
- Enablement brief out by week 3; sales briefed week 3.
- Manager briefings delivered and acknowledged by end of week 4 — three recorded dates.

**Phase 1 · Beta — weeks 5–10**
- B1a flag on for 30+ pilot coordinators across day and night shifts.
- Weekly CSM check-ins per account.
- Daily watch on pre-fill accuracy and auto-confirms; weekly 100-value accuracy audit.
- **Mid-read at week 7** against the early-warning thresholds below.
- **Read date fixed at end of week 10.** Six weeks matches the M3 decision window and the M5 test duration.

**Phase 2 · Launch moment — week 11, if the read passes**
- Flag expands to all mid-size 3PL and enterprise coordinators.
- In-app announcement; manager email through the CSMs.
- Release note and pilot customer quote.
- CS and Support fully live.

**Phase 3 · Post-launch — weeks 12–18**
- Track adoption velocity, pre-fill error rate and placeholder incidence, with reads at 30 and 60 days.
- Manager Reporting CSAT measured at the 30-day read.
- Decide B1 full rollout and whether B2 starts.

---

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| **Compliance step completion** *(primary)* — share of coordinator-shifts where the compliance step is submitted in-product | 48%, currently inferred; **B5 replaces it with a measured baseline at week 2** | **+12 pts over the measured baseline** (48% → 60% if the baseline holds) | Beta weeks 5–10; read at end of week 10 |
| **Checklist start rate** *(leading)* — share of assigned shifts where the checklist is opened | Not measured; B5 establishes at week 2 | ≥ 60% of assigned shifts by the week-7 mid-read | Weekly from week 5 |
| **Median compliance logging time** *(diagnostic)* | 14.6 min | ≤ 7 min | Beta weeks 5–10 |
| **Compliance record completeness** *(guardrail)* — required checks logged per shift | Pre-pilot baseline, measured week 2 | Not more than **2 pts below control**. Any auto-confirmation or inferred value is a **hard stop**, whatever its size. | Weekly from week 5 |
| **Pre-fill accuracy** *(guardrail)* — sampled pre-filled values matching their source record | n/a (new) | **≥ 98%** on a weekly audit of 100 sampled values against source records, by the eng lead. **Zero** auto-confirmations, **zero** inferred values. | Daily watch; weekly audit |
| **Manager Reporting CSAT** *(guardrail)* | 4.5 | Does not fall below 4.5 | 30-day post-launch read |
| **Enablement readiness** *(gate)* | n/a | 3/3 pilot accounts manager-briefed with a recorded date, 6/6 champions named | One-time, end of week 4 |

### Early-warning signals, with thresholds and dates

**Signal 1 — activation failure, not a comms failure.** At the **week-7 mid-read**, if checklist starts are **≥ 60%** of assigned shifts but submissions are **< 53%**, coordinators are finding the step and abandoning it. The step is still too slow, or they do not trust the pre-fill. **Action: stop asset production, fix the flow.** More comms into a broken flow makes the week-10 read worse, not better.

**Signal 2 — speed bought with skipped checks.** At **any weekly check**, if completion rises while completeness falls below the 2-pt boundary, **or** placeholder values appear on the two checks that ship with no source record, speed is coming from the wrong place. **Action: halt the rollout.** This is the v1 substitute for the flag-rate guardrail — v1 has no exception path, so the escape hatch coordinators have is typing something into an empty field to clear the Confirm guard. It is watched on the weekly audit, not as an automated numeric boundary, and that limit is stated rather than papered over.

**Signal 3 — the briefing did not land.** If an account has no recorded manager-briefing date by **end of week 4**, that account does not enter the beta on schedule. A coordinator whose manager has not endorsed the attestation will not trust it, and including that account pollutes the read.

---

## Pressure test

**1 · Does the audience follow from the goal, or is it defaulted "awareness"?**
It follows, and this is the strongest part of the plan. The goal is engagement, the audience is existing users at a known drop point, and the plan explicitly rejects an awareness push with a reason — amplifying a broken step makes the 2.2/5 rating worse at scale. Two things were description rather than target and are now mechanisms: the dropped segment is defined by an operational condition the product can evaluate (assigned shift, no compliance submission), and the secondary audience's guardrail now appears in the dashboard instead of only in prose.

**2 · Is the tier honest about reach and revenue?**
Yes. Tier M with existing-user reach, flag-gated to 3 accounts, indirect revenue — all accurate, and the why-not-S / why-not-L reasoning holds up. The revisit trigger was a vibe and is now two conditions. The real exposure is not the tier but the capacity behind it: seven assets, no PMM, one designer also building the feature. That is now a cut line with one named slip item, not an assumption that it works out.

**3 · Does each channel reach this audience where it already is?**
- *In-app* — yes, but the asset weighting was backwards. A walkthrough on the checklist entry screen reaches the 48% who already arrive; only the B5 resume prompt reaches the 23 points being recovered. Reordered.
- *CSM → manager* — yes, and correctly reasoned for a B2B shift floor. It was a two-hop relay with no completion test; it now has one.
- *Champion at shift handoff* — yes, but one champion per account cannot cover two rotations. Now one per rotation.
- *Customer story* — **flagged.** It does not reach this audience at all. It is a post-launch asset for managers, the CAB and prospects. Correctly timed, wrongly labelled as a launch channel.
- *No paid* — correct.

**4 · Does every activity have an owner, and is every gap surfaced?**
It did, by role, which is better than most plans. Three gaps were unowned and are now assigned: who briefs Sales (PM, week 3); who flips the flag off when a hard stop trips (eng lead, without waiting for a meeting); and who guarantees night-shift coverage (CSM, as a per-rotation champion). The PMM gap and the designer conflict were already surfaced — the plan now resolves them instead of only naming them.

**5 · Do the metrics match the goal, and is the bad signal actionable?**
Four corrections. The primary metric's unit is now **coordinator-shifts**, matching the M5 denominator — "share of coordinators" is a different number. The guardrail is now M5's boundary (not more than 2 pts below control) rather than "flat or rises," which was stricter than the experiment's own stopping rule and would have blocked a launch the experiment passed. Manager Reporting CSAT is in the dashboard. Flag rate is gone, replaced by the placeholder watch.

Two additions. Pre-fill accuracy had a number (98%) but no measurement method — it now has one, because "98% accurate" against no defined truth is not a commitment. And the dashboard had no leading indicator: nothing in it signalled, at week 6, whether week 10 would pass. Checklist start rate fills that, and it is what makes signal 1 a real early warning instead of a post-mortem.

The bad signals were directionally right but unactionable without a number and a date. Each now has both.

---

## Open items

1. **The 48% baseline is inferred.** B5 measures it in week 2. If the measured baseline differs materially from 48%, the target moves with it — the commitment is **+12 pts over the measured baseline**, not a fixed 60%. This is also why B5 is a week-2 hard gate and not a nice-to-have.

2. **Sample size, carried forward from M5 and still open.** The experiment plan specifies 270 coordinators per arm for +12 pts at 95%/80%; the M3 decision window specifies "at least 30 coordinators," which would only detect a ~36 pt lift. The primary metric's denominator is coordinator-*shifts*, and 30 coordinators over 6 weeks yields roughly 900 shifts per arm, so the test is likely powered if the unit of analysis is shifts with a cluster adjustment for coordinator. **This must be resolved before week 5**, because it determines whether the week-10 read can conclude anything. Three paths: restate the row in shifts, recruit to 534 coordinators, or accept a larger MDE and say so.

3. **No v1 numeric boundary on the escape-hatch risk.** The placeholder-value watch is qualitative. If a numeric second guardrail is required for the launch gate, it has to be defined before week 5 — the honest alternative is to state that v1 ships without one and that the flag-rate guardrail activates with v1.1.
