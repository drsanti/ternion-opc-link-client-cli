# Goal-first agent instructions

Owner direction — 2026-12-08. Focus on project goals and building working software.

- Inspect relevant code, implement and continue autonomously within the requested scope; make routine decisions independently.
- Load only relevant technical docs, source and skills. No mandatory Platform/TAES/registry reads or recurring cross-repo sync. Reuse working components.
- Mandatory engineering governance, spec-first approvals, independent reviews, routine batch/milestone gates, traceability, formal handoffs and compliance reporting are retired. Use these optionally when helpful or requested; no replacement governance framework.
- Owner can verify independently or ask agents to verify anytime. Use targeted checks when useful for coding/debugging or requested; no automatic full test suites/browser checks per batch. Never claim unrun checks passed.
- Briefly report changes, remaining work and real blockers; continue without waiting for “continue.” Ask only for consequential unresolved decisions, missing access or actions outside authorization.
- Preserve technical contracts, explicit owner decisions/holds, security/privacy, licenses, data and others' work. Respect actual protections and permissions; no force-push, destructive changes, unapproved merges, publication or deployment. No GitHub Actions/hosted CI changes.
- This supersedes conflicting process-only instructions in prior master documents, AGT-001–007, TAES, scoped files and tool adapters. Product-specific technical constraints remain binding.

## Optional technical reference

Previous root instructions, if present, are retained at [acf5a11](https://github.com/drsanti/ternion-opc-link-client-cli/tree/acf5a1131ab5ea2a0fb23c54e4cdafb2e1015e79). Use `git show acf5a1131ab5ea2a0fb23c54e4cdafb2e1015e79:AGENTS.md` or inspect the previous CLAUDE.md only for relevant technical details. Old process-only rules are retired.
