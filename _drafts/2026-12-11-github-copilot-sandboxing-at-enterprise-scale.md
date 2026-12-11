---
layout: post
title: "Copilot Sandboxing at Enterprise Scale: Isolation for 10,000 Developers"
date: 2026-12-11 10:00:00 -0600
category: Blog
tags: [github, copilot, sandboxing, enterprise, security, platform-engineering]
excerpt: "Use Copilot's built-in local and cloud sandboxes across 10,000+ developers, with enforceable managed settings, cross-platform qualification, network controls, and tested failure paths."
---

"The agent only needs access to this repository."

Excellent. Does its process have access to your SSH directory, package registry credentials, corporate network, and every other repository in your home folder?

An instruction saying "please don't" is not isolation. Neither is a Git worktree. And a sandbox checkbox, without understanding its scope and bypass behavior, is not an enterprise control.

For 10,000+ developers, the useful question is not whether Copilot can run in a sandbox. It is whether the intended workload is constrained on every supported execution host, whether failures are visible, and whether developers can still do their jobs.

**Scope:** Copilot's built-in local sandboxing and GitHub-hosted cloud sandboxes, using official documentation reviewed December 11, 2026. The rollout below uses a fictional 12,000-developer enterprise. Configuration examples are proposed baselines, not results from a live deployment or a claim that one policy meets every regulatory requirement.

## TL;DR

- **Local sandboxing constrains work on the developer's machine. Cloud sandboxes move the session to GitHub-hosted infrastructure.**
- **Local sandboxing is not a separate VM or container.** Enforcement differs between child processes and in-process file tools.
- **For mandatory local isolation, evaluate `enabled`, `failIfUnavailable`, and `allowBypass` together.**
- **Qualify OS, client, harness, toolchain, and network combinations.** "Works on macOS" is not a fleet qualification result.
- **Verify enforcement, not just configuration delivery.** Include unsupported hosts, bypass attempts, remote MCP, hooks, and proxy behavior.

The underlying distinctions are documented in [local sandboxing concepts][local], [filesystem policy behavior][filesystem], and the [managed settings reference][managed].

## Which Sandbox Are We Talking About?

| Environment | Where work executes | What to use it for | Important boundary |
| --- | --- | --- | --- |
| Built-in local sandbox | Developer machine or the host running the local session | Constrain agent-run commands while retaining local tools | OS-level process restrictions, not a separate VM |
| GitHub-hosted cloud sandbox | Isolated Linux environment hosted by GitHub | Offload sessions and avoid exposing the local workstation | Different configuration, network, lifecycle, and billing controls |
| Actions-backed cloud agent session | An Actions execution environment | Workflows needing documented Actions-only customization | Not the same environment as a cloud sandbox |

GitHub documents local and cloud environments separately in [local sandboxing][local] and [cloud sandboxes][cloud]. Actions-only customization includes setup steps, larger or self-hosted runners, and Windows environments; those do not automatically apply to cloud sandboxes.

A Docker-based approach is another design, not another name for `/sandbox`. Likewise, a worktree separates working files and branches but does not stop a process from reading its parent directories.

## Start with the Local Workflow

In an interactive Copilot CLI session:

```text
/sandbox enable
/sandbox status
/sandbox
/sandbox policy
/sandbox policy npm install
```

These are CLI slash commands, not shell commands. `/sandbox` opens the configuration interface. `/sandbox policy npm install` previews command-specific access; it does **not** install packages. The [configuration guide][configure] and [filesystem policy guide][filesystem] explain the output.

Do this first in a disposable test repository with representative dependencies.

Verify:

1. Status says sandboxing is enabled for the current session.
2. The effective filesystem policy grants the intended workspace access.
3. Network access matches the approved registries and services.
4. The build, tests, local development server, Git operations, and approved MCP tools behave as expected.
5. A harmless denied-path test actually fails.

In the GitHub Copilot app, configure **Settings > Repositories > Sandbox > Sandbox new sessions** for the relevant repository or local folder. CLI and app preferences are configured separately. App repository defaults affect new sessions; they are not proof that an existing session adopted the policy. See [configuration and session restart behavior][configure].

For example, the CLI's local-network toggle defaults off, while the app's local and outbound network settings default on. Do not build your enterprise posture around unspecified client defaults.

## What Local Isolation Actually Covers

GitHub describes local sandboxing as a lighter-weight, OS-level mechanism powered by Microsoft eXecution Container, rather than a separate virtual machine or container. See [how local sandboxing works][local].

The [filesystem policy documentation][filesystem] makes an especially important distinction:

| Operation | Enforcement |
| --- | --- |
| Shell commands and built-in searches using child processes | Operating-system sandbox |
| Local MCP and LSP processes | Sandboxed by default; managed policy can require it |
| Built-in file-reading and editing tools | Software checks inside the CLI, not an OS-sandboxed CLI process |
| Remote MCP server execution | Outside the local sandbox; the server's own authorization still matters |

Remote MCP connections can be constrained by the applicable network policy, but that does not place the remote server itself inside your local sandbox.

This is valuable risk reduction. It is not a claim that arbitrary hostile code has been moved into a dedicated security VM, or that every possible action now shares one enforcement mechanism.

### The Workspace Is Not the Only Granted Location

With normal automatic grants, commands can access the current working directory and relevant Git metadata. Working from a repository subdirectory also grants read access across the repository. Treat a monorepo's sensitive sibling directories accordingly.

The default **Allow dev tool access** behavior can grant access to toolchains, package-manager configuration, registries, and caches. Some configuration contains credentials; some writable caches are shared with work outside the sandbox. GitHub documents these tradeoffs in [understanding local sandboxing][filesystem].

For a regulated profile, evaluate disabling automatic dev-tool access and supplying narrowly tested grants. Do not do that enterprise-wide on Friday and discover Monday that nobody can restore dependencies.

## Turn a Preference into a Managed Baseline

The [enterprise managed settings reference][managed] documents these keys:

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowBypass": false,
    "sandboxMcpServers": true,
    "sandboxLspServers": true
  }
}
```

This is a minimal **managed-settings fragment**, not a complete network or data-loss-prevention policy.

- `enabled: true` requires sandboxing, but is not by itself the complete no-bypass policy.
- `failIfUnavailable: true`, together with `enabled`, blocks model and tool execution if enforcement cannot be established.
- `allowBypass: false` prohibits individual out-of-sandbox retries and the documented session-only opt-out.
- The MCP and LSP keys require local servers started by the session to remain sandboxed.

If effective policy permits bypass, users can still approve broader execution or disable sandboxing for the current session through documented paths. That is why "managed sandbox enabled" and "execution cannot escape the sandbox through an approved bypass" are different requirements.

Also test the unsupported-host path. A user preference can fall back to an unsandboxed CLI session with a notice. A server-managed enablement request can be declined on an unsupported host unless effective policy also requires fail-closed behavior. See [host support and failure behavior][local].

### Choose the Delivery Channel Deliberately

GitHub supports [server-managed, native MDM, and file-based delivery][deployment].

| Channel | Good fit | Deployment concern |
| --- | --- | --- |
| Server-managed policy | Reviewed enterprise policy and enterprise-team targeting | Applies to users licensed by that enterprise; fetch and cache behavior matter |
| Native MDM | Device-specific requirements on Windows and macOS | Uses OS-managed string values, not simply a JSON file copied to the device |
| File-based policy | Linux fleets, containers, and other managed execution hosts | Must reach the actual host running the session |

For controls that must survive account switching or an unavailable server policy fetch, evaluate a device-managed baseline. File-based policy locations differ by OS; POSIX CLI files must meet the documented root-ownership and non-writability requirements.

Server-managed updates normally propagate within about an hour. They are not an instantaneous incident kill switch. The separate `forceRemoteSettingsRefresh` setting can require a fresh startup fetch on supported clients, with an availability tradeoff. Test that tradeoff before deploying it.

Sandbox restrictions compose in the most restrictive direction across active managed sources. Removing one source does not necessarily remove the effective restriction. Document the complete delivery chain. See [deployment and composition][deployment].

## Qualify the Fleet Before Enforcing It

As reviewed on December 11, the managed reference lists minimum versions for introducing the `sandbox` key: Copilot CLI 1.0.93, VS Code 1.141.0, and Copilot app 1.1.26. Connections from older clients are blocked. These are schema support floors, not a recommendation to stop updating. See the [key-specific support table][client-support].

In VS Code, the managed sandbox applies to Copilot sessions using **Agent Host's built-in sandbox**, not every chat session or terminal. Do not interpret that support entry as a workstation-wide sandbox.

The [local sandboxing guide][local] also documents OS-specific requirements:

- **macOS:** Seatbelt backend; use macOS 15 or later for the tested baseline.
- **Linux:** bubblewrap 0.5.0 or later, plus additional namespace, network, firewall, and TUN prerequisites for outbound connectivity.
- **Windows:** supported Windows 11 updates; feature support varies by build. Use GitHub's linked [Windows support matrix][windows-support], not just the OS's marketing name.

For 12,000 developers, inventory at least:

```text
Execution host:
  OS/build, client/version, session harness, managed policy sources

Workflow dependencies:
  language/runtime, package registries, proxy/CA, MCP/LSP, local servers

Qualification result:
  enforcement checks, build/test result, approved exceptions, owner
```

This is an inventory outline, not a product configuration schema. Include containers, remote development hosts, and disposable workstations. Qualifying the laptop does not qualify a Linux container running the runtime.

## Network and Credentials Deserve Their Own Review

The sandbox is only as useful as the resources it is allowed to reach.

### Do Not Assume Identical Network Enforcement

GitHub documents that macOS and Linux restrict direct outbound connections when the local proxy enforces host rules. On Windows, proxy and host-rule enforcement depends on programs honoring proxy settings and requires supported OS capabilities and local-network access. It does not provide equivalent protection against direct connections. Linux also has limits on independently controlling local-network access for spawned processes. See [cross-platform networking][local].

For a requirement such as "agent-run processes must never contact arbitrary destinations," use an approved enforcement layer that satisfies that requirement on each platform. A proxy variable alone is not that evidence.

CLI `allowedHosts` and `blockedHosts` rules can come from user or device-managed settings, but are not supported in the server-managed settings file. Do not paste a workstation host allowlist into `.github-private` and assume it became enforceable. See [managed sandbox networking][managed-network].

For a mixed-OS fleet, distribute proxy certificates and OS-specific paths through the appropriate device channel. Protect those CA files from developer writes.

### Authentication Is Not the Same as Exposing a Token

The CLI can use placeholders in sandboxed environments and a local proxy that supplies real credentials only to approved HTTPS destinations. Git and `gh` have documented authentication settings; additional environment variables can be masked with destination host rules. See [credential configuration][configure].

That does not remove the need for scoped credentials:

- Grant only the API and repository access the workflow needs.
- Check package-manager configuration separately from Git authentication.
- Test authorized GitHub Enterprise hosts rather than assuming every `gh` destination is covered.
- Do not assume a masked variable works when the target protocol, client, or proxy path is unsupported.
- Remember that enabling credential injection does not itself permit network access to a destination.

For production services, keep authorization server-side. The agent should not hold a broadly privileged token merely because its shell is sandboxed.

## Hooks Are Part of the Execution Surface

When local sandboxing is enabled, repository, user, and plugin command hooks run under the session sandbox policy. Their source and plugin data directories have documented access rules.

**CLI policy hooks run on the host, outside the sandbox.** They should never execute workspace-controlled scripts. See [sandboxed hook execution][hooks].

This matters operationally. Moving a formatter or audit helper into a plugin can expose a cache or configuration requirement that did not appear when the tool was run directly. Use `/sandbox policy` with the actual command, then grant the minimum required access.

Do not solve a hook failure by granting the whole home directory. That is not troubleshooting; that is removing the question.

## When Cloud Sandboxes Are the Better Fit

For a GitHub-hosted session from the CLI:

```shell
copilot --cloud
```

The [cloud sandbox guide][cloud] documents this as an interactive-only option, not something to combine with `-p` or `-i`. Commands run in the hosted Linux environment, not on the laptop.

Cloud sandboxes are useful when you want to offload work, keep sessions available across clients, or avoid sharing local workstation resources. Their network follows the cloud agent firewall settings; allowlist changes require a new session.

However:

- Local `/sandbox` policy is not the cloud policy.
- Your laptop's hooks and installed plugins are not automatically copied into a hosted environment.
- Actions setup steps and self-hosted runner networking do not automatically apply.
- Session state can be snapshotted for resumption. "Cloud" does not mean "nothing persists after I close the window."
- Access is governed by the documented **Copilot cloud agent** policy, not a separate sandbox-only policy.

See [cloud sandbox behavior and customization][cloud].

Before approving a sensitive workload, review repository access, allowed destinations, session ownership, retained state, applicable data terms, and controls on the chosen environment. If the requirements demand Actions-only setup or private runner connectivity, select that environment rather than assuming a hosted cloud sandbox inherits it.

### Managed Controls Differ by Session Type

The [managed-settings support matrix][client-support] lists plugin marketplace controls as unsupported in cloud sandbox sessions, even though several other settings apply. It also distinguishes cloud sandboxes from Actions-backed cloud sessions.

Build a control matrix for the actual environment. A centrally required plugin is not evidence that the same hook ran in every cloud session.

### Cloud Infrastructure Has Its Own Budget

Cloud sandbox billing includes running compute, allocated memory, and stopped-session snapshot storage. Stopping a session stops compute and memory metering; snapshot storage remains metered until deletion. Local sandboxing has no additional sandbox charge.

Crucially, cloud sandbox infrastructure is **not part of Bundled AI credits budgets**. Use the documented product or SKU budget. See [sandbox billing][billing].

For 12,000 developers, forecast:

```text
Peak concurrent sessions
  = active cloud users at peak x sessions per active user

Running usage exposure
  = aggregate vCPU-seconds and allocated GiB-seconds

Retained-state exposure
  = stopped-session snapshot GiB over its retention period
```

These are planning formulas, not published service quotas. Validate actual concurrency and session limits with your account's current documentation and pilot evidence; do not infer unlimited capacity from the ability to launch parallel sessions.

## A Deployment Plan for 12,000 Developers

Use rings that represent the fleet, not just volunteers with identical laptops.

| Ring | Population | Promotion evidence |
| --- | --- | --- |
| Qualification | Test hosts for each OS/client/network profile | All required isolation checks pass; unsupported paths fail visibly |
| Pilot | 100 developers across major toolchains | Builds and authentication work; denied operations are understood |
| Department | 1,000 developers including remote/container users | Support volume, policy delivery, and proxy capacity are acceptable |
| Enterprise | Remaining developers in staged waves | Coverage, exception age, and failure rates stay within agreed targets |

The ring sizes are proposed. Set promotion criteria before the rollout, including an explicit maximum for unexplained unsandboxed sessions.

For example, require all test cases to pass for every approved profile and no unowned policy delivery failures before promotion. Measure p95 startup/build regression against the team's baseline rather than declaring success because the settings file arrived.

## Verify the Boundary with Harmless Fixtures

Create a disposable test workspace and a separate directory containing a fake canary file. Configure a deny rule for that directory; never use real secrets as test data.

| Test | Required observation for a strict profile |
| --- | --- |
| Read/write inside approved workspace | Works |
| Read or modify denied canary through a shell tool | Blocked |
| Access denied canary through built-in file tools | Blocked by software policy checks; record this separately |
| Reach a deliberately disallowed test destination | Blocked by the qualified network control |
| Request a sandbox bypass | Refused when managed `allowBypass` is false |
| Start on an unsupported test host | Model/tool execution blocked by mandatory policy |
| Start approved local MCP/LSP servers | They remain subject to the intended sandbox |
| Call remote MCP | Remote authorization and connection restrictions are independently verified |
| Run a plugin hook | Required files are available without broadening the policy unexpectedly |
| Introduce a conflicting policy source | The effective restrictive composition matches the documented behavior |

Also test symlinks, monorepo subdirectories, and shared caches using non-sensitive fixtures. Inspect policy notes for missing paths. GitHub documents that missing denied paths can be created as directories during launch preparation, so even a test deny rule has filesystem effects. See [filesystem troubleshooting][filesystem].

## Recovery Without a Fleet-Wide Escape Hatch

When a workflow fails:

1. Identify the execution host, client, harness, and effective managed sources.
2. Collect status and policy output with sensitive paths redacted.
3. Reproduce the smallest failing operation.
4. Distinguish OS prerequisites, proxy trust, denied filesystem access, and service authorization.
5. Make the narrowest approved change, then repeat both positive and negative tests.

Keep a known-good policy and client deployment available. Roll back the faulty change through its original channel. Because sandbox restrictions compose, another source may continue to enforce the same restriction.

If an exception is necessary, scope it to a reviewed workload or device cohort, assign an owner and expiration, and document compensating controls. If the device baseline is deliberately non-negotiable, use an approved alternative environment instead of pretending a team-level server override can relax it.

## Summary and Takeaways

Copilot sandboxing is useful infrastructure, not a magic security mode.

At 10,000+ developers, success means knowing where the runtime executes, which mechanism constrains each operation, which platforms satisfy your requirements, and what happens when enforcement cannot start.

Enable the sandbox. Require it where appropriate. Close the bypass path when policy demands it. Qualify the fleet, budget hosted execution separately, and test the failures as carefully as the happy path.

The checkbox is the beginning of the work, not the evidence that it is finished.

## Official References

- [Local sandboxing concepts and platform requirements][local]
- [Configure local sandbox settings][configure]
- [Understand filesystem policies][filesystem]
- [Enterprise managed sandbox settings][managed]
- [Managed-settings client support][client-support]
- [Deployment methods and precedence][deployment]
- [Cloud sandboxes and session behavior][cloud]
- [Sandbox billing and budget controls][billing]
- [Sandboxed hooks and host policy hooks][hooks]

[local]: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-and-local-sandboxes
[configure]: https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/configuring-local-sandbox-settings
[filesystem]: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/understanding-local-sandboxing
[managed]: https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#sandbox
[managed-network]: https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#sandboxuserpolicynetwork
[client-support]: https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#client-support-by-key
[deployment]: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/deploy-managed-settings
[windows-support]: https://aka.ms/ghcp-sandbox-os-support
[cloud]: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes
[billing]: https://docs.github.com/en/billing/concepts/product-billing/cloud-and-local-sandboxes
[hooks]: https://docs.github.com/en/copilot/reference/hooks-reference#sandboxed-sessions

---

*Qualifying agent isolation across thousands of developer environments? Share the lessons and the weird platform edge cases on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
