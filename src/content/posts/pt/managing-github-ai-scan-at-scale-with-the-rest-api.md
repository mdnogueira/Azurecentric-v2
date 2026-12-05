---
title: "GitHub AI Scan: automatizar a configuração e verificar a análise"
slug: "managing-github-ai-scan-at-scale-with-the-rest-api"
description: "A API REST do AI Scan está em pré-visualização pública. Verifique políticas, permissões e custos e distinga a ativação da análise e dos resultados revistos."
pubDate: "2026-12-05T00:26:06+00:00"
language: "pt-PT"
category: "cloud-security"
tags: ["github", "ai-scan", "code-scanning", "devsecops", "security-governance"]
translationKey: "managing-github-ai-scan-at-scale-with-the-rest-api"
draft: false
---

![Dois percursos de evidência separados: políticas e definições permitem o AI Scan; depois, um utilizador executa a análise e revê resultados e consumo](/images/news/ai-scan-settings-evidence-pt.svg)

O novo suporte da API REST do GitHub facilita a configuração do AI Scan para repositórios em toda uma organização. Uma definição ativada não passa, por isso, a ser evidência de que um repositório foi analisado. Essa distinção deve orientar a adoção: registar primeiro as políticas e a configuração e, depois, acompanhar separadamente a execução, os resultados e os custos.

O [anúncio de 13 de novembro](https://github.blog/changelog/2026-11-13-manage-ai-scan-for-repositories-using-the-rest-api) descreve uma **pré-visualização pública** que acrescenta `repository_scan` aos pontos de acesso existentes para ativação do AI Scan. É uma alteração de configuração para GitHub.com; o GitHub Enterprise Server não é suportado. Convém avaliar a pré-visualização e os seus limites documentados antes de a tornar uma predefinição alargada na organização.

## Altere a definição pretendida e volte a consultá-la

A [referência da API REST](https://docs.github.com/en/rest/code-scanning/code-scanning) documenta operações GET e PATCH nos seguintes caminhos:

| Âmbito | Caminho do ponto de acesso |
| --- | --- |
| Organização | `/orgs/{org}/code-scanning/ai-scan` |
| Repositório | `/repos/{owner}/{repo}/code-scanning/ai-scan` |

O campo existente `pr_scan` controla o AI Scan nos pedidos de integração. O novo campo `repository_scan` controla a ativação do AI Scan para o repositório completo. Ambos aceitam `enabled` ou `disabled`.

Para uma alteração autorizada cujo âmbito pretendido seja a análise do repositório, o seguinte corpo PATCH é ilustrativo; não é um comando executado para este artigo:

```json
{
  "repository_scan": "enabled"
}
```

Comece com GET, guarde as duas definições como referência e faça apenas a alteração pretendida. Volte a consultar ambos os valores depois. Uma resposta de configuração bem-sucedida pertence ao registo da alteração; o resultado de uma análise pertence a outro registo.

O anúncio permite incluir ambos os campos no mesmo pedido. Se qualquer uma das alterações pedidas for bloqueada, a API devolve `422` e nenhuma definição é alterada. Não contabilize um pedido combinado rejeitado como um sucesso parcial. Leia a resposta e examine as políticas antes de repetir; um `422` não é, por si só, motivo para continuar a enviar o mesmo pedido.

## Acompanhe políticas e permissões em todos os níveis

A autorização na empresa é um pré-requisito, não uma ação de ativação. A [documentação das políticas empresariais](https://docs.github.com/en/enterprise-cloud@latest/admin/enforcing-policies/enforcing-policies-for-your-enterprise/enforcing-policies-for-code-security-and-analysis-for-your-enterprise#enforcing-a-policy-to-manage-ai-scan-in-your-enterprises-repositories) do GitHub indica que a política do AI Scan não permite a utilização por predefinição. Um proprietário da empresa pode autorizá-la, mas a organização continua a ter de ativar a funcionalidade.

Ao nível da organização, desativar a análise de repositórios impede que estes a ativem individualmente. Quando a organização a ativa, os repositórios herdam a definição e podem optar por a desativar individualmente. Uma alteração em toda a organização é, por isso, materialmente diferente de uma fase piloto num repositório selecionado: reveja o conjunto elegível e as exceções existentes antes de alterar a definição do nível superior.

Os proprietários da organização e os gestores de segurança gerem a definição da organização; os administradores dos repositórios gerem a desativação individual. A referência REST também distingue as permissões dos tokens de acesso com permissões granulares:

| Operação | Permissão granular documentada |
| --- | --- |
| Consultar a definição da organização | Administration da organização: leitura |
| Atualizar a definição da organização | Administration da organização: escrita |
| Consultar a ativação do repositório | Code scanning alerts do repositório: leitura |
| Atualizar a ativação do repositório | Administration do repositório: escrita |

Mantenha o âmbito da credencial, na organização ou no repositório, alinhado com a tarefa. Um token que permite consultar alertas do repositório não fica, por isso, autorizado a atualizar definições de administração do repositório. Estes são requisitos de permissões documentados, não permissões concedidas ou testadas aqui.

## Separe a elegibilidade da fatura das análises

Este artigo centra-se em repositórios pertencentes a organizações. Os repositórios públicos não precisam de uma licença por contribuidor ativo para o AI Scan para repositórios. Os repositórios privados e internos exigem GitHub Code Security ou GitHub Advanced Security. Uma licença do GitHub Copilot não é um pré-requisito. Confirme a [documentação atual de disponibilidade](https://docs.github.com/en/code-security/concepts/code-scanning/ai-scan-for-repositories#availability), tendo em conta o proprietário e a visibilidade do repositório, antes de alargar a adoção.

A elegibilidade da licença e o consumo são questões distintas. A [documentação de faturação](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security#code-security-ai-credits) do GitHub indica que o AI Scan utiliza créditos de IA do Code Security mesmo em repositórios públicos que não exigem licenças por contribuidor ativo. Num repositório pertencente a uma organização, a conta de faturação responsável é a organização ou empresa que paga o consumo dessa organização.

Quando a conta de faturação dispõe de créditos de IA incluídos através de um direito de utilização aplicável do Copilot, esses créditos são utilizados antes do consumo medido. Sem esse saldo, ou depois de o esgotar, o consumo é faturado de forma medida. Reveja o saldo dessa conta e um orçamento com limite rígido com o administrador de faturação antes de ativar amplamente a funcionalidade. Este artigo não apresenta um preço fixo por análise nem promete poupanças.

Uma definição apresentada como ativada não constitui uma verificação do orçamento. A [documentação do AI Scan](https://docs.github.com/en/code-security/concepts/code-scanning/ai-scan-for-repositories#billing) explica que um orçamento com limite rígido que não deixe créditos disponíveis impede a análise de produzir resultados. Registe a disponibilidade orçamental na evidência da fase piloto, em vez de interpretar uma lista de alertas vazia como prova de segurança.

## Verifique a execução antes de comunicar cobertura

Ativar a análise do repositório não inicia uma análise. O [procedimento atual](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/viewing-and-managing-ai-scan-alerts) do GitHub exige que um utilizador com acesso de escrita a inicie em **Security and quality > Code scanning > AI Scan**, utilizando o controlo junto de **Standard scan**. Após a conclusão, filtre a lista de alertas pela ferramenta AI Scan e avalie os resultados.

Considere uma equipa de plataforma hipotética a introduzir esta funcionalidade num repositório elegível. O registo de aceitação sugerido reuniria a política aprovada, as definições anteriores e posteriores, a conclusão da análise, os resultados revistos e a evidência de faturação, distinguindo o que cada elemento demonstra. Não foi executado qualquer pedido à API nem qualquer análise de repositório para este artigo.

Os [limites da pré-visualização](https://docs.github.com/en/code-security/concepts/code-scanning/ai-scan-for-repositories#limitations) continuam a ser relevantes: apenas o ramo predefinido, análises manuais, sem análise automática num push ou por agendamento e sem suporte para executores alojados pela própria organização. O AI Scan seleciona código dentro de um limite de tempo; não examina exaustivamente todos os ficheiros. Os resultados podem ser incorretos e podem existir alertas duplicados. Complementa o CodeQL, sem estabelecer uma cobertura completa.

Depois de uma correção proposta chegar ao ramo predefinido, execute outra análise através do processo documentado. Integrar uma correção não desencadeia automaticamente essa verificação. Adote a API para tornar a configuração repetível e mantenha um responsável identificado para a evidência que se segue.

Até à próxima,

**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
