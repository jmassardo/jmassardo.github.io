---
layout: post
title: "Streaming GitHub Audit Logs Without Setting Your SIEM on Fire"
date: 2026-12-18 10:00:00 -0600
category: Blog
tags: [github, security, audit-log, siem, splunk, datadog, azure, aws, compliance, devops]
excerpt: "GitHub audit log streaming takes about five minutes to set up. Avoiding the surprises takes more planning. Here's the guidance I give customers, plus the quirks of each destination."
---

Setting up Audit Log Streaming in GitHub Enterprise Cloud is super simple. Basically just the DNS name and a token. The real work happens *before* you click **Save**. Understanding the volume of data, the IP addresses that don't show up, the duplicates nobody warned you about, and the alert that fires at 2 a.m. because nobody sized the destination.

This post starts with guidance that applies to every destination. After that, there's a section for each destination that has its own quirks.

> Based on GitHub Enterprise Cloud documentation reviewed on December 18, 2026. Several features are in **public preview** and may change; I've marked them as we go.

## TL;DR

- **Setup is easy.** Pick a destination, paste credentials, click **Check endpoint**, save.
- **Source IP disclosure won't see through your proxy.** If users egress through a proxy or firewall, you'll mostly get the egress IP.
- **API Request Events and Git events are loud.** Size the destination (and the budget) before you turn things on.
- **Delivery is at-least-once.** Expect occasional duplicates and deduplicate on `_document_id`.
- **GitHub buffers for seven days and health-checks every 24 hours.** That's a safety net, not monitoring. Build your own "the stream went quiet" alert.
- **Use least-privilege, rotatable credentials and restrict network access** to GitHub's `hooks` IP ranges where your destination supports it.
- **The stream only moves forward.** Backfill history from the REST API if you need it.
- **Destinations differ.** Datadog can't use the full seven-day buffer, object storage needs a reader, and Microsoft Agent 365 and Purview only receive Copilot agent session events.

## Pick Your Destination

GitHub Enterprise Cloud can stream to these destinations. See [Setting up audit log streaming](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-audit-log-streaming).

| Destination | Type | Authentication | Receives |
| :--- | :--- | :--- | :--- |
| Splunk | SIEM (HTTP Event Collector) | HEC token | All streamed events |
| Datadog | Log platform | Client token or API key | All streamed events |
| Azure Event Hubs | Event broker | Connection string | All streamed events |
| Amazon S3 | Object storage | Access keys or OIDC | All streamed events |
| Azure Blob Storage | Object storage | SAS URL | All streamed events |
| Google Cloud Storage | Object storage | Service account JSON key | All streamed events |
| Microsoft Agent 365 (preview) | Agent governance | Microsoft Entra | Copilot agent session events only |
| Microsoft Purview (preview) | Data governance | Microsoft Entra | Copilot agent session events only |

The types matter. **SIEMs and log platforms** index events as they arrive, so volume hits them immediately. **Object storage** just stores files, so you need something else to read them. **Event Hubs** is a pipe, so something downstream has to consume it before its retention runs out.

## How the Pieces Fit

```mermaid
flowchart LR
    A[Enterprise, org, and repo activity] --> B[GitHub audit log]
    G[Git events: clone, fetch, push] --> B
    R[API Request Events<br/>optional] --> B
    P[Copilot agent session events<br/>preview, optional] --> B
    B --> C[Stream buffer<br/>up to 7 days]
    C -->|at-least-once| S1[Stream 1<br/>for example, Splunk or Datadog]
    C -->|at-least-once| S2[Stream 2, preview<br/>for example, S3 for retention]
    S1 --> F[Detection and investigation]
    S2 --> L[Long-term retention]
    H[Daily health check] -.->|email on failure| I[Enterprise owners]
    C -.-> H
```

The stream exports audit *and* Git events for every organization in the enterprise, starting when you enable it. See [About audit log streaming](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#about-audit-log-streaming).

## Guidance for Every Destination

Everything in this part comes from how GitHub produces and delivers the stream. It applies no matter where the data lands.

### 1. Source IP Disclosure Probably Won't Show What You Expect

Turning on **Enable source IP disclosure** sounds like an instant win for incident response. It's useful, but it has limits.

GitHub records the IP address of the connection *it sees*. If your developers sit behind a corporate proxy, VPN concentrator, secure web gateway, or NAT firewall, that's usually the egress IP, not the user's workstation. You'll get many events from a handful of addresses and very little per-user location detail.

The [IP display documentation](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/displaying-ip-addresses-in-the-audit-log-for-your-enterprise#events-that-display-ip-addresses-in-the-audit-log) also lists cases where no IP appears at all:

- `api.request` events without repository context, such as GraphQL requests or endpoints that reference only a user or organization.
- Events where the recorded actor differs from whoever performed the action.
- Actions performed by bots or automated systems.
- For enterprises that don't use Enterprise Managed Users, personal-account activity like authenticating to GitHub.com or interacting with public repositories.

**What to do about it:**

- Treat the GitHub IP as one signal, not the answer. Correlate it with proxy, VPN, or gateway logs to get back to an actual user and device.
- Use the actor, `user_agent`, and token fields (covered below) alongside the IP.
- Check with legal or privacy first. The docs are explicit that you're responsible for obligations that come with viewing or storing IP addresses. Disclosure applies to *new and existing* events and shows up in every organization's audit log in the enterprise.

### 2. API Request Events and Git Events Are Loud

This is the one I always warn about, because I've seen it happen more than once. A customer enables **API Request Events**, every CI pipeline, bot, and integration in the enterprise starts showing up in the stream, and the destination falls over. Congratulations, you've DDoSed yourself. Some customers plan for the volume of ingest but fail to plan for the storage and vice versa. Make sure you can accept, process, and store the volume of data that will come your way.

API request streaming is limited to security-relevant endpoints, according to [Enabling audit log streaming of API requests](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#enabling-audit-log-streaming-of-api-requests). In a large enterprise with heavy automation, "security-relevant" can still mean a lot of traffic.

It's not just API requests. The stream also includes **Git events** like `git.clone`, `git.fetch`, and `git.push`. A busy CI fleet that clones on every job produces plenty of those on its own.

How the pain shows up depends on the destination:

- **SIEMs and log platforms** (Splunk, Datadog) feel it as indexer load and, usually, a bigger bill.
- **Event Hubs** feels it as throttling if the namespace doesn't have enough capacity.
- **Object storage** absorbs it easily, then hands the problem to whatever reads the files.

**What to do about it:**

- Turn on the base stream first. Watch volume and cost for a week to get a baseline.
- Before enabling API Request Events, talk to whoever owns destination capacity *and* whoever owns the budget.
- Enable API Request Events in a deliberate window, then watch closely for the first few days.
- If volume is a problem, filter or route lower-value events at ingest instead of turning off the stream.
- Reduce noise at the source. CI jobs that do a full clone every run are good candidates for caching or shallow clones.

### 3. Expect Duplicates

GitHub uses **at-least-once** delivery. It confirms the destination accepted the payload, and if something goes wrong in transit, it retries. During network blips, the same event may arrive twice. It's rare, but it happens.

That's the right trade-off for audit data: an occasional duplicate beats a missing event. Just don't let it skew your counts.

**What to do about it:** Most audit log events include a `_document_id` field, which makes a good deduplication key. See the [list of common audit log fields](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/audit-log-events-for-your-enterprise). Deduplicate in any search or alert that counts things. "More than five repositories deleted in ten minutes" is exactly the kind of threshold a duplicate can trip.

### 4. The Buffer and Health Check Are a Safety Net, Not Monitoring

GitHub gives you some resilience for free:

- **Seven-day buffer.** If the stream is paused or the destination is unreachable, GitHub keeps events for up to seven days and delivers them when the stream recovers. If the outage lasts longer than a week, the stream resumes from one week prior. After three weeks or more, it starts fresh from the current time.
- **Daily health checks.** Every 24 hours, GitHub checks each stream. If it's misconfigured, enterprise owners get an email. To avoid dropped events, fix a misconfigured stream within **six days**.

Both are documented in [About audit log streaming](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#about-audit-log-streaming) and [Health checks for audit log streams](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#health-checks-for-audit-log-streams).

That's a good backstop. But a daily check that emails enterprise owners, who might not run the destination, isn't a detection strategy. Your security operations center (SOC) should know within minutes when audit data stops flowing.

**What to do about it:**

- Route enterprise owner notifications somewhere a human actually reads. A distribution list beats one person's inbox.
- Build your own **silence alert**. A healthy enterprise generates audit events constantly, so a long gap is suspicious. For a SIEM, alert on time since the last event. For object storage, alert on time since the last new file.
- For planned maintenance, **pause** the stream instead of letting it fail. GitHub holds events and delivers them when you resume. See [Pausing audit log streaming](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#pausing-audit-log-streaming). (Datadog users: read the Datadog section before relying on this.)

### 5. Lock Down Credentials and Network Access

Every destination needs a credential GitHub can use to write. Treat it like any other production secret.

**Use least privilege.** GitHub only needs to *write*. The docs spell out minimal permissions for several destinations, such as `s3:PutObject` for S3 and `Create` and `Write` for an Azure SAS token. Never hand GitHub a credential that can read or delete your audit history.

**Prefer short-lived credentials where you can.** S3 supports OpenID Connect (OIDC), so GitHub doesn't store a long-lived secret at all. Microsoft Agent 365 and Purview authorize through Microsoft Entra.

**Plan rotation.** For everything else, rotate on a schedule. The [REST API for enterprise audit logs](https://docs.github.com/en/enterprise-cloud@latest/rest/enterprise-admin/audit-log) can list, create, and update stream configurations, so rotation can be a script instead of a calendar reminder.

**Restrict network access.** GitHub's [meta API](https://docs.github.com/en/enterprise-cloud@latest/rest/meta/meta#get-github-enterprise-cloud-meta-information) publishes the IP ranges used for streaming connections under the `hooks` key:

```bash
curl -s https://api.github.com/meta | jq -r '.hooks[]'
```

Where your destination supports it, allow inbound traffic only from those ranges. They can change, so automate a periodic sync instead of pasting them into a firewall rule and forgetting about them. If you use GitHub Enterprise Cloud with data residency, use the meta endpoint for your GHE.com subdomain, and check the Azure sections below for restrictions.

**Keep encryption verification on.** Streams are always encrypted in transit. Where GitHub offers certificate verification, such as Splunk's **Enable SSL verification**, leave it on.

### 6. The Stream Doesn't Backfill

The stream only exports events from the time you enable it. It won't send last month's activity just because you connected a destination today.

GitHub's audit log keeps events for **180 days** and Git events for **seven days**, according to [About the audit log for your enterprise](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/about-the-audit-log-for-your-enterprise). If you need history, pull it with the [enterprise audit log REST API](https://docs.github.com/en/enterprise-cloud@latest/rest/enterprise-admin/audit-log#get-the-audit-log-for-an-enterprise) when you turn the stream on. Deduplicate the overlap between the backfill and the live stream on `_document_id`.

### 7. Use a Second Stream for Long-Term Retention (Preview)

Compliance teams often want years of audit history. Keeping years of high-volume data in a SIEM gets expensive fast.

GitHub supports up to **two streams** per enterprise, in public preview. They can be the same type or different providers, and paused streams count toward the limit. See [Streaming to multiple endpoints](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#streaming-to-multiple-endpoints).

A common pattern is a SIEM for detection plus cheap object storage for retention. If you try to create a third stream through the REST API, it returns HTTP `422`. In the UI, **Configure stream** simply disappears once you have two.

### 8. Settle Data Residency First

If you have data residency requirements, configure the destination to ingest and store data in the right region *before* you enable streaming. The docs list this as a prerequisite. With two streams, check both. For S3 with OIDC, the docs specifically warn that the bucket region you choose can be outside your enterprise's data residency region.

### 9. Know Which Fields Matter in an Incident

Once data is flowing, make sure your SOC knows what to look for. These fields do a lot of heavy lifting:

| Field | Why it matters |
| :--- | :--- |
| `action` | What happened, such as `repo.destroy`, `org.update_member`, or `git.clone` |
| `actor`, `actor_is_bot` | Who or what did it |
| `actor_is_agent` | Whether an AI agent performed the action, on events that include it |
| `hashed_token` | SHA-256 hash of the token used, so you can trace everything a compromised token touched |
| `programmatic_access_type`, `token_scopes` | How the actor authenticated and what the token could do |
| `user_agent` | Helpful for spotting unexpected tooling |
| `_document_id` | Deduplication key |

If a personal access token leaks, hash it and search for every event it produced. See [Identifying audit log events performed by an access token](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/identifying-audit-log-events-performed-by-an-access-token).

Then build starter alerts for high-signal events, such as:

- Repository deletions and visibility changes
- Changes to enterprise or organization security settings
- New owners or admins
- Secret scanning push protection bypasses
- Disabled branch protections or rulesets

Use the [audit log events reference](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/audit-log-events-for-your-enterprise) to map each one to its `action` value.

### 10. Decide About Copilot Agent Session Events (Preview)

If your enterprise uses Enterprise Managed Users, on GitHub.com or GitHub Enterprise Cloud with data residency, you can stream Copilot agent session activity too. Enable the **Copilot Usage Records Streaming** policy under **AI controls** → **Copilot**, in the "Billing & usage" section. See [Enabling audit log streaming of Copilot agent session events](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#enabling-audit-log-streaming-of-copilot-agent-session-events).

As agents do more work in your repositories, your audit trail should cover them. Two cautions:

- **It's more volume.** Section 2 applies here as well.
- **It may contain sensitive content.** Find out what these events include before you decide who can read them. The [audit log events for agents](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/enterprise-administrators/agentic-audit-log-events#streaming-audit-log-events) reference explains the event data.

## Destination-Specific Guidance

Now for the parts that change depending on where the data goes.

### Splunk

**Setup.** Splunk receives the stream through its HTTP Event Collector (HEC). The endpoint must accept HTTPS. In GitHub, provide the domain, port, and HEC token. See [Setting up streaming to Splunk](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-splunk).

- For **Splunk Cloud**, use domain `http-inputs-<host>` (for example, `http-inputs-mycompany.splunkcloud.com`) and port `443`.
- For a **Splunk Cloud free trial**, use domain `inputs.<host>` and port `8088`.
- If you **self-host the receiver**, such as an OpenTelemetry collector with a Splunk HEC receiver, GitHub validates the endpoint at `<domain>:<port>/services/collector`. Make sure it's reachable there.

**Keep SSL verification on.** Splunk's setup includes an **Enable SSL verification** checkbox. Leave it selected and use a valid certificate.

**Scope the HEC token.** Create a token just for GitHub, restrict it to a dedicated index such as `github`, and set the default sourcetype. A leaked token then only affects one index.

**Use the Splunk Add-on for GitHub.** The [Splunk Add-on for GitHub](https://splunk.github.io/splunk-add-on-for-github-audit-log-monitoring/CongfigureGitHubCloudLogStreaming/) documents the streaming setup and expects the `github:cloud:audit` sourcetype. Set that on the HEC token so field extractions and dashboards line up.

**Restrict HEC to GitHub's IPs.** For Splunk Cloud, manage HEC IP allow lists with the [Admin Config Service](https://docs.splunk.com/Documentation/SplunkCloud/latest/Config/ConfigureIPAllowList). For self-managed Splunk, use your firewall, load balancer, or network security group.

**Watch license usage.** With ingest-based licensing, section 2 is a budget conversation as much as a capacity one.

**Deduplicate in SPL.** Splunk treats fields that start with an underscore as internal, so check how `_document_id` lands in your index and add a field alias if needed:

```spl
index=github sourcetype=github:cloud:audit action="repo.destroy"
| dedup _document_id
| stats count by actor, repo
```

**Silence alert:**

```spl
| tstats latest(_time) as last_event where index=github sourcetype=github:cloud:audit
| eval minutes_since_last_event=round((now() - last_event) / 60)
| where minutes_since_last_event > 60
```

Tune the threshold to your enterprise. A small enterprise might be quiet overnight; a large one shouldn't be quiet for long.

### Datadog

**Setup.** Create a client token or API key in Datadog, then choose your Datadog **site** in GitHub. No bucket or storage container is required. After a few minutes, filter logs by `github.audit.streaming` to find the data. See [Setting up streaming to Datadog](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-datadog).

**The 18-hour catch.** This is the big one. Datadog only accepts logs from up to **18 hours in the past**. GitHub will still buffer for seven days, but if the stream is paused or failing for more than 18 hours, Datadog may reject the older events when delivery resumes. See [Pausing audit log streaming](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#pausing-audit-log-streaming).

That changes the math on section 4:

- Your effective safety window is **18 hours**, not seven days.
- GitHub's daily health check can't reliably catch a problem in time. Your own silence alert isn't optional here.
- Keep pauses for maintenance well under 18 hours.
- Consider a second stream to object storage, so a Datadog outage doesn't leave a permanent gap.

**Pick the right site.** Choosing the wrong Datadog site is the most common reason data doesn't show up. Match your Datadog URL to the [Datadog sites](https://docs.datadoghq.com/getting_started/site/) table.

**Mind the bill.** Datadog charges for log ingestion and indexing, so section 2 is a cost conversation here too. Use exclusion filters or indexes to keep noisy events out of expensive retention.

### Azure Event Hubs

**Setup.** Provide the event hub name and a connection string from a shared access policy. See [Setting up streaming to Azure Event Hubs](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-azure-event-hubs).

**Least privilege.** The docs let you pick an existing policy or create one. Create a dedicated policy on the specific event hub with **Send** permission only, instead of reusing a namespace-wide policy that can also listen or manage.

**Size for throughput.** Event Hubs throttles when the namespace runs out of capacity. Plan throughput units (or processing units) for the volume from section 2, especially before you enable API Request Events.

**Remember it's a pipe.** Event Hubs keeps messages for a limited retention period. Whatever consumes it, such as Microsoft Sentinel, a Splunk input, or a custom function, needs to keep up. GitHub's seven-day buffer doesn't help if events reach Event Hubs and then age out before anyone reads them. Monitor consumer lag, not just incoming messages.

**Watch the restrictions.**

- Event Hubs in **Azure Government** isn't supported.
- With **GitHub Enterprise Cloud with data residency**, streaming to Event Hubs isn't supported with IP firewall rules enabled. Lean on the scoped Send-only policy instead.

### Amazon S3

**Setup.** Choose access keys or OIDC. See [Setting up streaming to Amazon S3](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-amazon-s3).

**Use OIDC.** OIDC means no long-lived AWS keys stored in GitHub. The trust policy's `sub` condition is your enterprise (`https://github.com/ENTERPRISE`, case-sensitive) or, for data residency, `https://SUBDOMAIN.ghe.com`. If your subdomain changes or the enterprise is deleted, remove the old subject from your trust policies. Creating a new one doesn't revoke the old one.

**Block public access and grant only `s3:PutObject`.** That's the only permission GitHub needs.

**Check the region.** The docs warn that the bucket region can be outside your enterprise's data residency region. Choose it deliberately.

**Plan retention and immutability.** Use lifecycle rules to move older logs to cheaper storage classes. If auditors want tamper-evident logs, look at S3 Object Lock, then click **Check endpoint** again to confirm GitHub can still write.

**Give the files a reader.** Objects land as gzipped JSON named `YYYY/MM/DD/HH/MM/<uuid>.json.log.gz`. To query them, you need something like Athena or a SIEM input that reads S3. You can also send them into [AWS CloudTrail Lake](https://github.com/aws-samples/aws-cloudtrail-lake-github-audit-log).

**Silence alert.** Alert when no new objects arrive for a while, such as with S3 event notifications or a scheduled check on the newest key.

### Azure Blob Storage

**Setup.** Generate a SAS URL for the container with **only** `Create` and `Write` permissions. See [Setting up streaming to Azure Blob Storage](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-azure-blob-storage).

**SAS tokens expire.** You set the expiry date when you generate the token, and the stream breaks when it passes. Match the expiry to your rotation policy, then rotate *before* it expires. Don't wait for the health check email.

**Watch the restrictions.**

- Blob storage in **Azure Government** isn't supported.
- With **GitHub Enterprise Cloud with data residency**, Blob Storage doesn't support IP firewall restrictions in any region. You have to allow access from all networks, and the scoped SAS token is your main control. Adding GitHub's `hooks` ranges to the storage firewall won't make it work.

**Plan retention and immutability.** Use lifecycle management for cheaper tiers and immutable storage policies if you need tamper-evident logs. Re-run **Check endpoint** after you change policies.

**Give the files a reader.** As with S3, files land as gzipped JSON and need something downstream to query them.

### Google Cloud Storage

**Setup.** Create a service account and a JSON key. Give the service account the **Storage Object Creator** role on the bucket, then paste the full JSON key into GitHub. See [Setting up streaming to Google Cloud Storage](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-google-cloud-storage).

**Grant the role on the bucket, not the project.** The service account doesn't need any project-level roles. Storage Object Creator on the one bucket is enough.

**Rotate the key.** Service account JSON keys are long-lived. Put them on your rotation schedule and update the stream through the REST API.

**Plan retention and give the files a reader.** Use lifecycle rules for older data, and consider bucket retention policies if you need tamper-evident logs. To query the files, load them into something like BigQuery or a SIEM that reads Cloud Storage.

### Microsoft Agent 365 and Microsoft Purview (Preview)

These two destinations are different from everything above. They receive **only Copilot agent session events**, not your regular audit or Git events. Both are in public preview and require Enterprise Managed Users. See [Setting up streaming to Microsoft Agent 365](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-microsoft-agent-365) and [Setting up streaming to Microsoft Purview](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise#setting-up-streaming-to-microsoft-purview).

**Setup.** Enable the **Copilot Usage Records Streaming** policy first. Then configure the stream and authorize the GitHub app with Microsoft Entra.

**Decide on raw content (Agent 365).** **Include raw content** is on by default. That means prompts, responses, tool inputs and results, and client addresses. Turn it off and you share only metadata, such as dates, model names, token counts, and tool names. This setting applies only to that connection. Make this a deliberate privacy decision, not a default you discover later.

**They use a stream slot.** These count toward the two-stream limit. If you want a SIEM *and* Agent 365 or Purview, that's both slots, with nothing left for long-term retention.

**Most of the general guidance still applies to the GitHub side.** That includes buffering, health checks, and the Copilot volume caution. IP disclosure, Git events, and API Request Events don't apply to these destinations.

## The Checklist

Before you click **Save**:

- [ ] Destination chosen with its quirks in mind (Datadog's 18-hour window, Azure restrictions, Agent 365 and Purview scope)
- [ ] Write-only, least-privilege credential, using OIDC or Entra where available
- [ ] Rotation plan for any credential that expires or is long-lived
- [ ] Network access restricted to GitHub's `hooks` IP ranges where supported, with a sync plan
- [ ] Data residency confirmed for every destination
- [ ] Legal and privacy sign-off for source IP disclosure and Copilot raw content
- [ ] Capacity and budget owners aware of what's coming

After it's running:

- [ ] One-week volume baseline before enabling API Request Events
- [ ] Silence alert on your side, plus enterprise owner emails routed to a monitored list
- [ ] Deduplication on `_document_id` in count-based searches and alerts
- [ ] Historical backfill from the REST API, if needed
- [ ] Second stream for long-term retention, if your slots allow it
- [ ] Starter alerts for high-signal events and a runbook for token-based investigations

## Wrapping Up

GitHub made audit log streaming easy, and that's a good thing. Most problems don't come from setup, or even from the destination. They come from assumptions: that source IPs show users, that more events are always better, that every event arrives exactly once, or that GitHub's health check will catch issues fast enough.

Get the general guidance right first, then handle your destination's quirks. Datadog's 18-hour window and the Azure data residency restrictions are the ones most likely to surprise you. Do that, and your audit log will be ready when you actually need it.


---

*Streaming GitHub audit logs somewhere interesting, or found a destination quirk I missed? I'd love to hear about it. Find me on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
