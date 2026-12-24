---
title: "Alterações no Defender for Cloud: transforme a nota de versão numa atualização verificada do procedimento"
description: "Analise o suporte de Arc proxy no Defender for SQL: âmbito, versão instalada, permissões, evidências de proteção e faturação."
pubDate: "2026-12-24T16:20:30+00:00"
language: "pt-PT"
category: cloud-security
tags: ["defender-for-cloud", "azure-arc", "sql-server", "operations"]
translationKey: "defender-for-cloud-series-08-release-notes-runbook-change"
draft: false
---

*Episódio 8 da série Cloud Security – Microsoft Defender*

[Ver a série](/pt/series/cloud-security-microsoft-defender)

Uma nota de versão deve entrar num procedimento operacional quando altera uma decisão que alguém precisa de tomar. O resultado útil é uma pequena proposta de alteração: o que é afetado, quem a pode autorizar, quanto poderá custar e que evidências demonstrariam que funcionou.

Neste episódio, o exemplo é o **suporte de Arc proxy no Defender for SQL Servers on Machines**. A [nota de versão da Microsoft de 4 de novembro de 2026](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#arc-proxy-support-for-defender-for-sql-servers-on-machines) continua a ter relevância operacional nesta revisão de 17 de dezembro. Trata-se de um exemplo de análise de uma alteração, e não de uma afirmação de que a funcionalidade foi anunciada hoje ou de que uma implementação foi testada.

![Ilustração conceptual que compara a série pedida para uma extensão com a compilação instalada de quatro componentes que é necessário verificar.](/images/series/defender-for-cloud/episode-08-version-inspection.pt.svg)

*Ilustração editorial original. Representa a questão de verificação, não um ecrã do portal do Azure nem uma máquina observada.*

## Leia a versão como uma alteração de âmbito

A atualização suporta instâncias de SQL Server no Azure Arc com Arc proxy ativado, a partir da versão **2.0.3585.403** da extensão Defender for SQL. O Arc proxy é opcional; esta publicação não o transforma num novo requisito para todas as implementações.

A página de versões indica atualmente que esta compilação está disponível para atualização manual e que a distribuição automática ainda não começou. Considere esta informação como o estado documentado verificado em 17 de dezembro e volte a confirmá-la antes de executar a alteração. O anúncio não identifica este item como uma nova fase de pré-visualização ou de disponibilidade geral.

Existe uma consequência financeira que merece ser discutida antes de alterar uma extensão. Podem passar a estar protegidas mais instâncias SQL ao abrigo de um plano ativado, acrescentando recursos faturáveis. Uma atualização que alarga a cobertura é, por isso, uma decisão sobre proteção e despesa, além de uma tarefa de manutenção de software.

Utilize os [pré-requisitos atuais](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-usage#prerequisites) para determinar se uma máquina deve fazer parte da proposta. O âmbito documentado inclui máquinas virtuais SQL e instâncias de SQL Server no Azure Arc. As máquinas locais têm de estar integradas no Arc e registadas como instâncias de SQL Server no Azure Arc. Confirme o sistema operativo e a versão do SQL suportados nessa página, em vez de alargar este exemplo a Linux ou a todos os serviços de bases de dados.

## Faça o inventário antes de autorizar uma atualização

Considere um servidor hipotético da aplicação Orders Demo que aloja SQL Server e utiliza Arc proxy. A primeira análise é apenas de leitura. Registe o ID do recurso, o ambiente, o responsável pela base de dados, a compilação instalada da extensão Defender, o estado do plano e o estado atual de proteção das instâncias. Mantenha «desconhecido» onde faltarem evidências.

A página de pré-requisitos inclui um script de descoberta de máquinas Arc com proxy, SQL Server detetado e definições reportadas de extensões compatíveis. Os comentários limitam explicitamente o resultado: o script não verifica Azure Policy, RBAC nem os pré-requisitos de rede. Uma máquina descoberta é uma candidata a análise, e não uma prova de que a instalação terá sucesso.

A extensão relevante tem o publicador `Microsoft.Azure.AzureDefenderForSQL` e o tipo `AdvancedThreatProtection.Windows`. O [guia de atualização manual](https://learn.microsoft.com/en-us/azure/defender-for-cloud/update-defender-for-sql-extension) distingue-a da extensão SQL IaaS e do agente Azure Connected Machine. Atualizar um componente com um nome semelhante não responderia à mesma questão.

Verifique também o desenho da rede. Os pré-requisitos exigem HTTPS de saída na porta TCP 443 para o endpoint regional documentado dos serviços de dados do Arc. Descrevem uma tentativa inicial de comunicação pelo proxy configurado, seguida de acesso direto, se disponível, e depois pelo Azure Monitor Agent, se disponível. Ter um proxy configurado não demonstra que todo o tráfego esteja limitado a esse percurso.

## Torne a autorização específica

Uma proposta útil para o responsável pela aplicação pode incluir estas decisões:

| Decisão | Evidência necessária antes de avançar |
| --- | --- |
| Que máquina entra no piloto? | ID exato do recurso e responsável; sem presumir todo o âmbito da subscrição |
| Que instâncias SQL devem estar protegidas? | Inventário conciliado com o responsável pela base de dados |
| Quem pode executar a atualização? | Permissões relevantes sobre a máquina e a extensão, no âmbito pretendido |
| Que despesa é aceitável? | Análise do responsável pela faturação sobre novas instâncias protegidas e o plano atual |
| O que interrompe a distribuição? | Condições de falha acordadas e um percurso documentado de recuperação ou escalamento |

Ativar o plano ao nível da subscrição exige as permissões documentadas nos pré-requisitos, incluindo Subscription Owner para essa implementação. Atualizar uma extensão existente é uma tarefa diferente. O guia de atualização identifica Azure Connected Machine Resource Administrator para atualizações de extensões Arc e Virtual Machine Contributor para gerir extensões de VMs do Azure; utilize o menor âmbito adequado ao trabalho autorizado.

Reveja o procedimento escolhido antes de o aprovar. Os exemplos de CLI da Microsoft mantêm as atualizações automáticas futuras ativadas. Essa definição faz parte da alteração, não é um pormenor acessório. Este artigo não executa atualizações de extensões nem ativa planos pagos.

## Verifique a compilação e, depois, a proteção

É fácil não reparar na diferença entre as versões pedida e instalada. Numa VM do Azure, pedir a série `2.0` do handler não prova que o runtime instalado seja **2.0.3585.403 ou posterior**. Inspecione a compilação resultante através da informação documentada da vista de instância. Confirme também a versão disponibilizada na região do Azure da máquina: o guia atualiza para a mais recente disponível nessa região. Para o Arc, o guia identifica `properties.instanceView.typeHandlerVersion` na representação REST ou o campo equivalente na CLI.

Depois, verifique cada instância SQL pretendida. O guia encaminha-o para **Security → Defender for Cloud**, no recurso SQL relevante, e para um estado de proteção **Protected**. O sucesso do aprovisionamento da extensão é uma evidência útil, mas não substitui essa verificação ao nível da instância.

Tenha em conta a diferença entre as evidências atuais do recurso e a informação resumida de postura. O [guia de resolução de problemas](https://learn.microsoft.com/en-us/azure/defender-for-cloud/troubleshoot-sql-machines-guide) indica que a recomendação da subscrição é atualizada a cada 12 horas e pode ser insuficiente para distinguir várias instâncias SQL na mesma máquina. Uma recomendação inalterada imediatamente após uma atualização não permite concluir que a alteração falhou.

Se a proteção não estiver em bom estado, investigue o motivo documentado em vez de repetir uma atualização sem diagnóstico. Desativar a proteção é uma decisão de risco separada. Quando a exclusão estiver autorizada, siga as [orientações específicas de desativação](https://learn.microsoft.com/en-us/azure/defender-for-cloud/disable-sql-on-machines); a simples desinstalação da extensão pode permitir que seja instalada novamente.

Conclua a alteração do procedimento com a compilação observada, o estado das instâncias, as conclusões sobre a rede, o acompanhamento da faturação, o responsável e a data de revisão. O exercício proposto é preparar esse registo para uma máquina. Os resultados permanecem por preencher até alguém estar autorizado a executar o piloto e a recolhê-los.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
