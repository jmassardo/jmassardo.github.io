---
layout: post
title: "GHEC to GHES Migration: A Practical Planning Guide"
date: 2026-05-05 10:00:00 -0500
category: Blog
tags: [github, ghes, ghec, migration, devops, infrastructure, security, best-practices]
excerpt: "A comprehensive reference for planning a migration from GitHub Enterprise Cloud to GitHub Enterprise Server, covering the ghe-migrator workflow, feature parity, identity, Actions, infrastructure, and the items that are easy to overlook."
last_updated: 2026-12-11
---

There are good reasons to migrate from GitHub Enterprise Cloud (GHEC) to GitHub Enterprise Server (GHES) - regulatory requirements, data residency mandates, or a shift in hosting strategy. It is a supported path, but it's more than moving repositories. You're transitioning from a fully managed platform to one your team owns and operates.

Beyond the repo migration itself, there's a broader set of considerations around identity, secrets, Actions runners, infrastructure, and integrations that all need planning. This post is a reference guide covering those considerations, organized by area, so you can build a complete migration plan.

## First: Is GHES Actually the Right Target?

If the driver is data residency rather than "we must run it ourselves," look at [GitHub Enterprise Cloud with data residency (GHE.com)](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency) before committing to GHES. It keeps your code and metadata in a chosen region while GitHub still operates the platform, so you skip the upgrade, backup, HA, and runner-fleet work described below. Moving from GitHub.com to GHE.com is a GitHub Enterprise Importer (GEI) path, not a ghe-migrator path.

If you need the instance on your own infrastructure (air-gapped networks, sovereign hosting, or full operational control), GHES is the answer and the rest of this guide applies.

## Feature and Version Parity

GHES releases trail GHEC, so it's important to check the [GHES release notes](https://docs.github.com/en/enterprise-server@latest/admin/release-notes) to confirm which features are available on your target version. Some GHEC-only features (like GitHub-hosted runners, Copilot features integrated into the web UI, and metered billing features) are not available on GHES.

Some REST and GraphQL API endpoints also behave differently or are absent on GHES. Review the [REST API docs](https://docs.github.com/en/enterprise-server@latest/rest) filtered by GHES version to confirm your existing tooling and automation will work as expected.

[GitHub Connect](https://docs.github.com/en/enterprise-server@latest/admin/configuring-settings/configuring-github-connect/about-github-connect) can bridge some gaps by enabling unified search, unified contributions, and server statistics. It does require outbound connectivity from GHES to GHEC, so verify that works for your network environment.

**Recommended step:** Inventory the GHEC features your teams depend on and validate them against your target GHES version before committing to the migration.

## Migration Tooling: ghe-migrator, Not GEI

This is the part that trips people up. [GitHub Enterprise Importer (GEI)](https://docs.github.com/en/migrations/using-github-enterprise-importer/understanding-github-enterprise-importer/about-github-enterprise-importer) only migrates **to** GitHub Enterprise Cloud (GitHub.com or GHE.com). It does not import into GHES. The documented [ghe-migrator](https://docs.github.com/en/enterprise-server@latest/migrations/using-ghe-migrator/about-ghe-migrator) sources are GitHub.com organizations and GHES instances. The export steps below are for GitHub.com; if your source is on GHE.com, confirm the migration path with GitHub Support rather than assuming this procedure applies.

The workflow has two halves:

1. **Export from GitHub.com** with the [organization Migrations API](https://docs.github.com/en/enterprise-server@latest/migrations/using-ghe-migrator/exporting-migration-data-from-githubcom). You need owner access to the org and a personal access token (classic) with the `repo` and `admin:org` scopes.
2. **Import on GHES** with `ghe-migrator` from the administrative shell, as described in [Migrating data to GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest/migrations/using-ghe-migrator/migrating-data-to-github-enterprise-server). You need site admin access on the target.

Here's what the export side looks like:

```bash
# Start an org migration export (lock_repositories blocks writes during a production run)
curl -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -d '{"lock_repositories":true,"repositories":["my-org/api","my-org/web"]}' \
  https://api.github.com/orgs/my-org/migrations

# Poll until state is "exported" (pending -> exporting -> exported | failed)
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/orgs/my-org/migrations/MIGRATION_ID

# Download the archive (it is deleted automatically after seven days)
curl -L -o migration_archive.tar.gz \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/orgs/my-org/migrations/MIGRATION_ID/archive
```

And the import side, run on the GHES appliance:

```bash
scp -P 122 migration_archive.tar.gz admin@ghes.example.com:/home/admin/
ssh -p 122 admin@ghes.example.com

ghe-migrator prepare /home/admin/migration_archive.tar.gz      # returns a MIGRATION-GUID
ghe-migrator conflicts -g MIGRATION-GUID > conflicts.csv        # review and edit mappings
ghe-migrator map -i conflicts.csv -g MIGRATION-GUID             # apply your edits
ghe-migrator import /home/admin/migration_archive.tar.gz -g MIGRATION-GUID -u SITE_ADMIN -p TOKEN
ghe-migrator audit -g MIGRATION-GUID                            # check for failed_import records
ghe-migrator unlock -g MIGRATION-GUID                           # unlock imported repos when satisfied
```

A few constraints to plan around:

- The final export archive must be **less than 20 GB**. Large orgs need to be split into multiple exports, and `exclude_attachments: true` can shrink archives if you can live without issue and PR file attachments.
- The Migrations API is still labeled a preview, so script defensively and pin to the behavior you tested.
- Only **organization-owned** repositories are exported this way.

### What ghe-migrator Migrates

Per the [migrated data table](https://docs.github.com/en/enterprise-server@latest/migrations/using-ghe-migrator/about-ghe-migrator#migrated-data), a repository export carries its organization, users, teams, wiki, milestones, issues and comments, pull requests and reviews, commit comments, releases, issue and PR events, file attachments, **active** webhooks, deploy keys, and protected branch settings.

**Items that require separate handling (not migrated by ghe-migrator):**

- Git LFS objects (explicitly excluded, so you must push LFS content separately)
- Repository and organization rulesets (only classic protected branches migrate)
- Fork relationships (they do not persist)
- Archive status (it is unset, so re-archive after import)
- Internal visibility (internal repos arrive as private)
- PR review comments on whole files (file-level comments are not migrated)
- GitHub Actions secrets, variables, environments, and workflow run history
- Discussions and Projects
- Stars and watchers
- GitHub App and OAuth App installations
- Dependabot, code scanning, and secret scanning alerts and settings
- Organization-level webhooks
- GitHub Packages

Anything not in the migrated data table is not migrated. Each of these items needs a remediation plan. For migrations involving many repos, it's worth scripting or automating the recreation of these items.

## Identity and Access

Identity management is typically the area that requires the most planning in a GHEC-to-GHES migration.

### Commit Attribution

User identities change when moving between platforms. ghe-migrator does not use GEI-style mannequins. Instead, `ghe-migrator conflicts` produces a `conflicts.csv` migration map, and you decide for each user whether to `import` (create a new account), `map` (attach history to an existing GHES account), `rename`, or `map_or_rename`. You can also generate a user list with `ghe-migrator audit -m user -g MIGRATION-GUID > users.csv`, edit it, and apply it with `ghe-migrator map`. Get this mapping right during the trial run, because it determines who owns every issue, PR, and comment after import.

If your GHEC enterprise uses Enterprise Managed Users, source usernames carry the enterprise shortcode suffix (for example `jdoe_acme`). Decide whether GHES usernames keep that suffix and build your mapping CSV accordingly. Historical `git blame` and contribution graphs also depend on commit email addresses matching verified emails on the GHES accounts.

### Authentication

GHES requires its own authentication configuration. The options are [SAML SSO](https://docs.github.com/en/enterprise-server@latest/admin/managing-iam/understanding-iam-for-enterprises/about-saml-for-enterprise-iam), [LDAP](https://docs.github.com/en/enterprise-server@latest/admin/managing-iam/using-ldap-for-enterprise-iam/using-ldap), or [built-in auth](https://docs.github.com/en/enterprise-server@latest/admin/managing-iam/using-built-in-authentication/configuring-built-in-authentication). GHEC IdP configuration doesn't carry over, so plan for a fresh setup. ghe-migrator does not migrate external authentication data, so after you configure SAML or LDAP, users must sign in with an account whose username matches the migrated account.

### Tokens, Keys, and Apps

- **PATs, SSH keys, GPG keys**: Users must regenerate tokens and re-add keys against the new GHES instance. Existing GHEC tokens won't work.
- **GitHub Apps and OAuth Apps**: Must be re-registered on GHES. Client IDs and secrets change. Every third-party integration needs reconfiguration.
- **Team and org structure**: ghe-migrator brings over the organization and the teams associated with migrated repositories. In the [migration conflict map](https://docs.github.com/en/enterprise-server@latest/migrations/using-ghe-migrator/migrating-data-to-github-enterprise-server#reviewing-migration-conflicts), `merge` combines source and target team data; `map` uses the existing target record instead. Recreate teams that have no migrated repositories and reconfigure IdP group mappings separately.

### Enterprise Managed Users (EMUs)

GHES doesn't have EMUs - it uses its own IAM model. If you're currently using EMUs on GHEC, the approach to user lifecycle management will be on you to manage with the LDAP/SAML/SCIM configurations. Note that the GHEC enterprise doesn't disappear entirely: your GitHub Enterprise license still includes a cloud enterprise account, and you'll keep using it if you want Copilot (see below).

## Secrets, Packages, and Artifacts

These items all require manual handling during the migration.

- **Secrets**: Actions secrets, Dependabot secrets, and Codespaces secrets are not migrated by ghe-migrator (secret values can't be read back out of GitHub anyway). Inventory and re-create them on GHES. Using a secrets vault (HashiCorp Vault, Azure Key Vault) as the canonical source simplifies this and makes it repeatable. Codespaces isn't available on GHES at all.
- **GitHub Packages**: Packages don't migrate. You'll need to re-publish or mirror them. If you use GHCR (Container Registry), plan to retag and push images to the GHES registry. See the [GHES Packages docs](https://docs.github.com/en/enterprise-server@latest/admin/configuring-packages/getting-started-with-github-packages-for-your-enterprise).
- **Git LFS objects**: Not included in the migration archive. Push LFS content to the new remotes separately (for example `git lfs fetch --all` from the source, then `git lfs push --all` to GHES) and verify it before cutover.
- **Releases and release assets**: ghe-migrator migrates releases, but verify asset integrity post-migration.
- **Actions artifacts**: Workflow run artifacts and logs don't migrate. If you need historical artifacts, archive them before migration.

## GitHub Actions

Actions typically requires the most infrastructure planning in a GHEC-to-GHES migration.

### Self-Hosted Runners Are Required

GHES doesn't include GitHub-hosted runners, so you'll need to provision and manage [self-hosted runners](https://docs.github.com/en/enterprise-server@latest/actions/concepts/runners/self-hosted-runners). Key areas to plan for:

- **Runner groups and labels** to match existing workflow targeting
- **Ephemeral vs. persistent** runner strategy
- **Autoscaling** with [Actions Runner Controller (ARC)](https://docs.github.com/en/enterprise-server@latest/actions/concepts/runners/actions-runner-controller) or a custom solution
- **Network egress** for runners to pull dependencies

### Actions Availability

`actions/*` and marketplace actions need to be accessible from GHES. The two options are:

1. Synced via [GitHub Connect automatic access to GitHub.com actions](https://docs.github.com/en/enterprise-server@latest/admin/managing-github-actions-for-your-enterprise/managing-access-to-actions-from-githubcom/enabling-automatic-access-to-githubcom-actions-using-github-connect), OR
2. Manually mirrored or vendored into the GHES instance

Workflows that reference `uses: actions/checkout@v7` (or any other public action) will fail if the action isn't accessible on GHES. GHES ships bundled copies of the official `actions/*` actions, but those bundled versions lag behind GitHub.com, so newer major versions still need GitHub Connect or a [manual sync of the latest official actions](https://docs.github.com/en/enterprise-server@latest/admin/managing-github-actions-for-your-enterprise/managing-access-to-actions-from-githubcom/using-the-latest-version-of-the-official-bundled-actions). Audit all action references in your workflows before migration to identify what needs to be synced or mirrored.

### Storage

GHES requires external blob storage (S3, Azure Blob, MinIO) for Actions logs, artifacts, and caches. See [enabling Actions on GHES](https://docs.github.com/en/enterprise-server@latest/admin/managing-github-actions-for-your-enterprise/getting-started-with-github-actions-for-your-enterprise/getting-started-with-github-actions-for-github-enterprise-server).

### Reusable Workflows and Composite Actions

If these reference GHEC-hosted repos, they need to move too. Walk the full dependency tree of your workflows, not just the top-level files.

## Infrastructure and Operations

With GHES, your team takes on platform operations. Here are the key areas to plan for.

### Compute

Follow the hardware recommendations in the [installation guide for your platform](https://docs.github.com/en/enterprise-server@latest/admin/installing-your-enterprise-server/setting-up-a-github-enterprise-server-instance) (AWS, Azure, GCP, Hyper-V, OpenStack KVM, or VMware). Minimum specs vary by user count. Be generous with CPU and RAM, especially with Actions enabled.

### Storage

- Root disk plus data disk (SSD strongly recommended, NFS not supported for the data volume)
- External blob storage for Actions, Packages, and Dependabot
- Plan for growth - repos, LFS objects, and packages accumulate over time

### High Availability

GHES supports [HA replica configuration](https://docs.github.com/en/enterprise-server@latest/admin/monitoring-and-managing-your-instance/configuring-high-availability/about-high-availability-configuration). It's much easier to configure HA from the start than to add it later, so factor this into the initial deployment plan.

### Backup and DR

Configure [GitHub Enterprise Server Backup Utilities](https://docs.github.com/en/enterprise-server@latest/admin/backing-up-and-restoring-your-instance/configuring-backups-on-your-instance) on a separate host. Validate restores as part of the deployment process and determine your RPO and RTO before going live.

### Upgrades

You own the upgrade lifecycle now. GHES releases roughly quarterly, and you need to plan maintenance windows. See the [upgrade overview](https://docs.github.com/en/enterprise-server@latest/admin/upgrading-your-instance/preparing-to-upgrade/overview-of-the-upgrade-process). Hotpatches help, but feature upgrades require downtime.

### Monitoring

Set up [OpenTelemetry metrics](https://docs.github.com/en/enterprise-server@latest/admin/monitoring-and-managing-your-instance/monitoring-your-instance/opentelemetry-metrics/about-opentelemetry-metrics) and external [log forwarding](https://docs.github.com/en/enterprise-server@latest/admin/monitoring-activity-in-your-enterprise/exploring-user-activity-in-your-enterprise/log-forwarding). OpenTelemetry is the default for new installs since GHES 3.19, and collectd is [retired in 3.23](https://docs.github.com/en/enterprise-server@latest/admin/monitoring-and-managing-your-instance/monitoring-your-instance/opentelemetry-metrics/migration-guidance), so don't build new dashboards on collectd. On GHEC this is managed for you, so on GHES you'll want monitoring in place from the start.

### Network

GHES needs specific [network ports](https://docs.github.com/en/enterprise-server@latest/admin/configuring-settings/configuring-network-settings/network-ports) open. Plan for firewall rules, DNS, TLS certificates, and potentially a load balancer for HA.

## Security Features

### Advanced Security Licensing

GitHub Advanced Security is now sold as two products: **GitHub Secret Protection** (secret scanning, push protection) and **GitHub Code Security** (code scanning, Copilot Autofix, dependency review). Standalone plans are [available on GHES 3.17 and later](https://github.blog/changelog/2025-04-01-github-secret-protection-and-github-code-security-for-github-enterprise/), and metered billing on GHES requires GitHub Connect. Dependabot alerts and security updates don't need either license, but on GHES they do require [GitHub Connect for Dependabot](https://docs.github.com/en/enterprise-server@latest/admin/configuring-settings/configuring-github-connect/enabling-dependabot-for-your-enterprise). Confirm your license covers what you use today, then [enable the features for your enterprise](https://docs.github.com/en/enterprise-server@latest/code-security/how-tos/secure-at-scale/configure-enterprise-security/establish-complete-coverage/enabling-github-advanced-security-for-your-enterprise).

### Configurations That Don't Carry Over

- **Code scanning configs**: CodeQL analysis configurations in workflows port over, but any GHEC-side default setup configurations need to be re-enabled.
- **Audit log streaming**: GHEC's audit log streaming to SIEM tools needs to be reconfigured for GHES's [audit log](https://docs.github.com/en/enterprise-server@latest/admin/concepts/security-and-compliance/audit-log-for-an-enterprise) and [log forwarding](https://docs.github.com/en/enterprise-server@latest/admin/monitoring-activity-in-your-enterprise/exploring-user-activity-in-your-enterprise/log-forwarding).
- **IP allow lists**: GHEC IP allow lists don't apply. Now you handle this at the network and firewall layer.

## Copilot

This is the one area where you don't fully leave the cloud. Per [About GitHub Copilot on GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest/copilot/copilot-on-ghes/about-copilot-on-ghes), Copilot licenses can **only** be assigned on GitHub.com or GHE.com, Copilot policies are configured there, and Copilot features like Copilot Chat in the web UI are not integrated into GHES. You have two options:

1. **Keep your cloud enterprise account for Copilot.** Your GitHub Enterprise license includes an enterprise account on GitHub.com or GHE.com. Assign Copilot licenses and manage policies there, and developers authenticate local clients (IDEs, Copilot CLI) with that cloud account. Copilot works on locally checked-out code, and users can sign in to GHES from the Copilot app or run the local GitHub MCP server to reach GHES data. Enabling [license sync through GitHub Connect](https://docs.github.com/en/enterprise-server@latest/admin/configuring-settings/configuring-github-connect/enabling-automatic-user-license-sync-for-your-enterprise) keeps each person to a single GitHub Enterprise seat across cloud and server.
2. **Run Copilot CLI disconnected.** For air-gapped or disconnected instances, an admin can [configure a model provider for Copilot CLI on GHES](https://docs.github.com/en/enterprise-server@latest/copilot/copilot-on-ghes/set-up-copilot-cli), and users sign in with their GHES credentials. No cloud connection or Copilot license is needed, but you supply and pay for the model endpoint.

Either way, plan your Copilot policy and billing model explicitly. Don't assume the GHEC setup you have today maps onto GHES.

## Commonly Overlooked Items

These items are easy to miss during planning but worth reviewing early:

| Item | What to Know |
|------|-------------|
| **GitHub Pages** | Supported, but sites are served from your GHES hostname (a `pages.` subdomain when [subdomain isolation](https://docs.github.com/en/enterprise-server@latest/admin/configuring-settings/hardening-security-for-your-enterprise/enabling-subdomain-isolation) is enabled, which you should do, otherwise a path). Custom domains aren't supported the way they are on GHEC. |
| **Rulesets** | ghe-migrator migrates classic branch protection but not rulesets. Export them (`GET /repos/{owner}/{repo}/rulesets` and `GET /orgs/{org}/rulesets`) and re-create them, checking that your GHES version supports every rule type you use. |
| **Webhooks** | Active repository webhooks migrate, but organization webhooks don't. Verify secrets and receiver allow lists on every migrated hook, since requests now come from your GHES instance instead of GitHub.com. Inventory them before migration. |
| **LFS objects** | Not migrated by ghe-migrator. Push them separately and verify. LFS storage on GHES is local disk. |
| **Pre-receive hooks** | GHES supports [pre-receive hooks](https://docs.github.com/en/enterprise-server@latest/admin/enforcing-policies/enforcing-policy-with-pre-receive-hooks/about-pre-receive-hooks) and GHEC doesn't. This is actually an advantage you can leverage. |
| **Projects (V2)** | Support on GHES varies by version. Check your target release. |

## Recommended Approach

1. **Inventory first**: Build a spreadsheet covering repos, secrets, webhooks, apps, teams, and runner configurations. A complete inventory makes the rest of the planning much smoother.
2. **Dry-run on staging**: Stand up a [staging GHES instance](https://docs.github.com/en/enterprise-server@latest/admin/installing-your-enterprise-server/setting-up-a-github-enterprise-server-instance/setting-up-a-staging-instance) and run a full trial migration without `lock_repositories`. Time it, because the export plus import for a large org can take hours. Split exports to stay under the 20 GB archive limit.
3. **Audit the migration results**: Review `conflicts.csv` before import and run `ghe-migrator audit` afterward, filtering for `failed_import`, `failed_map`, and similar states. Anything that failed needs a fix before the production run.
4. **Validate before cutover**: Verify commit history, PR state, issue links, Actions workflows, and package availability on staging before migrating production.
5. **Script the gaps**: Automate the recreation of webhooks, secrets, team memberships, and app registrations. This makes the process repeatable and reduces manual error.
6. **Communicate the timeline**: Give teams advance notice. PATs need regenerating, SSH keys need re-adding, and bookmarks need updating. Clear communication helps the transition go smoothly.

## Summary and Key Takeaways

- **Use ghe-migrator, not GEI.** GEI only targets GitHub Enterprise Cloud. ghe-migrator handles the core repo data well, but there's a clear list of items it doesn't cover (LFS, rulesets, secrets, alerts, packages). Plan for those gaps early.
- **Identity needs the most attention.** User mapping in `conflicts.csv`, auth reconfiguration, and token regeneration affect every user.
- **Copilot still lives in the cloud** unless you go the disconnected Copilot CLI route.
- **Actions requires the most infrastructure work.** Self-hosted runners, action mirroring, and blob storage are net-new operational responsibilities.
- **Platform operations are now yours.** Upgrades, monitoring, HA, and backups need staffing and process from day one.
- **A staging dry-run is essential.** A full trial migration surfaces issues before they affect production.

The migration is absolutely doable with the right planning. The repos themselves move in hours. The broader ecosystem - identity, integrations, infrastructure - takes longer and benefits from a thorough, phased approach.

---

*Planning a GitHub Enterprise migration or comparing notes after one? Find me on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
