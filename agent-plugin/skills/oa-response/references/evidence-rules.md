# Evidence discipline

## Wrapper evidence

Use `evidence_read` (`scope=passage` for the stored text, `scope=resolve` for a cite as written; `uris[]` / `citations[]` read up to 25 in one call, one row each), `evidence_search` (`scopes[]` searches several slices at once), `matter_read`.

- Canonicalize loose citations before arguing them.
- Prefer exact source text for load-bearing arguments; keep `pkb://` anchors
  in internal drafts (strip them from filing documents).
- Distinguish examiner characterization from what the source actually says.
- Distinguish search inference from verified absence.

Evidence retrieval does not imply user-facing rendering. Verify with the read
tools (`evidence_read`, `claims_get`, `authority_read`), which never render.
`evidence_show`, `claims_show`, and `authority_show` render a viewer on every
call — use them only when the user asked to see that source.

## Legal authority

Use `authority_read` (`scope=resolve` | `text` | `cited_by`; `identifiers[]` reads up to ten in one call) and `authority_search`
(`authority_show` only when the user asks to see the authority).

Do not recite current MPEP or case-law wording from memory when these tools
are available. Grounds record what the examiner *cited* historically; current
law is looked up live.
