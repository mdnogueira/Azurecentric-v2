---
title: "Azure Monitor health models: make the dependency graph explain business impact"
description: "An infrastructure dashboard can be green while a customer journey is broken."
pubDate: "2026-11-17T18:35:00+00:00"
language: "en-CA"
updatedDate: "2026-12-06"
category: "operations"
tags: ["azure-monitor", "observability", "reliability", "bicep"]
translationKey: "azure-monitor-health-models-business-impact"
draft: false
---

![Microsoft documentation example of an Azure Monitor health graph](/assets/images/news-catchup-20261206/monitor-health.en.svg)

Microsoft documentation example. The older screenshot still shows a Preview badge; the November GA announcement is linked below. [Source](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/overview)

Catch-up review. Original announcement: 2026-11-17. Prepared 6 December 2026; not breaking news.

An infrastructure dashboard can be green while a customer journey is broken. Health models are useful when they help explain that gap, connecting the components you monitor with the service people are trying to use.

Microsoft's [Azure Ignite announcement](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/) on 17 November announced general availability of Azure Monitor health models. This catch-up focuses on how to evaluate that capability. The [current overview](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/overview) describes entities, monitoring signals and dependency relationships that roll up into workload health.

## Begin with a journey, not the whole subscription

Choose one outcome that matters, such as an illustrative order submission. Identify the API, queue and database dependencies involved. Then ask what evidence establishes that each dependency can do its part.

A resource being available does not necessarily mean its application function is healthy. Equally, a brief noisy metric should not automatically declare the whole business service unavailable. The model needs explicit meaning for healthy, unhealthy and uncertain conditions.

Write that meaning down with the service owner before adding more resources. It is easier to review a small graph with clear decisions than a large graph whose colours no one can explain.

## Review what discovery actually creates

The [FAQ](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/health-models-faq) explains that discovery is deterministic and that overlapping rules can create duplicate entities. Automatic population therefore needs a review step.

For the initial model, compare the discovered entities and relationships with the application's actual dependencies. Check for missing external components, duplicate representations and links that imply a dependency where none exists. Keep logical business nodes separate from assumptions about physical resource health.

A useful validation exercise asks what the graph would show if the queue stopped draining while the API still answered requests. If the service remains green indefinitely, either the signals or their interpretation need work. This is a proposed exercise, not a fault injection performed for this article.

## Make the model an operated asset

The [Well-Architected guidance](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/azure-monitor-health-models) supports treating health modelling as part of the workload's architecture and operational design. Give each model an owner, a review process and a reason for each alert.

Where the model is maintained as code, review changes to signals and relationships alongside application changes. A deployment that introduces a new dependency should prompt a health-model review; otherwise the graph gradually describes an earlier version of the service.

The FAQ documents billing for configured metric and log signals, with different treatment for Resource Health and disabled signals. Check the current pricing for the intended configuration, including the underlying telemetry collection. Do not assume that a richer graph has no operational cost.

Success is a responder who can identify the affected journey, understand the evidence and choose an appropriate action. Measure that usefulness during an exercise before expanding the model across the estate.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
