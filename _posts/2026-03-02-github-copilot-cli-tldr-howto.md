---
layout: post
title: "GitHub Copilot CLI: Senior Developer Reference"
date: 2026-03-02 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github, copilot, cli, ai, agents, automation, governance]
excerpt: "A reference-style guide for senior developers using Copilot CLI (GA). Focus on agent runtime architecture, composition patterns, autopilot mode, memory, programmatic automation, and team-scale governance."
---

## Introduction

GitHub Copilot CLI [went GA on February 25, 2026](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/) and is available with all Copilot plans, subject to the [Copilot CLI policy](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli) for organization-issued access. It is an agent runtime, not a chatbot. If you are a senior engineer evaluating it for org-scale use or building automation around it, skip the marketing sprints and learn the actual surface: modes, tool governance, composition model, memory, and how subagents work.

This is reference material for staff and principal engineers who ship code at scale and care about reproducibility, audit trails, and control.

> **Updated November 2026:** The CLI has moved fast since GA. This revision updates models and billing (AI Credits replaced premium requests), the settings file (`~/.copilot/settings.json`), hook locations, custom agent frontmatter, plugin install syntax, Copilot Memory retention, keyboard shortcuts, and MCP policy support, and adds commands that shipped after GA. The authoritative list of commands and flags is the [GitHub Copilot CLI command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference).

<!-- more -->

## The Architecture You Need to Understand

Copilot CLI runs an agentic loop: sense, plan, execute, iterate. You interact with it through two interfaces (interactive and programmatic) and you can customize behavior through a layered composition model: instructions, skills, agents, hooks, MCP servers, and plugins.

The power is not in asking it questions. The power is in delegating work while keeping governance sane.

## Modes and Entry Points

### Interactive mode

```bash
copilot
```

Default loop mode: ask, review, approve/reject, iterate. Press `Shift+Tab` to cycle between three modes:

1. **Standard mode** (default): Execute immediately, asking for approval on tool use.
2. **[Plan mode](https://docs.github.com/en/copilot/how-tos/copilot-cli/cli-best-practices#2-plan-before-you-code)**: Copilot analyzes your request, asks clarifying questions, and builds a structured implementation plan before writing code. Review and approve the plan, then watch it execute.
3. **[Autopilot mode](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/use-autopilot-mode)**: Copilot works fully autonomously, executing tools, running commands, and iterating without stopping for approval. When prompted, choose a permission level for the session.

### Programmatic mode

```bash
copilot -p "your task here" [approval flags]
```

Single-shot execution. The agent completes the task and exits. Useful for CI pipelines, scripts, or workflows.

For autopilot in programmatic mode:

```bash
copilot --autopilot --yolo --max-autopilot-continues 10 \
  -p "Run the full test suite, fix any failures, and commit"
```

### Piping

```bash
./generate-options.sh | copilot
```

Script outputs options, `copilot` consumes them. Enables complex automation patterns.

### Background delegation

Prefix a prompt with `&` or use `/delegate` to push work to Copilot cloud agent (formerly called Copilot coding agent):

```text
& complete the API integration tests and fix any failing edge cases
/delegate complete the API integration tests and fix any failing edge cases
```

Copilot commits unstaged changes as a checkpoint, creates a branch, opens a draft PR, and works in the background. Use `/resume` to switch between local and remote cloud agent sessions.

### Session resume

Pick up where you left off:

```bash
copilot --resume    # Select from previous sessions (local and remote)
copilot --continue  # Resume the most recently closed local session
```

Inside an interactive session, use `/resume` to browse and resume any session, including Copilot cloud agent sessions running on GitHub.

## Approval and Permission Model

This is the security model. Understand it before deploying.

### Per-invocation approvals

Default behavior in interactive mode. The agent asks before using tools that modify or execute. You have three choices per request:

```
1. Yes (this command only)
2. Yes, and approve TOOL for the rest of this session
3. No, and tell Copilot what to do differently (Esc)
```

Choosing option 2 for a tool family (like `shell`) grants broad permission for that tool class in the current session only.

### [Headless approval flags](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli#setting-allowed-tools)

`--allow-all-tools`
: The agent can use any tool without asking. High risk.

`--allow-tool 'shell(git)'`
: Allow specific tools. Combine multiple times.

`--allow-tool 'shell'`
: Allow all shell commands.

`--allow-tool 'write'`
: Allow all file modifications.

`--allow-tool 'MCP_SERVER_NAME'`
: Allow tools from a specific MCP server.

`--deny-tool 'shell(rm)'`
: Deny specific tools. Takes precedence over allow flags.

### Real-world pattern for automation

```bash
copilot -p "Revert the last commit and push the branch" \
  --allow-all-tools \
  --deny-tool 'shell(rm)' \
  --deny-tool 'shell(git push --force)'
```

This approves everything except destructive commands. Safer than yolo-mode, still risky. Test in containers first.

Interactively, `/permissions [default|assisted|allow-all|show]` is now the canonical way to switch permission modes (`/allow-all` and `/yolo` remain as aliases). The CLI also ships a `/sandbox` command that restricts filesystem and network access for the session, which is a much better default for unattended runs than trusting `--deny-tool` patterns alone.

## The Composition Model: How to Reach Team Scale

This is where Copilot CLI goes from personal productivity to org-level tool.

### Layer 1: [Custom Instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions)

Files in default search paths:
- `.github/copilot-instructions.md` ([repository-wide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions#repository-wide-custom-instructions))
- `.github/instructions/**/*.instructions.md` ([path-specific](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions#creating-path-specific-custom-instructions))
- `AGENTS.md` ([agent instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions#agent-instructions))
- `$HOME/.copilot/copilot-instructions.md` ([user-level](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions#local-instructions))

Use for persistent, always-on guidance: coding standards, repo conventions, team preferences. All instruction files now merge instead of using priority fallback.

Skip loading them with `--no-custom-instructions`. Use `/init` to auto-generate instructions tailored to your project.

**When to use**: You want defaults to apply across all sessions.

**When not to use**: You have workflow-specific or high-volume instructions. Use skills instead.

### Layer 2: [Skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)

Discrete, reusable playbooks for specific tasks. A skill is minimally a Markdown file with instructions; it can optionally include scripts, configs, or resources in a directory.

Discovery and invocation:

```text
/skills list                  # List all available skills
/SkillName do-something      # Invoke skill directly
```

Copilot CLI also auto-invokes relevant skills when it detects a matching task. Skills load from `.github/skills/`, `.claude/skills/`, or `.agents/skills/` in the repo and `~/.copilot/skills/` or `~/.agents/skills/` for personal skills. Outside a session, `copilot skill list|add|remove|enable|disable` manages them for scripting.

**When to use**: You need a repeatable workflow (release notes, docs checks, code review criteria) that isn't always relevant. Skills are loaded on-demand.

**When not to use**: You want always-on behavior. Use custom instructions.

### Layer 3: [Custom Agents](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli)

Specialized personas defined in `.agent.md` files ([configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration)) with YAML frontmatter:
- A description and expertise area
- Tool permission constraints (which tools it can use)
- Optional MCP server access
- Optional invocation controls: `disable-model-invocation: true` stops Copilot from auto-selecting the agent, and `user-invocable: false` hides it from manual selection. The older `infer` field is retired; auto-selection is now the default unless you opt out.

Copilot CLI ships with **built-in agents** that it auto-delegates to:

| Agent | Purpose |
|---|---|
| **Explore** | Fast codebase analysis without polluting main context |
| **Task** | Runs builds and tests; brief summaries on success, full output on failure |
| **General-purpose** | Complex, multi-step tasks with full toolset in a separate context |
| **Code-review** | Reviews changes, surfaces genuine issues, minimizes noise |
| **Plan** | Implementation planning and scoping |

Multiple built-in agents can run in parallel.

Define your own at three levels:

| Scope | Location | Applies to |
|---|---|---|
| [User](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli#creating-a-custom-agent) | `~/.copilot/agents/` | All projects |
| [Repository](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli#creating-a-custom-agent) | `.github/agents/` | Current project |
| [Org/Enterprise](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents) | `.github-private` repository | All projects in the org/enterprise |

The CLI also reads `.claude/agents/` in the repo and `agents/` inside installed plugins. When two agents share an ID, the CLI uses the first one it loads, in this order: user (`~/.copilot/agents/`), project (`.github/agents/`, then `.claude/agents/`), directories added with `/add-dir`, plugins, and finally remote org or enterprise agents. See [Custom agent locations](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference).

Invoke custom agents three ways:

```bash
# Interactive: browse available agents
/agent

# Natural language (Copilot infers the agent)
Use the refactoring agent to refactor this code block

# Explicit CLI flag
copilot --agent=refactor-agent --prompt "Refactor this code block"
```

**When to use**: You need a specialist role with constrained permissions (security auditor, release manager, frontend reviewer).

**When not to use**: You just need guidance text (skills are simpler) or the default agent already works well.

### Layer 4: [Hooks](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-hooks)

Programmable lifecycle events that execute shell commands:

- `preToolUse` / `postToolUse`: Before/after any tool runs
- `userPromptSubmitted`: When user submits input
- `sessionStart` / `sessionEnd`: Session lifecycle
- `errorOccurred`: On errors
- `agentStop`: When main agent completes
- `subagentStop`: When subagent finishes
- `permissionRequest`: When a tool permission prompt would be shown (can approve or deny)
- `notification`: When the CLI surfaces a notification

Hook files are JSON (`"version": 1`) and load from several places:

- Repository: `.github/hooks/*.json`
- User: `~/.copilot/hooks/*.json` (or `$COPILOT_HOME/hooks/`)
- Inline `hooks` blocks in `.github/copilot/settings.json`, `.github/copilot/settings.local.json`, or `~/.copilot/settings.json`
- Installed plugins
- Machine-wide policy hooks deployed by admins, which load first and can't be turned off with `disableAllHooks`

The CLI no longer reads hooks from `~/.copilot/config.json`. Copilot cloud agent only sees `.github/hooks/*.json` from the cloned repo. Hooks can be shell commands, HTTP calls (HTTPS required for `preToolUse` and `permissionRequest`), or prompt hooks on `sessionStart`. See the [hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference).

**Use case examples**:
- Enforce guardrails: block file edits to protected paths unless a ticket ID is mentioned
- Log every tool invocation to an audit sink
- Validate tool output before returning to the user
- Auto-retry on specific errors with capped retry count

**When to use**: You need enforced policy, not just suggestions. Hooks are where guardrails become real.

### Layer 5: [MCP Servers](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)

The [Model Context Protocol](https://docs.github.com/en/copilot/concepts/customizations/mcp). Adds external data sources and tools.

GitHub always includes the GitHub MCP server by default. You can add:
- Custom internal services (ticketing, incident management, knowledge bases)
- Public MCP servers (calendar, email, databases)

Manage them inside interactive mode:

```text
/mcp               # Open the MCP server list
/mcp add           # Form to add a server
/mcp search        # Search the configured registry
```

Or from the shell, outside a session:

```bash
copilot mcp list
copilot mcp add --transport http internal-docs https://mcp.example.com/mcp
copilot mcp disable internal-docs
```

Server configs are stored in `~/.copilot/mcp-config.json` (or under `$COPILOT_HOME`). Use `--additional-mcp-config` to add servers for a single run.

**Discovery and enforcement are separate.** A configured registry is a [discovery source](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers). For enforcement, GitHub recommends [enterprise-managed MCP allowlists and denylists](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist) instead of the preview registry restriction. Built-in default servers are exempt from those lists.

**When to use**: Built-in tools (read, write, shell, git) are insufficient. You need integration with external systems.

### Layer 6: [Plugins](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing)

Distributable packages that bundle customizations: skills, agents, hooks, MCP configs, LSP configs. Single installation unit.

```text
/plugin                                   # Dashboard: installed, online, marketplace views
/plugin marketplace browse awesome-copilot
/plugin install PLUGIN-NAME@awesome-copilot
/plugin list
/plugin update PLUGIN-NAME
/plugin uninstall PLUGIN-NAME
```

`/plugin install` also accepts a GitHub repository, git URL, or local path. The same operations are available from the shell with `copilot plugin ...` (for example, `copilot plugin install database-data-management@awesome-copilot`).

Copilot CLI ships with the `awesome-copilot` marketplace registered by default. Add your own with `/plugin marketplace add SOURCE`. Admins can also assign plugins to teams as defaults or enforce them through managed settings, in which case users can't disable them locally. ([Finding and installing plugins](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing))

**When to use**: You want to ship a team-wide customization bundle without manual copy/paste.

## Delegation and Subagents

When you ask Copilot CLI to do complex work, it can spin up subagents:

- **For codebase exploration**: Map dependencies, find endpoints, model the structure
- **For builds/tests**: Run a test suite, parse failures, report
- **For code review**: Analyze staged changes, find issues
- **For multi-step features**: Implement across files, test, commit
- **For custom agents**: Copilot may auto-delegate matching work to your custom agents unless the agent sets `disable-model-invocation: true`

Each subagent has its own context window, so it doesn't bloat the main session. Multiple built-in agents can [run in parallel](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents), and `/fleet [PROMPT]` explicitly fans a task out to parallel subagents. `/tasks` shows what's running. This is where the tool shifts from chatbot to actual system.

### Steering while thinking

You can interact with Copilot while it's processing:

- **Enqueue messages**: Send follow-up prompts to steer direction or queue additional instructions for after the current response.
- **Inline rejection feedback**: When you reject a tool permission request, provide inline feedback so Copilot can adapt without stopping entirely.

## Context Management for Long Sessions

### Auto-compaction

When your conversation token usage approaches 95% of the limit, Copilot automatically compresses history in the background without stopping you.

### Manual control

```text
/context          # Show context window usage and visualization
/compact          # Force compression; optionally add focus, e.g. /compact focus on the auth module
/usage            # Session metrics, including per-model tokens and AI Credits consumed
```

This enables virtually infinite sessions. Useful for multi-day tasks or CI jobs that run for hours.

### [Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)

Copilot Memory is a persistent knowledge system. As Copilot works, it stores two kinds of memories:

- **Repository-level facts**: conventions, architectural decisions, build and test commands. Shared with collaborators, created by users with write access, and used only in that repository.
- **User-level preferences**: how you like to work, actions that need your approval, and reusable workflows. They follow you across repositories.

Memories:

- Persist across sessions and expire after 90 days without reinforcement by default. Enterprise and org owners can set repository-fact retention anywhere from 7 to 180 days.
- Are validated against the current codebase before use (stale memories are ignored)
- Are shared across Copilot surfaces (CLI, cloud agent, code review, the Copilot app, and more)
- Can be imported in bulk with `copilot memories import FILE` (use `--dry-run` to validate first)

This means if Copilot cloud agent discovers how your repo handles database connections, Copilot code review can later apply that knowledge to spot inconsistencies in a PR.

Whether Memory is used depends on enterprise, organization, repository, and personal settings, plus a local CLI setting. Repository owners can review and delete repository facts, and users can review their own preferences in personal settings.

**When to use**: You want Copilot to learn your codebase over time without maintaining elaborate custom instruction files.

**When not to use**: You need deterministic, version-controlled behavior. Use custom instructions instead.

## Review, Diff, and Undo

GA added dedicated workflows for reviewing and reverting changes:

| Command | Description |
|---|---|
| `/diff` | Review all session changes with syntax-highlighted inline diffs. Add line-specific comments as structured feedback. Toggle between session changes and branch diffs. |
| `/review` | Analyze staged or unstaged code changes for a quick sanity check before committing. |
| `/rewind` (or `/undo`) | Roll the session back to an earlier user turn, choosing either conversation only or conversation plus file changes. |
| `/rubber-duck` | Ask a separate agent for a second opinion on a plan, code, or tests. |

Note that `Esc`-`Esc` no longer rewinds. Pressing `Esc` twice now interrupts the running turn.

## Prompt Helpers

### File references

Use `@` followed by a relative path to include a file's contents as context:

```text
Explain @config/ci/ci-required-checks.yml
Fix the bug in @src/app.js
```

Tab-completion works on file paths.

### Direct shell execution

Prefix with `!` to run shell commands directly, without a model call:

```text
!git clone https://github.com/github/copilot-cli
!npm test
```

### Reasoning visibility

Press `Ctrl+T` to expand or collapse the model's reasoning in responses.

### Longer prompts

Press `Ctrl+G` (or `Ctrl+X` then `e`) to open your `$EDITOR` for composing multi-line prompts. `Shift+Enter` or `Alt+Enter` inserts a newline in place.

### Working directory management

```text
/add-dir /path/to/directory    # Add a trusted directory mid-session
/cd /path/to/directory         # Switch working directory without restarting
```

## Programmatic Integration: CI, Webhooks, Automation

### In CI pipelines

```bash
#!/bin/bash
copilot -p "Run tests, report coverage" \
  --allow-tool 'shell(npm)' \
  --allow-tool 'shell(git)' \
  --deny-tool 'shell(git push)' \
  --allow-tool 'write'
```

For fully autonomous CI runs:

```bash
copilot --autopilot --yolo --max-autopilot-continues 10 \
  -p "Run the full test suite and fix any failures"
```

### Error handling

Combine with exit codes and conditional logic:

```bash
if copilot -p "Does this PR pass security checks?" --allow-tool 'shell'; then
  echo "Security checks passed"
else
  echo "Security issue detected"
  exit 1
fi
```

### Via ACP (Agent Client Protocol)

Copilot CLI runs an ACP server, so compatible tools, IDEs, and automation systems can invoke it as an agent. See the [Copilot CLI ACP reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/acp-server).

### Dynamic workflows

`copilot workflow run WORKFLOW-NAME` runs an existing dynamic workflow directly, without a chat prompt, and waits for it to finish. It's a cleaner fit for scheduled jobs than wrapping a long `-p` prompt. See the [command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference).

## [Trusted Directories](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli#setting-trusted-directories) and Risk Mitigation

**Treat trusted directories seriously.** You should only launch `copilot` from directories you trust.

Do not:
- Launch from your home directory
- Launch in directories with executables you can't verify
- Launch in directories with sensitive data you don't want modified

On first launch, you'll confirm trust. Scoping is heuristic; GitHub does not guarantee files outside trusted directories are protected.

**For higher-risk automation**, run Copilot CLI in a restricted environment: container, VM, or isolated system with tight file permissions and network policy. This confines blast radius if something goes wrong.

## Team Rollout Pattern (Conservative to Bold)

### Phase 1: Baseline

- Install `copilot` locally with default settings
- Test in interactive mode with manual approvals
- Use only built-in tools and the `/review` command
- Monitor token and AI Credit usage with `/usage`

### Phase 2: Lightweight Governance

- Add custom instructions (coding standards, test requirements)
- Run `/init` to bootstrap repo-specific instructions
- Create one skill for a high-value workflow (e.g., release notes)
- Enable Copilot Memory for persistent codebase learning
- Still use manual approvals

### Phase 3: Specialist Delegation

- Create a custom agent with constrained tools (e.g., read-only security auditor)
- Write a specific `description` so Copilot auto-delegates security reviews to it (auto-selection is on unless you set `disable-model-invocation: true`)
- Use `/delegate` to offload longer tasks to Copilot cloud agent
- Monitor which work gets delegated

### Phase 4: Programmatic Automation

- Use programmatic mode in CI scripts
- Test autopilot mode (`--autopilot`) in isolated environments, ideally with `/sandbox` enabled and an AI Credit cap
- Add hooks for policy enforcement (e.g., audit logging)
- Start with `--allow-tool` for specific, safe tools
- Never use `--allow-all-tools` unless you have strict environment isolation

### Phase 5: Distribution

- Package all customizations as a plugin
- Distribute to team via `/plugin install`
- Version and update centrally
- Gather feedback, iterate

## Model Selection

> **Updated November 2026:** The GA lineup this section originally listed (Claude Sonnet 4.6 as default, Claude Opus 4.6, Gemini 3 Pro, GPT-5 mini, and GPT-4.1) has since been retired.

The model list changes often enough that I'm not going to hard-code it again. As of this update, the CLI picker includes current models from Anthropic (for example, Claude Sonnet 5 and Claude Opus 5.5), OpenAI (for example, the GPT-6.x family and GPT-5.3-Codex), Google (Gemini 4 family), and others. Check [supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models) for the current list and retirement dates, and remember that your org admins control which models are enabled.

Selecting a model:

- `/model` mid-session (changes the current session only by default). `/model --global` sets your default for future sessions, and `/model --repo` pins a default in `.github/copilot/settings.json`.
- `--model=MODEL` at launch, or `--model=auto` to let [Auto model selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection) pick.

**Billing.** Copilot switched to token-based [GitHub AI Credits](https://github.blog/changelog/2026-06-01-updates-to-github-copilot-billing-and-plans/) on June 1, 2026. Existing annual Pro and Pro+ subscribers who stayed on [legacy billing](https://docs.github.com/en/copilot/reference/copilot-billing/request-based-billing-legacy/what-changed-with-billing) still use premium requests until their plan ends. Under AI Credit billing, the CLI provides these controls:

- `/usage` shows per-model token totals and AI Credit consumption.
- `/limits set max-ai-credits VALUE` sets a soft per-response cap.
- `/goal OBJECTIVE --max-ai-credits N` caps spend for an autopilot objective and pauses when it hits the cap.

## Enterprise Features

For org-scale deployment:

- **Organization policies**: Administrators control model availability and Copilot CLI enablement via Copilot policy settings.
- **Proxy support**: HTTPS proxy for environments behind corporate firewalls.
- **Authentication**: OAuth device flow, GitHub CLI token reuse, and `GITHUB_ASKPASS` for CI/CD.
- **[Hook-based policy enforcement](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-hooks)**: Use `preToolUse` hooks to enforce file access policies, argument sanitization, and custom approval workflows.
- **[Configuration](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli)**: User settings live in `~/.copilot/settings.json` (or `$COPILOT_HOME/settings.json`). Repos can commit overrides in `.github/copilot/settings.json`, with `.github/copilot/settings.local.json` for uncommitted local tweaks. Use `/settings` interactively or `copilot config [KEY] [VALUE]` from the shell (for example, `copilot config footer.showQuota off`), and `copilot help config` for the list of keys. Settings governed by org or MDM managed policy show as read-only.
- **[MCP policy](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)**: Org and enterprise MCP registry and allowlist policies apply to the CLI.
- **Plugin governance**: Plugins can be assigned to teams as defaults or enforced through managed settings.

For Copilot Business and Enterprise subscribers, an administrator must enable Copilot CLI from the Policies page.

## Key Slash Commands Reference

| Command | Purpose |
|---------|---------|
| `/login` | Authenticate with GitHub |
| `/model` | Switch models or choose Auto (`--global` to save as default) |
| `/agent` | Browse and select available custom agents |
| `/init` | Auto-generate custom instructions for the current project |
| `/context` | Show token usage breakdown |
| `/compact` | Manually compress session context |
| `/usage` | Session metrics, including per-model tokens and AI Credits |
| `/limits` | Set or clear a soft AI Credit cap per response |
| `/rewind`, `/undo` | Roll back to an earlier turn (conversation, or conversation plus files) |
| `/fleet` | Run parts of a task in parallel subagents |
| `/research TOPIC` | Deep research using GitHub search and web sources |
| `/rubber-duck` | Get a second opinion from a separate agent |
| `/env` | Show loaded instructions, MCP servers, skills, agents, hooks, and plugins |
| `/permissions` | Switch permission mode (default, assisted, allow-all) |
| `/sandbox` | Manage filesystem and network sandboxing |
| `/settings` | View and change settings |
| `/diff` | Review session changes with inline diffs and comments |
| `/review` | Analyze staged/unstaged changes before committing |
| `/delegate` | Push work to Copilot cloud agent |
| `/resume` | Browse and resume previous sessions (local and remote) |
| `/skills list` | List available skills |
| `/SkillName args` | Invoke a skill |
| `/mcp` | List/manage MCP servers |
| `/mcp add` | Interactive wizard to add an MCP server |
| `/plugin` | Open the plugins dashboard |
| `/plugin install NAME@MARKETPLACE` | Install a plugin |
| `/plugin list` | List installed plugins |
| `/plugin update NAME` | Update a plugin |
| `/add-dir PATH` | Add a trusted directory mid-session |
| `/cd PATH` | Change working directory without restarting |
| `/theme` | Choose from built-in themes (GitHub Dark, Light, colorblind variants) |
| `/experimental` | Toggle experimental features (e.g., alt-screen mode) |
| `/allow-all` | Allow all tools, paths, and URLs (alias for `/permissions allow-all`) |
| `/yolo` | Alias for `/allow-all` (shorthand, same risk) |
| `/feedback` | Send feedback survey to GitHub |
| `?` | Show all available commands and keyboard shortcuts |

## Key Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Shift+Tab` | Cycle modes: Standard → Plan → Autopilot |
| `Esc` | Cancel current operation |
| `Esc`-`Esc` | Interrupt the running turn (use `/rewind` to roll back) |
| `Ctrl+T` | Expand/collapse reasoning in responses |
| `Ctrl+G` or `Ctrl+X` then `e` | Open `$EDITOR` for longer prompts |
| `Ctrl+Q` or `Ctrl+Enter` | Queue a message while the agent is busy |
| `Ctrl+R` | Reverse search command history |
| `Ctrl+Z` | Suspend the process to the background (Unix) |
| `Ctrl+A/E/W/U/K` | Standard UNIX line editing |
| `Alt+arrows` | Word-level cursor movement |
| `?` | Quick help overlay |

## Final Thought

Copilot CLI is operationally useful when you treat it as a runtime, not a toy. The composition model (instructions, skills, agents, hooks, MCP, plugins) is deep. You can build real governance, audit trails, and team standardization on top of it.

The real leverage is not in asking it to write code. It's in delegating work while staying in control.

## Sources

- [GA announcement (Feb 25, 2026)](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/)
- [GitHub Copilot feature page](https://github.com/features/copilot)
- [GitHub Copilot CLI repository](https://github.com/github/copilot-cli)
- [Official docs: About Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli)
- [Official docs: Using Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview)
- [Official docs: Getting started](https://docs.github.com/en/copilot/get-started/cli-quickstart)
- [Official docs: Configure Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli)
- [Official docs: Custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions)
- [Official docs: Custom agents](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli)
- [Official docs: Skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Official docs: Hooks](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-hooks)
- [Official docs: MCP servers](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)
- [Official docs: Plugins](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing)
- [Official docs: Autopilot mode](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/use-autopilot-mode)
- [Official docs: Comparing customization features](https://docs.github.com/en/copilot/concepts/customizations/comparing-customizations)
- [Official docs: About plugins](https://docs.github.com/en/copilot/concepts/customizations/plugins)
- [Official docs: About Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)
- [Official docs: Best practices](https://docs.github.com/en/copilot/how-tos/copilot-cli/cli-best-practices)
- [Official docs: CLI command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference)
- [Official docs: Custom agents configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [Official docs: Hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference)
- [Copilot CLI ACP server reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/acp-server)
- [Official docs: Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Changelog: Updates to GitHub Copilot billing and plans (June 1, 2026)](https://github.blog/changelog/2026-06-01-updates-to-github-copilot-billing-and-plans/)

---

*Have questions about Copilot CLI or agent runtimes? Find me on [GitHub](https://github.com/jmassardo), [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), or [Bluesky](https://bsky.app/profile/jmassardo.bsky.social).*
