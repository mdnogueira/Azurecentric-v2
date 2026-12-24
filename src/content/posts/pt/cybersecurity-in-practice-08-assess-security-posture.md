---
title: "A minha fase Assess: construir uma referência de segurança que consiga explicar"
description: "Defina o âmbito da avaliação de um serviço, distinga evidência de incógnitas e acorde a próxima validação na fase Assess."
pubDate: "2026-12-18T11:00:00-05:00"
language: "pt-PT"
category: "cloud-security"
tags: ["cybersecurity", "zero-trust", "governance", "security-architecture"]
translationKey: "cybersecurity-in-practice-08-assess-security-posture"
draft: false
---

*Episódio 8 da série Cybersecurity in Practice*

[Ver a série](/pt/series/cybersecurity-in-practice)

Antes de escolher outro controlo de segurança, estabeleça o que está a proteger e o que consegue efetivamente demonstrar sobre isso. Uma avaliação útil deixa a equipa com uma referência de âmbito definido: o serviço, as dependências importantes, a evidência disponível e as perguntas ainda em aberto.

Nesta série, **Assess, Plan, Protect, Detect, Respond e Recover** são as minhas fases de trabalho baseadas na experiência. Sobrepõem-se, com governação e aprendizagem ao longo de todo o processo. Não são os nomes oficiais de fases do Microsoft Security Adoption Framework. Este episódio concentra-se no registo de avaliação que permite tomar a decisão seguinte.

![Caderno de avaliação ilustrativo que distingue observações confirmadas de perguntas que ainda precisam de um responsável.](/images/series/cybersecurity-in-practice/episode-08-assessment-notebook.pt.svg)

*Ficha ilustrativa criada para este artigo. As entradas são fictícias e não descrevem um tenant avaliado.*

## Começar por um serviço que alguém conhece

«Avaliar todo o ambiente» parece exaustivo, mas não indica à equipa por onde começar. Escolha um serviço com um responsável identificável e um limite útil. Registe quem o utiliza, o que deve disponibilizar e o que seria importante se ficasse indisponível ou os seus dados fossem expostos.

Para o serviço hipotético Orders Demo, comece pelas pessoas que processam encomendas e pelas exportações que enviam a uma equipa a jusante. Inclua as identidades utilizadas para administrar o serviço e os sistemas necessários para o repor. Uma avaliação que termine na aplicação Web ignora decisões tomadas noutros pontos.

A [orientação da Microsoft para modernizar a postura de segurança](https://learn.microsoft.com/en-us/security/zero-trust/adopt/rapidly-modernize-security-posture) relaciona as prioridades de segurança com resultados de negócio, risco e património digital. Utilize essa relação para fazer melhores perguntas. Um responsável de negócio consegue explicar se uma exportação contém informação sensível e durante quanto tempo o serviço pode estar indisponível; uma pontuação de portal, por si só, não responde a nenhuma das perguntas.

Acorde o âmbito por escrito. Registe também as exclusões. Se não for possível inspecionar um componente gerido por um fornecedor, identifique a dependência e a evidência de que precisa do respetivo responsável. Uma incógnita explícita é trabalho útil a atribuir.

## Construir uma referência que possa ser questionada

Uma lista de ativos é um ponto de partida. Acrescente as relações que alterariam uma decisão de segurança: quem pode administrar o ativo, em que identidades confia, que dados passam por ele e que dependência interromperia o serviço.

A [orientação sobre tecnologias do SAF](https://learn.microsoft.com/en-us/security/zero-trust/deploy/overview) distingue identidade, dispositivos, aplicações, dados, infraestrutura, rede e IA. São sugestões úteis para identificar omissões. Não significam que todos os serviços precisam de todos os produtos nem que cada tecnologia pertence a uma equipa separada.

Mantenha o registo suficientemente pequeno para ser atualizado. Para Orders Demo, o seguinte é um registo de avaliação ilustrativo:

| Item | Evidência disponível | Por confirmar | Responsável |
| --- | --- | --- | --- |
| Armazenamento de exportações de encomendas | Observação de configuração com data de recolha | Classificação dos dados e cópias a jusante | Responsável pelos dados |
| Acesso administrativo | Registo datado de atribuições de funções | Que atribuições continuam a ser necessárias | Responsável pela identidade |
| Recuperação da aplicação | Procedimento de recuperação documentado | Último exercício e evidência efetiva de recuperação | Responsável pelo serviço |
| Dependência de fornecedor | Contrato e contacto de serviço identificados | Âmbito da evidência de segurança fornecida | Responsável pela relação com o fornecedor |

Nenhuma entrada afirma que um controlo passou numa verificação. A existência de um documento é diferente de o procedimento ter sido exercitado com sucesso.

Para cada observação, conserve a origem, a data de recolha, o âmbito e o nível de acesso de quem a recolheu. Uma captura de ecrã sem esses elementos pode ser difícil de interpretar mais tarde. Evite colocar credenciais, informação pessoal ou identificadores operacionais sensíveis numa ficha partilhada.

## Distinguir desconhecido de saudável

Um campo vazio é ambíguo. Pode significar que o controlo não se aplica, que ninguém o verificou ou que a evidência não estava disponível. Atribua rótulos diferentes a esses casos e acrescente uma breve explicação.

Um vocabulário de trabalho sugerido é **observação confirmada**, **evidência necessária**, **não avaliado** e **não aplicável com justificação**. São rótulos editoriais da ficha, não estados de produtos Microsoft nem um sistema de certificação. Ajudam a próxima pessoa a compreender quanta confiança pode depositar no registo.

A [disciplina Security Posture](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-posture) salienta a redução contínua de exposição explorável e a relação com as operações de segurança. Uma avaliação deve, por isso, considerar tanto as oportunidades que um atacante poderia explorar como a capacidade de detetar e tratar uma falha. Uma lista de vulnerabilidades sem ocorrências não demonstra que a recuperação ou a responsabilidade por incidentes está preparada.

Se surgir um problema urgente e credível durante a avaliação, utilize o processo de incidentes ou de alterações de emergência da organização. As fases de trabalho sobrepõem-se; não há razão para esperar que o inventário esteja completo antes de envolver quem pode responder.

## Escolher a próxima pergunta antes da próxima ferramenta

Considere a entrada de recuperação do exemplo. A pergunta imediata não é «Que produto de cópias de segurança devemos comprar?». É «Que evidência suporta o requisito de recuperação deste serviço?». Os registos existentes e uma conversa com o responsável pelo serviço podem responder a parte da pergunta. Para o restante, pode ser necessário um exercício autorizado.

Aplique a mesma disciplina à identidade. Estabeleça que identidades e privilégios estão no âmbito antes de decidir que evidência recolher. Solicite o acesso mínimo necessário para a revisão. Uma inspeção apenas de leitura não concede autorização para alterar políticas, executar análises intrusivas ou testar a recuperação num serviço em produção.

A [orientação da Microsoft para utilizar o SAF](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-journey) começa pela decisão, resultado, risco ou capacidade que exige atenção e relaciona os intervenientes e a orientação relevantes. O registo de avaliação que proponho torna essas relações visíveis para um serviço. Não substitui o framework nem afirma que o SAF é apenas estratégico.

Escrever esta ficha não exige uma licença. As ferramentas escolhidas para recolher evidência podem ter licenciamento, custos de utilização ou pré-requisitos de acesso. Verifique-os antes de ativar um serviço pago ou contratar um teste; este artigo não faz nenhuma dessas ações.

## Deixar uma decisão com responsável

Como exercício sugerido, escolha um serviço e preencha quatro linhas semelhantes às do exemplo. Peça a outra pessoa que questione a evidência e identifique a incógnita com consequências mais relevantes. É um exercício não executado, não uma afirmação de que Orders Demo foi avaliado.

Termine com uma próxima ação acordada: a pergunta, o responsável, a evidência solicitada e uma data de revisão. Conserve os itens por resolver ao lado dessa ação. Não transforme a ausência de evidência numa avaliação favorável apenas para concluir um relatório.

Isso basta para avançar para o planeamento com um ponto de partida claro. À medida que o serviço muda, volte à referência. Assess é uma parte recorrente da operação de segurança, com um registo que deve tornar-se mais útil cada vez que alguém depende dele.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
