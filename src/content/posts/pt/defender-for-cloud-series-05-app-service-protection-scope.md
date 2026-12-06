---
title: "Ativar o Defender for App Service: acordar âmbito, custo e resposta"
description: "Prepare uma alteração controlada do Defender for App Service: verifique âmbito, permissões, custos de computação, estado guardado e responsabilidade de investigação."
pubDate: "2026-12-07T11:00:00-05:00"
language: "pt-PT"
category: "cloud-security"
tags: ["defender-for-cloud", "azure-app-service", "cloud-security", "governance"]
translationKey: "defender-for-cloud-series-05-app-service-protection-scope"
draft: false
---

*Episódio 5 da série Cloud Security – Microsoft Defender*

[Ver a série](/pt/series/cloud-security-microsoft-defender)

A ativação do Defender for App Service deve terminar com um âmbito de proteção acordado, custos compreendidos e alguém preparado para investigar um alerta. O botão é apenas uma parte dessa passagem de responsabilidade. Antes de o alterar, decida que subscrição pretende abranger e que evidência irá guardar depois.

Este episódio percorre essa decisão com base no procedimento documentado da Microsoft para o portal. É um guia para preparar uma alteração autorizada, não o relato de uma implementação realizada aqui. A abordagem proposta consiste em tratar a ativação, a verificação da configuração e a preparação para investigar como critérios de aceitação separados.

![Uma subscrição contém dois planos do App Service com instâncias de computação ilustrativas. A ativação do Defender, a faturação da computação e a evidência de diagnóstico são decisões distintas.](/images/series/defender-for-cloud/episode-05-app-service-scope.pt.svg)

*Mapa de âmbito ilustrativo. As quantidades de instâncias explicam a unidade de faturação; não são um inventário nem uma proposta de preço.*

## Estabelecer o que a alteração abrange

O [tutorial de ativação](https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-app-service-plan) da Microsoft exige uma subscrição Azure com o Defender for Cloud ativado e um plano do App Service, em qualquer escalão. O procedimento ativa o plano do Defender na subscrição selecionada. Escolher uma aplicação Web noutra área do portal não limita essa alteração ao nível da subscrição à aplicação que estava a analisar.

Comece o registo da alteração com o ID e o nome da subscrição, os planos do App Service relevantes, os responsáveis pelas aplicações e a pessoa que aceita o custo. Se a subscrição proposta para o piloto também alojar outras aplicações, inclua os respetivos responsáveis na análise. Um piloto só está delimitado quando o seu âmbito real está delimitado.

Distinga os nomes dos produtos. Um **plano do App Service** fornece computação para alojamento. O **Defender for App Service** é o plano de proteção de segurança. Ativar este último não significa alterar o escalão de alojamento do primeiro.

A [matriz de suporte do Defender](https://learn.microsoft.com/en-us/azure/defender-for-cloud/support-matrix-defender-for-cloud) apresenta separadamente recomendações, alertas de segurança e avaliação de vulnerabilidades; os alertas do App Service não equivalem a um analisador geral de vulnerabilidades de aplicações. O Azure Functions tem uma linha própria. Verifique o serviço e a cloud concretos, em vez de presumir que todas as cargas de trabalho PaaS recebem proteção idêntica. O aviso de descontinuação na cloud da China também impede que uma célula antiga da tabela seja interpretada como uma promessa atual de adesão ao serviço.

## Acordar primeiro permissões e custos

A [tabela de permissões](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions) permite que Security Admin e Contributor ou Owner ao nível da subscrição ativem ou desativem planos do Defender; Reader e Security Reader não o podem fazer. A mesma orientação avisa que a ativação de todas as capacidades de um plano pode exigir Owner. Distinga a permissão para alterar o plano das permissões necessárias à configuração associada e utilize a função com menos privilégios que permita realizar o trabalho previsto.

Para esta alteração, peça ao operador que confirme o âmbito atribuído antes de abrir o botão de ativação. Não se deve presumir que um responsável por uma aplicação, com permissão para editar um grupo de recursos, tenha autoridade sobre planos ao nível da subscrição. Da mesma forma, um revisor não precisa de acesso de escrita apenas para consultar o registo de aceitação.

O tutorial indica que a faturação se baseia no total de instâncias de computação dos escalões dos planos do App Service. Contar aplicações Web não substitui, por isso, uma estimativa do custo. As duas mais uma instâncias do diagrama apenas ilustram a unidade a inventariar; não representam três recursos medidos numa subscrição existente.

Utilize a [página atual de preços do Defender](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) e a oferta aplicável à sua organização para obter a tarifa e o modelo de faturação. A página pública também apresenta opções Defender Workload Unit e baseadas em planos. Registe a base comercial escolhida, a moeda, a utilização prevista de instâncias e os pressupostos de dimensionamento. Não é indicado aqui um preço fixo, e uma avaliação gratuita não deve transformar-se num custo recorrente sem explicação.

## Ativar deliberadamente o plano selecionado

Depois de autorizados o âmbito da subscrição, as permissões e a decisão de custo, siga a sequência do tutorial no portal:

1. Inicie sessão no portal Azure e abra **Microsoft Defender for Cloud**.
2. Selecione **Environment settings**.
3. Selecione a subscrição pretendida, verificando o ID e o nome apresentado.
4. Abra **Defender plans** e coloque **App Service** em **On**.
5. Selecione **Save**.

Reveja as definições dos outros planos antes de guardar, para que o registo da alteração descreva o que pretende efetivamente modificar. Guarde no registo a subscrição selecionada e a definição resultante do App Service. Utilize um local aprovado para a evidência e exclua segredos ou informação do inquilino sem relação com a alteração das capturas de ecrã.

Volte depois a abrir as definições da subscrição e confirme o estado guardado. Se o seu processo operacional utilizar uma API, a operação documentada [Pricings Get](https://learn.microsoft.com/en-us/rest/api/defenderforcloud/pricings/get?view=rest-defenderforcloud-2024-01-01) permite consultar, sem alterações, a configuração de um plano selecionado. O campo `pricingTier` distingue Free de Standard. Uma resposta de configuração estabelece o estado comunicado do plano nesse âmbito; não demonstra que um ataque específico tenha sido detetado. Não foi executada qualquer chamada à API nem alteração no portal para este artigo.

## Preparar separadamente a evidência de investigação

A [visão geral da proteção do App Service](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-app-service-introduction) descreve a integração nativa com o App Service e a monitorização de sinais da plataforma e relacionados com a aplicação. Recomenda também definições de diagnóstico para investigar alertas e avisa que a falta de registos pode limitar a investigação. Não equipare a integração nativa a um conjunto completo de evidências para resposta a incidentes.

O [guia de registo de diagnóstico do App Service](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs) distingue os tipos de registo e o suporte por plataforma. Escolha as categorias e o destino adequados ao sistema operativo da aplicação e às necessidades de investigação. O diagnóstico pode acrescentar custos de armazenamento ou associados ao destino; reveja a retenção e o acesso juntamente com o volume. Evite manter registos muito detalhados indefinidamente sem um responsável.

Um registo de aceitação útil separaria estas questões:

| Decisão | Evidência a guardar | Responsável sugerido |
| --- | --- | --- |
| Alterámos o âmbito pretendido? | ID da subscrição, alteração aprovada e estado guardado | Responsável pela plataforma |
| A base comercial está compreendida? | Tarifa/modelo aplicável, pressupostos sobre instâncias e data de revisão | Responsável pelos custos |
| Um analista consegue investigar um alerta? | Categorias de registo, destino, retenção e acesso relevantes | Responsáveis pela aplicação e segurança |
| Alguém irá atuar? | Encaminhamento da triagem, contacto de escalamento e procedimento de resposta | Operações de segurança |

É uma proposta de registo, não evidência de que estas verificações tenham sido concluídas num inquilino. Uma lista de alertas vazia não é um teste de aceitação da cobertura de deteção. Acorde separadamente qualquer exercício posterior de validação e utilize um procedimento de teste autorizado.

## Encerrar a alteração com uma passagem de responsabilidade operacional

Antes de dar o trabalho por concluído, peça ao responsável pela aplicação e à equipa de segurança que analisem uma questão concreta: se amanhã um alerta identificar esta aplicação, quem consegue obter a evidência relevante e decidir a ação seguinte? Registe as questões sem resposta como trabalho por concluir, em vez de tratar o botão guardado como resposta.

Se for necessário reverter a alteração, siga o processo aprovado, reveja a lacuna de proteção e confirme a configuração resultante. Desativar a proteção e eliminar dados de diagnóstico são decisões distintas; não remova evidência necessária a uma investigação apenas para arrumar a implementação.

O resultado prático é uma subscrição cuja definição do Defender, pressupostos de custo e responsabilidade de resposta podem ser explicados separadamente. É uma passagem de responsabilidade mais útil do que uma captura de ecrã de **On** por si só.

Até à próxima,

**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
