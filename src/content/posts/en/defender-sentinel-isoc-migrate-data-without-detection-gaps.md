---
title: "Defender and Sentinel ISOC: reduce duplicate ingestion without losing detections"
description: "A lower ingestion bill is a poor result if a detection quietly loses its data."
pubDate: "2026-11-17"
language: "en-CA"
updatedDate: "2026-12-06"
category: "siem-xdr"
tags: ["microsoft-defender-xdr", "microsoft-sentinel", "security-operations", "preview"]
translationKey: "defender-sentinel-isoc-migrate-data-without-detection-gaps"
draft: false
---

![Microsoft Ignite announcement: Integrated SOC in the Defender portal](/assets/images/news-catchup-20261206/isoc.en.svg)

Microsoft’s demonstration screenshot from the Ignite announcement; these are not Marcos’s tenant or results. [Source](https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/ignite-2026-whats-new-in-microsoft-defender--sentinel/4569975)

Catch-up review. Original announcement: 2026-11-17. Prepared 6 December 2026; not breaking news.

A lower ingestion bill is a poor result if a detection quietly loses its data. The November Defender and Sentinel changes make a content-dependency review more important, not less.

Microsoft's [17 November ISOC announcement](https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/ignite-2026-whats-new-in-microsoft-defender--sentinel/4569975) describes generally available core capabilities alongside an expanded preview. For an existing Sentinel deployment, the migration deserves its own review. It does not treat the whole announcement as a single generally available feature set.

## Confirm what your tenant is entitled to use

The [ISOC overview](https://learn.microsoft.com/en-us/defender-xdr/unified-security-operations-overview) lists eligible Defender Suite, Microsoft 365 E5 and E7 customers, plus workspace and Azure-subscription requirements for relevant capabilities. Existing Sentinel customers are not automatically moved.

There is an important documentation discrepancy to resolve before budgeting: the announcement describes 90 days of built-in Defender data retention in preview, while the overview currently refers to 30 days during this phase. Do not select either figure as a universal entitlement. Confirm the current offer and effective retention for your tenant, and retain that evidence with the design.

The [transition guide](https://learn.microsoft.com/en-us/azure/sentinel/transition-existing-sentinel-deployment) also identifies preview boundaries. An eligible licence is not proof that every capability, workspace arrangement or migration tool is supported for your configuration.

## Inventory content by its data dependency

Before changing ingestion, list analytics rules, hunting queries, workbooks, automations, access controls and transformations that use each affected table. Include content maintained outside the team making the change.

The [SOC optimization migration guidance](https://learn.microsoft.com/en-us/azure/sentinel/transition-soc-optimization-recommendations) calls for table-by-table validation and warns against stopping ingestion before dependent content is updated. Its workspace action can affect multiple supported Defender tables together, with documented retention exceptions.

For an illustrative detection that joins endpoint activity with identity context, compare the proposed replacement's entities, timing and downstream actions. Similar query text is not enough. An automation may depend on an alert field or identifier that changes during migration.

## Compare outcomes while the old path still works

Plan a controlled validation period. Compare the old and proposed detections against representative events, account for duplicate alerts and confirm how analysts distinguish validation output from incidents requiring action.

Acceptance should cover missing results as well as extra ones. A quieter queue may reflect reduced duplication, a different schedule or a blind spot. Investigate the cause before calling it an improvement.

Record the original ingestion settings and the conditions for reversing the change. Keep retained historical data and future collection decisions distinct; stopping one data path does not answer every retention requirement.

Costs can include licences, additional ingestion, retention and automation. Use the tenant's actual configuration and current billing guidance rather than multiplying a headline retention allowance into a savings claim.

No ingestion was disabled for this article. The proposed next step is a dependency inventory and a bounded validation plan. Reduce duplicate collection only after the people responsible for detections can show that their coverage and response workflows still work.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
