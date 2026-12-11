---
layout: post
title: "GitHub Copilot Setup: From Zero to Hero in Your Repository"
date: 2025-09-10 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github, copilot, ai, devops, productivity, automation]
excerpt: "A comprehensive walkthrough of setting up GitHub Copilot best practices in your repository, from licensing to custom instructions and advanced configurations."
---

## Introduction

So you've heard about GitHub Copilot and you're ready to supercharge your development workflow? Excellent choice! But hold on there, speed racer. Before you start having AI write your entire codebase (and inevitably blame it when things go sideways), let's take a methodical approach to setting up Copilot properly in your repository.

This isn't just about enabling Copilot and calling it a day. We're talking about creating a thoughtful, well-configured environment that maximizes productivity while maintaining security and code quality. Think of this as your "Copilot onboarding checklist" – because nothing says professional like having your AI assistant properly trained from day one.

## Step 1: Ensure Your Team Has Copilot Licenses

Before we dive into the fun configuration stuff, let's handle the boring-but-essential part: making sure everyone on your team actually has access to Copilot. Because nothing kills momentum like half your team watching the other half get AI assistance while they're still manually typing `console.log`.

### Individual vs Organization Plans

For managed access, see [GitHub Copilot Business or Enterprise](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-organization). These plans give you centralized seat management, policy controls, and [content exclusion](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion) on supported surfaces. GitHub also offers [Copilot access through GitHub Enterprise Cloud and Copilot Standalone for eligible enterprises](https://github.blog/changelog/2026-10-28-github-enterprise-now-includes-access-to-github-copilot/). That purchase model has no included monthly AI Credits per seat; confirm eligibility and budgeting before rollout.

For individual developers, the options are Copilot Free, Pro, Pro+, and Max (plus free access for verified students). Paid plans include a monthly allowance of GitHub AI Credits, and the tiers mostly differ in how many credits you get. Check the current [Copilot plans page](https://docs.github.com/en/copilot/get-started/plans) for pricing and allowances, because those numbers move more often than this blog does. Individual plans work fine, but you'll miss out on the organizational controls we'll discuss later.

### Verifying Access

Once licenses are assigned, have your team members verify their access by checking their [GitHub Copilot settings page](https://github.com/settings/copilot/features). This page will show:

- Their current plan (Free, Pro, Pro+, Max, or a seat from a Business or Enterprise organization)
- Available features and models based on their plan
- Organization policies that may affect their usage

After confirming their license, they should:

1. [Install Copilot in their IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/set-up-copilot/install-copilot-extension). In VS Code you don't install anything by hand anymore: select **Use AI Features** from the Copilot icon in the Status Bar, sign in, and VS Code installs the required extension (the old standalone GitHub Copilot extension has been folded into **GitHub Copilot Chat**, which handles both inline suggestions and chat) ([VS Code setup guide](https://code.visualstudio.com/docs/setup/copilot)).
2. Authenticate with their GitHub account
3. Test with a simple code completion and a quick agent mode request in your repository
4. Optionally [install GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli) (`npm install -g @github/copilot`) so the same instructions and agents work in the terminal

## Step 2: Set Up Custom Instructions Files

Here's where things get interesting. Custom instructions are like giving Copilot a crash course in "how we do things around here." Think of it as onboarding documentation, but for your AI assistant.

### Creating Your Base Instructions

The easiest way to get started? Have Copilot write your initial custom instructions file. Meta, right? Here's how:

1. Create a `.github/copilot-instructions.md` file in your repository
2. Ask Copilot to help you create instructions based on your project type and coding standards, or [ask Copilot cloud agent to generate one](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions#asking-copilot-cloud-agent-to-generate-a-copilot-instructionsmd-file) by analyzing your codebase

```markdown
<!-- .github/copilot-instructions.md -->
# Custom Instructions for [Your Project Name]

## Project Overview
This is a [describe your project - web app, API, library, etc.] built with [tech stack].

## Coding Standards
- Use TypeScript for all new JavaScript code
- Follow ESLint configuration in this repository
- Prefer functional programming patterns where appropriate
- Write comprehensive JSDoc comments for all public APIs
- Use descriptive variable names (no single-letter variables except for loops)

## Architecture Guidelines
- Follow the established folder structure in /src
- Keep components small and focused on single responsibilities
- Use dependency injection for better testability
- Implement proper error handling and logging

## Testing Requirements
- Write unit tests for all business logic
- Use Jest for testing framework
- Aim for 80%+ code coverage
- Include integration tests for API endpoints

## Security Considerations
- Never hardcode secrets or API keys
- Validate all user inputs
- Use parameterized queries for database operations
- Follow OWASP security guidelines
```

### Pro Tips for Custom Instructions

- **Be specific**: Instead of "write good code," specify your exact conventions
- **Include examples**: Show Copilot what "good" looks like in your codebase
- **Update regularly**: As your project evolves, so should your instructions
- **Version control**: Keep your instructions in the repo so they evolve with your code

You can also check out the [awesome-copilot repository](https://github.com/github/awesome-copilot) for inspiration and community-contributed instruction templates.

## Step 3: Configure Content Exclusion

Not everything in your repository should be fair game for Copilot. Some things are sacred, some are sensitive, and some are just plain weird legacy code that you don't want Copilot reading (we all have that one file from 2018 that "temporarily" handles edge cases).

Content exclusion is available on Copilot Business and Enterprise. It's configured in GitHub settings, not through a file in your repo, so don't go looking for a `.copilotignore`.

### Repository-Level Content Exclusions

1. Go to your repository's **Settings** tab
2. In the sidebar, under "Code, planning, and automation", click **Copilot**, then **Content exclusion**
3. In "Paths to exclude in this repository," add one path pattern per line
4. Save your changes

The format is a YAML-style list of quoted [fnmatch](https://ruby-doc.org/core-2.5.1/File.html#method-c-fnmatch) patterns:

```yaml
# Environment files anywhere in the repo
- "*.env*"
# A specific sensitive config file
- "/config/secrets.yml"
# Legacy code nobody should be learning from
- "/src/legacy/**"
# Test data that might contain sensitive information
- "/test/fixtures/**"
```

### Organization-Level Exclusions

Organization owners can set exclusions that apply across repositories at **Organization Settings → Copilot → Content exclusion**, using a `REPOSITORY-REFERENCE:` key followed by paths, or `"*":` to match everywhere. The [how-to guide](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot) has the full syntax.

### Know the Limits

Per the [current content exclusion docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion), exclusions apply to inline suggestions, chat, and agents across the major IDEs, Copilot CLI, the Copilot app, Copilot in the cloud, and Copilot code review. But it's a guardrail, not a security boundary:

- When an agent runs in an IDE or the CLI, exclusion blocks Copilot's own file tools and checks identifiable file paths in commands, but it might not catch indirect access (for example, a script that reads the file for you)
- IDE-provided semantic info like type information can still leak through indirectly
- Third-party MCP servers and clients aren't guaranteed to respect it
- Symlinks and remote filesystems aren't covered

If a file must never leave the building, keep it out of the repo and use real access controls.

## Step 4: Package Reusable Workflows as Skills

Reusable workflows are like having a collection of expert consultants on speed dial. Instead of typing out complex instructions every time, you write them once and invoke them by name.

When this post first went up, the answer was "prompt files." Today the portable answer is **agent skills**: a folder containing a `SKILL.md` file plus any scripts or templates it needs. Skills work in VS Code, Visual Studio, Copilot CLI, and Copilot cloud agent, they show up as slash commands, and Copilot can load them automatically when a request matches their description. See [About agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) and the [VS Code skills guide](https://code.visualstudio.com/docs/agent-customization/agent-skills).

### Setting Up .github/skills/

Each skill gets its own directory, and the directory name should match the `name` in the front matter:

```
.github/skills/
├── code-review/
│   └── SKILL.md
├── generate-tests/
│   ├── SKILL.md
│   └── test-template.ts
└── security-review/
    └── SKILL.md
```

### Example Skills

**Code Review Skill** (`.github/skills/code-review/SKILL.md`):
```markdown
---
name: code-review
description: Review changed code for quality, performance, and security issues. Use when asked to review a change, a file, or a pull request.
---

Review the code the user points to (or the current changes if none is given) for:

1. **Code Quality**
   - Adherence to the conventions in .github/copilot-instructions.md
   - Proper error handling
   - Readability and maintainability

2. **Performance**
   - Potential bottlenecks
   - Algorithm efficiency

3. **Security**
   - Input validation
   - SQL injection and XSS risks
   - Authentication and authorization

Report findings with file and line references and a suggested fix. Do not edit files unless asked.
```

**Test Generation Skill** (`.github/skills/generate-tests/SKILL.md`):
```markdown
---
name: generate-tests
description: Generate unit tests for the selected code following this project's test patterns. Use when asked to add or improve tests.
---

Generate unit tests for the code the user identifies. Cover:

1. Happy path scenarios
2. Edge cases (boundaries, empty and null inputs)
3. Error handling (invalid inputs, failed dependencies)

Follow the patterns in [test-template.ts](./test-template.ts) and the existing suite under /tests.
Mock external services. Run the tests with `npm test` and fix any failures before reporting back.
```

Invoke a skill by typing `/code-review` or `/generate-tests` in chat, or just ask for a review and let Copilot pick it up from the description.

### What About Prompt Files?

Prompt files (`.github/prompts/*.prompt.md`) still exist, and Visual Studio supports them. In VS Code, though, they only run in the **Local** agent harness, which is [deprecated and scheduled for removal in February 2027](https://code.visualstudio.com/docs/agent-customization/prompt-files). If you already have a prompt library, plan to [convert it to skills](https://code.visualstudio.com/docs/agent-customization/migrate-customizations). Note that the files must use the `.prompt.md` suffix with `description`/`agent` front matter. A plain `code-review.md` with a `title:` key was never picked up.

## Step 5: Create Custom Agents

Custom agents let you build specialized "personalities" for Copilot, each with its own instructions, tool access, and optionally a model. These used to be called **custom chat modes** in VS Code, and they were never configured through a `settings.json` key. Today they're Markdown files with YAML front matter that work across VS Code, Visual Studio, JetBrains, Eclipse, Xcode (some still in preview), Copilot CLI, and Copilot cloud agent. See the [custom agents configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration).

### Where Agents Live

| Scope | Location |
|-------|----------|
| Repository | `.github/agents/<name>.agent.md` |
| Personal (Copilot) | `~/.copilot/agents/<name>.agent.md` |
| Organization or enterprise | `agents/` in the org's `.github` or `.github-private` repository ([details](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents)) |

In VS Code you can also run **Chat: New Custom Agent** from the Command Palette, or **Chat: Open Customizations** and pick **Agents**, to scaffold the file in the right place.

### Example Agents

**Security reviewer** (`.github/agents/security.agent.md`):
```markdown
---
name: security
description: Security-focused reviewer that finds vulnerabilities and suggests fixes without editing code
tools: ['read', 'search']
---

You are a security expert. Focus exclusively on identifying vulnerabilities, security best practices,
and potential threats. Check for OWASP Top 10 issues, input validation gaps, and
authentication/authorization problems. Provide specific remediation steps with file references.
Never modify files.
```

**Test engineer** (`.github/agents/testing.agent.md`):
```markdown
---
name: testing
description: Writes and runs tests, iterating until they pass
tools: ['read', 'edit', 'search', 'execute']
---

You are a testing expert. Generate comprehensive tests including unit tests, integration tests,
edge cases, and error scenarios. Follow the existing patterns in /tests, run the suite with
`npm test`, and fix failures before you finish.
```

The `tools` list uses documented aliases like `read`, `edit`, `search`, `execute`, `web`, and `agent`. Leave `tools` out entirely to grant everything, or use `github/*` to pull in GitHub MCP server tools.

### Using Custom Agents

- **VS Code and other IDEs**: open Copilot Chat (Ctrl/Cmd + Shift + I) and pick the agent from the agent dropdown
- **Copilot CLI**: run `/agent` to pick one, or start with `copilot --agent=security`
- **Copilot cloud agent**: choose the agent when you assign an issue or start a task on GitHub

## Step 6: Add Agent Instructions with AGENTS.md

Earlier versions of this post told you to create `.github/agents.md` as an "agent roster" with `@code-reviewer` style entries. That file isn't something Copilot reads, and `@` handles don't come from it. (Custom agents from Step 5 are how you get named specialists.)

What *does* exist is **`AGENTS.md`**: an open, cross-tool format for agent instructions. Copilot cloud agent, Copilot code review, Copilot CLI, and VS Code read an `AGENTS.md` at the repository root, and you can add nested ones (like `tests/AGENTS.md`) for folder-specific guidance. Use it for "how to build, test, and work in this repo" knowledge that any agent should follow:

```markdown
# AGENTS.md

## Setup
- Install dependencies with `npm ci`
- Copy `.env.example` to `.env` for local runs

## Build and test
- `npm run build` must pass before you open a pull request
- `npm test` runs unit tests; `npm run test:e2e` needs Docker

## Conventions
- New code is TypeScript under /src
- Keep pull requests focused on one change
```

If you already have `.github/copilot-instructions.md`, you can keep both. See [custom instructions support](https://docs.github.com/en/copilot/reference/custom-instructions-support) for which surfaces read which files.

## Step 7: Configure MCP (Model Context Protocol) Servers

MCP servers extend Copilot by connecting it to external tools and data sources. This is where you can really customize Copilot to understand your specific infrastructure and workflows.

### Understanding MCP

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/) is an open standard for connecting AI models to tools and data. It's not GitHub-specific: one server works with Copilot and with other MCP-compatible agents. GitHub's [MCP overview](https://docs.github.com/en/copilot/concepts/customizations/mcp) covers how Copilot uses it, and MCP is also what replaced the old GitHub App-based Copilot Extensions, which were [sunset on November 10, 2025](https://github.blog/changelog/2025-09-24-deprecate-github-copilot-extensions-github-apps/).

### Common MCP Use Cases

- **Database Integration**: Query your databases directly from Copilot
- **API Documentation**: Real-time access to API specifications
- **Monitoring Systems**: Get metrics and logs without leaving your IDE
- **Issue Tracking**: Interact with Jira, Linear, or GitHub Issues (the [GitHub MCP server](https://github.com/github/github-mcp-server) is a great first one)
- **Cloud Resources**: Manage AWS, Azure, or GCP resources

### Where MCP Configuration Lives

There's no `.github/copilot-mcp.json`. The real locations depend on where Copilot runs:

| Where Copilot runs | Configuration |
|--------------------|---------------|
| VS Code (Copilot harness) and Copilot CLI, shared with your team | `.mcp.json` at the workspace root |
| VS Code and Copilot CLI, personal | `~/.copilot/mcp-config.json` |
| Copilot cloud agent and Copilot code review | Repository **Settings → Copilot → MCP servers** ([docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers)) |

If you have an older `.vscode/mcp.json`, that's the format for VS Code's deprecated Local harness. The [VS Code MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) covers how to forward or migrate it.

### Setting Up Basic MCP Configuration

Create `.mcp.json` at the root of your repository:

```json
{
  "mcpServers": {
    "project-metrics": {
      "type": "stdio",
      "command": "node",
      "args": ["./scripts/mcp-metrics-server.mjs"],
      "env": {
        "CI_API_TOKEN": "${CI_API_TOKEN}"
      },
      "tools": ["*"]
    }
  }
}
```

The `${CI_API_TOKEN}` reference is read from the environment where the server runs. Don't commit literal secrets into this file.

### Example MCP Server Implementation

Here's a simple custom MCP server for project metrics, built with the official [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) (`npm install @modelcontextprotocol/server zod`):

```javascript
// scripts/mcp-metrics-server.mjs
import { McpServer } from '@modelcontextprotocol/server';
import { StdioServerTransport } from '@modelcontextprotocol/server/stdio';
import * as z from 'zod/v4';

const server = new McpServer({ name: 'project-metrics', version: '1.0.0' });

// Replace these with calls to your CI/CD and deployment systems
async function fetchBuildStatus(branch) {
  return { state: 'passing', branch, timestamp: new Date().toISOString() };
}
async function fetchDeploymentInfo(environment) {
  return { environment, version: '1.4.2', health: 'healthy' };
}

server.registerTool(
  'get_build_status',
  {
    description: 'Get the current build status for a branch',
    inputSchema: z.object({ branch: z.string().default('main') })
  },
  async ({ branch }) => ({
    content: [{ type: 'text', text: JSON.stringify(await fetchBuildStatus(branch)) }]
  })
);

server.registerTool(
  'get_deployment_info',
  {
    description: 'Get current deployment information for an environment',
    inputSchema: z.object({ environment: z.enum(['staging', 'production']) })
  },
  async ({ environment }) => ({
    content: [{ type: 'text', text: JSON.stringify(await fetchDeploymentInfo(environment)) }]
  })
);

await server.connect(new StdioServerTransport());
```

Open Copilot Chat in agent mode and ask "what's the build status on main?" to confirm the tool is being called.

## Advanced Configuration Tips

### Path-Specific Instructions

A folder of `development.md`/`staging.md`/`production.md` files under `.github/copilot-instructions/` isn't a thing Copilot reads. What it does support is **path-specific instructions**: `.github/instructions/*.instructions.md` files with an `applyTo` glob, which get applied when Copilot works on matching files.

```markdown
---
applyTo: "infra/**/*.tf"
---
# Terraform conventions
- Pin provider versions
- Never hardcode credentials; use variables backed by the secret store
- Every resource gets the standard `owner` and `cost-center` tags
```

See [Adding repository custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) for the formats each surface supports.

### Team-Specific Agents

Design custom agents (Step 5) for different team roles, one file each:

```
.github/agents/
├── frontend.agent.md   # React, CSS, accessibility, performance
├── backend.agent.md    # APIs, databases, security, scalability
└── devops.agent.md     # Infrastructure, deployment, monitoring
```

Want them in every repo? Put them in the `agents/` folder of your organization's `.github` or `.github-private` repository instead.

### Prepare the Cloud Agent's Environment

If your team assigns issues to Copilot cloud agent, add `.github/workflows/copilot-setup-steps.yml` so the agent starts with your dependencies installed. The job **must** be named `copilot-setup-steps`, and the file only takes effect from the default branch ([docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment)):

```yaml
name: "Copilot Setup Steps"
on:
  workflow_dispatch:
  push:
    paths: [.github/workflows/copilot-setup-steps.yml]
  pull_request:
    paths: [.github/workflows/copilot-setup-steps.yml]

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm
      - run: npm ci
```

### Integration with CI/CD

Add a lightweight check so broken Copilot configuration doesn't sneak in:

```yaml
# .github/workflows/copilot-config-check.yml
name: Validate Copilot Configuration
on: [push, pull_request]

jobs:
  validate-config:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Validate Copilot files
        run: |
          test -f .github/copilot-instructions.md || test -f AGENTS.md
          # MCP config must be valid JSON
          if [ -f .mcp.json ]; then python -m json.tool .mcp.json > /dev/null; fi
          # Every custom agent and skill needs a description in its front matter
          for f in .github/agents/*.agent.md .github/skills/*/SKILL.md; do
            [ -e "$f" ] || continue
            grep -q '^description:' "$f" || { echo "Missing description: $f"; exit 1; }
          done
```

## Summary and Key Takeaways

Setting up GitHub Copilot properly isn't just about getting AI suggestions – it's about creating a thoughtful, secure, and productive development environment. Here's your action plan:

### Immediate Actions
1. **Verify licensing** for all team members
2. **Create basic custom instructions** (start simple, iterate)
3. **Set up content exclusions** to protect sensitive data
4. **Package reusable workflows as skills** in `.github/skills/`

### Next Steps
1. **Define custom agents** in `.github/agents/` for your team's workflow
2. **Add an `AGENTS.md`** with build, test, and repo conventions
3. **Explore MCP integrations** with a shared `.mcp.json`
4. **Prepare `copilot-setup-steps.yml`** if you use Copilot cloud agent
5. **Regular review and updates** of your configuration

### Long-term Success
- **Monitor usage patterns** with [Copilot usage metrics](https://docs.github.com/en/copilot/concepts/billing-and-usage/copilot-usage-metrics) and adjust configurations accordingly
- **Collect team feedback** on what's working and what isn't
- **Stay updated** with new Copilot features and capabilities
- **Share best practices** across your organization

### Final Pro Tip

Remember, Copilot is a tool, not a replacement for good engineering practices. Your custom instructions and configurations should reinforce your team's values around code quality, security, and maintainability. The goal isn't to let AI write all your code – it's to make your team more productive while maintaining (or improving) your standards.

Now go forth and configure! Your future self (and your teammates) will thank you for taking the time to set things up properly from the start. Because nothing says "professional developer" like having an AI assistant that actually understands your codebase and follows your team's conventions.

*Happy coding, and may your AI suggestions always compile on the first try!*

---

**Additional Resources:**
- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [Awesome Copilot Repository](https://github.com/github/awesome-copilot)
- [Model Context Protocol](https://modelcontextprotocol.io/) and [MCP in Copilot](https://docs.github.com/en/copilot/concepts/customizations/mcp)
- [Custom agents configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [Support for custom instruction types](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [Copilot Best Practices Guide](https://docs.github.com/en/copilot/get-started/best-practices)

---

*Questions about Copilot configuration? Find me on [GitHub](https://github.com/jmassardo), [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), or [Bluesky](https://bsky.app/profile/jmassardo.bsky.social).*
