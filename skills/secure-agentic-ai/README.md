# secure-agentic-ai — cross-platform install & compatibility

A single [Agent Skills](https://agentskills.io) (`SKILL.md`) skill that helps an agent threat-model and harden other AI agents against the OWASP Agentic AI Top 10 (2026), OWASP MCP Top 10 (2025), and OWASP LLM Top 10 (2025).

It is authored to the open `SKILL.md` standard, so the **same folder** works unmodified across Claude Code, OpenAI Codex, GitHub Copilot, and Microsoft Foundry Agent Service. Only the install location differs.

## Compatibility matrix

| Platform | Supported | Reference files (`references/*.md`) | Install target |
| --- | --- | --- | --- |
| **Claude Code** | Yes (native) | Loaded on demand (progressive disclosure) | `~/.claude/skills/` (personal) or `.claude/skills/` (project) |
| **OpenAI Codex** | Yes (native; reads `agents/openai.yaml`) | Loaded on demand | `~/.codex/skills/` (personal) or a repo skills directory |
| **GitHub Copilot** (VS Code / Visual Studio 2026+, CLI, cloud agent) | Yes (native) | Loaded on demand | `.github/skills/` (repo) or the Copilot user config dir |
| **Microsoft Foundry Agent Service** | Yes (via Skills API) | On demand in **toolbox/MCP** delivery; **not** auto-loaded in **direct-injection** delivery | Uploaded to the project via the Skills API (ZIP), not a filesystem path |

All four read the same required frontmatter (`name`, `description`). The optional `license` and `compatibility` fields, the `references/` layout, and the `agents/openai.yaml` UI/policy file are all part of, or tolerated by, the shared spec — extra fields are ignored by platforms that don't use them.

## Install

### Claude Code
Copy the `secure-agentic-ai/` folder into your skills directory:

```bash
cp -r secure-agentic-ai ~/.claude/skills/          # personal
# or, to share with a repo:
cp -r secure-agentic-ai <repo>/.claude/skills/      # project
```

### OpenAI Codex
Codex reads `agents/openai.yaml` for the display name, default prompt, and invocation policy.

```bash
cp -r secure-agentic-ai ~/.codex/skills/            # personal
# or commit it under your repo's skills directory to share with the team
```

Invoke explicitly with `$secure-agentic-ai`, or let Codex trigger it implicitly (enabled in `agents/openai.yaml`).

### GitHub Copilot
```bash
cp -r secure-agentic-ai <repo>/.github/skills/      # repo-shared, version-controlled
```
For a global install, place the folder in the Copilot user config skills directory
(`%APPDATA%\github-copilot\skills\` on Windows, `~/.config/github-copilot/skills/` on macOS/Linux).

### Microsoft Foundry Agent Service
Foundry stores skills centrally through the versioned Skills API rather than a local path. Package the folder as a ZIP whose root contains `SKILL.md`, then upload it:

```bash
# from inside the secure-agentic-ai/ folder
zip -r ../secure-agentic-ai.zip .

# upload as a new versioned skill (Azure Developer CLI)
azd ai skill create secure-agentic-ai --file ../secure-agentic-ai.zip --no-prompt
```

You can also upload via the Microsoft Foundry Toolkit for VS Code, the REST API, or the Python/.NET/JS SDKs.

Then deliver it to agents via a **toolbox** — this is the required mode for this skill, because it is the only Foundry delivery mode in which the `references/*.md` files reach the agent:

- **Attach to a toolbox (use this).** Skills surface as [MCP Resources](https://modelcontextprotocol.io/docs/concepts/resources). A client calls `resources/list` at startup (name + description), then `resources/read` to pull the `SKILL.md` body and the `references/*.md` files **on demand** — full progressive disclosure, identical to Claude Code / Codex / Copilot. On-demand reference reading follows the Agent Skills progressive-disclosure pattern ([SEP-2640](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2640)); consuming clients that implement it include GitHub Copilot, Claude Code, and Microsoft's Agent Framework `AgentSkillsProvider` (`AgentSkillsProviderBuilder.UseMcpSkills`).
- **Direct injection — not sufficient for this skill.** Foundry injects only the `SKILL.md` body as system instructions; the `references/*.md` files are **not** loaded. The body is written to stand alone, so the skill still functions, but the full OWASP taxonomies, hardening playbook, and output templates will be missing. Do not use this mode if you need the reference material.

## Validate

Validate frontmatter and naming against the spec before publishing:

```bash
skills-ref validate ./secure-agentic-ai
```

(`skills-ref` is the Agent Skills reference validator: https://github.com/agentskills/agentskills)

## License

CC BY-SA 4.0. See the `LICENSE` at the repository root and the licensing note at the end of `SKILL.md`.
