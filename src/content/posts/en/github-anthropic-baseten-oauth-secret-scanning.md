---
title: "GitHub adds Anthropic OAuth and Baseten secret detection"
slug: github-anthropic-baseten-oauth-secret-scanning
description: "Six new alert patterns, three Anthropic push-protection defaults and Baseten partner reporting: what to check in your repositories."
pubDate: 2026-12-26T20:43:11Z
language: en-CA
category: cloud-security
tags: ["github", "secret-scanning", "anthropic", "baseten", "devsecops"]
translationKey: github-anthropic-baseten-oauth-secret-scanning
draft: false
---

![Editorial illustration of a hand removing a key from a code notebook.](/images/news/anthropic-baseten-credentials-editorial.webp)

*Editorial illustration: keep credentials out of source code. This is not a product screen.*

If your team uses Anthropic OAuth or Baseten, GitHub’s [26 December secret-scanning update](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/) deserves a small change to your repository security checks. It adds six alert patterns and extends enabled push protection to the three Anthropic OAuth patterns. Baseten also joins the partner programme for reporting publicly exposed keys to their issuer.

Start with the credentials your applications actually use. “Anthropic supported” is too broad a description for an inventory: this announcement names OAuth access tokens, client secrets and refresh tokens. It does not say that every Anthropic credential format receives a new control.

## What will be detected, and what will block a push?

The release lists these new user-alert patterns:

| Provider | Pattern |
| --- | --- |
| Anthropic | `anthropic_oauth_access_token` |
| Anthropic | `anthropic_oauth_client_secret` |
| Anthropic | `anthropic_oauth_refresh_token` |
| Baseten | `baseten_api_key` |
| LogicMonitor | `logicmonitor_scim_token` |
| STONE PAGAMENTOS S.A. | `transactional_prd_api_key` |

The three Anthropic patterns are added to the push-protection defaults **when that protection is enabled**. The [current supported-pattern reference](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns) confirms push protection for those three, without validity checks. It lists neither push protection nor validity checks for the new LogicMonitor and Stone patterns. At the time of checking, the reference did not yet contain a Baseten entry; the announcement establishes its new detection and partner reporting, but does not establish additional capabilities.

A match therefore needs investigation. For the Anthropic OAuth patterns, do not expect an “active” result from a validity check to decide whether to respond. Establish the issuing application and credential owner without pasting the secret into another ticket, log or chat.

## Check the repository before relying on prevention

Open the relevant repository’s security settings and confirm whether repository-level secret scanning and push protection are enabled. [GitHub distinguishes](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) this from the default user-level protection for public repositories. A developer’s personal protection is not proof that the repository has the same controls or alert trail.

Review who may bypass a block. Repository writers can normally bypass with a reason; delegated bypass can restrict that decision. Also check token coverage: GitHub’s protection targets versions it can identify confidently. An accepted push is not a clean bill of health for every credential format.

As an illustrative example, a repository used by an Azure-hosted application might contain both a Baseten API integration and an Anthropic OAuth integration. Assign the credentials to their actual service owners. The update does not justify telling that team that all six newly detected patterns will be blocked before a commit reaches GitHub.

## Treat issuer notification as a response path

For exposed Baseten keys in public repositories, GitHub says it reports the finding to Baseten so the key can be revoked or rotated. That statement does not confirm that a particular key has already been invalidated. [Partner alerts](https://docs.github.com/en/code-security/concepts/secret-security/about-alerts) go to the issuer; repository user alerts are a separate channel.

For a real exposure, identify affected consumers, follow the issuer’s revocation or replacement process, update dependent services and investigate possible misuse. [Removing a credential from Git alone](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) does not revoke it. Coordinate replacement where an abrupt change could interrupt a workload.

For Azure teams, the longer-term work remains familiar: keep an inventory, keep secrets out of code and deployment output, and retrieve them from an appropriate secret store. Microsoft’s [secret-management guidance](https://learn.microsoft.com/en-us/azure/security/fundamentals/secrets-best-practices) also recommends managed identities where supported. They can remove some stored Azure credentials, but do not automatically replace third-party OAuth secrets or rotate every external API key.

## Availability and the licensing check

GitHub describes the update as free for public repositories and available to organization-owned private/internal repositories with GitHub Secret Protection. Check your plan and entitlement before expanding private coverage. [Secret Protection licensing](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security) uses unique active committers over a 90-day activity window; this is not a fixed fee for each new detector.

The announcement is labelled an improvement and does not specify a new preview/GA milestone or an Enterprise Server version. No live push, credential revocation or Azure deployment was performed for this article. The useful next step is a read-only check of your repository settings and credential inventory, followed by an owner for each relevant alert.

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
