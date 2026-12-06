---
title: "Blob Turbo preview: measure the working set before buying more performance"
description: "Faster storage is useful when storage is delaying useful work."
pubDate: "2026-11-17"
language: "en-CA"
updatedDate: "2026-12-06"
category: "storage"
tags: ["azure-blob-storage", "storage", "hpc", "preview"]
translationKey: "blob-turbo-preview-measure-working-set"
draft: false
---

![Microsoft illustration of Turbo alongside other Blob Storage tiers](/assets/images/news-catchup-20261206/blob-turbo.en.svg)

Microsoft’s tiering illustration from the November announcement; it is not an application performance result. [Source](https://techcommunity.microsoft.com/blog/azurestorageblog/blob-storage-turbo-tier-high-performance-with-object-storage-scale-and-economics/4573491)

Catch-up review. Original announcement: 2026-11-17. Prepared 6 December 2026; not breaking news.

Faster storage is useful when storage is delaying useful work. That sounds obvious, but it is easy to lose sight of when a new tier arrives with impressive throughput figures.

Microsoft's November [Blob Turbo announcement](https://techcommunity.microsoft.com/blog/azurestorageblog/blob-storage-turbo-tier-high-performance-with-object-storage-scale-and-economics/4573491) introduces a preview that puts SSD-backed performance alongside other tiers in an eligible storage account. This is a catch-up article. The page shows 17 November in its header and 14 November in its publication footer; neither should be turned into an invented release hour.

## Identify the part of the dataset that matters

The proposed attraction is a smaller high-performance working set, rather than paying to place every object on the fastest storage. The [access-tier documentation](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) confirms Turbo is preview and directs eligible customers to additional onboarding guidance.

Before requesting access, distinguish three quantities: the total dataset, the data a job actually reads, and the subset it repeatedly needs within a tight time window. They may be very different.

Consider an illustrative training pipeline that retains months of input but repeatedly reads a recent partition. Measure that partition's access pattern, object sizes and concurrency. Then check whether startup time, transfer time or processing time is responsible for the delay. Faster access to a dataset the application rarely reads would solve the wrong problem.

## Treat preview eligibility as an architecture constraint

The announcement limits preview eligibility to GPv2 accounts using LRS in selected regions, subject to capacity. Obtain the current eligible-region and feature matrix through onboarding before changing an account design. Do not assume compatibility with your existing redundancy choice.

That deserves particular attention where a workload already depends on zone or geographic resilience. A performance evaluation should not silently weaken its recovery design. Keep the trial dataset recoverable and define which result would justify a different production architecture.

This article includes no throughput promise. Microsoft's examples describe particular test configurations; they are not measurements of your application's latency, GPU utilization or completion time.

## Compare the bill for the whole job

Run a representative baseline and candidate evaluation with the same input and a documented cache state. Record application completion time, data read and written, retries, compute occupancy and the storage configuration. Repeat enough to distinguish a useful improvement from a warm-cache result.

For the financial comparison, include capacity, operations, data movement, compute time and operational effort. A lower capacity estimate is not necessarily a lower total bill. Confirm the preview's current pricing and eligibility directly; no universal savings percentage follows from the announcement.

The adoption criterion should be simple enough to explain to the application owner: this defined working set produces a measured improvement worth its additional cost, without losing required protection. If that cannot be demonstrated, keep the current tier and investigate the actual bottleneck.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
