---
title: "Modelos de saúde do Azure Monitor: tornar o grafo de dependências explicável em termos de impacto empresarial"
description: "Um painel de infraestrutura pode estar verde enquanto uma percurso do cliente está interrompida."
pubDate: "2026-11-17T18:35:00+00:00"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "operations"
tags: ["azure-monitor", "observability", "reliability", "bicep"]
translationKey: "azure-monitor-health-models-business-impact"
draft: false
---

![Exemplo Microsoft de um grafo de estado no Azure Monitor](/assets/images/news-catchup-20261206/monitor-health.pt.svg)

Exemplo da documentação Microsoft. A captura mais antiga ainda mostra Preview; o anúncio de disponibilidade geral de novembro está ligado abaixo. [Fonte](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/overview)

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Um painel de infraestrutura pode estar verde enquanto uma percurso do cliente está interrompida. Os modelos de saúde são úteis quando ajudam a explicar essa lacuna, ligando os componentes que monitoriza aos serviços que as pessoas estão a tentar utilizar.

O anúncio [Azure Ignite](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/) da Microsoft, em 17 de novembro, anunciou a disponibilidade geral dos modelos de saúde do Azure Monitor. Este ponto de situação concentra-se em como avaliar essa capacidade. O [resumo atual](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/overview) descreve as entidades, os sinais de monitorização e as relações de dependência que se acumulam na saúde da carga de trabalho.

## Comece com um percurso, não com toda a subscrição

Escolha um resultado que seja relevante, como uma submissão de encomenda ilustrativa. Identifique as dependências de API, fila e base de dados envolvidas. De seguida, pergunte qual a evidência que estabelece que cada dependência pode cumprir a sua função.

O facto de um recurso estar disponível não significa necessariamente que a sua função de aplicação esteja saudável. Do mesmo modo, uma breve métrica ruidosa não deve declarar automaticamente que todo o serviço empresarial está indisponível. O modelo precisa de um significado explícito para condições saudáveis, em falha e desconhecidas.

Registe esse significado com o responsável pelo serviço antes de adicionar mais recursos. É mais fácil rever um pequeno grafo com decisões claras do que um grafo grande cujas cores ninguém consegue explicar.

## Reveja o que a descoberta realmente cria

As [Perguntas Frequentes](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/health-models-faq) explicam que a descoberta é determinista e que as regras sobrepostas podem criar entidades duplicadas. A criação automática das entidades necessita, portanto, de uma etapa de revisão.

Para o modelo inicial, compare as entidades e relações descobertas com as dependências reais da aplicação. Verifique a existência de componentes externos em falta, representações duplicadas e ligações que implicam uma dependência onde ela não existe. Mantenha os nós empresariais lógicos separados das suposições sobre a saúde dos recursos físicos.

Um exercício de validação útil pergunta o que o grafo mostraria se a fila parasse de drenar enquanto a API ainda respondesse aos pedidos. Se o serviço permanecer verde indefinidamente, os sinais ou a sua interpretação precisam de ser ajustados. Este é um exercício proposto, não uma injeção de falhas realizada para este artigo.

## Torne o modelo um ativo operacional

As [diretrizes Well-Architected](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/azure-monitor-health-models) apoiam o tratamento da modelação de saúde como parte da arquitetura e do design operacional da carga de trabalho. Atribua a cada modelo um responsável, um processo de revisão e uma razão para cada alerta.

Onde o modelo é mantido como código, reveja as alterações aos sinais e relações em conjunto com as alterações à aplicação. Uma implementação que introduza uma nova dependência deve provocar uma revisão do modelo de saúde; caso contrário, o grafo descreve gradualmente uma versão anterior do serviço.

A documentação das Perguntas Frequentes refere a faturação para os sinais de métrica e registo configurados, com tratamento diferente para a Saúde do Recurso e para os sinais desativados. Verifique a tarifação atual para a configuração pretendida, incluindo a recolha de telemetria subjacente. Não assuma que um grafo mais rico não tem custos operacionais.

O sucesso é um técnico de resposta que consegue identificar o percurso afetada, compreender a evidência e escolher uma ação adequada. Meça essa utilidade durante um exercício antes de expandir o modelo por toda a infraestrutura.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
