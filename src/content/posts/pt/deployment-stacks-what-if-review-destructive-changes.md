---
title: "Deployment Stacks what-if: reveja o que se torna não gerido antes de integrar a alteração"
description: "Uma revisão de modelo está incompleta se explicar o que será criado, mas ignorar o que deixará de ser gerido."
pubDate: "2026-11-16"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "automation"
tags: ["bicep", "azure-resource-manager", "infrastructure-as-code", "governance"]
translationKey: "deployment-stacks-what-if-review-destructive-changes"
draft: false
---

![Retrospetiva Microsoft de novembro: visualizador Bicep no Visual Studio Code](/assets/images/news-catchup-20261206/deployment-stacks.pt.svg)

Captura do visualizador Bicep na retrospetiva Microsoft de novembro. É um grafo de recursos, não o resultado do what-if de Stacks. [Fonte](https://techcommunity.microsoft.com/blog/azuregovernanceandmanagementblog/a-year-of-azure-deployments-highlights-from-2026/4571780)

Revisão retrospetiva. Anúncio original: 2026-11-16. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Uma revisão de modelo está incompleta se explicar o que será criado, mas ignorar o que deixará de ser gerido. Os Deployment Stacks tornam essa questão do ciclo de vida parte do desenho da implementação.

O [resumo das implementações Azure de 16 de novembro](https://techcommunity.microsoft.com/blog/azuregovernanceandmanagementblog/a-year-of-azure-deployments-highlights-from-2026/4571780) da Microsoft destaca a disponibilidade geral do Stacks what-if e melhorias em toda a cadeia de ferramentas de implementação. Esta retrospetiva baseia-se nesse resumo de novembro. Não se trata de uma alegação de que todas as funcionalidades discutidas aí foram lançadas pela primeira vez em novembro.

## Leia a ação do ciclo de vida antes da diferença

Um recurso removido de um modelo pode ter um resultado muito diferente, dependendo das definições de recursos não geridos do stack. O [guia what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks-what-if) distingue desanexar um recurso de o eliminar e explica como as alterações propostas são relatadas.

Antes de rever a saída, estabeleça o âmbito do stack, o modelo, os parâmetros e as definições do ciclo de vida. Caso contrário, um revisor pode aprovar um nome familiar sem perceber que um recurso omitido está agendado para eliminação.

Para um stack de plataforma partilhada ilustrativo, pergunte quem é o proprietário de cada recurso que se torna não gerido. Um componente que parece não ser utilizado pelo autor do modelo pode ainda assim conter dados ou servir outra equipa. A revisão das dependências deve ocorrer antes da aprovação, e não após uma implementação reportar sucesso.

## Mantenha a evidência ligada à entrada exata

Ao contrário da saída transitória do what-if de uma implementação normal, o stack what-if cria um recurso de resultado com nome. A documentação explica a sua retenção e recuperação. Isso dá à revisão algo mais concreto a que se referir, mas apenas se a entrada também for registada.

Mantenha a revisão do modelo, a revisão dos parâmetros, o âmbito de destino e a hora da avaliação junto do resultado. Se o modelo mudar após a revisão, gere um novo resultado. Se o ambiente tiver mudado materialmente, avalie-o novamente. Uma diferença previamente aprovada não é evidência sobre uma implementação diferente.

Trate os resultados não suportados e as diferenças não resolvidas como questões a investigar. A Microsoft documenta limitações de precisão; um relatório com aspeto limpo não é uma garantia do comportamento da aplicação.

## Separe a avaliação da autorização

O what-if não aplica as alterações de recursos previstas. Também não concede permissão para as aplicar. Um pipeline deve disponibilizar a avaliação ao revisor e manter a mutação posterior sob os controlos de implementação acordados.

Para recursos com suporte de dados, verifique a cópia de segurança e a recuperação separadamente. Uma eliminação prevista pode ser precisa e ainda assim ser a decisão empresarial errada. Da mesma forma, desanexar um recurso preserva-o, mas deixa uma questão de propriedade e gestão de desvio que alguém tem de aceitar.

Nenhuma implementação ou eliminação foi executada para este artigo. Antes de adotar uma alteração na cadeia de ferramentas, verifique as versões atuais suportadas da CLI, PowerShell ou pipeline e as permissões necessárias no âmbito de destino. Inclua a execução do pipeline, os resultados retidos e os serviços implementados na revisão do custo operacional, onde aplicável.

A melhoria útil é uma revisão que possa responder a três perguntas: quais as alterações, o que se torna não gerido e quem aceita a responsabilidade resultante. Essa é uma razão mais forte para adotar o Stacks what-if do que simplesmente adicionar outro passo verde no pipeline.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
