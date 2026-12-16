---
title: "Bicep 0.50.24: gerar a referência e preservar as orientações de operação"
description: "Experimente a documentação GA num módulo Bicep, preserve o contexto de operação e distinga as ferramentas estáveis das funcionalidades experimentais."
pubDate: "2026-12-15T20:17:23Z"
language: "pt-PT"
category: "automation"
tags: ["bicep", "infrastructure-as-code"]
translationKey: "bicep-0-50-24-documentation-generation-pilot"
draft: false
---

Se mantém módulos Bicep reutilizáveis, provavelmente mantém duas descrições da mesma interface: o código e um README. Um parâmetro muda num sítio e a explicação no outro pode ficar desatualizada sem ninguém reparar. O Bicep 0.50.24 oferece um ponto de partida mais direto para esse trabalho de manutenção.

A [versão de 15 de dezembro](https://github.com/Azure/bicep/releases/tag/v0.50.24) torna o comando `bicep doc generate` geralmente disponível. O comando produz documentação dos módulos através de modelos Scriban. Uma forma útil de avaliar a adoção é experimentá-lo num módulo, comparar o resultado com a documentação existente e decidir que partes devem ser geradas.

![Manual ilustrado de um módulo Bicep, com separadores para a interface, exemplos e notas de operação.](/images/news/bicep-module-handbook-pt.svg)

*Ilustração criada para este artigo. Representa um manual conceptual de um módulo; não é um ecrã do produto nem um resultado gerado pelo comando.*

## Comece pela documentação que já mantém

Considere um módulo de armazenamento hipotético. A referência dos parâmetros pode descrever nomes, tipos e valores predefinidos, enquanto as notas de operação explicam por que motivo a equipa escolheu uma opção de redundância, quem é responsável pela recuperação e que permissões são necessárias para a implementação. Ambas as partes são importantes para quem utiliza o módulo.

O [guia associado a esta versão](https://github.com/Azure/bicep/blob/v0.50.24/docs/docs-commands.md) descreve um modelo de documentação que contém metadados do módulo, tipos de recursos, parâmetros, saídas, declarações exportadas, referências e exemplos locais de utilização. Isto fornece material estruturado útil ao modelo de apresentação. Não demonstra que a arquitetura do módulo é adequada à sua carga de trabalho nem explica decisões que nunca foram registadas no código.

Mantenha esta distinção ao escolher o modelo. Uma referência da interface gerada pode acompanhar as orientações de arquitetura e operação mantidas pela equipa. Substituir um README cuidadosamente escrito por uma tabela de parâmetros maior faria perder informação útil.

## Inspecione o resultado antes de escrever um README

Confirme que executável será efetivamente usado pela tarefa de documentação. As [orientações de instalação da Microsoft](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install) explicam que a CLI do Azure gere a sua própria instância do Bicep e não coloca esse executável no PATH. Por isso, o comando autónomo `bicep`, o servidor de linguagem do editor e uma chamada através da CLI do Azure podem usar versões diferentes.

Para uma primeira inspeção, a chamada documentada `bicep doc generate ./main.bicep --stdout` produz a documentação de um módulo sem escrever um ficheiro. Neste artigo, o comando foi conferido com o guia desta versão; não foi executado.

Sem uma opção de saída, o comando escreve `README.md` junto do módulo. Defina como preservar o texto existente antes de acrescentar essa forma a um pipeline. O nome anterior, `bicep docs`, continua disponível como alias de compatibilidade, com um aviso de descontinuação.

O comando compila o módulo antes de produzir a documentação. Normalmente é necessário restaurar os módulos externos, pelo que o ambiente de compilação precisa de acesso a essas dependências. A opção `--no-restore` ignora o restauro; utilize-a apenas quando os artefactos necessários já estiverem disponíveis. Não resolve a ausência de dependências.

A geração em lote tem limitações práticas. A opção `--stdout` aceita um único módulo e não pode ser combinada com `--pattern`, `--outdir` ou `--outfile`. Uma execução com padrões pode produzir documentação dos módulos válidos mesmo quando outros apresentam diagnósticos de compilação, e as falhas devolvem um código de saída diferente de zero. Inspecione o estado de saída e o conjunto de ficheiros produzidos.

Há uma inconsistência na documentação que merece atenção: as notas da versão referem caminhos de configuração ao longo de cadeias `extends`, mas o guia de documentação ainda descreve a configuração pelo ficheiro mais próximo, sem combinar configurações de diretórios superiores, e apresenta a herança como trabalho futuro. Confirme a configuração efetiva de cada módulo antes de depender da herança de modelos ao nível do repositório.

## Defina uma verificação de aceitação útil

Escolha um módulo com um README existente, um exemplo local e um utilizador conhecido. Compare a referência de parâmetros e saídas produzida com o código. Confirme se os exemplos continuam a demonstrar a utilização pretendida. Depois, peça a um colega que identifique os pré-requisitos e as responsabilidades de operação recorrendo à documentação combinada proposta.

Repita a geração no ambiente que pretende usar em CI e reveja as diferenças. Fixe as versões da ferramenta e do modelo para poder avaliar as alterações deliberadamente. Mantenha a validação da implementação como uma verificação separada: produzir um documento com sucesso não testa o comportamento dos fornecedores de recursos, as permissões, as políticas ou a recuperação.

## As restantes novidades têm níveis de maturidade diferentes

A versão 0.50.24 também alarga a análise de valores seguros aos parâmetros dos módulos e acrescenta a deteção de valores seguros encaminhados para entradas não seguras. Estes diagnósticos são sinais úteis para a revisão; não demonstram que um módulo trata todos os segredos de forma segura.

A análise de fluxo condicional, as novas funcionalidades de aliases de artefactos e a biblioteca de testes .NET estão explicitamente identificadas como experimentais nas notas da versão. Não adquirem o estatuto GA do comando de documentação. A Microsoft também [exclui da assistência do Suporte ao Cliente os problemas causados por funcionalidades experimentais do Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview).

O Bicep é gratuito e de código aberto. A geração de documentação compila e produz o resultado localmente, em vez de implementar recursos no Azure. O tempo dos runners e quaisquer registos privados ou outros serviços utilizados continuam a precisar da sua própria avaliação de custos. Esta versão não oferece uma poupança medida para o seu repositório.

Comece onde a referência gerada elimina manutenção duplicada. Preserve as explicações que ajudam alguém a utilizar o módulo de forma responsável e alargue a adoção apenas depois de o resultado combinado ser mais fácil de manter e compreender.

**Marcos Nogueira**  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
