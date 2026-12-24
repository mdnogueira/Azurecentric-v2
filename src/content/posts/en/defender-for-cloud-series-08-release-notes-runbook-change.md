---
title: "Defender for Cloud changes: turn the release note into a verified runbook update"
description: "Review Arc proxy support for Defender for SQL as an operational change: scope, installed version, permissions, protection evidence and billing."
pubDate: "2026-12-24T16:20:30+00:00"
language: "en-CA"
category: cloud-security
tags: ["defender-for-cloud", "azure-arc", "sql-server", "operations"]
translationKey: "defender-for-cloud-series-08-release-notes-runbook-change"
draft: false
---

*Episode 8 of the series Cloud Security – Microsoft Defender*

[View the series](/series/cloud-security-microsoft-defender)

A release note belongs in a runbook when it changes a decision somebody has to make. The useful output is a small change proposal: what is affected, who can authorize it, what it may cost and what evidence would show that it worked.

For this episode, the example is **Arc proxy support for Defender for SQL Servers on Machines**. Microsoft's [4 November 2026 release note](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#arc-proxy-support-for-defender-for-sql-servers-on-machines) is still operationally relevant at this review on 17 December. This is a worked change review, not a claim that the feature was announced today or that a deployment has been tested.

![Conceptual illustration comparing a requested extension series with the installed four-part build that must be checked.](/images/series/defender-for-cloud/episode-08-version-inspection.svg)

*Original editorial illustration. It represents the verification question, not an Azure portal screen or an observed machine.*

## Read the release as a change to scope

The update supports Azure Arc SQL Server instances with Arc proxy enabled, starting with Defender for SQL extension **2.0.3585.403**. Arc proxy is optional; the release does not make it a new requirement for every deployment.

The release page currently says that this build is available for manual update and that automatic rollout has not started. Treat that as the documented state checked on 17 December, and recheck it before carrying out the change. The announcement does not label this item as a new preview or a GA milestone.

There is a cost consequence worth discussing before touching an extension. Additional SQL instances may become protected under an enabled plan, adding billable resources. An update that broadens coverage is therefore a protection and spending decision as well as a software maintenance task.

Use the [current prerequisites](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-usage#prerequisites) to establish whether a machine belongs in the proposal. The documented scope includes SQL virtual machines and Azure Arc SQL Server instances. On-premises machines must be onboarded to Arc and registered as Arc SQL Server instances. Check the supported operating system and SQL version against that page rather than extending this example to Linux or every database service.

## Inventory before authorizing an update

Consider one hypothetical Orders Demo server that hosts SQL Server and uses Arc proxy. The first pass is read-only. Record its resource ID, environment, database owner, installed Defender extension build, plan state and current instance protection status. Keep “unknown” where the evidence is missing.

The prerequisite page includes a discovery script for Arc machines with a proxy, detected SQL Server and compatible reported extension settings. Its comments explicitly limit the result: it does not check Azure Policy, RBAC or network prerequisites. A discovered machine is a candidate for review, not proof that installation will succeed.

The relevant extension has publisher `Microsoft.Azure.AzureDefenderForSQL` and type `AdvancedThreatProtection.Windows`. The [manual update guide](https://learn.microsoft.com/en-us/azure/defender-for-cloud/update-defender-for-sql-extension) distinguishes it from the SQL IaaS extension and the Azure Connected Machine agent. Updating a similarly named component would not answer the same question.

Check the network design too. The prerequisites require outbound HTTPS on TCP 443 to the documented regional Arc data services endpoint. They describe the agent trying the configured proxy first, then direct communication if available, then Azure Monitor Agent if available. A configured proxy is not evidence that all traffic is restricted to that route.

## Make the authorization specific

A useful proposal for the application owner could contain these decisions:

| Decision | Evidence needed before proceeding |
| --- | --- |
| Which machine is in the pilot? | Exact resource ID and owner; no subscription-wide assumption |
| Which SQL instances should be protected? | Inventory reconciled with the database owner |
| Who can perform the update? | Relevant machine and extension permissions at the intended scope |
| What spending is acceptable? | Billing owner review of additional protected instances and the current plan |
| What stops the rollout? | Agreed failure conditions and a documented recovery or escalation route |

Enabling the plan at subscription scope requires the permissions documented in the prerequisites, including Subscription Owner for that deployment. Updating an existing extension is a different task. The update guide identifies Azure Connected Machine Resource Administrator for Arc extension upgrades and Virtual Machine Contributor for Azure VM extension management; use the least scope appropriate to the authorized work.

Review the chosen update procedure before approving it. Microsoft's CLI examples leave future automatic upgrades enabled. That setting is part of the change, not an incidental detail. No extension update or paid plan enablement is performed by this article.

## Verify the build, then verify protection

The distinction between requested and installed versions is easy to miss. For an Azure VM, requesting the `2.0` handler series does not prove that the installed runtime is **2.0.3585.403 or later**. Inspect the resulting runtime build using the documented instance-view information. Also check the version offered in the machine’s Azure region: the guide updates to the latest available there. For Arc, the guide identifies `properties.instanceView.typeHandlerVersion` in the REST representation, or its CLI equivalent.

Then check each intended SQL instance. The guide directs you to the relevant SQL resource's **Security → Defender for Cloud** page and a **Protected** protection status. Extension provisioning success is useful evidence, but it does not replace that instance-level check.

Allow for the difference between live resource evidence and summarized posture information. The [troubleshooting guide](https://learn.microsoft.com/en-us/azure/defender-for-cloud/troubleshoot-sql-machines-guide) says the subscription recommendation refreshes every 12 hours and can be insufficient to distinguish multiple SQL instances on one machine. An unchanged recommendation immediately after an update is not enough to conclude that the change failed.

If protection is unhealthy, investigate the documented reason rather than repeating an upgrade blindly. Disabling protection is a separate risk decision. Where exclusion is authorized, follow the [specific disablement guidance](https://learn.microsoft.com/en-us/azure/defender-for-cloud/disable-sql-on-machines); uninstalling an extension alone may allow it to return.

Close the runbook change with the observed build, instance status, network findings, billing follow-up, owner and review date. The exercise here is to prepare that record for one machine. Results remain blank until somebody is authorized to run the pilot and collect them.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
