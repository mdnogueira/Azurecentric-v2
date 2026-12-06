---
title: "Logic Apps HL7 tem disponibilidade geral; a pré-visualização MLLP exige uma decisão de migração separada"
description: "Uma interface de saúde tem de transmitir uma mensagem e interpretá-la corretamente."
pubDate: "2026-11-17"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "integration"
tags: ["azure-logic-apps", "integration", "hl7", "hybrid"]
translationKey: "logic-apps-hl7-ga-mllp-preview-boundary"
draft: false
---

![Diagrama Microsoft de descodificação e codificação HL7 no Logic Apps](/assets/images/news-catchup-20261206/logic-hl7.pt.svg)

Diagrama Microsoft do processamento HL7, com o seu exemplo sintético. [Fonte](https://techcommunity.microsoft.com/blog/integrationsonazureblog/announcing-hl7-general-availability-and-mllp-connector-public-preview-in-azure-l/4574174)

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Uma interface de saúde tem de transmitir uma mensagem e interpretá-la corretamente. Estes são trabalhos diferentes, e o anúncio das Logic Apps de novembro atribui-lhes estatutos de lançamento distintos.

A Microsoft [anunciou a disponibilidade geral do HL7 e a pré-visualização pública do MLLP em 17 de novembro](https://techcommunity.microsoft.com/blog/integrationsonazureblog/announcing-hl7-general-availability-and-mllp-connector-public-preview-in-azure-l/4574174). As operações de Codificação e Descodificação HL7 estão com disponibilidade geral para o Logic Apps Standard. O MLLP está em pré-visualização para fluxos de trabalho Standard utilizando a opção de implementação híbrida. 

## Um analisador não substitui a interface

O [guia de integração atual](https://learn.microsoft.com/en-us/azure/logic-apps/connectors/integrate-healthcare-systems) explica as operações HL7 e MLLP e a sua utilização nos fluxos de trabalho Standard. Codificar ou descodificar uma mensagem é apenas parte do contrato de serviço completo.

Para uma interface ilustrativa de resultados laboratoriais, liste as versões de mensagem do emissor, segmentos personalizados, acknowledgments esperados e comportamento de tentativas. Em seguida, mapeie cada requisito para o fluxo de trabalho candidato. Utilize mensagens sintéticas que representem as formas reais sem expor informações dos pacientes.

Não confunda a descodificação bem-sucedida com uma troca clínica bem-sucedida. Um sistema a jusante pode rejeitar o resultado, falhar após o processamento ou receber uma tentativa de reenvio se o emissor tiver perdido um acknowledgment. Cada caso exige um resultado explícito.

## Mantenha a elegibilidade do transporte no design

O anúncio coloca o ouvinte MLLP na rota de implementação híbrida. Não estabelece um ouvinte TCP de uso geral em todas as configurações de Logic Apps alojadas no Azure.

Reveja a infraestrutura Kubernetes compatível com Azure Arc, o acesso à rede, os certificados, onde aplicável, a monitorização e a responsabilidade operacional em conformidade com as orientações de implementação atuais. Uma equipa que adota um conector também precisa de uma equipa capaz de operar o runtime subjacente.

O documento do anúncio indica limites de versão e esquema, incluindo restrições relacionadas com acknowledgments e comportamento específico de parceiros. Compare esses dados com o inventário real das interfaces antes de assumir que uma configuração BizTalk pode ser transferida sem alterações.

## Valide falhas e duplicados

Construa um catálogo de testes em torno de uma mensagem comum, uma mensagem malformada, um segmento inesperado, uma dependência em falta e um identificador de mensagem repetido. Registe onde cada falha é visível e se o emissor recebe o acknowledgment pretendido.

Acordem sobre o que acontece se o fluxo de trabalho processar uma mensagem, mas o acknowledgment se perder. O objetivo é uma troca recuperável com um tratamento de duplicados conhecido, e não uma demonstração de que o caminho feliz funciona apenas uma vez.

Utilize um ambiente de validação paralelo que não possa entregar acidentalmente o mesmo evento clínico na produção duas vezes. Ao preparar a transição, identifiquem quem interrompe a rota antiga, quem verifica as filas e quem autoriza a nova rota a transportar tráfego em produção.

Orçamente o alojamento do Logic Apps Standard, a conta de integração, onde necessário, infraestrutura híbrida, monitorização e conectividade. A disponibilidade geral do processamento de mensagens não remove esses custos, e o transporte em pré-visualização exige uma decisão de suporte separada.

Nenhuma interface de saúde foi implementada ou testada para este artigo. O próximo passo proposto é uma revisão de requisitos e mensagens sintéticas com os responsáveis pela aplicação. Isto fornece a evidência necessária para julgar se os novos blocos de construção se adequam à interface que realmente possuem.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
