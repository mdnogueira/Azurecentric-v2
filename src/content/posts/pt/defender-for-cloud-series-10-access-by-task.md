---
title: "Dê a quem analisa e corrige o acesso de que precisa"
description: "Separe a análise de descobertas, a gestão de planos do Defender e a correção de cargas de trabalho; verifique o acesso efetivo no âmbito certo."
pubDate: 2027-01-06T11:00:00-05:00
language: pt-PT
category: cloud-security
tags: ["defender-for-cloud", "azure", "identity", "governance"]
translationKey: defender-for-cloud-series-10-access-by-task
draft: false
---

*Episódio 10 da série Cloud Security – Microsoft Defender*

[Ver a série](/pt/series/cloud-security-microsoft-defender)

Uma pessoa precisa de analisar uma recomendação. Outra precisa de alterar o recurso afetado. Atribuir Owner a ambas elimina o problema de acesso do pedido de suporte, mas deixa um problema de permissões muito maior.

Comece pela tarefa e pelo respetivo âmbito. Consultar uma descoberta, alterar um plano do Defender e corrigir uma carga de trabalho são três trabalhos diferentes. Uma análise de acessos útil mostra quem pode realizar cada tarefa e por que motivo precisa desse acesso.

![Exemplo oficial do Azure com as atribuições atuais de Alain, uma atribuição através de grupo e uma ligação para uma condição em example-group.](/images/series/defender-for-cloud/episode-10-access-assignments.png)

*Fonte: [Microsoft Learn, listar atribuições de funções do Azure](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-list-portal). Exemplo da documentação, não do meu ambiente. As atribuições ilustram a inspeção do acesso; não constituem um conjunto de funções recomendado para o Defender. Mantêm-se as legendas em inglês.*

## Escreva a tarefa antes de escolher a função

Neste exercício, imagine o serviço fictício Orders Demo num grupo de recursos do Azure. O responsável pela análise de segurança consulta as descobertas; o operador da plataforma gere as definições dos planos; o operador da carga de trabalho realiza uma correção de configuração acordada. São responsabilidades ilustrativas, não três equipas obrigatórias nem o relato de uma implementação.

Utilize a [tabela de permissões do Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions) como ponto de partida:

| Tarefa | Distinção de acesso documentada |
| --- | --- |
| Consultar alertas e recomendações | Reader ou Security Reader permitem a consulta |
| Ativar ou desativar planos do Defender geridos no Azure | Security Admin, Contributor da subscrição ou Owner da subscrição permitem esta operação |
| Aplicar uma recomendação sobre um recurso através de Fix | Contributor ou Owner do grupo de recursos permitem esta operação; Security Admin, por si só, não permite |

A referência também indica que é necessário Owner para ativar todas as capacidades de um plano e que os requisitos das extensões variam. Conseguir ativar o plano não demonstra, portanto, que todos os componentes de monitorização estejam configurados. Verifique o plano concreto antes de atribuir direitos adicionais.

Consulte as [definições das funções de Segurança incorporadas](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security) quando o nome da função esconder os pormenores. Security Reader permite observar; Security Admin acrescenta ações de gestão de segurança. Nenhum destes nomes é uma autorização genérica para modificar recursos da aplicação. Avalie as permissões necessárias à correção concreta, incluindo acessos específicos do serviço, em vez de tratar a tabela como um desenho de autorização completo para todas as recomendações.

## O âmbito faz parte da permissão

O [modelo de âmbitos do Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) vai do grupo de gestão à subscrição, ao grupo de recursos e ao recurso. Os âmbitos inferiores herdam as atribuições dos superiores. Uma atribuição restrita não anula um acesso mais abrangente já herdado.

No Orders Demo, registe o ID do recurso junto da tarefa. «Contributor no Orders Demo» é ambíguo se uma pessoa se refere ao grupo de recursos e outra à subscrição que contém vários serviços. O mesmo nome de função nesses âmbitos representa uma exposição diferente.

Uma folha de trabalho prática precisa de cinco colunas: identidade, tarefa, âmbito exato, atribuições efetivas existentes e alteração proposta. Acrescente o responsável que pode retirar o acesso temporário. Deixe a alteração proposta em branco quando o acesso existente já cobrir a tarefa acordada; uma análise de acessos não tem de criar mais uma atribuição.

## Verifique o acesso efetivo do operador

O [procedimento documentado de Check access](https://learn.microsoft.com/en-us/azure/role-based-access-control/check-access) começa no recurso do Azure selecionado e, depois, em Access control (IAM). Utilize Check access para encontrar a identidade relevante e analisar as suas atribuições. O painel inclui atribuições nesse âmbito e herdadas para ele; não apresenta atribuições em âmbitos inferiores.

Repita a análise no recurso da carga de trabalho quando a tarefa depender de uma atribuição mais específica. Registe o acesso através de grupos, as condições e as atribuições elegíveis relevantes para a operação. Não copie a lista de funções de um colega em vez de verificar o acesso do operador previsto.

Listar atribuições exige `Microsoft.Authorization/roleAssignments/read`, conforme documentado no [guia de listagem no portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-list-portal). O guia também identifica uma limitação de visibilidade do Azure Lighthouse: as atribuições delegadas do prestador de serviços não aparecem nesta vista. Uma lista parcial exige o registo da limitação, não a conclusão de que não existe outro acesso.

A verificação proposta é intencionalmente pequena. O responsável pela análise deve conseguir consultar as descobertas acordadas. O operador da carga de trabalho deve conseguir realizar a correção autorizada no âmbito de destino. Uma pessoa com apenas a função de leitura não deve obter capacidade de correção através dessa atribuição. Verifique acessos herdados adicionais antes de interpretar um sucesso inesperado. Não foi realizada qualquer tentativa de acesso nem alteração de recursos para este artigo.

## Não misture as duas vias de gestão dos planos

A [experiência de gestão de planos no portal do Defender](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-portal/manage-plans-defender-portal) está em **pré-visualização** e suporta ambientes comerciais do Azure. A documentação indica Global Administrator ou Security Administrator do Microsoft Entra, ou a permissão Core security settings (Manage) do RBAC unificado do Defender. Esta é uma via de autorização diferente da função Security Admin do Azure RBAC referida acima.

Trate a mudança da gestão dos planos como uma alteração separada. A documentação explica a faturação em Defender workload units (DWU) e avisa que as configurações de planos ao nível do recurso não são preservadas na transferência. Não transfira um ambiente partilhado apenas para reproduzir um exercício de permissões. Confirme primeiro a via de gestão e os seus requisitos atuais; este artigo não propõe a ativação de planos nem uma implementação com custos.

Antes da próxima quarta-feira, preencha a folha de trabalho para uma recomendação. Peça aos responsáveis que revejam o acesso mínimo suficiente e as evidências esperadas após a correção. Mantenha visível qualquer capacidade por verificar. A seguir, vamos analisar o que uma atribuição de política do Defender pode alterar, outra razão para distinguir a pessoa que analisa a descoberta da identidade que realiza a alteração.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
