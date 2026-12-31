---
title: "Give readers and remediators the access they need"
description: "Separate finding review, Defender plan management and workload repair, then verify the operator’s effective access at the right scope."
pubDate: 2027-01-06T11:00:00-05:00
language: en-CA
category: cloud-security
tags: ["defender-for-cloud", "azure", "identity", "governance"]
translationKey: defender-for-cloud-series-10-access-by-task
draft: false
---

*Episode 10 of the series Cloud Security – Microsoft Defender*

[View the series](/series/cloud-security-microsoft-defender)

Someone needs to review a recommendation. Someone else needs to change the affected resource. Giving both people Owner makes the access problem disappear from the ticket, but leaves you with a much larger permission problem.

Start with the task and its scope. Reading a finding, changing a Defender plan and repairing a workload are three different jobs. A useful access review shows who can do each job and why that access is necessary.

![Official Azure example showing Alain’s current role assignments, group assignment and a condition link at example-group.](/images/series/defender-for-cloud/episode-10-access-assignments.png)

*Source: [Microsoft Learn, list Azure role assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-list-portal). Documentation example, not my environment. The assignments shown illustrate how to inspect access; they are not a recommended Defender role set. English labels are retained.*

## Write the task before choosing the role

For this workshop, imagine the fictional Orders Demo service in one Azure resource group. Its security reviewer needs to inspect findings; its platform operator owns plan settings; its workload operator handles an agreed configuration repair. These are illustrative responsibilities, not three mandatory teams or an account of a deployment.

Use the [Defender for Cloud permissions table](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions) as the starting point:

| Task | Documented access distinction |
| --- | --- |
| View alerts and recommendations | Reader or Security Reader can view them |
| Enable or disable Azure-managed Defender plans | Security Admin, subscription Contributor or subscription Owner can do this |
| Apply a resource recommendation using Fix | Resource-group Contributor or Owner can do this; Security Admin alone cannot |

The reference also says Owner is required to enable all capabilities of a plan, and extension requirements vary. A successful plan toggle therefore does not establish that every monitoring component is configured. Check the specific plan before allocating additional rights.

Read the [built-in Security role definitions](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security) when a role name hides the detail. Security Reader provides observation; Security Admin adds security-management actions. Neither name is a general instruction to modify application resources. Evaluate the permissions needed by the actual repair, including any service-specific access, rather than treating the table as a complete authorization design for every recommendation.

## Scope is part of the permission

The [Azure RBAC scope model](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) runs from management group through subscription and resource group to resource. Child scopes inherit parent assignments. A narrow assignment does not cancel broader access already inherited from above.

For Orders Demo, record the resource ID beside the task. “Contributor on Orders Demo” is ambiguous if one person means its resource group and another means the subscription containing several services. The same role name at those scopes carries a different exposure.

A practical worksheet needs five columns: identity, task, exact scope, existing effective assignments and proposed change. Add the owner who can remove temporary access. Leave the proposed change blank when existing access already covers the agreed task; an access review need not create another assignment.

## Inspect what the operator actually has

The documented [Check access procedure](https://learn.microsoft.com/en-us/azure/role-based-access-control/check-access) starts at the selected Azure resource, then Access control (IAM). Use Check access to find the relevant identity and inspect its assignments. The pane includes assignments at that scope and inherited to it; it does not list assignments at child scopes.

Repeat the review at the workload resource when the task depends on a more specific assignment. Record group-derived access, conditions and eligible assignments that matter to the operation. Do not copy a colleague’s role list as a substitute for checking the intended operator.

Listing assignments requires `Microsoft.Authorization/roleAssignments/read`, as documented in the [portal listing guide](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-list-portal). The guide also identifies an Azure Lighthouse visibility limitation: delegated service-provider assignments are not shown in this view. A partial list needs a recorded limitation, not a conclusion that no other access exists.

The proposed verification is deliberately small. The reviewer should be able to inspect the agreed findings. The workload operator should be able to perform the authorized repair at its target scope. A person assigned only the read role should not gain the repair capability through that assignment. Check additional inherited access before interpreting an unexpected success. No access attempt or resource change was performed for this article.

## Do not mix the two plan-management routes

The [Defender portal plan-management experience](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-portal/manage-plans-defender-portal) is in **preview** and supports Azure commercial environments. It documents Microsoft Entra Global Administrator or Security Administrator, or the Defender unified RBAC permission Core security settings (Manage). These are a different authorization route from the Azure RBAC Security Admin role above.

Treat moving plan management as a separate change. The documentation explains Defender workload unit (DWU) billing and warns that resource-level plan configurations are not preserved on transfer. Do not transfer a shared environment merely to match a permissions exercise. Confirm the management route and its current requirements first; this article proposes no plan enablement or billable deployment.

Before next Wednesday, complete the worksheet for one recommendation. Have the responsible owners review the smallest sufficient access and the evidence expected after the repair. Keep any unverified capability visible. Next, we will examine what a Defender policy assignment can change, which is another reason to distinguish the person reviewing the finding from the identity making the change.

Cheers,  
**Marcos Nogueira**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
