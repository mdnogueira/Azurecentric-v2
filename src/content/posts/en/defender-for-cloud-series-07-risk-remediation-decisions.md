---
title: "Prioritize the risks your application team can actually address"
description: "Turn Defender for Cloud risk context into an owned remediation decision, with plan checks, permissions and evidence of the result."
pubDate: "2026-12-24T16:20:30+00:00"
language: "en-CA"
category: "cloud-security"
tags: ["defender-for-cloud", "cloud-security", "cspm", "governance"]
translationKey: "defender-for-cloud-series-07-risk-remediation-decisions"
draft: false
---

*Episode 7 of the series Cloud Security – Microsoft Defender*

[View the series](/series/cloud-security-microsoft-defender)

A recommendation becomes useful when somebody can explain the exposure, choose a change and verify the result. Sorting a list is only the first step. For an application team, the useful question is: **which change would interrupt a credible route to something the business needs to protect?**

This episode proposes a small, owned remediation review. Orders Demo is a hypothetical application used to explain the decisions. The records below are examples, not findings from a customer or a tested deployment.

![Official Microsoft example of recommendations grouped by resource, with risk and ownership information.](/images/series/defender-for-cloud/episode-07-recommendations-by-resource.png)

*Source: [Microsoft Learn, review security recommendations](https://learn.microsoft.com/en-us/azure/defender-for-cloud/review-security-recommendations). This is Microsoft's example screen, not my environment. Labels and available views depend on your portal experience.*

## Read the risk before choosing the work

A recommendation's severity describes the issue. Contextual risk adds information about the affected asset and its environment. Those are related judgements, but they are not interchangeable. Microsoft's [security recommendations guidance](https://learn.microsoft.com/en-us/azure/defender-for-cloud/security-recommendations) identifies internet exposure, sensitive data, lateral movement and attack paths as relevant risk factors.

Start with one affected resource. Check the recommendation, the reason it applies, and the supporting context. A finding attached to a retired test resource needs a different discussion from one attached to the identity used by a production service. Verify that distinction with the owner; a resource name containing “test” proves very little.

Risk prioritization requires **Defender CSPM**. Foundational CSPM includes recommendations, but it does not provide the paid plan's risk-prioritization capabilities. Blurred risk columns should prompt a [plan and scope check](https://learn.microsoft.com/en-us/azure/defender-for-cloud/risk-prioritization), not a conclusion that the environment has no risk.

## Review a resource together

In the Azure portal, open **Microsoft Defender for Cloud > Recommendations**. Select the relevant environment and workload, then inspect an affected resource and its findings. Grouping by resource can help an application owner consider related work together. Use the linked portal guidance for the interface you actually have.

Record the finding's maturity too. Microsoft documents a transition in which individual recommendations marked Preview can appear alongside older grouped recommendations. Their score treatment can differ. Do not count parent and child entries as separate security improvements or assume every new row changes Secure Score.

For Orders Demo, imagine an internet-facing VM, its service identity and a storage account holding order exports. The proposed review might produce this working note:

| Question | Evidence to request | Decision owner |
| --- | --- | --- |
| Does the VM need this public entry point? | Intended client route and current exposure evidence | Application and network owners |
| What can the service identity access? | Effective permissions and the application's actual requirements | Identity and application owners |
| What would loss of the exports mean? | Data classification, business use and recovery requirement | Data owner |

These questions do not establish an attack path. They tell the team which assumptions need checking before it chooses a change.

## Use attack paths to explain a dependency

[Attack path analysis](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path) connects potential entry points, movement and critical targets using the cloud security graph. Where an applicable path is available, inspect its nodes and recommendations. Ask which relationship the proposed change would remove.

For example, reducing a service identity's permissions may be preferable to changing the public entry point if legitimate clients still require that route. Equally, a network change may be the right first action when the entry point is unnecessary. These are proposed alternatives for the hypothetical service, not a claim that either is safe without application validation.

The [attack-path procedure](https://learn.microsoft.com/en-us/azure/defender-for-cloud/how-to-manage-attack-path) is the place to check current prerequisites and supported actions. Availability depends on plans and the data collected for the resources involved. An empty view is not proof that every dependency was assessed.

## Make the handoff specific

A useful remediation item contains the resource, concern, proposed change, accountable owner, acceptance evidence and a rollback consideration. Add the date and source of the observation. “Fix the high risks” leaves nearly all of that undecided.

Keep permissions separate from responsibility. [Security Reader is read-only](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions); seeing a recommendation does not grant permission to apply its fix. The resource team needs the appropriate permissions and its normal change process. A security review does not justify granting broad subscription access to everyone attending.

Before enabling a paid capability for the exercise, check the [current pricing options](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) against your agreement and intended scope. Do not treat a trial as continuing free coverage. This article makes no price estimate and enables no plan.

## Close the decision with evidence

For a suggested read-only session, choose one application and up to three related findings. Ask the owners to agree one first action and write down what would demonstrate that it worked. This exercise has not been executed for the article.

After an approved change, check the actual configuration and application behaviour, then revisit the recommendation after the relevant assessment has refreshed. Keep the timestamps so that an old observation is not mistaken for a failed change. If a concern is accepted temporarily, record who accepted it, why, and when it must be reconsidered.

The output is a short decision the next practitioner can follow: the exposure being addressed, the person who can act, and the evidence required to close it. A smaller backlog with that information is easier to operate than a longer list of unexplained priorities.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
