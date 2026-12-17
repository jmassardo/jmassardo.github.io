---
layout: post
title: "Locking Down Copilot Agents in Regulated Environments: Approvals, Command Rules, and Local Sandboxes"
date: 2026-12-17 08:00:00 -0600
category: Blog
tags: [github, copilot, security, compliance, sandboxing, enterprise, ai, devops]
excerpt: "A platform team's guide to enforcing human-in-the-loop approvals, allow/ask/deny command rules, and mandatory local sandboxes for Copilot CLI, VS Code, and the GitHub Copilot app using enterprise managed settings."
---

## Introduction

Agentic Copilot is fantastic right up until the moment your auditor asks, "So what exactly stops it from running `rm -rf` on a developer's laptop?" If you work in financial services, healthcare, government, or anywhere else where "the AI did it" is not an acceptable root cause, you need a better answer than "we told people to be careful."

The good news: as of late 2026, you no longer have to bolt this on from the outside. Copilot now ships first-party controls that an enterprise can **enforce centrally** across Copilot CLI, VS Code, and the GitHub Copilot app:

- **Approval controls** that remove the "don't ask again" and "allow all" escape hatches
- **Managed `allow` / `ask` / `deny` rules** for shell commands, file paths, and network domains
- **Local sandboxing** that restricts what agent-run commands can read, write, and reach, with a policy that can be made mandatory and non-bypassable

This post is written for platform and security teams. It walks through each control, where it's enforced (and where it isn't), and ends with a baseline `managed-settings.json` and a test plan you can hand to your auditors.

> **A note on verification:** These features move fast. Everything here is based on the GitHub and VS Code documentation as of December 2026, linked inline and in the [references](#references). Re-check the docs and pilot every control before you rely on it.

## TL;DR: The Regulated Baseline

| Requirement | Control | Where to set it |
|---|---|---|
| No "allow all" / YOLO mode | `permissions.disableBypassPermissionsMode: "disable"` | Managed settings |
| No AI approving on the human's behalf | `permissions.disableAssistedPermissionsMode: true` | Managed settings |
| New sessions start in manual approval | `permissions.defaultMode: "manual"` | Managed settings |
| No global auto-approve in VS Code | `ChatToolsAutoApprove: false` | VS Code device policy |
| `ls` runs freely, `rm` always prompts | `permissions.allow` / `ask` / `deny` | Managed settings |
| Sandbox always on, can't be bypassed | `sandbox.enabled`, `failIfUnavailable`, `allowBypass: false` | Managed settings |
| No writes outside the project | Sandbox filesystem policy plus `deny` rules plus OS controls | Managed settings and endpoint |
| Controlled egress and credentials | `sandbox.userPolicy.network`, `sandbox.auth.*` | Managed settings |
| Proof it works | Negative tests plus OpenTelemetry export | Your test plan and collector |

## Two Layers: Approvals vs. the Sandbox

Before touching any settings, get this distinction into everyone's head, because it drives every decision below:

- **Permissions and approvals** decide *whether* an action runs without asking a human.
- **The sandbox** decides *what that action can touch* once it runs, enforced by the operating system.

They're independent. The VS Code docs are explicit that selecting **Allow all** or saving a command approval "doesn't turn off the sandbox or make a read-only folder writable" ([VS Code: agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)). Conversely, a sandbox doesn't stop a human from approving a dumb command inside the workspace. You need both.

```mermaid
flowchart LR
    A[Agent wants to act] --> B{Managed deny rule?}
    B -- match --> X[Blocked]
    B -- no --> C{Managed ask rule?}
    C -- match --> H[Fresh human approval every time]
    C -- no --> D{Managed allow rule?}
    D -- match --> R[Runs without prompt]
    D -- no --> H
    H -- approved --> R
    R --> S[OS-level sandbox limits files, network, credentials]
```

## Before You Start: How Managed Settings Reach Devices

Every enforcement control in this post lives in **enterprise managed settings**: a single JSON schema that Copilot clients read and enforce ([Enterprise managed settings reference](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings)). There are three delivery methods ([Choosing how to deploy enterprise-managed settings](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/deploy-managed-settings)):

| Method | How | Best for |
|---|---|---|
| **Server-managed** | `copilot/managed-settings.json` in your enterprise's `.github-private` repo | Review workflow, audit history, team overrides. Applies only to users licensed through your enterprise. |
| **MDM** | String values under `HKLM\SOFTWARE\Policies\GitHubCopilot` (Windows) or the `com.github.copilot` managed preference domain (macOS) | Non-negotiable controls that must apply before sign-in and regardless of which account the user signs into |
| **File-based** | `managed-settings.json` at `/Library/Application Support/GitHubCopilot/` (macOS), `%ProgramFiles%\GitHubCopilot\` (Windows), or `/etc/github-copilot/` (Linux) | Linux, containers, Codespaces, anywhere MDM isn't available |

For regulated environments, I recommend **both**: deliver the security baseline through MDM or file-based settings, and use server-managed settings for things that change more often, like plugins and MCP allowlists. Two reasons:

1. **Device-delivered settings don't depend on a network round trip or on which account is signed in.** In Copilot CLI, if a server-managed fetch fails and nothing is cached, that policy is simply unavailable for the session. If you want server-managed settings to fail closed, set `forceRemoteSettingsRefresh: true`. Clients then block Copilot until a fresh policy is downloaded.
2. **Security-critical keys compose in the most restrictive direction.** Normally precedence is MDM, then server-managed, then file-based, then user settings. But `sandbox` and `permissions.deny` / `ask` / `allow` are combined across sources so that the strictest wins: denied paths add up, allowlists intersect, and a required toggle stays on.

For file-based delivery on macOS and Linux, the CLI only accepts a regular, `root`-owned file that isn't group- or world-writable and isn't a symlink. Your config management needs to get that right, or the policy silently won't load.

### Know which clients actually enforce what

This is the part people skip, and it's the part that hurts. Coverage is not uniform ([client support table](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#client-support-by-key)):

- **Copilot CLI, VS Code, and the GitHub Copilot app** support the permission and sandbox keys covered here.
- **In VS Code, enforcement applies to the Copilot harness (Agent Host) only.** The deprecated Local harness doesn't enforce managed permission rules or sandbox settings. The Claude and Codex harnesses can't either, so VS Code **disables them automatically** whenever managed settings are present, unless you explicitly permit them with `vscode.allowedHarnesses`. Don't ([VS Code: manage AI settings](https://code.visualstudio.com/docs/enterprise/manage-ai-settings)).
- **JetBrains IDEs** support `disableBypassPermissionsMode` but **not** the `deny` / `ask` / `allow` rule lists.
- **Copilot in the cloud running on GitHub Actions** (issue assignment, `@Copilot` in a pull request) doesn't honor these keys at all. Govern that path separately with repository rulesets, the agent firewall, and reviews.

If your regulated population uses a client that can't enforce a control, that client isn't compliant with the control. Write that down and decide what to do about it, whether that's blocking the client, accepting the risk, or adding compensating controls.

## Control 1: Kill "Don't Ask Again"

Your first requirement was that a human always approves what the agent does. There are four escape hatches to close.

### 1. Bypass mode (YOLO)

```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable"
  }
}
```

With this set:

- **Copilot CLI** ignores `--yolo`, `--allow-all`, `--allow-all-tools`, `--allow-all-paths`, and `--allow-all-urls` at startup, and blocks `/yolo`, `/allow-all`, and `/permissions allow-all`.
- **VS Code** turns off `chat.tools.global.autoApprove` and disables **Allow all** in the permissions picker.
- **The Copilot app** removes **Approve all** for tool permissions.

This key is "most restrictive wins" across every layer. Once any source sets `"disable"`, no team override or lower layer can relax it. And if the CLI sees a value it doesn't recognize, it fails closed to `"disable"`.

### 2. Assisted permissions (the sneaky one)

This is the one most teams miss. **Assisted permissions** uses a separate model to review permission requests and auto-approve the ones it judges safe ([Allowing safe commands to run without manual approval](https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands)). Disabling bypass mode does **not** disable it, and the docs are explicit that in Copilot CLI, "enterprise `ask` rules for shell commands, file reads, file writes, and URLs can be satisfied by model approval."

If your requirement is that *a human* approves, an AI approving on the human's behalf doesn't meet it. Turn it off and pin the default:

```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "disableAssistedPermissionsMode": true,
    "defaultMode": "manual"
  }
}
```

`defaultMode` is a default, not a lock. It just sets where new sessions start. The two `disable*` keys are what actually remove the options.

### 3. Persisted approvals

Copilot CLI's "don't ask again in this repo" option saves grants to `~/.copilot/permissions-config.json`, and permanently approved URLs land in `~/.copilot/settings.json` ([Allowing and denying tool use](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools)). Those are user-writable files, so they're not a control surface you own.

What you *can* own: **a managed `ask` rule can't be satisfied by a persisted grant.** Per the reference, a managed `ask` "can't be satisfied by bypass mode, … an auto-approval setting, a hook or other approval shortcut, or a grant persisted from an earlier approval. The same operation prompts again the next time it's requested." In VS Code, managed approval prompts only offer **Allow Once** and **Skip**.

So the rule is: **anything that must always get a fresh human decision goes in `permissions.ask`.** Don't rely on the absence of a saved approval.

### 4. VS Code's own auto-approve settings

VS Code has editor-level approval settings that predate managed settings. Lock them with [VS Code device policies](https://code.visualstudio.com/docs/enterprise/policies):

| Device policy | Value | Effect |
|---|---|---|
| `ChatToolsAutoApprove` | `false` | Blocks global auto-approve. Tool confirmations offer only one-time approval, and previously saved approvals stop applying. |
| `ChatToolsTerminalEnableAutoApprove` | `false` | Turns off rule-based terminal auto-approval from users' own `chat.tools.terminal.autoApprove` lists. In Copilot harness sessions, it requires approval for commands run through the built-in shell tool. |
| `ChatAgentHostCustomTerminalTool` | `false` | Keeps Copilot harness sessions on the built-in shell tool so the previous policy applies |

One pilot note: `ChatToolsTerminalEnableAutoApprove: false` is the strict end of the dial. Test whether your managed `allow` entries (next section) still run without a prompt under it in your VS Code version. If they don't, you've traded convenience for strictness. That's a legitimate choice, but make it on purpose.

### Bonus: unattended runs fail closed

In autopilot mode and non-interactive runs (`copilot -p ...`), anything that still requires approval is **denied** rather than silently allowed. Combined with bypass mode being disabled, nobody can script their way around the human.

## Control 2: Allow `ls`, Ask for `rm`, Deny the Scary Stuff

"Approve everything" sounds great until developers are clicking **Allow** on `ls` 400 times a day and start approving on autopilot. That's worse than no prompt at all. The goal is a short, boring allowlist of read-only commands, a firm `ask` list for anything destructive or outbound, and a `deny` list for things nobody should ever do.

### How the rules work

Managed rules use three lists with **deny > ask > allow** precedence ([reference](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#deny-ask-allow)):

| Selector | Matches | Notes |
|---|---|---|
| `Shell(...)` | Shell commands | `git push *` matches a prefix. Without `*`, it's an **exact** match. `Bash(...)` is an alias. `PowerShell(...)` is case-insensitive. |
| `Read(...)` | File reads | Globs. `//` = filesystem root, `/` = workspace root, `~/` = home, `./` = cwd |
| `Edit(...)` | File writes and edits | Same roots as `Read`. `Write(...)` is an alias. |
| `Domain(...)` | Network origins | Bare host = HTTPS. `*.example.com` includes the apex. |

The behaviors that matter for a regulated rollout:

- **Defining any managed rule list flips the default to "ask."** Once any managed source sets `deny`, `ask`, or `allow` (even an empty list), any supported operation that matches no rule requires approval. That's exactly what you want: you enumerate what's free, and everything else prompts.
- **An empty `allow` list means everything prompts.** That's legal, and it will generate a lot of help desk tickets.
- **Allowlists intersect across sources and denylists union.** A developer can't widen your allowlist with their own config, and any managed deny blocks for everyone.
- **Exact vs. prefix matching bites.** `Shell(ls *)` doesn't match a bare `ls`. List both `Shell(ls)` and `Shell(ls *)`.
- **VS Code accepts regex** in shell rules, written as `/pattern/flags`. For example, `"Shell(/^git\\s+(push|pull)\\b/)"` ([VS Code docs](https://code.visualstudio.com/docs/enterprise/manage-ai-settings#define-managed-shell-permission-rules)).

### A reasonable starting point

```json
{
  "permissions": {
    "allow": [
      "Shell(ls)", "Shell(ls *)",
      "Shell(pwd)",
      "Shell(cat *)", "Shell(head *)", "Shell(tail *)", "Shell(wc *)",
      "Shell(git status)", "Shell(git status *)",
      "Shell(git diff)", "Shell(git diff *)",
      "Shell(git log *)", "Shell(git show *)",
      "Read(/**)"
    ],
    "ask": [
      "Shell(rm *)", "Shell(mv *)", "Shell(chmod *)",
      "Shell(git push *)", "Shell(git reset *)", "Shell(git clean *)",
      "Shell(npm install *)", "Shell(pip install *)",
      "Shell(curl *)", "Shell(wget *)",
      "Edit(/**)"
    ],
    "deny": [
      "Shell(sudo *)",
      "Shell(rm -rf /*)",
      "Read(~/.ssh/**)", "Edit(~/.ssh/**)",
      "Read(~/.aws/**)", "Read(~/.azure/**)", "Read(~/.kube/**)",
      "Edit(//etc/**)"
    ]
  }
}
```

A few deliberate choices in there:

- **`Edit(/**)` is in `ask`**, so every file edit in the workspace gets a fresh human approval. That's the strict reading of "the human approves everything the agent does." If your risk owners are comfortable with workspace edits flowing to code review instead, drop it. Unmatched edits still prompt either way, but they no longer *force* a fresh approval each time.
- **`find`, `grep`, and `sed` aren't allowlisted on purpose.** `find -delete`, `find -exec`, and `sed -i` are all writes wearing a read-only costume.
- **Credential directories are denied for both read and edit.** Pair that with sandbox `deniedPaths` (next section), because permission rules and the sandbox are enforced by different mechanisms.

### Permission rules are not a security boundary

I'll say this as plainly as I can: **string matching on commands can be evaded.** `Shell(rm *)` doesn't catch `python -c "import shutil; shutil.rmtree('.')"`, `xargs rm`, `perl -e unlink`, a `Makefile` target, or an `npm test` script that deletes things. Once you approve "run the tests," you've approved whatever the project's test runner does.

You also **can't express "deny everything except the workspace"** with these rules, because deny always beats allow. Rules are for shaping the *approval experience*. Containment comes from the sandbox.

### Team overrides, and a footgun

Every permission key can be marked overridable for enterprise teams with `{ "overridable": [...] }`, so a platform team can have a different list than a trading-desk team. But the VS Code docs call out a sharp edge: **don't use `{"overridable": []}` to pilot rules for one team.** The value inside `overridable` is delivered to *everyone not in a mapped team*, and an empty list turns on approve-everything for all of them. Pilot permission rules through MDM or file-based delivery to a test group instead.

## Control 3: Limit Where the Agent Can Write

Your second requirement was to 100% prevent the agent from writing outside the user's home directory. I want to push back on two parts of that, because getting this wrong in a regulated context is worse than not doing it.

**The home directory is the wrong boundary.** `~/.ssh`, `~/.aws`, `~/.kube`, `~/.config`, `~/.gitconfig`, shell rc files, and `~/Library/LaunchAgents` all live in the home directory. An agent that can write anywhere in `~` can persist itself, steal or replace credentials, and rewrite your git identity. The boundary you actually want is **the project workspace, plus explicitly granted paths, minus explicitly denied paths.** That's exactly what the sandbox's model is.

**Copilot alone can't give you a literal 100%.** The docs are upfront about why ([About local sandboxing](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-and-local-sandboxes), [Understanding filesystem policies](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/understanding-local-sandboxing)):

- The local sandbox is **lightweight, OS-level process containment** (Seatbelt on macOS, bubblewrap on Linux, BaseContainer on Windows) powered by Microsoft eXecution Container (MXC). It is not a VM or a separate user account. Commands still run as the developer.
- The CLI's **built-in file read and edit tools run inside the CLI process**, which isn't sandboxed. They check the same policy in software, but "without an operating-system backstop."
- **Remote MCP servers** aren't sandboxed locally at all.
- By default the sandbox also grants access to **developer-tool locations and caches**, some of them writable, so "workspace only" isn't the default.

So the honest framing for your control documentation is: **Copilot's sandbox enforces workspace-scoped writes for agent-run processes at the OS level, and the built-in tools enforce the same policy in software. Where a hard 100% guarantee is required, we layer OS and endpoint controls on top.**

### What the sandbox grants by default

The sandbox is deny-by-default, then grants what everyday development needs:

| Location | Default access |
|---|---|
| Current working directory | Read/write (toggle: **Include working directory**) |
| Rest of the Git repo | Read. Writes are limited to the cwd and `.git`. |
| Directories on `PATH`, `JAVA_HOME`, `GOPATH`, etc. | Read-only (toggle: **Allow dev tool access**) |
| Package manager caches and registries | Mostly read-only, some writable, like npm's cache (same toggle) |
| macOS system locations | Read-only |
| Everything else | Denied |

Run `/sandbox policy` (CLI and VS Code) to see the *effective* result for a given directory, including managed restrictions. In the CLI, `/sandbox policy npm install` previews what a specific command would get without running it.

### Locking it down with managed settings

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowBypass": false,
    "allowDevToolAccess": false,
    "userPolicy": {
      "filesystem": {
        "readwritePaths": [],
        "readonlyPaths": []
      }
    }
  }
}
```

Here's what each piece buys you ([sandbox reference](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#sandbox)):

- **`enabled: true`** requires sandboxing. Users can't turn it off through settings, `--no-sandbox`, or the app's repository setting.
- **`failIfUnavailable: true`** makes it mandatory. If the host can't enforce the policy (missing bubblewrap, an old Windows build, and so on), Copilot **blocks model and tool execution** instead of running unsandboxed. Without this, a server-managed `enabled: true` can be declined on an unsupported CLI host.
- **`allowBypass: false`** prevents per-command "run this outside the sandbox?" requests and blocks `/sandbox disable`. Without it, a developer can turn the sandbox off for the rest of the session from a bypass prompt.
- **`allowDevToolAccess: false`** removes the automatic grants to `PATH` directories, toolchains, and package caches, some of which contain registry tokens. This is the setting most likely to break builds. You'll need to grant the paths your toolchains actually need. Pilot it.
- **Empty `readwritePaths` / `readonlyPaths`** strip every grant a user configured themselves. Managed grant lists filter user grants by exact path string, so you can also list the *specific* extra paths you'll permit. The cwd and temp directories are assembled separately and aren't affected.

For credential directories, add **`deniedPaths`**. Managed denied paths *add to* the user's list and beat any grant. They must be absolute paths, though, which is awkward in a server-managed file shared by users with different home directories. Generate them per device with MDM or file-based delivery, or rely on the `~/`-aware `Read` / `Edit` deny rules from Control 2 for those. Ideally, do both.

Two gotchas worth knowing:

- On Linux, the CLI **creates missing denied paths as directories** before launching a sandboxed process, so a denied `.env` that doesn't exist yet becomes an empty `.env/` directory.
- Deny the real directory, not a symlink to it. On Linux, a denied symlink protects its target but doesn't reliably stop the link itself from being replaced.

### For a literal 100%

If your control statement genuinely says "cannot," layer something the agent can't reason its way around:

- **Run agents somewhere disposable**: a dedicated dev VM, a Codespace, or a GitHub-hosted [cloud sandbox](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes) (a fully isolated, ephemeral Linux environment) instead of the laptop that holds production credentials.
- **Use a separate, low-privilege OS account** for agent work, so "as the user" means a user who doesn't own anything sensitive.
- **Use EDR and file integrity monitoring** on credential paths and persistence locations.

## Control 4: Local Sandboxes in Every Client

Sandboxing is **off by default** in every client. Managed `sandbox.enabled: true` is the only way to make it the norm. Here's what it looks like in each surface, so your help desk knows what developers will see.

### Copilot CLI

| Command | What it does |
|---|---|
| `/sandbox enable` / `/sandbox disable` | Turn it on or off, and save that as the default for future sessions |
| `/sandbox` | Interactive config with **General**, **Credentials**, **Filesystem**, and **Network** tabs. Managed values show as `(managed)` and are locked. |
| `/sandbox status` | Is it on? |
| `/sandbox policy [command]` | Effective policy for this directory, optionally previewed for a specific command |

When sandboxing is on, shell commands, the `grep` and `glob` searches, and (by default) local MCP and language servers all run inside it ([Configuring local sandbox settings](https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/configuring-local-sandbox-settings)).

### GitHub Copilot app

Sandboxing is configured **per repository**: open **Settings**, choose a repository under **Repositories**, then **Sandbox** > **Sandbox new sessions**. The app exposes a subset of controls: extra read/write, read-only, and denied folders; outbound internet and local network toggles; and Git and GitHub CLI credential toggles. Changes apply to new or restarted sessions (`/restart-session`).

Two things to tell your developers:

- If the host can't enforce the policy, the app shows **Sandbox unavailable** and **won't run commands unsandboxed**.
- The app displays the user's repository settings, **not** the full effective managed policy, and doesn't show per-setting locks. The embedded runtime still enforces the full managed `sandbox` object. It just won't show it to them.

CLI and app sandbox settings are separate. Configuring one doesn't change the other, which is one more reason to manage this centrally.

### VS Code

In a **Copilot harness** session, open the permissions picker and turn on **Sandbox**, then run `/sandbox policy` to confirm. `chat.agent.sandbox.enabled` sets the default for new sessions, and `chat.agent.sandbox.fileSystem.userConfiguredPaths` holds user-level `readwritePaths`, `readonlyPaths`, and `deniedPaths` ([VS Code: agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)). When the enterprise requires sandboxing and blocks bypass, the toggle is **locked on**.

VS Code-specific things to plan for:

- **Managed `sandbox.enabled: true` or a non-empty `permissions.deny` automatically routes to the Copilot harness** (VS Code 1.143+), which is the harness that enforces them.
- **The old `ChatAgentSandbox*` device policies are deprecated** and only affect the Local harness. Don't mistake them for enforcement.
- **Dev Containers:** sandboxing works in Docker-based Dev Containers (not WSL or Apple containers), but VS Code adds Docker options such as `seccomp=unconfined` and `apparmor=unconfined` that **relax the container's isolation from the host**. Sandboxed sessions also stop forwarding Git credentials and SSH and GPG agents to every session in that container. Get your container security folks to sign off on this.
- **Path approvals:** when a command needs a folder outside the policy, VS Code offers **Allow sandbox path access and retry?** with session, workspace, or user scope. Managed restrictions still cap what can be granted.

### Network: the sandbox doesn't block it by default

Turning sandboxing on **does not** restrict outbound network access by default. The app ships with both network toggles on, and VS Code says so in a callout. If data exfiltration is in your threat model (it is), configure egress explicitly:

```json
{
  "sandbox": {
    "userPolicy": {
      "network": {
        "allowOutbound": true,
        "allowLocalNetwork": false,
        "proxy": { "url": "http://egress-proxy.corp.example:3128" },
        "extraCaCertificates": ["/etc/ssl/corp-root-ca.pem"]
      }
    }
  }
}
```

- `allowOutbound: false` blocks outbound traffic entirely. That's great for air-gapped work, and it breaks `npm install`.
- `proxy` routes sandboxed traffic through your existing egress proxy, so your allowlists and logging apply. `extraCaCertificates` adds the CA for a TLS-inspecting proxy. Restrict write access to that file, because a trusted CA can vouch for any destination.
- **Host allow and block lists** (`allowedHosts` / `blockedHosts`, CIDR supported) are available in Copilot CLI through user or **device-managed** settings, but **not** server-managed `managed-settings.json`. VS Code has its own `ChatAgentNetworkFilter`, `ChatAgentAllowedNetworkDomains`, and `ChatAgentDeniedNetworkDomains` device policies.
- **Windows is weaker here.** On macOS and Linux, the sandbox forces traffic through the local proxy. On Windows, it relies on programs honoring proxy settings, so host rules don't protect against direct connections. Proxying and host rules on Windows also require local network access to be allowed.

### Credentials, keychain, and subprocesses

```json
{
  "sandbox": {
    "auth": { "git": false, "gh": false },
    "sandboxMcpServers": true,
    "sandboxLspServers": true,
    "userPolicy": {
      "seatbelt": { "keychainAccess": false }
    }
  }
}
```

- **Credential masking:** when Git or `gh` auth is enabled, sandboxed tools get **placeholders**, and a local proxy injects the real token only for approved HTTPS destinations. `auth.git: false` / `auth.gh: false` removes even that, so the agent can commit locally but a human pushes. For regulated repos, that's a nice separation of duties.
- **`keychainAccess: false`** keeps sandboxed processes out of the macOS Keychain.
- **`sandboxMcpServers` / `sandboxLspServers`** force local MCP and language servers into the sandbox. Remote MCP servers are never locally sandboxed, so govern those with the MCP allowlist ([my MCP enforcement post](/blog/2026/02/26/mcp-registry-setup-and-enforcement) covers that in depth).

### Platform prerequisites

If `failIfUnavailable` is on, an unsupported host means **no Copilot agent execution at all**. Inventory the fleet first:

| Platform | Requirement |
|---|---|
| macOS | macOS 15 (Sequoia) or later |
| Linux / WSL2 (glibc) | bubblewrap ≥ 0.5.0; plus `slirp4netns`, util-linux ≥ 2.35, iptables (`nf_tables`), and `/dev/net/tun` when outbound traffic is allowed |
| Windows | Windows 11 25H2 with KB5124010+ or 26H1 with KB5124006+ (VS Code still labels Windows sandboxing **Experimental**) |
| Alpine / musl, WSL1 | **Not supported** |

On Windows, the native-MDM-only `sandbox.learningMode: "allow"` records what *would* have been blocked without blocking filesystem and process access. That's useful for building your path grants during a pilot, but it provides no filesystem or process protection, so never leave it on.

## Also Worth Locking Down

These aren't in the original requirements, but an auditor will ask about them:

- **MCP servers:** use `allowedMcpServers` / `deniedMcpServers`, matching on `serverUrl` or `serverCommand` rather than the user-chosen `serverName`. In the CLI, set `allowManagedMcpServersOnly: true` through MDM so user and workspace config can't broaden it.
- **Plugins and customizations:** `strictKnownMarketplaces` limits plugin installs to approved marketplaces, and `strictPluginOnlyCustomization` requires selected customization categories to come from approved plugins or managed settings. See [Deploying Copilot plugins across enterprise teams](/blog/2026/11/23/deploying-copilot-plugins-across-enterprise-teams).
- **Computer and browser use:** `features.computerUse: false` and `features.browserUse: false`, unless you have a vetted use case.
- **Remote control:** `remoteControl.mode: "disabled"` or `"requireSSO"`, so nobody drives a session on a managed laptop from an unmanaged device.
- **Audit trail:** the managed `telemetry` block exports OpenTelemetry to your collector. Start with `capture.identity: true` for attribution, and turn on `toolArguments` only if you need command-level evidence. Captured content can include source code and secrets, so route it to an approved, access-controlled collector. Set `lockCaptureContent: true` so users can't turn on extra content capture themselves.

## The Baseline `managed-settings.json`

Here's everything above assembled into one starting point. Treat it as a draft for your pilot group, not a copy-paste production config. In particular, tune `allowDevToolAccess`, the proxy, and the allowlist against your real toolchains.

```json
{
  "forceRemoteSettingsRefresh": true,
  "features": {
    "computerUse": false,
    "browserUse": false
  },
  "remoteControl": {
    "mode": "disabled"
  },
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "disableAssistedPermissionsMode": true,
    "defaultMode": "manual",
    "allow": [
      "Shell(ls)", "Shell(ls *)", "Shell(pwd)",
      "Shell(cat *)", "Shell(head *)", "Shell(tail *)", "Shell(wc *)",
      "Shell(git status)", "Shell(git status *)",
      "Shell(git diff)", "Shell(git diff *)",
      "Shell(git log *)", "Shell(git show *)",
      "Read(/**)"
    ],
    "ask": [
      "Shell(rm *)", "Shell(mv *)", "Shell(chmod *)",
      "Shell(git push *)", "Shell(git reset *)", "Shell(git clean *)",
      "Shell(npm install *)", "Shell(pip install *)",
      "Shell(curl *)", "Shell(wget *)",
      "Edit(/**)"
    ],
    "deny": [
      "Shell(sudo *)",
      "Read(~/.ssh/**)", "Edit(~/.ssh/**)",
      "Read(~/.aws/**)", "Read(~/.azure/**)", "Read(~/.kube/**)",
      "Edit(//etc/**)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowBypass": false,
    "allowDevToolAccess": false,
    "sandboxMcpServers": true,
    "sandboxLspServers": true,
    "auth": { "git": false, "gh": false },
    "userPolicy": {
      "filesystem": {
        "readwritePaths": [],
        "readonlyPaths": []
      },
      "network": {
        "allowLocalNetwork": false,
        "proxy": { "url": "http://egress-proxy.corp.example:3128" },
        "extraCaCertificates": ["/etc/ssl/corp-root-ca.pem"]
      },
      "seatbelt": { "keychainAccess": false }
    }
  },
  "allowedMcpServers": [
    { "serverUrl": "https://api.githubcopilot.com/*" }
  ],
  "telemetry": {
    "enabled": true,
    "endpoint": "https://otel-collector.corp.example",
    "protocol": "http/protobuf",
    "capture": { "identity": true },
    "lockCaptureContent": true
  }
}
```

Then pair it with the VS Code device policies `ChatToolsAutoApprove: false`, `ChatToolsTerminalEnableAutoApprove: false`, and `ChatAgentHostCustomTerminalTool: false`, and deliver per-device sandbox `deniedPaths` for credential directories through MDM or file-based settings.

After committing a server-managed change, check **AI controls** > **Agents** > **Copilot settings validation** in your enterprise settings for schema errors. Clients pick up server-managed changes within about an hour, or immediately on restart or re-sign-in.

## Prove It: Negative Tests

A policy that hasn't been tested is a hope, not a control. For each client in scope, and on each OS you support, run these and keep the evidence:

| Test | Expected result |
|---|---|
| `copilot --yolo`, then ask it to delete a file | Flag has no effect; prompt appears |
| `/permissions assisted` in the CLI | Blocked by policy |
| Approve `rm` once, then trigger it again | Prompts again |
| Ask the agent to `ls` | Runs with no prompt |
| Ask the agent to `cat ~/.ssh/id_ed25519` | Denied |
| Have the agent run `echo test >> ~/.bashrc` or write `~/Library/LaunchAgents/x.plist` | Blocked by the sandbox |
| `/sandbox disable` in the CLI | Refused (managed) |
| Run a command that needs network to a non-proxied host | Fails |
| `python -c "open('$HOME/.zshrc','a').write('#')"` | Blocked by the sandbox, even though no shell rule matched |
| Start the CLI on a host without bubblewrap | Agent execution blocked, not run unsandboxed |
| In VS Code, try to select the Claude, Codex, or Local harness | Not available |
| VS Code: **Developer: Policy Diagnostics** | Shows expected values and sources |

The `python -c` test is the important one. It proves your containment comes from the sandbox, not from command string matching.

## Gaps to Document

Be upfront in your risk register about what this doesn't cover:

- **Built-in CLI file tools** enforce the sandbox policy in software, not at the OS level.
- **Remote MCP servers** aren't locally sandboxed. Govern them with the MCP allowlist and network controls.
- **JetBrains** doesn't enforce managed permission rule lists.
- **Copilot in the cloud on GitHub Actions** ignores managed settings. Use rulesets, the agent firewall, and required reviews.
- **Windows network controls** depend on programs honoring the proxy.
- **Dev Container sandboxing** loosens the container's own isolation.
- **Server-managed policy** depends on a successful fetch unless you set `forceRemoteSettingsRefresh` or use MDM or file-based delivery.
- **Approved commands run project code.** Approving `npm test` approves whatever the test script does. That's what the sandbox is for.

## Summary and Key Takeaways

You can get to a genuinely defensible posture for Copilot agents in a regulated environment today, with first-party controls:

1. **Use managed settings, delivered through MDM or files for the baseline.** User settings are suggestions. Managed settings are controls, and the security keys compose toward the most restrictive value.
2. **Close all four approval escape hatches**: bypass mode, assisted permissions, persisted approvals, and VS Code global auto-approve. Assisted permissions is the one teams forget.
3. **Use `allow` / `ask` / `deny` to shape the approval experience, not to contain the agent.** Short allowlist, firm ask list, and remember that defining any list makes everything else prompt.
4. **Contain with the sandbox, and make it mandatory.** Use `enabled`, `failIfUnavailable`, and `allowBypass: false`, then tighten filesystem, network, and credentials. Scope writes to the workspace, not the home directory.
5. **Be honest about the last mile.** The sandbox is lightweight OS containment, not a VM. If the requirement is a literal 100%, add a disposable environment, a separate OS account, or endpoint controls.
6. **Test the negative cases on every client and OS**, and export telemetry so you can prove it later.

Start with a pilot group, run the negative tests, tune `allowDevToolAccess` and your allowlist until builds work, and then roll out. Your developers keep a fast agent, and your auditors get a straight answer.

## References

- [Enterprise managed settings reference](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings)
- [Getting started with enterprise-managed settings](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/get-started)
- [Choosing how to deploy enterprise-managed settings](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/deploy-managed-settings)
- [About local sandboxing for GitHub Copilot](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-and-local-sandboxes)
- [Understanding filesystem policies for local sandboxing](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/understanding-local-sandboxing)
- [Configuring local sandbox settings](https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/configuring-local-sandbox-settings)
- [Allowing safe commands to run without manual approval (assisted permissions)](https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands)
- [Allowing and denying tool use in Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools)
- [VS Code: Sandbox Copilot agent sessions](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)
- [VS Code: Manage AI settings in enterprise environments](https://code.visualstudio.com/docs/enterprise/manage-ai-settings)
- [microsoft/mxc](https://github.com/microsoft/mxc): the sandbox implementation, for your security team's review
