---
layout: post
title: "Locking Down MCP: Setting Up a Registry and Enforcing Server Access"
date: 2026-02-26 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github, copilot, mcp, security, devops, ai, enterprise]
excerpt: "A practical guide to setting up an MCP registry, enforcing server access policies across IDEs, and understanding the current limitations you need to plan around."
---

## Introduction

Model Context Protocol (MCP) servers are one of the most powerful ways to extend AI-assisted development. They let your coding assistants reach out to databases, APIs, file systems, and all sorts of external tooling. That power is incredible for productivity, but if you're responsible for security or governance in your organization, it probably also made your eye twitch a little.

The good news: you can set up a curated MCP registry and enforce policies that restrict which servers your developers can actually use. The less good news: enforcement is still maturing, and there are caveats you need to understand before you rely on it as a hard security boundary.

This post walks through the end-to-end process of setting up an MCP registry, configuring allowlist policies at the organization and enterprise level, enforcing those policies across different IDEs, and understanding the gaps that still exist.

> **Updated November 2026:** The biggest change since this post was written: GitHub now recommends enforcing MCP access with an enterprise **`managed-settings.json`** allowlist and denylist (generally available), not the registry-based "Registry only" policy. The registry restriction is still in public preview, is documented as "not the recommended method," and is "not prioritized for development." A registry is still useful for discovery, and I've kept those steps, but if you're here for enforcement, jump to [Step 3](#step-3-enforce-with-managed-settingsjson-recommended). Sources: [MCP server usage in your company](https://docs.github.com/en/copilot/concepts/enterprise/mcp-management), [Configuring an MCP server allowlist for your enterprise](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist).

## What Is an MCP Registry?

The [MCP Registry](https://modelcontextprotocol.io/registry/about) is a centralized metadata repository for publicly accessible MCP servers. Think of it as a catalog that tells IDEs where to find servers, how to install them, and what they do. The official public registry is backed by major contributors like Anthropic, GitHub, PulseMCP, and Microsoft.

Key things to understand about the registry ecosystem:

- **The registry hosts metadata, not code.** The actual server packages live on npm, PyPI, Docker Hub, etc. The registry just points to them.
- **The official public registry uses namespace authentication** to verify that servers come from their claimed sources. Server names follow a reverse DNS format (e.g., `io.github.username/server-name`) tied to verified GitHub accounts or domains. This prevents impersonation on the public registry, but does not apply when you host your own.
- **The public registry is not designed for private servers.** If your MCP servers are internal-only, you need to host your own registry.

For enterprise and organizational use, the real value is in creating your own private registry that contains only the servers you have vetted and approved. This becomes the foundation for enforcement.

## Step 1: Create Your MCP Registry

You have two main options for hosting a registry.

### Option A: Self-Host a Registry

At its core, an MCP registry is a set of HTTPS endpoints that serve metadata about included MCP servers. You can stand one up by:

- **Forking the official open-source registry** from the [`modelcontextprotocol/registry`](https://github.com/modelcontextprotocol/registry) repository and hosting it yourself.
- **Running the registry locally with Docker** for testing.
- **Building a custom implementation** that conforms to the v0.1 specification.

Your self-hosted registry must support these endpoints:

| Endpoint | Purpose |
|---|---|
| `GET /v0.1/servers` | Returns a list of all included MCP servers |
| `GET /v0.1/servers/{serverName}/versions/latest` | Returns the latest version of a specific server |
| `GET /v0.1/servers/{serverName}/versions/{version}` | Returns the details for a specific version of a server |

You also need CORS headers on all `/v0.1/servers` endpoints so Copilot can make cross-origin requests from the IDE:

```http
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type
```

> **Important:** Use the v0.1 specification. The original v0 is now considered unstable and should not be implemented.

### Option B: Use Azure API Center

If you are already in the Azure ecosystem, [Azure API Center](https://learn.microsoft.com/en-us/azure/api-center/register-discover-mcp-server) provides a fully managed MCP registry with automatic CORS configuration and built-in governance features. It offers a free tier for basic cataloging and discovery.

To use it:

1. Complete the initial setup in Azure following the [Azure API Center MCP docs](https://learn.microsoft.com/en-us/azure/api-center/register-discover-mcp-server).
2. Include any local MCP servers in your registry with their correct server IDs.
3. Enable anonymous access in the visibility settings so Copilot can fetch the registry.
4. Copy your API Center endpoint URL for policy configuration.

> **Note:** When configuring the registry URL later, use the base URL for your API Center **including the workspace path**, in the format `https://SERVICE-NAME.data.REGION.azure-apicenter.ms/workspaces/WORKSPACE-NAME` (for example, `https://contoso-apic.data.eastus.azure-apicenter.ms/workspaces/default`). Don't add route suffixes like `/v0.1/servers`. Copilot appends the v0.1 path itself, and the extra suffix will cause errors. ([Source](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/restrict-based-on-registry))

## Step 2: Configure Access Policies

Once your registry is up, you need to set GitHub Enterprise policies that point developers to it and (optionally) restrict them to only the servers it contains.

> **Heads up:** The "Restrict MCP access to registry servers" setting below is the public preview, name-matching approach. If you're going to adopt the `managed-settings.json` allowlist in Step 3, GitHub recommends setting this restriction back to **Allow all** (and optionally clearing the registry URL) so you have one source of truth and no conflicting policies. Keeping the registry URL for discovery only is fine.

> **Note:** If you are using other AI tools, you'll have to review the docs for them to see if they have enforcement options. Also note that some IDEs currently only support manual configuration of the registry. See the IDE section below.

### Enterprise-Level Configuration

Enterprise-level policies override organization-level settings and apply uniformly across all orgs in the enterprise.

1. Navigate to your profile picture > **Enterprise** > **AI controls**.
2. In the sidebar, click **MCP**.
3. Set **MCP servers in Copilot** to **Enabled everywhere**.
4. Enter your registry URL in the **MCP Registry URL** field and click **Save**.
5. Under **Restrict MCP access to registry servers**, choose:
   - **Allow all** - No restrictions. All MCP servers can be used.
   - **Registry only** - Only servers from your registry may run. This also blocks [Copilot connectors](https://docs.github.com/en/copilot/concepts/customizations/copilot-connectors), so pick **Allow all** if your developers need connectors.

### Organization-Level Configuration

If your enterprise does not set a blanket policy, or if you are managing a standalone organization:

1. Navigate to **Organization Settings** > **Copilot** > **Policies**.
2. Set **MCP servers in Copilot** to **Enabled**.
3. Enter your registry URL in the **MCP Registry URL (optional)** field and click **Save**.
4. Under **Restrict MCP access to registry servers**, choose **Allow all** or **Registry only** (same connector caveat as above).

The policy takes effect immediately for developers in the scope.

### Policy Resolution for Multiple Seats

If a developer has Copilot seats from multiple organizations or enterprises, GitHub resolves conflicts automatically:

1. **Scope wins** - Enterprise policies override organization policies.
2. **Strictness wins** - "Registry only" [takes precedence](https://docs.github.com/en/copilot/reference/enterprise-administrators/mcp-private-registry-enforcement#policy-resolution-for-users-with-multiple-seats) over "Allow all."
3. **Recency breaks ties** - If scope and strictness match, the most recently uploaded registry is applied.

## Step 3: Enforce with managed-settings.json (Recommended)

This is the part that didn't exist in a usable form when I first wrote this post, and it closes several of the gaps in the caveats section below. Enterprise managed settings let you define `allowedMcpServers` and `deniedMcpServers` in a single file that clients enforce and users can't override locally.

1. **Prerequisite:** the **MCP servers in Copilot** policy must still be enabled for the enterprise or the orgs where MCP should work.
2. **Create the file.** Most enterprises store it as `copilot/managed-settings.json` in a [`.github-private` repository](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/get-started) (server-managed). You can also push the same keys with MDM on macOS and Windows, or drop a file on the machine (file-based) for containers and Codespaces. See [Deploy managed settings](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/deploy-managed-settings).
3. **Define the lists.** Each entry uses exactly one matcher:
   - `serverUrl`: matches a remote server URL, with `*` wildcards for subdomains or path prefixes.
   - `serverCommand`: matches the exact command and arguments of a local stdio server. No wildcards.
   - `serverName`: matches the user-assigned label. Users choose these, so prefer URL or command matching when identity matters.

```json
{
  "allowedMcpServers": [
    { "serverUrl": "https://api.githubcopilot.com/*" },
    { "serverUrl": "https://mcp.internal.example.com/*" },
    { "serverCommand": ["npx", "@playwright/mcp@latest"] }
  ],
  "deniedMcpServers": [
    { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/"] }
  ]
}
```

How it evaluates:

- Built-in default servers, such as the built-in GitHub MCP server, are always allowed by these lists.
- For other servers in scope, deny matches take precedence. If `allowedMcpServers` is present, a server must also match an allow entry. That includes Copilot connectors: add `{ "serverUrl": "https://api.github.com/copilot-connectors/api/v1/connectors/*/mcp" }` to allow all connector URLs subject to the denylist, or list specific connector URLs.
- URLs or commands containing unresolved variables are blocked. A malformed allowlist or denylist is treated as an empty allowlist, blocking everything except built-in default servers. See [GitHub's evaluation order](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist).
- These lists cover servers in user and repository settings, but **not** servers defined in repository custom agent profiles. For those, use the cloud agent firewall to block the domains they need.

Server-managed settings apply to users who get their Copilot license from your enterprise. These two MCP keys apply to supported local clients and cloud sandbox sessions, but not GitHub Actions-backed Copilot cloud sessions. MDM and file-based settings apply on the device regardless of where the user's license comes from, but only to local clients. Updated server-managed settings normally arrive within about an hour; restarting the client or signing in again triggers a refresh.

**Alternative: distribute MCP through plugins.** If you already run a plugin marketplace, you can ship approved MCP server configs inside plugins and combine `strictKnownMarketplaces` with `strictPluginOnlyCustomization` (set for `mcp`) to block standalone user and project MCP configs. GitHub notes these source restrictions don't replace allowlists and denylists. Keep those if you need URL or command enforcement. See [Manage plugins and marketplaces](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/manage-plugin-marketplaces-and-plugins).

Per-client support for each key is listed in the [Enterprise managed settings reference](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings). Confirm every client your developers use is on a supported version before you retire the registry policy.

## Step 4: IDE-Specific Configuration

MCP registry and policy support varies by IDE. Here is the current state of support and the minimum versions required.

### Minimum Version Requirements

For the registry-based features from Steps 1 and 2, GitHub documents these minimum versions ([MCP private registry enforcement](https://docs.github.com/en/copilot/reference/enterprise-administrators/mcp-private-registry-enforcement)):

| Surface | Minimum Version | Notes |
|---|---|---|
| VS Code | 1.109.3+ | Also supports the `ChatMCP` device policy for source restrictions |
| Visual Studio | 18.4.0+ | Registry configuration via MCP settings |
| JetBrains IDEs | Copilot plugin 1.5.64+ | IntelliJ, PyCharm, WebStorm, GoLand, Rider, and more |
| Eclipse | Copilot 4.38+ | Registry browsing via Copilot Chat MCP icon |
| Xcode | Copilot for Xcode 0.47.0+ | Registry URL configurable in settings > Tools tab |
| Copilot CLI | 1.0.11+ | Registry appears as a discovery source in `/mcp search` |
| Copilot cloud agent | n/a | Supported |

For Eclipse, JetBrains, and Xcode, GitHub notes that MCP management features are supported in the pre-release versions of Copilot.

### VS Code: Enterprise Policy Enforcement

VS Code has the most mature enforcement story. IT administrators can deploy the `ChatMCP` enterprise policy via device management (MDM, GPO, etc.) to control which sources MCP servers can be installed from:

| Policy Value | Behavior |
|---|---|
| `allowed` | Developers can run MCP servers from any source |
| `registryOnly` | Developers can only run MCP servers from the configured registry |
| `off` | MCP server support is disabled entirely |

You can also override the default gallery URL using the `McpGalleryServiceUrl` policy to point at your private registry. When configured, developers see your curated server list when they search `@mcp` in the Extensions view.

Additional VS Code policies worth configuring alongside MCP:

- **`ChatToolsAutoApprove`** (set to `false`): Prevents "YOLO mode" where all tools run without approval prompts. Highly recommended.
- **`ChatToolsEligibleForAutoApproval`**: Granularly control which tools can or cannot be auto-approved.
- **`ChatAgentExtensionTools`** (set to `false`): Blocks extension-contributed tools while still allowing built-in and MCP tools.

### JetBrains IDEs

In JetBrains IDEs, developers access the MCP Registry via the MCP icon in the Copilot Chat window. From there they can browse and install servers from whichever registry is configured. Manual configuration goes into an `mcp.json` file accessible from the chat tools settings.

The GitHub org/enterprise-level "MCP servers in Copilot" policy gates whether MCP is available at all in JetBrains, but the `ChatMCP` device-level policy is VS Code-specific.

**Config file location:** The `mcp.json` lives under the IDE's configuration directory, which varies by OS and product:

| OS | Default Path |
|---|---|
| macOS | `~/Library/Application Support/JetBrains/<product><version>/` |
| Windows | `%APPDATA%\JetBrains\<product><version>\` |
| Linux | `~/.config/JetBrains/<product><version>/` |

Replace `<product><version>` with the specific IDE and version (e.g., `IntelliJIdea2025.3`, `PyCharm2025.3`).

**Desktop management:** JetBrains offers [IDE Provisioner](https://www.jetbrains.com/ide-services/ide-provisioner/) (part of JetBrains IDE Services, paid product) which can propagate global IDE settings, restrict plugins, and push configurations to developer machines via the Toolbox App. There is no MDM/GPO-style policy framework equivalent to VS Code's `ChatMCP`, but you could pre-deploy the `mcp.json` file to the correct path using your desktop management tool. Just be aware that this path changes with each major IDE version, so your deployment automation would need to account for that.

### Eclipse

Eclipse supports MCP registry browsing via the Copilot Chat MCP icon. Manual configuration is available through **Edit Preferences** > **GitHub Copilot** > **MCP**. Like JetBrains, it respects the GitHub-level MCP policy but does not have VS Code-style device policies.

**Config file location:** Eclipse stores its preferences (including MCP server configurations) as `.prefs` files under the workspace metadata directory:

```
<workspace>/.metadata/.plugins/org.eclipse.core.runtime/.settings/
```

**Desktop management:** Eclipse does not have a formal enterprise policy framework for MCP or AI settings. You could pre-seed the `.prefs` files via desktop management tooling, but this path is workspace-specific and not centralized per user. It is less practical than the VS Code or JetBrains approaches.

### Visual Studio

Visual Studio supports MCP servers configured via the chat panel's tools icon. It supports both remote (HTTP/SSE with OAuth) and local (stdio) servers. The `mcp.json` configuration is accessible through the Visual Studio UI.

**Config file location:** Visual Studio stores MCP configuration in an `mcp.json` file. When configured at the project level, this lives in the `.vs/` directory of the solution. User-level configuration is stored under the Visual Studio configuration directory (typically `%LOCALAPPDATA%\Microsoft\VisualStudio\<version>\`).

**Desktop management:** Visual Studio supports Group Policy and the Visual Studio Administrative Templates for enterprise configuration. However, MCP-specific policies (like VS Code's `ChatMCP`) are not available in Visual Studio at this time. You can pre-deploy an `mcp.json` file to the appropriate path via your desktop management tool.

### Xcode

Xcode requires the GitHub Copilot for Xcode extension. MCP registry browsing is accessed via **Settings** > **Tools** tab > **Browse MCP Servers** next to the MCP Registry URL field. Manual configuration is in the **MCP** tab under **Edit Config**.

## The Caveats (Read This Section Carefully)

Here is where we get real. Before you go all-in on MCP governance, you need to understand that some of the gaps you will encounter are not bugs in any particular tool. MCP is an emerging protocol. It was designed to make connecting AI models to external tools as simple and flexible as possible, and it accomplished that goal. What it did not ship with is built-in governance, access control, or enforcement. Those are being layered on by the ecosystem now, and they are still maturing.

The limitations below are a mix of "the protocol does not define this yet" and "the current tooling has not closed this gap." Knowing which is which will help you set realistic expectations.

### Limitations Inherent to MCP

These apply regardless of which AI coding tool you are using. If it speaks MCP, these limitations come along for the ride.

1. **MCP has no built-in governance layer.** The protocol itself defines how models talk to tools. Period. It does not define registries, allowlists, access control, or enforcement. Everything in this post about registries and policies? That is ecosystem tooling built on top of MCP by GitHub, Microsoft, and others. It is not baked into the protocol.

2. **Local config files are user-editable.** Every MCP host application (Copilot, Claude Desktop, Cursor, Windsurf, Codex, etc.) uses local JSON config files to define which servers to connect to. If a developer has access to their machine, they can edit those files. This is not a bug. It is just how computers work. No IDE policy can fully prevent a local user from modifying files they own.

3. **Enforcement is not cryptographic.** There is no signing or attestation in the MCP spec that ties a server name to a specific verified binary or endpoint. The registry policy matches on server name or ID only, so a determined user could point a recognized name at different code. *Update:* Copilot's `managed-settings.json` allowlist narrows this considerably by matching on the actual server URL or exact launch command, but it's still matching, not verifying what's behind that URL or package.

4. **Strict prevention of non-registry servers is still limited.** GitHub documents limits on the preview "Registry only" policy. With the managed-settings allowlist, users can still edit local configuration, but supported clients reject nonmatching servers in scope. Built-in default servers and MCP servers in repository custom agent profiles are exceptions, as explained above.

### Limitations Specific to GitHub Copilot Policies

These are boundaries of the current Copilot policy system, not MCP itself.

5. **The org/enterprise MCP policy only governs seats your org or enterprise assigns.** Users on Copilot Free, Copilot Pro, or Copilot Pro+ are not subject to organizational MCP policies, and server-managed settings only apply to users licensed by your enterprise. *Update:* MDM-managed and file-based managed settings apply on the device regardless of where the user's license comes from, so device management is how you cover mixed subscription types on corporate machines.

6. **The policy does not reach third-party host applications.** The "MCP servers in Copilot" policy controls Copilot's behavior. It has no effect on other MCP-capable tools like Cursor, Windsurf, Claude Desktop, or OpenAI Codex. If your developers use those tools alongside Copilot, you need separate governance for each.

### Limitations Specific to VS Code

7. **VS Code's own device policies are VS Code-only.** The `ChatMCP` and `McpGalleryServiceUrl` enterprise policies are deployed through VS Code's policy framework (MDM/GPO). They do not apply to JetBrains, Visual Studio, Eclipse, or Xcode. For cross-client enforcement, use Copilot's `managed-settings.json` (Step 3), which can also be delivered via MDM.

8. **`chat.mcp.discovery.enabled` can discover external configs.** If a developer has MCP servers configured in Claude Desktop, enabling this VS Code setting will auto-discover and import those server configurations, potentially bypassing your registry restrictions.

### What You Can Do Today

The governance story is clearly "version 1.0" territory, but that does not mean you are helpless. Most of these mitigations are solid for practical purposes. Remember, you are not trying to stop nation-state actors from bypassing your MCP registry. You are trying to keep well-intentioned developers from accidentally connecting to unvetted tools.

- **Use a `managed-settings.json` allowlist** with `serverUrl` and `serverCommand` matchers. This is GitHub's recommended, generally available control, and it's much harder to sidestep than "Registry only."
- **Keep a registry for discovery** if it helps developers find approved servers, but don't rely on "Registry only" as your enforcement layer.
- **Disable MCP entirely** if your security posture requires strict enforcement until better controls are available. This is the safest option for high-compliance environments.
- **Disable global auto-approval** (`ChatToolsAutoApprove = false`) so even approved tools require explicit confirmation before executing.
- **Combine with device management.** Deliver Copilot managed settings via MDM (and VS Code enterprise policies via MDM/GPO) so controls apply on the device before sign-in and regardless of which license a user signs in with.
- **Account for your full tool landscape.** If your developers use Cursor, Windsurf, Claude, Codex, or any other MCP-capable tool, each one needs its own governance approach. A Copilot-only policy leaves gaps.
- **Monitor and audit.** Keep an eye on what MCP servers are being used. Even without strict enforcement, visibility is valuable.
- **Educate your developers.** Make it clear which servers are approved, why the policy exists, and what the risks are. Most people are not trying to bypass security controls; they just need to know what the rules are.

## TL;DR

| Step | Action |
|---|---|
| **Create a registry** | Self-host from the open-source repo, or use Azure API Center |
| **Configure policies** | Enable "MCP servers in Copilot" and optionally set your registry URL for discovery |
| **Enforce across Copilot clients** | Define `allowedMcpServers` / `deniedMcpServers` in `managed-settings.json` (GA, recommended) |
| **Enforce in VS Code** | Optionally add `ChatMCP` and `McpGalleryServiceUrl` enterprise policies via MDM |
| **Understand the gaps** | Matching isn't cryptographic, custom agent profile MCP configs aren't covered by the lists, and third-party tools are not covered |
| **Mitigate** | Disable auto-approval, deliver managed settings via device management, monitor usage, and consider disabling MCP if strict enforcement is required |

MCP governance is clearly an area under active development. The bones are there, and with managed settings the enforcement story for Copilot clients is a lot better than it was in February. Just don't mistake "Registry only" for "impossible to bypass." Keep an eye on the [MCP allowlist docs](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist), the [registry restriction docs](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/restrict-based-on-registry), and the [MCP private registry enforcement reference](https://docs.github.com/en/copilot/reference/enterprise-administrators/mcp-private-registry-enforcement) for updates.

---

*Questions about MCP governance or registry setup? Find me on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
