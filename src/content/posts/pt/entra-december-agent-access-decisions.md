---
title: "Novidades de dezembro no Entra: separar identidade do agente, acesso a ferramentas e recuperação"
description: "Reveja o resumo de dezembro do Entra: disponibilidade geral e pré-visualização, limites MCP, requisitos de governação e custos de recuperação de identidade."
pubDate: "2026-12-05T00:13:43+00:00"
language: "pt-PT"
category: "cloud-security"
tags: ["microsoft-entra", "identity", "ai-agents", "cloud-security"]
translationKey: "entra-december-agent-access-decisions"
draft: false
---

O resumo de segurança de dezembro da Microsoft reúne várias decisões do Entra: identificar um agente, controlar as suas ligações a ferramentas, governar alterações ao tenant e recuperar configuração de identidade suportada. O ponto de partida prático é separar essas decisões antes de as tratar como uma única implementação de segurança para agentes.

O [resumo publicado em 3 de dezembro](https://www.microsoft.com/en-us/security/blog/2026/12/03/whats-new-in-microsoft-security-december-2026/) retoma capacidades apresentadas no Ignite. É uma nova síntese, não uma demonstração de que todas as funcionalidades foram disponibilizadas pela primeira vez hoje. A secção do Entra destaca a identidade de agentes locais, a firewall MCP, Tenant Governance e Backup and Recovery Premium. A disponibilidade e os limites operacionais diferem.

![Quatro decisões separadas: quem atua, que ligação a uma ferramenta é permitida, que alteração ao tenant é aceitável e o que pode ser recuperado. Cada uma precisa da sua evidência.](/images/news/entra-december-decisions-pt.svg)

*Um mapa editorial de decisões, não uma captura de ecrã do produto nem os resultados de um teste executado.*

## Distinguir o agente do seu utilizador

As [notas de versão do Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id) descrevem a plataforma principal como estando em disponibilidade geral, enquanto a autenticação de agentes locais está em pré-visualização. Evitem classificar toda a plataforma como pré-visualização por ainda estar a ser avaliada uma capacidade específica para agentes locais. O resumo identifica GitHub Copilot CLI e Claude Code como exemplos iniciais de agentes locais descobertos; não promete cobertura universal de agentes.

O [guia atual de autenticação de agentes locais](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent) documenta um fluxo de cliente público com código de autorização e PKCE. Exige um tenant adequado e configuração do cliente, e não utiliza um segredo de cliente nesse fluxo. A Microsoft indica que esta pré-visualização não tem acordo de nível de serviço e não é recomendada para cargas de trabalho de produção. A descoberta e uma entrada de identidade, por si só, não demonstram que uma aplicação existente utiliza esse percurso de autenticação.

Num piloto, peçam ao responsável pela aplicação que identifique separadamente o agente, o utilizador, as permissões de API pedidas e o resultado de autorização observado. Uma identidade distinta ajuda a tornar a conversa sobre acesso mais precisa; não demonstra que todas as permissões herdadas foram removidas. Mantenham no registo um responsável e um método acordado para desativar o acesso.

Existe também um limite de licenciamento. A [visão geral do Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) distingue o acesso à plataforma de identidade da extensão das funcionalidades de segurança do Entra aos agentes, que exige Microsoft Agent 365. Verifiquem os direitos de utilização aplicáveis e os termos do produto antes de presumir que uma licença Entra existente cobre todo o desenho.

## Verificar a ligação que a firewall MCP consegue inspecionar

A [firewall MCP do Global Secure Access](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-mcp-firewall) está em pré-visualização. Inspeciona tráfego MCP remoto suportado através de streamable HTTP e Server-Sent Events. Servidores locais, stdio e lotes JSON-RPC ficam fora do âmbito de inspeção documentado. Os pré-requisitos incluem licenciamento Entra Internet Access, o cliente Global Secure Access, o estado adequado de associação do dispositivo, funções administrativas e inspeção TLS. A política tem de ser ligada a um perfil de segurança e aplicada através de Conditional Access.

Esse limite é relevante numa estação de desenvolvimento que utiliza um serviço remoto e uma ferramenta auxiliar local. Uma política que afeta a ligação remota não demonstra controlo sobre a ferramenta local. Mapeiem o transporte e o percurso reais antes de decidir que evidência é necessária para considerar o piloto bem-sucedido.

A [orientação de inspeção TLS](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-transport-layer-security) acrescenta requisitos de confiança em certificados, política de inspeção e encaminhamento de tráfego. Também pede às organizações que estabeleçam e comuniquem a sua política TLS antes de ativar a inspeção do tráfego dos utilizadores. Tratem-na como uma alteração de rede gerida, sujeita a revisão de compatibilidade e operação, e não como uma opção num inventário de agentes.

Um registo útil do piloto identificaria um servidor remoto, uma operação permitida, uma operação que se pretende bloquear, os utilizadores abrangidos e os registos necessários para verificar ambos os resultados. É uma proposta de teste, não um teste executado. Não copiem um bloqueio predefinido para todo o tenant para produção apenas para ver se funciona.

## Separar prevenção e monitorização de desvios

A [resource policy](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/resource-policy-overview) do Entra, em pré-visualização, avalia pedidos Microsoft Graph correspondentes a tipos de recursos e ações suportados. O modo de observação, `doNotEnforce`, regista a avaliação sem bloquear através dessa atribuição; outra atribuição com imposição ativa pode continuar a bloquear o pedido. Atribuir uma política não analisa nem corrige todos os recursos existentes.

Por sua vez, a [gestão de configuração](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/configuration-management) utiliza configurações de referência, instantâneos e monitores para analisar configuração e desvios. As APIs subjacentes de Tenant Configuration Management estão em disponibilidade geral; os modelos, implementações e monitores entre tenants têm distinções de pré-visualização. Um tenant governado exige uma relação ativa e o acesso relevante. Monitorizar uma configuração de referência e implementá-la são operações separadas.

O [guia de permissões do serviço](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/how-to-set-up-permissions-tenant-monitoring) distingue permissões de aplicação para instantâneos e monitores de permissões de escrita delegadas para implementações. A falta de permissões pode deixar operações incompletas ou com falha. Revejam a carga de trabalho e a operação selecionadas, em vez de presumir que uma relação de governação concede todo o acesso necessário.

| Decisão | Evidência a solicitar antes de alargar o âmbito |
| --- | --- |
| Identificar um agente | Identidade prevista, contexto do utilizador, permissões e responsável |
| Restringir uma operação de ferramenta remota | Transporte suportado, tráfego encaminhado e resultados observados de permissão/bloqueio |
| Impedir uma alteração ao tenant | Pedido suportado, modo de atribuição e evidência da avaliação |
| Detetar desvios de configuração | Âmbito de referência, permissões e resultados de monitorização concluída |
| Recuperar configuração de identidade | Propriedades suportadas, pontos de recuperação disponíveis e base de custos |

Quanto aos custos, o [guia de licenciamento de Tenant Governance](https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/licensing) indica que a maioria das operações da pré-visualização de resource policy exige o plano de serviço Entra ID Governance; P1 ou P2, por si só, não chega. A monitorização de configuração e os instantâneos têm direitos de capacidade. Verifiquem as operações e os administradores previstos, e não apenas o número de utilizadores de cada tenant.

## Calcular o custo da recuperação face ao que recupera

A [comparação dos planos de Backup and Recovery](https://learn.microsoft.com/en-us/entra/backup/backup-recovery-plans) apresenta Premium como uma pré-visualização, desativada por predefinição e ativada através do Microsoft 365. Disponibiliza até 30 dias de cópias de segurança diárias, acumulados ao longo do tempo. Abrange os mesmos tipos de objetos suportados que Standard. Premium exige um tenant com uma licença SharePoint ou uma oferta que a inclua; não exige Entra ID P1 ou P2.

O [preço publicado de Premium](https://learn.microsoft.com/en-us/entra/backup/backup-recovery-premium-pricing) é **0,025 USD por objeto protegido por mês**, faturado através do Microsoft 365 Backup. Para um exemplo com uma quantidade constante de 10 000 objetos protegidos durante um mês completo, a estimativa de planeamento é 250 USD. Os encargos reais dependem da utilização faturada. É um exemplo, não uma proposta comercial para o vosso tenant.

Leiam os [objetos suportados e as propriedades recuperáveis](https://learn.microsoft.com/en-us/entra/backup/scope-supported-objects-limitations) antes de tratar a retenção como garantia de recuperação. A recuperação abrange propriedades definidas, não uma reversão universal dos objetos. A cobertura do Agent ID acompanha os tipos de objetos de diretório subjacentes e as suas propriedades suportadas. Um histórico mais longo não demonstra que todas as relações, credenciais ou dependências das aplicações possam ser restauradas.

## Adotar uma decisão delimitada de cada vez

Para uma organização ilustrativa que avalia um agente local de programação, o primeiro resultado útil é um registo de âmbito curto: o agente e o responsável, as APIs e os servidores MCP remotos de que precisa, as ferramentas locais fora da inspeção de rede e a evidência necessária antes de alargar a utilização. Acrescentem uma decisão separada sobre governação de tenants e recuperação se essas capacidades resolverem uma necessidade identificada.

Um exercício sugerido é rever esse registo com os responsáveis por identidade, dispositivos, redes e aplicações. Classifiquem cada dependência como verificada, não suportada ou ainda desconhecida. Acordem o próximo piloto autorizado, o plano de reversão e quem irá rever os resultados. Não foi alterada qualquer definição de tenant, identidade, política de rede ou plano de cópias de segurança, nem foi executado qualquer exercício para este artigo.

A abordagem de adoção proposta é deliberadamente gradual: utilizar cada capacidade para a sua função documentada, manter visíveis as limitações de pré-visualização e exigir evidência na passagem entre equipas. Um anúncio conjunto pode ajudar a iniciar a discussão. Uma suposição conjunta sobre cobertura, licenciamento ou capacidade de recuperação não a consegue concluir.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
