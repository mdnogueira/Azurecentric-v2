---
title: "Azure Cobalt 200: verifique a adequação a Arm64 antes de seguir o destaque"
slug: "azure-cobalt-200-arm64-adoption-checks"
description: "O Cobalt 200 está em disponibilidade geral. Verifique compatibilidade Arm64, regiões, quotas, modos do processador e custo total antes de migrar uma carga com agentes."
pubDate: "2026-12-05T00:26:06+00:00"
language: "pt-PT"
category: "compute"
tags: ["azure", "azure-compute", "arm64", "virtual-machines", "ai-infrastructure"]
translationKey: "azure-cobalt-200-arm64-adoption-checks"
draft: false
---

Vale a pena avaliar o Azure Cobalt 200 quando o processamento na CPU limita uma aplicação, incluindo as ferramentas e a orquestração em torno de um agente de IA. Comece por verificar a compatibilidade Arm64 e escolher uma carga de trabalho repetível. O destaque de desempenho do anúncio não demonstra que a sua aplicação será mais rápida ou terá um custo inferior.

O [anúncio do Cobalt 200 de 17 de novembro](https://azure.microsoft.com/en-us/blog/azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built-for-the-agentic-era/) comunica a disponibilidade geral em 14 regiões do Azure, incluindo Canada Central e UK South. O [anúncio mais abrangente do Ignite](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/) apresenta estas VMs a par da modernização e das operações com agentes. São decisões de adoção separadas: escolher um processador não exige adotar todos os serviços apresentados no anúncio da plataforma.

![Fotografia da Microsoft de uma placa de servidor Azure Cobalt 200, com os processadores e os módulos de memória.](/images/news/cobalt-200-server-microsoft.jpg)

*Imagem oficial da placa de servidor Cobalt 200, publicada no [anúncio da Microsoft](https://azure.microsoft.com/en-us/blog/azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built-for-the-agentic-era/). É uma fotografia do produto, não um sistema testado para este artigo.*

## Escolha o processador em função do trabalho real

O Cobalt 200 utiliza processadores Arm64. A Microsoft comunica um desempenho até 50% superior ao do Cobalt 100, e a [documentação do Cobalt](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/cobalt-overview) descreve um núcleo físico completo por vCPU. Trate este valor como um resultado comunicado pelo fornecedor que merece investigação, e não como uma promessa para todas as cargas de trabalho ou um desconto percentual na fatura.

Numa aplicação com agentes, distinga o trabalho local na CPU da inferência de modelos realizada noutro serviço. A execução de ferramentas, a compilação, a recuperação de informação e a orquestração podem beneficiar de uma CPU diferente. Um pedido lento a um modelo externo não se torna mais rápido apenas porque a aplicação que o envia passa para uma VM mais recente. Meça onde os pedidos gastam tempo antes de escolher um candidato à migração.

A [série Dpsv7](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dpsv7-series) fornece um ponto de partida concreto: 4 GiB de memória por vCPU, até 128 vCPUs e 512 GiB de memória. Não tem GPU nem outro acelerador indicado. É uma candidata para ambientes isolados de agentes e serviços baseados em CPU, não uma demonstração de que uma VM de uso geral substitui infraestrutura acelerada em todas as cargas de inferência.

O portefólio também inclui variantes D com menos memória, variantes E otimizadas para memória, variantes M com elevada capacidade de memória e variantes L otimizadas para armazenamento. Comece pelo conjunto de dados em utilização, pelo percurso de armazenamento e pela concorrência da aplicação. Escolher a maior família por a aplicação ter o rótulo de IA é uma forma cara de descobrir que o estrangulamento estava noutro ponto.

## Verifique a imagem, o armazenamento e a localização

Uma VM Arm64 precisa de uma imagem de sistema operativo Arm64. Verifique os binários da aplicação, bibliotecas nativas, imagens de contentores e agentes operacionais para essa arquitetura. Uma imagem de aplicação compilada com sucesso numa estação x64 não demonstra, por si só, que o mesmo artefacto funciona em Arm64. Confirme a combinação de sistema operativo e software suportada, em vez de assumir que o suporte genérico para Windows ou Linux se aplica a todas as imagens.

A Dpsv7 acrescenta requisitos específicos. A documentação exige uma imagem de sistema operativo com suporte NVMe e rede acelerada. Suporta VMs de Geração 2, enquanto a Geração 1, a virtualização aninhada, os discos de sistema operativo efémeros e a migração em direto são indicados como não suportados. Compare estas restrições com a implementação e o desenho de recuperação existentes antes de tratar a mudança como uma simples alteração de tamanho.

O armazenamento merece uma verificação própria. A Dpsv7 não tem disco local; a variante relacionada Dpdsv7 disponibiliza armazenamento local. A [orientação sobre discos temporários](https://learn.microsoft.com/en-us/azure/virtual-machines/azure-vms-no-temp-disk) avisa que o armazenamento temporário local não é persistente. Se uma aplicação depende de um caminho para ficheiros temporários, de espaço de swap ou de uma cache local, documente o comportamento dessa dependência no tamanho escolhido e após recriar a VM. Guarde o estado duradouro em armazenamento concebido para persistência.

A disponibilidade geral também tem limites geográficos. O anúncio identifica 14 regiões e apresenta a expansão para 23 até ao final de 2026 como um plano. Esse número futuro não corresponde à disponibilidade atual. Consulte o [catálogo de disponibilidade regional](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/table) e o tamanho exato oferecido à sua subscrição na região e zona pretendidas.

Por fim, verifique as quotas de vCPU regionais e da família de VMs. A [documentação de quotas](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas) distingue a autorização para implementar da capacidade disponível. Ter quota suficiente não garante a alocação do tamanho pedido. Um piloto bem-sucedido numa localização não demonstra capacidade para uma implementação de produção noutra.

## Inclua o modo do processador na comparação

O Cobalt 200 disponibiliza uma escolha que deve constar do registo de teste. A [documentação de Processor Mode](https://learn.microsoft.com/en-us/azure/virtual-machines/vm-processor-mode) descreve **Deterministic** como o modo predefinido: 3,2 GHz constantes, sem aumento temporário da frequência. O modo **Opportunistic** pode atingir 3,6 GHz quando as condições de energia e temperatura o permitem. A frequência superior é condicional, não é desempenho reservado.

Nenhum dos modos tem um custo adicional; o preço da VM mantém-se. Isso não torna toda a experiência gratuita. A VM, os discos e os restantes serviços consumidos continuam a precisar de orçamento.

Numa comparação, mantenha a carga de trabalho e a configuração constantes e registe explicitamente o modo. Deterministic é um ponto de partida útil quando a repetibilidade importa. Pode valer a pena testar Opportunistic separadamente quando a prioridade é o débito ou a resposta a picos. Compare a latência sob carga e o trabalho concluído: um pico superior tem menos utilidade se o serviço falhar o objetivo de tempo de resposta.

A verificação documentada da propriedade do modo do processador confirma a definição configurada. Não mede a frequência atual nem demonstra que o aumento de frequência está ativo. Este artigo não inclui comandos de implementação, e não foram realizadas alterações de modo nem testes de desempenho.

## Decida com um piloto e um registo completo de custos

Use a [página de preços das VMs Linux](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/) para verificar a região, o tamanho, o sistema operativo e a opção de compra escolhidos. A documentação Dpsv7 indica expressamente que o armazenamento em disco é faturado separadamente. Inclua o armazenamento, a rede e os serviços operacionais efetivamente utilizados, bem como o esforço de engenharia necessário para validar a plataforma Arm64. O destaque do lançamento não implica um preço fixo nem uma poupança.

Um registo proposto para o piloto pode tornar a decisão concreta:

| Verificação | Evidência a guardar |
| --- | --- |
| Compatibilidade | Imagem e dependências Arm64, suporte NVMe e suporte dos agentes operacionais |
| Localização | Tamanho, região e zona exatos, quotas e alocação bem-sucedida |
| Desempenho | Versão da carga, concorrência, modo do processador, débito e distribuição dos tempos de resposta |
| Fiabilidade | Comportamento de recriação e recuperação, estado duradouro e visibilidade operacional |
| Custo | Consumo real da VM e dos serviços de apoio para trabalho concluído comparável |

Este é um plano de avaliação, não um relatório de testes já realizados. Defina os critérios de aceitação e o percurso de reversão antes de gastar no piloto. Um serviço Cobalt 100 já nativo de Arm representa um exercício de migração diferente de uma aplicação x64 com dependências nativas não suportadas.

A decisão útil é saber se a configuração escolhida cumpre o nível de serviço exigido a um custo total aceitável, com um modelo operacional que a equipa consegue suportar. Separe essa decisão de uma eventual introdução de agentes de implementação ou operações automatizadas. É possível adotar novo processamento de forma deliberada sem transformar uma avaliação de hardware na substituição de toda a plataforma.

[Marcos Nogueira](https://www.linkedin.com/in/mdnoga/)
