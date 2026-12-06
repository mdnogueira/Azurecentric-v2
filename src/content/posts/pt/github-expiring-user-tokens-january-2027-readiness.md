---
title: "A alteração dos tokens do GitHub em janeiro: teste a atualização e a recuperação antes de registar a próxima aplicação"
description: "Uma nova integração do GitHub que funciona imediatamente após o início de sessão pode ainda falhar durante a sua primeira execução não assistida."
pubDate: "2026-12-04T22:59:55+00:00"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "identity-access"
tags: ["github", "oauth", "identity", "security"]
translationKey: "github-expiring-user-tokens-january-2027-readiness"
draft: false
---

![Ilustração da validade das credenciais: tokens de acesso e de renovação](/assets/images/news-catchup-20261206/github-tokens.pt.svg)

Ilustração editorial deste artigo; não é uma captura de produto.

Revisão retrospetiva. Anúncio original: 2026-12-04. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Uma nova integração do GitHub que funciona imediatamente após o início de sessão pode ainda falhar durante a sua primeira execução não assistida. Os tokens com data de expiração tornam a atualização, o armazenamento seguro e a recuperação parte da aplicação, e não um detalhe operacional posterior.

O [anúncio de 4 de dezembro do GitHub](https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/) indica que as novas Apps do GitHub e aplicações OAuth registadas irão exigir tokens de acesso de utilizador com data de expiração a partir de 5 de janeiro de 2027 no GitHub.com e GHE.com. Os tokens emitidos anteriormente não são afetados por esta alteração. Esta atualização é uma preparação para essa data futura de aplicação obrigatória.

## Identificar o token que a sua aplicação utiliza

Comece por registar o tipo de aplicação e o fluxo de autenticação. Um token de acesso de utilizador representa um contexto de autorização diferente de um token de instalação de App do GitHub ou de um token de acesso pessoal. Não aplique o anúncio referente a tokens de utilizador a todas as credenciais num repositório ou num parque de automação.

O [guia de renovação de tokens de GitHub Apps do GitHub](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/refreshing-user-access-tokens) documenta uma duração de oito horas para o token de acesso de utilizador e uma duração de seis meses para o token de renovação. Consulte a [documentação de autorização de aplicações OAuth](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) para o fluxo dessa aplicação. Mantenha as duas implementações distintas, em vez de assumir que um SDK as trata de forma idêntica.

Para um serviço de sincronização em segundo plano ilustrativo, identifique se o seu trabalho realmente requer uma autorização de utilizador. Esta é uma questão de design a responder com os requisitos de permissão da aplicação, e não um motivo para trocar um tipo de credencial por outro sem revisão.

## Testar além da primeira pedido bem-sucedida

Um exercício de aceitação útil inclui a autorização inicial, a expiração, a atualização, uma segunda atualização e o reinício da aplicação entre essas etapas. Deve também abranger uma autorização revogada e um token de renovação expirado ou rejeitado.

Verifique se a aplicação armazena as credenciais de substituição de forma segura e não retém os valores antigos em registos, relatórios de falhas ou saída de diagnóstico. Se vários processos puderem atualizar a mesma autorização, reveja como coordenam as atualizações. Uma condição de corrida que substitui o token utilizável pode ser difícil de reproduzir a partir de um teste de um único processo.

Quando a recuperação requer interação do utilizador, torne esse estado visível para um operador. Um trabalho não assistido não deve continuar a tentar novamente indefinidamente sem uma explicação clara do motivo pelo qual o acesso parou.

## Rever o tratamento dos callbacks separadamente

O GitHub também [anunciou a descontinuação dos fragmentos de URI de redirecionamento em 30 de novembro](https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/). Verifique esse aviso separado e a configuração do seu callback registado ao rever a autenticação. É uma revisão de compatibilidade adicional, e não um substituto para implementar a atualização.

Uma vida útil mais curta do token reduz uma janela de exposição; não torna as credenciais de atualização inofensivas nem estabelece que a aplicação tem as permissões adequadas. Reveja o acesso mínimo que a integração precisa e como a autorização é revogada quando é desativada.

Nenhum fluxo de autenticação foi executado para este artigo. Utilize uma aplicação de teste e dados não sensíveis para verificar o SDK e a configuração de alojamento antes de registar a próxima integração de produção. Inclua o custo de engenharia e operacional da recuperação, em vez de tratar a expiração do token como uma simples caixa de verificação de configuração.

O prazo útil é anterior à primeira falha de produção de longa duração: demonstre o ciclo de vida completo das credenciais antes que a nova aplicação dependa delas.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
