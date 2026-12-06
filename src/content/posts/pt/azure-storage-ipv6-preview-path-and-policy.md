---
title: "Pré-visualização IPv6 do Azure Storage: validar toda a rota, não apenas o registo DNS"
description: "Um ponto final IPv6 é uma parte do caminho de uma aplicação IPv6."
pubDate: "2026-11-30"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "networking"
tags: ["azure-storage", "ipv6", "networking", "preview"]
translationKey: "azure-storage-ipv6-preview-path-and-policy"
draft: false
---

![Imagem do anúncio Microsoft da preview pública IPv6 do Azure Storage](/assets/images/news-catchup-20261206/storage-ipv6.pt.svg)

Imagem oficial do anúncio da Microsoft. [Fonte](https://techcommunity.microsoft.com/blog/AzureStorageBlog/public-preview-connect-natively-over-ipv6-for-azure-storage/4576695)

Revisão retrospetiva. Anúncio original: 2026-11-30. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

Um ponto final IPv6 é uma parte do caminho de uma aplicação IPv6. O cliente, a resolução de nomes, a rota, os controlos de segurança e a autenticação têm de estar em conformidade antes que a alteração seja útil.

O [anúncio de 30 de novembro](https://techcommunity.microsoft.com/blog/AzureStorageBlog/public-preview-connect-natively-over-ipv6-for-azure-storage/4576695) da Microsoft coloca a conectividade nativa IPv6 do Azure Storage em pré-visualização pública para acesso REST e SDK em todas as regiões públicas do Azure. Os pontos finais IPv4 existentes continuam disponíveis. Este acompanhamento centra-se no planeamento de uma avaliação incremental, em vez de alterar todos os pontos finais de uma aplicação de uma só vez.

## Começar com um caminho de acesso real

Escolha uma aplicação cujo caminho de rede compreenda. Registe o ponto final atual, o método de autenticação, as operações esperadas e os controlos que restringem o acesso. Mantenha o teste inicial em dados não sensíveis.

O anúncio descreve nomes de host de pontos finais IPv6 separados e um registo de pré-visualização antes de os ativar numa conta. Siga o [guia de integração atual](https://learn.microsoft.com/en-us/azure/storage/common/storage-ipv6-endpoints) para a conta e serviço exatos. Isto limita a pré-visualização a contas GPv2, exclui Azure Files SMB/NFS e Blob NFS/SFTP, e indica que os pontos finais de serviço não suportam IPv6. Uma regra de rede virtual pode, portanto, impedir o acesso ao ponto final público IPv6. Não remova um controlo de rede existente apenas para fazer passar o teste; reveja primeiro o design alternativo. Limite o teste à rota REST ou SDK documentada: a presença do Azure Files numa lista de serviços não deve ser interpretada como uma promessa abrangente sobre todos os protocolos de ficheiros e clientes.

Uma pesquisa bem-sucedida prova apenas que um nome é resolvido. Não mostra que a aplicação utiliza a família de endereços esperada ou que os controlos intermédios permitem a ligação pretendida.

## Comprovar a política em ambas as direções

Para um carregador ilustrativo, teste uma leitura ou escrita permitida e um pedido deliberadamente não autorizado contra a mesma conta de teste. Confirme que a operação válida tem sucesso e que a inválida é recusada pelo motivo esperado. Capture o ponto final, a configuração do cliente e as evidências de diagnóstico relevantes, sem reter credenciais ou cargas úteis sensíveis.

Teste também o caminho de falha. O que faz a aplicação quando a rota IPv6 não está disponível? Um plano de contingência que funciona numa biblioteca pode não se comportar da mesma forma noutra. Observe-o em vez de assumir o seu comportamento.

Mantenha as alterações aos pontos finais separadas das alterações à autorização. Quando várias coisas mudam em conjunto, um sucesso inesperado pode ser mais difícil de explicar do que uma falha óbvia.

## Manter o acesso público e privado como designs separados

Um ponto final IPv6 público não é um ponto final privado. Se o requisito for conectividade privada, utilize as orientações de pré-visualização do Private Link separadas, ligadas no anúncio, e verifique a sua configuração suportada. Não substitua a acessibilidade pública apenas porque torna o primeiro teste mais fácil.

O anúncio indica que não há custo para ativar o suporte IPv6, continuando a aplicar-se a tarifação normal de transações de armazenamento. Isto não torna a avaliação total isenta de custos: as operações de dados e o design de rede ainda necessitam de um orçamento.

Utilize um implementação faseada com um responsável e um caminho de retorno para o ponto final estabelecido. O registo de aceitação útil mostra que a aplicação concluiu a sua operação, utilizou a rota pretendida e permaneceu sujeita aos controlos de acesso pretendidos. Uma verificação DNS verde por si só é um resultado demasiado pequeno para autorizar uma alteração mais ampla.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
