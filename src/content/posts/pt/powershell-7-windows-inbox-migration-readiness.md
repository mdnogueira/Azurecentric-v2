---
title: "O PowerShell 7 está a chegar ao Windows: prepare a automação, não apenas o instalador"
description: "A chegada do PowerShell 7 ao Windows tornará o shell moderno mais acessível."
pubDate: "2026-11-17T20:07:20+00:00"
language: "pt-PT"
updatedDate: "2026-12-06"
category: "powershell"
tags: ["powershell", "windows-server", "automation"]
translationKey: "powershell-7-windows-inbox-migration-readiness"
draft: false
---

![Ficha de migração PowerShell: hosts de execução e contexto da conta](/assets/images/news-catchup-20261206/powershell-windows.pt.svg)

Ilustração editorial deste artigo; não é uma captura de produto.

Revisão retrospetiva. Anúncio original: 2026-11-17. Preparado a 6 de dezembro de 2026; não é notícia de última hora.

A chegada do PowerShell 7 ao Windows tornará o shell moderno mais acessível. No entanto, não nos indica se uma tarefa agendada, um script de implementação ou um módulo de gestão antigo está pronto para ser utilizado. O trabalho útil começa com o contexto de execução de cada trabalho.

A [equipa do PowerShell anunciou a alteração a 17 de novembro](https://devblogs.microsoft.com/powershell/powershell-7-coming-to-windows/). A Microsoft planeia a inclusão a partir da próxima versão do Windows. Trata-se de uma mudança prospetiva, e não de uma afirmação de que todas as máquinas com Windows suportadas já incluem o PowerShell 7.

## Separar a preterição da remoção

A [KB5137172](https://support.microsoft.com/en-us/servicing/os/windows/docs/2026/11/kb5137172-windows-powershell-5-1-deprecation) indica que o Windows PowerShell 5.1 está preterido, mantém-se suportado ao longo do ciclo de vida relevante do Windows e será removido numa versão futura do Windows, de acordo com um calendário a comunicar. A preterição deve, portanto, criar um lista de tarefas de migração. Não deve desencadear uma edição de emergência de todas as tarefas para apontar para um executável diferente.

Um inventário útil tem uma linha por trabalho: proprietário, executável, conta, acionador, módulos, dependências de remoting e procedimento de recuperação. Inclua os scripts chamados por outros scripts. Caso contrário, um lançamento de nível superior bem-sucedido pode ocultar um processo filho incompatível.

## Teste da forma como o trabalho é realmente executado

O [guia de migração](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/migrating-from-windows-powershell-51-to-powershell-7) explica a operação lado a lado e as diferenças nos módulos, perfis e remoting. Uma sessão interativa de administrador não é um substituto adequado para uma conta de serviço a executar sem intervenção.

Considere um trabalho de manutenção ilustrativo que tem sucesso quando um administrador abre um terminal. A versão agendada pode utilizar outro perfil, diretório de trabalho ou caminho de módulos. A sua falha pode aparecer apenas após uma reinício, quando o estado em cache desaparece. O teste deve reproduzir esse contexto e verificar a tarefa resultante, em vez de aceitar apenas um código de saída zero.

O anúncio identifica também trabalho ainda por concluir no MSIX em torno da execução do SYSTEM, cmdlets do DISM e definições em toda a máquina. Consulte o [registo de problemas de empacotamento](https://github.com/PowerShell/PowerShell/issues/27565) em relação ao pacote exato que pretende implementar. Não assuma que uma versão mais recente do shell resolve todas as limitações de empacotamento.

## Torne a primeira migração deliberadamente pequena

Escolha um trabalho com proprietário, saída observável e um rollback claro. Registe o seu comportamento atual, execute a versão proposta contra entradas não produtivas representativas e compare o resultado. Inclua falha de autenticação, módulos em falta e uma segunda execução: a execução repetida pode expor problemas que a primeira execução passou ao lado.

Para um trabalho que altera recursos, mantenha o antigo agendamento desativado em vez de permitir que ambas as versões atuem no mesmo alvo. A promoção deve incluir a responsabilidade sobre os alertas e uma forma documentada de regressar ao anfitrião anterior.

O próprio PowerShell é de código aberto; a migração consome ainda assim tempo de engenharia, e as operações do Azure invocadas por um script podem incorrer em custos. A decisão deve basear-se na compatibilidade e suportabilidade, e não numa suposição de que uma alteração no instalador torna o trabalho gratuito.

Comece pelo inventário. Ele fornece-lhe uma ordem defensável para a migração e identifica o conjunto reduzido de trabalhos que necessitam de uma investigação mais aprofundada antes da alteração do respetivo anfitrião.

Até à próxima,

**Marcos Nogueira**

[Ligue-se a mim no LinkedIn](https://www.linkedin.com/in/mdnoga/)
