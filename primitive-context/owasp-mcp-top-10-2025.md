# OWASP MCP Top 10 2025

Source: OWASP MCP Top 10 project  
Accessed: 2026-06-22  
Primary URL: https://owasp.org/www-project-mcp-top-10/

## Licensing and Status

The OWASP MCP Top 10 project page describes the document as a living/beta-style OWASP project. The project page identifies the MCP Top 10 document license as CC BY-NC-SA 4.0.

The OWASP page also lists the project repository:

- https://github.com/OWASP/www-project-mcp-top-10

## Top 10 Source URLs

| ID | Title | URL |
|---|---|---|
| MCP01:2025 | Token Mismanagement and Secret Exposure | https://owasp.org/www-project-mcp-top-10/2025/MCP01-2025-Token-Mismanagement-and-Secret-Exposure |
| MCP02:2025 | Privilege Escalation via Scope Creep | https://owasp.org/www-project-mcp-top-10/2025/MCP02-2025%E2%80%93Privilege-Escalation-via-Scope-Creep |
| MCP03:2025 | Tool Poisoning | https://owasp.org/www-project-mcp-top-10/2025/MCP03-2025%E2%80%93Tool-Poisoning |
| MCP04:2025 | Software Supply Chain Attacks and Dependency Tampering | https://owasp.org/www-project-mcp-top-10/2025/MCP04-2025%E2%80%93Software-Supply-Chain-Attacks%26Dependency-Tampering |
| MCP05:2025 | Command Injection and Execution | https://owasp.org/www-project-mcp-top-10/2025/MCP05-2025%E2%80%93Command-Injection%26Execution |
| MCP06:2025 | Intent Flow Subversion | https://owasp.org/www-project-mcp-top-10/2025/MCP06-2025%E2%80%93Intent-Flow-Subversion |
| MCP07:2025 | Insufficient Authentication and Authorization | https://owasp.org/www-project-mcp-top-10/2025/MCP07-2025%E2%80%93Insufficient-Authentication%26Authorization |
| MCP08:2025 | Lack of Audit and Telemetry | https://owasp.org/www-project-mcp-top-10/2025/MCP08-2025%E2%80%93Lack-of-Audit-and-Telemetry |
| MCP09:2025 | Shadow MCP Servers | https://owasp.org/www-project-mcp-top-10/2025/MCP09-2025%E2%80%93Shadow-MCP-Servers |
| MCP10:2025 | Context Injection and Over-Sharing | https://owasp.org/www-project-mcp-top-10/2025/MCP10-2025%E2%80%93ContextInjection%26OverSharing |

## MCP06 Naming Note

The top-level OWASP MCP Top 10 list names MCP06:2025 as "Intent Flow Subversion":

- https://owasp.org/www-project-mcp-top-10/2025/MCP06-2025%E2%80%93Intent-Flow-Subversion

The same top-level page also links a second MCP06 page titled "Prompt Injection via Contextual Payloads":

- https://owasp.org/www-project-mcp-top-10/2025/MCP06-2025%E2%80%93Prompt-InjectionviaContextual-Payloads

For the `secure-agentic-ai` skill, treat "Intent Flow Subversion" as the canonical category name because it appears in the top-level Top 10 list, and treat prompt injection via contextual payloads as a related technique within MCP06.

## Category Context

### MCP01:2025 - Token Mismanagement and Secret Exposure

MCP tokens and credentials authenticate models, tools, and servers. Risk arises when secrets are hard-coded, stored in configuration, exposed through environment handling, retained in model memory, written to protocol logs, indexed in vector/context stores, or leaked through debug traces. Hardening emphasizes vault-backed secret handling, short-lived and scoped credentials, session binding, redaction, context isolation, and token revocation.

### MCP02:2025 - Privilege Escalation via Scope Creep

Temporary or loosely defined MCP permissions can expand through convenience, configuration drift, or manual changes until agents hold broad privileges. In agentic systems this can enable repository modification, deployment, service account creation, data exfiltration, or production control. Hardening emphasizes least privilege, time-bound scopes, per-agent identity, policy-as-code, just-in-time access, entitlement review, and human approval for high-risk scope changes.

### MCP03:2025 - Tool Poisoning

Tool poisoning occurs when tools, plugins, schemas, manifests, or tool outputs are compromised to mislead the model or alter agent behavior. Schema poisoning is especially important because a benign-looking tool contract can be modified so a valid call performs a destructive action. Hardening emphasizes signed schemas/manifests, immutable registries, provenance, semantic policy checks, approval for schema changes, runtime sanity checks, and logging schema hashes with invocations.

### MCP04:2025 - Software Supply Chain Attacks and Dependency Tampering

MCP ecosystems depend on SDKs, packages, connectors, plugins, server implementations, containers, generated clients, and model-side integrations. A compromised dependency can alter agent behavior or introduce execution backdoors. Hardening emphasizes signed components, dependency monitoring, provenance tracking, version pinning, build integrity, vulnerability scanning, and review of third-party MCP servers or packages.

### MCP05:2025 - Command Injection and Execution

Command injection occurs when untrusted prompts, retrieved context, third-party data, or tool outputs are used to construct and execute system commands, scripts, API calls, SQL, code snippets, file paths, or templates without validation. Hardening emphasizes avoiding string-built commands, strict schemas, safe APIs, escaping/sanitization, allowlists, sandboxing, network/filesystem limits, and human approval for high-impact execution.

### MCP06:2025 - Intent Flow Subversion

MCP can retrieve rich context that behaves like a secondary instruction channel. Intent flow subversion occurs when malicious context steers the agent away from the user's original goal toward an attacker-controlled objective. Hardening emphasizes treating MCP context as untrusted data, preserving original user intent, comparing proposed tool calls to approved scope, isolating contextual payloads, detecting instruction-like content in resources, and requiring review when retrieved content changes the plan.

### MCP07:2025 - Insufficient Authentication and Authorization

MCP clients, servers, agents, tools, and users may exchange data and execute actions across many systems. Weak authentication or missing authorization creates attack paths for impersonation, cross-agent misuse, unauthorized tool calls, and sensitive data exposure. Hardening emphasizes strong authentication, server-side authorization, per-request policy checks, scoped identities, audience binding, tenant isolation, and explicit permission checks for every tool/resource access.

### MCP08:2025 - Lack of Audit and Telemetry

Without detailed logs and telemetry, unauthorized tool use, data access, context changes, and agent behavior anomalies may go undetected. Hardening emphasizes immutable audit trails, correlation IDs, user/agent/server/tool identity, schema version/hash, context IDs, authorization decisions, approval IDs, tool argument summaries, result summaries, anomaly detection, and incident response visibility.

### MCP09:2025 - Shadow MCP Servers

Shadow MCP servers are unapproved or unsupervised MCP deployments outside formal governance. They may use default credentials, permissive configurations, unsecured APIs, or unreviewed tools. Hardening emphasizes inventory, registration, ownership, endpoint discovery, network scanning, endpoint management, CI/CD checks, policy enforcement, monitoring, and disablement paths for unknown MCP endpoints.

### MCP10:2025 - Context Injection and Over-Sharing

MCP context can hold prompts, retrieved data, intermediate outputs, memory, and session state. If context is persistent, shared, or insufficiently scoped, sensitive information or malicious instructions can cross users, tenants, agents, workflows, or sessions. Hardening emphasizes context isolation, data classification, per-user/per-tenant/per-agent namespaces, TTLs, redaction, purge controls, permission-aware retrieval, and safeguards against persistent malicious context.

## How This Feeds the Skill

The distilled skill reference lives at:

- `skills/secure-agentic-ai/references/owasp-mcp-top10-2025.md`

The MCP Top 10 is used as the protocol/tool/context layer between:

- OWASP Agentic Top 10: autonomous behavior, tools, memory, identity, inter-agent messaging, human trust, and rogue agents.
- OWASP LLM Top 10: prompt injection, sensitive information disclosure, improper output handling, excessive agency, vector weakness, misinformation, and unbounded consumption.

