---
name: secure-agentic-ai
description: Use when assessing, designing, or implementing security controls for an AI agent, MCP-enabled system, agentic workflow, or LLM-powered application. Covers threat modeling, hardening, security review, and governance against OWASP Agentic AI Top 10 2026, OWASP MCP Top 10 2025, and OWASP LLM Top 10 2025.
license: CC BY-SA 4.0
compatibility: Claude Code, GitHub Copilot (VS Code / Visual Studio 2026+), Microsoft Foundry Agent Service, any agentskills.io-compatible runtime.
---

# Secure Agentic AI

## Overview

Use this skill to help an AI agent harden another agent or AI application. Prefer one combined OWASP lens: use the Agentic Top 10 as the primary operating model for autonomous behavior, use the MCP Top 10 for protocol/tool/context integration risks, and use the LLM Top 10 as the underlying model/application risk vocabulary.

The goal is not only to identify risk. Propose or implement concrete controls that reduce exploitability, add verification, preserve auditability, and fit the platform being reviewed.

## Operating Rules

- Treat the target agent as a security-sensitive system with users, identities, tools, memory, data stores, model calls, policies, logs, and failure modes.
- Separate untrusted content from instructions. Consider user prompts, files, web pages, RAG chunks, tool outputs, logs, emails, tickets, and peer-agent messages attacker-controlled unless proven otherwise.
- Prefer enforceable controls over prompt-only controls. Use prompts for intent and policy expression, but rely on code, policy engines, identity systems, sandboxing, schemas, allowlists, rate limits, reviews, and monitoring for enforcement.
- Minimize agency by default. Reduce tool scope, permissions, autonomy, network reachability, memory persistence, retry loops, and delegated authority until there is a clear need.
- Preserve human accountability. Require explicit human approval for irreversible, high-impact, sensitive, goal-changing, externally visible, or privilege-escalating actions.
- Make recommendations platform-neutral first, then map them to the available implementation surface: code changes, config, policies, workflow design, documentation, tests, or operating procedures.

## Workflow

1. Scope the agent.
   Identify the agent goal, users, trust boundaries, model providers, MCP clients/servers/tools/resources where present, tools/actions, data sources, memory stores, identities, permissions, external integrations, human approval points, deployment context, and logging.

2. Map attack surfaces.
   Cover inputs, integration/processing, and outputs: prompts, uploaded files, retrieval content, MCP resources, tool manifests/schemas, APIs, external agents, tools, code execution, memory, credentials, model calls, generated artifacts, and user-facing recommendations.

3. Classify risks.
   Start with OWASP Agentic AI categories from [owasp-agentic-top10-2026](./references/owasp-agentic-top10-2026.md). Add MCP categories from [owasp-mcp-top10-2025](./references/owasp-mcp-top10-2025.md) when the risk involves MCP clients, servers, tools, resources, schemas, credentials, protocol context, or MCP deployment governance. Cross-map to LLM categories from [owasp-llm-top10-2025](./references/owasp-llm-top10-2025.md) when the vulnerability is rooted in prompt handling, model behavior, RAG, output handling, or consumption.

4. Prioritize by exploit path.
   Rank issues by reachable attacker input, privilege or data exposed, autonomy level, blast radius, detectability, and whether the agent can perform irreversible actions.

5. Harden.
   Use [hardening-playbook](./references/hardening-playbook.md) to propose or implement specific controls. Prefer layered mitigations: input/data handling, tool permissioning, execution sandboxing, identity, memory protection, output validation, human approval, monitoring, and incident response.

6. Verify.
   Add or recommend tests for prompt injection, indirect injection, malicious tool output, privilege boundary abuse, poisoned memory/RAG data, unsafe output handling, runaway loops, and failed approval gates. Include manual adversarial scenarios when automated tests are not possible.

7. Report.
   Use [review-output-templates](./references/review-output-templates.md) for concise, enterprise-friendly outputs with OWASP mapping, severity, exploit scenario, affected surface, remediation, validation, owner, and residual risk.

## Task Modes

### Threat Model

When asked to threat model an agent, produce:

- System summary and assumptions
- Trust boundaries and attacker-controlled inputs
- Agentic attack paths mapped to ASI and LLM categories
- Prioritized hardening backlog
- Test and monitoring plan

### Security Review

When reviewing code, prompts, configs, workflows, or architecture:

- Inspect actual enforcement points, not only instructions.
- Look for paths from untrusted content to model context, tools, credentials, code execution, memory writes, external communication, or user decisions.
- Lead with findings ordered by severity. Include file references when reviewing code.
- Recommend tests or implement them when practical.

### Implementation

When implementing controls:

- Preserve existing architecture and platform conventions.
- Add deterministic guards where possible: schema validation, policy checks, permission checks, safe tool wrappers, deny-by-default routing, size/time budgets, sandbox restrictions, and audit events.
- Avoid relying on hidden system prompts or model self-discipline as the only mitigation.
- Add regression tests for the exploit path being closed.

### Governance

When supporting security teams or non-code agents:

- Translate technical risk into business impact, control requirements, acceptance criteria, and operating procedures.
- Define approval thresholds, ownership, audit evidence, incident response triggers, and measurable security objectives.
- Avoid overstating certainty. Name assumptions and residual risk.

## References

These files use progressive disclosure: load them on demand when your runtime can read bundled skill files (Claude Code, Codex, GitHub Copilot, and Foundry toolbox/MCP delivery all can). If your runtime injects only this SKILL.md body and cannot read the files (for example, Foundry direct-injection mode), treat the Operating Rules, Workflow, and Task Modes above as self-sufficient and proceed without them.

- [owasp-agentic-top10-2026](./references/owasp-agentic-top10-2026.md): primary ASI categories, attack surfaces, and cross-mapping.
- [owasp-mcp-top10-2025](./references/owasp-mcp-top10-2025.md): MCP protocol, tool, context, credential, telemetry, and deployment risks.
- [owasp-llm-top10-2025](./references/owasp-llm-top10-2025.md): LLM categories used as root causes and supporting taxonomy.
- [hardening-playbook](./references/hardening-playbook.md): reusable controls and implementation patterns.
- [review-output-templates](./references/review-output-templates.md): finding, threat model, and backlog templates.

This skill is licensed CC BY-SA 4.0. Its references adapt content from the OWASP Top 10 for Agentic Applications 2026 and the OWASP Top 10 for LLM Applications 2025 (CC BY-SA 4.0, OWASP GenAI Security Project). The OWASP MCP Top 10 2025 (CC BY-NC-SA 4.0) is only cited by category name as fact, not adapted, so no NonCommercial obligation attaches. See LICENSE at the repository root.
