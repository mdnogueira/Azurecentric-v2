---
title: "Pré-versão do Az 17.2.0: verifique a automação antes de mudar o executor"
slug: az-17-2-prerelease-automation-compatibility
description: "A pré-versão com etiqueta de janeiro chegou a 30 de dezembro. Verifique a validação de implementações, o SDK do NetApp Files e as dependências dos módulos."
pubDate: 2026-12-30T14:55:57Z
language: pt-PT
category: powershell
tags: ["powershell", "azure", "automation", "bicep", "azure-key-vault"]
translationKey: az-17-2-prerelease-automation-compatibility
draft: false
---

![Exemplo da documentação da Microsoft com o resultado de what-if e alterações propostas a propriedades.](/images/news/az-17-2-what-if-example.png)

*Exemplo do Microsoft Learn de uma pré-visualização de implementação. É um resultado da documentação existente, não um teste do Az 17.2.0 nem uma captura do meu ambiente. [Fonte: Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if).*

Uma atualização da automação merece mais atenção quando altera a validação de uma implementação ou o carregamento de um módulo ao lado de outro. A [pré-versão do Az 17.2.0 no GitHub](https://github.com/Azure/azure-powershell/releases/tag/v17.2.0-January2027), publicada a 30 de dezembro, dá às equipas de Azure vários casos concretos para a próxima verificação de compatibilidade.

A etiqueta refere janeiro de 2027, mas a data de publicação é 30 de dezembro de 2026. O GitHub identifica-a como **prerelease**, e a descrição da versão está vazia. Os detalhes seguintes vêm do [registo de alterações guardado nessa etiqueta exata](https://github.com/Azure/azure-powershell/blob/v17.2.0-January2027/ChangeLog.md). Não demonstram que o pacote já esteja disponível através do instalador que utiliza, nem que todas as funcionalidades subjacentes do Azure estejam em disponibilidade geral.

## Comece pelos scripts que tomam decisões de implementação

O Az.Resources 10.3.0 indica uma correção para cmdlets de implementação que ignoravam `-ValidationLevel`. Também passa a invocar a CLI do Bicep através do caminho completo do executável resolvido a partir de PATH. Ambos os pontos devem entrar numa verificação de regressão do pipeline: que nível de validação pediu o processo e que executável do Bicep escolheu o executor?

A [orientação atual sobre what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if) distingue validação apenas do modelo, validação pelos fornecedores de recursos e verificações dos fornecedores com permissões de leitura através de `ProviderNoRbac`. Uma pré-visualização executada com menos permissões não demonstra que a identidade de implementação consiga efetuar a escrita. Mantenha essa distinção no registo da análise.

Para um modelo existente representativo, compare o executor com versões fixadas com um executor candidato isolado. Registe versões dos módulos, identidade, âmbito, nível de validação pedido e diagnósticos. Analise diferenças inesperadas antes de aceitar uma nova referência. Uma execução sem erros é apenas parte dessa comparação; o what-if pode deixar partes de uma implementação por avaliar.

## Três verificações de compatibilidade a priorizar

| Área no registo de alterações da etiqueta | O que verificar na automação |
| --- | --- |
| O **Az.NetAppFiles 2.1.0** atualiza o SDK de gestão e remove desse SDK operações e tipos de subvolumes descontinuados, bem como propriedades `EnableSubvolumes`. Os construtores gerados também mudam. | Procure construção direta de modelos do SDK e acesso a propriedades, além dos nomes dos cmdlets exportados. A etiqueta também altera `OpenLDAP` para `OpenLdap`. Valide valores serializados e a estrutura esperada dos resultados. |
| O **Az.KeyVault 6.7.0 / Az.CosmosDB 1.23.0** passam a usar `Azure.Security.KeyVault.Keys` 4.11.0. O Key Vault exige Az.Accounts 5.5.5 ou posterior. | Quando os dois módulos partilham um processo, teste-os em conjunto com versões compatíveis das dependências. Importar um módulo isoladamente não demonstra que o processo combinado funcione. |
| O **Az.Monitor 8.1.1** corrige `Update-AzAutoscaleSetting` quando não aplicava alterações a definições existentes. | Num caso de regressão fora de produção, confirme a definição resultante após a atualização. Não confunda um pedido aceite com a configuração final pretendida. |

A entrada do NetApp Files refere-se especificamente ao SDK de gestão. Versões anteriores do módulo já tinham removido cmdlets de subvolumes descontinuados; isto não significa que todos esses cmdlets tenham desaparecido pela primeira vez hoje. O registo de alterações não fornece uma substituição direta para cada chamada afetada do SDK.

## Preste atenção aos avisos antes de se tornarem falhas

A entrada do Key Vault acrescenta um aviso quando o URI de `-Id` de um cmdlet de segredos não usa HTTPS ou não corresponde ao sufixo DNS do Key Vault do ambiente Azure ativo. O bloqueio é descrito como uma alteração **futura**. Analise a construção desses URI nos scripts, incluindo as definições de ambientes de cloud privada, em vez de apresentar o aviso atual como um bloqueio já aplicado.

Vários módulos também indicam suporte novo ou alargado para Change Safety. Essa indicação, por si só, não explica a interação ou o comportamento não interativo de todos os comandos. Confirme a ajuda e o comportamento dos cmdlets exatos usados pelos seus processos. Não há aqui fundamento para prometer um pedido de confirmação universal nem para recomendar uma forma genérica de o contornar.

## Decida quando o candidato merece entrar num executor

A [orientação de instalação da Microsoft](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell) recomenda uma versão suportada do PowerShell 7 ou posterior. Mantenha o ambiente candidato separado do executor dos processos de produção e registe um conjunto reproduzível de módulos antes de comparar resultados. Este artigo não apresenta um comando de instalação para um pacote cuja disponibilidade nos canais de distribuição não foi confirmada.

O compromisso prático é simples: teste cedo quando estas correções resolvem um problema real de dependências ou implementação; conserve o executor conhecido enquanto houver dúvidas de compatibilidade. Mantenha disponível a imagem ou o conjunto anterior de pacotes para reversão.

Não foi efetuada qualquer implementação no Azure nem qualquer teste de compatibilidade de módulos para este artigo. As verificações propostas destinam-se ao seu ambiente. As notas da pré-versão também não dão novas garantias de preço ou disponibilidade regional dos serviços envolvidos; confirme os pré-requisitos e os custos antes de executar testes que criem ou alterem recursos do Azure.

Até à próxima,

**Marcos Nogueira**  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
