---
title: "GitHub acrescenta deteção de segredos OAuth da Anthropic e da Baseten"
slug: github-anthropic-baseten-oauth-secret-scanning
description: "Seis novos padrões de alerta, três predefinições de proteção de push da Anthropic e comunicação à Baseten: o que verificar nos repositórios."
pubDate: 2026-12-26T20:43:11Z
language: pt-PT
category: cloud-security
tags: ["github", "secret-scanning", "anthropic", "baseten", "devsecops"]
translationKey: github-anthropic-baseten-oauth-secret-scanning
draft: false
---

![Ilustração editorial de uma mão a retirar uma chave de um caderno de código.](/images/news/anthropic-baseten-credentials-editorial.webp)

*Ilustração editorial: mantenha as credenciais fora do código-fonte. Não é um ecrã do produto.*

Se a sua equipa utiliza OAuth da Anthropic ou Baseten, a [atualização da deteção de segredos do GitHub de 26 de dezembro](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/) justifica uma pequena alteração às verificações de segurança dos repositórios. Acrescenta seis padrões de alerta e alarga a proteção de push ativa aos três padrões OAuth da Anthropic. A Baseten também passa a integrar o programa de parceiros, que comunica ao emissor as chaves expostas publicamente.

Comece pelas credenciais que as aplicações realmente utilizam. «Anthropic suportada» é uma descrição demasiado vaga para um inventário: este anúncio identifica tokens de acesso OAuth, segredos de cliente e tokens de atualização. Não afirma que todos os formatos de credenciais da Anthropic recebem um novo controlo.

## O que será detetado e o que bloqueará um push?

A atualização lista estes novos padrões de alerta para os utilizadores:

| Fornecedor | Padrão |
| --- | --- |
| Anthropic | `anthropic_oauth_access_token` |
| Anthropic | `anthropic_oauth_client_secret` |
| Anthropic | `anthropic_oauth_refresh_token` |
| Baseten | `baseten_api_key` |
| LogicMonitor | `logicmonitor_scim_token` |
| STONE PAGAMENTOS S.A. | `transactional_prd_api_key` |

Os três padrões da Anthropic são acrescentados às predefinições de proteção de push **quando essa proteção está ativa**. A [referência atual dos padrões suportados](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns) confirma a proteção de push para os três, sem verificações de validade. Para os novos padrões da LogicMonitor e da Stone, não indica proteção de push nem verificações de validade. No momento da verificação, a referência ainda não continha uma entrada da Baseten; o anúncio confirma a nova deteção e a comunicação ao parceiro, mas não confirma capacidades adicionais.

Uma correspondência exige, por isso, investigação. Para os padrões OAuth da Anthropic, não espere por um resultado «ativo» de uma verificação de validade para decidir se deve responder. Identifique a aplicação emissora e o responsável pela credencial sem colar o segredo noutro pedido de suporte, registo ou conversa.

## Verifique o repositório antes de confiar na prevenção

Abra as definições de segurança do repositório relevante e confirme se a deteção de segredos e a proteção de push estão ativas ao nível do repositório. [O GitHub distingue](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) esta configuração da proteção predefinida do utilizador para repositórios públicos. A proteção pessoal de um programador não comprova que o repositório tenha os mesmos controlos ou registos de alerta.

Reveja quem pode ultrapassar um bloqueio. Por norma, os utilizadores com escrita no repositório podem fazê-lo mediante justificação; o bypass delegado permite restringir essa decisão. Verifique também a cobertura dos tokens: a proteção do GitHub abrange versões que consegue identificar com confiança. Um push aceite não garante a segurança de todos os formatos de credenciais.

Como exemplo ilustrativo, um repositório utilizado por uma aplicação alojada no Azure pode conter uma integração com a API da Baseten e outra com OAuth da Anthropic. Atribua as credenciais aos responsáveis efetivos pelos serviços. Esta atualização não justifica dizer à equipa que os seis novos padrões serão todos bloqueados antes de um commit chegar ao GitHub.

## Trate a notificação ao emissor como um mecanismo de resposta

Para chaves da Baseten expostas em repositórios públicos, o GitHub afirma que comunica a descoberta à Baseten para permitir a revogação ou rotação da chave. Essa afirmação não confirma que uma determinada chave já tenha sido invalidada. Os [alertas para parceiros](https://docs.github.com/en/code-security/concepts/secret-security/about-alerts) são enviados ao emissor; os alertas para utilizadores do repositório constituem um canal separado.

Perante uma exposição real, identifique os consumidores afetados, siga o processo de revogação ou substituição do emissor, atualize os serviços dependentes e investigue uma possível utilização indevida. [Remover uma credencial do Git](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret), por si só, não a revoga. Coordene a substituição quando uma alteração abrupta possa interromper uma carga de trabalho.

Para as equipas de Azure, o trabalho de continuidade mantém-se: conservar um inventário, manter os segredos fora do código e dos resultados de implementação e obtê-los a partir de um armazenamento de segredos adequado. As [orientações de gestão de segredos da Microsoft](https://learn.microsoft.com/en-us/azure/security/fundamentals/secrets-best-practices) também recomendam identidades geridas quando suportadas. Podem eliminar algumas credenciais de Azure armazenadas, mas não substituem automaticamente segredos OAuth de terceiros nem fazem a rotação de todas as chaves de API externas.

## Disponibilidade e verificação das licenças

O GitHub descreve a atualização como gratuita para repositórios públicos e disponível para repositórios privados/internos de organizações com GitHub Secret Protection. Verifique o plano e os direitos de utilização antes de alargar a cobertura privada. O [licenciamento de Secret Protection](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security) baseia-se nos contribuidores ativos únicos numa janela de atividade de 90 dias; não é uma taxa fixa por cada novo detetor.

O anúncio está classificado como melhoria e não especifica um novo marco de pré-visualização/disponibilidade geral nem uma versão do Enterprise Server. Não foi realizado qualquer teste de push, revogação de credenciais ou implementação no Azure para este artigo. O próximo passo útil é verificar, em modo de leitura, as definições dos repositórios e o inventário de credenciais, atribuindo depois um responsável a cada alerta relevante.

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
