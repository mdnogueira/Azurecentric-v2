---
title: "Bring Azure, AWS and GCP posture into one working review"
description: "Define cloud scopes, connector trust, supported capabilities, costs and accountable owners before combining Defender for Cloud findings."
pubDate: "2026-12-09T11:00:00-05:00"
language: "en-CA"
category: "cloud-security"
tags: ["defender-for-cloud", "cloud-security", "cspm", "governance"]
translationKey: "defender-for-cloud-series-06-multicloud-scope-ownership"
draft: false
---

*Episode 6 of the series Cloud Security – Microsoft Defender*

[View the series](/series/cloud-security-microsoft-defender)

A shared posture review needs a shared account of what is being reviewed. Before comparing Azure, AWS and Google Cloud findings, agree which subscriptions, accounts and projects belong in the review, which capabilities are enabled, and who can act on the findings. A connected environment is the beginning of that conversation.

This article proposes a scope and ownership review for **Orders Demo**, a hypothetical application spanning three clouds. The example records and suggested exercise are illustrative. No connector, role, paid plan or workload was configured for this article.

![Three separate cloud scopes feed one review. Each retains its own owner, enabled plans, support checks and unknowns.](/images/series/defender-for-cloud/episode-06-multicloud-review.svg)

## Give the review a boundary

Start with identifiers that another practitioner can verify. “Production AWS” is a useful nickname, but it does not identify an account. “All Google Cloud projects” also needs a dated inventory and a record of exclusions. Keep display names alongside the authoritative identifiers in your internal register; do not put real account details in a public article.

For Orders Demo, the proposed register looks like this:

| Review scope | Accountable platform team | Evidence to bring | Unresolved boundary |
| --- | --- | --- | --- |
| Named Azure subscription | Azure platform | Effective plan settings and resource inventory | Separate legacy subscription not reviewed |
| Named AWS account | AWS platform | Connector scope, health and selected plans | Other organization accounts not assumed included |
| Named GCP project | Google Cloud platform | Project scope, health and selected plans | Excluded project needs a separate owner |

These are example review requirements, not observed results. Add the application owner to every row. The platform team can explain connector settings; the application owner can explain whether an exposed service matters to the business. The security team should help prioritize and challenge the evidence without becoming the default owner of every repair.

Record the inventory time, review time and next review date separately. If an account is excluded deliberately, record the reason and the person accepting that decision. If nobody can explain its status, call it unknown. An unknown environment should not disappear from the report because it has no recommendations to display.

## Check trust before discussing coverage

The documented Azure portal entry point is **Defender for Cloud > Environment settings > Add environment**. The [AWS onboarding guide](https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-aws) describes single-account and management-account onboarding, federated trust with short-lived credentials, and plan-specific prerequisites. Azure Contributor is a baseline prerequisite; optional capabilities and provisioning can require additional permissions. Review the selected scope and generated access configuration with the AWS owner before deployment.

For Google Cloud, the [GCP onboarding guide](https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-gcp) describes workload identity federation and service account impersonation. The generated setup depends on selected scope and plans. Review the project or organization boundary, exclusions, required APIs and permissions before running its script. Successful connector creation does not establish that every intended workload has effective protection.

For an existing connector, inspect **Connectivity status** in Environment settings and investigate its details. Make the evidence question precise: can the connector reach the intended scope with the required access? Then ask a different question: what does each enabled capability actually cover? Keep permissions review and workload coverage review as separate entries, even if the same person attends both.

A healthy connection is useful evidence of connectivity. It does not settle whether a missing resource is excluded, unsupported, not yet assessed, or absent from the expected inventory. Compare against an independently maintained scope list before accepting the dashboard as the entire estate.

## Choose capabilities for each workload

Microsoft distinguishes free **Foundational CSPM** from paid **Defender CSPM**, which adds capabilities such as attack path analysis and risk prioritization. The [CSPM overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management) describes coverage across Azure, AWS and GCP, with billing applying to specified resource types. Workload protection plans need their own evaluation; a posture plan is not a blanket purchase of every protection feature.

Use the [support matrices](https://learn.microsoft.com/en-us/azure/defender-for-cloud/support-matrix-defender-for-cloud) and the detailed documentation for the selected workload. Verify the feature, cloud, region and portal experience rather than assigning one GA or preview label to the whole service. The matrix records the 1 October 2026 retirement in Azure operated by 21Vianet. An older support-table entry should not override that retirement notice.

The practical trade-off is between review breadth and the ability to maintain reliable evidence. A narrow, explicitly owned pilot can be more useful than a broad connection that nobody can explain. Expand when the team can account for the scope, permissions, effective settings and operational handoff. Do not equate that staged approach with a claim that the remaining estate is protected.

Check the [current pricing page](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) against selected plans, billing units and expected resource counts. Avoid a flat estimate per cloud account. Include any relevant provider-side logging, storage or export costs in the commercial review, and obtain approval before enabling chargeable capabilities. This article provides no price quotation or savings claim.

## Turn a finding into owned work

A combined meeting should produce decisions, not simply a combined screenshot. For each selected finding, record the resource and cloud, relevant capability, assessment time, business consequence, remediation owner, and evidence needed to close it. Include a target review date and any dependency on another team.

For Orders Demo, imagine a finding concerning an application resource in the AWS account. The proposed next step is to confirm the exact resource and recommendation with its owner, establish its exposure and business role, and agree the change and verification method. This is a discussion example, not a finding generated by Defender or a claim that a particular recommendation exists for every service.

Keep technical remediation and risk acceptance distinct. If a team cannot make a change immediately, name the person authorized to accept the temporary exposure and record when that decision expires. Closing a meeting action is not the same as proving a control works. Ask for the agreed evidence at the next review.

## Suggested exercise: reconcile one scope per cloud

This exercise has not been executed. Use an authorized read-only review of existing settings, or a tabletop exercise if access is unavailable.

1. List one intended subscription, account and project, their application owners, and known exclusions.
2. Compare that list with existing connector and plan settings. Record unavailable evidence explicitly.
3. Check one relevant capability per workload against current support and prerequisite documentation.
4. Review the cost basis and the team responsible for connector or permission changes.
5. Choose one supported finding or a clearly labelled hypothetical case. Assign an owner and define the evidence for the next review.

Finish with a scope register that explains included, excluded and unknown environments. That gives the next meeting a useful starting point: what changed, who owns it, and what evidence would justify a different decision?

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
