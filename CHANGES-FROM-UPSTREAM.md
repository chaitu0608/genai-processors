# Changes from upstream

This repository is a copy of **[google-gemini/genai-processors](https://github.com/google-gemini/genai-processors)**, taken at upstream commit [`c995cee65001`](https://github.com/google-gemini/genai-processors/commit/c995cee6500130f8a866567a3afe5b2130d0bd90) (2026-10-15). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **180 files are identical to upstream**.

## Modified (3)

| File | Change |
|---|---|
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |
| `pyproject.toml` | `mcp` capped below 2.0: mcp 2.x renamed `CallToolResult.isError`, which breaks the MCP tools (9 failing tests). Marked inline. |

## Added (6)

| File | Purpose |
|---|---|
| `.claude/skills/genai-processors/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/CODEOWNERS` | Maintainer of this copy. |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (2)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/workflows` | 2 |

## Verify it yourself

```bash
git clone https://github.com/google-gemini/genai-processors.git upstream && git -C upstream checkout c995cee6500130f8a866567a3afe5b2130d0bd90
diff -rq --exclude=.git upstream .
```
