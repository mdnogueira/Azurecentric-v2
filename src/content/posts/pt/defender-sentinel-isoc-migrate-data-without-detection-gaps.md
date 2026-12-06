---
title: "Defender e Sentinel ISOC: reduzir a ingestão duplicada sem perder deteções"
description: "Uma fatura de ingestão mais baixa é um mau resultado se uma deteção perder silenciosamente os seus dados."
pubDate: "2026-11-17"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "siem-xdr"
tags: ["microsoft-defender-xdr", "microsoft-sentinel", "security-operations", "preview"]
translationKey: "defender-sentinel-isoc-migrate-data-without-detection-gaps"
draft: false
---

![Anúncio Microsoft Ignite: SOC integrado no portal Defender](/assets/images/news-catchup-20261206/isoc.pt.svg)

Captura de demonstração da Microsoft no anúncio Ignite; não representa o ambiente nem resultados do Marcos. [Fonte](https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/ignite-2026-whats-new-in-microsoft-defender--sentinel/4569975)

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Uma fatura de ingestão mais baixa é um mau resultado se uma deteção perder silenciosamente os seus dados. As alterações de novembro ao Defender e ao Sentinel tornam a revisão das dependências de conteúdo mais importante, e não menos.

O [anúncio do ISOC de 17 de novembro](https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/ignite-2026-whats-new-in-microsoft-defender--sentinel/4569975) descreve capacidades principais com disponibilidade geral, juntamente com uma pré-visualização expandida. Para uma implementação Sentinel existente, a migração merece uma revisão própria. Não trata todo o anúncio como um conjunto único de funcionalidades com disponibilidade geral.

## Confirmar a que o seu inquilino tem direito

O [resumo do ISOC](https://learn.microsoft.com/en-us/defender-xdr/unified-security-operations-overview) lista os clientes elegíveis do Defender Suite, Microsoft 365 E5 e E7, bem como os requisitos de espaço de trabalho e subscrição do Azure para as capacidades relevantes. Os clientes existentes do Sentinel não são movidos automaticamente.

Existe uma discrepância importante na documentação que deve ser resolvida antes da definição do orçamento: o anúncio descreve 90 dias de retenção de dados do Defender integrada em pré-visualização, enquanto o resumo atualmente refere 30 dias durante esta fase. Não selecione nenhuma destas valores como um direito universal. Confirme a oferta atual e a retenção efetiva para o seu inquilino, e conserve essa evidência com o desenho.

O [guia de transição](https://learn.microsoft.com/en-us/azure/sentinel/transition-existing-sentinel-deployment) também identifica os limites da pré-visualização. Uma licença elegível não é prova de que cada capacidade, arranjo de espaço de trabalho ou ferramenta de migração seja suportada para a sua configuração.

## Inventariar o conteúdo pela sua dependência de dados

Antes de alterar a ingestão, liste as regras de análise, consultas de caça, painéis, automações, controlos de acesso e transformações que utilizam cada tabela afetada. Inclua o conteúdo mantido fora da equipa que está a fazer a alteração.

As [orientações de migração de otimização do SOC](https://learn.microsoft.com/en-us/azure/sentinel/transition-soc-optimization-recommendations) exigem a validação tabela a tabela e advertem contra a interrupção da ingestão antes de o conteúdo dependente ser atualizado. A sua ação no espaço de trabalho pode afetar várias tabelas do Defender suportadas em conjunto, com exceções de retenção documentadas.

Para uma deteção ilustrativa que junta a atividade de endpoint com o contexto de identidade, compare as entidades, o temporização e as ações a jusante da proposta de substituição. Texto de consulta semelhante não é suficiente. Uma automação pode depender de um campo de alerta ou de um identificador que muda durante a migração.

## Comparar os resultados enquanto o caminho antigo ainda funciona

Planeie um período de validação controlado. Compare as deteções antigas e propostas contra eventos representativos, tenha em conta os alertas duplicados e confirme como os analistas distinguem a saída de validação dos incidentes que exigem ação.

A aceitação deve abranger resultados em falta, bem como extras. Uma fila mais silenciosa pode refletir uma redução da duplicação, um calendário diferente ou um ponto cego. Investigue a causa antes de a considerar uma melhoria.

Registe as definições de ingestão originais e as condições para reverter a alteração. Mantenha os dados históricos retidos e as decisões de recolha futuras distintos; parar um caminho de dados não responde a todos os requisitos de retenção.

Os custos podem incluir licenças, ingestão adicional, retenção e automação. Utilize a configuração real do inquilino e as orientações de faturação atuais em vez de multiplicar uma oferta de retenção anunciada para uma afirmação de poupança.

Nenhuma ingestão foi desativada para este artigo. O próximo passo proposto é um inventário de dependências e um plano de validação delimitado. Reduza a recolha duplicada apenas depois de as pessoas responsáveis pelas deteções poderem demonstrar que as suas coberturas e fluxos de trabalho de resposta continuam a funcionar.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
