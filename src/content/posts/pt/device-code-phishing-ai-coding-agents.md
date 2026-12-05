---
title: "Phishing por código de dispositivo: verifique a autorização do agente"
slug: "device-code-phishing-ai-coding-agents"
description: "Uma página legítima do GitHub pode autorizar o cliente errado. Verifique a exposição de sessões, memória e repositórios do Copilot CLI e a cobertura do Defender."
pubDate: "2026-12-05T00:26:06+00:00"
language: "pt-PT"
category: "cloud-security"
tags: ["github-copilot", "identity", "oauth", "phishing", "ai-security", "microsoft-defender-xdr"]
translationKey: "device-code-phishing-ai-coding-agents"
draft: false
---

Uma aprovação por código de dispositivo pode ocorrer no verdadeiro site do GitHub e, ainda assim, autorizar o cliente errado. A verificação essencial é saber se foi o próprio utilizador a iniciar a autenticação. Um nome de aplicação conhecido e uma página de verificação legítima não demonstram quem pediu o acesso.

No [relatório de investigação de 17 de novembro](https://www.microsoft.com/en-us/security/blog/2026/11/17/the-risks-of-device-code-authentication-for-ai-coding-agents/), a Microsoft usou o GitHub Copilot CLI para explorar as consequências para um agente de programação. Tratou-se de uma **simulação controlada em laboratório**. A Microsoft afirma que os quatro resultados demonstrados não correspondem a ataques observados em ambientes reais. O relatório descreve o abuso de capacidades autorizadas, com pré-requisitos diferentes para cada resultado.

![Diagrama conceptual da Microsoft com quatro consequências possíveis de uma autorização por código de dispositivo iniciada por um cliente controlado pelo atacante: controlo remoto, envenenamento da memória, exposição de sessões sincronizadas e acesso a repositórios.](/images/news/device-code-copilot-outcomes-microsoft.webp)

*Ilustração conceptual da Microsoft, reproduzida do [relatório de investigação](https://www.microsoft.com/en-us/security/blog/2026/11/17/the-risks-of-device-code-authentication-for-ai-coding-agents/). São resultados de laboratório sujeitos a condições, não quatro consequências garantidas de qualquer aprovação.*

## Trate a aprovação como uma concessão de acesso

A autorização de dispositivos permite a um cliente de linha de comandos autenticar-se através de um navegador noutra interface. No phishing, outra pessoa inicia esse fluxo e envia um código ao utilizador, por exemplo num pedido apresentado como sendo do apoio informático ou de verificação de licença. A aprovação dá ao cliente que iniciou o pedido acesso dentro da autorização e das permissões da conta.

Numa adoção de agentes de programação, isto torna a explicação da autenticação parte do procedimento de utilização. O programador deve saber quando a ferramenta pede legitimamente um código e como comunicar um pedido não solicitado. Uma mensagem que diga «ativar o Copilot» não é motivo suficiente para aprovar um código.

A regra prática é simples: introduza apenas códigos de dispositivo para autenticações que iniciou. Se o pedido for inesperado, pare e confirme-o através de um canal de apoio conhecido. Se já o aprovou, comunique rapidamente a hora e a mensagem para que a equipa de resposta investigue a autorização. Não continue a introduzir códigos à espera de que o pedido venha a parecer correto.

## Separe controlo remoto, sessões guardadas e memória

A [documentação atual de controlo remoto](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-remote-control) ajuda a interpretar o risco para a estação de trabalho. O Copilot CLI é executado localmente. A interação remota envia instruções para essa sessão; não transfere o CLI para um ambiente de execução separado na nuvem.

Numa licença do Copilot fornecida por uma organização, a política aplicável **Store local sessions in the Cloud** tem de permitir **View and control**. O utilizador também tem de ativar o controlo remoto numa sessão interativa ativa, numa máquina ligada à Internet. As permissões locais das ferramentas e os controlos de aprovação continuam a ser relevantes. Uma máquina suspensa ou sem ligação, uma sessão parada ou o controlo remoto desativado altera esse percurso. Não se trata de uma alegação de execução remota de código sem autenticação.

O GitHub distingue **View from cloud**, que permite sincronizar, de **View and control**, que também permite interação remota. Uma política da organização desativada ou não configurada não permite nenhuma das duas capacidades aos utilizadores dessa organização. As políticas impostas pela empresa e as restrições geridas ao nível do dispositivo podem condicionar ainda mais o resultado efetivo. Leia as definições aplicáveis antes de assumir que a escolha ao nível da organização explica tudo.

O histórico na nuvem representa uma exposição diferente. A [documentação dos dados de sessão](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data) explica que a execução local e o armazenamento na nuvem são aspetos separados. O histórico sincronizado pode incluir pedidos, respostas e contexto das ferramentas. No Copilot Business e Enterprise, a sincronização depende da política aplicável. Sincronizar, por si só, não ativa o controlo remoto, e a sincronização normal não torna as sessões públicas.

A memória exige uma terceira revisão. O GitHub separa preferências do utilizador de factos partilhados do repositório; desativar uma definição de memória pode deixar o outro tipo disponível. A [orientação para administradores](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/copilot-memory/manage-as-administrator) e os [controlos pessoais](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/copilot-memory/manage-for-yourself) descrevem estes âmbitos. Desativar a utilização de memória não elimina as entradas guardadas. Durante uma investigação, reveja o conteúdo guardado relevante e as definições efetivas, preservando a evidência antes de efetuar alterações autorizadas.

A exposição dos repositórios segue outra fronteira: os âmbitos OAuth concedidos e o acesso da conta afetada. Não assuma que todas as autorizações dão acesso a todos os repositórios privados, nem que desativar o controlo remoto remove uma autorização OAuth existente.

## Valide a cobertura do Defender antes de depender dela

A Microsoft descreve duas deteções de suspeitas de phishing por código de dispositivo do Copilot CLI, abrangendo a entrega por correio eletrónico e pelo Teams. Estas correlacionam evidência de mensagens e cliques com atividade de tokens OAuth do GitHub. Também descreve uma ação de interrupção para Enterprise Managed Users, validada no seu ambiente de investigação. O relatório não demonstra que todos os inquilinos dispõem dessas deteções nem que a resposta é universalmente automática ou está em disponibilidade geral. A disponibilidade depende da telemetria, da integração de identidade e dos pré-requisitos de implementação.

Comece pelos [requisitos do conector do GitHub Enterprise Cloud](https://learn.microsoft.com/en-us/defender-cloud-apps/protect-github). A organização precisa de GitHub Enterprise Cloud e a conta do GitHub que estabelece a ligação precisa de permissões de proprietário da organização. A configuração documentada usa uma aplicação OAuth, aprovação de acesso à organização e os âmbitos necessários. As capacidades SSPM acrescentam requisitos de proprietário da conta empresarial. É uma integração privilegiada que deve ser planeada e mantida, não um interruptor cuja disponibilidade decorre de possuir uma licença do Defender.

Em **Settings → Cloud Apps → App Connectors**, verifique o estado **Connected** e confirme depois que a atividade relevante do GitHub chega efetivamente e é associada à identidade investigada. A documentação do conector indica que este recolhe eventos dos sete dias anteriores à ligação. Isso não é uma promessa de histórico ilimitado nem prova de que uma correlação ou ação de interrupção específica esteja pronta.

O licenciamento também deve ser confirmado. O [Defender for Cloud Apps exige uma licença por utilizador protegido](https://learn.microsoft.com/en-us/defender-cloud-apps/get-started). O Safe Links pertence ao Defender for Office 365; confirme as subscrições aplicáveis, os utilizadores protegidos e as permissões administrativas. O anúncio de investigação não confere um novo direito de utilização gratuito nem implica um custo fixo de implementação.

Reveja o [âmbito das políticas de Safe Links](https://learn.microsoft.com/en-us/defender-office-365/safe-links-policies-configure) e a [integração com o Teams](https://learn.microsoft.com/en-us/defender-office-365/mdo-support-teams-quick-configure), incluindo políticas personalizadas que têm precedência sobre a proteção incorporada. Estes controlos ajudam com ligações maliciosas e com o contexto da investigação. Não provam que um código introduzido numa página de verificação legítima tenha sido solicitado pelo utilizador.

## Prepare uma resposta que verifique cada área acessível

Um registo de resposta útil deve associar o pedido suspeito à autorização e identificar os recursos a que essa identidade podia aceder. A lista seguinte é uma proposta de investigação, não um procedimento testado numa conta real:

| Área | O que apurar |
| --- | --- |
| Autorização OAuth | Que aplicação, permissões e hora de autorização correspondem ao incidente comunicado? |
| Sessão CLI ativa | O controlo remoto estava ativo, em que máquina, com que política e permissões? |
| Histórico de sessões na nuvem | Que sessões sincronizadas estavam potencialmente acessíveis, incluindo contexto anterior? |
| Memória | Que preferências do utilizador ou factos do repositório devem ser revistos para identificar alterações não autorizadas? |
| Repositórios | Que repositórios e atividades estão abrangidos pelas permissões da conta e pelos âmbitos concedidos? |

O GitHub documenta a revogação em **Settings → Applications → Authorized OAuth Apps**, no [guia de revisão OAuth](https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps). A equipa de resposta deve coordenar a revogação e qualquer suspensão de uma conta de utilizador gerida através do seu processo de incidente, verificando depois que o acesso ficou bloqueado. Conter a conta não desfaz alterações aos repositórios nem remove memória enganadora já gravada.

Para a adoção, escolha deliberadamente as definições de armazenamento de sessões, controlo remoto e memória em função do trabalho de cada equipa. Mantenha as permissões dos repositórios limitadas e atribua responsáveis à integração do GitHub e ao procedimento de resposta. A questão de aceitação é saber se a equipa consegue rastrear uma aprovação inesperada, conter o acesso resultante e inspecionar o contexto afetado. Uma autenticação bem-sucedida, por si só, não responde a nenhuma destas questões.

[Marcos Nogueira](https://www.linkedin.com/in/mdnoga/)
