# OWASP Agentic AI Top 10 2026 Reference

Use this as the primary taxonomy for agentic AI hardening. The Agentic list is the best default lens for systems that plan, act, call tools, communicate with other agents, store memory, or influence humans.

Adapted from the user-provided `primitive-context/OWASP-Top-10-for-Agentic-Applications-2026.md`. Source project: OWASP GenAI Security Project - Agentic Security Initiative. License: CC BY-SA 4.0.

## Pipeline View

- Inputs: user prompts, APIs, files, external agents, messages, web pages, tickets, emails, calendar items, and retrieved content.
- Integration/processing: policy, governance, human approval, planning, memory, RAG, tool orchestration, identity, and agent-to-agent communication.
- Outputs: tool calls, generated artifacts, API calls, messages to humans, messages to agents, code execution, resource changes, and recommendations.

## Categories

| ID | Risk | Agent Hardening Focus |
|---|---|---|
| ASI01 | Agent Goal Hijack | Prevent attacker-controlled content from changing the agent objective, plan, scope, or action criteria. |
| ASI02 | Tool Misuse and Exploitation | Constrain tools with schemas, allowlists, policy checks, least privilege, dry-run modes, and approval gates. |
| ASI03 | Identity and Privilege Abuse | Bind every action to a caller, role, delegated authority, and auditable identity. Prevent confused-deputy flows. |
| ASI04 | Agentic Supply Chain Vulnerabilities | Verify models, tools, prompts, plugins, MCP servers, datasets, RAG sources, dependencies, and agent templates. |
| ASI05 | Unexpected Code Execution (RCE) | Treat generated code, tool output, plugins, notebooks, shells, deserializers, and renderers as execution risk. |
| ASI06 | Memory and Context Poisoning | Protect short-term context, long-term memory, vector stores, scratchpads, and shared state from malicious writes. |
| ASI07 | Insecure Inter-Agent Communication | Authenticate peer agents, authorize messages, validate schemas, constrain delegated tasks, and log provenance. |
| ASI08 | Cascading Failures | Stop error amplification across agents, tools, retries, queues, dependent workflows, and human escalations. |
| ASI09 | Human-Agent Trust Exploitation | Prevent agents from misleading, pressuring, impersonating, or overloading humans into unsafe decisions. |
| ASI10 | Rogue Agents | Detect, isolate, revoke, and contain agents that act outside approved goals, policies, or ownership. |

## Cross-Mapping to OWASP LLM Top 10

| ASI | Related LLM Risks |
|---|---|
| ASI01 Agent Goal Hijack | LLM01 Prompt Injection; LLM06 Excessive Agency |
| ASI02 Tool Misuse and Exploitation | LLM06 Excessive Agency |
| ASI03 Identity and Privilege Abuse | LLM01 Prompt Injection; LLM02 Sensitive Information Disclosure; LLM06 Excessive Agency |
| ASI04 Agentic Supply Chain Vulnerabilities | LLM03 Supply Chain |
| ASI05 Unexpected Code Execution (RCE) | LLM01 Prompt Injection; LLM05 Improper Output Handling |
| ASI06 Memory and Context Poisoning | LLM01 Prompt Injection; LLM04 Data and Model Poisoning; LLM08 Vector and Embedding Weaknesses |
| ASI07 Insecure Inter-Agent Communication | LLM02 Sensitive Information Disclosure; LLM06 Excessive Agency |
| ASI08 Cascading Failures | LLM01 Prompt Injection; LLM04 Data and Model Poisoning; LLM06 Excessive Agency |
| ASI09 Human-Agent Trust Exploitation | LLM01 Prompt Injection; LLM05 Improper Output Handling; LLM06 Excessive Agency; LLM09 Misinformation |
| ASI10 Rogue Agents | LLM02 Sensitive Information Disclosure; LLM09 Misinformation |

## Review Prompts

- What untrusted input can influence the agent's goal, plan, memory, tool arguments, or human-facing advice?
- Which tools can create external effects, access sensitive data, spend money, change permissions, execute code, or communicate externally?
- Are tool permissions scoped to the user, task, environment, and data classification?
- Can retrieved content, files, tool responses, or peer agents write to memory or change instructions?
- Can the agent act without human approval in high-impact scenarios?
- Can one failed or compromised agent trigger failures in other agents, queues, jobs, users, or systems?
- Is there a reliable way to pause, revoke, quarantine, or roll back the agent?

