---
title: "My Protect phase: make safeguards prove their purpose"
description: "Turn one security decision into verifiable safeguards: Conditional Access, application identities, secrets, maintenance and recovery evidence."
pubDate: 2027-01-01T11:00:00-05:00
language: en-CA
category: cloud-security
tags: ["cybersecurity", "identity", "governance", "zero-trust"]
translationKey: cybersecurity-in-practice-10-protect-verifiable-safeguards
draft: false
---

*Episode 10 of the series Cybersecurity in Practice*

[View the series](/series/cybersecurity-in-practice)

A safeguard is useful when it changes the outcome you care about and the service can still operate. Buying the licence, creating a policy and seeing a green status are useful steps, but none is a complete acceptance test.

**Protect** is one activity in my working model: Assess, Plan, Protect, Detect, Respond and Recover. They overlap, with governance and learning throughout; they are not Microsoft's official Security Adoption Framework phase names. Here, the exercise turns a planning decision into a small, verifiable change for the fictional Orders Demo service. No customer deployment or completed test is implied.

![Microsoft Entra sign-in log example with the Report-only tab and individual policy evaluation results.](/images/series/cybersecurity-in-practice/episode-10-report-only-evidence.png)

*Source: [Microsoft Learn, analyze Conditional Access policy impact](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only). Official example, not my tenant. A report-only evaluation is not evidence that the policy enforced a block. English labels are retained.*

## Start with the failure you intend to change

Suppose the service owner wants to reduce the chance that a compromised support identity can change production data. That outcome needs more than an MFA checkbox. Identify the interactive support account, its actual permissions, the application identity used by background jobs and the data each can reach.

Choose one change whose benefit you can explain. A pilot might strengthen interactive access for a test support group while leaving application permissions as a separately owned task. Do not claim that a user policy secures every route into the service. Put the excluded paths, assumptions and unresolved dependencies in the change record.

The [Microsoft SAF overview](https://learn.microsoft.com/en-us/security/adoption/adoption) helps connect business outcomes to responsible teams and implementation. Use that connection to name who accepts the service impact and who can authorize an exception. The exercise below is a proposed way to organize the work, not an additional Microsoft product procedure.

## Move from policy intent to observed access

For a Conditional Access pilot, the [deployment planning guide](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access) calls for suitable licensing, administrative roles and a nonadministrator test user. Conditional Access needs Entra ID P1 or P2; using Identity Protection risk requires P2. Protect the emergency access route against lockout before broader enforcement. Policies scoped to users do not block service-principal calls.

Write the intended population, target resource and access requirement before creating a policy. Include a permitted sign-in and a sign-in that should fail once enforcement is approved. Use harmless test data and preserve the ability to investigate an unexpected result. Do not weaken existing working controls to make the new policy easier to demonstrate.

[Report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only) evaluates supported policies without enforcing them. Review individual sign-in results, policy scope and existing controls before moving to enforcement. Report-only is not entirely invisible: device-compliance checks can prompt certificate selection on macOS, iOS and Android. Consider that documented limitation in the pilot.

After the authorized move to enforcement, repeat the agreed cases and check which policy made the decision. An unrelated policy can also block a sign-in. An accepted pilot records the actual result and any exception; a configuration screenshot alone leaves the outcome unproven.

## Protect the application's path as well

An interactive access control does not remove a credential stored in the application's configuration. Microsoft's [secret-management guidance](https://learn.microsoft.com/en-us/azure/security/fundamentals/secrets-best-practices) recommends inventory, secure storage, controlled retrieval and rotation. Use managed identity where the integration supports it. A third-party dependency may still need an issuer-managed credential and an accountable owner.

For Orders Demo, the proposed test checks that the application can retrieve its required secret and perform its permitted task, while an identity outside that access cannot retrieve it. Also inspect deployment and diagnostic output for accidental exposure. Keep matched secret values out of the evidence record. No access attempt or secret operation was executed for this article.

Apply the same discipline to maintenance. [Azure Update Manager](https://learn.microsoft.com/en-us/azure/update-manager/overview) supports assessment and scheduled updates for supported Windows and Linux machines in Azure and connected through Arc. Identify the actual machine, update source and maintenance window. After an authorized change, check the installed state and the application's agreed health checks. A successful update job is not proof that order processing still works.

## Include recoverability without pretending prevention is perfect

Some safeguards reduce the damage after prevention fails. Microsoft's [ransomware backup guidance](https://learn.microsoft.com/en-us/azure/security/fundamentals/backup-plan-to-protect-against-ransomware) emphasizes critical systems, protected backups and validation. Agree what the service must recover and which dependencies it needs, then arrange an authorized restore into a safe target.

Keep the recovery exercise bounded: permitted data, isolated access, validation owner and cleanup. An existing recovery point does not establish that the restored application is usable. Record observed recovery time and data state when the test happens; do not insert an assumed recovery objective or a successful result in advance. Detailed recovery execution belongs in the later Recover activity, but its dependencies affect today's design.

## Accept the change with evidence and an owner

| Proposed safeguard | Evidence needed before acceptance | If the result is wrong |
| --- | --- | --- |
| Interactive access policy | Agreed allowed and denied cases, with the responsible policy identified | Pause expansion and use the approved recovery/change procedure |
| Application secret access | Required operation succeeds; unauthorized retrieval fails; output contains no secret | Review identity, scope and application dependency |
| Maintenance and recovery readiness | Service checks after patching; an authorized restore exercise has an owner and evidence plan | Keep the missing evidence explicit and assign follow-up |

Include recurring costs and work in the decision: identity licences, secret operations, telemetry retention, maintenance and restore resources where applicable. Existing ownership of one product does not establish entitlement to the others; no fixed implementation cost is established here.

For this week's exercise, prepare one change record with scope, operator, expected evidence, rollback conditions and a review date. Carry the remaining paths into Detect and Respond rather than labelling the entire service protected after the first successful pilot.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
