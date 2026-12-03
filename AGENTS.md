# Agent instructions


## Owner-controlled verification — 2026-12-03
At every new or resumed session, read and follow [Platform AGT-005](https://github.com/drsanti/ternion-platform/blob/main/agents/rules/agent-autonomy.md#agt-005--owner-controlled-verification). The owner directs agents in all `drsanti/ternion-*` repositories not to automatically run test suites or browser/UI checks during ordinary development batches; run them when the owner explicitly requests verification. This later direction supersedes older automatic per-batch execution wording. Report unrun checks honestly, do not ask to test after every batch, and retain mandatory merge/release/security gates.

This pointer does not authorise new product implementation or change repository ownership, licenses, security or release policy. Follow applicable scoped instructions and approved work.
