---
title: "My Assess phase: build a security baseline you can explain"
description: "Bound a service assessment, distinguish evidence from unknowns and agree the next validation. A practical worksheet for the Assess phase."
pubDate: "2026-12-24T16:20:30+00:00"
language: "en-CA"
category: "cloud-security"
tags: ["cybersecurity", "zero-trust", "governance", "security-architecture"]
translationKey: "cybersecurity-in-practice-08-assess-security-posture"
draft: false
---

*Episode 8 of the series Cybersecurity in Practice*

[View the series](/series/cybersecurity-in-practice)

Before choosing another security control, establish what you are protecting and what you can actually demonstrate about it. A useful assessment leaves a team with a bounded baseline: the service, its important dependencies, the evidence available, and the questions still open.

In this series, **Assess, Plan, Protect, Detect, Respond and Recover** are my experience-based working phases. They overlap, with governance and learning throughout. They are not Microsoft's official Security Adoption Framework phase names. This episode concentrates on the assessment record that makes the next decision possible.

![Illustrative assessment notebook separating confirmed observations from questions that still need an owner.](/images/series/cybersecurity-in-practice/episode-08-assessment-notebook.svg)

*Illustrative worksheet for this article. The entries are fictional and do not describe an assessed tenant.*

## Start with a service somebody understands

“Assess the whole environment” sounds thorough, but it does not tell a team where to begin. Choose a service with an identifiable owner and a useful boundary. Write down who uses it, what it must deliver, and what would matter if it became unavailable or its data was exposed.

For the hypothetical Orders Demo service, start with the staff who process orders and the exports they send to a downstream team. Include the identities used to administer the service and the systems needed to restore it. An assessment that stops at the web application misses decisions made elsewhere.

Microsoft's [security posture modernization guidance](https://learn.microsoft.com/en-us/security/zero-trust/adopt/rapidly-modernize-security-posture) connects security priorities to business outcomes, risk and the digital estate. Use that connection to ask better questions. A business owner can explain whether an export contains sensitive information and how long the service can be unavailable; a portal score cannot answer either question on its own.

Agree the boundary in writing. Record exclusions too. If a supplier-managed component cannot be inspected, name the dependency and the evidence you need from its owner. An explicit unknown is useful work to assign.

## Build a baseline that can be challenged

An asset list is a starting point. Add the relationships that would change a security decision: who can administer the asset, what identities it trusts, what data passes through it, and which dependency would interrupt the service.

Microsoft's [SAF technologies guidance](https://learn.microsoft.com/en-us/security/zero-trust/deploy/overview) distinguishes identity, endpoints, applications, data, infrastructure, network and AI. These are useful prompts for finding omissions. They do not mean every service needs every product or that each technology belongs to a separate team.

Keep the record small enough to maintain. For Orders Demo, the following is an illustrative assessment register:

| Item | Evidence available | Still to confirm | Accountable role |
| --- | --- | --- | --- |
| Order export storage | Configuration observation with a capture date | Data classification and downstream copies | Data owner |
| Administrative access | Dated role-assignment record | Which assignments remain necessary | Identity owner |
| Application recovery | Documented recovery procedure | Last exercise and actual recovery evidence | Service owner |
| Supplier dependency | Named contract and service contact | Scope of supplied security evidence | Supplier relationship owner |

None of these entries claims that a control passed. A document existing is different from the procedure having been exercised successfully.

For each observation, keep the source, collection date, scope and collector's access level. A screenshot without those details can be difficult to interpret later. Avoid putting credentials, personal information or sensitive operational identifiers in a shared worksheet.

## Keep unknown separate from healthy

A blank field is ambiguous. It might mean the control does not apply, nobody checked it, or the evidence was unavailable. Give those cases separate labels and a short explanation.

A suggested working vocabulary is **confirmed observation**, **evidence required**, **not assessed**, and **not applicable with a reason**. These are editorial worksheet labels, not Microsoft product statuses or a certification scheme. They help the next person understand how much confidence to place in the record.

The [Security Posture discipline](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-posture) emphasizes continuous reduction of exploitable exposure and its relationship with security operations. An assessment should therefore consider both the opportunities an attacker might exploit and the ability to detect and handle a failure. A clean vulnerability list does not establish that recovery or incident ownership is ready.

If an urgent, credible issue appears during assessment, use the organization's incident or emergency-change process. The working phases overlap; there is no reason to wait for the inventory to be complete before involving the people who can respond.

## Choose the next question before the next tool

Consider the recovery entry in the example. The immediate question is not “Which backup product should we buy?” It is “What evidence supports the recovery requirement for this service?” Existing records and a conversation with the service owner may answer part of it. An authorized exercise may be required for the rest.

Apply the same discipline to identity. Establish which identities and privileges are in scope before deciding what evidence to collect. Request the least access needed for the review. Read-only inspection does not grant permission to change policies, run intrusive scans or test recovery against a live service.

Microsoft's [guidance on using SAF](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-journey) starts from the decision, outcome, risk or capability needing attention and connects the relevant roles and guidance. My proposed assessment record makes those connections visible for one service. It is not a replacement for the framework or a claim that SAF is only strategic.

There is no licence requirement for writing this worksheet. The tools chosen to collect evidence may have licensing, usage charges or access prerequisites. Check those before enabling a paid service or commissioning a test; this article does neither.

## Leave a decision somebody can own

For a suggested exercise, take one service and complete four rows like the example. Ask a second person to challenge the evidence and identify the most consequential unknown. This is an unexecuted exercise, not a claim that Orders Demo has been assessed.

Finish with one agreed next action: the question, its owner, the evidence requested, and a review date. Keep the unresolved items alongside it. Do not turn missing evidence into a favourable assessment just to finish a report.

That is enough to move into planning with a clear starting point. As the service changes, return to the baseline. Assess is a recurring part of operating security, with a record that should become more useful each time somebody relies on it.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
