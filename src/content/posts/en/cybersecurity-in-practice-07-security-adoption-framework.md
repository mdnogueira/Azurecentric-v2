---
title: "Microsoft Security Adoption Framework: connect the outcome to the decision"
description: "Use SAF to connect business outcomes, accountable roles and implementation evidence. Keep the series working phases distinct from Microsoft guidance."
pubDate: "2026-12-11T11:00:00-05:00"
language: "en-CA"
category: "cloud-security"
tags: ["cybersecurity", "zero-trust", "governance", "security-architecture"]
translationKey: "cybersecurity-in-practice-07-security-adoption-framework"
draft: false
---

*Episode 7 of the series Cybersecurity in Practice*

[View the series](/series/cybersecurity-in-practice)

A security framework becomes useful when it helps people make a decision together. Start with a business service, the outcome it needs, and the risk that could prevent that outcome. Then identify who can decide, who must deliver the change, and what evidence will show whether the change helped.

The **Microsoft Security Adoption Framework (SAF)** provides a way to connect those conversations. This article introduces the current guidance and proposes a small decision register for a fictional service. The example is a planning exercise; it is not a report of a deployment, assessment or tested result.

![A business outcome connects to accountable people, relevant disciplines and technologies, an implementation decision, and evidence that feeds the next decision.](/images/series/cybersecurity-in-practice/episode-07-outcome-decision.svg)

## Understand what SAF connects

Microsoft describes [SAF](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-model) as a practical operating model linking business priorities, risk and Zero Trust to coordinated work. It connects business, technology and security roles across strategy, architecture, implementation and operations. Its components are business scenarios, security disciplines, technologies and technical solutions. These are connected views of the work, rather than a compulsory reading sequence.

For a practitioner, the useful question is what that connection changes in the next meeting. An application team may arrive with a delivery deadline. Security may arrive with an exposure that needs attention. Operations may arrive with a service that cannot absorb an unplanned outage. A useful discussion gives these concerns a common outcome and an accountable decision, with the disagreement and trade-off recorded.

The [guidance on using SAF effectively](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-journey) allows different starting points: a risk, outcome, decision or capability. It asks teams to connect owners, decision rights, disciplines, technologies, implementation and measurement. Use the entry point relevant to the problem. Reading every page first is not a prerequisite for having a focused, evidence-based discussion.

## Start with one service and one decision

Consider **Supplier Portal Demo**, a fictional service used by staff to exchange documents with suppliers. Its proposed business outcome is: authorized people can exchange the required documents while access can be removed when the relationship ends. The scenario deliberately avoids assuming a particular Microsoft product or licence.

That outcome still needs refinement. Who authorizes a supplier? Which documents are in scope? Who can approve an exception when a deadline conflicts with an access restriction? Who verifies removal? A product purchase cannot answer those ownership questions on its own.

Microsoft's [strategy, integration and governance guidance](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy-engage) connects security work with business leadership and risk decisions. For this example, the proposed review record would make the following decisions explicit:

| Decision | Accountable role to agree | Evidence to request |
| --- | --- | --- |
| Define allowed document exchanges | Service owner | Agreed scope and data-handling requirements |
| Approve and remove supplier access | Access process owner | Authorization and removal records |
| Choose the implementation | Technology owner with security input | Design decision, dependencies and rollback plan |
| Handle suspected misuse | Response owner | Reporting route, decision authority and exercise record |

These roles are a suggested arrangement for the example, not mandatory SAF job titles. One person may hold more than one role in a small organization. That makes explicit decision rights more important, because an absent person can otherwise stop the process without anyone noticing.

## Use disciplines to join the handoffs

The [security disciplines overview](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-overview) organizes areas of accountability between business scenarios and implementation. It covers planning and oversight, technical strategy, and operational work. For Supplier Portal Demo, access and identity, data security, security posture and SecOps provide relevant perspectives. Selecting those disciplines does not establish that the corresponding controls already exist or work.

Write down the handoff between them. The service owner defines an authorized relationship. The access process implements that decision. Operations needs to know when the relationship changes. Response staff need a route for suspected misuse. A gap between those responsibilities can remain even when every team has a tool and a dashboard.

The [security architecture guidance](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-architecture) calls for integrated decisions across technologies and continued refinement from risk and feedback. In the example, ask the technology owner to describe the path from an authorization decision to effective access, and from a suspected incident to a response decision. A diagram should expose dependencies and unanswered questions, not merely display product logos.

There is a practical cost to coordinating these conversations: people's time, implementation work and operational capacity. Keep the first scope small enough to finish. Reading framework guidance does not establish product entitlement. Before choosing a technical solution, check its current licensing, permissions, availability, prerequisites and ongoing costs against the proposed design.

## Keep the working phases in context

In this series, **Assess, Plan, Protect, Detect, Respond and Recover** are my experience-based working model. They overlap, with governance and learning running across the activities. They are not official Microsoft SAF phase names and should not be presented as a renamed Microsoft lifecycle.

For Supplier Portal Demo, Assess could establish the current access process; Plan could agree the owner and change boundary. Protect could address the selected access controls, while Detect and Respond consider how suspected misuse reaches a decision-maker. Recover asks how the service returns to an acceptable state. Those are prompts for discussion, not claims that a completed plan must precede all detection work or that recovery can wait until an incident ends.

Use the two views for different questions. SAF helps connect the organizational work and relevant guidance. The working phases help this series ask whether an activity has been considered and who can sustain it. Avoid a one-to-one mapping that suggests every SAF discipline belongs to only one phase. Identity, for example, can matter before, during and after an incident.

## Suggested exercise: leave with a decision record

This tabletop exercise has not been executed. Bring the service owner, a technology owner and the people responsible for relevant security and operational work. Use an existing service description; do not change production settings as part of the discussion.

1. Write one desired outcome and one risk in plain language. Agree what is outside the exercise.
2. Select the SAF entry point and guidance relevant to the decision. Record why those pages help.
3. Name the accountable decision-maker, contributors and any unresolved dependency.
4. Agree one next action, its implementation constraints and the evidence to review. Record any temporary risk acceptance separately.
5. Set the next review date and define what would cause the decision to be revisited sooner.

If the barrier is shared understanding, Microsoft also describes [SAF workshops](https://learn.microsoft.com/en-us/security/zero-trust/workshop-business-overview). Expert-led engagements are available through Microsoft Unified; some workshops have free self-help material. Verify the engagement terms before assuming facilitated support is included in an existing arrangement.

Finish by reading the decision back to the group. Can the owner explain what was agreed? Can the delivery team explain the next action? Can the reviewer explain what evidence is still missing? Those are useful checks on the record. They are not a maturity score, a compliance certificate or proof that the service is secure.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
