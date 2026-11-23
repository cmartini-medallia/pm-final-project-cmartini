# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** A live-ops dispatcher coordinating a regional delivery fleet in real time, on day or night shift, at a mid-size 3PL or enterprise account. The M3 data calls this role “Coordinator,” and I’m treating the two as the same person, which is also the Module 1 persona.
- **Goal , what this user is ultimately trying to achieve:** Absorb same-day disruptions and keep every driver on the right stop from a single board she can trust.
- **Friction / moment of misery , the specific pain blocking their goal:** Reassignments take 8 to 15 minutes to reach drivers and send no alert, so drivers head the wrong way. In the other direction, her board shows completed stops as “in progress” for up to an hour. She can’t trust RouteLogic in either direction during the moments it exists for.
- **Current workaround , the external tool or manual process they rely on (M2):** The workarounds fall into two groups:

1. Her own channels: a WhatsApp group that one dispatcher calls “the real system”, phone calls to drivers, and texts from drivers confirming deliveries.
2. Driver fallbacks she has to support: paper manifests and morning screenshots of routes .
3. End-of-shift reconciliation: updates from messages get entered into RouteLogic later. This is inferred, not observed.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must stop RouteLogic’s slide from market leader to bloated incumbent by making same-day disruptions fast enough that coordinators stop running their shifts on spreadsheets and group texts.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For frontline coordinators, we will make handling same-day disruptions in RouteLogic faster than their spreadsheet and group-text workarounds. Enterprise capabilities stay available in role-based views. This is urgent because leaner competitors are setting the speed standard in live evaluations right now, and every shift spent in workarounds costs us usage, renewals, and the real-time data our buyers rely on.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Partly. The feature-bloat half of my M2 findings holds up. Coordinators cluster on three features: Live Dispatch Board (91%), Route Optimizer (85%), and Compliance Checklist (77%). They barely touch Financial Reporting (8%) or AI Predictive ETAs (23%). That fits UXR-04 (frontline staff use about 5% of the product and can’t find it) and BUG-2079 (core actions buried under feature additions). So unused enterprise features do sit in the coordinator’s path.

The pivot check matters here, though. My persona is highly active in two features I treated as friction:

Live Dispatch Board (91%). High adoption doesn’t contradict M2 on its own, because “used” is not the same as “trusted.” UXR-02 describes a team that opens the board and still runs live operations in WhatsApp. Adoption data can’t separate the two, so this neither confirms nor refutes the sync problem.
Compliance Checklist (77%). This is the bigger signal. Coordinators use it heavily, it’s an enterprise-grade feature, and my M2 research never mentioned it. High use of an admin feature suggests it’s mandatory, which makes it a candidate burden rather than an ignored one.

Does the 42% scheduling adoption match your M2 moment of misery?

No. Nothing in the M2 dataset (12 UXR notes, 10 bugs) mentions shift scheduling, so I can’t connect the 42% to my moment of misery. It may mean coordinators schedule somewhere else. My M1 hypothesis about spreadsheets could live here, but that’s speculation with no evidence behind it. I’m logging it as an open question, not a finding.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** yes - file daily report loses 82% of coordinators - they don't finish in the product which indicates this work is completed off the platform with incomplete reporting. And assign routes is 2x the benchmark.

One area that wasn't considered is the compliance checks - this is an 11 minute gap, it's the steepest drop as well. Every step after is impacted by this loss.

for the pivot - the primary bottle neck above for compliance is not included in my moment of misery.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Coordinators × Compliance (2.2). I chose it over the lower Reporting score (1.3) because Compliance is the only cell where all three snapshots converge:

Snapshot	Compliance signal
1. Adoption	High (77%)
2. Workflow	Largest time gap (+11.6 min) and steepest drop
3. CSAT	Weak (2.2)

Reporting scores lower, but coordinators barely use the Financial Reporting Suite (8%), so that score is less actionable for this persona.

Coordinators rate Core Dispatch at 4.1, which is green. That directly challenges my M2 framing, which was built on the dispatch board. My M2 dispatcher evidence was only two interviews (UXR-02, UXR-09), and I flagged it as thin at the time. Survey-scale satisfaction with Core Dispatch outweighs two interviews as evidence of where the widespread pain sits. The sync bugs are still Critical (BUG-2044, BUG-2031) and still need fixing. But they look like an engineering-quality track, not the felt pain driving the NPS collapse.

How does the NPS trend justify the urgency of your M1 Problem Hook?

These numbers are the evidence my M1 cold-read said I needed: proof that this is a pattern, not one account’s complaint.

Coordinator NPS fell 30 points, from +18 to −12.
Daily time lost to workarounds rose 3.4×, from about 9 to 31 minutes.
Accounts citing complexity as a churn reason went from 1 of 8 to 4 of 5.

In Module 3 terms, this is a decline, a leak. The experience is getting worse over time, so the job is a fix that restores lost value, which is exactly the “slide to bloated incumbent” the hook described.

Caveats to state in class:

How many customers are in the sample?
The Velocity pilot’s +34% gain was on route assignment, not compliance. It shows speed gains are achievable, but on a different step.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Enterprise ops manager: frontline staff use about 5% of the product and can’t locate that 5% (UXR-04).
Core actions sit two to three levels deep after feature additions (BUG-2079, UXR-11).
Work leaves the product: the WhatsApp group is “the real system” (UXR-02), and drivers text completions instead of logging them (UXR-01).
Gap to acknowledge: M2 has no direct quote about compliance logging.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Compliance logging takes 14.6 minutes vs. a 3-minute benchmark (about 5× longer).
Only 48% of coordinators reach the compliance step, down from 71% at assignment.
Coordinator Compliance CSAT is 2.2/5.
Daily time lost is 31 minutes, coordinator NPS is −12, and 4 of 5 churned accounts cite complexity.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** The live-ops coordinator (dispatcher). Their goal is to run the day’s fleet from RouteLogic without leaving it. The confirmed friction is admin-grade compliance logging in her daily workflow: it’s the largest time sink, the steepest drop-off, and the lowest-rated feature she relies on.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Logging required compliance checks takes coordinators nearly 5× the benchmark time, so a third of them drop out of the in-product workflow at that step and finish the shift elsewhere or not at all.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** 1. Behavior change: more coordinators complete their daily workflow inside RouteLogic instead of abandoning it after assignment.
2. Retention: this targets the complexity-driven churn reason (4 of 5 accounts).
3. Revenue: it protects renewals, because completed workflows feed the reporting managers bought the product for (UXR-10; Manager Reporting CSAT 4.5).
4. This is an optimizing-the-existing bet, so the course says to chase Retention and Conversion.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** The share of coordinators who complete the compliance step in the product rises from 48% to 60%. That is a 25% relative increase, about 85% conversion from the assignment step.

- Supporting diagnostic: median compliance time falls from 14.6 to 7 minutes or less.
- Lagging results to watch, not decide on: Daily Report completion (18%), coordinator NPS, and complexity cited in churn.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Compliance record completeness (the share of required checks logged per shift) must not fall. Faster logging can’t come from skipped checks, because that is the enterprise and regulatory value managers rate at 3.9. Manager Reporting CSAT (4.5) is a secondary guardrail.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 6 weeks across at least 3 pilot accounts, with at least 30 coordinators covering both day and night shifts.

Scale if completion reaches 60% or more and the guardrail holds.
Iterate if completion lands between 52% and 59%.
Stop and investigate if completion is below 52% or record completeness drops at all.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on research showing frontline users can’t find their core 5% under accumulated features (UXR-04, BUG-2079), and workflow data showing compliance logging takes 14.6 minutes vs. a 3-minute benchmark and loses a third of coordinators at that step, I believe that cutting the time and effort it takes coordinators to log required compliance checks will keep more of their daily workflow inside RouteLogic and reduce complexity-driven churn. I’ll measure that as a 25% increase in coordinators completing the compliance step in-product (48% to 60%). I will protect compliance record completeness and make a go/no-go decision after 6 weeks across at least 3 pilot accounts.

Why the pivot:
- No snapshot measures it, Core Dispatch CSAT is 4.1, and the dispatcher evidence was two interviews. The Critical sync bugs remain a must-fix engineering track; they’re just not this hypothesis.
- There’s no qualitative compliance evidence in the M2 dataset. The next research step is contextual inquiry on compliance logging, to separate legally required fields from legacy ones.
- It also loses 23 points (94% to 71%), as many as compliance. I chose compliance because it has the larger relative drop, the largest time gap, and the lowest CSAT. Assignment is a strong candidate for a follow-on bet, and the pilot’s +34% gives it a head start.
- 60% and 7 minutes are judgment-based (roughly halfway to benchmark), not derived from data.
