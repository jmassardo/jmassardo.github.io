---
layout: post
title: "From PATs to GitHub Apps: A Practical Migration Playbook"
date: 2026-12-01 10:00:00 -0500
last_updated: 2026-12-11
category: Blog
tags: [github, security, authentication, automation, devops, migration, best-practices]
excerpt: "Move production automation off user-owned PATs with compatibility checks, scoped App tokens, rate-limit planning, tested rollback, and a retirement process that actually removes the old access."
---

You've agreed that production automation shouldn't depend on an employee's personal access token. Excellent. Now comes the part where replacing the secret can break six integrations nobody remembered owning.

**Treat this as a platform migration, not a credential rename.** The goal is a service-owned identity with less unnecessary access, a working lifecycle, and a tested way to stop it.

This guide covers inventory, compatibility, App design, working examples, rate limits, cutover, and retirement. For the underlying tradeoffs, start with [GitHub Authentication: PATs, GitHub Apps, and the Security Tradeoffs Nobody Puts in the Diagram]({% post_url 2026-12-01-github-authentication-tokens-apps-security-patterns %}).

**Scope:** GitHub.com and GitHub Enterprise Cloud, based on official documentation reviewed December 1, 2026. Examples use organization-installed Apps and `api.github.com`. GitHub Enterprise Server and GHE.com deployments require their own hostnames, supported versions, and documentation checks.

## 1. Inventory Consumers, Not Just Tokens

A token inventory tells you which credentials exist. A migration inventory tells you what will stop working when you revoke them.

Include Actions secrets, external CI, scheduled scripts, vendor integrations, developer tooling, identity provisioning, and recovery procedures.

| Record | Why it matters |
|---|---|
| Workload, owner, and backup | Someone must approve changes and respond when it fails |
| Credential owner and secret-store reference | Find the current dependency without copying the secret into a spreadsheet |
| Every known consumer | One PAT may support several unrelated services |
| Target organizations and repositories | App installations and repository selection must cover the real workload |
| Exact operations | Record REST endpoints, GraphQL queries, Git operations, and registry access |
| Current access and required access | Broad PAT scopes are not a specification for the new App |
| Schedule, runtime, volume, and pagination | Establish capacity and token-renewal requirements |
| Side effects and downstream workflows | Identify duplicate-write and event-trigger risks |
| Success criteria, rollback owner, and observation window | Define completion before the cutover starts |

Organization owners can [review fine-grained PAT access][pat-review], but that is not a complete classic-PAT inventory. Combine owner attestations, secret-store and workflow inventories, and available audit evidence. Never record token values.

**Exit criterion:** every consumer in the migration wave has an owner, an operation list, and a known credential location.

## 2. Check Whether Each Consumer Should Move

Not every PAT should become an App installation token.

| Existing use | Preferred direction | Caveat |
|---|---|---|
| Workflow working only in its own repository | `GITHUB_TOKEN` | Grant job permissions explicitly and test downstream workflow behavior |
| Unattended integration or cross-repository automation | App installation token | Validate every operation and installation grant |
| Interactive developer tooling | GitHub CLI, Git Credential Manager, or an appropriately governed user credential | Don't distribute an App signing key to developer laptops |
| Application acting on a person's request | Consider an App user access token | Preserve both the user's authorization and the App's permissions |
| Workflow authenticating to a cloud provider | OIDC federation where supported | Cloud federation does not itself mint a GitHub App installation token |
| Unsupported endpoint, registry, or vendor connector | Documented exception | A field labeled "GitHub token" does not prove App-token support |
| Documented Entra EMU provisioning integration | Retain its required setup-user classic PAT | Separate identity-service exception, not ordinary workload migration |

Sources: [GitHub App security guidance][app-practices], [`GITHUB_TOKEN` behavior][github-token], [OIDC][oidc], and [EMU setup requirements][emu-setup].

### Compatibility is an operation-by-operation test

Check the endpoint's accepted token types and [required permissions][permissions]. Test GraphQL queries and mutations with the actual installation. Don't translate a PAT's `repo` scope into every App permission.

Pay particular attention to:

- **Git transport:** installation tokens authenticate HTTP-based Git access, not an SSH-key replacement. Check Contents permissions and additional Workflows permission when modifying workflow files.
- **Packages and vendor integrations:** verify the exact registry, operation, and connector support. Don't assume every service accepting a PAT accepts an installation token.
- **User-specific APIs:** an installation token represents the App, not the employee. Code calling a user endpoint to discover "who am I?" may need redesign.
- **Rulesets and protected branches:** verify the actual push or merge policy. Don't grant blanket bypass privileges just to make a migration test pass.
- **Multiple organizations:** plan installations and token issuance per target account. A token for one installation is not an enterprise-wide credential.
- **Token handling:** treat tokens as opaque strings. GitHub documents a 2026 installation-token format rollout; fixed-length validators and secret-store field limits can break otherwise correct integrations.

Sources: [choosing App permissions][permissions] and [installation-token generation and format guidance][installation-tokens].

**Test denials against private resources.** Reading a public repository outside the selected set is not proof that repository scoping failed.

### Keep the identity-provisioning exception explicit

The documented EMU setup requires a **setup-user classic PAT**, at least **`scim:enterprise`**, and **no expiration**. Do not replace it with an App token or apply a blanket expiration policy.

In Entra, this is the provisioning **Secret Token**. Expiry or revocation breaks SCIM authentication, potentially preventing provisioning or reactivation and delaying deprovisioning. Affected users may be unable to sign in until provisioning recovers.

This is not the user's SAML/OIDC credential, so don't assume every existing session immediately stops. Protect the exception, assign IAM owners, and coordinate rotation and recovery verification.

Follow [GitHub's setup requirements][emu-setup] and [Microsoft's provisioning procedure][entra-emu]. The [companion patterns article]({% post_url 2026-12-01-github-authentication-tokens-apps-security-patterns %}#critical-exception-the-emu-provisioning-token-in-entra) includes the operational recovery checklist.

**Exit criterion:** each consumer has a supported target model or an approved exception with scope, storage, renewal requirements, and a review date.

## 3. Design the App Before Distributing Its Key

Start with an **organization-owned App per service or meaningful trust boundary**, not one enterprise-wide App holding every permission.

Separate production and non-production identities where risk warrants it. Assign owners for registration, installation approval, repository onboarding, key custody, and incidents.

### Security implications that survive the migration

An installation token expires after one hour. **The signing private key does not expire automatically**, and it can authenticate the App across approved installations.

If a workload holds that key, it can request other tokens within those grants. Narrow token inputs are useful, but they are not an independent authorization boundary against a workload that also holds the broader key.

Choose deliberately:

| Credential model | Advantage | Responsibility you retain |
|---|---|---|
| Key in one trusted automation environment | Straightforward initial implementation | Protect the runner, workflow changes, execution rights, and secret access |
| Sign-only vault | Consumers cannot export the stored key | Restrict signing access; signing arbitrary caller-supplied JWTs still grants broad authority |
| Independently authorized token broker | Consumers receive only approved runtime tokens | Authenticate callers and enforce installation, repository, and permission policy server-side |

Multiple keys for the same App do **not** create separate permission boundaries. A broker also becomes a critical dependency: plan availability, auditability, and a fail-closed outage path.

Never expose signing keys to untrusted pull request code, unreviewed actions, or broadly shared runners. Keep tokens out of logs, artifacts, Git remote URLs, and persistent credential helpers.

Sources: [GitHub App best practices][app-practices] and [private-key management][private-keys].

### Capacity and approval limits

| Constraint | Migration impact |
|---|---|
| Up to **100 App registrations** per user or organization | Avoid an unmanaged App-per-job strategy |
| Up to **25 private keys** per App | Keep rotation headroom; don't allocate one key to every consumer |
| Up to **500 repositories explicitly selected** per installation-token request | Batch deliberately if needed; this is not a 500-repository installation cap |
| Installation approval and repository selection | Arrange privileged participation before scheduling cutover |
| Additional permission approval | Existing installations keep their old grants until the new permissions are approved |
| Installation visibility | Confirm the App can be installed on all intended accounts |

Sources: [registration limits and visibility options][app-registration], [private keys][private-keys], [installation tokens][installation-tokens], and [permission changes][permissions].

Organization owners can install Apps. Repository admins have more limited installation rights and may add repositories they administer to an owner-approved installation, unless organization policy restricts this. **App manager is not installation administrator.**

Use the [documented installation rules][app-installation] to build an onboarding path with named approvers and a turnaround target. Default to selected repositories when feasible. Selecting repositories does not make organization-level permissions repository-scoped.

**Exit criterion:** owners, trust boundaries, approved permissions, repository grants, and key custody are agreed and tested.

## 4. Budget for Rate Limits Before Consolidating Workloads

Moving several users' jobs into one App installation can consolidate previously separate API budgets. More tokens for that installation do not create more independent installation budgets.

### Primary limits are not interchangeable

| Authentication | REST primary budget | GraphQL primary budget |
|---|---|---|
| PAT acting as a user | Normally **5,000 requests/hour per user** | Normally **5,000 points/hour per user** |
| App installation outside an Enterprise Cloud organization | **5,000 requests/hour** minimum, with documented scaling up to **12,500** | **5,000 points/hour** minimum, with documented scaling up to **12,500** |
| App installation on an Enterprise Cloud organization | **15,000 requests/hour** | **10,000 points/hour** |
| Actions `GITHUB_TOKEN` | Normally **1,000 requests/hour per repository**; **15,000** for resources belonging to an Enterprise Cloud account | Normally **1,000 points/hour per repository**; **15,000** for resources belonging to an enterprise account on GitHub.com |

These are documented primary limits, not throughput guarantees. Non-Enterprise-Cloud installation scaling depends on repository and organization-user counts above the documented thresholds. Search endpoints and other resource families can have tighter budgets.

**App user access tokens use user-based budgets**, not installation budgets. REST requests and GraphQL points are different units, and their primary budgets are separate.

Sources: [REST rate limits][rest-limits] and [GraphQL rate and query limits][graphql-limits]. Check the current documentation and live response headers for your deployment.

For example, polling **120 repositories, 24 times per hour, across two pages** costs **5,760 REST requests/hour**, before retries or other consumers. That already exceeds a base 5,000-request installation budget.

Measure representative load, including pagination, retries, peak schedules, and token issuance. Use webhooks and conditional requests where appropriate. Cache tokens only within the same authorized installation, repository, and permission context; never reuse a broader cached token for a narrower consumer.

### Secondary limits still apply

GitHub also documents secondary controls, including:

- No more than **100 concurrent requests**, shared across REST and GraphQL.
- Limits of **900 secondary points/minute** for REST endpoints and **2,000 secondary points/minute** for GraphQL.
- General content-creation limits of **80 requests/minute** and **500/hour**, with lower limits for some endpoints.
- Additional CPU and undisclosed abuse protections.

These values can change without notice. They are ceilings, **not recommended concurrency targets**, and secondary points are not GraphQL primary query-cost points.

For a production integration:

1. Queue work and limit concurrency instead of launching every repository simultaneously.
2. Record `x-ratelimit-resource`, `x-ratelimit-remaining`, `x-ratelimit-reset`, request IDs, and `retry-after`, without recording authorization headers.
3. Distinguish permission errors from rate-limit errors. A `403` alone is not enough to decide.
4. Honor `retry-after`; when the primary budget is exhausted, wait until reset. For secondary throttling without either signal, GitHub says to wait at least one minute.
5. Apply bounded exponential backoff with jitter and alert when retries are exhausted. Never loop indefinitely or mint more tokens to evade throttling.
6. Retry writes only after checking whether the original operation succeeded. A timeout does not prove that no issue, release, or deployment was created.

GraphQL can return rate-limit errors with HTTP `200`. Inspect its error payload, not just the status code. Queries also have node and other resource limits.

Sources: [REST throttling and recovery][rest-limits], [GraphQL limits][graphql-limits], and [App performance guidance][app-practices].

**Exit criterion:** the migration wave fits the shared budget at expected peak load, with an agreed margin, backoff behavior, and alerts.

## 5. Migrate One Bounded Actions Workflow

Use a read-only pilot first. The examples below list issues without checking out or executing repository code.

### First, rule out the simpler replacement

If the workload needs only its own repository, start with GitHub's built-in token:

{% raw %}
```yaml
name: Review open issues

on:
  workflow_dispatch:

permissions: {}

jobs:
  list-issues:
    runs-on: ubuntu-latest
    permissions:
      issues: read
    steps:
      - name: List open issues
        env:
          GH_TOKEN: ${{ github.token }}
          REPOSITORY: ${{ github.repository }}
        run: |
          gh api --paginate \
            -H "X-GitHub-Api-Version: 2026-03-10" \
            "/repos/$REPOSITORY/issues?state=open&per_page=100" \
            --jq '.[] | select(has("pull_request") | not) | {number, title}'
```
{% endraw %}

Check [`GITHUB_TOKEN` event behavior][github-token] before replacing a PAT that creates commits or pull requests. Some events are suppressed or require approval. Conversely, App-token writes can start downstream workflows, so check for recursion.

### Before: a cross-repository PAT consumer

Here, a trusted automation repository reads issues from `platform-config` in the same organization. `LEGACY_GITHUB_PAT` is an existing secret, not a recommendation to create another PAT.

{% raw %}
```yaml
name: Review platform configuration issues

on:
  workflow_dispatch:

permissions: {}

jobs:
  list-issues:
    runs-on: ubuntu-latest
    steps:
      - name: List open issues
        env:
          GH_TOKEN: ${{ secrets.LEGACY_GITHUB_PAT }}
          OWNER: ${{ github.repository_owner }}
        run: |
          gh api --paginate \
            -H "X-GitHub-Api-Version: 2026-03-10" \
            "/repos/$OWNER/platform-config/issues?state=open&per_page=100" \
            --jq '.[] | select(has("pull_request") | not) | {number, title}'
```
{% endraw %}

### After: a selected-repository App token

Before running the replacement:

1. Register an organization-owned App with **Issues: read-only**. Disable webhooks if this polling-only pilot doesn't use them.
2. Install it with access to the private `platform-config` repository.
3. Create a `github-automation` environment in the trusted automation repository. Configure appropriate reviewers and allowed deployment branches using the [environment protections][environments] available for your plan and repository visibility.
4. Add `APP_CLIENT_ID` as an environment variable and `APP_PRIVATE_KEY` as an environment secret.
5. Protect workflow changes, restrict execution rights, and check runner compatibility for the pinned action.

**Naming an environment does not configure its protections.** This example intentionally puts the key in one trusted workflow; use a separately scoped App or independently authorized broker for lower-trust consumers.

{% raw %}
```yaml
name: Review platform configuration issues

on:
  workflow_dispatch:

permissions: {}

jobs:
  list-issues:
    runs-on: ubuntu-latest
    environment: github-automation
    steps:
      - name: Create a narrowly scoped App token
        id: app-token
        uses: actions/create-github-app-token@f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc # v3.4.0
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}
          private-key: ${{ secrets.APP_PRIVATE_KEY }}
          owner: ${{ github.repository_owner }}
          repositories: platform-config
          permission-issues: read

      - name: List open issues
        env:
          GH_TOKEN: ${{ steps.app-token.outputs.token }}
          OWNER: ${{ github.repository_owner }}
        run: |
          gh api --paginate \
            -H "X-GitHub-Api-Version: 2026-03-10" \
            "/repos/$OWNER/platform-config/issues?state=open&per_page=100" \
            --jq '.[] | select(has("pull_request") | not) | {number, title}'
```
{% endraw %}

The [official token action][token-action] revokes its token during post-job cleanup by default. Keep that behavior and mint a separate token in each job, rather than sharing it through outputs or artifacts.

Three easy-to-miss boundaries:

- `permissions: {}` restricts the built-in token, **not** the separately generated App token.
- `repositories` and `permission-issues` narrow this token, **not** the authority of the signing key.
- Supplying `owner` without `repositories` targets all repositories available to that owner's installation.

Don't add an automatic PAT fallback if token creation fails. That hides a broken migration and silently preserves the old access path.

### When workloads should not receive the signing key

For shared platform automation, consider a broker instead of copying the key into every consumer repository. Authenticate the calling job with [GitHub Actions OIDC][oidc], then have the broker authorize the requested installation, repository, and permissions before [minting an installation token][installation-tokens].

Match your trust policy to the [actual OIDC subject format][oidc-reference]. On GitHub.com and GHE.com, repositories created after July 15, 2026 use an immutable default `sub` that includes the owner and repository IDs. Older repositories can opt in, and renames or transfers after that date also move to the immutable format. This rollout does not include GitHub Enterprise Server. Verify the claims from a test workflow before enforcing the policy.

## 6. Handle External CI and Scheduled Jobs

External CI doesn't automatically receive an Actions token. It needs a controlled way to obtain an installation token and a lifecycle appropriate to the job.

For a small, trusted, short-running job, the following Bash example demonstrates the exchange. It requires **Bash, OpenSSL, curl, jq, and GitHub CLI**.

Configure these values through your CI platform:

- `APP_CLIENT_ID`: the App's client ID.
- `APP_INSTALLATION_ID`: the specific organization's installation ID, not the App ID.
- `APP_PRIVATE_KEY_FILE`: a protected PEM file mounted by the CI secret store.
- `OWNER` and `REPOSITORY`: the approved target, such as your organization and `platform-config`.

The App needs Issues read access and installation access to that repository. Use a single-tenant, trusted runner; anyone who can read the key can authenticate as the App.

```bash
#!/usr/bin/env bash
set +x
set -euo pipefail

: "${APP_CLIENT_ID:?Set the App client ID}"
: "${APP_INSTALLATION_ID:?Set the installation ID}"
: "${APP_PRIVATE_KEY_FILE:?Set the protected PEM file path}"
: "${OWNER:?Set the repository owner}"
: "${REPOSITORY:?Set the repository name}"

b64url() {
  openssl base64 -A | tr '+/' '-_' | tr -d '='
}

github_api() {
  local credential="$1"
  shift
  printf 'Authorization: Bearer %s\n' "$credential" |
    curl --silent --show-error --fail \
      --header @- \
      --header 'Accept: application/vnd.github+json' \
      --header 'Content-Type: application/json' \
      --header 'X-GitHub-Api-Version: 2026-03-10' "$@"
}

token=''
cleanup() {
  local status=$?
  if [[ -n "$token" ]]; then
    if ! github_api "$token" --request DELETE \
      'https://api.github.com/installation/token' >/dev/null; then
      printf '%s\n' 'ERROR: Token revocation failed; investigate.' >&2
      status=1
    fi
  fi
  exit "$status"
}
trap cleanup EXIT

now=$(date +%s)
header=$(printf '%s' '{"alg":"RS256","typ":"JWT"}' | b64url)
payload=$(jq -cn --arg iss "$APP_CLIENT_ID" \
  --argjson iat "$((now - 60))" --argjson exp "$((now + 540))" \
  '{iss: $iss, iat: $iat, exp: $exp}' | b64url)
unsigned="$header.$payload"
signature=$(printf '%s' "$unsigned" |
  openssl dgst -sha256 -sign "$APP_PRIVATE_KEY_FILE" -binary | b64url)
jwt="$unsigned.$signature"

request=$(jq -cn --arg repository "$REPOSITORY" \
  '{repositories: [$repository], permissions: {issues: "read"}}')
response=$(github_api "$jwt" --request POST --data "$request" \
  "https://api.github.com/app/installations/$APP_INSTALLATION_ID/access_tokens")
token=$(printf '%s' "$response" |
  jq -er '.token | if type == "string" and length > 0 then . else error("Missing installation token") end')
unset jwt unsigned signature response

GH_TOKEN="$token" gh api --hostname github.com --paginate \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  "/repos/$OWNER/$REPOSITORY/issues?state=open&per_page=100" \
  --jq '.[] | select(has("pull_request") | not) | {number, title}'
```

The helper sends the authorization header through stdin rather than curl's command-line arguments. Keep shell tracing, CI environment dumps, and verbose HTTP logging disabled. The CI platform remains responsible for protecting and removing the mounted key.

This is a **short-job example, not a production token broker or retry framework**. It fails on HTTP errors and attempts revocation on normal shell exit, including a failed listing. Forced termination can skip cleanup; alert and use the token's bounded expiry as a backstop, not the cleanup plan.

For services running beyond an hour, use an SDK with installation-token renewal or implement explicit refresh before expiry. Cache only appropriately scoped tokens, synchronize runner clocks, and apply the rate-limit handling described earlier. Never solve renewal by falling back to the old PAT.

Sources: [JWT claims and signing][jwt-docs], [installation-token creation][installation-tokens], and [token security and revocation][app-practices].

## 7. Prove the Replacement Before Switching Production

Testing "the request returned `200`" isn't enough.

| Test | Required outcome |
|---|---|
| Allowed operations | All expected reads and approved writes succeed |
| Disallowed private repository or write | Access is denied using the actual narrowed token |
| Removed repository grant or suspended installation | Work stops with a clear error and alert, not a PAT fallback |
| Expired runtime token | A long-running service renews correctly; short jobs fail visibly if renewal is unavailable |
| Clock skew or unavailable token issuance | Bounded failure, no secret leakage, and a documented recovery path |
| Signing-key rotation | Consumers mint new tokens with the replacement before the old key is removed |
| Original implementer's departure | The organization-owned service remains operable by its assigned team |
| Shared peak load and throttling | Backoff and queues keep the service within its operational objectives |
| Downstream workflows and protected operations | Expected triggers, approvals, and policy enforcement remain intact |
| Attribution | Logs connect App and installation IDs to the workload and run ID, without recording credentials |

For **read-only jobs**, compare results over representative runs. For **writers**, use a sandbox or side-effect-free comparison mode. Don't run both production writers and hope duplicate releases look intentional.

Define measurable acceptance criteria for your workload: expected result set, maximum acceptable failure rate and latency, rate-budget margin, and an observation window covering its real schedule. A five-minute pilot doesn't validate a monthly job.

## 8. Cut Over with an Explicit Rollback Boundary

1. **Approve a bounded wave.** Identify its consumers, responsible operator, rollback deadline, and success criteria.
2. **Quiesce old writers.** Stop or drain in-flight work before enabling the replacement writer.
3. **Switch explicitly.** Enable the App path and verify intended operations, attribution, downstream behavior, and rate headers.
4. **Observe representative runs.** Include scheduled, peak, and infrequent paths rather than only a manual test.
5. **Close the rollback window.** Retire the PAT only after its consumers have moved and the acceptance criteria hold.

Before retirement, a restricted, time-bounded legacy credential may support an **operator-controlled rollback**. It remains a live security exposure. Disable its old schedule, restrict access, name the approver, and set a removal deadline.

Do not roll back to a known-compromised credential. If compromise is suspected, prioritize containment over preserving a convenient fallback.

After revocation, the old token is not a rollback mechanism. Recovery means fixing the App path or approving a separately governed emergency credential. Don't re-create an employee-owned PAT behind everyone's back.

## 9. Retire the PAT and Tighten the Baseline

Updating the main secret is only the start:

1. Confirm every known consumer has moved, including copied credentials and recovery jobs.
2. Have the credential owner delete the obsolete PAT. Removing one organization's access is not the same as globally revoking the credential.
3. Remove old secret entries, credential-helper entries, CI variables, and obsolete references. Treat any token found in logs or artifacts as exposed.
4. Verify the revoked credential cannot perform its former private-resource operations in a controlled check, without persisting or logging it.
5. Reconcile available audit evidence and owner attestations. No single inventory view proves that every classic PAT copy has disappeared.
6. Restrict unnecessary classic PAT access, review retained fine-grained PATs, and apply lifetime and approval policies after checking exceptions.
7. Reconcile App permissions, installations, selected repositories, keys, owners, and broker grants periodically.

PAT policy restrictions do not globally revoke tokens or necessarily remove other access paths, including SSH keys created using a PAT. Review those separately.

For unavoidable exceptions, record the compatibility blocker, owner, access, storage, expiration or documented no-expiration requirement, and next review. Don't give a temporary workaround a permanent address in production.

Sources: [managing PATs][pat-docs], [organization PAT policy behavior][pat-policy], and [reviewing organization access][pat-review].

### Have separate runtime-token and signing-key incident plans

For an exposed installation token, revoke it and investigate its actions and workload. For an exposed signing key, contain affected installations as necessary, replace the key, remove compromised key material, address issued tokens, and verify denied access.

Deleting a key is not a reason to assume every issued token has disappeared. GitHub supports [suspending installations][installed-apps] during containment. Rehearse both scenarios and ensure the organization can operate the runbook without the original developer.

## Summary and Key Takeaways

- **Migrate workloads, not token strings.** Inventory every consumer and validate the operations it actually performs.
- **Use the simplest supported identity.** Repository-local Actions often need only `GITHUB_TOKEN`; identity provisioning and unsupported integrations require explicit exceptions.
- **Protect the signing authority.** Short-lived runtime tokens don't make a broadly distributed private key safe.
- **Plan shared capacity.** Installation budgets, GraphQL query costs, secondary throttling, and token renewal affect production reliability.
- **Prove both success and denial.** Test lifecycle failures, permission boundaries, and downstream workflow behavior.
- **Cut over deliberately, then remove the old access.** Rollback must be controlled, time-bounded, and unavailable to a compromised credential.

Start with one bounded, read-only integration. Finish its ownership, security, failure testing, and retirement work before declaring the migration pattern ready for broader rollout.

For architectural context, return to the [authentication patterns and security guide]({% post_url 2026-12-01-github-authentication-tokens-apps-security-patterns %}). For API efficiency, see [GitHub API best practices]({% post_url 2026-06-08-github-api-best-practices-good-citizenship %}).

[pat-docs]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
[pat-review]: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/reviewing-and-revoking-personal-access-tokens-in-your-organization
[pat-policy]: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization
[app-practices]: https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app
[permissions]: https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app
[installation-tokens]: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app
[private-keys]: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps
[app-registration]: https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app
[app-installation]: https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party
[installed-apps]: https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps
[rest-limits]: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
[graphql-limits]: https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api
[github-token]: https://docs.github.com/en/actions/concepts/security/github_token
[token-action]: https://github.com/actions/create-github-app-token/tree/f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc
[environments]: https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
[jwt-docs]: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-json-web-token-jwt-for-a-github-app
[oidc]: https://docs.github.com/en/actions/concepts/security/openid-connect
[emu-setup]: https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/understanding-iam-for-enterprises/getting-started-with-enterprise-managed-users
[entra-emu]: https://learn.microsoft.com/en-us/entra/identity/saas-apps/github-enterprise-managed-user-oidc-provisioning-tutorial
[oidc-reference]: https://docs.github.com/en/actions/reference/security/oidc#immutable-subject-claims

---

*Moving production automation off PATs? I'd love to hear which compatibility surprises and operational lessons you've found. Find me on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
