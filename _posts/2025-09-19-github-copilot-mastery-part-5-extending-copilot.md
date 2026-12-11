---
layout: post
title: "GitHub Copilot Mastery Part 5: Extending Copilot with Custom Tools"
date: 2025-09-19 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github-copilot, extensions, mcp-servers, automation, developer-tools]
excerpt: "Learn to build custom extensions, MCP servers, and tools that extend GitHub Copilot's capabilities. Create your own AI-powered development workflow integrations."
---

Welcome to Part 5 of our GitHub Copilot Mastery series! We've covered the fundamentals in [Parts 1-4](/blog/2025/09/11/github-copilot-mastery-part-1-prompt-crafting), and now it's time for the most exciting part: building your own tools and extensions that leverage Copilot's AI capabilities.

This is where you transform from a Copilot user to a Copilot ecosystem builder. We'll explore building VS Code extensions, creating MCP servers, and integrating Copilot into custom development workflows. By the end of this post, you'll have the knowledge to create tools that make Copilot work exactly how you want it to.

> **Update (November 2026):** The original version of this post built everything on a `CopilotIntegration` class with methods like `generateCode()` and `reviewPullRequest()`. That API never existed, so none of those examples could run. I've rebuilt the examples on the extension points GitHub and VS Code actually document: the VS Code Language Model and Language Model Tools APIs, MCP servers, Copilot CLI, and Copilot cloud agent.

## Building VS Code Extensions with Copilot Integration

VS Code extensions can integrate with Copilot to create powerful, context-aware development tools that feel native to your workflow.

### Pick the Right Extension Point

VS Code's [AI extensibility overview](https://code.visualstudio.com/api/extension-guides/ai/ai-extensibility-overview) lays out the supported options:

| You want to... | Use |
|----------------|-----|
| Call Copilot's models from your own commands, code actions, or views | [Language Model API](https://code.visualstudio.com/api/extension-guides/ai/language-model) (`vscode.lm`) |
| Give agent mode a new capability that needs editor APIs | [Language Model Tools API](https://code.visualstudio.com/api/extension-guides/ai/tools) |
| Connect Copilot to an external system from the CLI or a supported IDE | An [MCP server](https://modelcontextprotocol.io/) |
| Package skills, agents, and MCP servers into one installable bundle | An [agent plugin](https://code.visualstudio.com/docs/agent-customization/agent-plugins) |

Two older paths are gone. Chat participants (the `@name` handlers) are deprecated and not supported in VS Code's Copilot harness. GitHub App-based Copilot Extensions were sunset on November 10, 2025 ([changelog](https://github.blog/changelog/2025-09-24-deprecate-github-copilot-extensions-github-apps/)); MCP servers replace them.

That sunset didn't remove GitHub Apps as an authentication option for services. [Server-to-server authentication for the Copilot SDK](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) is generally available. It uses short-lived GitHub App installation tokens and bills usage to the organization where the app is installed; this is separate from the retired Extensions integration.

### Extension Development Setup

First, let's set up the development environment:

```bash
# Install the extension generator
npm install -g yo generator-code

# Generate a new extension
yo code

# Choose "New Extension (TypeScript)"
# Extension name: copilot-custom-tools
# Identifier: copilot-custom-tools
# Description: Custom tools that integrate with GitHub Copilot
```

### Basic Extension Structure

Everything in this section goes through one small helper that wraps the Language Model API. The first call shows a consent dialog, so only call it from user-initiated actions like commands:

```typescript
// src/copilot.ts
import * as vscode from 'vscode';

export async function askCopilot(
    prompt: string,
    token: vscode.CancellationToken
): Promise<string> {
    const [model] = await vscode.lm.selectChatModels({ vendor: 'copilot' });
    if (!model) {
        throw new Error('No Copilot model available. Sign in to GitHub Copilot first.');
    }

    const response = await model.sendRequest(
        [vscode.LanguageModelChatMessage.User(prompt)],
        {},
        token
    );

    let text = '';
    for await (const chunk of response.text) {
        text += chunk;
    }
    return text;
}
```

```typescript
// src/extension.ts
import * as vscode from 'vscode';
import { askCopilot } from './copilot';

export function activate(context: vscode.ExtensionContext) {
    context.subscriptions.push(
        vscode.commands.registerCommand('copilot-custom-tools.generateWithContext', () =>
            vscode.window.withProgress(
                { location: vscode.ProgressLocation.Notification, title: 'Asking Copilot...', cancellable: true },
                (_progress, token) => generateCodeWithCustomContext(token)
            )
        )
    );
}

async function generateCodeWithCustomContext(token: vscode.CancellationToken) {
    const editor = vscode.window.activeTextEditor;
    if (!editor) return;

    const request = await vscode.window.showInputBox({ prompt: 'What should Copilot generate?' });
    if (!request) return;

    // Build an enhanced prompt with project context (see ProjectContextAnalyzer below)
    const projectContext = await new ProjectContextAnalyzer().analyzeProject();
    const prompt = [
        `Project frameworks: ${projectContext.framework.join(', ')}`,
        `Language: ${editor.document.languageId}`,
        `Task: ${request}`,
        'Reply with code only, no Markdown fences.'
    ].join('\n');

    const suggestion = await askCopilot(prompt, token);
    await editor.edit((edit) => edit.insert(editor.selection.active, suggestion));
}
```

Declare the command under `contributes.commands` in `package.json` as usual. No other configuration is needed: the extension uses whatever Copilot models the user's plan and policies allow.

### Advanced Extension Features

#### Context-Aware Code Generation

```typescript
// src/contextAnalyzer.ts
export class ProjectContextAnalyzer {
    async analyzeProject(): Promise<ProjectContext> {
        const workspaceFolder = vscode.workspace.workspaceFolders?.[0];
        if (!workspaceFolder) throw new Error('No workspace found');

        return {
            framework: await this.detectFramework(workspaceFolder),
            architecture: await this.analyzeArchitecture(workspaceFolder),
            patterns: await this.extractCodePatterns(workspaceFolder),
            dependencies: await this.analyzeDependencies(workspaceFolder),
            standards: await this.loadCodingStandards(workspaceFolder)
        };
    }

    private async detectFramework(workspace: vscode.WorkspaceFolder): Promise<string[]> {
        const packageJsonPath = vscode.Uri.joinPath(workspace.uri, 'package.json');
        
        try {
            const content = await vscode.workspace.fs.readFile(packageJsonPath);
            const packageJson = JSON.parse(content.toString());
            
            const frameworks = [];
            if (packageJson.dependencies?.react) frameworks.push('react');
            if (packageJson.dependencies?.express) frameworks.push('express');
            if (packageJson.dependencies?.['@nestjs/core']) frameworks.push('nestjs');
            if (packageJson.devDependencies?.jest) frameworks.push('jest');
            
            return frameworks;
        } catch {
            return [];
        }
    }

    private async extractCodePatterns(workspace: vscode.WorkspaceFolder): Promise<CodePattern[]> {
        const patterns: CodePattern[] = [];
        
        // Analyze existing code to extract patterns
        const files = await vscode.workspace.findFiles('**/*.{ts,js,tsx,jsx}');
        
        for (const file of files.slice(0, 10)) { // Limit for performance
            const content = await vscode.workspace.fs.readFile(file);
            const text = content.toString();
            
            // Extract function patterns
            const functionPatterns = this.extractFunctionPatterns(text);
            patterns.push(...functionPatterns);
            
            // Extract class patterns
            const classPatterns = this.extractClassPatterns(text);
            patterns.push(...classPatterns);
        }
        
        return patterns;
    }
}
```

#### Custom Command Integration

```typescript
// src/commands/generateComponent.ts
import * as vscode from 'vscode';
import { askCopilot } from '../copilot';

export class ComponentGenerator {
    async generateReactComponent(
        name: string,
        type: ComponentType,
        token: vscode.CancellationToken
    ): Promise<void> {
        const context = await this.buildComponentContext(name, type);
        
        const prompt = `
        Generate a React ${type} component named ${name}.
        
        Project Context:
        - Framework: ${context.framework}
        - Styling: ${context.styling}
        - State Management: ${context.stateManagement}
        - Testing: ${context.testing}
        
        Requirements:
        - Follow project conventions: ${context.conventions.join(', ')}
        - Include TypeScript interfaces
        - Add proper error handling
        - Include basic tests
        - Follow accessibility best practices
        `;

        const component = await askCopilot(prompt + '\nReturn only the component code.', token);
        const tests = await askCopilot(
            `Write ${context.testing} tests for this component. Return only code.\n\n${component}`,
            token
        );
        
        // Create component file
        await this.createComponentFile(name, component);
        
        // Create test file
        await this.createTestFile(name, tests);
        
        // Update exports
        await this.updateExports(name);
    }

    private async buildComponentContext(name: string, type: ComponentType): Promise<ComponentContext> {
        const projectAnalyzer = new ProjectContextAnalyzer();
        const projectContext = await projectAnalyzer.analyzeProject();
        
        return {
            name,
            type,
            framework: projectContext.framework,
            styling: this.detectStylingLibrary(projectContext),
            stateManagement: this.detectStateManagement(projectContext),
            testing: this.detectTestingLibrary(projectContext),
            conventions: await this.loadComponentConventions()
        };
    }
}
```

#### Intelligent Code Review

For pull requests, [Copilot code review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review) already does this on GitHub. A local pre-review of uncommitted changes is still handy, and the built-in Git extension's API gives you the diff:

```typescript
// src/codeReview.ts
import * as vscode from 'vscode';
import { askCopilot } from './copilot';

interface ReviewIssue {
    file: string;
    line: number;
    severity: 'high' | 'medium' | 'low';
    category: 'security' | 'performance' | 'quality' | 'bug';
    message: string;
}

export class CopilotCodeReviewer {
    async reviewWorkingTree(token: vscode.CancellationToken): Promise<ReviewIssue[]> {
        const git = vscode.extensions.getExtension('vscode.git')?.exports.getAPI(1);
        const repo = git?.repositories[0];
        if (!repo) {
            throw new Error('No Git repository found');
        }

        const diff: string = await repo.diff();
        if (!diff) return [];

        const prompt = `
        Review this diff for security vulnerabilities, performance issues,
        maintainability problems, and likely bugs.
        Respond with only a JSON array of objects with the keys
        file, line, severity (high|medium|low), category (security|performance|quality|bug), message.

        ${diff}
        `;

        const raw = await askCopilot(prompt, token);
        // Models sometimes wrap JSON in a code fence; strip it before parsing
        const json = raw.replace(/^```(json)?\s*|```\s*$/g, '');
        return JSON.parse(json) as ReviewIssue[];
    }
}
```

Feed the results into a `vscode.DiagnosticCollection` and they show up in the Problems panel like any other linter.

### Contributing Tools to Agent Mode

Instead of building your own UI around the model, you can hand agent mode a new tool and let it decide when to call it. Declare the tool in `package.json`:

```json
"contributes": {
    "languageModelTools": [
        {
            "name": "copilot-custom-tools_projectContext",
            "displayName": "Project Context",
            "toolReferenceName": "projectContext",
            "canBeReferencedInPrompt": true,
            "userDescription": "Summarize frameworks and coding standards for this workspace",
            "modelDescription": "Returns the frameworks, dependencies, and coding standards detected in the current workspace. Use it before generating new files so the output matches project conventions.",
            "inputSchema": { "type": "object", "properties": {} }
        }
    ]
}
```

Then register the implementation on activation:

```typescript
// src/tools/projectContextTool.ts
import * as vscode from 'vscode';

export class ProjectContextTool implements vscode.LanguageModelTool<Record<string, never>> {
    async invoke(
        _options: vscode.LanguageModelToolInvocationOptions<Record<string, never>>,
        _token: vscode.CancellationToken
    ) {
        const context = await new ProjectContextAnalyzer().analyzeProject();
        return new vscode.LanguageModelToolResult([
            new vscode.LanguageModelTextPart(JSON.stringify(context, null, 2))
        ]);
    }
}

// in activate():
context.subscriptions.push(
    vscode.lm.registerTool('copilot-custom-tools_projectContext', new ProjectContextTool())
);
```

Users can now type `#projectContext` in chat, and agent mode will call the tool on its own when the description matches the task. See the [Language Model Tools guide](https://code.visualstudio.com/api/extension-guides/ai/tools) for confirmation messages and `when` clauses.

## Building MCP Servers

MCP (Model Context Protocol) servers extend Copilot's capabilities by connecting it to external systems and data sources. Unlike extension tools, an MCP server works in every IDE that supports MCP, in Copilot CLI, and (when configured on the repository) in Copilot cloud agent.

### MCP Server Fundamentals

The original version of this section used the SDK's low-level `Server` class with hand-written `tools/list` handlers. The official [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) now provides `McpServer`, which handles schemas and routing for you. Install it with `npm install @modelcontextprotocol/server zod`:

```javascript
// mcp/dev-server.mjs
import { McpServer } from '@modelcontextprotocol/server';
import { StdioServerTransport } from '@modelcontextprotocol/server/stdio';
import { readFile, readdir } from 'node:fs/promises';
import path from 'node:path';
import * as z from 'zod/v4';

const DOCS_DIR = process.env.DOCS_DIR ?? './docs';
const server = new McpServer({ name: 'dev-tools', version: '1.0.0' });

// Resources: read-only context the user (or agent) can attach
server.registerResource(
  'architecture',
  'project://architecture',
  { title: 'Project Architecture', description: 'Current architecture and patterns', mimeType: 'text/markdown' },
  async (uri) => ({
    contents: [{ uri: uri.href, text: await readFile(path.join(DOCS_DIR, 'architecture.md'), 'utf8') }]
  })
);

// Tools: actions the agent can call on its own
server.registerTool(
  'get_coding_standards',
  {
    description: 'Get project coding standards for a language',
    inputSchema: z.object({ language: z.enum(['typescript', 'python', 'go']) })
  },
  async ({ language }) => ({
    content: [{ type: 'text', text: await readFile(path.join(DOCS_DIR, 'standards', `${language}.md`), 'utf8') }]
  })
);

await server.connect(new StdioServerTransport());
```

### Registering the Server with Copilot

For VS Code and Copilot CLI, add the server to `.mcp.json` at the root of your repository so the whole team gets it (or to `~/.copilot/mcp-config.json` for just you):

```json
{
  "mcpServers": {
    "dev-tools": {
      "type": "stdio",
      "command": "node",
      "args": ["./mcp/dev-server.mjs"],
      "env": { "DOCS_DIR": "./docs" }
    }
  }
}
```

The [VS Code MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) covers every field. For Copilot cloud agent and code review, add servers under the repository's **Settings → Copilot → MCP servers** ([docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers)).

### Database Integration MCP Server

Before writing your own, check whether your database vendor already ships an MCP server; most major ones do. If you need something custom, the pattern is one tool per question you want Copilot to be able to answer. Connect with a **read-only** user:

```javascript
// added to mcp/dev-server.mjs (npm install pg)
import pg from 'pg';

const pool = new pg.Pool({ connectionString: process.env.READONLY_DATABASE_URL });

server.registerTool(
  'explain_query',
  {
    description: 'Show the PostgreSQL execution plan for a SELECT query to help diagnose performance',
    inputSchema: z.object({ query: z.string().regex(/^\s*select\b/i, 'Only SELECT queries are allowed') })
  },
  async ({ query }) => {
    const { rows } = await pool.query(`EXPLAIN (FORMAT JSON) ${query}`);
    return { content: [{ type: 'text', text: JSON.stringify(rows[0], null, 2) }] };
  }
);
```

Plain `EXPLAIN` (without `ANALYZE`) plans the query without running it, and the read-only user is your real safety net.

### API Documentation MCP Server

Same idea for your OpenAPI specs: a tool that searches them so Copilot answers from your actual API instead of guessing:

```javascript
// added to mcp/dev-server.mjs
server.registerTool(
  'find_api_endpoint',
  {
    description: 'Search the OpenAPI specs in docs/api for endpoints matching a keyword',
    inputSchema: z.object({ keyword: z.string().min(2) })
  },
  async ({ keyword }) => {
    const matches = [];
    for (const file of await readdir(path.join(DOCS_DIR, 'api'))) {
      const spec = JSON.parse(await readFile(path.join(DOCS_DIR, 'api', file), 'utf8'));
      for (const [route, ops] of Object.entries(spec.paths ?? {})) {
        for (const [method, op] of Object.entries(ops)) {
          const text = `${method.toUpperCase()} ${route} ${op.summary ?? ''}`;
          if (text.toLowerCase().includes(keyword.toLowerCase())) matches.push(`${file}: ${text}`);
        }
      }
    }
    return { content: [{ type: 'text', text: matches.join('\n') || 'No matching endpoints' }] };
  }
);
```

Once Copilot can find the endpoint, asking it to "generate a typed client for the orders API" works far better than it does from memory.

## Leveraging Copilot Agents from External Tools

Outside the editor, you have two documented building blocks: [Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli), which you can script with `copilot -p`, and [Copilot cloud agent](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github) (formerly Copilot coding agent), which you can start from the GitHub CLI or the [agent tasks REST API](https://docs.github.com/en/rest/agent-tasks/agent-tasks).

### CLI Tool Integration

You don't need to reinvent a Copilot CLI; you can wrap the real one. This team CLI shells out to `copilot -p` (install it with `npm install -g @github/copilot`) and pre-approves only what each command needs:

```typescript
#!/usr/bin/env node
// src/cli/devCopilot.ts
import { Command } from 'commander';
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';

const run = promisify(execFile);

async function copilot(prompt: string, allowTools: string[] = []): Promise<string> {
    const args = ['-p', prompt, '-s', ...allowTools.map((t) => `--allow-tool=${t}`)];
    const { stdout } = await run('copilot', args, { maxBuffer: 10 * 1024 * 1024 });
    return stdout;
}

const program = new Command();

program
    .name('dev-copilot')
    .description('Team shortcuts built on GitHub Copilot CLI')
    .version('1.0.0');

program
    .command('generate <type>')
    .description('Generate code that follows our conventions')
    .requiredOption('-n, --name <name>', 'Name of the component/service/etc')
    .option('-f, --framework <framework>', 'Target framework', 'react')
    .action(async (type, options) => {
        // Copilot CLI reads .github/copilot-instructions.md and AGENTS.md automatically
        const output = await copilot(
            `Create a ${options.framework} ${type} named ${options.name}, with tests, following this repo's conventions.`,
            ['write']
        );
        console.log(output);
    });

program
    .command('review')
    .description('Review uncommitted changes before you push')
    .action(async () => {
        const output = await copilot(
            'Review the uncommitted changes (git diff) for security issues, bugs, and performance problems. List findings by file and line.',
            ['shell(git diff:*)']
        );
        console.log(output);
    });

program.parseAsync();
```

In non-interactive mode, any tool that isn't pre-approved is denied, which is exactly what you want in a script ([Running Copilot CLI programmatically](https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/run-cli-programmatically)).

### Build Tool Integration

Calling a model on every webpack build (as the original version of this section did) is slow and nondeterministic. Run AI steps as explicit scripts instead, and let your build stay a build. For example, generating missing type definitions once:

```json
{
  "scripts": {
    "types:generate": "copilot -p \"For each .js file in src/ without a matching .d.ts file, write accurate TypeScript declarations next to it. Then run npm run typecheck and fix any errors.\" --allow-tool='write' --allow-tool='shell(npm run typecheck)'"
  }
}
```

Review the result like any other change before committing it.

### CI/CD Integration

**Pull request review.** Skip the custom code and turn on automatic Copilot code review with a ruleset: **Settings → Rules → Rulesets → New branch ruleset → Automatically request Copilot code review** ([docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)). An organization ruleset can cover multiple repositories according to its repository and branch targets. Reviews on drafts and on each new push are separate options.

**Release notes and other summaries.** Run Copilot CLI in a workflow as documented in [Using Copilot CLI in GitHub Actions](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli-in-actions). The `copilot-requests: write` permission lets the built-in `GITHUB_TOKEN` authenticate:

{% raw %}
```yaml
# .github/workflows/release-notes.yml
name: Draft release notes
on:
  push:
    tags: ['v*']

permissions:
  contents: write
  copilot-requests: write

jobs:
  notes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - name: Install Copilot CLI
        run: npm install -g @github/copilot
      - name: Draft notes
        run: |
          PREV=$(git describe --tags --abbrev=0 "${GITHUB_REF_NAME}^" 2>/dev/null || git rev-list --max-parents=0 HEAD)
          copilot -p "Write release notes for ${GITHUB_REF_NAME} from git log ${PREV}..${GITHUB_REF_NAME}. Group into Features, Bug fixes, and Breaking changes. Output Markdown only." \
            -s --allow-tool="shell(git log:*)" > notes.md
        env:
          GITHUB_TOKEN: ${{ github.token }}
      - name: Create draft release
        run: gh release create "$GITHUB_REF_NAME" --draft --notes-file notes.md
        env:
          GH_TOKEN: ${{ github.token }}
```
{% endraw %}

**Hand off bigger work to cloud agent.** When CI finds something that needs real changes (a failing nightly dependency upgrade, say), a workflow can start a cloud agent task and request a pull request. The [agent tasks API](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-via-the-api) is in public preview and requires user-to-server authentication; it doesn't accept the Actions `GITHUB_TOKEN` or a GitHub App installation token. Creating tasks requires Copilot Business or Enterprise. This example uses a fine-grained personal access token with the **Agent tasks** repository permission (read and write) stored as a secret:

{% raw %}
```yaml
      - name: Ask Copilot to fix the upgrade
        if: failure()
        run: |
          gh api --method POST "agents/repos/${GITHUB_REPOSITORY}/tasks" \
            -H 'X-GitHub-Api-Version: 2026-03-10' \
            -f prompt="The nightly dependency upgrade failed in run ${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/runs/${GITHUB_RUN_ID}. Upgrade the dependencies and fix the failing tests." \
            -F create_pull_request=true
        env:
          GH_TOKEN: ${{ secrets.COPILOT_AGENT_TASKS_TOKEN }}
```
{% endraw %}

## Custom Workflow Integrations

Create sophisticated workflows that leverage Copilot throughout the development process. Instead of one giant orchestrator class, the documented approach is to describe the workflow once (as a custom agent or a skill) and then run it wherever you need it.

### Automated Code Generation Workflow

The original multi-step `CodeGenerationWorkflow` (analyze requirements, design, generate components, tests, docs) maps directly onto a [custom agent](https://docs.github.com/en/copilot/reference/custom-agents-configuration). Put the process in `.github/agents/feature-builder.agent.md`:

```markdown
---
name: feature-builder
description: Builds a feature end to end from a written spec, with tests and docs
tools: ['read', 'edit', 'search', 'execute']
---
You turn feature specs into working, tested code. For every request:

1. Restate the requirements and constraints, and list open questions in the PR description
2. Propose the components and where they live, following docs/architecture.md
3. Implement each component using the existing patterns in the codebase
4. Add unit and integration tests, and run the test suite until it passes
5. Update the README or docs/ for any new behavior or configuration
```

Then run it in the background on GitHub, from your terminal or a script:

```bash
gh api --method POST agents/repos/OWNER/REPO/tasks \
  -f prompt="$(cat specs/bulk-order-import.md)" \
  -f custom_agent=feature-builder \
  -F create_pull_request=true
```

Or interactively: pick **feature-builder** from the agents dropdown in VS Code, or run `copilot --agent=feature-builder` in Copilot CLI.

### Intelligent Refactoring Workflow

The heart of the original refactoring workflow was "apply one step, validate, roll back on failure." That loop is easy to run locally with Copilot CLI and Git:

```bash
#!/usr/bin/env bash
# scripts/refactor-steps.sh: apply a refactoring plan one step at a time
set -euo pipefail

while IFS= read -r step; do
  [ -z "$step" ] && continue
  echo "==> $step"
  copilot -p "Refactoring step: $step. Change only what this step requires." \
    -s --allow-tool='write' --allow-tool='shell(npm test)'

  if npm test; then
    git add -A && git commit -qm "refactor: $step"
  else
    echo "Step failed validation, rolling back"
    git reset -q --hard && git clean -fdq
  fi
done < refactoring-plan.txt
```

Each successful step becomes its own commit, so the rollback plan is just `git revert`. Ask Copilot (in plan mode) to write `refactoring-plan.txt` for you first, then review it before running the loop.

## Testing and Quality Assurance

Ensure your Copilot integrations work reliably and provide value.

### Testing Copilot Integrations

Model output isn't deterministic, so tests that assert on generated code (like the original `expect(result.code).toContain('useState')`) are flaky by design. Test the parts you control instead: your tools and MCP servers. The SDK's client package (`npm install -D @modelcontextprotocol/client`) can drive your server exactly the way Copilot does:

```javascript
// test/dev-server.test.mjs (run with: node --test)
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { Client } from '@modelcontextprotocol/client';
import { StdioClientTransport } from '@modelcontextprotocol/client/stdio';

test('dev-tools MCP server exposes working tools', async () => {
  const client = new Client({ name: 'test-client', version: '1.0.0' });
  await client.connect(new StdioClientTransport({ command: 'node', args: ['mcp/dev-server.mjs'] }));

  const { tools } = await client.listTools();
  assert.ok(tools.some((t) => t.name === 'find_api_endpoint'));

  const result = await client.callTool({ name: 'find_api_endpoint', arguments: { keyword: 'orders' } });
  assert.match(result.content[0].text, /GET \/orders/);

  await client.close();
});
```

For manual poking, the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) gives you a UI for any server: `npx @modelcontextprotocol/inspector node mcp/dev-server.mjs`.

To check prompts and instructions end to end, keep a few representative tasks and run them through `copilot -p` on a schedule, then review the output by hand or with your normal linters and tests.

### Performance Monitoring

For adoption and acceptance numbers across your organization, use the built-in [Copilot usage metrics](https://docs.github.com/en/copilot/concepts/billing-and-usage/copilot-usage-metrics) dashboard and API. For your own tools, a small wrapper around `askCopilot` or your CLI calls is enough to see which operations are slow or failing:

```typescript
// src/monitoring/copilotMetrics.ts
export class CopilotMetrics {
    private metrics: Map<string, Metric> = new Map();

    trackRequest(operation: string, duration: number, success: boolean) {
        const key = `copilot.${operation}`;
        
        if (!this.metrics.has(key)) {
            this.metrics.set(key, {
                count: 0,
                totalDuration: 0,
                successes: 0,
                failures: 0,
                avgDuration: 0
            });
        }

        const metric = this.metrics.get(key)!;
        metric.count++;
        metric.totalDuration += duration;
        
        if (success) {
            metric.successes++;
        } else {
            metric.failures++;
        }
        
        metric.avgDuration = metric.totalDuration / metric.count;
    }

    getEfficiencyReport(): EfficiencyReport {
        const operations = Array.from(this.metrics.entries());
        
        return {
            totalRequests: operations.reduce((sum, [_, metric]) => sum + metric.count, 0),
            averageResponseTime: this.calculateOverallAverageResponseTime(),
            successRate: this.calculateOverallSuccessRate(),
            mostUsedOperations: this.getMostUsedOperations(),
            slowestOperations: this.getSlowestOperations(),
            recommendations: this.generateOptimizationRecommendations()
        };
    }
}
```

## Key Takeaways

Building custom Copilot integrations unlocks powerful possibilities:

1. **VS Code extensions** use the Language Model API for custom features and the Language Model Tools API to extend agent mode
2. **MCP servers** connect Copilot to external systems and databases in the CLI and IDEs that support MCP
3. **Copilot CLI** (`copilot -p`) brings Copilot to scripts and command-line workflows
4. **CI/CD integration** combines automatic Copilot code review, Copilot CLI in Actions, and cloud agent tasks
5. **Custom agents** capture complex workflows once and run them locally or in the cloud
6. **Testing and monitoring** focus on the tools you control, plus GitHub's usage metrics

## What's Next

In [Part 6 (final) of this series](/blog/2025/09/21/github-copilot-mastery-part-6-use-cases), we'll explore real-world use cases that demonstrate the full power of GitHub Copilot. We'll cover debugging techniques, functionality analysis, refactoring strategies, testing automation, and security analysis.

Start with simple extensions and gradually build more complex integrations. The investment in custom tooling pays enormous dividends in development productivity and code quality.

## Additional Resources

- [VS Code Extension API](https://code.visualstudio.com/api)
- [AI Extensibility in VS Code](https://code.visualstudio.com/api/extension-guides/ai/ai-extensibility-overview)
- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
- [Copilot CLI Documentation](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli)
- [Agent Tasks REST API](https://docs.github.com/en/rest/agent-tasks/agent-tasks)
- [Copilot REST API](https://docs.github.com/en/rest/copilot) (management: seats, policies, and metrics, not code generation)
- [Extension Development Tutorial](https://code.visualstudio.com/api/get-started/your-first-extension)
- [MCP Server Examples](https://github.com/modelcontextprotocol/servers)

---

*This post is part 5 of the GitHub Copilot Mastery series. Next up: Real-world use cases that showcase the full potential of AI-assisted development. Find me on [GitHub](https://github.com/jmassardo), [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), or [Bluesky](https://bsky.app/profile/jmassardo.bsky.social).*
