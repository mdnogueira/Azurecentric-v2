---
title: "Malware, phishing e engenharia social: verificar o pedido e comunicar a ação"
description: "Distinga malware, phishing e persuasão. Pratique a verificação independente e uma comunicação que chegue ao responsável pela resposta."
pubDate: "2026-12-05T00:26:06+00:00"
language: "pt-PT"
category: "cloud-security"
tags: ["cybersecurity", "phishing", "social-engineering", "microsoft-defender-office-365"]
translationKey: "cybersecurity-in-practice-05-phishing-reporting-response"
draft: false
---

*Episódio 5 da série Cibersegurança na Prática*

[Ver a série](/pt/series/cybersecurity-in-practice)

Uma mensagem suspeita exige uma decisão sobre um pedido, não um teste de ortografia. Antes de pagar, partilhar informação, iniciar sessão ou aprovar acesso, confirme porque é necessária essa ação e verifique-a por uma via em que já confia. Se já agiu, comunique-o rapidamente. Esse facto altera o que a equipa de resposta precisa de investigar.

O Episódio 4 acompanhou o acesso desde a aprovação até à remoção. Esta semana, considere um atacante que tenta convencer alguém a usar esse acesso para o fim errado. O exemplo é um pedido fictício de pagamento a um fornecedor, dirigido à equipa de suporte. Não contém um endereço funcional, ligação, anexo ou código QR e não foi enviado como campanha.

![Um pedido fictício e inerte de pagamento destaca a urgência, a mudança do destino do pagamento e a pressão para ignorar a verificação habitual. A resposta sugerida é verificar por outra via e comunicar.](/images/series/cybersecurity-in-practice/episode-05-request-check.pt.svg)

## Separe o software, a mensagem e a persuasão

[Malware](https://www.microsoft.com/en-us/security/business/security-101/what-is-malware) é software concebido para causar danos, perturbação ou acesso não autorizado. O termo descreve o software e o seu comportamento. Phishing descreve um pedido enganador apresentado como vindo de alguém de confiança. Engenharia social é a manipulação do julgamento ou das ações de uma pessoa. Podem fazer parte do mesmo incidente, mas não são sinónimos.

Uma mensagem de phishing pode conduzir a malware, pedir informação de conta, procurar uma autorização ou tentar desviar um pagamento. Uma fraude de pagamento bem-sucedida não exige um programa malicioso no dispositivo do destinatário. Por outro lado, o malware pode chegar por outras vias além do correio eletrónico. Distinguir os termos ajuda a equipa de resposta a apurar o que aconteceu, em vez de assumir que todos os relatos exigem a mesma solução.

A [orientação antiphishing da Microsoft](https://learn.microsoft.com/en-us/defender-office-365/anti-phishing-protection-about) descreve a personificação e o comprometimento de correio empresarial, incluindo pedidos de dinheiro ou de dados de clientes. Um nome de apresentação conhecido não demonstra que o pedido está autorizado. Boa gramática, um logótipo reconhecível ou uma história comercial plausível não devem substituir o processo de aprovação da organização.

Na mensagem fictícia, um suposto fornecedor afirma: «A fatura está em atraso. Use hoje os novos dados de pagamento e dispense a chamada de confirmação porque o gestor de conta está indisponível.» A questão essencial é a alteração pedida ao processo de pagamento. Mesmo quando se espera uma fatura, um novo destino e um pedido para ignorar a verificação exigem confirmação independente.

## Verifique o pedido sem seguir as suas instruções

Suspenda a ação pedida. Use o contacto do fornecedor ou do responsável interno registado num diretório ou processo de negócio estabelecido, em vez de um número de telefone ou instrução de resposta fornecidos na mensagem suspeita. Pergunte se a alteração é legítima e se foi concluído o percurso normal de aprovação.

Não abra anexos, siga ligações ou leia códigos apenas para recolher mais pistas. Se um pedido inesperado lhe pede para introduzir um código de dispositivo ou aprovar uma aplicação, o facto de a página resultante pertencer a um serviço legítimo não demonstra que iniciou o pedido. A decisão diz respeito à autorização solicitada e à página apresentada.

Para a equipa de suporte, o procedimento deve identificar a via de comunicação aprovada e uma alternativa quando a aplicação habitual não puder ser utilizada. Os colaboradores não devem ter de investigar uma mensagem real para poderem comunicá-la. Precisam de fornecer contexto suficiente para um responsável com formação assumir o caso.

| Situação | Informação útil para a equipa de resposta |
| --- | --- |
| Mensagem recebida, sem ação | Mensagem, hora de receção, remetente alegado e ação pedida |
| Ligação seguida ou anexo aberto | O que foi aberto, hora aproximada, dispositivo e comportamento observado |
| Credenciais introduzidas ou acesso aprovado | Conta envolvida, tipo de ação e hora; nunca a palavra-passe ou o próprio código |
| Pagamento ou transferência de dados iniciados | Responsável de negócio, referência da transação ou transferência e via de escalamento imediato |

São campos sugeridos para comunicação, não evidência de um incidente ocorrido. Evite copiar conteúdo sensível para conversas sem relação com o caso ou pedir a colegas para abrir o mesmo material. Use o processo de tratamento de evidência da organização.

## Faça o botão Report conduzir a uma resposta real

A Microsoft documenta um botão **Report** incorporado em [versões suportadas do Outlook](https://learn.microsoft.com/en-us/defender-office-365/submissions-outlook-report-messages). Nas organizações Exchange Online, a comunicação pelos utilizadores tem de estar ativa e o botão incorporado configurado. A ação documentada é selecionar a mensagem, escolher **Report** e depois **Report phishing**. Comunicar como phishing elimina a mensagem da pasta do utilizador; não demonstra que todas as cópias foram removidas nem que a conta foi contida.

As [definições de mensagens comunicadas pelos utilizadores](https://learn.microsoft.com/en-us/defender-office-365/submissions-user-reported-messages-custom-mailbox) determinam se os relatos seguem para uma caixa de correio de comunicação, para a Microsoft ou para ambas. Uma equipa que espera uma resposta interna tem de verificar que o seu processo recebe e trata o relato. Enviar à Microsoft não equivale a abrir um incidente interno com um responsável identificado.

O suporte do cliente também importa. A orientação do Outlook descreve uma limitação das caixas partilhadas: na experiência de comunicação delegada suportada, o delegado precisa da permissão **Send As** para entregar à caixa de comunicação. Sem ela, a mensagem pode ser removida da pasta sem ser enviada para esse destino. Não conceda permissões amplas de caixa de correio como solução informal. Peça ao responsável pelo correio para validar o cliente suportado e o percurso de comunicação, com uma alternativa aprovada quando necessária.

Os responsáveis podem rever mensagens comunicadas no separador **User reported** da página **Submissions**, no portal Defender, sujeitos ao acesso e à configuração aplicáveis. A verificação operacional útil é a receção e a triagem, não apenas a presença de um botão no friso. Registe quem acompanha a fila, como são escalados relatos urgentes e como recebe o utilizador informação sobre o seguimento.

## Associe proteção e formação ao licenciamento efetivo

A documentação antiphishing distingue as proteções incorporadas das caixas na nuvem, como spoof intelligence, das capacidades adicionais do Defender for Office 365, como proteção avançada contra personificação. Um botão de comunicação não demonstra que todas as funcionalidades premium estão licenciadas e configuradas para esse utilizador.

Numa revisão técnica, peça ao responsável pelo correio para inspecionar as [políticas de segurança predefinidas](https://learn.microsoft.com/en-us/defender-office-365/preset-security-policies) efetivas, os utilizadores incluídos e as exclusões. Os perfis Standard e Strict não são atribuídos automaticamente a todos apenas por existirem. Safe Links e Safe Attachments dependem do direito de utilização aplicável do Defender for Office 365. Reveja a política efetivamente aplicada em vez de deduzir a cobertura pelo nome da subscrição.

A [formação com simulação de ataques](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started) é outra capacidade distinta. Exige Microsoft 365 E5 ou Defender for Office 365 Plano 2 e as permissões adequadas. Attack Simulation Administrator pode gerir campanhas; funções de segurança em leitura não autorizam o seu lançamento. Confirme as limitações do ambiente e dos relatórios antes de uma campanha, incluindo relatórios reduzidos para caixas locais. As avaliações têm condições e não estabelecem um direito permanente de utilização.

Uma discussão de mesa com o exemplo inerte pode ser um primeiro exercício útil, sem enviar simulações nem recolher credenciais. Uma campanha real posterior exige âmbito, destinatários, responsáveis e plano de tratamento aprovados separadamente. Este artigo não a autoriza e não foi realizada qualquer campanha ou configuração de inquilino.

## Treine a passagem do caso, incluindo depois de um clique

Como exercício sugerido, apresente o pedido fictício ao responsável da aplicação, a um representante de suporte e ao responsável pela resposta. Peça a cada um que descreva a ação seguinte. Identifique o contacto de verificação, o destino do relato, o responsável pela fila e o escalamento se a pessoa já aprovou acesso ou enviou dinheiro. Use dados sintéticos e mantenha o exercício separado de conteúdo malicioso real.

A resposta deve acompanhar a ação realizada. Uma autorização de conta, um ficheiro transferido e um pagamento exigem trabalhos diferentes de investigação e contenção. Eliminar a mensagem não desfaz essas ações. Deixe a equipa de incidente responsável decidir e verificar a contenção; não peça ao utilizador para experimentar o conteúdo suspeito nem para esconder um erro.

No modelo de trabalho de Marcos, baseado na sua experiência, Assess, Plan, Protect, Detect, Respond e Recover são atividades sobrepostas, com governação e aprendizagem em todas elas. Não são nomes de fases oficiais do Microsoft SAF. Um relato pode revelar simultaneamente uma lacuna de proteção, uma regra de aprovação de pagamentos pouco clara e um contacto de escalamento em falta.

Antes da próxima sexta-feira, procure ter um percurso de comunicação que os colaboradores consigam explicar e pelo qual o responsável de resposta possa prestar contas. O resultado prático é uma pausa segura, uma decisão de negócio verificada e um relato que chega a alguém capaz de agir.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
