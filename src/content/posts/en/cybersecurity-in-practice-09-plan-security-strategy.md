---
title: "My Plan phase: turn the assessment into decisions people can deliver"
description: "Build a practical security strategy from assessment evidence, with business outcomes, decision owners, dependencies, costs and acceptance criteria."
pubDate: "2026-12-25T11:00:00-05:00"
language: "en-CA"
category: cloud-security
tags: ["cybersecurity", "governance", "risk-management", "security-strategy"]
translationKey: "cybersecurity-in-practice-09-plan-security-strategy"
draft: false
---

*Episode 9 of the series Cybersecurity in Practice*

[View the series](/series/cybersecurity-in-practice)

An assessment can leave you with a long list of weaknesses and very little agreement about what happens next. Planning should turn that list into decisions people can act on: the outcome to protect, the work to fund, the dependencies to resolve and the evidence needed to accept the result.

**Plan** is part of my working model: Assess, Plan, Protect, Detect, Respond and Recover. These activities overlap, with governance and learning throughout. They are not Microsoft's official Security Adoption Framework phase names. In this episode, the proposed planning exercise uses a fictional application; it does not describe a customer programme or a strategy already implemented.

![Microsoft's illustration of Security Strategy, Integration, and Governance across security disciplines and the lifecycle.](/images/series/cybersecurity-in-practice/episode-09-strategy-governance.png)

*Source: [Microsoft Learn, Security Strategy, Integration, and Governance](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy). This official reference uses its own lifecycle labels; it is not a diagram of my six activities.*

## Write the outcome before choosing the purchase

Suppose Orders Demo accepts orders through a public application and relies on a database, privileged identities and a recovery process. The previous Assess exercise should give you a baseline with evidence and gaps. Bring those unknowns into the plan rather than quietly converting them into facts.

“Buy another security product” is an implementation choice. “Reduce the chance that a compromised support identity can change production data without detection” describes an outcome worth discussing with the service owner. It is still a proposed goal: its priority depends on the application's business role, the existing controls and the evidence behind the concern.

Microsoft's [strategy, integration and governance guidance](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy) connects security outcomes to business objectives, risk tolerance, decision rights and sustained oversight. The practical implication is that the security team should not have to guess whether an interruption to order processing is acceptable or who can accept residual risk.

Use the [business engagement guidance](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy-engage) to structure that conversation in operational terms. Explain the affected service, a credible failure scenario, the options and the decision needed. Avoid presenting a technical score as if it were the business's risk tolerance.

## Separate investigation from implementation

An unknown dependency needs an investigation task, with an owner and an expected output. It does not automatically justify enabling a control across every environment.

For the fictional Orders Demo application, these entries would produce different work:

| Assessment finding | Planning decision | Acceptance evidence |
| --- | --- | --- |
| The support account's effective production permissions are not confirmed | Assign an access review before selecting a privilege change | Reviewed assignments and an agreed list of required tasks |
| Recovery documentation exists, but restoration has not been demonstrated | Arrange an authorized recovery exercise with the service owner | Recorded recovery observations and unresolved dependencies |
| An alert exists, but nobody owns the out-of-hours response | Agree the operating responsibility before expanding detection | Named responder, escalation route and an exercised handoff |

These are illustrative gaps, not discovered vulnerabilities. They also show why one list of “security fixes” is too coarse. Investigation, authorization, implementation and verification require different participants and may have different lead times.

Keep an assumption visible until evidence closes it. If the access review finds a legitimate dependency, the plan must accommodate it. A missed assumption is information for revising the work, rather than a reason to insist on the original solution.

## Give each decision the right owner

For a small initiative, one person may perform several roles. The decisions still need to be explicit.

The service owner explains the business outcome and acceptable disruption. The delivery owner coordinates the change and its dependencies. Security contributes the threat and control analysis. The person authorized by the organization's governance accepts residual risk or approves an exception. An engineer completing a ticket does not silently inherit that authority.

Write a short decision record that includes the options considered, chosen action, accountable owner, dependencies, expected cost, acceptance evidence and review date. If work is deferred, record who accepted the deferral, the reason and the trigger for reconsidering it. Use the organization's existing approval process; a planning workshop does not replace it.

The [Microsoft SAF overview](https://learn.microsoft.com/en-us/security/adoption/adoption) connects business scenarios, security disciplines, technologies and technical solutions. That is a useful reference for finding missing collaborators. It does not require every team to create a new committee or wait for a complete enterprise roadmap before addressing a well-understood issue.

## Make the first slice deliverable

Choose a bounded outcome for the next delivery window, then identify what must happen first. An access change might depend on application testing and a support procedure. A recovery exercise might need a safe target environment, approved data handling and time from the database team.

Estimate effort and spending with those dependencies included. Existing licences do not establish that a proposed capability is enabled or included for the intended scope. Check current product eligibility and pricing before committing to a particular implementation. Include test resources, telemetry, retention and ongoing operating effort where they apply; do not put invented savings into the approval request.

A useful milestone describes evidence. “Runbook written” measures an output. “The intended responder can follow the approved procedure and identify the escalation owner during the exercise” asks whether the output can be used. Keep unexecuted exercises labelled as planned.

## Revisit the plan when reality changes

Microsoft's strategy guidance treats planning and prioritization as continuous work. Establish a review rhythm that fits the service, and also define event-based triggers: a material incident, changed architecture, a failed test, a new exposure or a missed dependency.

At the review, compare the evidence with the intended outcome. Decide whether to proceed, adjust the approach, stop work or accept a documented residual risk through the proper authority. Completing every ticket is not the same as achieving the security objective.

For this week's exercise, take one item from the Assess baseline and prepare its decision record. Leave the observed result blank. Bring the proposed outcome, owner, dependencies, cost questions and acceptance evidence to the people who can authorize the work.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
