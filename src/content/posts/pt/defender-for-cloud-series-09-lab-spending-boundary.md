---
title: "Conceba um laboratório Defender for Cloud com um limite de gastos"
description: "Defina âmbito, responsabilidade pelos gastos, portal e avaliação, permissões, evidências e limpeza antes de ativar planos Defender pagos."
pubDate: 2026-12-30T11:00:00-05:00
language: pt-PT
category: cloud-security
tags: ["defender-for-cloud", "azure", "cost-management", "governance"]
translationKey: defender-for-cloud-series-09-lab-spending-boundary
draft: false
---

*Episódio 9 da série Cloud Security – Microsoft Defender*

[Ver a série](/pt/series/cloud-security-microsoft-defender)

Antes de ativar um plano de segurança pago num laboratório, decida que subscrição pode ser alterada, quem acompanha os gastos e como termina a experiência. Um grupo de recursos chamado «lab» ajuda a organizar. Por si só, não limita uma alteração de plano aplicada à subscrição.

![Exemplo do portal Microsoft Defender com um ambiente gerido no Azure e a opção para analisar a sua transição para o Defender.](/images/series/defender-for-cloud/episode-09-plan-transfer-review.png)

*Fonte: [Microsoft Learn, gestão de planos de segurança da cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-portal/manage-plans-defender-portal). Captura oficial de uma pré-visualização, não do meu ambiente. Analisar uma transição é uma decisão distinta da criação de um laboratório.*

Este episódio concebe um pequeno laboratório no Azure; não o implementa. O exemplo utiliza uma subscrição descartável, uma carga de trabalho sintética e um período de experiência acordado. Não inclui dados nem credenciais de produção, nem pressupõe que uma avaliação gratuita torne todos os componentes gratuitos.

## Escreva a experiência antes de ativar o plano

Escolha uma pergunta a que consiga responder. «Explorar tudo no Defender» deixa o âmbito e o custo em aberto. «Verificar que resultados surgem para uma carga de teste suportada e documentar o estado de proteção e a limpeza» dá ao operador uma tarefa delimitada.

Registe o ID da subscrição, região, grupo de recursos, tipo de carga, plano Defender pretendido e evidências a recolher. Escolha a carga suportada menos dispendiosa que responda à pergunta, consultando os [preços atuais](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) para o contrato e região efetivos. Inclua computação, discos, rede e eventuais destinos de telemetria na estimativa. Este artigo não estabelece um preço fixo para o laboratório.

A subscrição separada é o limite proposto porque a experiência pode envolver definições de segurança ao nível da subscrição. Verifique políticas herdadas dos grupos de gestão, planos já ativos e quem tem acesso. Uma nova subscrição no mesmo tenant não constitui um limite independente de segurança de identidades, e mover recursos para um novo grupo não elimina os controlos herdados.

| Registe antes da experiência | Porque é relevante |
| --- | --- |
| Subscrição exata e carga pretendida | Evita confundir uma ativação abrangente com uma alteração de grupo de recursos |
| Planos, políticas e atribuições relevantes já existentes | Distingue a alteração do laboratório da configuração herdada |
| Responsável pelos gastos e hora de fim | Garante que alguém pode atuar sobre um alerta |
| Evidências e inventário de limpeza | Torna a conclusão mais concreta do que fechar o navegador |

## Associe um procedimento ao limite de gastos

Um [orçamento do Azure Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) envia notificações; não interrompe o consumo. Os dados de custos chegam normalmente após 8–24 horas e a avaliação do orçamento ocorre a cada 24 horas. São evidências com atraso, não um teto de gastos em tempo real.

Escolha limiares de alerta que deixem margem para atuar. Defina quem verifica a utilização durante a experiência, quem pode parar a carga e quando o laboratório tem de ser revisto mesmo sem chegar um email. «Sem alerta» não significa «sem custos». Uma automatização de encerramento concebida separadamente precisa das suas próprias permissões, testes e tratamento de falhas; o orçamento não a fornece.

Limite tanto o âmbito como a duração. Se não consegue estimar os medidores relevantes ou identificar um operador que possa terminar o exercício, resolva isso antes da ativação. Uma meta de gastos é uma decisão apoiada por um processo, não uma garantia do portal.

## Verifique o portal e a avaliação antes de seguir um tutorial

O [guia de ligação pelo portal do Azure](https://learn.microsoft.com/en-us/azure/defender-for-cloud/connect-azure-subscription) distingue o CSPM fundamental gratuito dos planos pagos. A avaliação termina ao fim de 30 dias ou quando é atingido um limite de utilização aplicável, consoante o que ocorrer primeiro. A análise de malware do Defender for Storage é cobrada desde o primeiro dia. A infraestrutura da carga tem custos próprios.

A nova [gestão de planos no portal Defender](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-portal/manage-plans-defender-portal) está em **pré-visualização**, para ambientes comerciais do Azure. A transição transfere a gestão de planos e a faturação para Defender workload units (DWU); as configurações de planos ao nível do recurso não são preservadas. A adesão à avaliação é explícita: ativar sem aderir inicia a faturação imediatamente e elimina a disponibilidade da avaliação para esses ambientes. A transição não repõe a elegibilidade.

Para este desenho de laboratório, mantenha a via de gestão existente. Não ative planos globalmente nem migre um ambiente partilhado apenas para corresponder a uma captura de ecrã. Registe a via, o âmbito efetivo, a elegibilidade para avaliação, o prazo ou condição de utilização e as definições que pretende alterar. Volte a consultar o guia relevante na execução.

## Separe a observação da permissão para alterar

Utilize a [referência de permissões do Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions) para associar o acesso ao exercício. Security Reader permite consultar resultados. Security Admin permite gerir definições de segurança, mas essa função, por si só, não concede permissão para corrigir a carga. Configurar planos, implementar extensões e alterar recursos pode exigir permissões diferentes.

Comece por um inventário apenas de leitura. O operador autorizado deverá fazer a alteração acordada e depois registar as evidências efetivas do recurso e da proteção. Um estado de implementação bem-sucedida, uma recomendação e um alerta respondem a perguntas distintas. Não escreva um resultado esperado na coluna dos resultados observados antes de executar a experiência.

## Encerre o laboratório de forma deliberada

Prepare a limpeza antes de criar recursos. Liste a carga, discos, endereços, identidades ou atribuições criados para o exercício, destinos de telemetria e definições de planos. Registe os elementos partilhados, retidos como evidência ou pertencentes a outra equipa. Pare e consulte o responsável antes de eliminar uma dependência incerta.

A [eliminação de grupos de recursos](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group) é destrutiva. Bloqueios e dependências podem impedi-la, e o grupo eliminado não pode ser recuperado. Uma limpeza autorizada deverá confirmar a remoção dos recursos pretendidos, verificar separadamente os elementos retidos ou externos ao grupo e confirmar a configuração Defender pretendida. Não elimine identidades do tenant ou registos partilhados como atalho.

Por fim, reveja os dados de custos depois de dar tempo à sua chegada. A visibilidade posterior na faturação não prova que um recurso eliminado continue em execução, e um grupo vazio não prova que todos os medidores associados tenham parado. Registe os elementos restantes, o responsável pela revisão final de custos e a data de acompanhamento. Não foram alterados planos, recursos ou definições de faturação para este artigo.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
