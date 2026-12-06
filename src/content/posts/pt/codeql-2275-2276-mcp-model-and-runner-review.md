---
title: "CodeQL 2.27.5 e 2.27.6: reveja o modelo de ameaças e o ambiente de execução"
description: "Uma ferramenta de análise pode estar atualizada e, ainda assim, analisar a fronteira de confiança errada."
pubDate: "2026-12-04T09:57:29+00:00"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "cloud-security"
tags: ["github-advanced-security", "codeql", "application-security", "mcp"]
translationKey: "codeql-2275-2276-mcp-model-and-runner-review"
draft: false
---

![Ilustração conceptual CodeQL: fronteira de validação das entradas](/assets/images/news-catchup-20261206/codeql-update.pt.svg)

Ilustração editorial deste artigo; não é uma captura de produto.

Revisão retrospetiva. Anúncio original: 2026-12-04. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Uma ferramenta de análise pode estar atualizada e, ainda assim, analisar a fronteira de confiança errada. As atualizações mais recentes do CodeQL são uma boa oportunidade para rever tanto as ferramentas do pipeline como as entradas que a análise considera não fidedignas.

O [resumo do GitHub de 4 de dezembro](https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/) abrange o CodeQL 2.27.5 e 2.27.6. As notas de versão datam esses lançamentos de [19 de novembro](https://codeql.github.com/docs/codeql-overview/codeql-changelog/codeql-cli-2.27.5/) e [24 de novembro](https://codeql.github.com/docs/codeql-overview/codeql-changelog/codeql-cli-2.27.6/), respetivamente. Esta é uma retrospetiva desses lançamentos; o resumo de dezembro não corresponde à primeira data de lançamento de nenhuma das versões da CLI.

## Separe a cobertura das consultas da manutenção do runtime

As notas da versão 2.27.5 acrescentam modelação do fluxo de dados relacionado com MCP para frameworks JavaScript, TypeScript e Python suportadas, mediante a configuração relevante do modelo de ameaças. Verifique o SDK e a configuração exatos nas notas de versão antes de assumir que um servidor MCP está abrangido.

Para um exemplo ilustrativo de um handler de ferramenta, desenhe o caminho entre um argumento influenciado externamente e a operação que este pode desencadear. Identifique os valores considerados fidedignos, a validação aplicável e se a análise está configurada para representar essa fronteira. Um nome de servidor ou uma dependência MCP no manifesto não prova que o caminho esteja a ser analisado.

As notas da versão 2.27.6 atualizam, separadamente, o JDK incluído e o comportamento da extração de Java. Esta é uma questão de manutenção do runtime da ferramenta de análise. Não deve ser confundida com a aplicação de patches ao JDK da aplicação analisada.

## Valide todo o pipeline de análise

Registe a versão da CLI ou da ação, os pacotes de consultas, a configuração da linguagem e o ambiente de compilação antes de comparar resultados. Guarde essas entradas com a evidência da análise para que outro engenheiro possa reproduzir a comparação.

Comece com um repositório representativo e verifique a extração da base de dados, a conclusão da análise e o envio dos resultados. Um pipeline sem novos alertas pode estar a funcionar corretamente, estar mal configurado ou analisar menos código do que o esperado. Confirme o que foi efetivamente executado.

Depois, reveja uma amostra dos resultados alterados com o responsável pelo repositório. Um novo alerta pode refletir melhor modelação, em vez de código vulnerável introduzido recentemente; um alerta que desaparece pode refletir uma melhoria de precisão, em vez de uma correção da aplicação. A comparação exige uma explicação, não apenas uma contagem.

## Tenha em conta o ambiente de alojamento

O GitHub indica que as novas versões do CodeQL são disponibilizadas automaticamente no code scanning do GitHub.com, enquanto o Enterprise Server segue o seu próprio calendário de lançamento. As instalações da CLI geridas pela equipa e as dependências do pipeline fixadas numa versão precisam de um inventário separado. Verifique o percurso de atualização suportado para o ambiente utilizado.

A [disponibilidade para repositórios privados](https://docs.github.com/en/code-security/reference/code-scanning/troubleshoot-analysis-errors/private-repository-enablement) depende dos direitos de utilização da oferta de segurança do GitHub aplicável; não assuma que as condições dos repositórios públicos se aplicam a um parque interno. Inclua o tempo do runner e o esforço de manutenção na avaliação, sobretudo para grandes bases de código compilado.

Não foi executada nenhuma análise de repositório para este artigo. O próximo passo proposto é uma comparação limitada da atualização, com a configuração preservada, resultados revistos e um plano de reversão. O resultado deve explicar o que mudou na análise e por que melhora a cobertura desse repositório, em vez de depender apenas de um número de versão superior.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
