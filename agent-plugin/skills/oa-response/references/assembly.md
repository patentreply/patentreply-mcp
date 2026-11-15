# Assembly

When the user asks how assembly works (“walk me through assembling…”,
“how do I assemble”), explain this phase even if `oa_response_status` is
not `assemble`. Live phase is a gate on **calling** `oa_response_document`,
not on explaining the methodology.

**How assembly works**

1. Confirmed plan revision (immutable) + attorney approval node.
2. Finalized Remarks traversal set (`oa_traversal_set`). The verified §1.121
   listing is generated and persisted by `oa_response_document` itself from
   the approved proposals (`oa_amendment_listing` only previews it). An arguments-only reply (no amendment
   proposal on the approved revision: a response that only traverses, a 1.116
   arguments-only reply, a Pre-Appeal Brief Request for Review) needs no
   listing — the document binds the approval and the finalized traversal set
   alone and renders Remarks only (`RESPONSE UNDER 37 C.F.R. § 1.111/1.116`),
   or a Pre-Appeal Brief Request for Review with `vehicle=pre_appeal_request`
   (arguments only, filed with the notice of appeal, five pages at most —
   MPEP 1204.02).
3. Caption/signature metadata from the attorney (name + registration
   number); docket number / deposit account / extension only if applicable.
4. Call `oa_response_document` — it combines those approved artifacts into
   the filing-ready DOCX (claims listing, Remarks, signature block).
   Server-side generation only.
5. Never silently substitute another response-plan revision.
6. Treat server artifact provenance as authoritative.

**Execution constraint:** if live phase is earlier than `assemble`, say so
after the methodology. Do not replace the assemble walkthrough with “the
immediate next step is to open the plan.”

The server rejects assembly from stale or incomplete workflow state.
Do not host-roll Word. If the tool is unavailable, stop and say so; produce
markdown only with a `NOT A FILING DOCUMENT` banner.
Do not fetch 37 CFR 1.121 from the public web when this file or
`prosecution_playbook(phase=assemble)` already supplied the rule.
