---
title: "Microsoft Security Adoption Framework: ligar o resultado à decisão"
description: "Utilize o SAF para ligar resultados de negócio, responsáveis e evidência de implementação. Distinga as fases de trabalho da série da orientação Microsoft."
pubDate: "2026-12-11T11:00:00-05:00"
language: "pt-PT"
category: "cloud-security"
tags: ["cybersecurity", "zero-trust", "governance", "security-architecture"]
translationKey: "cybersecurity-in-practice-07-security-adoption-framework"
draft: false
---

*Episódio 7 da série Cybersecurity in Practice*

[Ver a série](/pt/series/cybersecurity-in-practice)

Um referencial de segurança torna-se útil quando ajuda as pessoas a tomar uma decisão em conjunto. Comecem por um serviço de negócio, pelo resultado de que precisa e pelo risco que pode impedir esse resultado. Depois identifiquem quem pode decidir, quem tem de concretizar a alteração e que evidência demonstrará se a alteração ajudou.

O **Microsoft Security Adoption Framework (SAF)** permite ligar essas conversas. Este artigo apresenta a orientação atual e propõe um pequeno registo de decisões para um serviço fictício. O exemplo é um exercício de planeamento; não é um relato de uma implementação, avaliação ou resultado testado.

![Um resultado de negócio liga-se a pessoas responsáveis, disciplinas e tecnologias relevantes, uma decisão de implementação e evidência que alimenta a decisão seguinte.](/images/series/cybersecurity-in-practice/episode-07-outcome-decision.pt.svg)

## Compreender o que o SAF liga

A Microsoft descreve o [SAF](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-model) como um modelo operacional prático que liga prioridades de negócio, risco e Zero Trust a trabalho coordenado. Liga os intervenientes de negócio, tecnologia e segurança ao longo da estratégia, arquitetura, implementação e operação. Os seus componentes são cenários de negócio, disciplinas de segurança, tecnologias e soluções técnicas. São perspetivas ligadas sobre o trabalho, e não uma sequência obrigatória de leitura.

Para um profissional, a pergunta útil é o que essa ligação muda na reunião seguinte. Uma equipa de aplicações pode trazer um prazo de entrega. A segurança pode trazer uma exposição que exige atenção. A operação pode trazer um serviço que não suporta uma indisponibilidade imprevista. Uma discussão útil dá a estas preocupações um resultado comum e uma decisão com responsável, registando a divergência e o compromisso assumido.

A [orientação para utilizar o SAF eficazmente](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-journey) admite diferentes pontos de partida: um risco, resultado, decisão ou capacidade. Pede às equipas que liguem responsáveis, autoridade de decisão, disciplinas, tecnologias, implementação e medição. Utilizem a entrada relevante para o problema. Ler primeiro todas as páginas não é um pré-requisito para uma discussão focada e sustentada em evidência.

## Começar por um serviço e uma decisão

Considerem o **Supplier Portal Demo**, um serviço fictício utilizado por colaboradores para trocar documentos com fornecedores. O resultado de negócio proposto é: as pessoas autorizadas conseguem trocar os documentos necessários e o acesso pode ser removido quando a relação termina. O cenário evita deliberadamente pressupor um produto Microsoft ou uma licença específica.

Esse resultado ainda precisa de ser afinado. Quem autoriza um fornecedor? Que documentos estão abrangidos? Quem pode aprovar uma exceção quando um prazo entra em conflito com uma restrição de acesso? Quem verifica a remoção? A compra de um produto não consegue, por si só, responder a essas perguntas sobre responsabilidades.

A [orientação da Microsoft sobre estratégia, integração e governação](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-strategy-engage) liga o trabalho de segurança à liderança do negócio e às decisões de risco. Neste exemplo, o registo proposto tornaria explícitas as seguintes decisões:

| Decisão | Papel responsável a acordar | Evidência a solicitar |
| --- | --- | --- |
| Definir as trocas de documentos permitidas | Responsável pelo serviço | Âmbito acordado e requisitos de tratamento dos dados |
| Aprovar e remover o acesso de fornecedores | Responsável pelo processo de acesso | Registos de autorização e remoção |
| Escolher a implementação | Responsável tecnológico com contributo da segurança | Decisão de desenho, dependências e plano de reversão |
| Tratar suspeitas de utilização indevida | Responsável pela resposta | Via de comunicação, autoridade de decisão e registo do exercício |

Estes papéis são uma organização sugerida para o exemplo, não títulos profissionais obrigatórios do SAF. Numa organização pequena, uma pessoa pode acumular vários papéis. Isso torna a autoridade de decisão explícita ainda mais importante, porque a ausência de uma pessoa pode parar o processo sem que alguém se aperceba.

## Utilizar as disciplinas para ligar as passagens de responsabilidade

A [visão geral das disciplinas de segurança](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-overview) organiza áreas de responsabilidade entre os cenários de negócio e a implementação. Abrange planeamento e supervisão, estratégia técnica e trabalho operacional. Para o Supplier Portal Demo, acesso e identidade, segurança dos dados, postura de segurança e SecOps oferecem perspetivas relevantes. Selecionar essas disciplinas não demonstra que os controlos correspondentes já existem ou funcionam.

Registem a passagem entre responsabilidades. O responsável pelo serviço define uma relação autorizada. O processo de acesso concretiza essa decisão. A operação precisa de saber quando a relação muda. A equipa de resposta precisa de uma via para tratar suspeitas de utilização indevida. Pode continuar a existir uma lacuna entre estas responsabilidades mesmo quando cada equipa tem uma ferramenta e um painel.

A [orientação de arquitetura de segurança](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-architecture) recomenda decisões integradas entre tecnologias e aperfeiçoamento contínuo com base no risco e na informação recolhida. No exemplo, peçam ao responsável tecnológico que descreva o percurso desde uma autorização até ao acesso efetivo e desde uma suspeita de incidente até à decisão de resposta. Um diagrama deve revelar dependências e perguntas sem resposta, e não limitar-se a apresentar logótipos de produtos.

Coordenar estas conversas tem um custo prático: tempo das pessoas, trabalho de implementação e capacidade operacional. Mantenham o primeiro âmbito suficientemente pequeno para o concluir. Ler a orientação do referencial não confere direitos de utilização de produtos. Antes de escolher uma solução técnica, verifiquem o licenciamento atual, permissões, disponibilidade, pré-requisitos e custos recorrentes face ao desenho proposto.

## Manter as fases de trabalho no seu contexto

Nesta série, **Avaliar, Planear, Proteger, Detetar, Responder e Recuperar** são o meu modelo de trabalho baseado na experiência. As atividades sobrepõem-se, com governação e aprendizagem transversais. Não são nomes de fases oficiais do Microsoft SAF e não devem ser apresentadas como um ciclo Microsoft com outra designação.

Para o Supplier Portal Demo, Avaliar pode estabelecer o processo de acesso atual; Planear pode acordar o responsável e os limites da alteração. Proteger pode tratar os controlos de acesso escolhidos, enquanto Detetar e Responder consideram como uma suspeita de utilização indevida chega a quem pode decidir. Recuperar pergunta como o serviço regressa a um estado aceitável. São pontos de discussão, não afirmações de que um plano concluído tem de preceder todo o trabalho de deteção ou de que a recuperação pode esperar pelo fim de um incidente.

Utilizem as duas perspetivas para perguntas diferentes. O SAF ajuda a ligar o trabalho organizacional à orientação relevante. As fases de trabalho ajudam esta série a perguntar se uma atividade foi considerada e quem consegue mantê-la. Evitem uma correspondência direta que sugira que cada disciplina do SAF pertence a uma única fase. A identidade, por exemplo, pode ser relevante antes, durante e depois de um incidente.

## Exercício sugerido: sair com um registo de decisão

Este exercício de discussão não foi executado. Reúnam o responsável pelo serviço, um responsável tecnológico e as pessoas responsáveis pelo trabalho de segurança e operação relevante. Utilizem uma descrição de serviço existente; não alterem definições de produção durante a discussão.

1. Escrevam um resultado pretendido e um risco em linguagem simples. Acordem o que fica fora do exercício.
2. Escolham o ponto de entrada do SAF e a orientação relevante para a decisão. Registem por que razão essas páginas ajudam.
3. Identifiquem quem tem a responsabilidade de decidir, os intervenientes e eventuais dependências por resolver.
4. Acordem uma ação seguinte, as suas restrições de implementação e a evidência a analisar. Registem separadamente qualquer aceitação temporária de risco.
5. Definam a data da próxima revisão e o que levaria a reavaliar a decisão mais cedo.

Se a barreira for o entendimento comum, a Microsoft também descreve [workshops do SAF](https://learn.microsoft.com/en-us/security/zero-trust/workshop-business-overview). Existem sessões orientadas por especialistas através do Microsoft Unified; alguns workshops disponibilizam material gratuito para utilização autónoma. Verifiquem as condições antes de presumir que o apoio facilitado está incluído num acordo existente.

Terminem por ler a decisão ao grupo. O responsável consegue explicar o que foi acordado? A equipa de execução consegue explicar a ação seguinte? Quem revê consegue explicar que evidência ainda falta? São verificações úteis do registo. Não são uma pontuação de maturidade, um certificado de conformidade nem prova de que o serviço é seguro.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
