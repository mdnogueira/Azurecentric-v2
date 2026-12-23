---
title: "External ID branding preview: check the tenant-wide impact"
slug: entra-external-id-branding-preview-tenant-scope
description: "Review the External ID customization preview, tenant-wide scope, authentication boundaries, localization and costs before a pilot."
pubDate: 2026-12-17T20:34:41Z
language: en-CA
category: identity-access
tags: [microsoft-entra, external-id, identity]
translationKey: entra-external-id-branding-preview-tenant-scope
draft: false
---

![Microsoft’s example of verification-code entry in the modern External ID hosted authentication experience.](/images/news/entra-external-id-modern-sign-in.gif)

*Source: [Microsoft Entra announcement](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/external-id-unveils-new-advanced-branding-and-visual-customizations-for-hosted-a/4581492). Official demonstration, not my tenant or a test result.*

An application-specific sign-in theme sounds like a contained design change. In the new Microsoft Entra External ID customization preview, that assumption needs checking: **enabling the preview changes the modern authentication experience across the external tenant**, even when you assign particular branding customizations to individual applications.

Microsoft's [17 December announcement](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/external-id-unveils-new-advanced-branding-and-visual-customizations-for-hosted-a/4581492) brings together the Fluent experience, Basic and Advanced styling, custom HTML and JavaScript, and a redesigned branding themes interface. These expanded capabilities are **public preview**, not GA. The [current overview](https://learn.microsoft.com/en-us/entra/external-id/customization-overview) still gives **7 December 2026 as the scheduled preview date**. The announcement is new; that earlier documentation means we should not describe 17 December as a verified first-availability date.

## Decide the tenant boundary before the colour palette

The preview applies to **External ID external tenants**. It does not extend the new properties to tenant-wide company branding or to custom interfaces built with native authentication. Existing branding themes being GA for external tenants does not make these additional preview capabilities GA.

Microsoft documents an important split: application themes scope the customizations, while preview enablement affects the tenant's authentication experience. Federation flows are unsupported, administrator end-user experiences are only partially supported, and some screens may remain on the existing experience. A successful preview of one sign-in page cannot establish that every affected journey works.

A useful first pilot would therefore use an isolated external test tenant with representative applications and journeys. Before considering a production tenant, identify its applications, federation dependencies, languages, administrator journeys and recovery paths. If an unsupported flow is essential, treat that as a reason to hold the rollout.

## Choose the smallest customization that answers the need

Basic styling generates coordinated light and dark palettes from a brand colour. Advanced styling exposes supported design tokens for details such as typography, spacing and borders. Those options may be sufficient for a recognizable sign-in experience without owning a custom page.

The [modern experience documentation](https://learn.microsoft.com/en-us/entra/external-id/modern-authentication-experience) also describes separate assets for light and dark modes and supported guidance properties. Check both modes with your actual text and logos. Branding settings do not enable authentication methods or change the application's sign-up flow.

For this preview, custom CSS is not honoured. The [styling documentation](https://learn.microsoft.com/en-us/entra/external-id/styling) describes the supported token model. Do not copy an older company-branding CSS recipe into this experience and assume that it has the same contract.

![Microsoft’s demonstration of the redesigned branding theme configuration experience.](/images/news/entra-external-id-branding-themes.gif)

*Source: the same Microsoft announcement. The application selector configures theme assignment; it does not cancel the documented tenant-wide effect of enabling the preview.*

## A custom page adds responsibilities around authentication

[Custom HTML and JavaScript](https://learn.microsoft.com/en-us/entra/external-id/custom-html-javascript) require an enabled external-tenant preview and a configured custom domain. JavaScript must be hosted at an organization-controlled public HTTPS location. Keep the page's security policy intact.

Microsoft continues to own the credential fields, challenges and authentication actions. The documented HTML contract requires exactly one empty `sisuBox` container for Microsoft to render the sign-in experience. Your code owns the surrounding page and documented content areas. It must not intercept authentication controls or collect passwords, verification codes or tokens.

The documented UI events can help display relevant guidance or a progress indicator. They do not prove that authentication succeeded. Use the application's authentication response for that result. Keep sign-in usable if your script, an event or another external resource is unavailable.

That is a real maintenance commitment: script hosting, content changes, accessibility and failure behaviour need owners. Start with built-in branding if it meets the requirement; add custom code when the user benefit justifies that responsibility.

## Check languages, access and costs before the pilot

The new properties cannot currently be configured through the branding theme language pane in the admin centre. Microsoft points to the [Graph theme localization API](https://learn.microsoft.com/en-us/graph/api/resources/organizationalbrandingthemelocalization?view=graph-rest-beta) instead. That reference is **beta**, with production use explicitly unsupported. Include this limitation when deciding whether the preview is appropriate for a multilingual production service.

The [branding themes guide](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding-themes-apps) identifies Organizational Branding Administrator and Application Administrator permissions for configuring themes and applying them to applications. It says external tenants do not have the P1/P2 licence requirement described for workforce tenants. That is not a statement that the complete implementation is free.

[External ID pricing](https://azure.microsoft.com/en-us/pricing/details/microsoft-entra-external-id/) is based on monthly active users, with the first 50,000 MAUs of the core offering free; premium add-ons have separate terms. The [documented custom-domain setup](https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-custom-url-domain) also uses Azure Front Door Standard or Premium. Include that infrastructure, DNS and external script hosting in the cost review. No fixed total is established here.

For the pilot, record the tenant scope and intended journeys before enabling anything. Test keyboard use, mobile layouts, both colour modes, longer translated text, errors, recovery and missing external resources. Approve expansion only against observed results for the affected journeys. No tenant setting, Graph operation or sign-in test was executed for this article.

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
