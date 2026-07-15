# Review Output Templates

Use these shapes for concise enterprise-ready outputs. Adapt the tone and detail to the user's request.

## Finding

```markdown
**[Severity] Title**
OWASP: ASIxx - Name; MCPxx:2025 - Name; LLMxx:2025 - Name
Surface: prompt | MCP | tool | identity | memory | RAG | inter-agent | code execution | human approval | monitoring | supply chain

Issue:
What is wrong and where it appears.

Exploit path:
How attacker-controlled input or a failure mode reaches an unsafe action, data exposure, or decision.

Impact:
What data, privileges, users, systems, costs, or decisions are affected.

Remediation:
Specific implementation or process changes.

Verification:
Test, review step, log query, red-team prompt, or acceptance criterion that proves the fix.

Residual risk:
What remains after remediation, if material.
```

## Threat Model Summary

```markdown
**System**
Agent purpose, users, model/provider, tools, memory/RAG, identities, deployment context.

**Trust Boundaries**
Boundary | Untrusted input | Sensitive asset | Enforcement point

**MCP Surfaces**
Client/server/tool/resource/schema/context/logging surfaces, if applicable.

**Top Risks**
Severity | OWASP | Attack path | Recommended control | Owner

**Required Controls**
Control | Applies to | Implementation surface | Verification

**Open Assumptions**
Unknowns that affect risk or design.
```

## Hardening Backlog

```markdown
| Priority | Control | OWASP Mapping | Acceptance Criteria |
|---|---|---|---|
| P0 | Block high-impact tool execution without approval | ASI02, ASI03, LLM06 | Policy denies execution unless approval record is present and scoped to exact action. |
```

## Implementation Review Checklist

- Are untrusted inputs labeled and separated from instructions?
- Are tool arguments schema-validated and policy-authorized?
- Are MCP servers registered, authenticated, authorized, monitored, and free of shadow deployments?
- Are MCP tool descriptions, schemas, manifests, resources, and outputs treated as untrusted and pinned or verified where possible?
- Are credentials scoped, short-lived, and unavailable to model output?
- Are memory and RAG writes controlled by provenance, permission, and expiry?
- Are generated outputs validated before execution, rendering, storage, or forwarding?
- Are high-impact actions previewed and approved by a human?
- Are model, tool, identity, approval, and memory events logged with correlation IDs?
- Are budgets and circuit breakers enforced for loops, retries, cost, tokens, and fan-out?
- Are supply chain components inventoried, pinned, reviewed, and monitored?
- Are adversarial tests present for the most likely exploit paths?
