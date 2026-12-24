---
title: "Priorizar os riscos que a equipa da aplicação consegue tratar"
description: "Transforme o contexto de risco do Defender for Cloud numa decisão de remediação com responsável, permissões e evidência do resultado."
pubDate: "2026-12-24T16:20:30+00:00"
language: "pt-PT"
category: "cloud-security"
tags: ["defender-for-cloud", "cloud-security", "cspm", "governance"]
translationKey: "defender-for-cloud-series-07-risk-remediation-decisions"
draft: false
---

*Episódio 7 da série Cloud Security – Microsoft Defender*

[Ver a série](/pt/series/cloud-security-microsoft-defender)

Uma recomendação torna-se útil quando alguém consegue explicar a exposição, escolher uma alteração e verificar o resultado. Ordenar uma lista é apenas o primeiro passo. Para uma equipa de aplicações, a pergunta útil é: **que alteração interromperia um percurso credível até algo que a organização precisa de proteger?**

Este episódio propõe uma pequena revisão de remediação com responsáveis definidos. Orders Demo é uma aplicação hipotética utilizada para explicar as decisões. Os registos seguintes são exemplos, não resultados de um cliente nem de uma implementação testada.

![Exemplo oficial da Microsoft de recomendações agrupadas por recurso, com informação de risco e responsabilidade.](/images/series/defender-for-cloud/episode-07-recommendations-by-resource.png)

*Fonte: [Microsoft Learn, revisão de recomendações de segurança](https://learn.microsoft.com/en-us/azure/defender-for-cloud/review-security-recommendations). Este ecrã é um exemplo da Microsoft, não do meu ambiente. Os rótulos e as vistas disponíveis dependem da experiência do portal.*

## Ler o risco antes de escolher o trabalho

A gravidade de uma recomendação descreve o problema. O risco contextual acrescenta informação sobre o ativo afetado e o respetivo ambiente. São apreciações relacionadas, mas não são intercambiáveis. A [orientação sobre recomendações de segurança](https://learn.microsoft.com/en-us/azure/defender-for-cloud/security-recommendations) da Microsoft identifica a exposição à Internet, os dados sensíveis, o movimento lateral e os percursos de ataque como fatores de risco relevantes.

Comece por um recurso afetado. Verifique a recomendação, o motivo por que se aplica e o contexto de suporte. Um resultado associado a um recurso de testes desativado exige uma discussão diferente de outro associado à identidade utilizada por um serviço de produção. Confirme essa distinção com o responsável; um nome de recurso que inclua «test» demonstra muito pouco.

A priorização por risco exige o **Defender CSPM**. O Foundational CSPM inclui recomendações, mas não disponibiliza as capacidades de priorização por risco do plano pago. Colunas de risco desfocadas devem levar a uma [verificação do plano e do âmbito](https://learn.microsoft.com/en-us/azure/defender-for-cloud/risk-prioritization), não à conclusão de que o ambiente não tem risco.

## Rever um recurso em conjunto

No portal do Azure, abra **Microsoft Defender for Cloud > Recommendations**. Selecione o ambiente e a carga de trabalho relevantes e examine um recurso afetado e os respetivos resultados. Agrupar por recurso pode ajudar o responsável pela aplicação a analisar trabalho relacionado em conjunto. Utilize a orientação ligada para a interface que efetivamente tem.

Registe também a maturidade do resultado. A Microsoft documenta uma transição em que recomendações individuais marcadas como Preview podem surgir ao lado de recomendações agrupadas anteriores. O tratamento na pontuação pode ser diferente. Não conte entradas agregadoras e individuais como melhorias de segurança separadas nem pressuponha que cada nova linha altera o Secure Score.

Para Orders Demo, imagine uma VM exposta à Internet, a respetiva identidade de serviço e uma conta de armazenamento com exportações de encomendas. A revisão proposta poderia produzir esta nota de trabalho:

| Pergunta | Evidência a solicitar | Responsável pela decisão |
| --- | --- | --- |
| A VM precisa deste ponto de entrada público? | Percurso previsto dos clientes e evidência atual de exposição | Responsáveis pela aplicação e pela rede |
| A que pode aceder a identidade de serviço? | Permissões efetivas e necessidades reais da aplicação | Responsáveis pela identidade e pela aplicação |
| O que significaria perder as exportações? | Classificação dos dados, utilização de negócio e requisito de recuperação | Responsável pelos dados |

Estas perguntas não demonstram um percurso de ataque. Indicam à equipa que pressupostos precisam de ser verificados antes de escolher uma alteração.

## Utilizar percursos de ataque para explicar uma dependência

A [análise de percursos de ataque](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path) relaciona potenciais pontos de entrada, movimento e alvos críticos através do grafo de segurança da cloud. Quando existir um percurso aplicável, examine os respetivos nós e recomendações. Pergunte que relação seria removida pela alteração proposta.

Por exemplo, reduzir as permissões de uma identidade de serviço pode ser preferível a alterar o ponto de entrada público se os clientes legítimos continuarem a precisar desse percurso. Da mesma forma, uma alteração de rede pode ser a primeira ação adequada quando o ponto de entrada é desnecessário. São alternativas propostas para o serviço hipotético, não uma afirmação de que alguma é segura sem validação da aplicação.

O [procedimento de percursos de ataque](https://learn.microsoft.com/en-us/azure/defender-for-cloud/how-to-manage-attack-path) permite verificar os pré-requisitos atuais e as ações suportadas. A disponibilidade depende dos planos e dos dados recolhidos para os recursos envolvidos. Uma vista vazia não demonstra que todas as dependências foram avaliadas.

## Tornar a passagem de trabalho concreta

Um item de remediação útil contém o recurso, a preocupação, a alteração proposta, o responsável, a evidência de aceitação e uma consideração sobre reversão. Acrescente a data e a origem da observação. «Corrigir os riscos elevados» deixa quase tudo isso por decidir.

Distinga permissões de responsabilidade. O [Security Reader tem acesso apenas de leitura](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions); ver uma recomendação não concede autorização para aplicar a respetiva correção. A equipa do recurso precisa das permissões adequadas e do processo normal de alterações. Uma revisão de segurança não justifica conceder acesso abrangente à subscrição a todos os participantes.

Antes de ativar uma capacidade paga para o exercício, verifique as [opções de preços atuais](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/) face ao seu contrato e ao âmbito pretendido. Não trate um período experimental como cobertura gratuita permanente. Este artigo não apresenta uma estimativa de preço nem ativa qualquer plano.

## Fechar a decisão com evidência

Para uma sessão sugerida apenas de leitura, escolha uma aplicação e até três resultados relacionados. Peça aos responsáveis que acordem uma primeira ação e registem o que demonstraria que funcionou. Este exercício não foi executado para o artigo.

Após uma alteração aprovada, verifique a configuração efetiva e o comportamento da aplicação e volte à recomendação depois de a avaliação relevante ter sido atualizada. Conserve as datas para não confundir uma observação antiga com uma alteração falhada. Se uma preocupação for aceite temporariamente, registe quem a aceitou, porquê e quando deverá ser reconsiderada.

O resultado é uma decisão curta que o próximo profissional consegue seguir: a exposição a tratar, a pessoa que pode agir e a evidência necessária para a encerrar. É mais fácil operar uma lista menor com essa informação do que uma lista extensa de prioridades sem explicação.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
