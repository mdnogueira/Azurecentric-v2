---
title: "Agentic autofix do GitHub: coloque em fila um lote que possa rever"
slug: github-agentic-autofix-batch-review
description: "Utilize o novo endpoint REST para até 25 alertas de code scanning, com as verificações de permissões, custos e revisão humana necessárias."
pubDate: 2026-12-16T19:42:21Z
language: pt-PT
category: cloud-security
tags: [github, code-scanning, agentic-autofix]
translationKey: github-agentic-autofix-batch-review
draft: false
---

![Uma folha de revisão de código com anotações junto a um tabuleiro de fichas de alertas; ilustração editorial conceptual.](/images/news/agentic-autofix-review-desk-pt.svg)

O GitHub permite agora enviar até 25 alertas de code scanning de um repositório para uma única sessão de agentic autofix através da API REST. Esta alteração elimina um passo manual de atribuição. Também torna mais importante a distinção entre pedir trabalho e aceitar uma correção: uma resposta HTTP `202` confirma que a sessão ficou em fila.

O [anúncio de 16 de dezembro](https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/) apresenta uma via pela API para o processo que já pode iniciar ao selecionar alertas e atribuí-los ao Copilot. A questão prática de adoção é como escolher um lote que possa ser revisto e verificar o que acontece depois.

## Comece por um lote com um responsável

O endpoint é `POST /repos/{owner}/{repo}/code-scanning/agentic-autofixes`. O campo obrigatório `alert_numbers` é uma lista com os números dos alertas que pretende atribuir à sessão. O máximo documentado é de 25, todos do mesmo repositório.

Um piloto razoável começaria por alguns alertas relacionados, em código que uma equipa conheça. Por exemplo, várias deteções em torno de uma função partilhada de tratamento de dados de entrada podem justificar a análise conjunta do código envolvente. Esta é uma proposta de organização do trabalho, e não uma garantia do GitHub de que alertas relacionados produzirão uma correção melhor. Não é obrigatório preencher as 25 posições.

Registe o repositório, os números dos alertas selecionados e a hora da atribuição. Assim, quem fizer a revisão terá contexto suficiente para relacionar o pedido com a sessão e o pull request posteriores. Evite transformar cada evento do analisador numa nova atribuição antes de medir o esforço de revisão e a utilização.

## Verifique os dois níveis de acesso

A [referência da API](https://docs.github.com/enterprise-cloud@latest/rest/code-scanning/code-scanning#send-code-scanning-alerts-to-agentic-autofix) exige acesso de escrita ao repositório e permissão para gerir alertas de code scanning. Os tokens de GitHub Apps e os personal access tokens com permissões granulares precisam de acesso de **escrita** a **Contents** e a **Code scanning alerts**. Copiar as permissões do endpoint anterior de autofix para um único alerta deixaria escapar esta diferença.

A funcionalidade também tem de estar ativada. Numa organização pertencente a uma empresa, a política empresarial permite que as organizações a configurem; a organização ativa-a depois, e os administradores dos repositórios podem excluí-los quando forem elegíveis. A autorização na política empresarial, por si só, não a ativa em todo o lado. A [documentação de acesso](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/managing-access-to-agentic-autofix-for-code-scanning) também indica que as organizações que utilizaram a pré-visualização pública têm de a ativar novamente.

Existe uma diferença de âmbito na disponibilidade que deve verificar antes da adoção. O anúncio da nova API refere clientes de GitHub Code Security e GitHub Advanced Security no GitHub Enterprise Cloud, incluindo residência de dados, e exclui o GitHub Enterprise Server. A documentação mais abrangente de agentic autofix também descreve repositórios públicos elegíveis no GitHub.com. Estas afirmações têm âmbitos diferentes; o anúncio desta API, por si só, não estabelece acesso para todos os repositórios públicos. Confirme a elegibilidade e a política do repositório pretendido. A documentação atual exclui repositórios pessoais de utilizadores geridos por Enterprise Managed Users.

A publicação está identificada como uma melhoria; não declara explicitamente uma nova fase de pré-visualização ou de disponibilidade geral para este endpoint.

## Acompanhe o trabalho depois da resposta

A referência da API define `202` como colocado em fila. Também documenta erros, incluindo `400`, `403`, `404`, `422` e `503`. Um `403` pode resultar de um repositório arquivado ou da falta de ativação de Advanced Security. Um `422` pode indicar uma falha de validação ou pedidos excessivos ao endpoint. Trate estas respostas como motivos para investigar; um ciclo de repetição incondicional pode gerar ainda mais ruído.

O agentic autofix investiga o código e prepara alterações propostas num pull request. A [validação documentada](https://docs.github.com/en/code-security/tutorials/manage-security-alerts/reviewing-agentic-autofix-pull-requests) é feita numa base de melhor esforço. A validação com CodeQL não consegue confirmar correções para consultas CodeQL personalizadas, para o conjunto de consultas security-extended ou para deteções de ferramentas de terceiros.

Leia a descrição do pull request e o registo da sessão e, depois, reveja todas as alterações. Reproduza o problema original quando possível, verifique o comportamento alterado e obtenha as aprovações habituais do repositório. Após a integração, verifique a análise seguinte e o estado do alerta. Uma sessão em fila, um pull request gerado, um teste aprovado e um alerta fechado respondem a perguntas diferentes.

## Associe um orçamento ao piloto

[O agentic autofix consome créditos de IA de Code Security e minutos de GitHub Actions](https://docs.github.com/en/code-security/concepts/code-scanning/autofix-for-code-scanning). Não é necessária uma licença do Copilot, mas isso não torna o trabalho gratuito. A [documentação de faturação](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security) explica que os créditos incluídos elegíveis são utilizados primeiro; a utilização seguinte é faturada por consumo, ou toda a utilização é faturada por consumo quando não existe uma franquia incluída. Os administradores de faturação devem verificar as franquias e definir um limite rígido de orçamento antes de uma ativação alargada.

Este artigo não apresenta um custo fixo por lote que tenha sido verificado. Compare o consumo observado e o tempo de revisão durante o piloto antes de alargar a automatização. A vantagem prática é ter uma forma repetível de pedir trabalho de correção, mantendo uma pessoa responsável pela sua aceitação.

*Ilustração: criação editorial original; não representa um ecrã do GitHub. A API não foi executada para este artigo e não são apresentados resultados de correção num repositório ou de faturação.*

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
