---
title: "Windows Server 2028 preview: teste as predefinições reforçadas antes de planear uma atualização"
description: "O resultado mais útil de uma pré-visualização do Windows Server é frequentemente uma lista de pressupostos que já não se aplicam."
pubDate: "2026-11-17"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "windows-server"
tags: ["windows-server", "hyper-v", "security", "preview"]
translationKey: "windows-server-2028-preview-hardening-readiness"
draft: false
---

![Camadas de segurança do Server Core: identidade, rede, código e administração](/assets/images/news-catchup-20261206/server-2028.pt.svg)

Ilustração editorial deste artigo; não é uma captura de produto.

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

O resultado mais útil de uma pré-visualização do Windows Server é frequentemente uma lista de pressupostos que já não se aplicam. O Windows Server 2028 dá aos administradores uma razão para elaborar essa lista agora, particularmente em torno das predefinições de segurança e do acesso de gestão.

A Microsoft [anunciou a pré-visualização pública a 17 de novembro](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/windows-server-2028-a-trusted-foundation-for-an-evolving-enterprise/4574112). Utilize-o para planear uma avaliação em laboratório; as atualizações de produção exigem uma decisão de suporte separada. A distinção é importante para anfitriões de virtualização e cargas de trabalho em cluster, onde um sistema operativo funcional é apenas uma parte de um serviço suportado.

## Comece com um limite de compatibilidade

O [anúncio do Hardened Server Core](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/announcing-hardened-server-core-for-windows-server-insiders/4574239) identifica a compilação 29706 do Insider como o ponto de partida para instalações com segurança reforçada. Avisa também que a autenticação legada, protocolos mais antigos e algumas ferramentas de gestão podem exigir alterações.

Isso sugere um desenho de laboratório prático. Mantenha o anfitrião candidato isolado das credenciais e dados de produção. Liste os caminhos de gestão que espera necessitar antes de alterar qualquer coisa: acesso à consola, administração remota, monitorização, aplicação de patches e backup. Em seguida, teste cada caminho utilizando a conta e as restrições de rede destinadas ao ambiente final.

Uma incapacidade de ligação é uma evidência útil. A remoção imediata de um conjunto de definições de segurança pode fazer o sintoma desaparecer, enquanto oculta qual a dependência que o causou.

## Avalie a política efetiva

A Microsoft explica que algumas predefinições reforçadas estão incorporados na imagem e podem aparecer como Não Configurados nos relatórios familiares de Política de Grupo. O anúncio aponta para o MSHardenedPolicyEval para avaliar a configuração imposta.

Para o registo do laboratório, capture a compilação do SO, a opção de instalação, as políticas aplicadas e a operação específica que falhou. Se uma exceção for necessária, descreva a dependência, a definição alterada e o proprietário que a irá rever. Evite transformar uma solução alternativa temporária numa linha de base para todos os servidores.

Por exemplo, um conetor de monitorização ilustrativo pode depender de um método de autenticação que o anfitrião com segurança reforçada recusa. A comparação útil é entre atualizar esse conetor e aceitar uma exceção delimitada. Um recuo generalizado do endurecimento tornaria essa decisão impossível de rever.

## Mantenha separadas as decisões de plataforma e de carga de trabalho

A pré-visualização mais ampla inclui investimentos em armazenamento, segurança, gestão e IA híbrida. A disponibilidade varia entre esses investimentos; o anúncio não é uma promessa de que todas as capacidades estejam concluídas, disponíveis em hardware existente ou suportadas para todas as cargas de trabalho convidadas.

Para a avaliação do Hyper-V ou de alta disponibilidade, adicione ao plano do laboratório a inicialização do convidado, a restauração de backup, a recuperação da gestão e o comportamento de reconexão da aplicação. Estes são critérios de aceitação propostos, não testes realizados para este artigo. Obtenha os requisitos atuais de hardware, fornecedor e licenciamento antes de se comprometer com uma atualização ou compra de equipamento.

O primeiro produto final deve ser um registo de compatibilidade com evidências e proprietários. Uma vez que este exista, uma decisão de produção posterior pode comparar o valor das alterações com o custo de resolver dependências reais, em vez de confiar no sucesso aparente de uma única instalação.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
