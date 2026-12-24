---
title: "Novos detetores do GitHub: distinga alertas de bloqueio de push"
slug: github-crowdstrike-godaddy-alerts-push-protection
description: "A deteção de CrowdStrike e GoDaddy difere dos sete novos padrões de bloqueio. Verifique capacidades, responsáveis e licenças."
pubDate: 2026-12-23T18:35:45Z
language: pt-PT
category: cloud-security
tags: ["github", "secret-scanning", "crowdstrike", "godaddy", "devsecops"]
translationKey: github-crowdstrike-godaddy-alerts-push-protection
draft: false
---

![Três novos padrões de alerta e sete padrões acrescentados às predefinições de proteção de push. A proteção tem de estar ativa.](/images/news/detector-change-ledger-pt.svg)

*Resumo editorial do [anúncio do GitHub](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/), não um ecrã do produto.*

A atualização mais recente da deteção de segredos do GitHub contém duas alterações distintas: novos padrões de alerta do CrowdStrike e do GoDaddy e o alargamento do bloqueio predefinido de push a sete outros padrões. Mantenha as listas separadas ao atualizar os controlos dos repositórios.

A distinção altera a resposta. Uma equipa que utiliza CrowdStrike ou GoDaddy precisa de um responsável pelos alertas. Não deve dizer aos programadores que estes três novos padrões passarão a ser bloqueados no push: a [referência atual dos padrões](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns) indica **ausência de proteção de push e de verificação de validade nos três casos**.

| Novo padrão detetado | Proteção de push | Verificação de validade |
| --- | --- | --- |
| `crowdstrike_cid` | Não | Não |
| `crowdstrike_falcon` | Não | Não |
| `godaddy_personal_access_token` | Não | Não |

## A alteração separada da proteção de push

A [atualização](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/) acrescenta estes padrões às predefinições **quando a proteção de push está ativa**:

| Fornecedor | Padrão |
| --- | --- |
| Buildkite | `buildkite_user_access_token` |
| Cloudflare | `cloudflare_access_service_token` |
| Docker | `docker_swarm_unlock_key` |
| Firebase | `firebase_cloud_messaging_server_key` |
| Flickr | `flickr_api_key` |
| GitLab | `gitlab_pipeline_trigger_token` |
| Siemens | `siemens_code_token` |

Esta é uma alteração dos padrões, não uma prova de que o controlo está ativo em todos os repositórios. O [guia da proteção de push](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) distingue a ativação ao nível do repositório da proteção predefinida do utilizador para repositórios públicos no GitHub.com. Verifique as definições efetivas e as permissões de bypass. Na proteção de repositórios, os utilizadores com escrita podem ultrapassar o bloqueio mediante justificação por predefinição; o bypass delegado pode restringir essa decisão.

Registe quais destes padrões são relevantes para as suas ferramentas. Uma descrição da política que diga apenas «deteção de segredos ativa» esconde a diferença entre detetar após a exposição e prevenir no momento do push. Um push aceite também não comprova a ausência de credenciais: o GitHub limita a proteção às versões de tokens que consegue identificar com confiança.

## Encaminhe o alerta para quem o pode tratar

Num repositório ligado ao Azure, identifique o responsável pelo serviço antes de surgir um alerta. Uma integração de DNS e uma integração de segurança de endpoints podem pertencer a equipas diferentes, mesmo que as configurações estejam no mesmo repositório. São dependências ilustrativas, não afirmações de que o anúncio cria uma integração com o Azure.

Inclua o identificador do padrão, a localização no repositório e o responsável no registo de resposta. Evite copiar o valor encontrado para um pedido de suporte ou uma conversa. Uma correspondência de padrão não comprova que o valor continua utilizável, e a ausência de verificação de validade não o torna inofensivo. Confirme o que representa o elemento detetado e siga a resposta documentada pelo emissor; não trate todos os identificadores como segredos de API equivalentes que se podem rodar.

Para uma credencial exposta, as [orientações de correção do GitHub](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) indicam revogação, substituição e atualização dos serviços dependentes. Apagar a linha do Git não invalida a credencial. Coordene a substituição quando a revogação possa interromper um serviço e analise uma possível utilização não autorizada antes de encerrar o incidente.

As [orientações de gestão de segredos da Microsoft](https://learn.microsoft.com/en-us/azure/security/fundamentals/secrets-best-practices) acrescentam o trabalho de continuidade: inventariar credenciais, mantê-las fora do código e dos resultados de implementação, obtê-las através de um armazenamento de segredos adequado e manter um processo de rotação. As identidades geridas podem reduzir as credenciais armazenadas quando a integração com o Azure as suporta; não substituem todas as credenciais de terceiros.

## Verifique as licenças antes de alargar a cobertura

A atualização é gratuita para repositórios públicos e está disponível para repositórios privados/internos de organizações com GitHub Secret Protection. A [utilização de licenças pagas](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security) é medida pelos contribuidores ativos únicos, com uma janela de atividade de 90 dias. Reveja os direitos de utilização e o consumo antes de ativar mais repositórios privados. Não se estabelece aqui um custo fixo por repositório ou correção.

A atualização está classificada como melhoria e não especifica um novo marco de disponibilidade geral/pré-visualização nem uma versão do Enterprise Server. Não foi executado qualquer teste de push, operação sobre credenciais no fornecedor ou implementação no Azure para este artigo. Uma próxima ação útil é atualizar o registo do controlo com o padrão exato, as suas capacidades efetivas e a pessoa responsável pela resposta.

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
