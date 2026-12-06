---
title: "Enable Defender for App Service: agree the scope, cost and response"
description: "Prepare a controlled Defender for App Service change: verify subscription scope, permissions, compute billing, saved settings and investigation ownership."
pubDate: "2026-12-07T11:00:00-05:00"
language: "en-CA"
category: "cloud-security"
tags: ["defender-for-cloud", "azure-app-service", "cloud-security", "governance"]
translationKey: "defender-for-cloud-series-05-app-service-protection-scope"
draft: false
---

*Episode 5 of the series Cloud Security – Microsoft Defender*

[View the series](/series/cloud-security-microsoft-defender)

Enabling Defender for App Service should end with an agreed protection scope, an understood bill and someone ready to investigate an alert. The switch is only one part of that handover. Before changing it, decide which subscription you intend to cover and what evidence you will keep afterwards.

This episode works through that decision using Microsoft's documented portal procedure. It is a walkthrough to prepare an authorized change, not a report of a deployment performed here. The proposed approach is to treat enablement, configuration verification and investigation readiness as separate acceptance checks.

![A subscription contains two App Service plans with illustrative compute instances. Defender enablement, compute billing and diagnostic evidence are separate decisions.](/images/series/defender-for-cloud/episode-05-app-service-scope.svg)

*Illustrative scope map. The instance counts explain the billing unit; they are not an inventory or a cost quotation.*

## Establish what the change covers

Microsoft's [enablement tutorial](https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-app-service-plan) requires an Azure subscription with Defender for Cloud enabled and an App Service plan, on any App Service tier. Its procedure enables the Defender plan at the selected subscription. Choosing a web app elsewhere in the portal does not narrow that subscription-level change to the app you happened to be reviewing.

Start the change record with the subscription ID and name, the relevant App Service plans, application owners and the person accepting the cost. If the proposed pilot subscription also hosts unrelated applications, include their owners in the review. A pilot is only bounded when its actual scope is bounded.

Keep the product names straight. An **App Service plan** provides hosting compute. **Defender for App Service** is the security protection plan. Turning on the latter does not mean you have changed the hosting tier of the former.

The [Defender support matrix](https://learn.microsoft.com/en-us/azure/defender-for-cloud/support-matrix-defender-for-cloud) lists recommendations, security alerts and vulnerability assessment separately; App Service alerts do not amount to a general-purpose application vulnerability scanner. Azure Functions has a separate row. Check the actual service and cloud rather than assuming that every PaaS workload inherits identical protection. The matrix's China-cloud retirement notice also prevents treating an old availability cell as a current onboarding promise.

## Agree permissions and costs first

The [permissions table](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions) allows Security Admin and subscription-level Contributor or Owner to enable or disable Defender plans; Reader and Security Reader cannot do so. The same guidance warns that enabling all capabilities of a plan can require Owner. Distinguish the permission to change the plan from permissions needed for associated configuration, and use the least privileged role that performs the intended work.

For this change, ask the operator to confirm the assigned scope before opening the toggle. An application owner who can edit one resource group should not be assumed to have subscription-level plan authority. Equally, a reviewer does not need write access merely to inspect the acceptance record.

The tutorial states that billing is based on total compute instances across App Service plan tiers. Counting web apps is therefore an unreliable substitute for estimating the charge. The diagram's two-plus-one instances are simply an illustration of the unit to inventory, not three measured resources in an existing subscription.

Use the [current Defender pricing page](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) and your organization's applicable offer to obtain the rate and charging model. The public page also presents Defender Workload Unit and plan-based options. Record the chosen commercial basis, currency, expected instance usage and any scaling assumptions. No fixed price is quoted here, and a trial should not become an unexplained ongoing charge.

## Enable the selected plan deliberately

Once the subscription scope, permissions and cost decision are authorized, follow the tutorial's portal sequence:

1. Sign in to the Azure portal and open **Microsoft Defender for Cloud**.
2. Select **Environment settings**.
3. Select the intended subscription, checking its ID as well as its display name.
4. Open **Defender plans** and turn **App Service** to **On**.
5. Select **Save**.

Review the other plan settings before saving so the recorded change describes what you actually intend to alter. Capture the selected subscription and resulting App Service setting in the change record. Use an approved evidence location and exclude secrets or unrelated tenant information from screenshots.

Reopen the subscription's settings afterwards and read back the saved state. If your operating process uses an API, the documented [Pricings Get operation](https://learn.microsoft.com/en-us/rest/api/defenderforcloud/pricings/get?view=rest-defenderforcloud-2024-01-01) provides a read-only way to inspect a selected plan configuration. Its `pricingTier` field distinguishes Free and Standard. A configuration response establishes the reported plan state at that scope; it does not demonstrate that a particular attack was detected. No API call or portal change was executed for this article.

## Prepare the investigation evidence separately

The [App Service protection overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-app-service-introduction) describes native integration with App Service and monitoring of platform and application-related signals. It also recommends diagnostic settings for investigating alerts and warns that missing logs can limit the investigation. Do not equate the native integration with a complete incident evidence package.

The [App Service diagnostic logging guide](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs) distinguishes log types and their platform support. Choose the categories and destination appropriate to the app's operating system and investigation needs. Diagnostic logging can add storage or destination-related charges; review retention and access alongside volume. Avoid enabling verbose logging indefinitely without an owner.

A useful acceptance record would separate these questions:

| Decision | Evidence to retain | Suggested owner |
| --- | --- | --- |
| Did we change the intended scope? | Subscription ID, approved plan change and saved state | Platform owner |
| Is the commercial basis understood? | Applicable rate/model, instance assumptions and review date | Cost owner |
| Can an analyst investigate an alert? | Relevant log categories, destination, retention and access | Application and security owners |
| Will someone act on it? | Alert triage route, escalation contact and response procedure | Security operations |

This is a proposed record, not evidence that these checks have passed in a tenant. A quiet alert list is not an acceptance test for detection coverage. Agree any later validation exercise separately and use an authorized test procedure.

## Close the change with an operational handover

Before declaring the work complete, have the application owner and security team review one concrete investigation question: if an alert names this app tomorrow, who can retrieve the relevant evidence and decide the next action? Record unanswered questions as work to finish, rather than treating the saved switch as their answer.

If the change must be reversed, follow the approved change process, review the protection gap and confirm the resulting configuration. Disabling protection and deleting diagnostic data are different decisions; do not remove evidence needed for an investigation merely to tidy up the rollout.

The practical outcome is a subscription whose Defender setting, cost assumptions and response ownership can each be explained. That is a more useful handover than a screenshot of **On** on its own.

Cheers,

**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
