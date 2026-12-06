---
title: "HorizonDB is generally available: choose the failure boundary you need to survive"
description: "A database can be generally available and still require several important decisions before it is suitable for your application."
pubDate: "2026-11-17T18:35:00+00:00"
language: "en-CA"
updatedDate: "2026-12-06"
category: "backup-dr"
tags: ["azure-horizondb", "high-availability", "disaster-recovery", "postgresql"]
translationKey: "horizondb-ga-high-availability-recovery-decisions"
draft: false
---

![Microsoft documentation screenshot: HorizonDB zone-redundant configuration](/assets/images/news-catchup-20261206/horizondb-ha.en.svg)

Microsoft documentation example. The captured UI retains a Preview label and illustrative costs; use the release status and current pricing guidance discussed below. [Source](https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-configure-high-availability)

Catch-up review. Original announcement: 2026-11-17. Prepared 6 December 2026; not breaking news.

A database can be generally available and still require several important decisions before it is suitable for your application. For Azure HorizonDB, begin with the failure you need to survive and the time you can afford to spend recovering.

Microsoft [announced HorizonDB general availability at Ignite on 17 November](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/). This catch-up looks at availability and recovery, rather than assuming that a product's release status establishes an application's resilience. Fabric HorizonDB and other preview capabilities should not be treated as the same availability commitment.

## Read the high-availability option literally

The [configuration guide](https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-configure-high-availability) distinguishes zone-redundant placement from Any zone. Zone redundant requires compute nodes in different availability zones and fails configuration if the necessary cross-zone capacity is unavailable. Any zone allows flexible placement and does not guarantee separation between zones.

That difference belongs in an architecture decision, not just in a portal screenshot. If surviving a zone outage is a requirement, record the selected option and verify the resulting placement. A primary and standby in one zone do not meet that same requirement.

An illustrative order-processing application also needs to reconnect after a database interruption. Test client retry behaviour, connection handling and transaction outcomes in a non-production environment. Database failover alone does not demonstrate that the application avoided duplicate business operations.

## Regional recovery needs another plan

The [reliability guidance](https://learn.microsoft.com/en-us/azure/reliability/reliability-horizondb) describes geo-redundant backup and recovery to a new cluster for regional failure scenarios. Restoration is a different mechanism from an in-region standby.

Write down the recovery objective, who initiates restoration and how the application finds the replacement service. Include access controls and connectivity in the exercise. A restored database that the application cannot reach is an incomplete recovery.

Keep the exercise grounded in what was observed: restore duration, available data and the steps needed to resume service. No recovery test was executed for this article, and it makes no guaranteed RTO or RPO claim.

## Check the constraints before migration

The [current overview](https://learn.microsoft.com/en-us/azure/horizondb/overview/overview) lists service limitations, including no in-place PostgreSQL major-version upgrade and restrictions around combining customer-managed keys with geo-redundant backup. Verify these against your requirements before selecting the service. Available regions and deployment capacity also need a current check.

Budget for provisioned compute, database storage and backup storage. Include the additional topology needed for availability, as well as a realistic recovery exercise. Compare the total configuration with the existing service rather than comparing only a primary node.

The proposed adoption test is concrete: the chosen configuration meets the application's failure and recovery requirements at an acceptable cost. General availability gives us a service to assess; the application's acceptance evidence supplies the reason to use it.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
