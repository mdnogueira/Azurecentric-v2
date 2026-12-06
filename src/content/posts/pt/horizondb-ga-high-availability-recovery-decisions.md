---
title: "O HorizonDB tem disponibilidade geral: escolha o limite de falha que precisa de suportar"
description: "Uma base de dados pode ter disponibilidade geral e ainda assim exigir várias decisões importantes antes de ser adequada para a sua aplicação."
pubDate: "2026-11-17T18:35:00+00:00"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "backup-dr"
tags: ["azure-horizondb", "high-availability", "disaster-recovery", "postgresql"]
translationKey: "horizondb-ga-high-availability-recovery-decisions"
draft: false
---

![Captura da documentação Microsoft: configuração do HorizonDB com redundância entre zonas](/assets/images/news-catchup-20261206/horizondb-ha.pt.svg)

Exemplo da documentação Microsoft. A captura mantém a indicação Preview e custos ilustrativos; considere o estado de lançamento e as orientações de preços atuais discutidos abaixo. [Fonte](https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-configure-high-availability)

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Uma base de dados pode ter disponibilidade geral e ainda assim exigir várias decisões importantes antes de ser adequada para a sua aplicação. Para o Azure HorizonDB, comece por identificar a falha que precisa de suportar e o tempo que pode permitir gastar na recuperação.

A Microsoft [anunciou a disponibilidade geral do HorizonDB no Ignite a 17 de novembro](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/). Este artigo de acompanhamento foca-se na disponibilidade e na recuperação, em vez de assumir que o estado de lançamento de um produto estabelece a resiliência de uma aplicação. O Fabric HorizonDB e outras capacidades em pré-visualização não devem ser tratados como o mesmo compromisso de disponibilidade.

## Interprete literalmente a opção de alta disponibilidade

O [guia de configuração](https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-configure-high-availability) distingue a colocação redundante por zona de Qualquer zona. A redundância por zona requer nós de computação em zonas de disponibilidade diferentes e falha na configuração se a capacidade necessária entre zonas não estiver disponível. A opção Qualquer zona permite uma colocação flexível e não garante a separação entre zonas.

Esta diferença deve constar de uma decisão de arquitetura, e não apenas de uma captura de ecrã do portal. Se sobreviver a uma interrupção de zona for um requisito, registe a opção selecionada e verifique a colocação resultante. Um nó primário e um em espera numa mesma zona não satisfazem esse mesmo requisito.

Uma aplicação de processamento de encomendas ilustrativa também precisa de restabelecer a ligação após uma interrupção da base de dados. Teste o comportamento de tentativa de repetição do cliente, o tratamento de ligações e os resultados das transações num ambiente não de produção. A comutação automática da base de dados, por si só, não demonstra que a aplicação evitou operações comerciais duplicadas.

## A recuperação regional necessita de outro plano

As [diretrizes de fiabilidade](https://learn.microsoft.com/en-us/azure/reliability/reliability-horizondb) descrevem o backup e a recuperação geo-redundantes para um novo cluster em cenários de falha regional. O restauro é um mecanismo diferente de um nó em espera na mesma região.

Registe o objetivo de recuperação, quem inicia o restauro e como a aplicação encontra o serviço de substituição. Inclua os controlos de acesso e a conectividade no exercício. Uma base de dados restaurada a que a aplicação não consegue aceder constitui uma recuperação incompleta.

Mantenha o exercício fundamentado no que foi observado: duração do restauro, dados disponíveis e os passos necessários para retomar o serviço. Não foi executado nenhum teste de recuperação para este artigo e este não faz qualquer afirmação garantida sobre o RTO ou o RPO.

## Verifique as limitações antes da migração

O [resumo atual](https://learn.microsoft.com/en-us/azure/horizondb/overview/overview) lista as limitações do serviço, incluindo a inexistência de uma atualização in-place de versão principal do PostgreSQL e restrições relacionadas com a combinação de chaves geridas pelo cliente com backup geo-redundante. Verifique estes aspetos contra os seus requisitos antes de selecionar o serviço. As regiões disponíveis e a capacidade de implementação também necessitam de uma verificação atualizada.

Orçamente a computação provisionada, o armazenamento da base de dados e o armazenamento de backup. Inclua a topologia adicional necessária para a disponibilidade, bem como um exercício de recuperação realista. Compare a configuração total com o serviço existente, em vez de comparar apenas um nó primário.

O teste de adoção proposto é concreto: a configuração escolhida satisfaz os requisitos de falha e recuperação da aplicação a um custo aceitável. A disponibilidade geral fornece-nos um serviço a avaliar; as evidências de aceitação da aplicação fornecem o motivo para a utilizar.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
