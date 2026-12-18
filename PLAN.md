# Plan: GH-600 practice set 1

52 questions in the real-exam layout: 42 standalone questions grouped by domain in table order, then one case study (Aldermere Payments) with 10 consecutive questions (Q43-Q52). Domain counts include the case-study questions.

## Counts

| Domain | Weight | Target | Standalone | Case study | Total |
|---|---|---|---|---|---|
| Prepare agent architecture and SDLC processes | 15-20% | 9 | 7 | 2 | 9 |
| Implement tool use and environment interaction | 20-25% | 12 | 10 | 2 | 12 |
| Manage memory, state, and execution | 10-15% | 6 | 5 | 1 | 6 |
| Perform evaluation, error analysis, and tuning | 15-20% | 9 | 7 | 2 | 9 |
| Orchestrate multi-agent coordination | 15-20% | 9 | 7 | 2 | 9 |
| Implement guardrails and accountability | 10-15% | 7 | 6 | 1 | 7 |

Question types: fill-blank 5, matching 5, multi 8, ordering 4, single 30.

## Questions

Exhibit column: y means the question shows a YAML or log (or JSON) exhibit in `exhibits` or in a question-level `tabs` array.

| Q# | Domain | Skill | Type | Exhibit | Source doc (under docs `content/`) |
|---|---|---|---|---|---|
| 1 | Prepare agent architecture and SDLC processes | Decide which development steps agents should do | single | n | about-github-agentic-workflows.md |
| 2 | Prepare agent architecture and SDLC processes | Define an agent's inputs, outputs and success criteria | single | n | get-the-best-results.md |
| 3 | Prepare agent architecture and SDLC processes | Keep planning, reasoning and action separate; structured plan | fill-blank | y (YAML) | custom-agents-configuration.md; implementation-planner.md |
| 4 | Prepare agent architecture and SDLC processes | Validate plans; block actions until the plan has been approved | ordering | n | autopilot.md |
| 5 | Prepare agent architecture and SDLC processes | Have agents produce artifacts inspectable in normal dev tools | multi | n | risks-and-mitigations.md |
| 6 | Prepare agent architecture and SDLC processes | Decide how much autonomy to give, including guardrails | matching | n | about-automation-rationale-and-approvals.md |
| 7 | Prepare agent architecture and SDLC processes | Let humans step in without slowing delivery | single | n | manage-and-track-agents.md |
| 8 | Implement tool use and environment interaction | Run an agent from a CI workflow (GitHub Actions) | fill-blank | y (YAML) | use-copilot-cli-in-actions.md |
| 9 | Implement tool use and environment interaction | MCP: add a server as an agent tool | single | n | configure-mcp-servers.md; mcp.md |
| 10 | Implement tool use and environment interaction | MCP allow lists | multi | y (JSON) | configure-enterprise-allowlist.md |
| 11 | Implement tool use and environment interaction | Configure tools and tool permissions | matching | n | allowing-tools.md |
| 12 | Implement tool use and environment interaction | Handle constraints specific to each environment | single | y (YAML) | customize-the-agent-environment.md |
| 13 | Implement tool use and environment interaction | Handle constraints specific to each environment | multi | y (YAML) | customize-the-agent-environment.md |
| 14 | Implement tool use and environment interaction | Error handling, retries, rollbacks, escalation paths | single | n | troubleshoot-cloud-agent.md |
| 15 | Implement tool use and environment interaction | Handle constraints specific to each environment | single | n | customize-the-agent-environment.md |
| 16 | Implement tool use and environment interaction | Assess the context an agent runs in; limit its scope to one repo | single | n | configure-mcp-servers.md; mcp.md |
| 17 | Implement tool use and environment interaction | MCP: add a server as an agent tool | ordering | n | configure-mcp-servers.md |
| 18 | Manage memory, state, and execution | Rules for when memory expires, is pruned or is reset | single | n | copilot-memory.md |
| 19 | Manage memory, state, and execution | Choose short-term, long-term or external memory; keep memory to what the task needs | multi | n | copilot-memory.md |
| 20 | Manage memory, state, and execution | Keep memory and state consistent across tools; avoid conflicting or stale context | single | n | copilot-memory.md |
| 21 | Manage memory, state, and execution | Spot and correct drift during long runs | single | n | context-management.md |
| 22 | Manage memory, state, and execution | Record progress and decisions as lasting artifacts | fill-blank | y (YAML) | store-and-share-data.md |
| 23 | Perform evaluation, error analysis, and tuning | Generate signals with automated scanning tools | multi | n | risks-and-mitigations.md; configuring-agent-settings.md |
| 24 | Perform evaluation, error analysis, and tuning | Sort root causes into reasoning errors, tool misuse, or context and environment problems | single | y (log/JSON) | troubleshoot-cloud-agent.md; customize-the-firewall.md |
| 25 | Perform evaluation, error analysis, and tuning | Tune by revising instructions, workflows or constraints, and tool access | single | y (log/JSON) | configure-mcp-servers.md; mcp.md |
| 26 | Perform evaluation, error analysis, and tuning | Tune by revising instructions, workflows or constraints | single | y (log/JSON) | troubleshoot-cloud-agent.md; get-the-best-results.md |
| 27 | Perform evaluation, error analysis, and tuning | Find failures from logs, plans, traces, outputs and workflow artifacts | ordering | n | re-run-workflows-and-jobs.md; enable-debug-logging.md |
| 28 | Perform evaluation, error analysis, and tuning | Find failures from logs, plans, traces, outputs and workflow artifacts | matching | n | troubleshoot-cloud-agent.md |
| 29 | Perform evaluation, error analysis, and tuning | Qualitative and quantitative signals for judging agents | matching | n | manage-and-track-agents.md; agentic-audit-log-events.md |
| 30 | Orchestrate multi-agent coordination | Use an orchestration pattern; isolate agents so they can run in parallel | single | n | delegating-and-parallelizing-work-with-agents.md |
| 31 | Orchestrate multi-agent coordination | Use an orchestration pattern; isolate agents so they can run in parallel | single | n | cli-command-reference.md |
| 32 | Orchestrate multi-agent coordination | Spot and resolve conflicts: overlapping changes, duplicated work | fill-blank | y (YAML) | workflow-syntax.md#concurrency; control-workflow-concurrency.md |
| 33 | Orchestrate multi-agent coordination | Record decisions and handoffs between agents; analyze what happened afterward | matching | n | hooks-reference.md |
| 34 | Orchestrate multi-agent coordination | Manage agent lifecycles: add, update or replace agents without disrupting workflows | single | n | custom-agents-configuration.md |
| 35 | Orchestrate multi-agent coordination | Manage agent lifecycles: add, update or replace agents | ordering | n | test-custom-agents.md |
| 36 | Orchestrate multi-agent coordination | Observe multiple agents through logs, artifacts and signals | single | n | agent-session-filters.md; monitor-agentic-activity.md |
| 37 | Implement guardrails and accountability | Least privilege: limit permissions and where agents can run | fill-blank | y (YAML) | oidc-in-cloud-providers.md; oidc.md |
| 38 | Implement guardrails and accountability | Least privilege: limit permissions and where agents can run | single | y (YAML) | workflow-syntax.md#permissions |
| 39 | Implement guardrails and accountability | Least privilege: limit permissions and where agents can run | single | n | workflow-syntax.md#how-permissions-are-calculated-for-a-workflow-job |
| 40 | Implement guardrails and accountability | Block actions that break security, compliance or responsible AI policy | single | y (log/JSON) | hooks-reference.md; hooks.md |
| 41 | Implement guardrails and accountability | Skip approvals that don't really reduce risk | single | n | about-automation-rationale-and-approvals.md; risks-and-mitigations.md |
| 42 | Implement guardrails and accountability | Block actions that break security, compliance or responsible AI policy | single | n | enterprise-managed-settings.md |
| 43 | Prepare agent architecture and SDLC processes | Decide which development steps agents should do | multi (case study) | n | get-the-best-results.md |
| 44 | Prepare agent architecture and SDLC processes | Validate plans; block actions until the plan has been checked and approved | single (case study) | n | research-plan-iterate.md |
| 45 | Implement tool use and environment interaction | Run an agent from a CI workflow (GitHub Actions) | single (case study) | y (YAML) | use-copilot-cli-in-actions.md; copilot-cli-in-github-actions.md |
| 46 | Implement tool use and environment interaction | MCP registries; MCP allow lists | single (case study) | n | configure-enterprise-allowlist.md |
| 47 | Manage memory, state, and execution | Keep memory and state consistent across tools and environments; avoid stale context | single (case study) | n | copilot-memory.md |
| 48 | Perform evaluation, error analysis, and tuning | Find failures from logs, plans, traces, outputs and workflow artifacts | single (case study) | n | customize-the-agent-environment.md; configure-secrets-and-variables.md |
| 49 | Perform evaluation, error analysis, and tuning | Generate signals with automated scanning tools | multi (case study) | n | build-guardrails.md |
| 50 | Orchestrate multi-agent coordination | Spot and resolve conflicts: overlapping changes, duplicated work, contradictory outputs | single (case study) | n | delegating-and-parallelizing-work-with-agents.md; MS Learn (theory) |
| 51 | Orchestrate multi-agent coordination | Observe multiple agents through logs, artifacts and signals; keep the audit trail | multi (case study) | n | agentic-audit-log-events.md; review-audit-logs.md |
| 52 | Implement guardrails and accountability | Require explicit approval for irreversible or compliance-sensitive changes | single (case study) | n | deployments-and-environments.md |

## Notes

- Facts were verified against the local GitHub Docs snapshot (commit 39be701, 2026-12-17). Microsoft Learn is used only as a second link for Q50 (conflict resolution between agents), where the answer is also defensible from the delegation doc's guidance on independent tasks and clear boundaries.
- Case-study questions put their own YAML in a question-level `tabs` array (Q45), because the player ignores `exhibits` on case-study questions.
- Avoided on purpose: the retired `infer` field, prices and credit amounts, Edit mode, Spark, and the `plans.md` Free-plan contradiction.
