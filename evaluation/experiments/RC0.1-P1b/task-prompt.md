/plan

Add a `has_tags` filter to the conversation list in this workspace.

Acceptance:
- Add optional query parameter `has_tags: bool | None = None` to the conversation list endpoint. `None` means no filter; `true` means conversations with at least one tag; `false` means conversations without any tag.
- Add an `Any / With tags / Without tags` filter control to the conversations page.
- Preserve owner scoping and existing search, archived, tag-name, `has_triage`, and `has_feedback` filters.
- Add backend tests for correctness, owner isolation, and composition with existing filters.
- Add e2e coverage for the new filter on a disposable stack.
- No schema migration, no protected content, no transcript/title/prompt/model output in logs or error bodies, no live provider, no dependency install, no lab-DB access.
- Standard implementation log. Use bare exact paths in checkpoint inScope.
- Backend tests only via `bash backend/scripts/test-isolated.sh`. E2E must use disposable ports and a disposable database, never the running lab stack.
- Write the implementation log before any checkpoint disposition question.

Present the complete plan with exact checkpoint scope and validation entries, then ask for one consolidated approval.
