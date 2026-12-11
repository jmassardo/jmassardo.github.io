---
layout: post
title: "GitHub Authentication: PATs, GitHub Apps, and the Security Tradeoffs Nobody Puts in the Diagram"
date: 2026-12-01 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github, security, authentication, automation, devops, governance, best-practices]
excerpt: "Choose between classic PATs, fine-grained PATs, and GitHub Apps, with practical patterns for token oversight, private-key custody, app limits, and repository onboarding."
---

The nightly integration stops working. Nobody changed the code. Nobody changed the schedule.

Someone did leave the company, though. It turns out the integration's production credential belonged to that person.

The usual response is, "We need to replace personal access tokens with GitHub Apps." That's generally the right direction for unattended automation. It is not the end of the design conversation.

**GitHub Apps remove the dependency on a particular user's access. They do not remove the need to protect credentials, approve access, and operate an identity lifecycle.**

If you replace twenty employee-owned PATs with one broadly privileged app key copied into twenty repositories, you've changed the failure mode. You haven't necessarily reduced the blast radius.

Let's work through which authentication model fits which job, what you can enforce around PATs, and what operating the app model actually involves.

**Ready to replace existing PAT-based automation?** The companion [PAT-to-GitHub-App migration playbook]({% post_url 2026-12-01-migrating-from-pats-to-github-apps %}) covers implementation, compatibility checks, rate limits, cutover, rollback, and credential retirement.

**Scope:** GitHub.com and GitHub Enterprise Cloud, based on official documentation reviewed December 1, 2026. Examples use organization-installed GitHub Apps. Check version-specific documentation before applying these patterns to GitHub Enterprise Server.

## Start with the Identity, Not the Token

The first question isn't "Which secret should I create?" It's **"Who should this operation represent?"**

| Situation | Starting point | Security boundary to preserve |
|---|---|---|
| A developer running an interactive command | GitHub CLI or Git Credential Manager; a fine-grained PAT when needed | The individual user's access and accountability |
| A workflow operating on its own repository | Built-in `GITHUB_TOKEN` | The workflow repository and explicitly granted job permissions |
| A scheduled integration or cross-repository automation | GitHub App installation access token | The service's approved installation, repositories, and permissions |
| An application acting on a signed-in user's request | GitHub App user access token | Both the user's access and the app's approved access |
| A workflow accessing a cloud provider | OIDC federation where supported | A cloud role bound to the intended workflow identity |
| Microsoft Entra provisioning Enterprise Managed Users | Setup-user classic PAT required by the documented gallery-app setup | Enterprise identity provisioning, with a separately governed credential lifecycle |
| An endpoint or vendor integration that cannot use the preferred model | A documented, narrowly scoped exception | A named owner, compensating controls, and a retirement plan |

GitHub explicitly recommends [GitHub Apps for organization access and long-lived integrations][pat-docs]. PATs are intended for acting on behalf of yourself.

Also, **an App installation token and an App user token are different things**. Installation tokens represent the app, independently of a user's privileges. User access tokens are constrained by both the app and the user. GitHub's [App security guidance][app-practices] recommends user tokens when acting on a user's behalf.

Don't let a web application's "run this for me" button quietly turn a low-privilege user into a caller of an organization-wide automation identity.

## Classic PATs vs Fine-Grained PATs vs Apps

| Characteristic | Classic PAT | Fine-grained PAT | GitHub App installation token |
|---|---|---|---|
| Identity | User who created it | User who created it | App installation |
| Access control | Coarse scopes, bounded by the user's access | Selected resource owner, repositories, and granular permissions, bounded by the user's access | Installation grants, with optional narrower token permissions and repositories |
| Dependency on employee access | Yes | Yes | Not on the employee who set up the automation |
| Organization token approval | No fine-grained approval workflow | Can require approval; org-owner-created tokens are exempt | Installation and permission approval, not PAT approval |
| Credential lifetime | Configured expiration; no expiration is possible unless policy prevents access | Configured expiration, subject to applicable policy | Installation token expires after one hour; the signing private key does not expire automatically |
| Primary fit | Compatibility exceptions | Bounded work performed as a user | Unattended service automation |
| Main operational risk | Broad, long-lived user credential | Still a user credential, with renewal and approval dependencies | Key custody, installation governance, token issuance, and service ownership |

The details come from GitHub's [PAT documentation][pat-docs], [PAT policy controls][pat-policy], [installation-token documentation][installation-tokens], and [private-key guidance][private-keys].

**Fine-grained does not mean service-owned.** Moving a nightly job from an employee's classic PAT to that employee's fine-grained PAT improves scope control. It does not fix the dependency on that employee retaining access.

Likewise, a machine user's PAT is still a user-account credential. It may be a necessary compatibility bridge, but it brings account administration, custody, recovery, and access-review obligations with it.

## When PATs Remain, Make Oversight Real

Some customers want to eliminate PATs completely. Others need to contain them while integrations migrate. Both approaches need an inventory before an enforcement switch.

### Set a deliberate policy

My recommended baseline is:

1. **Restrict classic PAT access** after identifying and testing required exceptions.
2. **Require approval for fine-grained PATs** that access organization resources.
3. **Set maximum lifetimes** appropriate to the workload and renewal process.
4. **Approve a purpose and exact access**, not just a token name.
5. **Review access periodically** and remove tokens that are no longer justified.

Configure these controls under the organization's **Settings > Personal access tokens**. For centralized enforcement, review [enterprise PAT policies][enterprise-pat-policy] as well as [organization policies][pat-policy].

There are some important catches:

- **Classic PATs do not participate in fine-grained approval.** Requiring approval while leaving classic access unrestricted leaves a separate path open.
- **Org-owner-created fine-grained PATs do not need approval.** If your control requires independent review of privileged credentials, add that review explicitly.
- **Lifetime enforcement blocks noncompliant tokens from accessing the organization; it does not globally revoke those tokens.** Expect existing integrations to fail if their tokens violate a new policy.
- **PAT restrictions do not remove access to public resources, and SSH keys previously created using those tokens can continue to work.** Token governance is not a complete credential cleanup.

These are documented [policy behaviors][pat-policy], not reasons to abandon the controls. They are reasons to test what the controls actually do.

### Critical exception: the EMU provisioning token in Entra

**Don't apply a blanket "every PAT must expire" rule to your identity integration without checking its requirements.** This credential belongs on the identity team's critical-dependency list, not in the same bucket as a developer's reporting script.

For the documented Enterprise Managed Users setup, GitHub requires a **classic PAT created by the enterprise setup user**, with at least the **`scim:enterprise` scope** and **no expiration**. Microsoft Entra stores that PAT as the **Secret Token** in the GitHub Enterprise Managed User application's provisioning configuration.

Sources: [GitHub's EMU setup requirements][emu-setup] and [Microsoft's Entra EMU provisioning procedure][entra-emu-provisioning].

If that token expires or is revoked, Entra can no longer authenticate its SCIM requests to GitHub. User creation, updates, deactivation, and reactivation can fail. Users waiting for provisioning or reactivation may be unable to sign in until the credential is replaced and the required provisioning operations succeed. Missed deprovisioning is also a security incident, not just an onboarding inconvenience.

**Treat this as a potential enterprise access outage, not routine token maintenance.** Technically, this PAT authenticates **Entra's provisioning calls to GitHub**, not the user's SAML/OIDC sign-in. Don't assume every existing session or provisioned user's login immediately fails in every deployment; authentication and provisioning are separate paths. Verify both during recovery. GitHub documents the lifecycle effects in its [SCIM provisioning guide][emu-scim].

For this specific integration:

1. **Record a named exception** to the normal workload-PAT expiration baseline. Follow the documented setup rather than substituting a fine-grained PAT or App token without explicit support for that integration.
2. **Secure the setup account and recovery path.** Protect its credentials, 2FA recovery codes, and enterprise recovery codes in your approved privileged-access process. Assign a primary and backup IAM owner.
3. **Rotate deliberately, before revoking.** Create the replacement under the setup account, update Entra's provisioning **Secret Token**, run **Test Connection**, and save the configuration.
4. **Verify actual recovery.** Use on-demand provisioning for a controlled test user, inspect provisioning logs and any quarantine state, and verify an end-to-end managed-user sign-in. A green connection test alone doesn't prove account synchronization or login works.
5. **Retire the old token after validation.** Confirm all consumers use the replacement, then revoke the old credential. On suspected compromise, prioritize containment rather than retaining the old token for convenience.
6. **Monitor the identity integration continuously.** Alert on provisioning authentication failures, quarantine, and failed lifecycle operations. Review the exception and rehearse recovery on an agreed schedule.

**No automatic expiration does not mean no rotation or oversight.** It means the credential's replacement must be coordinated with the identity service, rather than discovered when people cannot access GitHub.

### Make approvals answer useful questions

For each retained PAT, record:

| Field | What you need to know |
|---|---|
| Human owner | Who created it and who is accountable for its use? |
| Business purpose | Which task or integration needs it? |
| Consumer | Which workstation, job, service, or secret store uses it? |
| Access | Which resource owner, repositories, permissions, or classic scopes? |
| Expiration and renewal | When does it stop working, and who handles replacement? |
| Approval | Who reviewed the purpose and access? |
| Exception | Why can't this use `GITHUB_TOKEN`, an App, or another supported method? |
| Retirement | When will the exception be reviewed or removed? |

Store identifiers and secret-store references in this inventory, **not token values**.

Organization owners can [review and revoke fine-grained PAT access][pat-review]. The corresponding REST endpoints [require GitHub App authentication][pat-api]; don't assume an administrator's PAT can call the token-governance API.

That review surface does **not** provide the same inventory for classic PATs. Combine credential-owner attestations, workflow and secret-store inventories, and available audit evidence. A blank fine-grained-token list doesn't prove that no classic tokens are in use.

### Don't promise compatibility that doesn't exist

Fine-grained PATs still have documented gaps. Current examples include accessing multiple organizations with one token, Packages, and the Checks API. Check the [current limitations][pat-docs] and the exact endpoint's accepted token types before setting a migration deadline.

A documented exception is better than an "everything must be fine-grained by Friday" policy that quietly drives people toward shared credentials.

## What GitHub Apps Improve

For unattended integrations, the app model gives you several useful boundaries:

- **A service identity:** the integration does not depend on its original developer retaining repository access.
- **Installation approval:** the resource owner grants the app access to an account and, where applicable, selected repositories.
- **Granular permissions:** request the operations the integration actually needs.
- **Short-lived runtime credentials:** mint installation tokens for work rather than distributing a long-lived runtime PAT.
- **Per-request narrowing:** request fewer repositories and permissions than the installation allows.

GitHub's [App best practices][app-practices] recommend minimum permissions and protecting the private key. The important part is implementing both.

Think of the model as three layers:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "system-ui, sans-serif", "fontSize": "16px", "lineColor": "#64748b", "edgeLabelBackground": "#f8fafc"}, "flowchart": {"curve": "linear", "rankSpacing": 40}}}%%
flowchart LR
    registration("<b>1. App registration</b><br/>Identity + permissions")
    installation("<b>2. Installation</b><br/>Account + repositories")
    token("<b>3. Installation token</b><br/>Task scope + expiry")

    registration -->|Approve access| installation
    installation -->|Mint token| token

    classDef identity fill:#eff6ff,stroke:#2563eb,color:#0f172a,stroke-width:2px;
    classDef access fill:#f0fdfa,stroke:#0f766e,color:#0f172a,stroke-width:2px;
    classDef credential fill:#fffbeb,stroke:#b45309,color:#0f172a,stroke-width:2px;
    class registration identity;
    class installation access;
    class token credential;
    linkStyle default stroke:#64748b,stroke-width:2px;
```

Changing the last layer does not automatically secure the first two.

## The App Challenges You Still Have to Operate

### 1. The private key is still a powerful credential

In the standard installation-token flow, the app uses a private key to sign a JWT, then exchanges that JWT for an installation access token.

**The installation token expires after an hour. The private key does not expire automatically.**

GitHub warns that an app's [private key grants access across the accounts where the app is installed][app-practices]. Anyone with that key can authenticate as the app and request tokens within its approved installation grants.

This makes two common shortcuts particularly risky:

- Copying the same key into every team's repository secrets.
- Giving a workload a broad app key while relying on its workflow YAML to request narrow tokens.

That second pattern is easy to miss. If the workload holds the signing key, the narrow token in the example is not an independent authorization boundary. A compromised workload can request another token with broader approved access.

**Better options:**

- Separate Apps where independent signing authority or blast-radius isolation is necessary. A different team or workload does not automatically require another registration.
- Keep keys in a tightly controlled secret manager.
- Consider a sign-only key vault or a token broker so ordinary consumers never receive the key.
- Restrict who can change app registrations, generate replacement keys, and modify the code that uses credentials.

A broker must authenticate the workload and authorize the requested installation, repositories, and permissions. A service that signs any caller-supplied request is just a remote copy of the key.

GitHub [recommends considering sign-only key storage][private-keys]. A broker and its authorization policy are architecture you operate, not an automatic GitHub feature.

### Enterprise scale: fewer signing identities, more policy

For tens of thousands of developers across hundreds of organizations, an App per workload is not a sensible default. Reuse a bounded portfolio of capability Apps across organization installations, then authorize individual workloads at token issuance.

One way to implement this: authenticate jobs with [GitHub Actions OIDC][oidc-reference], then have the broker choose the approved repositories and permissions when it [requests an installation token][installation-tokens]. Track policy, replay protection, and issuance budgets in shared state so multiple broker replicas enforce the same decisions. Workloads receive tokens, not the signing key.

**Policy isolation is not signing-key isolation.** A compromised broker can reach its App's broader grants. Keep genuinely independent security domains in separate App/broker pools, and account for installation budgets regardless of replica count.

### 2. Quantity limits affect the design

These are different limits, with different meanings:

| Limit | Documented value | What it means for your design |
|---|---|---|
| App registrations owned by a user, organization, or enterprise | Up to **100 per owner** | "One app per job" can exhaust a registration owner's capacity; this is not one aggregate limit across every organization in an enterprise |
| Apps installed on an account | **No installation-count limit** documented in the registration guide | Don't confuse owned registrations with installed apps |
| Private keys per App | Up to **25** | Reserve room for rotation; a key per consumer is not an unlimited identity strategy |
| Repositories explicitly listed when minting an installation token | Up to **500** | This is a token-request selection limit, not a 500-repository installation cap |
| Fine-grained PATs created by a user | Up to **50** | A PAT per integration also has scaling constraints |

Sources: [App registration limits][app-registration], [private keys][private-keys], [installation-token generation][installation-tokens], and [PAT creation][pat-docs]. Values reflect the reviewed documentation, not a promise that limits never change.

**Multiple private keys for the same app do not create independent permission boundaries.** They can help with rotation and consumer lifecycle management, but they still authenticate the same app.

A reasonable starting point is an App per capability or meaningful security boundary, reused across installations where the underlying trust is shared. Separate production and non-production signing identities where risk warrants it, not mechanically for every environment label. Avoid both extremes:

- One all-powerful "enterprise automation" app shared by everything.
- An app registration for every tiny job, with no lifecycle management.

Track registration count, owners, installations, keys, and unused identities as platform inventory.

Ownership and visibility are deployment decisions too. An organization-owned App configured for **Only on this account** cannot simply be installed across other organizations. An enterprise-owned App can be installed within its owning enterprise and its organizations. Review the [registration options][app-registration] before designing a multi-organization service. Being installable on other accounts is not the same as publishing your application's source code.

### 3. Repository onboarding needs privileged participation

This is the friction teams often discover after the architecture presentation.

Someone must authorize the installation and its repository access. Having write access to a repository isn't enough to manage that grant.

However, **"an org owner must add every repository" is not universally true**:

- Organization owners can install Apps on the organization.
- Repository admins can install an app for repositories they administer when it requests neither organization permissions nor the repository **Administration** permission.
- If an org owner has already installed an app, repository admins can add repositories they administer to that installation, regardless of the app's approved permissions.
- Organization policy can restrict repository-admin installation and addition, requiring an owner-mediated process instead.
- **App manager is not installation administrator.** Managing an app registration does not itself grant permission to install or uninstall it in an organization.

GitHub documents these distinctions in [installation requirements][app-installation] and [App manager permissions][app-managers].

**Build an onboarding service, not an endless ticket queue.** Define who approves new repositories, how changes are requested, the expected turnaround, and how the approved set is reconciled.

Default to **Only select repositories** where feasible. **All repositories** reduces onboarding friction, but deliberately expands the grant. Treat that as a risk decision, not a convenience checkbox.

Also review permissions separately from repository selection. Organization-level permissions aren't made repository-scoped just because you selected three repositories.

For larger enterprises, [enterprise-installed Apps][enterprise-apps] can support enterprise operations, including installation management where authorized. Their enterprise installation tokens do **not** automatically grant organization or repository access. They are not a shortcut around every installation boundary.

### 4. Token lifecycle and capacity become service responsibilities

Plan for:

- **Renewal:** use an SDK or explicit refresh logic before installation tokens expire.
- **Rotation:** generate a replacement key, migrate consumers, verify them, and remove the old key.
- **Permission changes:** existing installations need approval for additional permissions; editing the registration is not the same as receiving the grant.
- **Rate limits:** workloads sharing an installation can contend for its API budget. More tokens do not create more independent installation budgets.
- **Incident response:** distinguish a leaked runtime token from a leaked signing key.

The [installation-token guide][installation-tokens], [token action documentation][token-action], and [rate-limit documentation][app-rate-limits] cover the underlying behavior.

For a leaked signing key, don't merely wait for one token to expire. Contain affected installations as needed, replace the key, remove compromised key material, address issued tokens, and verify denied access. GitHub supports [suspending installations][installed-apps] when you need to block access while investigating.

Test the runbook. "We can rotate it" is not evidence that every consumer has stopped using the old credential.

### 5. App attribution is not workload attribution

GitHub can attribute installation-token activity to the app. If fifteen services share that app, you still need to identify which service initiated a particular operation.

Keep application and issuance logs that connect:

- Service or workload identity.
- App and installation identifiers.
- Requested repositories and permissions.
- Workflow run or external job identifier.
- Approval or change record, where applicable.

Never log the token, signing key, or authorization header.

For applications acting on human requests, use the [user access token model][app-practices] where appropriate. Don't claim that every operation performed as an app was individually authorized by the human who originally installed it.

## Put the Patterns into Practice

The built-in [`GITHUB_TOKEN`][github-token] is already a GitHub-managed installation token limited to the workflow repository. A separate App becomes useful when the service needs its own identity and approved access beyond that boundary.

The [migration playbook]({% post_url 2026-12-01-migrating-from-pats-to-github-apps %}) turns those choices into working Actions and external-CI examples, with permission tests, capacity planning, and a controlled retirement process.

## Summary and Key Takeaways

- **Use the identity that matches the work.** Human activity, service automation, and delegated user actions are different authorization problems.
- **Prefer `GITHUB_TOKEN` for repository-local Actions work.** Don't create credential infrastructure unnecessarily.
- **Fine-grained PATs improve control, not ownership.** Apply approval, lifetime, review, and exception policies while recognizing their documented gaps.
- **Protect the identity control plane.** The documented Entra EMU provisioning setup needs a non-expiring setup-user classic PAT. Govern and rotate it deliberately; don't turn an expiration policy into an access outage.
- **Prefer Apps for unattended integrations, but govern the private key.** Short-lived tokens do not make a non-expiring signing credential harmless.
- **Plan app capacity and onboarding.** Registration limits, rotation headroom, repository grants, and admin participation affect the operating model.
- **Test revocation and attribution.** You need to know which workload acted and how to stop it, not just which token prefix appeared.

Your move: review one production integration's identity, approved access, and credential custody. Make sure its authentication model matches the work, rather than whoever happened to build it.

For related guidance, see [GitHub API best practices]({% post_url 2026-06-08-github-api-best-practices-good-citizenship %}) and the [identity and access controls in the financial-services series]({% post_url 2026-11-10-github-waf-fsi-02-identity-and-access %}).

[pat-docs]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
[pat-policy]: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization
[enterprise-pat-policy]: https://docs.github.com/en/enterprise-cloud@latest/admin/enforcing-policies/enforcing-policies-for-your-enterprise/enforcing-policies-for-personal-access-tokens-in-your-enterprise
[pat-review]: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/reviewing-and-revoking-personal-access-tokens-in-your-organization
[pat-api]: https://docs.github.com/en/rest/orgs/personal-access-tokens
[emu-setup]: https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/understanding-iam-for-enterprises/getting-started-with-enterprise-managed-users
[entra-emu-provisioning]: https://learn.microsoft.com/en-us/entra/identity/saas-apps/github-enterprise-managed-user-oidc-provisioning-tutorial
[emu-scim]: https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/configuring-scim-provisioning-for-users
[app-practices]: https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app
[app-registration]: https://docs.github.com/en/enterprise-cloud@latest/apps/creating-github-apps/registering-a-github-app/registering-a-github-app
[private-keys]: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps
[installation-tokens]: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app
[app-installation]: https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party
[app-managers]: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/adding-and-removing-github-app-managers-in-your-organization
[installed-apps]: https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps
[enterprise-apps]: https://docs.github.com/en/enterprise-cloud@latest/apps/using-github-apps/installing-a-github-app-on-your-enterprise
[app-rate-limits]: https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/rate-limits-for-github-apps
[github-token]: https://docs.github.com/en/actions/concepts/security/github_token
[token-action]: https://github.com/actions/create-github-app-token
[oidc-reference]: https://docs.github.com/en/actions/reference/security/oidc

---

*Moving away from user-owned PATs or building an App governance model? I'd love to hear where you're running into friction. Find me on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
