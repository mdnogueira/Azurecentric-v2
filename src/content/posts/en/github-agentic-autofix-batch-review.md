---
title: "GitHub agentic autofix: queue a batch you can review"
slug: github-agentic-autofix-batch-review
description: "Use the new REST endpoint for up to 25 code scanning alerts, with the permissions, billing and human review checks that matter."
pubDate: 2026-12-16T19:42:21Z
language: en-CA
category: cloud-security
tags: [github, code-scanning, agentic-autofix]
translationKey: github-agentic-autofix-batch-review
draft: false
---

![A marked-up code review sheet beside a tray of alert tokens; conceptual editorial illustration.](/images/news/agentic-autofix-review-desk-en.svg)

GitHub now lets you send up to 25 code scanning alerts from one repository into a single agentic autofix session through the REST API. That removes a manual assignment step. It also makes the boundary between requesting work and accepting a fix more important: an HTTP `202` confirms that the session was queued.

The [16 December announcement](https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/) introduces an API route for the workflow you can already start by selecting alerts and assigning them to Copilot. The useful adoption question is how to choose a reviewable batch and verify what happens afterwards.

## Start with a batch someone can own

The endpoint is `POST /repos/{owner}/{repo}/code-scanning/agentic-autofixes`. Its required `alert_numbers` array contains the alert numbers you want the session to tackle. The documented maximum is 25, all from the same repository.

A sensible pilot would use a few related alerts in code that one team understands. For example, several findings around a shared input-handling function might justify investigating the surrounding code together. This is a proposed way to organize the work, rather than a GitHub guarantee that related alerts will produce a better patch. Filling all 25 places is optional.

Keep a record of the repository, selected alert numbers and assignment time. That gives the reviewer enough context to reconcile the request with the later session and pull request. Resist turning every scanner event into another assignment before you have measured review effort and usage.

## Check access at both levels

The [API reference](https://docs.github.com/enterprise-cloud@latest/rest/code-scanning/code-scanning#send-code-scanning-alerts-to-agentic-autofix) requires repository write access and permission to manage code scanning alerts. GitHub App tokens and fine-grained personal access tokens need **write** access to both **Contents** and **Code scanning alerts**. Copying the permissions from the older single-alert autofix endpoint would miss this distinction.

The feature must also be enabled. For an enterprise-owned organization, enterprise policy allows organizations to configure it; the organization then enables it, and repository administrators can opt eligible repositories out. An enterprise policy allowance alone does not switch it on everywhere. The [access documentation](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/managing-access-to-agentic-autofix-for-code-scanning) also says organizations that used the public preview must enable it again.

There is an availability nuance to check before rollout. The new API announcement names GitHub Code Security and GitHub Advanced Security customers on GitHub Enterprise Cloud, including data residency, and excludes GitHub Enterprise Server. The broader agentic autofix documentation also describes eligible public repositories on GitHub.com. Those statements have different scopes; this API announcement alone does not establish access for every public repository. Verify the intended repository’s entitlement and policy. User-owned repositories belonging to Enterprise Managed Users are excluded in the current documentation.

The release is labelled an improvement; it does not explicitly declare a new preview or GA milestone for this endpoint.

## Follow the work beyond the response

The API reference defines `202` as queued. It also documents errors including `400`, `403`, `404`, `422` and `503`. A `403` can reflect an archived repository or missing Advanced Security enablement. A `422` can indicate validation failure or that the endpoint has been spammed. Treat those responses as reasons to investigate; an unconditional retry loop could create more noise.

Agentic autofix investigates the codebase and prepares proposed changes in a pull request. Its [documented validation](https://docs.github.com/en/code-security/tutorials/manage-security-alerts/reviewing-agentic-autofix-pull-requests) is best effort. CodeQL validation cannot confirm fixes for custom CodeQL queries, the security-extended query suite or findings from third-party tools.

Read the pull request description and session log, then review the entire diff. Reproduce the original problem where possible, check the changed behaviour and obtain the repository’s normal approvals. After merging, check the subsequent scan and alert state. A queued session, a generated pull request, a passing test and a closed alert answer different questions.

## Put a budget beside the pilot

[Agentic autofix consumes Code Security AI credits and GitHub Actions minutes](https://docs.github.com/en/code-security/concepts/code-scanning/autofix-for-code-scanning). A Copilot licence is not required, but that does not make the work free. The [billing documentation](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security) explains that eligible included credits are used first; further usage is metered, or all usage is metered when there is no included allowance. Billing administrators should review allowances and set a hard budget before broad enablement.

There is no verified fixed cost per batch in this article. Compare observed usage and review time during the pilot before expanding automation. The practical benefit is a repeatable way to request remediation work while keeping an accountable person responsible for accepting it.

*Illustration: original editorial artwork; not a GitHub product screen. The API has not been executed for this article, and no repository remediation or billing outcome is claimed.*

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
