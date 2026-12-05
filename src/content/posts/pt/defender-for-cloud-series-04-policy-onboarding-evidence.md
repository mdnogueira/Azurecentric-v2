---
title: "Integrar o Defender for Cloud com Azure Policy: verificar o que a política demonstra"
description: "Separe registo e proteção paga. Reveja a política, identidade gerida, remediação, âmbito e evidência antes de alargar o Defender."
pubDate: "2026-12-05T00:26:06+00:00"
language: "pt-PT"
category: "cloud-security"
tags: ["defender-for-cloud", "azure-policy", "cloud-security", "governance"]
translationKey: "defender-for-cloud-series-04-policy-onboarding-evidence"
draft: false
---

*Episódio 4 da série Segurança na Cloud – Microsoft Defender*

[Ver a série](/pt/series/cloud-security-microsoft-defender)

Uma atribuição de política permite expressar e aplicar uma configuração pretendida. Por si só, não demonstra que todas as cargas de trabalho têm a proteção de que a aplicação precisa. Antes de alargar o Defender for Cloud a um grupo de gestão, determine exatamente o que a definição escolhida verifica e o que a respetiva implementação altera.

O Episódio 3 definiu a decisão de plano para **Orders Demo**, a nossa aplicação hipotética. Esta semana, a equipa de plataforma pretende um processo repetível para integrar subscrições. O alargamento e os registos propostos abaixo são ilustrativos; não foram alterados grupos de gestão, atribuições de políticas, planos pagos ou definições de um inquilino para este artigo.

![Alargamento proposto a partir de uma subscrição piloto, passando por um grupo de validação até ao restante ambiente. Cada etapa exige evidência da configuração efetiva antes de avançar.](/images/series/defender-for-cloud/episode-04-policy-rollout.pt.svg)

## Comece pelo significado de conforme

O [guia de integração de grupos de gestão](https://learn.microsoft.com/en-us/azure/defender-for-cloud/onboard-management-group) utiliza a definição incorporada **Enable Microsoft Defender for Cloud on your subscription**. À data de preparação, a [referência de políticas](https://learn.microsoft.com/en-us/azure/defender-for-cloud/policy-reference) aponta para a versão **1.0.1**, com o identificador **ac076320-ddcf-4066-b451-6154267e8ad2**.

Leia a [definição efetiva](https://raw.githubusercontent.com/Azure/azure-policy/master/built-in-policies/policyDefinitions/Security%20Center/ASC_Register_To_Azure_Security_Center_DINE.json), não apenas o nome apresentado. Avalia subscrições e verifica o recurso **Microsoft.Security/pricings** denominado **VirtualMachines**. A condição de existência aceita **free** ou **standard**. A implementação escreve **free**. A definição não tem parâmetros e utiliza o efeito **deployIfNotExists**.

Isto faz dela uma política de registo básico. Uma subscrição pode estar conforme com a proteção paga desativada. Alterar a condição de conformidade para exigir standard e alterar a implementação para ativar um plano pago são modificações diferentes; fazer uma não demonstra a outra. Trate qualquer uma como uma decisão de política e comercial sujeita a revisão própria, não como uma forma inofensiva de melhorar a cor de um painel.

Para Orders Demo, mantenha o requisito de registo separado dos requisitos de planos e componentes acordados no Episódio 3. O responsável deve conseguir explicar cada resultado sem classificar todos os recursos conformes como totalmente protegidos.

| Observação | O que demonstra | O que ainda é preciso verificar |
| --- | --- | --- |
| Existe uma atribuição | Foi atribuída uma definição num âmbito | Âmbito efetivo, exclusões, identidade e avaliação |
| A política de registo está conforme | A condição de existência foi satisfeita | Planos pagos necessários, componentes e suporte das cargas |
| A implementação de remediação teve sucesso | A implementação terminou | Configuração efetiva e recolha esperada |
| O plano escolhido está ativo | Uma definição de plano está ligada | Pré-requisitos dos componentes, visibilidade, custos e responsabilidade operacional |

## Atribua responsabilidade pelo âmbito e pela remediação

Uma atribuição num grupo de gestão tem um alcance superior ao de um piloto numa subscrição. Identifique as subscrições que a herdam, as exclusões da atribuição e outras atribuições aplicáveis. Registe quem gere a definição, quem aprova o alargamento e quem recebe as falhas. Escolha um âmbito piloto que permita validar o percurso necessário sem transformar acidentalmente todo o ambiente num teste.

O guia exige o registo de **Microsoft.Security** no âmbito do grupo de gestão e descreve o percurso no Azure Policy: localizar a definição, selecionar **Assign**, definir o âmbito do grupo, rever **Remediation** e depois **Review + create**. São passos de alteração para uma implementação autorizada, não ações já realizadas aqui. Não copie um exemplo de comando incompleto com reticências como se estivesse pronto a executar.

O guia refere permissões de Security Admin. Determine também os direitos necessários para atribuir a política e conceder à respetiva identidade as funções Azure exigidas no âmbito escolhido. A [referência de permissões do Defender](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions) distingue a revisão em leitura das alterações a planos e recursos. A visibilidade de Security Reader não transforma quem revê num operador de implementação.

Uma [política deployIfNotExists](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-deploy-if-not-exists) precisa de uma identidade gerida para remediar. Inspecione os **roleDefinitionIds** e as atribuições de funções efetivas dessa identidade. A [orientação sobre remediação](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/remediate-resources) explica que o portal pode conceder as funções especificadas durante a atribuição, enquanto a criação através de SDK exige tratar essas concessões separadamente. Alterar posteriormente uma definição não atualiza automaticamente as permissões da identidade da atribuição. Limite-as ao necessário para a implementação.

## Alargue por etapas e inclua as subscrições existentes

A avaliação e a remediação são resultados separados. Durante um ciclo de avaliação, os recursos existentes abrangidos podem ser marcados como não conformes sem serem alterados. Uma tarefa de remediação aplica a implementação às subscrições existentes não conformes. Não interprete a criação de uma atribuição, ou um resultado de avaliação isolado, como integração concluída.

No piloto, guarde os identificadores da atribuição e da definição, a versão, o âmbito, a identidade e a configuração inicial. Reveja a lista de destinos proposta para remediação antes de a iniciar. Após uma execução autorizada, compare os resultados de implementação da tarefa com o registo e as definições reais dos planos da subscrição. Uma implementação falhada precisa de um responsável e de uma explicação específica; repetir tarefas sem compreender o erro de permissões ou de âmbito acrescenta ruído.

Utilize depois um pequeno grupo de validação com um padrão diferente de responsabilidade ou de subscrições, antes de alargar. Inclua uma subscrição introduzida de novo no plano de aceitação. A própria descrição da definição escolhida pede remediação para subscrições recém-criadas; não assuma que a herança garante integração imediata e completa em todos os percursos do ciclo de vida.

Use [isenções de políticas](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure) deliberadamente, quando adequadas. Registe a justificação, quem a aceitou, quando deve ser revista e que medida compensatória se aplica. Uma isenção altera o tratamento de um recurso nessa atribuição. Não elimina o requisito de segurança subjacente.

## Separe planos pagos e transferência de portal

Esta política de registo não substitui a implementação de planos específicos. Antes de ativar proteção faturável, reveja os [preços atuais](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/), os componentes necessários, a cobertura dos recursos e a configuração existente. Documente o âmbito de faturação esperado e quem verifica o consumo. Este artigo não apresenta um custo fixo nem uma poupança automática.

Identifique também onde são geridos atualmente os planos. A [experiência de gestão de planos no portal Defender](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-portal/manage-plans-defender-portal) continua em pré-visualização na documentação consultada. Tem requisitos próprios de funções e ambientes. A transição pode transferir a ativação de planos e a faturação por Defender workload units, e as configurações de planos ao nível do recurso não são preservadas. A ativação global pode abranger ambientes ligados atuais e futuros.

O guia de integração de grupos de gestão distingue expressamente o registo através de Azure Policy da ligação de um ambiente a essa experiência de portal. Mantenha a transferência fora do piloto de registo, salvo se tiver um desenho aprovado próprio. O nome comum do produto não torna os dois procedimentos equivalentes. Volte a consultar as [notas de versão](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes) e a orientação atual da funcionalidade antes de implementar.

## Alargue apenas quando a evidência explicar o resultado

Um registo de aceitação sugerido para cada etapa pode ser suficientemente pequeno para revisão conjunta com os responsáveis de plataforma e da aplicação:

| Campo | Evidência a preparar ou recolher |
| --- | --- |
| Estado pretendido | Registo, planos necessários e componentes registados separadamente |
| Atribuição | Definição e versão, âmbito, exclusões e identidade gerida |
| Execução | Destinos avaliados, resultados de remediação e implementações falhadas |
| Estado observado | Registo real, definições de planos e componentes e visibilidade esperada |
| Decisão | Alargar ou suspender, lacunas pendentes, responsável pela isenção e revisão de custos |

Antes de autorizar alterações, acorde como parar o alargamento e tratar configurações indesejadas. Remover uma atribuição não reverte, por si só, alterações já implementadas. O procedimento de retorno deve considerar as definições efetivas e outra automatização que as possa voltar a aplicar.

O exercício proposto consiste em preparar este registo para um âmbito piloto e comparar o estado pretendido com o teste efetivo da definição. Não foi executada qualquer implementação ou exercício de recuperação. Um alargamento útil é aquele que outro operador consegue explicar: o que foi atribuído, o que mudou, o que continua desprotegido e porque se justifica a etapa seguinte.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
