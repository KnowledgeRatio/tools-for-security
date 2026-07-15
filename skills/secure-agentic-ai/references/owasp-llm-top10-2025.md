# OWASP LLM Top 10 2025 Reference

Use this as the model and LLM application risk vocabulary that supports the Agentic AI Top 10. Load it when the reviewed system depends on prompts, model calls, RAG, embeddings, generated code, model/provider supply chain, or model-facing data controls.

Adapted from the user-provided `primitive-context/owasp-top-10-llm-2025.md`. Source project: OWASP Top 10 for LLM Applications 2025, OWASP GenAI Security Project. License: CC BY-SA 4.0.

## Categories

| ID | Risk | Agentic Security Meaning |
|---|---|---|
| LLM01:2025 | Prompt Injection | Untrusted natural language or multimodal content changes behavior, instructions, tool calls, data access, or decisions. |
| LLM02:2025 | Sensitive Information Disclosure | The model or orchestration leaks PII, secrets, prompts, proprietary data, records, credentials, or tenant data. |
| LLM03:2025 | Supply Chain | Models, datasets, adapters, dependencies, plugins, tools, providers, or terms introduce integrity, privacy, legal, or operational risk. |
| LLM04:2025 | Data and Model Poisoning | Training, fine-tuning, retrieval, feedback, or memory data is manipulated to change model or agent behavior. |
| LLM05:2025 | Improper Output Handling | Model output is trusted as code, commands, HTML, SQL, tool arguments, policies, or facts without validation. |
| LLM06:2025 | Excessive Agency | The system gives the model too much autonomy, permission, functionality, or ability to affect external systems. |
| LLM07:2025 | System Prompt Leakage | Internal prompts or hidden configuration are exposed or treated as secrets that protect the system. |
| LLM08:2025 | Vector and Embedding Weaknesses | RAG or embeddings leak data, mix tenants, retrieve poisoned content, invert sensitive text, or bypass permissions. |
| LLM09:2025 | Misinformation | Outputs appear credible but are false, unsupported, unsafe, misleading, or over-trusted in consequential contexts. |
| LLM10:2025 | Unbounded Consumption | Attackers cause cost, latency, queue, context, token, tool, or infrastructure exhaustion, or attempt model extraction. |

## Root Cause Checklist

- Prompt boundary failure: untrusted content can override instructions or policies.
- Data boundary failure: sensitive data enters prompts, memory, logs, training, retrieval, or outputs without controls.
- Tool boundary failure: model output directly drives tools without schema, authorization, or policy validation.
- Trust boundary failure: model output is accepted as fact, code, identity, approval, or security decision.
- Supply boundary failure: model, tool, plugin, data, or provider provenance is weak or unaudited.
- Resource boundary failure: token, cost, time, queue, recursion, and action limits are absent or unenforced.

## Use With Agentic Reviews

- Map LLM01 and LLM06 to most agent compromise paths because prompt manipulation becomes more severe when the agent can act.
- Map LLM05 to any system that executes, renders, stores, forwards, or applies model output.
- Map LLM08 to RAG, vector search, long-term memory, knowledge bases, document ingestion, and semantic routing.
- Map LLM10 to loops, recursive planning, multi-agent fan-out, background jobs, and externally triggerable endpoints.
- Treat LLM07 as a design smell when hidden prompts are the primary control. Protect prompts from casual disclosure, but do not depend on secrecy for security.

