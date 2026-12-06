---
title: "Vulnerabilities and attack vectors: decide which path to interrupt"
description: "Connect a weakness, an entry route and business impact. Prioritize with evidence, assign an owner and distinguish remediation requests from verified fixes."
pubDate: "2026-12-08T11:00:00-05:00"
language: "en-CA"
category: "cloud-security"
tags: ["cybersecurity", "vulnerability-management", "identity", "governance"]
translationKey: "cybersecurity-in-practice-06-vulnerabilities-attack-vectors"
draft: false
---

*Episode 6 of the series Cybersecurity in Practice*

[View the series](/series/cybersecurity-in-practice)

A vulnerability report becomes useful when it helps someone decide what to protect first and how to prove the work is finished. A long list of findings, sorted only by severity, leaves too much of that decision unexplained. Start with one service: how could an attacker reach a weakness, and what could become accessible afterwards?

This episode connects vulnerabilities to attack vectors and then to a practical remediation decision. The working proposal is to record the route, the business consequence, the owner and the evidence needed to close it. The example below is hypothetical; it is not a description of a customer incident or a penetration test.

![A hypothetical path from an exposed web endpoint through a vulnerable application and its identity to sensitive data. Each transition has a condition to verify and a possible intervention.](/images/series/cybersecurity-in-practice/episode-06-conditional-attack-path.svg)

*Illustrative attack path. Arrows are conditional relationships to examine, not proof that exploitation or data access has occurred.*

## Separate the weakness from the route

The [NIST vulnerability glossary](https://csrc.nist.gov/glossary/term/vulnerability) describes weaknesses in systems, procedures, controls or implementation that a threat source could exploit or trigger. That is wider than a missing software patch. An access configuration or operational weakness can matter even when there is no CVE identifier to place in a spreadsheet.

For this discussion, an **attack vector** is the route or means used to attempt an attack: for example, a reachable application endpoint, a malicious message or an exposed management interface. A vulnerability is the weakness the attacker might use along that route. The **attack surface** is the collection of opportunities available for interaction, while an **attack path** connects potential steps towards a target.

Keep these distinctions in the finding. “Public web app” describes exposure, not a software defect. “Vulnerable library” identifies a weakness, not whether the affected code is reachable. “Customer data” identifies something valuable, not evidence that it has been stolen. Separating the statements makes the next investigation question much clearer.

## Trace one conditional path to a meaningful target

Consider a fictional customer portal. It has a public endpoint, a component with a relevant vulnerability, and an application identity that can read a sensitive data store. For an attacker to move through that chain, several conditions would need to hold. The endpoint must expose the affected behaviour; exploitation must succeed in this deployment; the compromised process must be able to use the identity; and the store must permit the attempted access.

Those conditions are questions, not assumptions. Ask the application team for the deployed component and version, the platform team for the effective route, and the identity or data owner for the permissions actually granted. A network diagram from last quarter is a starting point for the conversation, not proof of today's configuration.

The diagram places a possible intervention at each transition. Removing an unused endpoint may reduce an entry opportunity. Fixing the component addresses the relevant software weakness. Reducing the application's permissions may limit the consequence if code execution occurs. The appropriate combination depends on the service; none of those proposed actions is claimed to have been executed here.

Microsoft's [attack-path guidance](https://learn.microsoft.com/en-us/security-exposure-management/work-attack-paths-overview) connects entry points, assets and techniques to critical targets. It also warns that missing data, workload licences or critical-asset definitions can make the view incomplete. An empty graph is therefore not a certificate that the service has no possible attack path. Use the graph to ask better questions, then record what remains unknown.

## Prioritize with context, not a score alone

The [FIRST CVSS v4.0 user guide](https://www.first.org/cvss/v4.0/user-guide) distinguishes a Base score, which measures severity, from analysis that includes Threat and Environmental metrics. Record the version and metric context rather than copying an unexplained number. A Base score on its own does not decide the risk of your particular service.

The [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) adds evidence that listed vulnerabilities have been exploited in the wild. Use it as a prioritization input. A match does not establish that your deployment is affected or compromised; absence from the catalog does not establish safety. Confirm affected products and versions using the vendor's current advisory.

Microsoft's [security recommendations guidance](https://learn.microsoft.com/en-us/defender-vulnerability-management/tvm-security-recommendation) also incorporates threat, organizational posture and business value. Its assessment accuracy depends on successful data collection. Where that product is used, stale or incomplete collection is a reason to investigate the evidence, not silently lower the priority.

For the fictional portal, the suggested review record could look like this:

| Question | Evidence to request | Decision it supports |
| --- | --- | --- |
| Is the vulnerable behaviour reachable? | Deployed version, affected feature and effective access route | Urgency of restricting exposure |
| Is exploitation known or suspected? | Vendor advisory, KEV check and relevant local alerts/logs | Patch urgency and incident escalation |
| What can this application reach? | Effective identity permissions and data classification | Scope of possible impact |
| Is a compensating control effective? | Configuration and an authorized verification result | Whether temporary mitigation is defensible |
| Who owns the remaining risk? | Named decision-maker, deadline and review trigger | Escalation or time-bounded acceptance |

This is a proposed template. It contains no invented CVE, severity score, owner name or successful test. A control that has not been verified belongs in the “unknown” column of the discussion, not in the list of reasons to defer remediation.

## Distinguish the request from the fix

Choose an action that addresses the identified condition. That might be a vendor-supported update, a configuration change, removal of an unused component or a temporary restriction while a fix is prepared. Record the expected effect and the operational trade-off. Restricting a route can interrupt a legitimate integration, so the service owner needs to take part in that decision.

Microsoft's [remediation workflow](https://learn.microsoft.com/en-us/defender-vulnerability-management/tvm-remediation) makes a useful distinction: submitting a remediation request does not apply changes to devices. Creating an Intune task also depends on the configured connection. A ticket is a handover to the people doing the work, not evidence that the exposure has gone away.

For the portal, closure would need evidence of the deployed fix or changed control, a check of the relevant route and permissions, and a review of the remaining exposure. If there are signs of compromise, move into incident response; patching a component does not answer what an attacker may already have done. Keep the remediation record and incident evidence connected without treating them as the same task.

## Make the next review small enough to finish

You can perform the proposed tabletop review with an inventory, current advisories and the relevant service owners. If using Microsoft's exposure tools, check the [current prerequisites](https://learn.microsoft.com/en-us/security-exposure-management/prerequisites), qualifying licences, data sources and permissions. Do not assume that access to one Defender product entitles every workload or integration. The manual exercise here requires no new paid deployment.

Pick one important service and one unresolved finding. Write down the conditional route, the action owner and what the reviewer must see before closing the work. If a fix cannot be completed yet, record the temporary control, who accepted the remaining risk and when that decision expires. Revisit the decision when exposure, permissions or threat evidence changes.

The goal is an explainable priority and a verifiable outcome for that service. Counting closed tickets is less useful when nobody can say which condition in the attack path actually changed.

Cheers,

**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
