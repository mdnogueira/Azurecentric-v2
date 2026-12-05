---
title: "Malware, phishing and social engineering: verify the request and report the action"
description: "Distinguish malware, phishing and persuasion. Practise independent verification and a reporting path that reaches an accountable response owner."
pubDate: "2026-12-05T00:26:06+00:00"
language: "en-CA"
category: "cloud-security"
tags: ["cybersecurity", "phishing", "social-engineering", "microsoft-defender-office-365"]
translationKey: "cybersecurity-in-practice-05-phishing-reporting-response"
draft: false
---

*Episode 5 of the series Cybersecurity in Practice*

[View the series](/series/cybersecurity-in-practice)

A suspicious message is a decision about a request, not a spelling test. Before paying, sharing information, signing in or approving access, establish why the action is needed and verify it through a route you already trust. If you have already acted, report that fact promptly. It changes what the response team needs to investigate.

Episode 4 followed access from approval through removal. This week, consider an attacker trying to persuade someone to use that access for the wrong purpose. Our example is a fictional supplier-payment request for the support team. It contains no working address, link, attachment or QR code, and it was not sent as a campaign.

![An inert fictional payment request highlights urgency, a changed payment destination and pressure to bypass the normal check. The suggested response is independent verification and reporting.](/images/series/cybersecurity-in-practice/episode-05-request-check.svg)

## Separate the software, the message and the persuasion

[Malware](https://www.microsoft.com/en-us/security/business/security-101/what-is-malware) is software intended to cause harm, disruption or unauthorized access. The term describes the software and its behaviour. Phishing describes a deceptive request delivered as though it came from someone trustworthy. Social engineering is the manipulation of a person's judgement or actions. They can be part of one incident, but they are not synonyms.

A phishing message may lead to malware, ask for account information, seek an authorization or try to redirect a payment. A successful payment fraud does not require a malicious program on the recipient's device. Conversely, malware can arrive through routes other than email. Keeping the terms separate helps responders ask what actually happened rather than assume every report requires the same remedy.

Microsoft's [anti-phishing guidance](https://learn.microsoft.com/en-us/defender-office-365/anti-phishing-protection-about) describes impersonation and business email compromise, including requests for money or customer data. A familiar display name is not proof that a request is authorized. Good grammar, a recognizable logo or a plausible business story should not replace the organization's approval process.

In our fictional message, a supposed supplier says: “The invoice is overdue. Use the replacement payment details today and skip the callback because the account manager is unavailable.” The important issue is the requested change to the payment process. Even if an invoice is expected, a new destination and a request to bypass verification need an independent check.

## Verify the request without following its instructions

Pause the requested action. Use the supplier contact or internal owner recorded in an established directory or business process, rather than a phone number or reply instruction supplied by the suspicious message. Ask whether the change is genuine and whether the normal approval route has been completed.

Do not open an attachment, follow a link or scan a code merely to collect more clues. If an unexpected request asks you to enter a device code or approve an application, the fact that the resulting page is a legitimate service does not establish that you initiated the request. The decision is about the authorization being requested as well as the page being displayed.

For the support team, the procedure should name the approved reporting route and an alternative if the usual application cannot be used. Staff should not have to investigate a live message to earn permission to report it. They need to provide enough context for a trained responder to take over.

| Situation | Useful information for the responder |
| --- | --- |
| Message received, no action taken | Message, receipt time, claimed sender and requested action |
| Link followed or attachment opened | What was opened, approximate time, device and observed behaviour |
| Credentials entered or access approved | Account involved, type of action and time; never the password or code itself |
| Payment or data transfer initiated | Business owner, transaction or transfer reference and immediate escalation route |

These are suggested reporting fields, not evidence that any incident occurred. Avoid copying sensitive message content into unrelated chats or asking colleagues to open the same material. Use the organization's evidence-handling process.

## Make the Report button lead to a real response

Microsoft documents a built-in **Report** button in [supported versions of Outlook](https://learn.microsoft.com/en-us/defender-office-365/submissions-outlook-report-messages). For Exchange Online organizations, user reporting must be enabled and the built-in button configured. The documented action is to select the message, choose **Report**, then **Report phishing**. Reporting as phishing deletes the message from the user's folder; it does not demonstrate that every copy has been removed or that an account has been contained.

The [user-reported message settings](https://learn.microsoft.com/en-us/defender-office-365/submissions-user-reported-messages-custom-mailbox) determine whether reports go to a reporting mailbox, to Microsoft or to both. A team expecting an internal response must verify that its own process receives and handles the report. Submission to Microsoft is not the same as opening an internal incident with an accountable owner.

Client support also matters. The Outlook guidance describes a shared-mailbox limitation: in the supported delegated reporting experience, the delegate needs **Send As** permission for delivery to the reporting mailbox. Without it, the message can be removed from the folder without being sent there. Do not grant broad mailbox permissions as a casual workaround. Have the messaging owner validate the supported client and reporting route, with an approved alternative where needed.

Responders can review reported messages through the **User reported** tab on the **Submissions** page in the Defender portal, subject to the applicable access and configuration. The useful operational check is receipt and triage, not just a button appearing on a ribbon. Record who monitors the queue, how urgent reports are escalated and how the reporter receives feedback.

## Match protection and training to the actual entitlement

The anti-phishing documentation distinguishes the built-in protections for cloud mailboxes, such as spoof intelligence, from additional Defender for Office 365 capabilities, such as enhanced impersonation protection. A report button does not establish that every premium protection feature is licensed and configured for that user.

For a technical review, ask the messaging owner to inspect the effective [preset security policies](https://learn.microsoft.com/en-us/defender-office-365/preset-security-policies), included users and exclusions. Standard and Strict presets are not automatically assigned to everyone merely because they exist. Safe Links and Safe Attachments depend on the applicable Defender for Office 365 entitlement. Review the policy that actually applies rather than infer coverage from a subscription name.

[Attack simulation training](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started) is another distinct capability. It requires Microsoft 365 E5 or Defender for Office 365 Plan 2 and the appropriate permissions. Attack Simulation Administrator can manage campaigns; read-only security roles do not authorize launching one. Confirm the environment and reporting limitations before a campaign, including reduced reporting for on-premises mailboxes. Trials have conditions and do not establish permanent entitlement.

A tabletop discussion using the inert example can be a useful first exercise without sending a simulation or collecting credentials. A later live campaign needs a separate approved scope, recipients, owners and handling plan. This article does not authorize one, and no campaign or tenant configuration was performed.

## Practise the handoff, including what happens after a click

For a suggested exercise, give the fictional request to the application owner, a support representative and the response owner. Ask each to describe the next action. Identify the verification contact, the report destination, the queue owner and the escalation route if the person has already approved access or sent money. Use synthetic details and keep the exercise separate from live malicious content.

The response must follow the action taken. An account authorization, a downloaded file and a payment need different investigation and containment work. Deleting the message does not undo those actions. Let the responsible incident team decide and verify containment; do not ask a user to experiment with the suspicious content or conceal a mistake.

In Marcos's experience-based working model, Assess, Plan, Protect, Detect, Respond and Recover overlap, with governance and learning across them. These are not official Microsoft SAF phase names. A report can reveal a protection gap, an unclear payment approval rule and a missing escalation contact at the same time.

Before next Friday, aim to have one reporting path that staff can explain and the response owner can account for. The practical outcome is a safe pause, a verified business decision and a report that reaches someone able to act.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
