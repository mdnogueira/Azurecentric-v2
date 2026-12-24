---
title: "A minha fase Plan: transforme a avaliação em decisões que as pessoas possam executar"
description: "Construa uma estratégia de segurança a partir das evidências da avaliação, com resultados de negócio, responsáveis, dependências, custos e critérios de aceitação."
pubDate: "2026-12-25T11:00:00-05:00"
language: "pt-PT"
category: cloud-security
tags: ["cybersecurity", "governance", "risk-management", "security-strategy"]
translationKey: "cybersecurity-in-practice-09-plan-security-strategy"
draft: false
---

*Episódio 9 da série Cybersecurity in Practice*

[Ver a série](/pt/series/cybersecurity-in-practice)

Uma avaliação pode deixar uma longa lista de fragilidades e muito pouco acordo sobre o que fazer a seguir. O planeamento deve transformar essa lista em decisões que as pessoas possam executar: o resultado a proteger, o trabalho a financiar, as dependências a resolver e as evidências necessárias para aceitar o resultado.

**Plan** faz parte do meu modelo de trabalho: Assess, Plan, Protect, Detect, Respond e Recover. Estas atividades sobrepõem-se, com governação e aprendizagem ao longo de todo o percurso. Não são os nomes das fases oficiais do Security Adoption Framework da Microsoft. Neste episódio, o exercício de planeamento proposto utiliza uma aplicação fictícia; não descreve um programa de um cliente nem uma estratégia já implementada.

![Ilustração da Microsoft sobre Security Strategy, Integration, and Governance ao longo das disciplinas de segurança e do ciclo de vida.](/images/series/cybersecurity-in-practice/episode-09-strategy-governance.png)

*Fonte: [Microsoft Learn, Security Strategy, Integration, and Governance](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy). Esta referência oficial utiliza as suas próprias designações do ciclo de vida; não é um diagrama das minhas seis atividades.*

## Escreva o resultado antes de escolher a compra

Suponha que a aplicação Orders Demo recebe encomendas através de uma aplicação pública e depende de uma base de dados, de identidades privilegiadas e de um processo de recuperação. O exercício Assess anterior deve fornecer uma base de referência com evidências e lacunas. Inclua esses desconhecidos no plano, em vez de os transformar silenciosamente em factos.

«Comprar outro produto de segurança» é uma escolha de implementação. «Reduzir a probabilidade de uma identidade de suporte comprometida conseguir alterar dados de produção sem deteção» descreve um resultado que merece ser discutido com o responsável pelo serviço. Continua a ser um objetivo proposto: a sua prioridade depende do papel da aplicação no negócio, dos controlos existentes e das evidências que sustentam a preocupação.

As [orientações de estratégia, integração e governação da Microsoft](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy) ligam os resultados de segurança aos objetivos do negócio, à tolerância ao risco, à autoridade de decisão e à supervisão continuada. Na prática, a equipa de segurança não deve ter de adivinhar se uma interrupção no processamento de encomendas é aceitável ou quem pode aceitar o risco residual.

Utilize as [orientações de envolvimento dos responsáveis de negócio](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy-engage) para estruturar essa conversa em termos operacionais. Explique o serviço afetado, um cenário de falha credível, as opções e a decisão necessária. Evite apresentar uma pontuação técnica como se representasse a tolerância ao risco do negócio.

## Separe a investigação da implementação

Uma dependência desconhecida precisa de uma tarefa de investigação, com um responsável e um resultado esperado. Não justifica automaticamente ativar um controlo em todos os ambientes.

Na aplicação fictícia Orders Demo, estas entradas dariam origem a trabalhos diferentes:

| Constatação da avaliação | Decisão de planeamento | Evidência de aceitação |
| --- | --- | --- |
| As permissões efetivas da conta de suporte em produção não estão confirmadas | Atribuir uma revisão de acessos antes de escolher uma alteração de privilégios | Atribuições revistas e uma lista acordada das tarefas necessárias |
| Existe documentação de recuperação, mas o restauro não foi demonstrado | Organizar um exercício de recuperação autorizado com o responsável pelo serviço | Observações de recuperação registadas e dependências por resolver |
| Existe um alerta, mas ninguém é responsável pela resposta fora do horário normal | Acordar a responsabilidade operacional antes de alargar a deteção | Responsável pela resposta identificado, percurso de escalamento e passagem de responsabilidade exercitada |

São lacunas ilustrativas, não vulnerabilidades descobertas. Também mostram por que motivo uma única lista de «correções de segurança» é demasiado genérica. A investigação, a autorização, a implementação e a verificação exigem participantes diferentes e podem ter prazos distintos.

Mantenha uma premissa visível até que existam evidências para a encerrar. Se a revisão de acessos identificar uma dependência legítima, o plano tem de a acomodar. Uma premissa que não se confirmou é informação para rever o trabalho, e não um motivo para insistir na solução original.

## Atribua cada decisão ao responsável certo

Numa iniciativa pequena, a mesma pessoa pode desempenhar vários papéis. As decisões continuam a precisar de ser explícitas.

O responsável pelo serviço explica o resultado de negócio e a interrupção aceitável. O responsável pela execução coordena a alteração e as dependências. A segurança contribui com a análise de ameaças e controlos. A pessoa autorizada pela governação da organização aceita o risco residual ou aprova uma exceção. Um engenheiro que conclui um pedido de trabalho não herda silenciosamente essa autoridade.

Escreva um pequeno registo de decisão com as opções consideradas, a ação escolhida, o responsável, as dependências, o custo esperado, as evidências de aceitação e a data de revisão. Se o trabalho for adiado, registe quem aceitou o adiamento, o motivo e o fator que levará à sua reavaliação. Utilize o processo de aprovação existente na organização; uma sessão de planeamento não o substitui.

A [visão geral do SAF da Microsoft](https://learn.microsoft.com/en-us/security/adoption/adoption) liga cenários de negócio, disciplinas de segurança, tecnologias e soluções técnicas. É uma referência útil para encontrar intervenientes em falta. Não exige que cada equipa crie uma nova comissão ou espere por um roteiro empresarial completo antes de resolver um problema bem compreendido.

## Torne a primeira parte executável

Escolha um resultado delimitado para a próxima janela de execução e identifique o que tem de acontecer primeiro. Uma alteração de acessos pode depender de testes à aplicação e de um procedimento de suporte. Um exercício de recuperação pode precisar de um ambiente de destino seguro, de tratamento de dados aprovado e de disponibilidade da equipa de bases de dados.

Estime o esforço e a despesa incluindo essas dependências. A existência de licenças não demonstra que uma capacidade proposta esteja ativada ou incluída no âmbito pretendido. Verifique a elegibilidade e os preços atuais do produto antes de assumir um compromisso com uma implementação específica. Inclua recursos de teste, telemetria, retenção e esforço operacional continuado quando forem aplicáveis; não inclua poupanças inventadas no pedido de aprovação.

Um marco útil descreve evidências. «Procedimento escrito» mede um resultado produzido. «O responsável pela resposta consegue seguir o procedimento aprovado e identificar o responsável pelo escalamento durante o exercício» verifica se esse resultado é utilizável. Identifique os exercícios ainda não executados como planeados.

## Reveja o plano quando a realidade mudar

As orientações de estratégia da Microsoft tratam o planeamento e a priorização como trabalho contínuo. Estabeleça uma cadência de revisão adequada ao serviço e defina também fatores de revisão associados a eventos: um incidente relevante, uma alteração de arquitetura, um teste falhado, uma nova exposição ou uma dependência esquecida.

Na revisão, compare as evidências com o resultado pretendido. Decida se deve avançar, ajustar a abordagem, interromper o trabalho ou aceitar um risco residual documentado através da autoridade competente. Concluir todos os pedidos de trabalho não é o mesmo que alcançar o objetivo de segurança.

No exercício desta semana, escolha um item da base de referência Assess e prepare o respetivo registo de decisão. Deixe o resultado observado por preencher. Apresente o resultado proposto, o responsável, as dependências, as questões de custo e as evidências de aceitação às pessoas que podem autorizar o trabalho.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
