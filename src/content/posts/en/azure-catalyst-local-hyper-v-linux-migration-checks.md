---
title: "Azure Catalyst and Azure Local: keep the migration checks behind the new name"
description: "A new migration experience can make an estate easier to navigate."
pubDate: "2026-11-17T18:35:00+00:00"
language: "en-CA"
updatedDate: "2026-12-06"
category: "hybrid-migration"
tags: ["azure-local", "azure-migrate", "hyper-v", "linux", "migration"]
translationKey: "azure-catalyst-local-hyper-v-linux-migration-checks"
draft: false
---

![Microsoft documentation: Azure Local replication target settings](/assets/images/news-catchup-20261206/catalyst-local.en.svg)

Microsoft documentation example; the captured portal still uses the Azure Migrate name. [Source](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-whats-new?view=azloc-2611)

Catch-up review. Original announcement: 2026-11-17. Prepared 6 December 2026; not breaking news.

A new migration experience can make an estate easier to navigate. It cannot establish that a Linux guest will boot correctly after migration or that an application can tolerate the cutover.

The [Azure Catalyst announcement](https://azure.microsoft.com/en-us/blog/introducing-azure-catalyst-agentic-modernization-and-new-ai-infrastructure-innovations/) on 17 November brings migration and modernization into a broader experience. The [November Azure Local release notes](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-whats-new?view=azloc-2611) explain the change from Azure Migrate and the unified discovery and replication workflow. Existing projects and appliances continue to work; some tools and documentation still use the old name.

This catch-up focuses on the operational checks behind that transition.

## Verify the route before starting replication

The [Hyper-V migration requirements](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-hyperv-requirements?view=azloc-2611) and [migration FAQ](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-faq?view=azloc-2611) still describe migration from Hyper-V to Azure Local as preview. General availability of the broader Catalyst offering does not make every migration route generally available.

Check the current matrix for the source host, guest operating system, disk layout, appliances and target version. Use the requirements for your exact migration route, rather than a successful VMware example or an older screenshot. Confirm the Azure roles assigned to the people who discover, configure and execute the migration.

The November notes include Azure Government migration preview and changes to the portal flow. Government geography, metadata placement and tenant requirements deserve their own review; they should not be inferred from a public-cloud walkthrough.

## A replicated Linux disk is not a boot test

The [known-issues guide](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migration-known-issues?view=azloc-2611) documents Linux startup failures where the initramfs lacks required Hyper-V modules. That is a useful reminder to verify the guest's boot path before accepting a replication job as successful.

For an illustrative Linux application VM, the acceptance record should identify the distribution and kernel, required drivers, network configuration and application startup dependencies. Test that the migrated copy boots and reaches its dependencies in an isolated validation network. A login prompt alone does not demonstrate that the application is ready.

Any initramfs repair is a change to the guest. Keep a recoverable copy, follow the distribution's supported procedure and arrange an appropriate maintenance window. No guest repair or migration was executed for this article.

## Define the cutover and the way back

Before the final move, agree who stops writes, who confirms data currency and who authorizes traffic to the new instance. Include DNS or address changes, credentials, monitoring, backup and the handling of the original VM. Two writable copies of the same application can create a larger recovery problem than the migration itself.

Budget for target infrastructure, replicated storage, connectivity and the staff time needed for validation. A modernization assessment is not a complete migration cost estimate.

Use Catalyst to organize the work. Accept each workload only when its boot, connectivity, application and recovery evidence is complete. That keeps the migration decision tied to the service you need to run, even while the portal and product names evolve.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
