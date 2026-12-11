---
layout: post
title: "GitHub Copilot Mastery Part 4: Advanced Usage Techniques"
date: 2025-09-17 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github-copilot, ai, advanced-techniques, custom-instructions, mcp, developer-tools]
excerpt: "Unlock Copilot's advanced capabilities with custom instructions, content exclusions, advanced prompting, and MCP integration. Transform from casual user to Copilot expert."
---

Welcome to Part 4 of our GitHub Copilot Mastery series! If you've been following along from [Part 1](/blog/2025/09/11/github-copilot-mastery-part-1-prompt-crafting) through [Part 3](/blog/2025/09/15/github-copilot-mastery-part-3-ide-differences), you now have a solid foundation. It's time to level up with the advanced techniques that separate casual Copilot users from true power users.

These techniques will transform how you interact with AI assistance, making Copilot feel less like a tool and more like an intelligent coding partner who truly understands your preferences and project requirements.

> **Update (November 2026):** Several how-tos in the original version of this post described files, commands, and APIs that don't exist (or no longer exist): `.copilotignore`, `gh copilot`, a `copilot-cli-action`, and a public `copilotAPI`. I've replaced them with the documented equivalents and linked the official docs for each.

## Advanced Prompting: Beyond the Basics

While we covered prompt fundamentals in Part 1, advanced prompting involves sophisticated techniques that leverage Copilot's full reasoning capabilities.

### Multi-Context Prompting

Instead of single-purpose prompts, create prompts that provide multiple layers of context:

```python
# Context: E-commerce microservice for inventory management
# Requirements: High availability, sub-100ms response times
# Patterns: Follow DDD (Domain Driven Design) principles
# Testing: Include comprehensive error scenarios
# Database: PostgreSQL with read replicas for scaling

class InventoryService:
    """
    Handles inventory operations with eventual consistency guarantees.
    Must maintain ACID properties for critical stock updates.
    """
    def __init__(self, db_pool: ConnectionPool, cache: RedisCache):
        # Copilot now has rich context for all method suggestions
```

### Constraint-Based Prompting

Guide Copilot by specifying constraints and requirements:

```javascript
/**
 * Requirements:
 * - Must handle 10k+ concurrent connections
 * - Memory usage < 100MB per instance
 * - Zero-downtime deployments
 * - Graceful degradation when external APIs fail
 * - Comprehensive logging for observability
 * 
 * Constraints:
 * - No external dependencies beyond Express and standard library
 * - All async operations must have timeouts
 * - Error responses must not leak internal details
 */

const createUserManagementAPI = () => {
    // Copilot suggestions will respect all constraints
};
```

### Pattern-Driven Prompting

Establish patterns that Copilot can replicate across your codebase:

```typescript
// PATTERN: Repository with caching, error handling, and metrics
// Each method should: validate input, check cache, query DB, update cache, emit metrics

interface UserRepository {
    // Pattern established - Copilot will follow for all methods
    async findById(id: string): Promise<User | null> {
        // Validate input
        if (!id || typeof id !== 'string') {
            this.metrics.increment('user.repository.invalid_input');
            throw new ValidationError('Invalid user ID');
        }

        // Check cache first
        const cached = await this.cache.get(`user:${id}`);
        if (cached) {
            this.metrics.increment('user.repository.cache_hit');
            return JSON.parse(cached);
        }

        // Query database
        try {
            const user = await this.db.query('SELECT * FROM users WHERE id = ?', [id]);
            if (user) {
                await this.cache.set(`user:${id}`, JSON.stringify(user), 300);
                this.metrics.increment('user.repository.cache_miss');
                return user;
            }
            return null;
        } catch (error) {
            this.metrics.increment('user.repository.error');
            throw new DatabaseError('Failed to fetch user', error);
        }
    }

    // Copilot will now follow the established pattern for other methods
    async findByEmail(email: string): Promise<User | null> {
        // Similar pattern implementation suggested
    }
}
```

## Custom Instructions: Your AI Personality

Custom instructions are perhaps the most powerful advanced feature, allowing you to customize Copilot's behavior across all interactions.

### Setting Up Custom Instructions

Copilot reads instructions from files in your repository, so the whole team (and every Copilot surface) gets the same guidance:
- **Repository-wide**: `.github/copilot-instructions.md`
- **Path-specific**: `.github/instructions/*.instructions.md` with an `applyTo` glob (see Dynamic Instructions below)
- **Agent instructions**: `AGENTS.md` at the repository root, read by Copilot cloud agent, Copilot CLI, and VS Code

In VS Code, run **Chat: Open Customizations** from the Command Palette (Cmd/Ctrl + Shift + P) to create and manage these files, or just create them by hand. Personal instructions that follow you across repositories can live in your user profile ([VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)). The examples below are content you'd put in those files.

### Effective Instruction Categories

#### Development Philosophy
```markdown
# Development Standards

## Code Quality
- Prioritize readability over cleverness
- Include comprehensive error handling
- Add meaningful comments for complex logic
- Use TypeScript for all new JavaScript code
- Follow SOLID principles religiously

## Testing Approach  
- Write tests first (TDD approach)
- Include edge cases and error scenarios
- Mock external dependencies
- Aim for >90% code coverage
- Use descriptive test names that explain behavior

## Performance Considerations
- Optimize for maintainability first, performance second
- Include performance comments for complex operations
- Use async/await consistently
- Implement proper caching strategies
- Consider memory usage in data structures
```

#### Project-Specific Context
```markdown
# Project Context: E-commerce Platform

## Architecture
- Microservices with event-driven communication
- CQRS pattern for read/write separation
- PostgreSQL for transactional data
- Redis for caching and sessions
- RabbitMQ for event messaging

## Domain Language
- Customer: End user who purchases products
- Merchant: Seller who lists products
- Order: Complete purchase transaction
- Fulfillment: Order processing and shipping
- Inventory: Stock tracking and management

## Code Patterns
- Use Result<T, E> pattern for error handling
- Implement command/query separation
- All API responses use standard envelope format
- Include correlation IDs for request tracing
```

#### Technology Stack Preferences
```markdown
# Technology Stack

## Backend Preferences
- Node.js with TypeScript
- Express.js with custom middleware
- Prisma ORM for database operations
- Zod for runtime validation
- Winston for structured logging

## Frontend Preferences
- React with functional components
- React Query for data fetching
- Tailwind CSS for styling
- React Hook Form for form management
- Framer Motion for animations

## DevOps Preferences
- Docker for containerization
- GitHub Actions for CI/CD
- Terraform for infrastructure
- Monitoring with Prometheus/Grafana
```

### Dynamic Instructions

Writing "When working with React components:" headings in one big file relies on the model noticing them. The supported way to scope instructions is a separate `*.instructions.md` file per area, each with an `applyTo` glob in its front matter. Copilot applies a file only when it works on matching paths ([path-specific instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions)):

```markdown
<!-- .github/instructions/react.instructions.md -->
---
applyTo: "src/components/**/*.tsx"
---
- Use functional components with hooks
- Include TypeScript interfaces for props
- Implement error boundaries for components that might fail
- Use React.memo for performance optimization when appropriate
```

```markdown
<!-- .github/instructions/database.instructions.md -->
---
applyTo: "src/db/**/*.ts,migrations/**/*.sql"
---
- Always use parameterized queries to prevent SQL injection
- Include proper transaction handling
- Add connection pooling considerations
- Implement retry logic for transient failures
```

```markdown
<!-- .github/instructions/api.instructions.md -->
---
applyTo: "src/api/**/*.ts"
---
- Include comprehensive input validation
- Implement proper HTTP status codes
- Add request/response logging
- Include rate limiting considerations
- Document with OpenAPI/Swagger comments
```

(The HTML comments just label each file for this post. In the real files, the front matter must be the first thing in the file.)

## Content Exclusions: What Copilot Shouldn't See

Content exclusions help you control what Copilot can access, which is crucial for security, compliance, and performance.

### Setting Up Content Exclusions

Earlier versions of this post told you to create a `.copilotignore` file. That file doesn't exist, and Copilot ignores it. Content exclusion is a Copilot Business and Copilot Enterprise feature that you configure in GitHub settings ([Excluding content from GitHub Copilot](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot)).

### Repository-Level Exclusions

1. Go to the repository's **Settings**
2. In the sidebar, click **Copilot**, then **Content exclusion**
3. In "Paths to exclude in this repository," add a YAML list of [fnmatch](https://ruby-doc.org/core-2.5.1/File.html#method-c-fnmatch) patterns
4. Click **Save**

```yaml
# Sensitive configuration
- "/config/production.json"
- "/config/staging.json"
- "*.env*"
- "/secrets/**"

# Sensitive documentation
- "/internal-docs/**"
- "/compliance/**"
- "/legal/**"

# Test fixtures with sensitive data
- "/tests/fixtures/production-data/**"
- "/tests/fixtures/customer-data/**"
```

### Organization-Level Exclusions

Organization owners can set exclusions for many repositories at once under **Organization Settings → Copilot → Content exclusion**. Each key is a repository reference (or `"*"` for every repository), followed by its paths:

```yaml
"*":
  - "**/*.pem"
  - "**/*.key"
  - "**/*.p12"
  - "**/secrets/**"
octo-org/billing-service:
  - "/customer-data.*"
  - "/financial-records/**"
https://github.com/octo-org/legacy-app.git:
  - "/src/legacy/**"
```

Enterprise owners can set the same kind of rules for the whole enterprise.

### Know What Exclusions Do (and Don't Do)

Per the [content exclusion concept docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion), exclusions apply to inline suggestions, chat, and agents in the supported IDEs, plus Copilot CLI, the Copilot app, Copilot in the cloud, and Copilot code review. Keep these limits in mind:

- **Not a security boundary**: Agents running in an IDE or the CLI might still reach excluded content indirectly, for example through a script or build command that reads the file
- **Semantic leakage**: IDE-provided information such as types and symbols can still surface indirectly
- **Third-party MCP servers** aren't bound by exclusion rules
- **No per-branch rules**: There's no development vs. production variant. If a file is too sensitive for any branch, exclude it everywhere (or keep it out of the repository)

Exclusions aren't a performance tool either. Build outputs and `node_modules` don't need excluding for speed; agents use workspace search rather than reading everything.

## Adding Additional Context

Beyond basic file context, you can provide rich additional context to improve Copilot's understanding.

### Project Documentation Context

Create context-rich documentation that Copilot can reference:

```markdown
<!-- docs/architecture.md -->
# System Architecture

## Service Dependencies
- User Service depends on Auth Service
- Order Service depends on User Service and Inventory Service  
- Payment Service is isolated with external gateway integration
- Notification Service receives events from all other services

## Data Flow Patterns
1. API requests hit rate limiting middleware first
2. Authentication middleware validates JWT tokens
3. Business logic layer processes requests
4. Data access layer handles database operations
5. Event publishers send domain events
6. Background workers process async tasks

## Error Handling Strategy
- Use custom error classes with proper inheritance
- Include correlation IDs in all error logs
- Return user-friendly messages, log technical details
- Implement circuit breakers for external services
```

### Code Example Libraries

Create example libraries that demonstrate your preferred patterns:

```typescript
// examples/api-patterns.ts
/**
 * Standard API endpoint pattern
 * Use this template for all new endpoints
 */
export const standardEndpoint = {
    // Input validation with Zod
    validator: z.object({
        id: z.string().uuid(),
        name: z.string().min(1).max(100),
        email: z.string().email()
    }),

    // Handler with proper error handling
    handler: async (req: Request, res: Response) => {
        const correlationId = generateCorrelationId();
        
        try {
            // Validate input
            const input = validator.parse(req.body);
            
            // Business logic
            const result = await businessLogic.process(input);
            
            // Success response
            return res.status(200).json({
                success: true,
                data: result,
                correlationId
            });
            
        } catch (error) {
            logger.error('Endpoint error', { error, correlationId });
            
            if (error instanceof ValidationError) {
                return res.status(400).json({
                    success: false,
                    error: 'Invalid input',
                    correlationId
                });
            }
            
            return res.status(500).json({
                success: false,
                error: 'Internal server error',
                correlationId
            });
        }
    }
};
```

### Schema and Interface Context

Provide comprehensive type definitions:

```typescript
// types/domain.ts
/**
 * Core domain types for the application
 * These interfaces should be referenced in all related code
 */

export interface User {
    id: string;
    email: string;
    name: string;
    role: UserRole;
    permissions: Permission[];
    createdAt: Date;
    updatedAt: Date;
    lastLoginAt?: Date;
    isActive: boolean;
    metadata: UserMetadata;
}

export interface UserMetadata {
    preferences: UserPreferences;
    settings: UserSettings;
    profileCompletion: number; // 0-100
    verificationStatus: VerificationStatus;
}

// Include comprehensive JSDoc comments
/**
 * Represents a complete e-commerce order
 * @example
 * const order: Order = {
 *   id: "ord_123",
 *   customerId: "usr_456", 
 *   status: OrderStatus.PENDING,
 *   items: [{ productId: "prod_789", quantity: 2, price: 29.99 }],
 *   total: 59.98,
 *   createdAt: new Date()
 * };
 */
export interface Order {
    id: string;
    customerId: string;
    status: OrderStatus;
    items: OrderItem[];
    total: number;
    currency: string;
    shippingAddress: Address;
    billingAddress: Address;
    paymentMethod: PaymentMethod;
    createdAt: Date;
    updatedAt: Date;
    fulfillmentDate?: Date;
    trackingNumber?: string;
}
```

## MCP (Model Context Protocol) Integration

MCP allows you to extend Copilot's capabilities by connecting external tools and data sources.

### What is MCP?

MCP (Model Context Protocol) enables Copilot to interact with external systems, databases, APIs, and tools, dramatically expanding its capabilities beyond code completion.

### Where MCP Servers Are Configured

The JSON snippets in the original post (`"type": "database"`, `"capabilities": [...]`) weren't a real format. MCP configuration lists servers and how to launch or reach them; each server decides what tools it exposes. Where you put the configuration depends on where Copilot runs:

- **VS Code and Copilot CLI**: `.mcp.json` at the workspace root (shared with the team) or `~/.copilot/mcp-config.json` (personal), using a top-level `mcpServers` object ([VS Code MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration))
- **Copilot cloud agent and Copilot code review**: the repository's **Settings → Copilot → MCP servers** page ([Configuring MCP servers](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers))
- **Other IDEs**: Visual Studio, JetBrains, Eclipse, and Xcode each have their own MCP settings ([Extending Copilot Chat with MCP](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/extend-copilot-chat-with-mcp))

### Common MCP Use Cases

Here's a `.mcp.json` that wires up three common kinds of servers: a remote server (GitHub), a local server launched with `npx` (Playwright for browser testing), and your own custom server:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    },
    "company-standards": {
      "type": "stdio",
      "command": "node",
      "args": ["./tools/company-standards-mcp.mjs"],
      "env": {
        "STANDARDS_DIR": "${STANDARDS_DIR}"
      }
    }
  }
}
```

#### Database Integration
Most database vendors and cloud providers now publish MCP servers. Point one at a **read-only** development database and you can ask Copilot:
- "What's the schema for the users table?"
- "Explain this query's performance characteristics"
- "Suggest an index for this slow query"

#### API Documentation Integration
Serve your OpenAPI specs and internal API guides through an MCP server (or a custom one like the example below) so Copilot answers from your docs instead of guessing.

#### Monitoring and Observability
Observability platforms expose metrics, logs, and traces through MCP too. Being able to ask "what errors spiked after the last deploy?" from your editor is a genuine time saver. Check your vendor's docs for its server and authentication options.

### Building Custom MCP Servers

Create custom MCP servers for your specific needs with the official [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) (`npm install @modelcontextprotocol/server zod`). This one serves your team's standards documents as a tool:

```javascript
// tools/company-standards-mcp.mjs
import { McpServer } from '@modelcontextprotocol/server';
import { StdioServerTransport } from '@modelcontextprotocol/server/stdio';
import { readFile } from 'node:fs/promises';
import path from 'node:path';
import * as z from 'zod/v4';

const STANDARDS_DIR = process.env.STANDARDS_DIR ?? './docs/standards';
const server = new McpServer({ name: 'company-standards', version: '1.0.0' });

server.registerTool(
  'get_code_standards',
  {
    description: 'Get the team coding standards (linting, testing, docs, security) for a language',
    inputSchema: z.object({ language: z.enum(['typescript', 'python', 'java', 'go']) })
  },
  async ({ language }) => {
    const text = await readFile(path.join(STANDARDS_DIR, `${language}.md`), 'utf8');
    return { content: [{ type: 'text', text }] };
  }
);

await server.connect(new StdioServerTransport());
```

Ask Copilot in agent mode "what are our TypeScript testing standards?" and it will call the tool. For the full walkthrough, see [Part 5](/blog/2025/09/19/github-copilot-mastery-part-5-extending-copilot).

## Leveraging Copilot Agents from Other Tools

Copilot isn't limited to your editor. There are three documented ways to put it to work elsewhere: Copilot CLI in your terminal and scripts, Copilot cloud agent (formerly Copilot coding agent) for background work on GitHub, and APIs for building your own tools.

### CLI Integration

The old `gh copilot` extension stopped working in October 2025 ([deprecation notice](https://github.blog/changelog/2025-09-25-upcoming-deprecation-of-gh-copilot-cli-extension/)). Its replacement is [Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli), a full agent in your terminal:

```bash
# Install (also available via Homebrew and WinGet)
npm install -g @github/copilot

# Interactive session in the current repository
copilot

# One-shot, scriptable prompts
copilot -p "Create a Dockerfile for this Node.js application" --allow-tool='write'
copilot -p "Explain what complex-function.js does and flag any edge cases it misses" -s

# Pre-approve only the commands you're comfortable with
copilot -p "Summarize the last 5 commits" -s --allow-tool='shell(git log:*)'
```

`-p` runs a single prompt non-interactively, and `-s` prints only the agent's response. In non-interactive mode, any tool that isn't pre-approved is denied, so be explicit with `--allow-tool` ([Running Copilot CLI programmatically](https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/run-cli-programmatically)).

### Handing Work to Copilot Cloud Agent

For tasks that should run in the background and come back as a pull request, start a cloud agent session from wherever you are ([Starting Copilot sessions](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)):

```bash
# From the terminal with GitHub CLI
gh agent-task create "Add input validation to the /orders endpoint and cover it with tests"
gh agent-task list
gh agent-task view 123 --log

# From scripts with the REST API (public preview; Copilot Business or Enterprise)
gh api --method POST agents/repos/OWNER/REPO/tasks \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  -f prompt="Upgrade the project to Node 22 and fix any failing tests" \
  -F create_pull_request=true
```

You can also assign an issue to Copilot, start from the Agents tab on GitHub, delegate from your IDE, or use integrations like Slack, Microsoft Teams, Jira, Linear, and Azure Boards. See the [agent tasks REST API](https://docs.github.com/en/rest/agent-tasks/agent-tasks) for all parameters, including `custom_agent` and `base_ref`.

### IDE Extensions and Plugins

If you build VS Code extensions, you can contribute to Copilot's agent instead of wrapping it:
- Register [language model tools](https://code.visualstudio.com/api/extension-guides/ai/tools) that agent mode can call
- Or ship an MCP server that works in Copilot CLI and [IDEs with MCP support](https://docs.github.com/en/copilot/reference/copilot-feature-matrix).

[Part 5](/blog/2025/09/19/github-copilot-mastery-part-5-extending-copilot) covers both.

### Build Tool Integration

There's no `github/copilot-cli-action`. For pull request reviews, turn on automatic **Copilot code review** with a repository or organization ruleset (**Settings → Rules → Rulesets → New branch ruleset → Automatically request Copilot code review**; see [Configuring code review by GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)). For anything custom, run Copilot CLI in a workflow as documented in [Using Copilot CLI in GitHub Actions](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli-in-actions):

{% raw %}
```yaml
# .github/workflows/copilot-summary.yml
name: Summarize changes with Copilot
on: [push]

permissions:
  contents: read
  copilot-requests: write

jobs:
  copilot:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 2
      - name: Install Copilot CLI
        run: npm install -g @github/copilot
      - name: Run Copilot
        run: copilot -p "Use git show HEAD to summarize the changes in this commit" -s --allow-tool='shell(git show:*)'
        env:
          GITHUB_TOKEN: ${{ github.token }}
```
{% endraw %}

For more elaborate automation, GitHub recommends [GitHub Agentic Workflows](https://github.com/github/gh-aw).

### API Integration

There's no public `copilotAPI.complete()` endpoint. If you're building tools inside VS Code, the [Language Model API](https://code.visualstudio.com/api/extension-guides/ai/language-model) gives your extension access to Copilot's models, with the user's consent:

```typescript
import * as vscode from 'vscode';

export async function generateWithContext(
    prompt: string,
    projectContext: string,
    token: vscode.CancellationToken
): Promise<string> {
    const [model] = await vscode.lm.selectChatModels({ vendor: 'copilot' });
    if (!model) {
        throw new Error('No Copilot model available. Is the user signed in to Copilot?');
    }

    const messages = [
        vscode.LanguageModelChatMessage.User(`Project context:\n${projectContext}`),
        vscode.LanguageModelChatMessage.User(prompt)
    ];

    const response = await model.sendRequest(messages, {}, token);
    let result = '';
    for await (const chunk of response.text) {
        result += chunk;
    }
    return result;
}
```

Call it from a user-initiated command, since the first request triggers a consent dialog. Outside VS Code, script Copilot CLI with `copilot -p` or start cloud agent tasks with the REST API shown above.

## Advanced Performance Optimization

Fine-tune Copilot for optimal performance in your development environment.

### Context Window Management

Optimize what Copilot sees to improve suggestions:

```typescript
// Organize imports to provide clear context
import { Database } from './core/database';
import { Logger } from './utils/logger';
import { ValidationError, DatabaseError } from './errors';
import { UserRepository } from './repositories/user';
import type { User, CreateUserInput } from './types/user';

// Clear, contextual class definition
export class UserService {
    // Properties provide context for method suggestions
    private db: Database;
    private logger: Logger;
    private userRepo: UserRepository;
    
    // Method signatures help Copilot understand patterns
    async createUser(input: CreateUserInput): Promise<Result<User, ValidationError>> {
        // Implementation with clear error handling patterns
    }
}
```

### Suggestion Quality Metrics

GitHub already tracks acceptance rates, active users, and agent usage for organizations and enterprises in the [Copilot usage metrics](https://docs.github.com/en/copilot/concepts/billing-and-usage/copilot-usage-metrics) dashboard and API, so start there. If you want your own in-house tracking on top of that, here's the shape of it (illustrative; Copilot doesn't expose a per-suggestion event API to extensions):

```typescript
// Illustrative: custom metrics for Copilot effectiveness
class CopilotMetrics {
    track(suggestion: CopilotSuggestion, outcome: 'accepted' | 'rejected' | 'modified') {
        this.metrics.increment(`copilot.suggestion.${outcome}`);
        
        if (outcome === 'modified') {
            this.analyzeModifications(suggestion.original, suggestion.modified);
        }
    }
    
    generateEffectivenessReport() {
        return {
            acceptanceRate: this.calculateAcceptanceRate(),
            topPatterns: this.findMostAcceptedPatterns(),
            improvements: this.suggestImprovements()
        };
    }
}
```

## Key Takeaways

Master these advanced techniques to become a Copilot expert:

1. **Advanced prompting** provides multi-layered context for better suggestions
2. **Custom instructions** personalize Copilot to your development style
3. **Content exclusions** protect sensitive data and improve performance
4. **Additional context** through documentation and examples improves accuracy
5. **MCP integration** extends Copilot's capabilities beyond code completion
6. **Copilot CLI and cloud agent** bring Copilot into your terminal, scripts, and backlog

## What's Next

In [Part 5 of this series](/blog/2025/09/19/github-copilot-mastery-part-5-extending-copilot), we'll explore how to build custom extensions and MCP servers that extend Copilot's capabilities. We'll cover building your own tools that leverage Copilot's AI capabilities.

Start implementing these advanced techniques gradually. Each one builds on the others, and the combination creates a truly powerful AI-assisted development environment.

## Additional Resources

- [Custom Instructions Concepts](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)
- [Adding Repository Custom Instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions)
- [Content Exclusion Concepts](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion)
- [Excluding Content from Copilot](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli)
- [Agent Tasks REST API](https://docs.github.com/en/rest/agent-tasks/agent-tasks)

---

*This post is part 4 of the GitHub Copilot Mastery series. Coming up: Building extensions and custom tools that leverage Copilot's capabilities. Find me on [GitHub](https://github.com/jmassardo), [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), or [Bluesky](https://bsky.app/profile/jmassardo.bsky.social).*
