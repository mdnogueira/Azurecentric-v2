---
title: "Az 17.2.0 prerelease: check the automation before changing the runner"
slug: az-17-2-prerelease-automation-compatibility
description: "The January-tagged prerelease arrived on 30 December. Check deployment validation, NetApp Files SDK compatibility and shared module dependencies."
pubDate: 2026-12-30T14:55:57Z
language: en-CA
category: powershell
tags: ["powershell", "azure", "automation", "bicep", "azure-key-vault"]
translationKey: az-17-2-prerelease-automation-compatibility
draft: false
---

![Microsoft documentation example of what-if output showing proposed property changes.](/images/news/az-17-2-what-if-example.png)

*Microsoft Learn example of a deployment preview. This is existing documentation output, not a test of Az 17.2.0 or a screenshot from my environment. [Source: Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if).*

An automation upgrade deserves more attention when it changes how a deployment is validated or how a module loads beside another module. The [Az 17.2.0 GitHub prerelease](https://github.com/Azure/azure-powershell/releases/tag/v17.2.0-January2027), published on 30 December, gives Azure teams several concrete cases to put into their next compatibility check.

The tag says January 2027, but the publication date is 30 December 2026. GitHub marks it **prerelease**, and the release description is empty. The detail below comes from the [changelog committed at that exact tag](https://github.com/Azure/azure-powershell/blob/v17.2.0-January2027/ChangeLog.md). It does not establish that the package is already available through your preferred installer, or that every underlying Azure capability is generally available.

## Start with the scripts that make deployment decisions

Az.Resources 10.3.0 lists a fix for deployment cmdlets ignoring `-ValidationLevel`. It also changes Bicep CLI invocation to use the full executable path resolved from PATH. Both belong in a pipeline regression check: which validation level did the job request, and which Bicep executable did the runner select?

The [current what-if guidance](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if) distinguishes template-only validation, provider validation, and provider checks using read permissions through `ProviderNoRbac`. A preview run with fewer permissions does not establish that the deployment identity can perform the write. Keep that distinction in the review record.

For a representative existing template, compare the pinned runner with an isolated candidate runner. Record module versions, identity, scope, requested validation level and diagnostics. Inspect unexpected differences before accepting a new baseline. A clean command exit is only one part of that comparison; what-if can leave parts of a deployment unevaluated.

## Three compatibility checks worth prioritizing

| Area in the tagged changelog | What to check in your automation |
| --- | --- |
| **Az.NetAppFiles 2.1.0** updates its management SDK and removes deprecated subvolume operations, types and `EnableSubvolumes` properties from that SDK. Generated constructors also change. | Look for direct SDK model construction and property access, not just exported cmdlet names. The tag also changes `OpenLDAP` to `OpenLdap`. Validate serialized values and expected output shapes. |
| **Az.KeyVault 6.7.0 / Az.CosmosDB 1.23.0** align on `Azure.Security.KeyVault.Keys` 4.11.0. Key Vault requires Az.Accounts 5.5.5 or later. | Where both modules share a process, test them together with the matching dependency versions. A module importing alone does not demonstrate that the combined job works. |
| **Az.Monitor 8.1.1** fixes `Update-AzAutoscaleSetting` not applying changes to existing settings. | For a non-production regression case, verify the resulting setting after the update. Do not equate an accepted request with the intended final configuration. |

The NetApp Files entry is specifically about the management SDK. Earlier module releases already removed deprecated subvolume cmdlets; this is not a claim that all those cmdlets disappeared for the first time today. The changelog does not provide a drop-in replacement for every affected SDK call.

## Pay attention to warnings before they become failures

The Key Vault entry adds a warning when a secret cmdlet's `-Id` URI is not HTTPS or does not match the active Azure environment's Key Vault DNS suffix. Blocking is described as a **future** change. Audit how scripts construct those URIs, including private-cloud environment settings, rather than describing today's warning as an enforced block.

Several modules also list new or expanded Change Safety support. That line alone does not explain every command's interaction or non-interactive behaviour. Check the help and behaviour of the exact cmdlets your jobs use. There is no basis here for promising a universal confirmation prompt or recommending a blanket bypass.

## Decide when the candidate earns a place in a runner

Microsoft's [installation guidance](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell) recommends a supported PowerShell 7 or later. Keep the candidate environment separate from the runner that carries production jobs, and record a reproducible module set before comparing results. This article deliberately does not prescribe an installation command for a package whose distribution availability has not been verified.

The practical tradeoff is straightforward: test early where these fixes address a real dependency or deployment problem; retain the known runner while compatibility remains uncertain. Keep its previous image or package set available for rollback.

No Azure deployment or module compatibility test was performed for this article. The proposed checks are for your environment. The prerelease notes also provide no new price or regional-availability assurance for the services involved; confirm service prerequisites and charges before running tests that create or change Azure resources.

Cheers,

**Marcos Nogueira**  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
