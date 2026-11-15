# Approval

Do not conflate these states:

```
PLAN EDITABLE
      ↓  oa_response_plan action=freeze
PLAN CONFIRMED / IMMUTABLE REVISION
      ↓  oa_response_plan_submit
SUBMITTED FOR APPROVAL (pending request + URL)
      ↓  attorney acts on the PatentReply approval page
ATTORNEY APPROVED (approval node)
      ↑
      └── attorney revisits strategy (set_entry / update_plan /
          withdraw_proposal): server forks a child DRAFT. Prior
          confirm, pending request, and approval are not operative
          for the new revision. Reconfirm, then new approval.
```

A conversational "looks good" must not bypass the approval page.

The approval binds the frozen revision's **content**: the page shows the
revision id, its content digest and the persisted findings (server and
host). The attorney approves over open findings or revises first; which
finding ids were acknowledged is recorded on the approval event, never by
removing a finding from the revision. A revision whose content no longer
matches what was approved cannot draft — `oa_response_document` answers
`PRECONDITION_FAILED` with `approval_digest_mismatch` or
`approval_revision_mismatch`; freeze the current strategy as a new revision
and obtain a new approval.

`oa_response_plan_submit` creates or re-serves the pending request. It never
mints the approval. After the attorney acts, retry confirm: approved returns
`approval_id`; declined means revise and confirm a new revision.

Server state decides whether downstream drafting is permitted. If gates are
on, `oa_traversal_set` / `oa_response_document` return
`PRECONDITION_FAILED` without a valid approval node — follow the recovery
sequence. `oa_amendment_listing` is a read-only preview and is never gated.

See [revision.md](revision.md) for the revisit loop. After any write, call
`oa_response_status`.
