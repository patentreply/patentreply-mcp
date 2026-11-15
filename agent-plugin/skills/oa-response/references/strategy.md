# Strategy

The model develops strategy. `oa_response_plan` **persists** it. The tool is
not the attorney reasoning engine.

`oa_response_plan action=open` creates the plan (one unplanned entry per live
issue) or reconciles the existing draft, and mints the plan handle. It is a
write. To re-read the plan, its proposals, or its revision history without
writing, call `oa_response_plan_get` (`scope=head`, `scope=revisions`, `scope=revision`).

For each live issue, record a disposition (`traverse`, `amend`,
`traverse_and_amend`, `address_objection`, `moot_by_amendment`,
`concede_cancel`, `concede_rewrite`, `request_interview`,
`preserve_for_appeal`, `other`). Silence is not a strategy.

For each proposed amendment record purpose, spec support (`pkb://`), base
claim version, scope cost, and estoppel implications. Ask whether a
less-narrow amendment exists.

Nonstatutory double patenting: identify the examiner's ODP position (which
claims of which reference patent or application) and whether it is
provisional (a pending application; a provisional ODP rejection that is the
only remaining rejection has its own withdrawal rules). Traverse when the
claims are not an obvious variant (one-way vs two-way test where
applicable); a terminal disclaimer is one option, never the default — weigh
the common-ownership requirement, the enforceability clause and the term
consequence (including any interaction with patent term adjustment) from
current authority through `authority_read`, never from memory; consider
deferring ODP while the substantive rejections are resolved and which
application in the family should carry a disclaimer. Never turn ODP
analysis into a search for unrelated patents. Every objection and §112(d)
defect gets a disposition too — conceded, corrected or argued — so Assemble
covers it.

Procedural choices are not only after-final: on a non-final action consider
an examiner interview before filing, an early amendment discussion, or a
continuation to preserve broader scope — record the choice as the
revision's `vehicle` and `procedural_actions`. An interview is a
first-class strategy where it could clarify the examiner's interpretation,
identify allowable subject matter, resolve a misreading of cited art,
narrow a §101/§112 disagreement, test a proposed amendment, or avoid
RCE/appeal expense. A draft interview agenda comes from a FROZEN revision:
`oa_response_plan_get(scope="interview_agenda")` renders it as DRAFT —
ATTORNEY REVIEW REQUIRED with the source revision id and content digest; it
needs no attorney approval, mints no node, advances nothing, and never
authorizes contacting the examiner.

After a final, choose the vehicle before any drafting (37 CFR 1.116
after-final response, examiner interview, RCE, notice of appeal, pre-appeal
brief request, continuation). When an **advisory action** answers the
after-final reply, `oa_response_status` names it and whether the amendment
will be entered (`prosecution.advisory.entry`): re-select the vehicle — RCE
with the amendment, appeal on the claims as they stand (ask whether the
advisory says the amendment would be entered for purposes of appeal),
pre-appeal brief request, a further 1.116 submission, or an interview. Obtain
the entry standards (37 CFR 1.116) and the after-final timing provisions
(MPEP 706.07(f)) through `authority_read`, never from memory, and apply the
timing conditionally against the record's dates. Fees are verified from the
current USPTO fee schedule, which the server does not serve: say that an RCE
or a continuation carries fee consequences; never state an amount. An
**ex parte Quayle** action closes prosecution on the merits: formal matters
only, no substantive strategy.

For a second or later action, read `oa_review(scope="response_to_arguments")`
first: the examiner's treatment of the prior response, the prior arguments
with their text, the interview summaries of record (load-bearing when the
strategy turns on what was agreed), and the potentially limiting statements
— surfaced for the attorney, never adjudicated as a disclaimer. Pair each
prior argument with the examiner's treatment before planning the same ground
again.

Record the context the approver needs on the revision with
`oa_response_plan action=update_plan`: `client_objectives` as the attorney
stated them (never inferred — when unknown, state the assumptions and the
tradeoffs), the response `vehicle` with its rationale (non-final response,
after-final, RCE, appeal, pre-appeal request, continuation; procedural
actions such as an interview or a terminal disclaimer), and the `docket` slot
(the operative deadline as the attorney entered or verified it; a calculated
date is never verified). Per entry, `set_entry`'s `rationale` carries the
examiner's position, why the disposition is preferred, the claim-scope
implication and the prosecution-history consequence. Every one of these is
part of the revision's content digest and is shown at approval.

When every live issue has a selected disposition, freeze the revision with
`oa_response_plan action=freeze`. That makes the revision **immutable** and
writes the server's quality findings on it — placeholder or duplicate
rationale, an unexplained `other`, a traverse with no argument, an amendment
with no support, missing objectives, vehicle or docket — together with its
content digest. It does **not** approve the plan. Read the findings; revise
before submitting when they name substance. Qualitative concerns of your
own (an argument that misses the examiner's reasoning, an unjustified
narrowing) go on the revision as `host_findings` so the approver sees them.

Confirm is not the end of strategy work. If the attorney later revisits a
disposition or amendment, the server forks a child draft — see
[revision.md](revision.md). After that write, `oa_response_status` is the
live position.

See [approval.md](approval.md).
