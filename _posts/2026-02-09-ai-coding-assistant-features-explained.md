---
layout: post
title: "AI Coding Assistants: A Field Guide to Prompts, Agents, Instructions, and All That Jazz"
date: 2026-02-09 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [ai, coding, devops, github-copilot, cursor, claude, chatgpt, tools, productivity]
excerpt: "AI coding assistants have evolved from simple autocomplete to complex systems with prompts, agents, instructions, skills, and MCP servers. Here's what each feature actually does and when you should (and shouldn't) use them."
---

If you've tried to use an AI coding assistant lately, you've probably noticed they've gotten... complicated. What started as "fancy autocomplete" has evolved into a whole ecosystem of features: prompts, agents, instructions, skills, MCP servers, custom modes, and more.

I spend a lot of time helping engineers get the most out of these tools, and the number one question I hear is: "When do I use *this* thing versus *that* thing?" Fair question. The terminology varies between tools, the features overlap in confusing ways, and the documentation assumes you already know what you're doing.

Let's fix that.

> **Updated November 2026:** This landscape moved fast, so I refreshed the tool comparisons. The big changes: Windsurf is now [Devin Desktop](https://devin.ai/blog/windsurf-is-now-devin-desktop) (Cascade's successor is Devin Local, and config moved to `.devin/`), [Amazon Q Developer's IDE plugins reach end of support on April 30, 2027](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/) with Kiro as the replacement, ChatGPT supports [custom MCP servers](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) and OpenAI's Codex covers the terminal, Cursor and Claude Code both moved reusable commands into skills, and VS Code prompt files only run in the deprecated Local harness. Skills went from "emerging" to supported nearly everywhere.

## The Core Concepts

Before we dive into specific tools, let's establish a common vocabulary. These concepts exist across most AI coding assistants, even if they go by different names.

### Prompts

**What it is:** The text you send to the AI. That's it. Every interaction starts with a prompt.

**When to use it:** Always. You can't avoid prompts. But the question is whether you're typing everything from scratch every time, or leveraging other features to make your prompts more consistent and effective.

**Pro tip:** Good prompts are specific. "Fix this code" is weak. "This function throws a null reference exception when the user array is empty. Add a guard clause and return an empty result instead" is strong.

### Instructions (Custom Instructions / System Prompts)

**What it is:** Persistent rules that automatically apply to your AI interactions. Think of them as "always-on" context that you don't have to repeat every time.

| Use It For | Avoid Using It For |
|------------|--------------------|
| Coding standards ("always use async/await, never callbacks") | One-off tasks (use a prompt instead) |
| Project context ("this is a Rails 7 app using PostgreSQL") | Complex, multi-step workflows (use an agent or prompt file) |
| Style preferences ("prefer explicit types over inference in TypeScript") | Highly specific context for one file or feature (use file-based instructions) |
| Security requirements ("never log sensitive data, always sanitize inputs") | |

**Common pitfall:** Stuffing too much into your instructions. I see this all the time. Someone adds 50 rules to their instructions file, then wonders why the AI isn't following that one specific thing on line 47. Instructions work best when they're high-level guardrails, not a detailed recipe book. The AI has limited attention, just like humans.

**How tools differ:**

| Tool | How Instructions Work | Scope Options |
|------|----------------------|---------------|
| **GitHub Copilot** | Markdown files in your repo (`.github/copilot-instructions.md` for always-on, `*.instructions.md` for pattern-matched) | Global, workspace, or file-pattern based |
| **Cursor** | Rules files (`.cursor/rules/*.mdc` with frontmatter) plus `AGENTS.md` | User rules, project rules, or file-pattern based |
| **Claude** | Project instructions on claude.ai; `CLAUDE.md` files for Claude Code | Per-project (web), or user/project/directory (Claude Code) |
| **ChatGPT / Codex** | Custom instructions in settings, project instructions, or Custom GPTs; `AGENTS.md` for Codex | Account-wide, per-project, or per-repo (Codex) |
| **Windsurf (now Devin Desktop)** | Rules in `.devin/rules/*.md` or `AGENTS.md` (legacy `.windsurf/rules/` and `.windsurfrules` still load) | Global, workspace, or glob-based |
| **Amazon Q** | Project rules in `.amazonq/rules/*.md` (Kiro uses steering files) | Per-project |

File-based approaches (Copilot, Cursor, Claude Code, Codex, Devin Desktop) mean your instructions live in version control with your code. Team members get the same instructions automatically. `AGENTS.md` is increasingly read across tools, which makes one shared file practical. The Claude and ChatGPT web apps store instructions in the cloud, which is convenient for individuals but harder to share.

### Prompt Files / Reusable Prompts

**What it is:** Pre-written prompts saved as files that you can invoke on demand. Instead of typing "review this PR for security issues, check for SQL injection, XSS, CSRF, authentication bypasses, and rate limiting..." every time, you save it once and invoke it with a shortcut.

| Use It For | Avoid Using It For |
|------------|--------------------|
| Repetitive tasks with consistent requirements | Simple, quick questions |
| Team workflows that need standardization | Novel tasks you haven't done before |
| Complex prompts you don't want to remember or retype | Prompts that need significant customization each time |

**How tools differ:**

| Tool | Reusable Prompt Feature | How to Invoke |
|------|------------------------|---------------|
| **GitHub Copilot** | Skills (`.github/skills/<name>/SKILL.md`); legacy prompt files (`.github/prompts/*.prompt.md`) | Type `/` to see available skills and prompts |
| **Cursor** | Skills (`.cursor/skills/`); legacy `.cursor/commands/` | Type `/` in Agent |
| **Claude Code** | Skills (`.claude/skills/<name>/SKILL.md`); `.claude/commands/` still works | Type `/skill-name` |
| **ChatGPT / Codex** | Custom GPTs in ChatGPT; skills in Codex | Select the GPT, or invoke the skill |
| **Windsurf (now Devin Desktop)** | Workflows (`.devin/workflows/`) | Type `/workflow-name` (manual only) |

If you want to share prompt templates with your team via git, the file-based tools all handle it now. One Copilot-specific heads-up: in VS Code, [prompt files only run in the Local harness](https://code.visualstudio.com/docs/agent-customization/prompt-files), which is deprecated and scheduled for removal in February 2027. VS Code's guidance is to convert prompt files to skills. Cursor ships a built-in `/migrate-to-skills` for its commands, and Claude Code merged custom commands into skills. If you want to share with non-developers or the public, Custom GPTs are more accessible.

### Agents / Agent Mode

**What it is:** AI that can take actions autonomously, not just generate text. An agent can read files, write files, run terminal commands, search codebases, and iterate until a task is done.

| Use It For | Avoid Using It For |
|------------|--------------------|
| Multi-step tasks ("add a new API endpoint with tests and documentation") | Quick questions about syntax or concepts |
| Tasks requiring codebase exploration ("find all usages of this deprecated function and update them") | Single-file edits you could do faster manually |
| Generating boilerplate across multiple files | Sensitive operations where you need to review each step (production deployments, database migrations) |
| Complex refactoring | |

**Common pitfall:** Agents can be... enthusiastic. They'll keep going until they think they're done, which isn't always when *you* think they're done. Review agent changes carefully, especially for larger tasks.

**How tools differ:**

| Tool | Agent Capabilities | Terminal Access | File Creation | Review Model |
|------|-------------------|-----------------|---------------|--------------|
| **GitHub Copilot** | Agent mode in the IDE, Copilot CLI, and Copilot cloud agent (works in the background and opens a PR) | Yes | Yes | Inline diff review or PR review |
| **Cursor** | Agent (plus CLI and Cloud Agents) | Yes | Yes | Checkpoint-based review |
| **Claude Code** | CLI/IDE agent with autonomy controls | Yes | Yes | Approval prompts |
| **Windsurf (now Devin Desktop)** | Devin Local (successor to Cascade), plus cloud Devin agents | Yes | Yes | Step-by-step or auto |
| **Amazon Q** | Agentic chat in the IDE (CLI now Kiro CLI) | Yes | Yes | Inline review |
| **ChatGPT / Codex** | Canvas in ChatGPT; Codex CLI, IDE extension, and cloud agent | Codex: Yes. ChatGPT: sandbox only | Codex: Yes | Conversational or diff/PR |

IDE and terminal agents (Copilot, Cursor, Claude Code, Codex, Devin Desktop) can actually run your code, execute tests, and modify your real filesystem. ChatGPT's in-chat code execution is sandboxed. For real development work, you want an agent that runs where your code lives, or a cloud agent that hands you a pull request to review.

### Skills

**What it is:** Specialized capabilities bundled as reusable packages. Skills can include instructions, scripts, examples, and other resources focused on a specific task or domain.

| Use It For |
|------------|
| Domain-specific workflows (testing, deployment, database operations) |
| Sharing capabilities across projects or teams |
| When you need more than just instructions, you need examples and scripts too |

**Note:** When I first wrote this, skills were still emerging. They're now an open format (a folder with a `SKILL.md` plus optional scripts and resources) supported by [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills), [Claude Code](https://code.claude.com/docs/en/skills), [Cursor](https://cursor.com/docs/skills), Codex, and Devin Desktop. Many tools also read the shared `.agents/skills/` location, so one skill can work across assistants.

### MCP (Model Context Protocol) Servers

**What it is:** External services that extend what your AI can do. MCP servers give the AI access to databases, APIs, issue trackers, and other tools beyond just code and terminal.

| Use It For | Avoid Using It For |
|------------|--------------------|
| Querying production databases from your IDE | Simple coding tasks that don't need external data |
| Pulling context from Jira, Linear, or GitHub Issues | When you're not sure what data the MCP server exposes (review it first) |
| Interacting with external APIs | Sensitive operations without proper access controls |
| Custom integrations specific to your organization | |

**How tools differ:**

| Tool | MCP Support | Built-in Integrations |
|------|-------------|----------------------|
| **GitHub Copilot** | Yes: `.mcp.json` in the workspace for VS Code's Copilot harness, or `/mcp add` in a CLI session; [enterprise-managed allowlists](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist) depend on the client and session type | GitHub MCP server (issues, PRs, Actions) |
| **Cursor** | Yes | Docs indexing, various MCPs |
| **Claude** | Yes (claude.ai connectors, desktop app, Claude Code) | Anthropic connector directory |
| **ChatGPT / Codex** | Yes: remote MCP apps in developer mode (full read/write on Business and Enterprise/Edu; read/fetch on Pro), and MCP in Codex | Various first-party apps |
| **Windsurf (now Devin Desktop)** | Yes (`.devin/mcp_config.json`) | Limited built-in |
| **Amazon Q** | Yes (IDE; Kiro CLI) | AWS services (native integration) |

MCP won. Every tool on this list supports it now, including ChatGPT, whose [Apps SDK](https://help.openai.com/en/articles/12515353-building-with-the-apps-sdk) is built on MCP. The differences are in governance: who can add servers, whether an admin can restrict them to an approved list, and whether local (stdio) servers are allowed. If you're all-in on AWS, plan your move from Amazon Q to Kiro, which keeps MCP support.

### Custom Agents / Personas

**What it is:** Purpose-built AI "characters" with their own instructions, tools, and focus areas. Instead of one general-purpose assistant, you can create specialists: a database admin agent, a security reviewer agent, a front-end specialist.

| Use It For |
|------------|
| Complex projects with distinct domains |
| When you want to constrain what the AI focuses on |
| Team environments where different people need different capabilities |
| Reducing context usage by scoping agents to specific tasks |

### Context / Workspace Understanding

**What it is:** What the AI knows about your code. This includes open files, workspace structure, symbols, git history, and more.

**Why it matters:** AI without context is just guessing. AI with good context can make informed suggestions that actually fit your codebase.

**Pro tip:** If the AI isn't giving relevant answers, it probably doesn't have enough context. Reference specific files, include error messages, share the relevant code. Don't make it guess.

**How tools differ:**

| Tool | Codebase Indexing | Context Sources |
|------|-------------------|------------------|
| **GitHub Copilot** | Workspace indexing (local and GitHub remote indexes), symbol understanding | Open files, workspace search, git, GitHub repos |
| **Cursor** | Deep codebase indexing (explicit) | Full repo, docs, web |
| **Claude** | Project knowledge uploads | Uploaded files, project instructions |
| **ChatGPT** | Memory across conversations | Conversation history, uploaded files |
| **Windsurf (now Devin Desktop)** | Codebase indexing | Open files, indexed repo |
| **Amazon Q** | Workspace understanding | Open files, AWS resources |

Cursor explicitly indexes your entire codebase and lets you reference it. Copilot's agents search the workspace with local and [remote indexes](https://code.visualstudio.com/docs/agents/reference/workspace-context), so they reach beyond open files, though explicit references still help. Claude requires you to upload files to project knowledge. For large codebases where you want the AI to "just know" about distant files, explicit indexing matters.

## Quick Reference: Where to Find Each Feature

| Feature | Copilot | Cursor | Claude | ChatGPT / Codex | Windsurf (Devin Desktop) | Amazon Q |
|---------|---------|--------|--------|---------|----------|----------|
| Custom instructions | `.github/copilot-instructions.md` or `AGENTS.md` | `.cursor/rules/*.mdc` or `AGENTS.md` | Project settings or `CLAUDE.md` | Account/project settings or `AGENTS.md` | `.devin/rules/` or `AGENTS.md` | `.amazonq/rules/` |
| Reusable prompts | `.github/skills/` (prompt files are legacy) | `.cursor/skills/` | `.claude/skills/` | Custom GPTs or Codex skills | `.devin/workflows/` | N/A |
| Agent mode | Agent, Copilot CLI, cloud agent | Agent, CLI, Cloud Agents | Claude Code | Codex | Devin Local | Chat (Kiro going forward) |
| MCP servers | `.mcp.json` (VS Code Copilot harness) / `copilot mcp` (CLI) | `mcp.json` | Connectors or `claude mcp add` | Developer mode apps | `.devin/mcp_config.json` | IDE settings |
| Model switching | Model picker (or Auto) | Model dropdown | Model picker | Model picker | Model picker | Limited |

## Decision Framework: When to Use What

Not sure which feature to reach for? Start here:

```mermaid
flowchart TD
    A[What are you trying to do?] --> B[Complete a task]
    A --> I[Access external data]
    A --> K[Set coding standards]
    A --> N[Create a specialized workflow]
    
    B --> B2{Will you do this again?}
    B2 -->|No, just this once| C{How complex?}
    B2 -->|Yes, regularly| D[/"📄 Prompt File"/]
    
    C -->|Quick question| E[/"💬 Chat Prompt"/]
    C -->|Multi-step or multi-file| F{Want AI to drive?}
    
    F -->|Yes, let it run| G[/"🤖 Agent Mode"/]
    F -->|No, I'll control it| H[/"💬 Chat + Manual Edits"/]
    
    I -->|Database, API, issues| J[/"🔌 MCP Server"/]
    
    K -->|Project-wide rules| L[/"📋 Instructions"/]
    K -->|Specific files/patterns| M[/"📋 File-based Instructions"/]
    
    N -->|Different role/persona| O[/"🎭 Custom Agent"/]
    N -->|Reusable capability| P[/"🛠️ Skill"/]

    style D fill:#e1f5fe
    style E fill:#e1f5fe
    style G fill:#e1f5fe
    style H fill:#e1f5fe
    style J fill:#fff3e0
    style L fill:#f3e5f5
    style M fill:#f3e5f5
    style O fill:#e8f5e9
    style P fill:#e8f5e9
```

Or if flowcharts aren't your thing, here's the quick reference table:

| Situation | Use This |
|-----------|----------|
| Quick syntax question | Chat prompt |
| Project-wide coding standards | Instructions |
| Repeated complex task | Prompt file |
| Multi-file feature implementation | Agent mode |
| External data needed | MCP server |
| Domain-specific workflow | Custom agent or skill |
| One-time complex problem | Detailed prompt with context |

## Common Mistakes and How to Avoid Them

### "I put it in the instructions but it didn't work"

Instructions are guidelines, not guarantees. If something is critical:
1. Keep instructions focused and prioritized
2. Repeat important requirements in your prompt
3. Check if your instruction conflicts with other context
4. Use file-specific instructions for targeted rules

### "The agent changed too much"

Agents optimize for completing the task. To stay in control:
1. Be specific about scope ("only modify this file")
2. Review changes before accepting
3. Use smaller, incremental tasks
4. Commit frequently so you can roll back

### "It doesn't know about my project"

Context is king:
1. Make sure relevant files are open or referenced
2. Include error messages and stack traces
3. Reference specific function or class names
4. Use tools with good codebase indexing

### "Which tool should I pick?"

Consider:
1. What editor do you already use?
2. Does your team have standardization requirements?
3. What's your budget?
4. Do you need enterprise features?
5. Are you heavily invested in a specific cloud platform?

There's no universally "best" tool. The best tool is the one that fits your workflow and that you'll actually use consistently.

## TL;DR

- **Prompts** are your basic input. Make them specific.
- **Instructions** are always-on guardrails. Keep them focused.
- **Prompt files** save complex prompts for reuse.
- **Agents** take autonomous action across files. Review their work.
- **MCP** connects external tools. Know what data you're exposing.
- **Skills** package capabilities for reuse and sharing.

Every major tool has its own implementation of these concepts. Pick the one that fits your editor, team, and workflow. Then invest time in learning it properly. These tools reward deliberate practice.

The AI assistant landscape is evolving fast. What I've described here will probably have new wrinkles in six months. But the core concepts will persist: context, instructions, prompts, and actions. Master those, and you'll adapt to whatever comes next.

---

*Have questions about AI coding assistants or want to share your setup? Find me on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
