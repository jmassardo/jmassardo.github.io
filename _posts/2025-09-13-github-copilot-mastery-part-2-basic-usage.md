---
layout: post
title: "GitHub Copilot Mastery Part 2: Basic Usage Fundamentals"
date: 2025-09-13 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github-copilot, ai, developer-tools, productivity, vscode]
excerpt: "Get up and running with GitHub Copilot's core features. Master code completions, next edit suggestions, and the Ask/Plan/Agent chat experiences that will transform your coding workflow."
---

Welcome back to the GitHub Copilot Mastery series! In [Part 1](/blog/2025/09/11/github-copilot-mastery-part-1-prompt-crafting), we covered the art of prompt crafting. Now it's time to get our hands dirty with the actual tools and features that make Copilot such a game-changer.

If you're still on the fence about Copilot or struggling to see its value, this post will change your perspective. We're going beyond the basic "it autocompletes my code" understanding to show you how Copilot can become your most valuable coding companion.

## Installing and Activating Copilot

Let's start with the basics—getting Copilot set up properly. I'm constantly amazed by how many developers skip the proper setup and then wonder why their experience is subpar.

### Prerequisites

Before you start, make sure you have:
- A [GitHub Copilot plan](https://docs.github.com/en/copilot/get-started/plans): Copilot Free works for getting started, and paid plans (Pro, Pro+, Max, Business, Enterprise) add larger monthly AI credit allowances and more features
- A supported IDE (we'll focus on VS Code, but Copilot works in many editors)
- An active internet connection (Copilot requires cloud connectivity)

### VS Code Installation

Setup got simpler since this post first went up. There used to be two extensions (GitHub Copilot and GitHub Copilot Chat); the first one has been folded into **GitHub Copilot Chat** (published by GitHub), and VS Code installs it for you ([Set up GitHub Copilot in VS Code](https://code.visualstudio.com/docs/setup/copilot)):

1. **Open VS Code** (keep it updated; Copilot features track the latest release)

2. **Turn on AI features**
   - Hover over the Copilot icon in the Status Bar and select **Use AI Features**
   - VS Code installs the required extension automatically

3. **Sign In to GitHub**
   - Choose a sign-in method and follow the authentication flow
   - If your account has no plan yet, you're enrolled in Copilot Free
   - Using a GHE.com account? Choose **Continue with GHE.com** instead

### Verification

Test that everything works:
```javascript
// Type this comment and press Enter
// Create a function that calculates compound interest
```

If Copilot is working, you should see a grayed-out suggestion appear. Press Tab to accept it.

## Code Completions: Your New Superpower

Code completions are where most people start with Copilot, and for good reason—they're immediately useful and surprisingly intelligent.

### How Completions Work

Copilot analyzes several factors to generate completions:
- Current file content and cursor position
- Open tabs and recently edited files
- Your coding patterns and style
- The broader context of your project

### Types of Completions

#### 1. Inline Completions
The most common type—Copilot suggests code as you type:

```python
def fibonacci(n):
    # Copilot suggests the entire function implementation
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

**Pro tip**: Don't just accept the first suggestion. Press `Alt+]` (or `Option+]` on Mac) to cycle through alternatives.

#### 2. Multi-line Completions
Copilot can suggest entire code blocks:

```typescript
interface User {
    id: string;
    name: string;
    email: string;
}

// Copilot might suggest an entire CRUD class
class UserService {
    // Complete implementation suggested here
}
```

#### 3. Context-Aware Completions
Copilot understands your existing code and suggests consistent patterns:

```javascript
const users = [
    { name: 'Alice', age: 30, city: 'New York' },
    { name: 'Bob', age: 25, city: 'San Francisco' }
];

// Copilot knows the structure and suggests appropriate operations
const adultUsers = users.filter(
    // Suggests: user => user.age >= 18
);
```

### Completion Best Practices

1. **Write descriptive comments first**: They guide Copilot's suggestions
2. **Use consistent naming conventions**: Copilot picks up on patterns
3. **Don't accept everything**: Review suggestions critically
4. **Experiment with alternatives**: Use keyboard shortcuts to see different options
5. **Provide context through imports**: Import statements help Copilot understand your stack

## Next Edit Suggestions: Predictive Coding

This is where Copilot starts feeling like magic. Next Edit Suggestions predict what you'll want to change next based on your current edits.

### How It Works

As you make changes to your code, Copilot analyzes the pattern and suggests logical next steps. It's like having a pair programmer who's always one step ahead.

### Example Scenarios

#### Refactoring Patterns
```javascript
// You change this:
const userName = user.name;
const userAge = user.age;

// Copilot suggests continuing the pattern:
const userEmail = user.email;  // <- Suggested next edit
const userCity = user.city;    // <- Another suggestion
```

#### Test Case Generation
```python
def test_user_creation():
    user = create_user("Alice", "alice@example.com")
    assert user.name == "Alice"
    # Copilot suggests: assert user.email == "alice@example.com"
```

#### Error Handling Patterns
```typescript
try {
    const data = await fetchUserData(userId);
    // If you add error handling here...
} catch (error) {
    console.error('Failed to fetch user data:', error);
    // Copilot might suggest similar patterns for other async calls in the file
}
```

## Ask/Plan/Agent: The Power Trio

This is where Copilot Chat really shines. The chat view gives you different ways to interact with Copilot beyond simple completions. When this post was first written the trio was Ask, Edit, and Agent. Edit mode has since been deprecated (more on that below), and the built-in **Plan** agent took its spot in the lineup.

### Ask Mode: Your AI Consultant

Use Ask mode when you need explanations, guidance, or code reviews.

**Example conversations:**
```
You: "Explain this regex: /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/"

Copilot: This is an email validation regex that breaks down as follows:
- ^ : Start of string
- [a-zA-Z0-9._%+-]+ : One or more alphanumeric characters, dots, underscores, etc.
- @ : Literal @ symbol
- [a-zA-Z0-9.-]+ : Domain name characters
- \. : Literal dot
- [a-zA-Z]{2,} : Top-level domain (2+ letters)
- $ : End of string
```

**Best practices for Ask mode:**
- Be specific about what you want to know
- Provide relevant code context
- Ask follow-up questions to dig deeper
- Use it for code reviews and optimization suggestions

### Edit Mode (Deprecated) and Inline Chat: AI-Powered Refactoring

Edit mode was deprecated in VS Code 1.110 and is being removed entirely ([VS Code 1.111 release notes](https://code.visualstudio.com/updates/v1_111)). For targeted changes, use inline chat in the editor, or ask Agent mode for a scoped edit and review the diff before you keep it.

**Example workflow:**
1. Select a function that needs improvement
2. Press Ctrl+I (Cmd+I on macOS) to open inline chat
3. Type: "Make this function more efficient and add error handling"
4. Review the diff and **Keep** or **Undo** the changes

**Common targeted-edit use cases:**
- Adding error handling to existing code
- Optimizing performance
- Converting between programming paradigms (imperative to functional)
- Adding type annotations
- Refactoring for better readability

### Agent Mode: Your AI Pair Programmer

[Agent mode](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-agent-mode) is now the default way to work in chat, and it does a lot more than talk. It plans the work, reads and searches your workspace, edits multiple files, runs terminal commands (with your approval), checks the results, and iterates until the task is done. It can also call tools from MCP servers you've configured.

**Example interaction:**
```
You: "I need to build a REST API for user management with authentication"

Agent: I'll help you build that. Let's start with the basic structure:

1. What framework would you prefer? (Express.js, FastAPI, Spring Boot, etc.)
2. What type of authentication? (JWT, sessions, OAuth)
3. What database will you use?

Based on your answers, I'll create the files, install dependencies,
and run the tests to confirm everything works:
- Route definitions
- Authentication middleware  
- Database models
- Input validation
- Error handling
```

For bigger features, start with the **Plan** agent (or type `/plan`) so you can review the approach before any code changes ([Using plan mode](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-plan-mode)).

## Copilot Cloud Agent: Asynchronous Assistance

**Copilot cloud agent** (formerly Copilot coding agent) isn't an IDE mode. Assigning an issue to Copilot starts a GitHub Actions-backed session that works on a branch and can open a pull request for review. That's distinct from an interactive cloud sandbox session, which you can steer from supported clients. Both fall under the [Copilot in the cloud policy](https://docs.github.com/en/copilot/get-started/whats-changing-with-copilot-in-the-cloud).

You start it by:
- Assigning an issue to **Copilot** on GitHub
- Starting a task from the **Agents** tab on GitHub or from Copilot Chat on GitHub
- Delegating work from your IDE (VS Code, JetBrains, Eclipse, and Visual Studio 2026)
- Running `gh agent-task create "your task"` from the terminal

See [Starting Copilot sessions](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions) for the full list.

### When to Use Cloud Agent

- **Well-scoped backlog items**: Bug fixes, test coverage gaps, small features
- **Work you don't need to watch**: Let it run while you focus on something else
- **Dependency and migration chores**: Repetitive changes across a codebase
- **Documentation updates**: Keep docs in sync with code changes

### Example: Building a Complete Feature

```
Issue #42 (assigned to Copilot):
"Create a user authentication system with login, logout, and JWT token management"

Copilot cloud agent works through it on a branch and in a pull request:

1. User model with password hashing
2. Authentication routes (login/logout/refresh)
3. JWT token utilities
4. Authentication middleware
5. Input validation
6. Error handling
7. Example usage

[Pushes commits to the PR branch, runs your tests, and requests your review]
```

You review the PR like any other teammate's work and leave comments to ask for changes.

### Advanced Agent Patterns

These prompts work well in Agent mode locally or as cloud agent tasks:

#### Project Analysis
"Analyze this codebase and suggest improvements for performance and maintainability"

#### Architecture Planning
"Design a microservices architecture for an e-commerce platform"

#### Code Migration
"Help me migrate this jQuery code to modern JavaScript with proper error handling"

## Integration Tips and Tricks

### Keyboard Shortcuts to Master
- `Tab`: Accept current suggestion
- `Esc`: Dismiss suggestion
- `Alt+]` / `Option+]`: Next suggestion
- `Alt+[` / `Option+[`: Previous suggestion
- `Alt+\` / `Option+\`: Trigger an inline suggestion
- `Ctrl+I` / `Cmd+I`: Inline chat

The full list for every IDE is in the [Copilot keyboard shortcuts reference](https://docs.github.com/en/copilot/reference/keyboard-shortcuts).

### Configuration Optimization

Add these to your VS Code settings for a better experience:

```json
{
    "github.copilot.enable": {
        "*": true,
        "yaml": true,
        "plaintext": false,
        "markdown": true
    },
    "github.copilot.nextEditSuggestions.enabled": true,
    "github.copilot.chat.localeOverride": "en"
}
```

All three are documented in the [VS Code AI settings reference](https://code.visualstudio.com/docs/agents/reference/ai-settings).

### Working with Different File Types

Copilot isn't just for code—it works with:
- **Configuration files** (JSON, YAML, TOML)
- **Documentation** (Markdown, reStructuredText)
- **SQL queries**
- **Shell scripts**
- **Infrastructure as Code** (Terraform, CloudFormation)

## Common Pitfalls and How to Avoid Them

### 1. Over-Reliance on Suggestions
❌ **Don't**: Accept every suggestion without review
✅ **Do**: Critically evaluate suggestions and understand the code

### 2. Ignoring Context
❌ **Don't**: Work in isolation without providing context
✅ **Do**: Write descriptive comments and use meaningful variable names

### 3. Treating Copilot as Infallible
❌ **Don't**: Assume all suggestions are correct and optimal
✅ **Do**: Test, review, and refactor Copilot's suggestions

### 4. Not Leveraging Chat Features
❌ **Don't**: Only use basic completions
✅ **Do**: Use Ask/Plan/Agent for complex tasks

## Key Takeaways

Master these fundamentals to unlock Copilot's potential:

1. **Set up properly**: Turn on AI features in VS Code and sign in with the right account
2. **Learn the modes**: Completions for speed, Chat for complexity
3. **Use keyboard shortcuts**: They dramatically improve workflow
4. **Provide context**: Better context leads to better suggestions
5. **Review everything**: Copilot is a tool, not a replacement for thinking
6. **Experiment**: Try different approaches and learn what works best

## What's Next

In [Part 3 of this series](/blog/2025/09/15/github-copilot-mastery-part-3-ide-differences), we'll explore how Copilot works across different IDEs. Each editor has its own strengths and quirks when it comes to AI assistance—knowing these differences can help you choose the right tool for each project.

Start practicing these basic usage patterns in your daily coding. The more you use Copilot's core features, the more natural they'll become, setting you up for success with the advanced techniques we'll cover later in this series.

## Additional Resources

- [Set up GitHub Copilot in VS Code](https://code.visualstudio.com/docs/setup/copilot)
- [Using agent mode](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-agent-mode)
- [Copilot Keyboard Shortcuts](https://docs.github.com/en/copilot/reference/keyboard-shortcuts)
- [VS Code AI Settings Reference](https://code.visualstudio.com/docs/agents/reference/ai-settings)

---

*This post is part 2 of the GitHub Copilot Mastery series. Coming up: IDE differences and how to optimize Copilot for your preferred development environment. Find me on [GitHub](https://github.com/jmassardo), [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), or [Bluesky](https://bsky.app/profile/jmassardo.bsky.social).*
