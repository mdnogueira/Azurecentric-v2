---
title: "GitHub AI Scan em lote: escolha o grupo e verifique cada repositório"
slug: "github-ai-scan-bulk-start-repository-review"
description: "O GitHub permite iniciar o AI Scan em até 20 repositórios de uma vez. Verifique políticas, custos de créditos de IA e resultados por repositório antes de aumentar o lote."
pubDate: "2026-12-05T00:26:06+00:00"
language: "pt-PT"
category: "cloud-security"
tags: ["github", "ai-scan", "code-scanning", "devsecops", "security-governance"]
translationKey: "github-ai-scan-bulk-start-repository-review"
draft: false
---

O GitHub tornou mais simples iniciar o AI Scan num conjunto de repositórios: já é possível lançar análises para **até 20 repositórios de uma só vez**. A mudança útil é a operação em lote. Dá à equipa de segurança uma forma mais rápida de pedir uma primeira análise de vários projetos, mantendo na equipa a responsabilidade por escolher os repositórios, financiar as análises e avaliar os resultados.

O [anúncio de 16 de novembro](https://github.blog/changelog/2026-11-16-bulk-start-ai-scan-for-repositories/) apresenta o início em lote em **pré-visualização pública**. Está disponível no GitHub.com e no GitHub Enterprise Cloud com residência de dados, sem exigir uma licença do GitHub Copilot. Este último ponto diz respeito à elegibilidade: cada análise continua a consumir créditos de IA do Code Security.

![Ilustração do GitHub da página de alertas de code scanning da organização, com o botão AI scan destacado.](/images/news/ai-scan-bulk-start-github.jpg)

*Ilustração oficial do produto, retirada do [anúncio do GitHub](https://github.blog/changelog/2026-11-16-bulk-start-ai-scan-for-repositories/). Os alertas e os números apresentados pertencem à imagem ilustrativa do GitHub; não são resultados de um teste da Azurecentric.*

## O que muda com o início em lote

Existem dois pontos de entrada ao nível da organização. Ao ativar o AI Scan for repositories nas definições da organização, pode selecionar repositórios para análises pontuais. Também pode iniciar análises na página de alertas de code scanning da organização. A página de alertas de cada repositório continua a permitir iniciar uma análise individual. Estes são os percursos descritos no [anúncio](https://github.blog/changelog/2026-11-16-bulk-start-ai-scan-for-repositories/) e na [documentação das definições globais de segurança](https://docs.github.com/en/code-security/how-tos/secure-at-scale/configure-organization-security/establish-complete-coverage/configure-global-settings#enabling-ai-scan-for-repositories).

Separe a ativação da execução. Ativar apenas a definição da organização não lança análises; a seleção do lote é uma ação adicional. Alterar a definição `repository_scan` através da API REST também ativa ou desativa a funcionalidade sem iniciar uma análise. Esta atualização acrescenta um processo prático de execução, sem transformar uma alteração de configuração numa política de análise contínua.

O limite de 20 é a dimensão máxima do lote, não uma recomendação para o primeiro passo nem uma garantia de que todos os repositórios selecionados terminem com sucesso. Verifique cada repositório separadamente. Um primeiro lote pequeno facilita a compreensão dos resultados antes de aumentar o volume.

## Verifique políticas, elegibilidade e custos antes de selecionar repositórios

Nos repositórios pertencentes a organizações, os repositórios públicos estão disponíveis sem uma licença por contribuidor ativo. Os privados e internos exigem GitHub Code Security ou GitHub Advanced Security. A [documentação conceptual do AI Scan](https://docs.github.com/en/code-security/concepts/code-scanning/ai-scan-for-repositories) explica estes requisitos. A disponibilidade na nuvem indicada no anúncio não deve ser interpretada como um anúncio de lançamento para o GitHub Enterprise Server.

A política da empresa pode impedir a adoção antes de a definição da organização se tornar relevante. A [documentação da política empresarial](https://docs.github.com/en/enterprise-cloud@latest/admin/enforcing-policies/enforcing-policies-for-your-enterprise/enforcing-policies-for-code-security-and-analysis-for-your-enterprise) indica que o AI Scan não é permitido por predefinição. Autorizá-lo permite às organizações ativá-lo; essa autorização não o ativa por elas.

Os proprietários da organização e os gestores de segurança podem ativar a funcionalidade para os repositórios elegíveis. A documentação das definições globais especifica os repositórios elegíveis onde o code scanning está ativado. Os repositórios herdam a definição da organização e os administradores de repositórios podem optar por desativá-la. Não podem ativá-la se a definição da organização estiver desativada. Para uma análise individual a pedido, o GitHub documenta o acesso de escrita como a permissão necessária no repositório. Gerir definições e executar análises envolve, por isso, responsabilidades diferentes.

Os custos precisam de uma verificação própria. Segundo a [documentação de faturação do GitHub](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security), o consumo de créditos de IA do Code Security é separado do licenciamento por contribuidor ativo, incluindo nos repositórios públicos. Nos repositórios pertencentes a organizações, o consumo é atribuído à conta que paga a utilização da organização: a própria organização autónoma ou a conta empresarial.

Um direito de utilização aplicável do Copilot pode fornecer créditos de IA incluídos a essa conta de faturação. Esses créditos são usados primeiro; o consumo que excede a franquia, ou que ocorre sem uma franquia incluída, é faturado em função da utilização. A licença do Copilot é opcional, mas continua a ser necessário assegurar o financiamento das análises. Quando um orçamento com limite rígido deixa de disponibilizar créditos de IA do Code Security, o AI Scan não consegue produzir resultados. Confirme a franquia, o orçamento e o consumo da conta com o administrador de faturação antes de lançar um lote maior. O limite de 20 repositórios não implica um custo fixo por lote nem uma poupança automática.

## Use um lote para responder a uma pergunta concreta

Considere uma equipa de plataforma hipotética com repositórios de aplicações e de automatização. Uma primeira pergunta útil seria: consegue a equipa transformar os resultados adicionais em trabalho de correção com responsáveis definidos, sem perturbar a triagem existente do CodeQL?

Selecione alguns repositórios com responsáveis conhecidos e uma combinação de linguagens relevantes. O AI Scan funciona independentemente do CodeQL e examina o ramo predefinido. O GitHub descreve suporte para várias linguagens, incluindo linguagens fora da cobertura do CodeQL, mas o agente seleciona código dentro de um limite de tempo. Isto justifica investigar resultados adicionais, sem permitir afirmar que o repositório foi analisado de forma exaustiva.

Antes de começar, acorde quem pode lançar o lote, quem confirma a conclusão e quem revê os alertas resultantes. Depois, use um registo simples de aceitação:

| Verificação | Evidência a guardar |
| --- | --- |
| O repositório fazia parte do lote pretendido | Nome do repositório, responsável e motivo da seleção |
| A funcionalidade estava disponível | Política aplicável, elegibilidade e definição do repositório |
| A análise terminou efetivamente | Estado por repositório e momento da verificação |
| Os resultados foram avaliados | Filtro AI Scan, decisão de triagem e responsável pela correção |
| O consumo respeitou o plano | Conta de faturação, consumo de créditos e orçamento relevante |

Este é um registo de revisão proposto, não o resultado de uma análise executada. Se um repositório não aparecer nos resultados, investigue. Não o contabilize silenciosamente como concluído nem equipare uma lista de alertas vazia a uma cobertura de segurança completa.

No percurso individual documentado, abra **Security and quality → Code scanning → AI Scan → Standard scan**. Aguarde pela conclusão e filtre depois os alertas pela ferramenta **AI Scan**. O [guia de gestão de alertas](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/viewing-and-managing-ai-scan-alerts) descreve este processo. O início em lote reduz a repetição dos pedidos de análise; a confirmação do resultado continua a ser feita por repositório.

## Reserve capacidade para a triagem e para uma segunda análise

Os resultados do AI Scan juntam-se à lista de alertas de code scanning existente, ao lado dos alertas do CodeQL. A correspondência com resultados existentes do CodeQL é feita segundo o princípio do melhor esforço, pelo que podem surgir duplicados. Os resultados gerados por IA também podem estar incorretos. Avalie o código afetado e a correção proposta antes de decidir o que alterar.

A pré-visualização atual analisa o ramo predefinido, não suporta executores autoalojados e não disponibiliza análises agendadas nem análises automáticas após um push. Um pedido em lote não acrescenta essas capacidades. Depois de integrar uma possível correção, execute manualmente outra análise. O GitHub também documenta uma limitação da pré-visualização no fecho automático: após uma nova análise, um alerta só fecha automaticamente quando a correção altera a linha exata que o originou; caso contrário, é necessário fechá-lo manualmente.

Um critério de adoção sensato é a equipa conseguir prestar contas sobre cada repositório selecionado: análise concluída, resultados revistos, responsável pela correção identificado e consumo de créditos compreendido. Quando esse processo for gerível, aumentar a dimensão do lote passa a ser uma decisão prática. O botão facilita o pedido das análises. O valor está no que a equipa consegue verificar e resolver depois.

[Marcos Nogueira](https://www.linkedin.com/in/mdnoga/)
