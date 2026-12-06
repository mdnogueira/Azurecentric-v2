---
title: "AKS networking in November: separate cross-cluster connectivity from specialized NICs"
description: "The November AKS networking updates address several different constraints."
pubDate: "2026-11-10"
language: "en-CA"
updatedDate: "2026-12-06"
category: "networking"
tags: ["azure-kubernetes-service", "networking", "cilium", "hpc"]
translationKey: "aks-networking-november-fleet-multi-nic-rdma"
draft: false
---

![Microsoft architecture diagram of Fleet cross-cluster networking](/assets/images/news-catchup-20261206/aks-networking.en.svg)

Microsoft’s Fleet cross-cluster architecture example. The regional labels illustrate a topology, not disaster-recovery guarantees. [Source](https://techcommunity.microsoft.com/blog/azurenetworkingblog/what%E2%80%99s-new-in-aks-networking-connectivity-performance-and-observability/4571806)

Catch-up review. Original announcement: 2026-11-10. Prepared 6 December 2026; not breaking news.

The November AKS networking updates address several different constraints. Treating them as one upgrade would make it harder to judge what your application needs and which risk you are accepting.

The [10 November announcement](https://techcommunity.microsoft.com/blog/azurenetworkingblog/what%E2%80%99s-new-in-aks-networking-connectivity-performance-and-observability/4571806) distinguishes generally available Fleet cross-cluster networking, managed DRANET support and configurable observability dimensions from multi-NIC pods, which remain in public preview. 

## Cross-cluster reachability needs deliberate boundaries

[Fleet's current documentation](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-cross-cluster-networking) requires ACNS with Cilium and connected virtual networks. It also separates pod-subnet and overlay requirements; a network cannot mix the two. Check the Kubernetes version and addressing restrictions for the design you actually use.

For an illustrative application split across two clusters, begin with a single service dependency. Record which caller should reach it, which callers should be denied and what happens when the remote service disappears. The acceptance test should include both allowed and denied traffic. Connectivity without a working denial test is incomplete evidence.

Making a service reachable from another cluster does not replicate its data or establish application disaster recovery. Those need their own design and tests.

## Extra interfaces create extra paths to secure

[Multi-NIC pods](https://learn.microsoft.com/en-us/azure/aks/multiple-network-interfaces-for-pods-overview) add secondary interfaces through Dynamic Resource Allocation and the managed DRAnet driver. The feature is preview. Microsoft specifically warns that secondary NICs with public IPs bypass the Azure Load Balancer and SNAT, requiring appropriate network security and firewall rules.

That warning belongs in the design review, before anyone attaches an interface. Draw the primary and secondary paths, identify where policy is enforced on each, and confirm how the application chooses its route. Do not assume that controls on the primary interface automatically protect every other path.

For distributed GPU workloads, use the separate [managed DRANET guide](https://learn.microsoft.com/en-us/azure/aks/managed-support-for-dranet) to verify supported node images, VM families and configuration. Extra networking capability cannot compensate for unsupported hardware or a workload that is bottlenecked elsewhere.

## Collect the evidence you will actually use

The [container network logs documentation](https://learn.microsoft.com/en-us/azure/aks/container-network-observability-logs) supports an investigation plan built around relevant traffic. Start with a question such as which destination a failing workload is contacting. Decide which dimensions answer it and how long the records need to remain available.

Budget for the relevant ACNS capabilities, compute, data collection, retention and network transfer. More telemetry can improve investigation while also increasing cost and the amount of sensitive operational information retained.

Pick one constraint, establish a baseline and evaluate the matching capability in a bounded environment. Promotion should depend on connectivity, policy, failure behaviour and a cost comparison. That gives the platform team a reasoned adoption decision rather than a collection of enabled features.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
