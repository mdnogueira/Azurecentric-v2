---
title: "Rede AKS em novembro: separar a conectividade entre clusters das NICs especializadas"
description: "As atualizações de rede do AKS em novembro abordam várias restrições diferentes."
pubDate: "2026-11-10"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "networking"
tags: ["azure-kubernetes-service", "networking", "cilium", "hpc"]
translationKey: "aks-networking-november-fleet-multi-nic-rdma"
draft: false
---

![Diagrama Microsoft da rede entre clusters com Fleet](/assets/images/news-catchup-20261206/aks-networking.pt.svg)

Exemplo de arquitetura entre clusters do Fleet, da Microsoft. As regiões ilustram uma topologia, não garantias de recuperação de desastres. [Fonte](https://techcommunity.microsoft.com/blog/azurenetworkingblog/what%E2%80%99s-new-in-aks-networking-connectivity-performance-and-observability/4571806)

Revisão retrospetiva. Anúncio original: 2026-11-10. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

As atualizações de rede do AKS em novembro abordam várias restrições diferentes. Tratá-las como uma única atualização tornaria mais difícil avaliar o que a sua aplicação necessita e que risco está a aceitar.

O [anúncio de 10 de novembro](https://techcommunity.microsoft.com/blog/azurenetworkingblog/what%E2%80%99s-new-in-aks-networking-connectivity-performance-and-observability/4571806) distingue a conectividade entre clusters da Fleet agora disponível (GA), o suporte para DRANET gerido e as dimensões de observabilidade configuráveis, dos pods com multi-NIC, que permanecem em pré-visualização pública. 

## A alcançabilidade entre clusters requer limites deliberados

[A documentação atual da Fleet](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-cross-cluster-networking) exige ACNS com Cilium e redes virtuais ligadas. Separa também os requisitos da sub-rede de pod e da sobreposição; uma rede não pode misturar os dois. Verifique a versão do Kubernetes e as restrições de endereçamento para o design que está a utilizar efetivamente.

Para uma aplicação ilustrativa dividida por dois clusters, comece com uma única dependência de serviço. Registe quem deve aceder a este serviço, quais os chamadores que devem ser negados e o que acontece quando o serviço remoto desaparece. O teste de aceitação deve incluir tráfego permitido e tráfego negado. A conectividade sem um teste de negação funcional é uma evidência incompleta.

Tornar um serviço alcançável a partir de outro cluster não replica os seus dados nem estabelece recuperação de desastres da aplicação. Estes necessitam de um design e testes próprios.

## Interfaces adicionais criam caminhos adicionais a proteger

Os [pods com multi-NIC](https://learn.microsoft.com/en-us/azure/aks/multiple-network-interfaces-for-pods-overview) adicionam interfaces secundárias através da Alocação Dinâmica de Recursos e do controlador DRAnet gerido. A funcionalidade está em pré-visualização. A Microsoft avisa especificamente que as NICs secundárias com IPs públicos contornam o Balanceador de Carga do Azure e o SNAT, exigindo regras de segurança de rede e firewall adequadas.

Este aviso deve constar da revisão de design, antes que qualquer pessoa ligue uma interface. Desenhe os caminhos primários e secundários, identifique onde a política é aplicada em cada um e confirme como a aplicação escolhe a sua rota. Não assuma que os controlos na interface primária protegem automaticamente todos os outros caminhos.

Para cargas de trabalho distribuídas de GPU, utilize o [guia gerido do DRANET](https://learn.microsoft.com/en-us/azure/aks/managed-support-for-dranet) separado para verificar as imagens de nó suportadas, as famílias de VM e a configuração. A capacidade de rede adicional não pode compensar hardware não suportado ou uma carga de trabalho que tem um estrangulamento noutro ponto.

## Recolha as evidências que irá realmente utilizar

A [documentação dos registos de rede de contentor](https://learn.microsoft.com/en-us/azure/aks/container-network-observability-logs) suporta um plano de investigação baseado no tráfego relevante. Comece com uma questão, como por exemplo, para qual destino está a tentar ligar-se uma carga de trabalho com falha. Decida quais as dimensões que respondem a essa questão e quanto tempo os registos precisam de estar disponíveis.

Orçamente as capacidades ACNS relevantes, computação, recolha de dados, retenção e transferência de rede. Mais telemetria pode melhorar a investigação, mas também aumenta o custo e a quantidade de informação operacional sensível retida.

Escolha uma restrição, estabeleça uma linha de base e avalie a capacidade correspondente num ambiente delimitado. A promoção deve depender da conectividade, política, comportamento de falha e comparação de custos. Isso dá à equipa de plataforma uma decisão de adoção fundamentada, em vez de uma coleção de funcionalidades ativadas.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
