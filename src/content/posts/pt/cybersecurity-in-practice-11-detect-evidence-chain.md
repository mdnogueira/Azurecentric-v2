---
title: "A minha fase Detect: siga as evidências antes de confiar na fila de alertas"
description: "Ligue eventos de origem, execução de regras do Sentinel e responsáveis pela investigação; distinga a ausência de atividade de uma falha de deteção."
pubDate: 2027-01-08T11:00:00-05:00
language: pt-PT
category: cloud-security
tags: ["cybersecurity", "microsoft-sentinel", "identity", "governance"]
translationKey: cybersecurity-in-practice-11-detect-evidence-chain
draft: false
---

*Episódio 11 da série Cybersecurity in Practice*

[Ver a série](/pt/series/cybersecurity-in-practice)

Não há alertas esta manhã. O serviço está tranquilo ou a deteção deixou de o observar? Antes de aceitar essa fila vazia, verifique as evidências desde o evento de origem até à pessoa que deve investigar.

**Detect** faz parte do meu modelo de trabalho: Assess, Plan, Protect, Detect, Respond e Recover. As atividades sobrepõem-se, com governação e aprendizagem ao longo do processo. Não são os nomes oficiais das fases do Security Adoption Framework da Microsoft. Neste episódio, o serviço fictício Orders Demo dá-nos uma questão de deteção para analisar; não é apresentado um incidente, tenant ou teste concluído.

![Exemplo oficial do portal Microsoft Defender com as definições de auditoria e monitorização do estado do Microsoft Sentinel para a área de trabalho CyberSOC.](/images/series/cybersecurity-in-practice/episode-11-health-settings.png)

*Fonte: [Microsoft Learn, ativar a auditoria e a monitorização do estado](https://learn.microsoft.com/en-us/azure/sentinel/enable-monitoring). Exemplo da documentação oficial, não da minha área de trabalho. Mostra onde se analisa a definição, não prova que as suas regras funcionem corretamente. Mantêm-se as legendas em inglês.*

## Dê à deteção uma pergunta a que possa responder

Suponha que o responsável pelo Orders Demo quer que a equipa de segurança investigue acessos suspeitos de uma identidade de suporte. «Monitorizar identidades» é demasiado abrangente para aceitar ou rejeitar. Descreva a atividade preocupante, a identidade e o serviço abrangidos, e os registos que permitiriam distinguir essa atividade do trabalho de suporte normal.

Depois, escreva uma ficha de deteção: pergunta, origem necessária, consulta ou regra, evidências esperadas no alerta, responsável pela investigação e lacunas conhecidas. Mantenha separados o momento do evento, o da chegada e o da execução da regra. Esta é uma ficha de trabalho proposta, não outra funcionalidade de um produto Microsoft.

O [guia de regras de análise agendadas](https://learn.microsoft.com/en-us/azure/sentinel/scheduled-rules-overview) explica como o Sentinel avalia uma consulta sobre um período retrospetivo, segundo um agendamento. Os resultados têm de cumprir o limiar configurado para produzir um alerta. O mapeamento de entidades e as definições de incidentes afetam o que o investigador recebe. As origens exigidas por um modelo têm de estar disponíveis; instalar conteúdo, por si só, não basta.

Para o exemplo, selecione uma regra documentada que corresponda à origem efetiva dos dados de identidade. Leia os pré-requisitos e a lógica antes de a ativar. Uma regra aparentemente útil para um esquema de eventos diferente não demonstra cobertura do Orders Demo.

## Acompanhe um caso inofensivo através das evidências

Planeie um exercício autorizado com uma identidade de teste e atividade inofensiva. Escreva primeiro o resultado esperado, incluindo um caso normal que não deva exigir investigação. Não enfraqueça proteções existentes nem gere um ataque sem controlo apenas para preencher a fila. Os pontos seguintes constituem um método de aceitação proposto; não foram executados aqui.

| Ponto de verificação | Evidências a recolher | O que uma lacuna indica |
| --- | --- | --- |
| Origem | Evento de teste relevante e carimbo de data/hora | A atividade pode não ter sido registada |
| Área de trabalho | Registo correspondente, campos necessários e momento de chegada | A recolha ou a análise dos dados exige investigação |
| Regra | Estado da execução, intervalo avaliado e número de resultados | A lógica, os tempos, o acesso ou a execução podem explicar a lacuna |
| Alerta e incidente | Identidade mapeada, contexto relevante e agrupamento esperado | A passagem à investigação pode estar incompleta mesmo quando a consulta encontra resultados |
| Investigador | Responsável identificado e encaminhamento acordado | Pode existir um alerta sem resposta operacional |

O Sentinel executa deliberadamente as regras agendadas cinco minutos após a hora prevista para acomodar a latência de ingestão. Isso não constitui uma garantia de deteção de ponta a ponta em cinco minutos. Compare a chegada observada com o período retrospetivo e o agendamento configurados; registe uma preocupação de cobertura quando os dados tardios ficarem fora do intervalo avaliado pela regra.

Não ajuste um limiar apenas até a amostra produzir um alerta. Explique que atividade normal exclui e que atividade suspeita poderá deixar passar. Mantenha qualquer via não abrangida na ficha em vez de afirmar que um exemplo bem-sucedido prova a cobertura de todas as identidades.

## Monitorize também o mecanismo de deteção

O [guia de estado e integridade das regras](https://learn.microsoft.com/en-us/azure/sentinel/monitor-analytics-rule-integrity) distingue as evidências de execução em `SentinelHealth` das evidências de alterações de configuração em `SentinelAudit`. As primeiras ajudam a investigar uma execução falhada; as segundas ajudam a apurar o que mudou e quem o alterou. Nenhuma transforma a ausência de alertas numa prova de segurança.

Para recolher estes registos, comece por [ativar a auditoria e a monitorização do estado](https://learn.microsoft.com/en-us/azure/sentinel/enable-monitoring) da área de trabalho. No portal do Defender, o percurso documentado é System > Settings > Microsoft Sentinel > Auditing and health monitoring. Se configurar manualmente as definições de diagnóstico, o guia indica `allLogs` para monitorizar regras de análise. Confirme o destino e a retenção em vez de assumir que uma tabela vazia comprova o funcionamento correto.

Os [insights das regras e a repetição manual de execuções](https://learn.microsoft.com/en-us/azure/sentinel/monitor-optimize-analytics-rule-execution) continuam em **pré-visualização**. Exigem monitorização de estado e auditoria, incluindo o estado das regras de análise. Os insights podem revelar execuções falhadas e problemas recorrentes. Uma repetição analisa um intervalo de execução anterior selecionado; não é nova atividade gerada na origem. Utilize estas ferramentas quando estiverem disponíveis e autorizadas e mantenha separadas, nas evidências, a execução original e a repetição posterior.

## Torne a passagem à investigação sustentável e utilizável

Utilize a [referência de funções do Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/roles) para distinguir a observação da alteração de regras: Microsoft Sentinel Reader permite consultar recursos; Contributor permite criá-los ou editá-los. Não atribua acesso alargado de edição à pessoa que analisa o resultado apenas para facilitar o exercício. Verifique as permissões da área de trabalho e do portal necessárias à tarefa concreta.

Inclua no orçamento a [ingestão, a retenção e os serviços de suporte relevantes](https://learn.microsoft.com/en-us/azure/sentinel/billing). As licenças de produtos existentes não tornam gratuitos todos os registos em bruto. Comece pelos registos necessários à pergunta, documente os requisitos de retenção e estime a utilização efetiva da área de trabalho. Este artigo não estabelece um custo fixo nem ativa qualquer recolha.

A documentação atual indica que o suporte do Sentinel no portal do Azure termina após **31 de março de 2027**. Prepare o procedimento operacional no portal do Defender, verificando se os analistas previstos o conseguem utilizar. A captura acima mostra deliberadamente esse portal, em vez de um exemplo mais antigo da navegação em Analytics.

Antes da próxima sexta-feira, conclua uma ficha de deteção com um responsável, um plano de evidências e as vias em falta explicitamente identificadas. Deixe «testado» por preencher até o exercício autorizado produzir resultados. Essa ficha dá à atividade Respond algo concreto com que trabalhar: a identidade envolvida, as evidências disponíveis e a decisão que exige uma pessoa.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
