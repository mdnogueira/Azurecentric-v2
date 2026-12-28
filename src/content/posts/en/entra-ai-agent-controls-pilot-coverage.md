---
title: "Entra’s AI access guide: prove the agent-control boundary before rollout"
slug: entra-ai-agent-controls-pilot-coverage
description: "Microsoft’s new guidance connects discovery and agent controls. Check the MCP preview, Copilot Studio coverage and licensing before a pilot."
pubDate: 2026-12-28T16:00:00.083Z
language: en-CA
category: cloud-security
tags: ["microsoft-entra", "global-secure-access", "ai-security", "mcp", "identity"]
translationKey: entra-ai-agent-controls-pilot-coverage
draft: false
---

![Microsoft Learn screenshot of the discovered agent details pane with the Users tab selected.](/images/news/entra-agent-discovery-users.png)

*Microsoft documentation example: the Users tab links discovered agent activity to its user. This is Microsoft’s sample environment, not a deployment shown by Marcos. [Source: Microsoft Learn](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-ai-agent-discovery).*

Before giving an AI agent access to another service, establish which requests your security controls can actually inspect. Microsoft’s [28 December Entra how-to](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/holiday-how-to-part-3-secure-access-to-ai-apps-and-agents-in-2027-with-microsoft/4583090) brings discovery, data protection and agent-specific network rules into one practical scenario. Its useful lesson is to start with a small, observable access boundary.

This is newly published guidance, not an announcement that every capability launched today. Several features it discusses remain in preview. For a first pilot, separate local agents, remote MCP servers and Copilot Studio traffic: their prerequisites and coverage differ.

## Start with the traffic you can see

[AI agent discovery](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-ai-agent-discovery), currently in preview, associates acquired network activity with users, devices and destinations. It does not inventory traffic that bypasses Global Secure Access. For local agents, the documented prerequisites include its client, the Internet Access traffic forwarding profile and TLS inspection.

Local agent **type** discovery is Windows-only. Microsoft lists Global Secure Access client 2.34.222.0 or later and Defender Antivirus platform 4.18.26090.9 or later, alongside the linked Defender prerequisites. Do not extend that support statement to every operating system because an agent runs there.

Use the inventory to choose one agent, one device and one destination for a pilot. Record the owner and the work that must continue to succeed. That gives you something concrete to verify when you tighten access.

## An approved server can still expose an unwanted tool

The [MCP firewall preview](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-mcp-firewall) can allow or block remote servers and individual tools, resources or prompt templates. That is a more useful decision than approving an entire server merely because one tool is needed.

For example, consider an illustrative service with separate lookup and deletion tools. A pilot could allow lookup and block deletion. This is a proposed test, not a configuration tested for this article. Use disposable data, confirm both outcomes and inspect the resulting traffic logs and Generative AI Insights.

For the documented client scenario, check the Internet Access licence, administrator roles, joined or hybrid-joined device, traffic forwarding and TLS inspection. Link the MCP policy to a security profile and apply the documented Conditional Access configuration.

The boundary matters: inspection covers streamable HTTP and Server-Sent Events to remote MCP servers. Local MCP servers, stdio and JSON-RPC batches are outside the documented inspection coverage. The documentation also warns that primitive details may not reappear in the rule UI; verify them through Microsoft Graph when necessary.

## Copilot Studio follows a different enforcement path

For [Copilot Studio agents](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-secure-web-ai-gateway-agents), enable forwarding in the Power Platform admin centre. Existing custom connectors must be edited and saved afterwards; newly created connectors inherit the setting. The prerequisites include the Global Secure Access Administrator and Power Platform Administrator roles, plus an environment with Dataverse.

Policies must be linked to the **Baseline profile**. Security profiles applied through Conditional Access are not currently supported for this agent path, and the documented network policies apply per tenant. Check that scope before changing a shared baseline.

Supported connectors also matter. The limitations exclude several paths, including Bing search, Dataverse and Azure SQL knowledge requests, specified custom tools and LLM requests. Do not report “the agent is protected” from one successful blocked request. Keep a record of covered and uncovered operations.

## Budget and verify before widening the pilot

[Microsoft’s licensing overview](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access) lists Internet Access as standalone or included in Entra Suite, with Entra ID P1 or P2 required for its use. Network controls for agents additionally require Microsoft Agent 365. A P1/P2 entitlement for Microsoft-services traffic is not the same as Internet Access coverage. Confirm the full licence combination and your agreement’s [current pricing](https://www.microsoft.com/en-us/security/microsoft-entra-pricing), rather than treating a preview or trial as a promise of free production use.

If the pilot also adds [prompt injection protection](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-ai-prompt-injection-protection), check its separate limits: text prompts in JSON-based apps, a 64,000-character limit with longer prompts truncated, and request blocking when scanning rate limits are reached. It does not inspect files. A policy being enabled does not establish that every AI interaction is covered.

Expand only after the allowed task still works, the disallowed task produces the expected evidence, and somebody owns exceptions and rollback. No tenant configuration, agent execution or policy test was performed for this article; these are verification steps for your environment.

Cheers,

**Marcos Nogueira**  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
