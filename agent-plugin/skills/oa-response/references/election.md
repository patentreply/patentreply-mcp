# Election (restriction / unity of invention)

A restriction / election requirement (CTRS; in a 371 national stage, a
unity-of-invention requirement) is answered by an **election**, not an
amendment and response. `oa_response_status` names the action a
restriction/election requirement and shows the period for reply beside the
mailing date as the action states it — docket it; it is never computed here.

## Review

1. `oa_review(scope="issues")` lists the requirement as the **election
   issue**: the invention groups as the action states them, a partition
   check over the pending claims (unassigned or doubly assigned claims are
   warned, never corrected), the examiner's reasons, and the authorities the
   section cites. `scope="issue"` drills into it.
2. Read the requirement in full (`matter_read scope=paper part=1`) before
   electing — the groups, the reasons, the telephone-election note, the
   rejoinder paragraph.
3. 371 national stage: unity of invention under PCT Rule 13 and 37 CFR
   1.475, 1.499 (MPEP 1893.03(d)). An a posteriori lack-of-unity finding
   states a shared technical feature, maps it to a reference, and may give
   a limitation no weight (intended use, MPEP 2114(II)). A
   special-technical-feature traverse argues, from the record, that the
   shared feature makes a contribution over the cited art — verify the
   mapping with `evidence_read` first.

## Strategy

Record the election on the plan's election entry:
`oa_response_plan action=set_entry` with
`election={elected_groups, elected_claims, withdrawn_claims, traverse,
traversal_reasons, rejoinder_requests, reserve_rights, cancel_nonelected}`
and one election approach: `elect_without_traverse`, `elect_with_traverse`,
`elect_and_amend`. The readable claims fill from the elected group; which
group to elect is the attorney's decision, never the server's.

- **Traverse or not (37 CFR 1.143).** A traverse must distinctly and
  specifically point out the supposed errors in the requirement, or the
  election is treated as an election without traverse; a timely traverse
  at the time of election preserves the right to petition (37 CFR 1.144).
  The server refuses to confirm `traverse=true` with no `traversal_reasons`.
  The reply must be complete even when traversing: elect, and identify the
  claims encompassing the elected invention (MPEP 818, 818.01(a)).
- **Admissions.** Under the action's own warning, evidence or an admission
  that the inventions are obvious variants may be used in a rejection under
  35 U.S.C. 103 of the other invention — traverse on the requirement's
  errors; never concede the art to win the traverse.
- **Rejoinder (MPEP 821.04).** A withdrawn process claim that requires all
  the limitations of an allowable product or apparatus claim is rejoined on
  allowance of that claim. Request rejoinder of each such claim in the
  election (`rejoinder_requests`) and keep or amend the non-elected process
  claims to require the elected claims' limitations during prosecution —
  failure to do so may result in no rejoinder. Candidates are flagged for
  attorney review; the server never classifies them.
- **Divisionals.** 35 U.S.C. 121 shields a divisional filed as a result of
  the requirement from a double-patenting rejection over the parent, and
  the shield is lost where the requirement is withdrawn before the patent
  issues (MPEP 804.01). Reserve the right to pursue the non-elected claims
  in a divisional (`reserve_rights`); leave the non-elected claims withdrawn
  rather than canceled unless the attorney decides otherwise
  (`cancel_nonelected`).

Confirm the revision; approval follows [approval.md](approval.md).

## Draft and assemble

- A traverse is advocacy: draft it with `oa_traversal_set` (`set_entry`
  on the election issue, `disposition=argued`, then `finalize`). An
  election without traverse needs no traversal set.
- A 1.121 listing is filed only when claims are amended, added or
  canceled; `oa_response_document` generates it (`oa_amendment_listing`
  previews it), listing the non-elected claims `(Withdrawn)`. An election
  without amendments files no listing.
  Claim-text review notes name claims under REVIEW BEFORE FILING and never
  block the election.
- `oa_response_document` assembles the **Response to Restriction
  Requirement** from the approved plan's election: election statement,
  claims encompassing the elected invention, withdrawn claims, traversal
  (the finalized traversal set's prose, only when traversing), request for
  rejoinder, reservation of rights, fee authorization, signature.
