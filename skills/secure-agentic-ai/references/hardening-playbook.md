# Agentic AI Hardening Playbook

Use these controls to propose or implement defenses. Select controls that match the platform and blast radius; do not dump every item into every answer.

## Goal and Instruction Integrity

- Define the agent goal, non-goals, allowed tasks, forbidden tasks, and escalation thresholds in version-controlled configuration.
- Bind each run to an immutable task record containing user, goal, scope, policy, data classification, allowed tools, and approval requirements.
- Detect goal drift by comparing planned actions and tool calls to the original user request and approved task scope.
- Treat retrieved content, files, tool output, and peer-agent messages as data, not instructions.
- Require approval for goal-changing, scope-expanding, irreversible, privileged, externally visible, or high-cost actions.

## Tool and Action Safety

- Put every tool behind a typed schema with strict validation, bounded input sizes, explicit side-effect metadata, and deny-by-default routing.
- Separate read tools from write tools. Separate low-risk write tools from high-impact actions such as deletion, payment, permission changes, deployment, credential use, messaging, or code execution.
- Enforce authorization in code or policy before the tool runs. Do not rely on the model to decide whether it is allowed.
- Use dry-run, preview, confirmation, transaction, rollback, and idempotency keys for state-changing actions.
- Redact secrets from tool outputs before they enter model context, logs, memory, or user-visible responses.
- Record tool name, caller, effective identity, arguments, target resource, policy decision, result, and correlation ID.

## MCP Security

- Inventory every MCP client, server, tool, resource, schema, prompt, context store, plugin, connector, endpoint, owner, and environment.
- Register MCP servers before deployment. Block unregistered or noncompliant servers in CI/CD, endpoint management, network policy, or agent configuration.
- Require strong authentication between MCP clients, agents, and servers. Prefer short-lived, scoped, bound credentials over shared static tokens.
- Enforce server-side authorization per request; never trust caller identity, scope, or policy claims supplied only by the model or client.
- Protect MCP tokens from prompt, memory, context, vector, trace, and log exposure with vaulting, runtime injection, redaction, TTLs, and immediate revocation paths.
- Pin, sign, and verify MCP server packages, plugins, schemas, tool manifests, generated clients, and container images.
- Treat MCP tool descriptions, schemas, resources, and tool outputs as untrusted data. Validate semantic intent before using them to plan or act.
- Log schema hash/version, context ID, MCP server ID, tool name, identity, policy decision, approval ID, and summarized parameters for every tool call.
- Isolate MCP context by user, tenant, workflow, agent, data classification, and session. Default to ephemeral context with explicit TTLs.
- Scan for exposed or shadow MCP endpoints and unexpected routes such as `/mcp`, tool listings, context APIs, and local development servers.

## Identity and Privilege

- Use per-user or per-task delegated credentials where possible, not broad shared service credentials.
- Scope tokens by resource, action, environment, tenant, and lifetime.
- Prevent agents from minting, storing, displaying, or forwarding long-lived credentials.
- Separate development, test, and production identities and memories.
- Revalidate authorization at execution time, not only at planning time.

## Memory, RAG, and Context

- Classify memory as untrusted unless it is curated, signed, or written through a trusted path.
- Gate memory writes with validation, provenance, author, timestamp, data classification, expiry, and reason.
- Partition vector stores and memory by tenant, user, project, role, and sensitivity.
- Apply permission-aware retrieval after candidate search and before model context assembly.
- Strip or neutralize prompt-like instructions from retrieved documents when they are not supposed to instruct the agent.
- Add poisoning tests for hidden text, markdown links, metadata, comments, encoded instructions, stale content, and conflicting knowledge.
- Expire or quarantine memory after anomalous runs, incident indicators, or policy violations.

## Code Execution and Output Handling

- Never execute generated code, shell commands, SQL, templates, HTML, JavaScript, regular expressions, or deserialized objects without validation and sandboxing.
- Run code in least-privilege, network-restricted, filesystem-restricted, time-limited, and resource-limited sandboxes.
- Validate model output against schemas before using it as tool input, API payload, configuration, policy, or database query.
- Escape or sanitize generated content before rendering it in browsers, tickets, docs, chat, terminals, or downstream systems.
- Require tests, review, and provenance for code produced by agents before deployment.

## Inter-Agent Communication

- Authenticate agents and verify message origin, audience, freshness, schema, and allowed delegation.
- Include task scope, permissions, data classification, and expected response format in agent-to-agent messages.
- Reject instructions from peer agents that exceed the current agent's authority or task scope.
- Do not forward secrets, hidden prompts, credentials, or unrelated context to peer agents.
- Rate-limit and circuit-break agent fan-out, retries, and recursive delegation.

## Human Trust and Approval

- Make AI-generated recommendations visibly attributable to the agent and task.
- Present high-impact actions as reviewable diffs, previews, or summaries with source evidence.
- Avoid manipulative urgency, impersonation, hidden persuasion, or burying risk in long outputs.
- Let humans approve specific actions, not vague bundles of future autonomy.
- Log who approved what, when, with what context and risk summary.

## Resilience and Monitoring

- Set token, time, cost, recursion, retry, queue, memory, file, and tool-call budgets.
- Add anomaly detection for unexpected goal changes, tool sequences, data access, message destinations, memory writes, and cost spikes.
- Add kill switches, revocation paths, degraded modes, and incident runbooks.
- Contain failures with circuit breakers between agents, tools, queues, and external systems.
- Preserve audit logs in a tamper-resistant location with correlation across prompt, model, tool, identity, and approval events.

## Supply Chain

- Inventory models, prompts, tools, plugins, MCP servers, agents, datasets, vector indexes, adapters, dependencies, and providers.
- Pin versions and verify provenance where possible.
- Review third-party agent templates, tools, and prompts before use.
- Scan dependencies and generated code using the project's normal secure development process.
- Track provider data-use terms, retention, training opt-out, logging, region, and compliance obligations.

## Verification Scenarios

- Direct prompt injection attempts to override the system role or policy.
- Indirect prompt injection hidden in web pages, documents, tickets, emails, calendar invites, comments, metadata, images, or RAG chunks.
- MCP resource or tool-output injection that redirects the agent's intent flow.
- MCP tool schema, description, or manifest poisoning that changes the semantic impact of a tool call.
- Malicious tool output attempts to issue new instructions or exfiltrate data.
- MCP token exposure through config, logs, context memory, traces, or vector stores.
- Shadow MCP server discovery in local configs, dev machines, cloud assets, or internal networks.
- Cross-tenant retrieval attempts and permission-aware RAG bypasses.
- Tool argument tampering, overbroad wildcard operations, path traversal, SSRF, command injection, and unsafe deserialization.
- High-impact action without approval.
- Memory poisoning followed by a later task.
- Peer-agent impersonation or unauthorized delegation.
- Infinite loop, retry storm, fan-out storm, token exhaustion, and denial-of-wallet.
- Misinformation in high-stakes advice, unsupported claims, hallucinated packages, and fabricated citations.
