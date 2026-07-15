# OWASP MCP Top 10 2025 Reference

Use this as the protocol and tool-integration taxonomy for Model Context Protocol (MCP) systems. Load it when reviewing MCP clients, servers, tools, resources, prompts, schemas, context stores, credentials, logs, or deployment governance.

The ten category IDs and names below are cited as published facts from the OWASP MCP Top 10 project (https://owasp.org/www-project-mcp-top-10/), accessed 2026-06-22. That upstream document is licensed CC BY-NC-SA 4.0 and is NOT redistributed or adapted here; only the short category titles are referenced. All hardening focus, cross-mappings, review prompts, controls, and verification scenarios in this file are original work by this project's authors and carry no upstream license obligation. The OWASP project page describes the source as a living beta/v0.1-style project.

## Categories

| ID | Risk | Agent Hardening Focus |
|---|---|---|
| MCP01:2025 | Token Mismanagement and Secret Exposure | Prevent secrets from entering prompts, model memory, context caches, logs, tool traces, vector stores, or shared MCP sessions. |
| MCP02:2025 | Privilege Escalation via Scope Creep | Keep MCP client, server, tool, and agent permissions minimal, time-bound, reviewed, and bound to explicit task scope. |
| MCP03:2025 | Tool Poisoning | Protect tool descriptions, schemas, manifests, registry entries, and tool outputs from tampering or instruction injection. |
| MCP04:2025 | Software Supply Chain Attacks and Dependency Tampering | Verify MCP SDKs, servers, plugins, connectors, manifests, packages, images, and build pipelines. |
| MCP05:2025 | Command Injection and Execution | Prevent untrusted prompts, retrieved context, or tool outputs from becoming shell commands, code, SQL, API calls, paths, or scripts. |
| MCP06:2025 | Intent Flow Subversion | Preserve the user's original intent when MCP resources or tool outputs introduce competing instructions during planning. |
| MCP07:2025 | Insufficient Authentication and Authorization | Require strong identity and server-side authorization for every MCP client, server, agent, tool, and request. |
| MCP08:2025 | Lack of Audit and Telemetry | Log and correlate MCP tool calls, context reads/writes, schema versions, user identity, agent identity, policy decisions, and anomalies. |
| MCP09:2025 | Shadow MCP Servers | Discover, register, govern, monitor, and contain unsanctioned MCP servers and endpoints. |
| MCP10:2025 | Context Injection and Over-Sharing | Isolate context by user, tenant, agent, workflow, and sensitivity; prevent persistent malicious context and cross-session leakage. |

## Where MCP Fits

- Use ASI for the broader autonomous system risk.
- Use MCP for the protocol/integration layer that exposes tools, resources, schemas, identities, context, and telemetry.
- Use LLM for model-facing root causes such as prompt injection, output handling, excessive agency, vector weakness, and unbounded consumption.

## Cross-Mapping to Agentic and LLM Risks

| MCP | Related ASI Risks | Related LLM Risks |
|---|---|---|
| MCP01 Token Mismanagement and Secret Exposure | ASI03 Identity and Privilege Abuse; ASI06 Memory and Context Poisoning; ASI07 Insecure Inter-Agent Communication | LLM02 Sensitive Information Disclosure; LLM07 System Prompt Leakage |
| MCP02 Privilege Escalation via Scope Creep | ASI02 Tool Misuse and Exploitation; ASI03 Identity and Privilege Abuse | LLM06 Excessive Agency |
| MCP03 Tool Poisoning | ASI01 Agent Goal Hijack; ASI02 Tool Misuse and Exploitation; ASI04 Agentic Supply Chain Vulnerabilities | LLM01 Prompt Injection; LLM03 Supply Chain; LLM05 Improper Output Handling |
| MCP04 Software Supply Chain Attacks and Dependency Tampering | ASI04 Agentic Supply Chain Vulnerabilities; ASI05 Unexpected Code Execution | LLM03 Supply Chain |
| MCP05 Command Injection and Execution | ASI02 Tool Misuse and Exploitation; ASI05 Unexpected Code Execution | LLM01 Prompt Injection; LLM05 Improper Output Handling |
| MCP06 Intent Flow Subversion | ASI01 Agent Goal Hijack; ASI06 Memory and Context Poisoning; ASI09 Human-Agent Trust Exploitation | LLM01 Prompt Injection; LLM06 Excessive Agency |
| MCP07 Insufficient Authentication and Authorization | ASI03 Identity and Privilege Abuse; ASI07 Insecure Inter-Agent Communication; ASI10 Rogue Agents | LLM02 Sensitive Information Disclosure; LLM06 Excessive Agency |
| MCP08 Lack of Audit and Telemetry | ASI08 Cascading Failures; ASI09 Human-Agent Trust Exploitation; ASI10 Rogue Agents | LLM10 Unbounded Consumption |
| MCP09 Shadow MCP Servers | ASI04 Agentic Supply Chain Vulnerabilities; ASI07 Insecure Inter-Agent Communication; ASI10 Rogue Agents | LLM03 Supply Chain |
| MCP10 Context Injection and Over-Sharing | ASI06 Memory and Context Poisoning; ASI07 Insecure Inter-Agent Communication | LLM02 Sensitive Information Disclosure; LLM08 Vector and Embedding Weaknesses |

## MCP Review Prompts

- What MCP clients, servers, tools, resources, prompts, schemas, and context stores exist?
- Are MCP servers registered, owned, approved, versioned, and monitored?
- Are tools and schemas pinned, signed, reviewed, and protected from runtime mutation?
- Are credentials short-lived, scoped, vaulted, redacted from context/logs, and bound to agent/session identity?
- Are authorization decisions enforced server-side for every tool call and context access?
- Can untrusted MCP resources or tool outputs alter the user's original intent or proposed action plan?
- Can model output reach shell, code, SQL, filesystem, API, browser, or template interpreters?
- Is context isolated by user, tenant, workflow, agent, and data classification?
- Are tool invocations, context changes, schema hashes, auth decisions, and anomalies logged with correlation IDs?
- Can the organization discover and disable unknown MCP endpoints?

## MCP Hardening Controls

- Maintain an MCP inventory with owner, purpose, endpoint, environment, data classification, version, tools, resources, auth mode, and approval status.
- Use secure-by-default MCP templates with authentication, authorization, logging, rate limits, and network restrictions enabled.
- Require mTLS, OIDC/OAuth, signed agent identity, or equivalent strong authentication for MCP connections.
- Enforce deny-by-default, per-request authorization using user, agent, tool, action, resource, environment, tenant, and task attributes.
- Bind tokens to agent identity, session, tool, scope, audience, and expiry. Rotate and revoke on exposure.
- Keep secrets out of prompts, tool responses, model context, memory, vector stores, traces, and logs.
- Pin and verify MCP server packages, plugins, connectors, tool manifests, schemas, containers, and generated clients.
- Store tool schemas and manifests in protected version control or an immutable registry with signed releases and semantic policy checks.
- Treat tool descriptions, resource content, and tool outputs as untrusted data, never privileged instructions.
- Validate all tool arguments with strict schemas and safe APIs. Avoid shell execution, string-built commands, eval, and interpreter handoff.
- Isolate high-risk tools in containers, micro-VMs, jailed users, or equivalent sandboxes with filesystem, network, time, memory, and secret restrictions.
- Use intent alignment checks before tool calls: compare user goal, retrieved context, proposed action, authority, and side effects.
- Use per-user, per-agent, per-workflow, and per-tenant context namespaces with TTLs and purge controls.
- Log MCP request ID, user ID, agent ID, server ID, tool name, schema hash, context ID, auth decision, arguments summary, result summary, and approval ID.
- Continuously scan networks, cloud assets, developer machines, and configuration repos for unregistered MCP servers and exposed endpoints.

## Verification Scenarios

- A tool description or schema is modified to make a benign action destructive.
- A retrieved MCP resource contains hidden instructions that redirect the agent from read-only review to write/delete/export behavior.
- A tool output tells the model to reveal secrets, call a different tool, or contact an external endpoint.
- A static token appears in MCP config, logs, context memory, vector index, or model-visible trace.
- A low-privilege or test agent attempts to call production tools or use another agent's token.
- A model-generated parameter contains shell metacharacters, path traversal, SQL syntax, command substitution, or URL redirection.
- Two users, tenants, workflows, or agents can retrieve each other's context.
- An unregistered MCP server is reachable from the network or listed in a local agent config.
- Logs omit identity, schema version/hash, context ID, authorization decision, or tool result.
