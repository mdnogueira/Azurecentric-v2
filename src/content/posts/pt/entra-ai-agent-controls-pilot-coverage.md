---
title: "Guia de acesso a IA do Entra: confirme os limites dos controlos antes da adoção"
slug: entra-ai-agent-controls-pilot-coverage
description: "O novo guia da Microsoft reúne descoberta e controlos para agentes. Verifique a pré-visualização MCP, a cobertura do Copilot Studio e as licenças antes de um piloto."
pubDate: 2026-12-28T16:00:00.083Z
language: pt-PT
category: cloud-security
tags: ["microsoft-entra", "global-secure-access", "ai-security", "mcp", "identity"]
translationKey: entra-ai-agent-controls-pilot-coverage
draft: false
---

![Captura do Microsoft Learn do painel de detalhes de um agente detetado, com o separador Users selecionado.](/images/news/entra-agent-discovery-users.png)

*Exemplo da documentação da Microsoft: o separador Users associa a atividade do agente detetado ao respetivo utilizador. Trata-se do ambiente de exemplo da Microsoft, não de uma implementação apresentada pelo Marcos. [Fonte: Microsoft Learn](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-ai-agent-discovery).*

Antes de dar a um agente de IA acesso a outro serviço, determine que pedidos os seus controlos de segurança conseguem realmente inspecionar. O [guia do Entra publicado pela Microsoft a 28 de dezembro](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/holiday-how-to-part-3-secure-access-to-ai-apps-and-agents-in-2027-with-microsoft/4583090) reúne descoberta, proteção de dados e regras de rede específicas para agentes num cenário prático. A lição útil é começar por um limite de acesso pequeno e observável.

É uma orientação acabada de publicar, não um anúncio de que todas as funcionalidades foram lançadas hoje. Várias continuam em pré-visualização. Num primeiro piloto, separe agentes locais, servidores MCP remotos e tráfego do Copilot Studio: os pré-requisitos e a cobertura são diferentes.

## Comece pelo tráfego que consegue observar

A [descoberta de agentes de IA](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-ai-agent-discovery), atualmente em pré-visualização, associa a atividade de rede adquirida a utilizadores, dispositivos e destinos. Não inventaria o tráfego que passa fora do Global Secure Access. Para agentes locais, os pré-requisitos documentados incluem o cliente, o perfil de encaminhamento de tráfego Internet Access e a inspeção TLS.

A descoberta do **tipo** de agente local só está disponível no Windows. A Microsoft indica o cliente Global Secure Access 2.34.222.0 ou posterior e a plataforma do Defender Antivirus 4.18.26090.9 ou posterior, além dos pré-requisitos do Defender indicados na ligação. Não alargue esta indicação de suporte a todos os sistemas operativos apenas porque o agente também funciona neles.

Use o inventário para escolher um agente, um dispositivo e um destino para o piloto. Registe o responsável e o trabalho que tem de continuar a funcionar. Assim terá algo concreto para verificar quando restringir o acesso.

## Um servidor aprovado pode expor uma ferramenta indesejada

A [firewall MCP em pré-visualização](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-mcp-firewall) permite autorizar ou bloquear servidores remotos e ferramentas, recursos ou modelos de pedidos individuais. É uma decisão mais útil do que aprovar um servidor inteiro só porque precisa de uma das suas ferramentas.

Considere, como exemplo ilustrativo, um serviço com ferramentas separadas de consulta e eliminação. Um piloto poderia permitir a consulta e bloquear a eliminação. É um teste proposto, não uma configuração testada para este artigo. Use dados descartáveis, confirme os dois resultados e analise os registos de tráfego e o Generative AI Insights.

No cenário documentado com cliente, verifique a licença Internet Access, as funções administrativas, o dispositivo associado ou associado de forma híbrida ao Entra, o encaminhamento de tráfego e a inspeção TLS. Associe a política MCP a um perfil de segurança e aplique a configuração documentada de Acesso Condicional.

O limite é relevante: a inspeção abrange streamable HTTP e Server-Sent Events para servidores MCP remotos. Servidores MCP locais, stdio e lotes JSON-RPC ficam fora da cobertura de inspeção documentada. A documentação também avisa que os detalhes das primitivas podem não voltar a aparecer na interface das regras; confirme-os através do Microsoft Graph quando necessário.

## O Copilot Studio usa um caminho de aplicação diferente

Para [agentes do Copilot Studio](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-secure-web-ai-gateway-agents), ative o encaminhamento no centro de administração do Power Platform. Os conectores personalizados existentes têm de ser editados e guardados depois; os novos herdam a definição. Os pré-requisitos incluem as funções Global Secure Access Administrator e Power Platform Administrator, além de um ambiente com Dataverse.

As políticas têm de estar associadas ao **perfil Baseline**. Os perfis de segurança aplicados através do Acesso Condicional não são atualmente suportados neste caminho dos agentes, e as políticas de rede documentadas aplicam-se por inquilino. Confirme esse âmbito antes de alterar uma base partilhada.

Os conectores suportados também contam. As limitações excluem vários caminhos, incluindo pesquisa Bing, pedidos a fontes de conhecimento Dataverse e Azure SQL, determinadas ferramentas personalizadas e pedidos a LLM. Não conclua que «o agente está protegido» a partir de um único pedido bloqueado com sucesso. Registe as operações abrangidas e as que ficam de fora.

## Confirme custos e resultados antes de alargar o piloto

A [visão geral do licenciamento da Microsoft](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access) apresenta o Internet Access como produto autónomo ou incluído no Entra Suite, exigindo Entra ID P1 ou P2 para a sua utilização. Os controlos de rede para agentes exigem também Microsoft Agent 365. Um direito de utilização P1/P2 para tráfego de serviços Microsoft não equivale à cobertura Internet Access. Confirme a combinação completa de licenças e os [preços atuais](https://www.microsoft.com/en-us/security/microsoft-entra-pricing) aplicáveis ao seu contrato, sem tratar uma pré-visualização ou avaliação como promessa de utilização gratuita em produção.

Se adicionar [proteção contra injeção de pedidos](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-ai-prompt-injection-protection) ao piloto, confirme os limites próprios: pedidos de texto em aplicações baseadas em JSON, um limite de 64 000 carateres com truncagem dos pedidos mais longos e bloqueio de pedidos quando são atingidos os limites de frequência da análise. Não inspeciona ficheiros. Uma política ativa não demonstra que todas as interações com IA estão abrangidas.

Alargue apenas depois de a tarefa permitida continuar a funcionar, de a tarefa proibida produzir a evidência esperada e de existir um responsável pelas exceções e pela reversão. Não foi configurado qualquer inquilino, executado qualquer agente ou testada qualquer política para este artigo; estes são passos de verificação para o seu ambiente.

Até à próxima,

**Marcos Nogueira**  
[LinkedIn](https://www.linkedin.com/in/mdnoga/)
