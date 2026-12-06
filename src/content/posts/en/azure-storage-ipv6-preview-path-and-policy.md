---
title: "Azure Storage IPv6 preview: validate the whole route, not just the DNS record"
description: "An IPv6 endpoint is one part of an IPv6 application path."
pubDate: "2026-11-30"
language: "en-CA"
updatedDate: "2026-12-06"
category: "networking"
tags: ["azure-storage", "ipv6", "networking", "preview"]
translationKey: "azure-storage-ipv6-preview-path-and-policy"
draft: false
---

![Microsoft Azure Storage IPv6 public preview announcement artwork](/assets/images/news-catchup-20261206/storage-ipv6.en.svg)

Official announcement artwork from Microsoft. [Source](https://techcommunity.microsoft.com/blog/AzureStorageBlog/public-preview-connect-natively-over-ipv6-for-azure-storage/4576695)

Catch-up review. Original announcement: 2026-11-30. Prepared 6 December 2026; not breaking news.

An IPv6 endpoint is one part of an IPv6 application path. The client, name resolution, route, security controls and authentication all have to agree before the change is useful.

Microsoft's [30 November announcement](https://techcommunity.microsoft.com/blog/AzureStorageBlog/public-preview-connect-natively-over-ipv6-for-azure-storage/4576695) puts native Azure Storage IPv6 connectivity into public preview for REST and SDK access across public Azure regions. Existing IPv4 endpoints remain available. This catch-up is about planning an incremental evaluation, rather than changing every application endpoint at once.

## Start with one real access path

Choose an application whose network path you understand. Record the current endpoint, authentication method, expected operations and the controls that restrict access. Keep the initial test on non-sensitive data.

The announcement describes separate IPv6 endpoint hostnames and preview registration before enabling them on an account. Follow the [current onboarding guide](https://learn.microsoft.com/en-us/azure/storage/common/storage-ipv6-endpoints) for the exact account and service. It limits the preview to GPv2 accounts, excludes Azure Files SMB/NFS and Blob NFS/SFTP, and notes that service endpoints do not support IPv6. A virtual-network rule can therefore prevent access to the IPv6 public endpoint. Do not remove an existing network control simply to make the trial pass; review the alternative design first. Scope the test to the documented REST or SDK route: the presence of Azure Files in a service list should not be read as a blanket promise about every file protocol and client.

A successful lookup proves only that a name resolves. It does not show that the application uses the expected address family or that intermediate controls permit the intended connection.

## Prove the policy in both directions

For an illustrative uploader, test a permitted read or write and a deliberately unauthorized request against the same test account. Confirm that the valid operation succeeds and the invalid one is refused for the expected reason. Capture the endpoint, client configuration and relevant diagnostic evidence without retaining credentials or sensitive payloads.

Also test the failure path. What does the application do when the IPv6 route is unavailable? A fallback that works in one library may not behave identically in another. Observe it rather than assuming it.

Keep endpoint changes separate from changes to authorization. When several things change together, an unexpected success can be harder to explain than an obvious failure.

## Keep public and private access as separate designs

A public IPv6 endpoint is not a private endpoint. If the requirement is private connectivity, use the separate Private Link preview guidance linked from the announcement and verify its supported configuration. Do not substitute public reachability merely because it makes the first test easier.

The announcement says there is no charge to enable IPv6 support, with standard storage transaction pricing still applicable. That does not make the entire evaluation cost-free: data operations and the network design still need a budget.

Use a staged rollout with an owner and a return path to the established endpoint. The useful acceptance record shows the application completed its operation, used the intended route and remained subject to the intended access controls. A green DNS check alone is too small a result to authorize a wider change.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
