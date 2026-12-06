---
title: "Pré-visualização do Blob Turbo: medir o conjunto de trabalho antes de comprar mais desempenho"
description: "O armazenamento mais rápido é útil quando o armazenamento está a atrasar o trabalho útil."
pubDate: "2026-11-17"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "storage"
tags: ["azure-blob-storage", "storage", "hpc", "preview"]
translationKey: "blob-turbo-preview-measure-working-set"
draft: false
---

![Ilustração Microsoft do Turbo e dos restantes níveis do Blob Storage](/assets/images/news-catchup-20261206/blob-turbo.pt.svg)

Ilustração Microsoft dos níveis de armazenamento no anúncio de novembro; não representa um resultado de desempenho da aplicação. [Fonte](https://techcommunity.microsoft.com/blog/azurestorageblog/blob-storage-turbo-tier-high-performance-with-object-storage-scale-and-economics/4573491)

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

O armazenamento mais rápido é útil quando o armazenamento está a atrasar o trabalho útil. Isso parece óbvio, mas é fácil perder de vista quando surge um novo nível com valores de débito impressionantes.

O anúncio [Blob Turbo](https://techcommunity.microsoft.com/blog/azurestorageblog/blob-storage-turbo-tier-high-performance-with-object-storage-scale-and-economics/4573491) de novembro da Microsoft introduz uma pré-visualização que coloca o desempenho baseado em SSD ao lado de outros níveis numa conta de armazenamento elegível. Este é um artigo de atualização. A página mostra 17 de novembro no cabeçalho e 14 de novembro no rodapé de publicação; nenhum destes deve ser convertido numa hora de lançamento inventada.

## Identificar a parte do conjunto de dados que importa

O atrativo proposto é um conjunto de trabalho de alto desempenho mais reduzido, em vez de pagar para colocar todos os objetos no armazenamento mais rápido. A [documentação dos níveis de acesso](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) confirma que o Turbo está em pré-visualização e direciona os clientes elegíveis para orientações adicionais de integração.

Antes de solicitar acesso, distinguir três quantidades: o conjunto de dados total, os dados que um trabalho lê efetivamente e o subconjunto que este precisa repetidamente dentro de uma janela de tempo apertada. Elas podem ser muito diferentes.

Considere um pipeline de treino ilustrativo que retém meses de entradas, mas lê repetidamente uma partição recente. Meça o padrão de acesso dessa partição, os tamanhos dos objetos e a concorrência. Em seguida, verifique se o tempo de arranque, o tempo de transferência ou o tempo de processamento é o responsável pelo atraso. Um acesso mais rápido a um conjunto de dados que a aplicação raramente lê resolveria o problema errado.

## Tratar a elegibilidade da pré-visualização como uma restrição de arquitetura

O anúncio limita a elegibilidade da pré-visualização a contas GPv2 que utilizam LRS em regiões selecionadas, sujeito à capacidade. Obtenha a matriz atual de regiões elegíveis e de funcionalidades através da integração antes de alterar o desenho de uma conta. Não assuma a compatibilidade com a sua escolha de redundância existente.

Isso merece atenção particular onde uma carga de trabalho já depende da resiliência de zona ou geográfica. Uma avaliação de desempenho não deve enfraquecer silenciosamente o seu desenho de recuperação. Mantenha o conjunto de dados de teste recuperável e definir qual resultado justificaria uma arquitetura de produção diferente.

Este artigo não inclui nenhuma promessa de débito. Os exemplos da Microsoft descrevem configurações de teste específicas; não são medições da latência da sua aplicação, da utilização da GPU ou do tempo de conclusão.

## Comparar a fatura do trabalho completo

Execute uma linha de base representativa e uma avaliação da configuração candidata com a mesma entrada e um estado de cache documentado. Registe o tempo de conclusão da aplicação, os dados lidos e escritos, as tentativas de repetição, a ocupação do processamento e a configuração de armazenamento. Repita o suficiente para distinguir uma melhoria útil de um resultado de cache quente.

Para a comparação financeira, inclua capacidade, operações, movimentação de dados, tempo de computação e esforço operacional. Uma estimativa de capacidade mais baixa não é necessariamente uma fatura total mais baixa. Confirme o preço atual da pré-visualização e a elegibilidade diretamente; nenhuma percentagem de poupança universal decorre do anúncio.

O critério de adoção deve ser suficientemente simples para explicar ao responsável pela aplicação: este conjunto de trabalho definido produz uma melhoria medida que vale o seu custo adicional, sem perder a proteção necessária. Se isso não puder ser demonstrado, mantenha o nível atual e investigar o estrangulamento real.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
