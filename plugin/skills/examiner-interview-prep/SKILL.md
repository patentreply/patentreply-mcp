---
name: examiner-interview-prep
description: Prepare for a USPTO examiner interview - agenda, proposed amendments, talking points, fallback positions, and the interview agenda paper. Use whenever the user mentions an examiner interview, wants to "call the examiner", asks what to propose in an interview, or wants an interview agenda or summary for a specific application.
---

# Examiner Interview Prep

Produce a one-page agenda the attorney can finalize plus an internal prep memo with fallbacks. Interviews succeed on specificity: a concrete proposed amendment and a crisp reason it distinguishes the art.

For per-ground methodology (frames per statute, matter-specific known issues), call `prosecution_playbook(application_number=..., phase="strategize")` — the grounds it serves come from the actual office action.

## Workflow

1. `oa_response_status`, then `matter_open(scope="response_context")` + `oa_review(scope="issues")` for current posture and the live grounds. `matter_changes` to catch anything filed since last look.
2. Identify the interview objective — pick ONE primary: (a) reach agreement on a proposed amendment, (b) clarify the examiner's claim construction, (c) resolve a §101 framework dispute, or (d) test which reference the examiner considers essential in a §103 combination. Confirm the objective with the user.
3. Build the proposed amendment (if objective (a)): start from the operative text via `claims_get` — if the claim is named for review before filing, read `claims_get(scope="adjudication_packet")` and put the competing texts to the attorney before proposing an amendment against it. Find the narrowest limitation that clears the cited art, with spec support located via `evidence_search(scope="specification")` and pinned to pkb addresses. Prepare one fallback amendment narrower than the primary.
4. Draft talking points per ground: lead with the claim language, then the gap in the reference (verified via `oa_review(scope="citation_audit")` and `evidence_read`), then the proposed resolution. Two to three points max per ground — interviews are 30 minutes.
5. Check examiner context in the record: prior interview summaries in the wrapper (`matter_documents` → `matter_read`), and how this examiner responded to prior arguments in the same case (`oa_review(scope="response_to_arguments")`, `matter_open(scope="history")`).
6. If a durable record is wanted, store the interview strategy as options on the relevant issues in `oa_response_plan` (`set_entry`) so the post-interview response starts from what was actually proposed.
7. Produce two documents, **neither as a .docx** — a filing paper only ever
   comes from a server renderer, so do not build one by hand here.
   - **Interview Agenda**: when the strategy is recorded and the revision
     frozen (`oa_response_plan` `freeze`), take the agenda from
     `oa_response_plan_get(scope="interview_agenda")` — it renders from the
     frozen revision only, is headed DRAFT — ATTORNEY REVIEW REQUIRED, and
     carries the revision's digest. With no frozen revision, write a markdown
     working draft (caption, participants, discussion topics, proposed claim
     amendments marked "proposed — for discussion only") and say it is a
     working draft, not a filing paper.
   - **Prep memo** (internal): fallback positions, concession limits (what NOT to agree to on the call), estoppel risks of each proposed statement, and the walk-away plan (what goes in the written response if no agreement).

## Discipline

- Never propose an amendment in the agenda that the user hasn't approved — the agenda enters the record.
- Flag any talking point that concedes claim scope; the record of the interview summary can create estoppel just like a filed remark.
- Current law in talking points comes from `authority_search` / `authority_read`, never model memory.
- The record is the limit: no art that is not of record, not even as a warning.
