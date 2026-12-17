---
description: "Draft the office action response for a matter"
argument-hint: "[application number, or omit to use the matter open in this conversation]"
---

Application: the number given with this shortcut (if none was given, use the matter already open in this conversation; if none, ask).

Use the oa-response skill (the oa-response-drafting skill is a wrapper for it). Call `oa_response_status` for the server-derived workflow position. Use `prosecution_playbook` for phase methodology. Confirm the matter is compiled and audited, tell me once about any claim that needs a review before filing, review the OA, persist a response plan (`oa_response_plan` `set_entry` drafts; `freeze` freezes a revision — that is not my approval), then `oa_response_plan_submit` so I can sign off on the PatentReply approval page. If I later change strategy, fork a new draft (`set_entry` / `update_plan` / `withdraw_proposal`), retire stale proposals with `supersedes` or `withdraw_proposal`, freeze and submit again, and wait for a new approval — do not draft from the old one. Draft the Remarks (`oa_traversal_set`) only after approval. Assemble with `oa_response_document` — never host-roll a Word file.
