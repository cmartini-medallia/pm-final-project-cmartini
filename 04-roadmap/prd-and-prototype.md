# PRD & Prototype Sprint (Module 4)

## Confirm Claude's read, then audit MoSCoW
- **My finalized Must-Haves (after overriding the AI):** 7 must haves is optimistic.

Must	Real cost	Note
#2 Pre-fill from records	Heaviest	Not UI. Mapping each check type to a source record, handling missing and ambiguous data, for the whole recurring set. Plausibly half the budget.
#7 Exception path	Heavier than it looks	A new record state. Touches the compliance record schema, how exceptions surface to managers, and how completeness is computed — i.e. the guardrail itself.
#6 Interruption persistence	Medium, depends on scope	Cheap as in-session state; expensive as true cross-device resume with conflict handling if shift data changed.
#1, #3, #4, #5	One coherent UI piece	Single screen, inline edit, per-check confirm, blocking submit. Irreducible — remove any one and the misery or the guardrail breaks.
- **What I demoted from Must → Should/Won't, and why:** #7 → Should. This is the one I kept coming back to. The decisive argument isn't effort, it's risk: I'd be adding a new state to the exact metric I'm guarding, in the same six weeks I'm measuring it. And the fallback isn't bad — coordinators have no exception path today, and 48% is measured against that. Cutting it doesn't regress the baseline; it just leaves one case unfixed.

#6 → narrow, don't cut. I'm keeping "state survives leaving and returning within the same session" as a Must; it's cheap and interruptions are the defining context. True cross-device/cross-login resume goes to Should.
- **One thing my PRD makes explicit that a vague brief would have missed:** "make compliance logging faster" produces auto-confirmation. It would hit 7 minutes comfortably and quietly destroy the guardrail, because the coordinator never actually attested to anything. The PRD names that trade and refuses it — Decision Log entry 1, FR4, and the hallucination guard, which together make pre-fill propose and never submit. The brief would have optimised the metric by breaking the thing the metric exists to protect.

## Check the prototype before you ship
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** A coordinator can confirm a blank field. On Load securement (check 3) and Damage report (check 7), which have no source record, Confirm still works with the field empty. The PRD said nothing completes without an explicit confirm, but never said a confirm requires a value. That breaks the guardrail: an empty check counts as a completed record. Update to FR4: Confirm is unavailable on an empty field; an empty required check can only be resolved by entering a value or flagging it with a reason.

The PRD contradicted itself on Submit. The Screens table says Submit is "disabled while any required check is unresolved." FR5 and the Smart Behaviors table say tapping Submit blocks and names the first unresolved check. The prototype followed the table, so the button is disabled and the named-reason message can never appear, because a disabled button can't be tapped. Update: Submit stays enabled; tapping it with unresolved checks blocks, scrolls to the first one, and names it. Screen 2 now matches FR5.

A pre-filled value can itself be a compliance problem. Proof-of-delivery completeness pre-fills as "18 of 19 stops," and the coordinator can confirm it like any other row. The PRD never defined what Confirm means: "this value is accurate" or "this check passed." Update: Confirm attests that the value is accurate, not that the check passed. A new Smart Behavior marks rows whose source value shows a shortfall as needing review, and they appear on screen 3 as exceptions alongside flags.

Editing a flagged check leaves the flag in place. The PRD covers editing a confirmed check (it withdraws the attestation) but is silent on flagged ones. Update: an edit on a flagged check clears the flag and returns the row to unconfirmed, the same rule as confirmed rows.
- **My prototype check: GitHub link to 04-roadmap/prototype.html, or a screenshot of the core flow after Download raw file:** https://github.com/cmartini-medallia/pm-final-project-cmartini/blob/main/04-roadmap/prototype.html
