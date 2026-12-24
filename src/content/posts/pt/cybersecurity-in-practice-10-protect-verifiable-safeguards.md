---
title: "A minha fase Protect: faça as salvaguardas demonstrar a sua utilidade"
description: "Transforme uma decisão de segurança em salvaguardas verificáveis: Acesso Condicional, identidades de aplicação, segredos, manutenção e recuperação."
pubDate: 2027-01-01T11:00:00-05:00
language: pt-PT
category: cloud-security
tags: ["cybersecurity", "identity", "governance", "zero-trust"]
translationKey: cybersecurity-in-practice-10-protect-verifiable-safeguards
draft: false
---

*Episódio 10 da série Cybersecurity in Practice*

[Ver a série](/pt/series/cybersecurity-in-practice)

Uma salvaguarda é útil quando altera o resultado que pretende proteger e o serviço continua a funcionar. Comprar a licença, criar uma política e ver um estado verde são passos úteis, mas nenhum constitui um teste de aceitação completo.

**Protect** é uma atividade do meu modelo de trabalho: Assess, Plan, Protect, Detect, Respond e Recover. Sobrepõem-se, com governação e aprendizagem ao longo do processo; não são os nomes oficiais das fases do Security Adoption Framework da Microsoft. Neste exercício, uma decisão de planeamento transforma-se numa alteração pequena e verificável para o serviço fictício Orders Demo. Não é apresentada uma implementação num cliente nem um teste já concluído.

![Exemplo de registo de início de sessão do Microsoft Entra com o separador Report-only e os resultados de avaliação de cada política.](/images/series/cybersecurity-in-practice/episode-10-report-only-evidence.png)

*Fonte: [Microsoft Learn, análise do impacto de políticas de Acesso Condicional](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only). Exemplo oficial, não do meu tenant. Uma avaliação report-only não prova que a política tenha aplicado um bloqueio. Mantêm-se as legendas em inglês.*

## Comece pela falha que pretende alterar

Suponha que o responsável pelo serviço quer reduzir a possibilidade de uma identidade de suporte comprometida alterar dados de produção. Esse resultado exige mais do que selecionar uma opção de MFA. Identifique a conta interativa de suporte, as suas permissões efetivas, a identidade da aplicação utilizada pelos processos em segundo plano e os dados acessíveis a cada uma.

Escolha uma alteração cujo benefício consiga explicar. Um piloto poderá reforçar o acesso interativo de um grupo de suporte de teste, mantendo as permissões da aplicação como tarefa separada com responsável próprio. Não afirme que uma política de utilizadores protege todas as vias de acesso ao serviço. Registe os percursos excluídos, pressupostos e dependências por resolver.

A [visão geral do SAF da Microsoft](https://learn.microsoft.com/en-us/security/adoption/adoption) ajuda a ligar os resultados de negócio às equipas responsáveis e à implementação. Utilize essa ligação para identificar quem aceita o impacto no serviço e quem pode autorizar uma exceção. O exercício seguinte propõe uma forma de organizar o trabalho, não um procedimento adicional de um produto Microsoft.

## Passe da intenção da política ao acesso observado

Para um piloto de Acesso Condicional, o [guia de planeamento](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access) estabelece a necessidade de licenciamento, funções administrativas e um utilizador de teste não administrador adequados. O Acesso Condicional exige Entra ID P1 ou P2; utilizar o risco do Identity Protection exige P2. Proteja a via de acesso de emergência contra bloqueios antes de alargar a aplicação. As políticas dirigidas a utilizadores não bloqueiam chamadas de service principals.

Escreva a população abrangida, o recurso de destino e o requisito de acesso antes de criar a política. Inclua um início de sessão permitido e outro que deva falhar após a aplicação autorizada. Utilize dados de teste inofensivos e preserve a capacidade de investigar um resultado inesperado. Não enfraqueça controlos existentes que funcionam para facilitar a demonstração da nova política.

O [modo report-only](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only) avalia políticas suportadas sem as aplicar. Analise os resultados individuais, o âmbito e os controlos existentes antes de passar à aplicação efetiva. Este modo não é totalmente invisível: verificações de conformidade de dispositivos podem pedir a seleção de um certificado no macOS, iOS e Android. Considere esta limitação documentada no piloto.

Após a passagem autorizada à aplicação efetiva, repita os casos acordados e verifique qual a política que tomou a decisão. Outra política também pode bloquear o início de sessão. Um piloto aceite regista o resultado real e as exceções; uma captura da configuração deixa o resultado por demonstrar.

## Proteja também o percurso da aplicação

Um controlo de acesso interativo não elimina uma credencial guardada na configuração da aplicação. As [orientações de gestão de segredos da Microsoft](https://learn.microsoft.com/en-us/azure/security/fundamentals/secrets-best-practices) recomendam inventário, armazenamento seguro, obtenção controlada e rotação. Utilize identidade gerida quando a integração a suportar. Uma dependência de terceiros pode continuar a precisar de uma credencial gerida pelo emissor e de um responsável.

Para o Orders Demo, o teste proposto verifica que a aplicação consegue obter o segredo necessário e realizar a tarefa permitida, enquanto uma identidade sem esse acesso não o consegue obter. Analise também os resultados de implementação e diagnóstico para detetar exposição acidental. Não inclua os valores dos segredos no registo de evidências. Não foi executada qualquer tentativa de acesso ou operação sobre segredos para este artigo.

Aplique a mesma disciplina à manutenção. O [Azure Update Manager](https://learn.microsoft.com/en-us/azure/update-manager/overview) suporta avaliação e atualizações agendadas em máquinas Windows e Linux suportadas no Azure e ligadas através do Arc. Identifique a máquina efetiva, a origem das atualizações e a janela de manutenção. Após uma alteração autorizada, verifique o estado instalado e os testes de funcionamento acordados para a aplicação. Uma tarefa de atualização bem-sucedida não prova que o processamento de encomendas continue a funcionar.

## Inclua a recuperação sem pressupor uma prevenção perfeita

Algumas salvaguardas reduzem os danos quando a prevenção falha. As [orientações de cópias de segurança contra ransomware da Microsoft](https://learn.microsoft.com/en-us/azure/security/fundamentals/backup-plan-to-protect-against-ransomware) destacam sistemas críticos, cópias protegidas e validação. Acorde o que o serviço tem de recuperar e as dependências necessárias; depois, organize um restauro autorizado para um destino seguro.

Delimite o exercício: dados permitidos, acesso isolado, responsável pela validação e limpeza. A existência de um ponto de recuperação não demonstra que a aplicação restaurada seja utilizável. Registe o tempo de recuperação e o estado dos dados observados quando o teste ocorrer; não introduza previamente um objetivo de recuperação pressuposto ou um resultado bem-sucedido. A execução detalhada pertence à atividade Recover, mas as suas dependências afetam o desenho de hoje.

## Aceite a alteração com evidências e um responsável

| Salvaguarda proposta | Evidências necessárias para a aceitação | Se o resultado estiver errado |
| --- | --- | --- |
| Política de acesso interativo | Casos permitidos e recusados acordados, com a política responsável identificada | Suspenda o alargamento e utilize o procedimento de recuperação/alteração aprovado |
| Acesso da aplicação a segredos | A operação necessária funciona; a obtenção não autorizada falha; os resultados não contêm segredos | Reveja a identidade, o âmbito e a dependência da aplicação |
| Preparação para manutenção e recuperação | Testes de funcionamento após as correções; exercício de restauro autorizado com responsável e plano de evidências | Mantenha explícitas as evidências em falta e atribua o acompanhamento |

Inclua na decisão os custos e trabalho recorrentes: licenças de identidade, operações de segredos, retenção de telemetria, manutenção e recursos de restauro, quando aplicável. Ter um produto não comprova o direito de utilização dos restantes; não se estabelece aqui um custo fixo de implementação.

Para o exercício desta semana, prepare um registo de alteração com âmbito, operador, evidências esperadas, condições de reversão e data de revisão. Leve os percursos restantes para Detect e Respond, em vez de classificar todo o serviço como protegido após o primeiro piloto bem-sucedido.

Até à próxima,  
**Marcos Nogueira**  
[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
