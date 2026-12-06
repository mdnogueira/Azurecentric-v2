---
title: "Azure Catalyst e Azure Local: manter as verificações de migração por trás do novo nome"
description: "Uma nova experiência de migração pode facilitar a navegação num parque de sistemas."
pubDate: "2026-11-17T18:35:00+00:00"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "hybrid-migration"
tags: ["azure-local", "azure-migrate", "hyper-v", "linux", "migration"]
translationKey: "azure-catalyst-local-hyper-v-linux-migration-checks"
draft: false
---

![Documentação Microsoft: definições do destino de replicação do Azure Local](/assets/images/news-catchup-20261206/catalyst-local.pt.svg)

Exemplo da documentação Microsoft; o portal capturado ainda usa o nome Azure Migrate. [Fonte](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-whats-new?view=azloc-2611)

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Uma nova experiência de migração pode facilitar a navegação num parque de sistemas. Não consegue, contudo, estabelecer que um convidado Linux arrancará corretamente após a migração ou que uma aplicação pode tolerar a mudança definitiva.

O [anúncio do Azure Catalyst](https://azure.microsoft.com/en-us/blog/introducing-azure-catalyst-agentic-modernization-and-new-ai-infrastructure-innovations/) de 17 de novembro integra a migração e a modernização numa experiência mais abrangente. As [notas de lançamento do Azure Local de novembro](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-whats-new?view=azloc-2611) explicam a mudança do Azure Migrate e o fluxo de descoberta e replicação unificado. Os projetos e appliances existentes continuam a funcionar; algumas ferramentas e documentação ainda utilizam o nome antigo.

Este ponto de situação concentra-se nas verificações operacionais por trás dessa transição.

## Verificar a rota antes de iniciar a replicação

Os [requisitos de migração Hyper-V](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-hyperv-requirements?view=azloc-2611) e as [Perguntas Frequentes sobre migração](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migrate-faq?view=azloc-2611) continuam a descrever a migração de Hyper-V para Azure Local como em pré-visualização (preview). A disponibilidade geral (GA) da oferta Catalyst mais abrangente não torna todas as rotas de migração disponíveis de forma geral.

Verifique a matriz atual para o anfitrião de origem, o sistema operativo convidado, a disposição dos discos, os appliances e a versão de destino. Utilize os requisitos para a sua rota de migração exata, em vez de um exemplo VMware bem-sucedido ou de uma captura de ecrã mais antiga. Confirme as funções Azure atribuídas às pessoas que descobrem, configuram e executam a migração.

As notas de novembro incluem a pré-visualização da migração do Azure Government e alterações ao fluxo do portal. A geografia do Azure Government, a colocação de metadados e os requisitos do inquilino merecem a sua própria revisão; não devem ser inferidos a partir de um tutorial da nuvem pública.

## Um disco Linux replicado não é um teste de arranque

O [guia de problemas conhecidos](https://learn.microsoft.com/en-us/azure/azure-local/migrate/migration-known-issues?view=azloc-2611) documenta falhas de arranque do Linux onde o initramfs carece dos módulos Hyper-V necessários. Isso é um lembrete útil para verificar o caminho de arranque do convidado antes de aceitar um trabalho de replicação como bem-sucedido.

Para uma VM de aplicação Linux ilustrativa, o registo de aceitação deve identificar a distribuição e o kernel, os controladores necessários, a configuração de rede e as dependências de arranque da aplicação. Teste se a cópia migrada arranca e atinge as suas dependências numa rede de validação isolada. Um simples prompt de login não demonstra que a aplicação está pronta.

Qualquer reparação do initramfs é uma alteração ao convidado. Mantenha uma cópia recuperável, siga o procedimento suportado pela distribuição e agende uma janela de manutenção adequada. Nenhuma reparação de convidado ou migração foi executada para este artigo.

## Definir a mudança definitiva e o caminho de regresso

Antes da movimentação final, acordem quem interrompe as escritas, quem confirma a atualidade dos dados e quem autoriza o tráfego para a nova instância. Inclua alterações de DNS ou de endereço, credenciais, monitorização, backup e o tratamento da VM original. Duas cópias graváveis da mesma aplicação podem criar um problema de recuperação maior do que a própria migração.

Orçamente a infraestrutura de destino, o armazenamento replicado, a conectividade e o tempo de pessoal necessário para a validação. Uma avaliação de modernização não é uma estimativa completa dos custos de migração.

Utilize o Catalyst para organizar o trabalho. Aceite cada carga de trabalho apenas quando as evidências de arranque, conectividade, aplicação e recuperação estiverem completas. Isso mantém a decisão de migração ligada ao serviço que precisa de executar, mesmo enquanto os nomes do portal e do produto evoluem.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
