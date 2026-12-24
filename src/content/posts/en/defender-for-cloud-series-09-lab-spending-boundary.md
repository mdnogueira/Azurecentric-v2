---
title: "Build a Defender for Cloud lab with a spending boundary"
description: "Define lab scope, spending ownership, portal and trial behaviour, permissions, evidence and cleanup before enabling paid Defender plans."
pubDate: 2026-12-30T11:00:00-05:00
language: en-CA
category: cloud-security
tags: ["defender-for-cloud", "azure", "cost-management", "governance"]
translationKey: defender-for-cloud-series-09-lab-spending-boundary
draft: false
---

*Episode 9 of the series Cloud Security – Microsoft Defender*

[View the series](/series/cloud-security-microsoft-defender)

Before enabling a paid security plan in a lab, decide which subscription can change, who will watch the spending and how the experiment ends. A resource group called “lab” is useful organization. It does not, by itself, contain a subscription-wide plan change.

![Microsoft Defender portal example showing an Azure-managed environment and the option to review its transition to Defender.](/images/series/defender-for-cloud/episode-09-plan-transfer-review.png)

*Source: [Microsoft Learn, manage cloud security plans](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-portal/manage-plans-defender-portal). Official preview screenshot, not my environment. Reviewing a transition is a separate decision from creating a lab.*

This episode designs a small Azure lab; it does not deploy one. The example uses a disposable subscription, one synthetic workload and an agreed experiment window. There is no production data, production credential or assumption that a trial makes every component free.

## Write the experiment before enabling the plan

Choose a question you can answer. “Explore everything in Defender” leaves scope and cost open. “Check which findings appear for one supported test workload, then document the protection state and cleanup” gives the operator a bounded task.

Record the subscription ID, region, resource group, workload type, intended Defender plan and evidence to collect. Select the least expensive supported workload that answers the question, using the [current pricing information](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) for the actual agreement and region. Include compute, disks, networking and any telemetry destinations in the estimate. This article establishes no fixed lab price.

A separate subscription is the proposed boundary because the experiment can include subscription-level security settings. Check inherited management-group policies, existing plan enablement and who has access before using it. A new subscription in the same tenant is not an independent identity-security boundary, and moving resources into a new resource group does not remove inherited controls.

| Record before the experiment | Why it matters |
| --- | --- |
| Exact subscription and intended workload | Prevent a broad enablement action being mistaken for a resource-group change |
| Existing plans, policies and relevant assignments | Distinguish the lab change from inherited configuration |
| Named spending contact and end time | Give an alert a person who can act |
| Evidence and cleanup inventory | Make completion more specific than closing the browser |

## Give the spending limit an operating procedure

An [Azure Cost Management budget](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) sends notifications; it does not stop consumption. Cost data typically arrives after 8–24 hours and budget evaluation runs every 24 hours. Treat it as delayed evidence, not a real-time spending cap.

Choose alert thresholds early enough to leave room for action. Define who checks usage during the experiment, who can stop the workload and when the lab must be reviewed even if no email arrives. Do not equate “no alert” with “no charge”. Any separately designed shutdown automation needs its own permissions, testing and failure handling; a budget alone does not provide it.

Keep the experiment small in both scope and time. If you cannot estimate the relevant meters or identify an operator who can end the exercise, resolve that before enablement. A spending target is a decision backed by a process, not a guarantee from the portal.

## Check the portal and trial before following a tutorial

The [Azure portal onboarding guide](https://learn.microsoft.com/en-us/azure/defender-for-cloud/connect-azure-subscription) distinguishes free foundational CSPM from paid plans. Its trial ends after 30 days or an applicable usage limit, whichever comes first. Defender for Storage malware scanning is charged from day one. The workload infrastructure also has its own costs.

The newer [Defender portal plan-management experience](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-portal/manage-plans-defender-portal) is **preview**, for Azure commercial environments. A transfer changes plan management and billing to Defender workload units (DWU); resource-level plan configurations are not preserved. Trial opt-in is explicit there: enabling without it starts billing immediately and removes trial availability for those environments. A transfer does not reset eligibility.

For this lab design, retain the environment's existing management route. Do not use global plan enablement or migrate a shared environment merely to match a screenshot. Record the route, effective scope, trial eligibility, expiry or usage condition and the settings you actually intend to change. Recheck the relevant guide at execution time.

## Separate observation from permission to change

Use the [Defender for Cloud permissions reference](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions) to map access to the exercise. Security Reader can inspect findings. Security Admin can manage security settings but does not, through that role alone, get permission to remediate the workload. Plan configuration, extension deployment and resource changes can require different permissions.

Begin with a read-only inventory. Have the authorized operator make the agreed change, then record the actual resource and protection evidence. A successful deployment status, a recommendation and an alert answer different questions. Do not write an expected result into the observed-result column before the experiment runs.

## Close the lab deliberately

Prepare cleanup before creating resources. List the workload, disks, addresses, identities or assignments created for the exercise, telemetry destinations and plan settings. Record which items are shared, retained for evidence or owned by another team. Stop and ask the responsible owner before deleting an uncertain dependency.

[Resource-group deletion](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group) is destructive. Locks and dependencies can prevent it, and the deleted group itself cannot be recovered. An authorized cleanup should verify the intended resources are gone, separately check retained or out-of-group items, and confirm the intended Defender configuration. Do not remove tenant-wide identities or shared logs as a shortcut.

Finally, review cost data after it has had time to arrive. Later billing visibility is not proof that a deleted resource is still running, and an empty resource group is not proof that every associated meter has stopped. Record the remaining items, final cost review owner and any follow-up date. No plan, resource or billing setting was changed for this article.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
