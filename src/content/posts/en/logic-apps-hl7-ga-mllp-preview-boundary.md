---
title: "Logic Apps HL7 is GA; MLLP preview needs a separate migration decision"
description: "A healthcare interface has to move a message and interpret it correctly."
pubDate: "2026-11-17"
language: "en-CA"
updatedDate: "2026-12-06"
category: "integration"
tags: ["azure-logic-apps", "integration", "hl7", "hybrid"]
translationKey: "logic-apps-hl7-ga-mllp-preview-boundary"
draft: false
---

![Microsoft diagram of HL7 decoding and encoding in Logic Apps](/assets/images/news-catchup-20261206/logic-hl7.en.svg)

Microsoft’s HL7 processing diagram, using its synthetic example. [Source](https://techcommunity.microsoft.com/blog/integrationsonazureblog/announcing-hl7-general-availability-and-mllp-connector-public-preview-in-azure-l/4574174)

Catch-up review. Original announcement: 2026-11-17. Prepared 6 December 2026; not breaking news.

A healthcare interface has to move a message and interpret it correctly. Those are different jobs, and the November Logic Apps announcement gives them different release statuses.

Microsoft [announced HL7 general availability and MLLP public preview on 17 November](https://techcommunity.microsoft.com/blog/integrationsonazureblog/announcing-hl7-general-availability-and-mllp-connector-public-preview-in-azure-l/4574174). HL7 Encode and Decode are generally available for Logic Apps Standard. MLLP is preview for Standard workflows using the hybrid deployment option. 

## A parser does not replace the interface

The [current integration guide](https://learn.microsoft.com/en-us/azure/logic-apps/connectors/integrate-healthcare-systems) explains the HL7 and MLLP operations and their use in Standard workflows. Encoding or decoding a message is only part of the full service contract.

For an illustrative lab-results interface, list the sender's message versions, custom segments, expected acknowledgments and retry behaviour. Then map each requirement to the candidate workflow. Use synthetic messages that represent the real shapes without exposing patient information.

Do not equate successful decoding with a successful clinical exchange. A downstream system might reject the result, fail after processing it or receive a retry after the sender missed an acknowledgment. Each case needs an explicit outcome.

## Keep transport eligibility in the design

The announcement places the MLLP listener on the hybrid deployment route. It does not establish a general-purpose TCP listener on every Azure-hosted Logic Apps configuration.

Review the required Arc-enabled Kubernetes infrastructure, network access, certificates where applicable, monitoring and operational ownership against the current deployment guidance. A team adopting a connector also needs a team capable of operating the runtime beneath it.

The announcement documents version and schema limits, including constraints around acknowledgments and partner-specific behaviour. Compare those with the actual interface inventory before assuming a BizTalk configuration can move unchanged.

## Validate failures and duplicates

Build a test catalogue around an ordinary message, a malformed message, an unexpected segment, a missing dependency and a repeated message identifier. Record where each failure is visible and whether the sender receives the intended acknowledgment.

Agree what happens if the workflow processes a message but the acknowledgment is lost. The objective is a recoverable exchange with known duplicate handling, not a demonstration that the happy path works once.

Use a parallel validation arrangement that cannot accidentally deliver the same clinical event into production twice. When preparing cutover, identify who stops the old route, who checks queues and who authorizes the new route to carry live traffic.

Budget for Logic Apps Standard hosting, the integration account where required, hybrid infrastructure, monitoring and connectivity. General availability of message processing does not remove those costs, and preview transport needs a separate supportability decision.

No healthcare interface was deployed or tested for this article. The proposed next step is a requirements and synthetic-message review with the application owners. It provides the evidence needed to judge whether the new building blocks fit the interface you actually have.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
