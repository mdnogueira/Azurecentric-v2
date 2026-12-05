---
title: "Rever a postura do Azure, AWS e GCP num processo comum"
description: "Defina âmbitos, confiança dos conectores, capacidades suportadas, custos e responsáveis antes de juntar resultados do Defender for Cloud."
pubDate: "2026-12-09T11:00:00-05:00"
language: "pt-PT"
category: "cloud-security"
tags: ["defender-for-cloud", "cloud-security", "cspm", "governance"]
translationKey: "defender-for-cloud-series-06-multicloud-scope-ownership"
draft: false
---

*Episódio 6 da série Segurança na Cloud – Microsoft Defender*

[Ver a série](/pt/series/cloud-security-microsoft-defender)

Uma revisão conjunta da postura de segurança precisa de uma definição comum do que está a ser analisado. Antes de comparar resultados do Azure, AWS e Google Cloud, acordem quais as subscrições, contas e projetos abrangidos, que capacidades estão ativas e quem pode atuar sobre os resultados. Ligar um ambiente é o início dessa conversa.

Este artigo propõe uma revisão do âmbito e das responsabilidades para a **Orders Demo**, uma aplicação hipotética distribuída por três clouds. Os registos e o exercício sugerido são ilustrativos. Não foi configurado qualquer conector, função, plano pago ou carga de trabalho para este artigo.

![Três âmbitos de cloud separados alimentam uma revisão comum. Cada um mantém o seu responsável, planos ativos, verificações de suporte e incógnitas.](/images/series/defender-for-cloud/episode-06-multicloud-review.pt.svg)

## Definir os limites da revisão

Comecem por identificadores que outro profissional consiga verificar. «AWS de produção» é uma designação útil, mas não identifica uma conta. «Todos os projetos Google Cloud» também exige um inventário datado e um registo de exclusões. Mantenham os nomes visíveis junto dos identificadores oficiais no registo interno; não publiquem dados reais das contas num artigo público.

Para a Orders Demo, o registo proposto seria o seguinte:

| Âmbito da revisão | Equipa de plataforma responsável | Evidência a apresentar | Limite por esclarecer |
| --- | --- | --- | --- |
| Subscrição Azure identificada | Plataforma Azure | Definições efetivas dos planos e inventário de recursos | Subscrição antiga separada, não analisada |
| Conta AWS identificada | Plataforma AWS | Âmbito, estado e planos selecionados do conector | Não se presume a inclusão das restantes contas da organização |
| Projeto GCP identificado | Plataforma Google Cloud | Âmbito, estado e planos selecionados do projeto | Projeto excluído precisa de outro responsável |

São exemplos de requisitos para a revisão, não resultados observados. Acrescentem o responsável pela aplicação a cada linha. A equipa de plataforma consegue explicar as definições do conector; o responsável pela aplicação consegue explicar a importância de um serviço exposto para o negócio. A equipa de segurança deve ajudar a definir prioridades e a questionar a evidência, sem ficar automaticamente responsável por todas as correções.

Registem separadamente a data e hora do inventário, da revisão e da próxima revisão. Se uma conta for excluída deliberadamente, registem a razão e quem aceita essa decisão. Se ninguém conseguir explicar o seu estado, classifiquem-no como desconhecido. Um ambiente desconhecido não deve desaparecer do relatório por não apresentar recomendações.

## Verificar a confiança antes de discutir a cobertura

O ponto de entrada documentado no portal Azure é **Defender for Cloud > Environment settings > Add environment**. O [guia de integração da AWS](https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-aws) descreve a integração de uma conta individual ou de gestão, a confiança federada com credenciais de curta duração e os pré-requisitos específicos dos planos. Azure Contributor é um pré-requisito de base; capacidades opcionais e aprovisionamento podem exigir permissões adicionais. Revejam o âmbito selecionado e a configuração de acesso gerada com o responsável pela AWS antes da implementação.

Para o Google Cloud, o [guia de integração do GCP](https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-gcp) descreve a federação de identidades de cargas de trabalho e a representação de contas de serviço. A configuração gerada depende do âmbito e dos planos selecionados. Revejam os limites do projeto ou da organização, as exclusões, as APIs necessárias e as permissões antes de executar o script. Criar o conector com êxito não demonstra que todas as cargas de trabalho previstas têm proteção efetiva.

Num conector existente, consultem **Connectivity status** em Environment settings e investiguem os detalhes. Formulem uma pergunta precisa sobre a evidência: o conector consegue aceder ao âmbito previsto com as permissões necessárias? Depois coloquem outra pergunta: o que cobre realmente cada capacidade ativa? Mantenham a revisão de permissões e a revisão da cobertura das cargas de trabalho como entradas separadas, mesmo que a mesma pessoa participe em ambas.

Uma ligação em bom estado é evidência útil de conectividade. Não esclarece se um recurso em falta está excluído, não é suportado, ainda não foi avaliado ou não consta do inventário esperado. Comparem com uma lista de âmbito mantida de forma independente antes de aceitar o painel como representação de todo o ambiente.

## Escolher as capacidades para cada carga de trabalho

A Microsoft distingue o **Foundational CSPM** gratuito do **Defender CSPM** pago, que acrescenta capacidades como análise de caminhos de ataque e priorização do risco. A [visão geral do CSPM](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management) descreve a cobertura do Azure, AWS e GCP, com faturação aplicada a tipos de recursos específicos. Os planos de proteção de cargas de trabalho precisam da sua própria avaliação; um plano de postura não corresponde à compra de todas as funcionalidades de proteção.

Utilizem as [matrizes de suporte](https://learn.microsoft.com/en-us/azure/defender-for-cloud/support-matrix-defender-for-cloud) e a documentação detalhada da carga de trabalho escolhida. Verifiquem a funcionalidade, cloud, região e experiência de portal, em vez de atribuir uma única classificação de disponibilidade geral ou pré-visualização a todo o serviço. A matriz regista a descontinuação em 1 de outubro de 2026 no Azure operado pela 21Vianet. Uma entrada antiga na tabela de suporte não deve prevalecer sobre esse aviso.

O compromisso prático está entre a abrangência da revisão e a capacidade de manter evidência fiável. Um piloto limitado, com responsáveis explícitos, pode ser mais útil do que uma ligação abrangente que ninguém consegue explicar. Alarguem o âmbito quando a equipa conseguir justificar os limites, permissões, definições efetivas e passagem para a operação. Essa abordagem faseada não permite afirmar que o restante ambiente está protegido.

Consultem a [página atual de preços](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) tendo em conta os planos selecionados, unidades de faturação e número esperado de recursos. Evitem uma estimativa fixa por conta de cloud. Incluam na análise comercial os custos relevantes do fornecedor relativos a registos, armazenamento ou exportação e obtenham aprovação antes de ativar capacidades faturáveis. Este artigo não apresenta uma proposta de preço nem uma promessa de poupança.

## Transformar um resultado em trabalho com responsável

Uma reunião conjunta deve produzir decisões, e não apenas uma captura de ecrã conjunta. Para cada resultado selecionado, registem o recurso e a cloud, a capacidade relevante, a data e hora da avaliação, a consequência para o negócio, o responsável pela correção e a evidência necessária para o encerrar. Incluam uma data de revisão prevista e eventuais dependências de outras equipas.

Na Orders Demo, imaginem um resultado relativo a um recurso da aplicação na conta AWS. O passo seguinte proposto é confirmar o recurso e a recomendação exatos com o seu responsável, estabelecer a exposição e a função no negócio e acordar a alteração e o método de verificação. É um exemplo para discussão, não um resultado gerado pelo Defender nem uma afirmação de que existe uma recomendação específica para todos os serviços.

Mantenham a correção técnica e a aceitação de risco como decisões distintas. Se uma equipa não conseguir fazer uma alteração de imediato, identifiquem quem tem autoridade para aceitar a exposição temporária e registem quando essa decisão expira. Encerrar uma ação da reunião não equivale a demonstrar que um controlo funciona. Peçam a evidência acordada na revisão seguinte.

## Exercício sugerido: conciliar um âmbito por cloud

Este exercício não foi executado. Façam uma revisão autorizada, apenas de leitura, das definições existentes, ou um exercício de discussão se não houver acesso.

1. Listem uma subscrição, conta e projeto previstos, os responsáveis pelas aplicações e as exclusões conhecidas.
2. Comparem a lista com as definições existentes dos conectores e planos. Registem explicitamente a evidência indisponível.
3. Verifiquem uma capacidade relevante por carga de trabalho face à documentação atual de suporte e pré-requisitos.
4. Revejam a base de custos e a equipa responsável pelas alterações a conectores ou permissões.
5. Escolham um resultado suportado ou um caso hipotético claramente identificado. Atribuam um responsável e definam a evidência para a próxima revisão.

Terminem com um registo que explique os ambientes incluídos, excluídos e desconhecidos. Assim, a reunião seguinte terá um ponto de partida útil: o que mudou, quem é responsável e que evidência justificaria uma decisão diferente?

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
