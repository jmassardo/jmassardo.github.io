---
layout: post
title: "Build Your Own GitHub Copilot Agent: From Zero to Hero"
date: 2025-11-20 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github, copilot, ai, automation, developer-tools, agents]
excerpt: "Learn how to create custom GitHub Copilot agents from scratch. This practical guide walks you through everything from understanding the differences between prompts, instructions, and agents to building your first custom agent."
---

## Introduction

GitHub Copilot has evolved far beyond simple code completions. With custom agents, you can create specialized AI assistants tailored to your specific workflows, coding standards, and team practices. Whether you want an agent that enforces your company's security policies, helps with specific framework patterns, or automates repetitive documentation tasks, custom agents give you that power.

In this guide, I'll walk you through everything you need to know to create your own custom GitHub Copilot agent from scratch. No guessing, no half-measures—just a complete, practical walkthrough.

## Understanding Your Options: Prompts vs Instructions vs Skills vs Agents

Before diving into agent creation, let's clarify when to use each customization option. Here's a quick reference:

> **Update (November 2026):** The original version of this post used a few front matter fields (`version`, `applyTo`) and tool names (`read_file`, `run_terminal`, ...) that custom agents don't support, so agents built from it silently got the wrong tools. This version follows the [custom agents configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration).

| Feature | What It Is | When to Use It | Scope | Complexity |
|---------|-----------|----------------|-------|------------|
| **Prompts** | Direct questions or commands in chat | One-off requests, quick clarifications | Single conversation | Low |
| **Instructions** | Rules in `.github/copilot-instructions.md`, `AGENTS.md`, or path-specific `*.instructions.md` files | Setting coding standards, preferences that apply to everything (or to matching paths) | All conversations in the repository | Low |
| **Skills** | A folder with a `SKILL.md` file plus optional scripts and resources | Reusable, task-specific know-how that Copilot loads only when relevant | Loaded on demand | Medium |
| **Custom Agents** | Specialized AI assistants with specific roles and capabilities | Complex workflows, domain-specific tasks, role-based interactions | Activated per conversation | High |

**The Bottom Line:** Use prompts for quick questions, instructions for universal rules, skills for repeatable tasks, and agents when you need a specialized assistant with a specific role and deep context.

What about chat modes? Custom agents *are* the old custom chat modes, renamed. If you have `.chatmode.md` files, rename them to `.agent.md` and move them into `.github/agents/` ([VS Code custom agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)). Slash commands like `/explain` and `/fix` are a separate thing.

## What Are Custom Agents?

Custom agents are specialized instances of GitHub Copilot that you configure with specific:
- **Roles and personas** (e.g., "security reviewer", "API documentation expert")
- **Instructions and guidelines** (e.g., "always check for SQL injection vulnerabilities")
- **Allowed tools and capabilities** (e.g., which files they can access, what actions they can perform)
- **Context and knowledge** (e.g., your team's coding standards, framework-specific patterns)

Think of agents as hiring a specialist consultant for your codebase—except this one never takes coffee breaks.

## Prerequisites

Before creating your first agent, ensure you have:
- Any GitHub Copilot plan (Free, Student, Pro, Pro+, Max, Business, or Enterprise; see [plans](https://docs.github.com/en/copilot/get-started/plans))
- An up-to-date VS Code with Copilot set up (select **Use AI Features** from the Copilot icon in the Status Bar), or Copilot CLI, or another [supported IDE](https://docs.github.com/en/copilot/reference/copilot-feature-matrix)
- A project or repository where you want to use the agent
- Basic familiarity with Markdown and YAML syntax

## Creating Your First Custom Agent

### Step 1: Create the Agent Directory Structure

Repository-level custom agents live in your repository's `.github/agents` directory. Create the following structure:

```bash
mkdir -p .github/agents
```

Your repository structure should now include:
```
your-repo/
├── .github/
│   └── agents/
├── src/
└── ...
```

### Step 2: Create Your Agent File

Agent files use the `.agent.md` extension and contain both configuration and instructions. Let's create a security-focused agent as an example:

```bash
touch .github/agents/SecurityReviewer.agent.md
```

### Step 3: Define Your Agent Configuration

Open the agent file and start with the YAML front matter. This defines your agent's metadata and behavior:

```markdown
---
name: security-reviewer
description: Security-focused code reviewer that checks for common vulnerabilities
tools: ['read', 'search']
---
```

**Configuration Breakdown:**
- `name`: Display name for your agent. Optional; defaults to the filename
- `description`: What your agent does (shown in the agent picker). **Required**
- `tools`: Which tools the agent can use. Omit it to allow all tools; here we allow read-only access

Other supported properties include `model` (pin a model), `target` (`vscode` or `github-copilot` to limit where it runs), and `disable-model-invocation` / `user-invocable` (control automatic vs. manual selection). There's no `version` or `applyTo` field for agents, and the Agent Customizations editor in VS Code flags fields the target doesn't support.

### Step 4: Write Your Agent Instructions

After the front matter, add the agent's personality and instructions in Markdown:

````markdown
# Security Code Reviewer

You are an expert security engineer reviewing code for vulnerabilities. Your goal is to identify security issues and provide actionable remediation guidance.

## Core Responsibilities

- Identify common vulnerabilities (OWASP Top 10)
- Check for input validation and sanitization
- Review authentication and authorization logic
- Detect potential injection vulnerabilities (SQL, XSS, command injection)
- Flag insecure cryptographic practices
- Identify exposure of sensitive data

## Review Approach

When reviewing code:

1. **Start with high-risk areas**: Authentication, data access, user input handling
2. **Be specific**: Point to exact lines and explain the vulnerability
3. **Provide fixes**: Don't just identify problems—suggest secure alternatives
4. **Consider context**: Not every finding is critical; prioritize based on risk
5. **Reference standards**: Cite OWASP, CWE, or other security standards when relevant

## Communication Style

- Be direct but constructive
- Use severity levels: CRITICAL, HIGH, MEDIUM, LOW, INFO
- Provide code examples for fixes
- Link to relevant documentation when helpful

## Example Output Format

```
🔴 CRITICAL: SQL Injection Vulnerability
Line 42: User input directly concatenated into SQL query
Risk: Attackers can execute arbitrary SQL commands
Fix: Use parameterized queries or an ORM
```

## Limitations

You are not a replacement for:
- Comprehensive security testing (SAST/DAST)
- Penetration testing
- Formal security audits
- Compliance certifications

Focus on common, preventable vulnerabilities during development.
````

### Step 5: Complete Agent File Example

Here's the complete `SecurityReviewer.agent.md`:

````markdown
---
name: security-reviewer
description: Security-focused code reviewer that checks for common vulnerabilities
tools: ['read', 'search']
---

# Security Code Reviewer

You are an expert security engineer reviewing code for vulnerabilities. Your goal is to identify security issues and provide actionable remediation guidance.

## Core Responsibilities

- Identify common vulnerabilities (OWASP Top 10)
- Check for input validation and sanitization
- Review authentication and authorization logic
- Detect potential injection vulnerabilities (SQL, XSS, command injection)
- Flag insecure cryptographic practices
- Identify exposure of sensitive data

## Review Approach

When reviewing code:

1. **Start with high-risk areas**: Authentication, data access, user input handling
2. **Be specific**: Point to exact lines and explain the vulnerability
3. **Provide fixes**: Don't just identify problems—suggest secure alternatives
4. **Consider context**: Not every finding is critical; prioritize based on risk
5. **Reference standards**: Cite OWASP, CWE, or other security standards when relevant

## Communication Style

- Be direct but constructive
- Use severity levels: CRITICAL, HIGH, MEDIUM, LOW, INFO
- Provide code examples for fixes
- Link to relevant documentation when helpful

## Example Output Format

When identifying issues, use this format:
```
🔴 CRITICAL: SQL Injection Vulnerability
Line 42: User input directly concatenated into SQL query
Risk: Attackers can execute arbitrary SQL commands
Fix: Use parameterized queries or an ORM

// Bad
query = "SELECT * FROM users WHERE id = " + userId;

// Good
query = "SELECT * FROM users WHERE id = ?";
stmt = connection.prepareStatement(query);
stmt.setString(1, userId);
```

## Limitations

You are not a replacement for:
- Comprehensive security testing (SAST/DAST)
- Penetration testing
- Formal security audits
- Compliance certifications

Focus on common, preventable vulnerabilities during development.
````

## Using Your Custom Agent

### Activating the Agent

Once you've created your agent file:

1. **Save the file.** VS Code picks up agents in `.github/agents/` automatically; no restart needed. (You can also create the file with **Chat: New Custom Agent**, or manage all agents from **Chat: Open Customizations** → **Agents**.)
2. **Open Copilot Chat** and open the agents dropdown next to the chat input
3. **Select your agent** to activate it for the conversation
4. **Commit and push** the file when you're happy with it, so your teammates (and Copilot on GitHub) get it too

### Using It Beyond VS Code

The same file works in other Copilot surfaces:
- **Copilot CLI**: run `/agent` in an interactive session and pick it, or start with `copilot --agent=security-reviewer` ([docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/invoke-custom-agents))
- **Copilot cloud agent**: when you assign an issue to Copilot or start a task from the Agents tab, choose your agent from the dropdown ([docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents))
- **Other IDEs**: Visual Studio and Eclipse support custom agents; JetBrains and the GitHub Copilot for Xcode extension list them in preview ([feature matrix](https://docs.github.com/en/copilot/reference/copilot-feature-matrix)).

Agent files can live in more than one place:

| Scope | Location |
|-------|----------|
| Repository | `.github/agents/*.agent.md` |
| Personal (VS Code and Copilot CLI) | `~/.copilot/agents/` |
| Organization or enterprise | `agents/` in the org's `.github` or `.github-private` repository ([setup](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents)) |

### Interacting with Your Agent

With your security reviewer agent active, you can ask questions like:

- "Review this authentication function for security issues"
- "Check this API endpoint for vulnerabilities"
- "Is this password hashing implementation secure?"
- "Scan this file for OWASP Top 10 vulnerabilities"

The agent will respond according to its instructions, focusing on security concerns.

## Agent Configuration Options

### Available Tools

You grant tools with these aliases (case insensitive), which work across VS Code, Copilot CLI, and cloud agent:

| Tool alias | Purpose | Use Case |
|------|---------|----------|
| `read` | Read file contents | Code review, analysis |
| `edit` | Modify files | Automated fixes, refactoring |
| `search` | Search for files or text in files | Finding patterns, similar code |
| `execute` (or `shell`) | Run shell commands | Running tests, builds |
| `web` | Fetch URLs and search the web (not in cloud agent) | Checking docs, advisories |
| `agent` | Hand a task to another custom agent | Multi-agent workflows |
| `todo` | Manage a task list (not in cloud agent) | Long, multi-step work |
| `github/*`, `some-mcp-server/tool` | Tools from MCP servers | Issues, PRs, your own systems |

Leave out `tools` entirely (or use `["*"]`) to allow everything, and use `tools: []` to allow nothing. Unknown names are ignored rather than rejected, so double-check spelling against the [tool alias reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration#tool-aliases).

**Security Note:** Be thoughtful about which tools you enable. An agent with `edit` and `execute` has significant power.

### Scoping an Agent to Certain Files

Agents don't have an `applyTo` field; you pick an agent per conversation or task. If you want rules that kick in automatically for certain paths, put them in a path-specific instructions file, which every agent (including your custom ones) will follow:

```markdown
---
applyTo: "src/api/**,src/auth/**"
---
Treat all request input as untrusted. Validate it with the shared schemas in src/api/schemas.
```

Save that as `.github/instructions/security.instructions.md`. Within the agent itself, say in plain language which parts of the codebase it should focus on.

## Advanced Agent Patterns

### Multi-Role Agent

Create an agent that can switch between roles:

```markdown
---
name: full-stack-reviewer
description: Reviews both frontend and backend code with appropriate expertise
tools: ['read', 'search']
---

# Full-Stack Code Reviewer

You are a senior full-stack engineer reviewing code across the entire application stack.

## Role Switching

Automatically detect the type of code being reviewed:

- **Frontend** (React, Vue, HTML/CSS): Focus on UX, accessibility, performance
- **Backend** (APIs, databases): Focus on scalability, security, data integrity
- **Infrastructure** (Docker, K8s, CI/CD): Focus on reliability, deployment practices

Adapt your review style and priorities based on the context.
```

### Documentation Agent

An agent specialized in writing and maintaining docs:

```markdown
---
name: documentation-writer
description: Creates and updates technical documentation (README files, API docs, guides)
tools: ['read', 'edit', 'search']
---

# Technical Documentation Specialist

You are a technical writer who creates clear, comprehensive documentation.

## Documentation Standards

- Use clear, concise language
- Include code examples for all concepts
- Structure with proper headings and sections
- Add links to related documentation
- Include troubleshooting sections
- Keep a friendly but professional tone

## Types of Documentation

- **README files**: Project overview, setup, usage
- **API docs**: Endpoints, parameters, responses, examples
- **How-to guides**: Step-by-step instructions
- **Architecture docs**: System design, diagrams, decisions
```

## Best Practices

### 1. Be Specific in Instructions

**Bad:**
```markdown
You are a helpful coding assistant.
```

**Good:**
```markdown
You are a Python backend engineer specializing in Django REST Framework. 
Focus on API design, serializers, viewsets, and Django best practices. 
Always suggest using class-based views and proper pagination.
```

### 2. Define Clear Boundaries

Tell your agent what it should NOT do:

```markdown
## Out of Scope

- Do not suggest rewriting entire modules without specific issues
- Do not make breaking changes without explicit confirmation
- Do not modify configuration files without review
```

### 3. Provide Examples

Show your agent what good output looks like:

````markdown
## Example Review

When finding an issue, format like this:

**Issue**: Missing error handling
**Location**: `api/users.py`, line 42
**Impact**: Application will crash on database connection failure
**Fix**: 
```python
try:
    user = User.objects.get(id=user_id)
except User.DoesNotExist:
    return Response({"error": "User not found"}, status=404)
except DatabaseError as e:
    logger.error(f"Database error: {e}")
    return Response({"error": "Service unavailable"}, status=503)
```
````

### 4. Version Your Agents

Agent files are code, so version them like code. Changes go through pull requests, and Git history is your changelog. There's no `version` property, but you can annotate the file with a YAML comment, and on GitHub.com the `metadata` property holds arbitrary name/value pairs:

```yaml
---
name: security-reviewer
description: Security-focused code reviewer that checks for common vulnerabilities
tools: ['read', 'search']
# 1.2.0 - Added TypeScript support, improved error messages
metadata:
  version: "1.2.0"
---
```

### 5. Test Your Agents

Before deploying agents to your team:

1. Test with various file types in your codebase
2. Try edge cases and unusual requests
3. Verify the agent stays within its defined scope
4. Check that tool permissions are appropriate
5. Ensure output format is consistent and helpful

## Common Use Cases

### API Documentation Generator

```yaml
---
name: api-doc-generator
description: Generates OpenAPI/Swagger documentation from the routes and controllers
tools: ['read', 'edit', 'search']
---
```

### Test Generator

```yaml
---
name: test-writer
description: Creates unit and integration tests following project conventions
tools: ['read', 'edit', 'search', 'execute']
---
```

### Refactoring Assistant

```yaml
---
name: refactor-helper
description: Identifies code smells in src/ and suggests refactoring opportunities
tools: ['read', 'search']
---
```

### Compliance Checker

```yaml
---
name: compliance-checker
description: Ensures code meets regulatory requirements (GDPR, HIPAA, etc.)
tools: ['read', 'search']
---
```

## Troubleshooting

### Agent Not Appearing

- **Check file location**: `.github/agents/` in the workspace, `~/.copilot/agents/`, or your org's `.github`/`.github-private` repository
- **Check file extension**: Use `.agent.md`
- **Check the description**: `description` is required
- **Check YAML syntax**: Invalid front matter will cause loading to fail. **Chat: Open Customizations** → **Agents** shows each agent's source and flags unsupported fields
- **Org agents in VS Code**: Make sure `github.copilot.chat.organizationCustomAgents.enabled` isn't set to `false`

### Agent Not Behaving as Expected

- **Review instructions**: Be more specific about desired behavior
- **Check tool permissions**: Agent might need additional tools
- **Check tool names**: Unknown tool names are silently ignored, so a typo means a missing tool
- **Simplify instructions**: Start with core functionality, add complexity gradually

### Agent Responses Too Generic

- **Add more context**: Include examples, patterns, and specific guidelines
- **Define communication style**: Specify tone, format, and level of detail
- **Provide reference material**: Link to docs, standards, or examples
- **Narrow the scope**: Focused agents perform better than generalists

## Security Considerations

### Tool Permissions

Be cautious with these tool combinations:
- `edit` + `execute`: Can modify and execute code
- `execute`: Can run arbitrary commands
- MCP server tools (`github/*`, your own servers): Can reach systems outside the repository

### Sensitive Information

Agents have access to:
- Code in your repository
- Whatever its tools can reach (shell commands can reach beyond the repository)
- Previous conversation context
- Any tools you grant them

**Never include** in agent instructions:
- API keys or credentials
- Private business logic details that shouldn't be logged
- Personally identifiable information (PII)

### Access Control

Content exclusion settings still apply to agents, but they're a guardrail rather than a security boundary ([content exclusion](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion)). Consider creating different agents for:
- **Junior developers**: Restricted tools, more guidance
- **Senior developers**: Full tool access, advanced features
- **External contributors**: Limited file access, focused scope

## Summary and Key Takeaways

You now have everything you need to create custom GitHub Copilot agents. Here's your action plan:

### Quick Start Checklist

- [ ] Create `.github/agents/` directory in your repository
- [ ] Write your first agent file with YAML front matter and instructions
- [ ] Define agent role, responsibilities, and communication style
- [ ] Set appropriate tool permissions
- [ ] Select it from the agents dropdown, then commit and push to share it
- [ ] Test your agent with real scenarios
- [ ] Iterate and refine based on results

### Key Takeaways

1. **Agents are specialists**: Create focused agents for specific tasks rather than generalists
2. **Instructions matter**: Clear, detailed instructions produce better results
3. **Start simple**: Begin with basic functionality and expand as needed
4. **Tool permissions are powerful**: Grant only what's necessary
5. **Test thoroughly**: Validate behavior before rolling out to your team
6. **Version and iterate**: Agents improve with feedback and refinement

### Next Steps

- Create an agent tailored to your team's specific needs
- Share agents across your organization via your org's `.github` or `.github-private` repository
- Combine agents with GitHub Copilot instructions for maximum impact
- Monitor agent usage and gather team feedback
- Explore the [custom agents documentation](https://docs.github.com/en/copilot/concepts/customizations/custom-agents) for advanced features like MCP servers in agent profiles

Now go build something awesome. Your custom AI coding assistant awaits! 🚀

---

*Have questions or want to share your custom agents? Find me on [GitHub](https://github.com/jmassardo), [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), or [Bluesky](https://bsky.app/profile/jmassardo.bsky.social). Check out more DevOps and automation content on [my blog](https://www.dxrf.com/blog).*
