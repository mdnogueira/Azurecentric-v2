---
title: "December Entra updates: separate agent identity, tool access and recovery"
description: "Review the December Entra roundup with precise GA and preview boundaries, remote MCP limits, tenant-governance prerequisites and identity recovery costs."
pubDate: "2026-12-05T00:13:43+00:00"
language: "en-CA"
category: "cloud-security"
tags: ["microsoft-entra", "identity", "ai-agents", "cloud-security"]
translationKey: "entra-december-agent-access-decisions"
draft: false
---

Microsoft’s December security roundup brings several Entra decisions into the same conversation: identify an agent, control its tool connections, govern tenant changes, and recover supported identity configuration. The practical starting point is to separate those decisions before treating them as one agent-security deployment.

The [roundup published on 3 December](https://www.microsoft.com/en-us/security/blog/2026/12/03/whats-new-in-microsoft-security-december-2026/) revisits capabilities introduced at Ignite. It is a new summary, not evidence that every feature first shipped today. Its Entra section highlights local-agent identity, the MCP firewall, Tenant Governance and Backup and Recovery Premium. Their availability and operating boundaries differ.

![Four separate decisions: who is acting, which tool connection is allowed, which tenant change is acceptable, and what can be recovered. Each needs its own evidence.](/images/news/entra-december-decisions-en.svg)

*An editorial decision map, not a product screenshot or the results of an executed test.*

## Distinguish the agent from its user

The [Agent ID release notes](https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id) describe the core platform as generally available, while local-agent authentication is in preview. Avoid calling the entire platform a preview because a particular local-agent capability is still being evaluated. The roundup names GitHub Copilot CLI and Claude Code as starting examples for discovered local agents; that is not a promise of universal agent coverage.

The current [local-agent authentication guide](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent) documents a public-client flow using authorization code with PKCE. It requires a suitable tenant and client configuration, and does not use a client secret for that flow. Microsoft states that this preview has no service-level agreement and is not recommended for production workloads. Discovery and an identity entry alone do not prove that an existing application uses that authentication path.

For a pilot, ask the application owner to identify the agent, user, requested API permissions and observed authorization outcome separately. A distinct identity helps make the access conversation more precise; it does not demonstrate that every inherited permission has been removed. Keep an owner and an agreed method for disabling access in the review record.

There is also a licensing boundary. Microsoft’s [Agent ID overview](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) distinguishes access to the identity platform from extending Entra security features to agents, which requires Microsoft Agent 365. Check the applicable user entitlements and product terms before assuming that an existing Entra licence covers the whole design.

## Check the connection the MCP firewall can inspect

The [Global Secure Access MCP firewall](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-mcp-firewall) is in preview. It inspects supported remote MCP traffic over streamable HTTP and Server-Sent Events. Local servers, stdio and JSON-RPC batches are outside its documented inspection scope. Prerequisites include Entra Internet Access licensing, the Global Secure Access client, appropriate device join state, administrator roles and TLS inspection. A policy must be linked to a security profile and enforced through Conditional Access.

That boundary matters for a developer workstation using both a remote service and a local helper. A policy affecting the remote connection does not establish control over the local helper. Map the actual transport and route before deciding what evidence a successful pilot needs.

The [TLS inspection guidance](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-transport-layer-security) adds certificate trust, inspection-policy and traffic-forwarding considerations. It also asks organizations to establish and communicate their TLS policy before enabling inspection on user traffic. Treat that as a managed networking change with compatibility and operational review, rather than a checkbox in an agent inventory.

A useful pilot record would name one remote server, one permitted operation, one operation intended to be blocked, the assigned users, and the logs needed to verify both outcomes. This is a proposed test design, not an executed test. Do not copy a tenant-wide default block into production merely to see whether it works.

## Separate prevention from drift monitoring

Entra [resource policy](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/resource-policy-overview), in preview, evaluates matching Microsoft Graph requests for supported resource types and actions. Its observation mode, `doNotEnforce`, records evaluation without blocking through that assignment; another enforced assignment can still block the request. Assigning a policy does not scan or remediate all existing resources.

By contrast, [configuration management](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/configuration-management) uses baselines, snapshots and monitors to examine configuration and drift. The underlying Tenant Configuration Management APIs are generally available; templates, deployments and cross-tenant monitors have preview distinctions. A governed tenant needs an active relationship and the relevant access. Monitoring a baseline and deploying it are separate operations.

The [service-permissions guide](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/how-to-set-up-permissions-tenant-monitoring) distinguishes application permissions used for snapshots and monitors from delegated write permissions used for deployments. Missing permissions can leave operations incomplete or failed. Review the selected workload and operation rather than assuming a governance relationship grants all necessary access.

| Decision | Evidence to request before expansion |
| --- | --- |
| Identify an agent | Intended identity, user context, permissions and accountable owner |
| Restrict a remote tool operation | Supported transport, routed traffic and observed allow/block results |
| Prevent a tenant change | Supported request, assignment mode and evaluation evidence |
| Detect configuration drift | Baseline scope, permissions and completed monitor results |
| Recover identity configuration | Supported properties, available recovery points and cost basis |

For costs, the [Tenant Governance licensing guide](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/licensing) says most resource-policy preview operations require the Entra ID Governance service plan; P1 or P2 alone is insufficient. Configuration monitoring and snapshots have capacity entitlements. Check the intended operations and administrators, not simply the number of users in every tenant.

## Price recovery against what it restores

The [Backup and Recovery plan comparison](https://learn.microsoft.com/en-us/entra/backup/backup-recovery-plans) lists Premium as a preview, off by default and enabled through Microsoft 365. It provides up to 30 days of daily backups, accumulated over time. It covers the same supported object types as Standard. Premium requires a tenant with a SharePoint licence or an offering that includes it; it does not require Entra ID P1 or P2.

The [published Premium price](https://learn.microsoft.com/en-us/entra/backup/backup-recovery-premium-pricing) is **USD 0.025 per protected object per month**, billed through Microsoft 365 Backup. For an illustrative constant count of 10,000 protected objects over a full month, the planning estimate is USD 250. Actual charges depend on billed usage. This is an example, not a quotation for your tenant.

Read the [supported objects and recoverable properties](https://learn.microsoft.com/en-us/entra/backup/scope-supported-objects-limitations) before treating retention as a recovery guarantee. Recovery covers defined properties, not universal object rollback. Agent ID coverage follows the underlying directory object types and their supported properties. A longer history does not prove that every relationship, credential or application dependency can be restored.

## Adopt one bounded decision at a time

For an illustrative organization evaluating a local coding agent, the first useful deliverable is a short scope record: the agent and owner, APIs and remote MCP servers it needs, local tools outside network inspection, and the evidence required before expansion. Add a separate tenant-governance and recovery decision if those capabilities solve an identified need.

A suggested exercise is to review that record with identity, endpoint, networking and application owners. Mark each dependency as verified, unsupported or still unknown. Agree the next authorized pilot, its rollback plan and the person who will review the results. No tenant setting, identity, network policy or backup plan was changed, and no exercise was executed for this article.

The proposed adoption approach is deliberately incremental: use each capability for its documented job, keep preview limitations visible, and require evidence at the handoff between teams. A combined announcement can help start the discussion. A combined assumption about coverage, licensing or recoverability cannot finish it.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
