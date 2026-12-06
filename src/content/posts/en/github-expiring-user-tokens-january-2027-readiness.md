---
title: "GitHub's January token change: test refresh and recovery before registering the next app"
description: "A new GitHub integration that works immediately after sign-in can still fail during its first unattended run."
pubDate: "2026-12-04T22:59:55+00:00"
language: "en-CA"
updatedDate: "2026-12-06"
category: "identity-access"
tags: ["github", "oauth", "identity", "security"]
translationKey: "github-expiring-user-tokens-january-2027-readiness"
draft: false
---

![Credential expiry illustration: access-token and refresh-token lifetimes](/assets/images/news-catchup-20261206/github-tokens.en.svg)

Editorial illustration for this article; not a product screenshot.

Catch-up review. Original announcement: 2026-12-04. Prepared 6 December 2026; not breaking news.

A new GitHub integration that works immediately after sign-in can still fail during its first unattended run. Expiring tokens make refresh, secure storage and recovery part of the application rather than a later operational detail.

GitHub's [4 December announcement](https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/) says newly registered GitHub Apps and OAuth apps will require expiring user access tokens from 5 January 2027 on GitHub.com and GHE.com. Previously issued tokens are not affected by this change. This catch-up is preparation for that future enforcement date.

## Identify the token your application uses

Start by recording the application type and authentication flow. A user access token represents a different authorization context from a GitHub App installation token or a personal access token. Do not apply a user-token announcement to every credential in a repository or automation estate.

The [GitHub App refresh guide](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/refreshing-user-access-tokens) documents an eight-hour user access-token lifetime and a six-month refresh-token lifetime. Check the [OAuth app authorization documentation](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) for that application's flow. Keep the two implementations distinct rather than assuming an SDK treats them identically.

For an illustrative background synchronization service, identify whether its work actually requires a user grant. That is a design question to answer with the application's permission requirements, not a reason to exchange one credential type for another without review.

## Test beyond the first successful request

A useful acceptance exercise includes initial authorization, expiry, refresh, a second refresh and restart of the application between those steps. It should also cover a revoked grant and an expired or rejected refresh token.

Verify that the application stores replacement credentials safely and does not retain the old values in logs, crash reports or diagnostic output. If several workers can refresh the same grant, review how they coordinate updates. A race that overwrites the usable token can be difficult to reproduce from a single-process test.

When recovery requires user interaction, make that state visible to an operator. An unattended job should not continue retrying indefinitely without a clear account of why access has stopped.

## Review callback handling separately

GitHub also [announced redirect-URI fragment deprecation on 30 November](https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/). Check that separate notice and your registered callback configuration while reviewing authentication. It is an additional compatibility review, not a substitute for implementing refresh.

Shorter token life reduces one exposure window; it does not make refresh credentials harmless or establish that the app has appropriate permissions. Review the minimum access the integration needs and how authorization is revoked when it is retired.

No authentication flow was executed for this article. Use a test app and non-sensitive data to verify the SDK and hosting configuration before registering the next production integration. Include the engineering and operational cost of recovery, rather than treating token expiration as a configuration checkbox.

The useful deadline is earlier than the first long-running production failure: demonstrate the complete credential lifecycle before the new app depends on it.

Cheers,

**Marcos Nogueira**

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdnoga/)
