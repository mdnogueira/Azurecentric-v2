---
title: "My Detect phase: follow the evidence before trusting the alert queue"
description: "Connect source events, Sentinel rule execution and investigation ownership; distinguish missing activity from a detector that has stopped seeing it."
pubDate: 2027-01-08T11:00:00-05:00
language: en-CA
category: cloud-security
tags: ["cybersecurity", "microsoft-sentinel", "identity", "governance"]
translationKey: cybersecurity-in-practice-11-detect-evidence-chain
draft: false
---

*Episode 11 of the series Cybersecurity in Practice*

[View the series](/series/cybersecurity-in-practice)

No alerts this morning. Is the service quiet, or has the detection stopped seeing it? Before accepting that empty queue, check the evidence from the source event through to the person expected to investigate.

**Detect** is part of my working model: Assess, Plan, Protect, Detect, Respond and Recover. The activities overlap, with governance and learning throughout. These are not Microsoft's official Security Adoption Framework phase names. In this episode, the fictional Orders Demo service gives us one detection question to work through; no incident, tenant or completed test is implied.

![Official Microsoft Defender portal example showing Microsoft Sentinel auditing and health monitoring settings for the CyberSOC workspace.](/images/series/cybersecurity-in-practice/episode-11-health-settings.png)

*Source: [Microsoft Learn, enable auditing and health monitoring](https://learn.microsoft.com/en-us/azure/sentinel/enable-monitoring). Official documentation example, not my workspace. It shows where the setting is reviewed, not evidence that your rules are healthy. English labels are retained.*

## Give the detection a question it can answer

Suppose the Orders Demo owner wants the security team to investigate suspicious access by a support identity. “Monitor identity” is too broad to accept or reject. Describe the activity of concern, the identity and service in scope, and which records would make the activity distinguishable from ordinary support work.

Then write a detection record: question, required source, query or rule, expected alert evidence, investigating owner and known blind spots. Keep the event time, arrival time and rule execution time separate. This is a proposed working record, not another Microsoft product feature.

The [scheduled analytics rule guide](https://learn.microsoft.com/en-us/azure/sentinel/scheduled-rules-overview) explains how Sentinel evaluates a query over a lookback period on a schedule. Results must meet the configured threshold to produce an alert. Entity mapping and incident settings affect what the investigator receives. A template's required sources must be available; installing content is not enough on its own.

For the example, select a documented rule that matches the actual identity source. Read its prerequisites and logic before enabling it. A useful-looking rule for a different event schema cannot establish coverage for Orders Demo.

## Follow one harmless case through the evidence

Plan an authorized exercise using a test identity and benign activity. Write the expected result first, including an ordinary case that should not require investigation. Do not weaken existing protections or generate an uncontrolled attack merely to fill the queue. The following checkpoints are a proposed acceptance method; they have not been executed here.

| Checkpoint | Evidence to collect | What a gap tells you |
| --- | --- | --- |
| Source | Relevant test event and timestamp | The activity might not have been recorded |
| Workspace | Matching record, required fields and arrival time | Collection or parsing needs investigation |
| Rule | Execution status, evaluated window and result count | Logic, timing, access or execution may explain the gap |
| Alert and incident | Mapped identity, relevant context and expected grouping | The handoff may be incomplete even when the query matches |
| Investigator | Named owner and agreed handling route | An alert can exist without an operational response |

Sentinel deliberately runs scheduled rules five minutes after their scheduled time to accommodate ingestion latency. That is not a five-minute end-to-end detection guarantee. Compare the observed arrival with the configured lookback and schedule; record a coverage concern when late data falls outside what the rule evaluates.

Do not tune a threshold merely until the sample produces an alert. Explain what ordinary activity it excludes and what suspicious activity it could miss. Keep any uncovered route in the record rather than claiming that one successful example proves coverage for every identity.

## Monitor the detector as well as the service

The [rule health and integrity guide](https://learn.microsoft.com/en-us/azure/sentinel/monitor-analytics-rule-integrity) distinguishes execution evidence in `SentinelHealth` from configuration-change evidence in `SentinelAudit`. The first helps investigate a failed run; the second helps establish what changed and who changed it. Neither makes a zero-alert count proof of safety.

To collect these records, first [enable auditing and health monitoring](https://learn.microsoft.com/en-us/azure/sentinel/enable-monitoring) for the workspace. In the Defender portal, the documented route is System > Settings > Microsoft Sentinel > Auditing and health monitoring. If configuring diagnostic settings manually, the guide specifies `allLogs` for analytics rule monitoring. Confirm the destination and retention rather than assuming an empty table proves successful operation.

[Rule insights and manual rerun](https://learn.microsoft.com/en-us/azure/sentinel/monitor-optimize-analytics-rule-execution) remain **preview**. They require health and audit monitoring, including analytics rule health. Insights can expose failed executions and recurring health issues. A rerun examines a selected previous execution window; it is not newly generated source activity. Use these tools when available and approved, and keep the original run separate from the later replay in your evidence.

## Make the handoff affordable and usable

Use the [Sentinel roles reference](https://learn.microsoft.com/en-us/azure/sentinel/roles) to distinguish observation from rule changes: Microsoft Sentinel Reader can inspect resources; Contributor can create or edit them. Do not give the person reviewing the result broad editing access simply to make the walkthrough easier. Check the workspace and portal permissions needed for their actual task.

Budget for the [relevant ingestion, retention and supporting services](https://learn.microsoft.com/en-us/azure/sentinel/billing). Existing product licences do not make all raw logs free. Start with the records needed for the question, document retention requirements and estimate the actual workspace usage. This article establishes no fixed cost and enables no collection.

The current documentation says Sentinel support in the Azure portal ends after **31 March 2027**. Prepare the operating procedure in the Defender portal, checking that the intended analysts can use it. The screenshot above deliberately shows that portal rather than an older Analytics navigation example.

Before next Friday, finish one detection record with an owner, evidence plan and explicit missing paths. Leave “tested” blank until the authorized exercise has produced results. That record gives Respond something concrete to work with: the identity involved, the evidence available and the decision that needs a person.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
