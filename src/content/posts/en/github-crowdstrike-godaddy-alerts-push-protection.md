---
title: "GitHub’s new detectors: separate alerts from push blocking"
slug: github-crowdstrike-godaddy-alerts-push-protection
description: "CrowdStrike and GoDaddy detection differs from seven new default push patterns. Check capabilities, ownership and licensing before relying on coverage."
pubDate: 2026-12-23T18:35:45Z
language: en-CA
category: cloud-security
tags: ["github", "secret-scanning", "crowdstrike", "godaddy", "devsecops"]
translationKey: github-crowdstrike-godaddy-alerts-push-protection
draft: false
---

![Three newly added alert patterns alongside seven patterns added to push protection defaults. Protection must be enabled.](/images/news/detector-change-ledger-en.svg)

*Editorial summary of the [GitHub announcement](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/), not a product screen.*

GitHub’s latest secret-scanning update contains two different changes: new CrowdStrike and GoDaddy alert patterns, and expanded default push blocking for seven other patterns. Keep those lists separate when updating your repository controls.

The distinction changes the response. A team using CrowdStrike or GoDaddy needs an alert owner. It should not tell developers that these three new patterns will now be blocked on push: the [current pattern reference](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns) lists **no push protection and no validity check for any of the three**.

| Newly detected pattern | Push protection | Validity check |
| --- | --- | --- |
| `crowdstrike_cid` | No | No |
| `crowdstrike_falcon` | No | No |
| `godaddy_personal_access_token` | No | No |

## The separate push-protection change

The [release](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/) adds these patterns to the defaults **when push protection is enabled**:

| Provider | Pattern |
| --- | --- |
| Buildkite | `buildkite_user_access_token` |
| Cloudflare | `cloudflare_access_service_token` |
| Docker | `docker_swarm_unlock_key` |
| Firebase | `firebase_cloud_messaging_server_key` |
| Flickr | `flickr_api_key` |
| GitLab | `gitlab_pipeline_trigger_token` |
| Siemens | `siemens_code_token` |

This is a pattern change, not evidence that every repository has the control enabled. The [push-protection guide](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) distinguishes repository-level enablement from default user-level protection for public repositories on GitHub.com. Check the actual repository settings and bypass permissions. For repository protection, writers can bypass with a reason by default; delegated bypass can restrict that decision.

Record which of these patterns is relevant to your toolchain. A policy description saying only “secret scanning enabled” hides the difference between detection after exposure and prevention at push time. An accepted push also cannot establish the absence of credentials: GitHub limits push protection to token versions it can identify confidently.

## Give the alert somewhere useful to go

For an Azure-connected repository, identify the service owner before an alert arrives. A DNS integration and an endpoint-security integration may belong to different teams, even when both configurations live in the same repository. These are illustrative dependencies, not claims that the announcement creates an Azure integration.

Keep the pattern identifier, repository location and owner in the response record. Avoid copying the matched value into a ticket or chat. A pattern match does not establish that the value is currently usable, and the absence of a validity check does not make it harmless. Confirm what the detected item represents and use the issuer’s documented response; do not treat every identifier as an interchangeable, rotatable API secret.

For an exposed credential, [GitHub’s remediation guidance](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) calls for revocation, replacement and updates to dependent services. Deleting the line from Git alone does not invalidate the credential. Coordinate replacement where revocation could interrupt a service, and review possible unauthorized use before closing the incident.

Microsoft’s [secret-management guidance](https://learn.microsoft.com/en-us/azure/security/fundamentals/secrets-best-practices) adds the longer-term work: inventory credentials, keep them out of source and deployment output, retrieve them through an appropriate secret store, and maintain a rotation process. Managed identities can reduce stored credentials where the Azure integration supports them; they are not a replacement for every third-party credential.

## Check entitlement before expanding coverage

The update is free for public repositories and available to organization-owned private/internal repositories with GitHub Secret Protection. [Paid licence usage](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security) is measured using unique active committers, with a 90-day activity window. Review entitlement and usage before enabling more private repositories. No fixed cost per repository or remediation is established here.

The release is labelled an improvement and does not specify a new GA/preview milestone or an Enterprise Server version. No push test, provider-side credential operation or Azure deployment was executed for this article. A useful next action is to update the control record with the exact pattern, its actual capabilities and the person responsible for the response.

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
