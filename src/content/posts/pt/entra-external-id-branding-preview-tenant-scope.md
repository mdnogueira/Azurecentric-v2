---
title: "Personalização do External ID em pré-visualização: confirme o impacto em todo o tenant"
slug: entra-external-id-branding-preview-tenant-scope
description: "Analise a pré-visualização de personalização do External ID: âmbito do tenant, limites da autenticação, idiomas e custos antes de um piloto."
pubDate: 2026-12-17T20:34:41Z
language: pt-PT
category: identity-access
tags: [microsoft-entra, external-id, identity]
translationKey: entra-external-id-branding-preview-tenant-scope
draft: false
---

![Exemplo da Microsoft de introdução de um código de verificação na experiência moderna de autenticação alojada do External ID.](/images/news/entra-external-id-modern-sign-in.gif)

*Fonte: [anúncio do Microsoft Entra](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/external-id-unveils-new-advanced-branding-and-visual-customizations-for-hosted-a/4581492). Demonstração oficial, não o meu tenant nem um resultado de teste.*

Um tema de início de sessão específico de uma aplicação parece uma alteração visual delimitada. Na nova pré-visualização de personalização do Microsoft Entra External ID, é preciso verificar essa premissa: **ativar a pré-visualização altera a experiência moderna de autenticação em todo o tenant externo**, mesmo quando atribui personalizações de marca específicas a aplicações individuais.

O [anúncio da Microsoft de 17 de dezembro](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/external-id-unveils-new-advanced-branding-and-visual-customizations-for-hosted-a/4581492) reúne a experiência Fluent, os estilos Basic e Advanced, HTML e JavaScript personalizados e uma interface renovada de temas de marca. Estas capacidades adicionais estão em **pré-visualização pública**, não em disponibilidade geral. A [visão geral atual](https://learn.microsoft.com/en-us/entra/external-id/customization-overview) continua a indicar **7 de dezembro de 2026 como data prevista da pré-visualização**. O anúncio é novo; essa documentação anterior impede que se descreva 17 de dezembro como uma data de primeira disponibilidade verificada.

## Decida o âmbito do tenant antes da paleta de cores

A pré-visualização aplica-se a **tenants externos do External ID**. Não estende as novas propriedades à imagem de marca da empresa ao nível do tenant nem a interfaces personalizadas construídas com autenticação nativa. O facto de os temas de marca existentes estarem em disponibilidade geral para tenants externos não coloca estas capacidades adicionais de pré-visualização em disponibilidade geral.

A Microsoft documenta uma diferença importante: os temas das aplicações delimitam as personalizações, enquanto a ativação da pré-visualização afeta a experiência de autenticação do tenant. Os fluxos de federação não são suportados, as experiências de utilizador final para administradores só são parcialmente suportadas e alguns ecrãs podem manter a experiência existente. Uma pré-visualização bem-sucedida de uma página de início de sessão não demonstra que todos os percursos afetados funcionem.

Um primeiro piloto útil utilizaria, por isso, um tenant externo de teste isolado, com aplicações e percursos representativos. Antes de considerar um tenant de produção, identifique as aplicações, as dependências de federação, os idiomas, os percursos dos administradores e os processos de recuperação. Se um fluxo não suportado for essencial, considere-o um motivo para suspender a implementação.

## Escolha a personalização mínima que responde à necessidade

O estilo Basic gera paletas coordenadas claras e escuras a partir de uma cor da marca. O estilo Advanced disponibiliza tokens de design suportados para pormenores como tipografia, espaçamento e contornos. Estas opções podem ser suficientes para uma experiência de início de sessão reconhecível sem assumir a manutenção de uma página personalizada.

A [documentação da experiência moderna](https://learn.microsoft.com/en-us/entra/external-id/modern-authentication-experience) também descreve recursos visuais separados para os modos claro e escuro e propriedades de orientação suportadas. Verifique ambos os modos com os seus textos e logótipos reais. As definições de marca não ativam métodos de autenticação nem alteram o fluxo de registo da aplicação.

Nesta pré-visualização, o CSS personalizado não é aplicado. A [documentação de estilos](https://learn.microsoft.com/en-us/entra/external-id/styling) descreve o modelo de tokens suportado. Não copie uma configuração antiga de CSS da imagem de marca da empresa para esta experiência presumindo que mantém as mesmas regras.

![Demonstração da Microsoft da experiência renovada de configuração de temas de marca.](/images/news/entra-external-id-branding-themes.gif)

*Fonte: o mesmo anúncio da Microsoft. O seletor de aplicações configura a atribuição do tema; não elimina o efeito documentado da ativação da pré-visualização em todo o tenant.*

## Uma página personalizada acrescenta responsabilidades em torno da autenticação

[HTML e JavaScript personalizados](https://learn.microsoft.com/en-us/entra/external-id/custom-html-javascript) exigem a pré-visualização ativada num tenant externo e um domínio personalizado configurado. O JavaScript tem de estar alojado num endereço HTTPS público controlado pela organização. Preserve a política de segurança da página.

A Microsoft continua a controlar os campos de credenciais, os desafios e as ações de autenticação. As regras documentadas para HTML exigem exatamente um contentor `sisuBox` vazio para a Microsoft apresentar a experiência de início de sessão. O seu código controla a página envolvente e as áreas de conteúdo documentadas. Não pode intercetar controlos de autenticação nem recolher palavras-passe, códigos de verificação ou tokens.

Os eventos de interface documentados podem ajudar a apresentar orientações relevantes ou um indicador de progresso. Não provam que a autenticação tenha sido bem-sucedida. Utilize a resposta de autenticação da aplicação para obter esse resultado. Mantenha o início de sessão utilizável se o script, um evento ou outro recurso externo estiver indisponível.

Isto representa um compromisso real de manutenção: o alojamento de scripts, as alterações de conteúdo, a acessibilidade e o comportamento em caso de falha precisam de responsáveis. Comece pela personalização incorporada se responder à necessidade; acrescente código personalizado quando a vantagem para o utilizador justificar essa responsabilidade.

## Verifique idiomas, acessos e custos antes do piloto

Atualmente, as novas propriedades não podem ser configuradas no painel de idiomas do tema de marca no centro de administração. A Microsoft encaminha para a [API de localização de temas do Graph](https://learn.microsoft.com/en-us/graph/api/resources/organizationalbrandingthemelocalization?view=graph-rest-beta). Essa referência é **beta** e a utilização em produção é explicitamente não suportada. Inclua esta limitação na decisão sobre a adequação da pré-visualização a um serviço de produção multilingue.

O [guia de temas de marca](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding-themes-apps) identifica as permissões Organizational Branding Administrator e Application Administrator para configurar temas e aplicá-los às aplicações. Indica que os tenants externos não têm o requisito de licença P1/P2 descrito para tenants de colaboradores. Isto não significa que a implementação completa seja gratuita.

Os [preços do External ID](https://azure.microsoft.com/en-us/pricing/details/microsoft-entra-external-id/) baseiam-se em utilizadores ativos mensais, sendo gratuitos os primeiros 50 000 MAU da oferta base; os suplementos premium têm condições separadas. A [configuração documentada do domínio personalizado](https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-custom-url-domain) também utiliza Azure Front Door Standard ou Premium. Inclua essa infraestrutura, DNS e alojamento externo de scripts na análise de custos. Não é estabelecido aqui um custo total fixo.

Para o piloto, registe o âmbito do tenant e os percursos pretendidos antes de ativar qualquer opção. Teste a utilização por teclado, os formatos móveis, ambos os modos de cor, textos traduzidos mais longos, erros, recuperação e a indisponibilidade de recursos externos. Aprove o alargamento apenas com base em resultados observados para os percursos afetados. Não foram executadas alterações ao tenant, operações do Graph nem testes de início de sessão para este artigo.

Marcos Nogueira  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
