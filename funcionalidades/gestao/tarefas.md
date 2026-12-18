---
icon: clipboard-list
---

# Tarefas

O módulo de **Tarefas** ajuda a organizar o trabalho interno da equipe. Cada tarefa tem um responsável (uma pessoa ou uma equipe), um prazo, uma prioridade e um status, e caminha por um quadro no estilo Kanban até ser concluída.

Além do quadro, a tela oferece uma **visualização em calendário**, **filtros**, **anexos**, **comentários**, **alertas automáticos** e o **histórico de movimentações** de cada tarefa.

> 💡 O filtro por usuário aparece apenas para administradores e supervisores. Os demais perfis trabalham com as tarefas do seu dia a dia.

***

## ➕ Criando uma tarefa

1. Abra **Tarefas** no menu do sistema.
2. Clique no botão **Adicionar**, no canto superior direito da tela.
3. Preencha os campos da seção **Informações**:
   * **Nome** — o título da tarefa (obrigatório).
   * **Descrição** — o que precisa ser feito (obrigatório).
   * **Comentários** — observações extras, se quiser (opcional).
4. Na seção **Organização**, escolha para quem a tarefa vai:
   * **Usuário** — a tarefa fica com uma pessoa. Selecione o **Responsável** na lista; ao lado de cada nome aparece **Online** ou **Offline**.
   * **Equipe** — a tarefa fica com um grupo. Selecione a equipe no campo **Equipe**.
5. Defina a **Prioridade**:

| Opção na tela | Quando usar |
| --- | --- |
| **⏰ Urgente** | Precisa ser resolvida o quanto antes |
| **⌛ Prazo Moderado** | Tem prazo, mas com alguma folga |
| **🕗 Pouca Urgência** | Pode esperar as tarefas mais importantes |
| **🕰️ Sem Pressa** | Não tem urgência |

6. Escolha a **Data Limite** no calendário que abre ao clicar no campo.
7. Se quiser, anexe arquivos na seção **Anexos** (explicada mais abaixo).
8. Clique em **Salvar**. Se desistir, use **Cancelar** para fechar sem gravar.

> 💡 Ao criar, a tarefa entra na coluna **Aguardando Início**. O campo **Status** só aparece ao editar uma tarefa já criada.

Quando a tarefa é criada para outra pessoa ou equipe, ela passa a aparecer na lista do responsável, e o resumo diário conta a novidade para ele.

***

## 🖥️ Conhecendo a tela

Na parte de cima da tela de **Tarefas** você encontra:

* **Busca** — campo de pesquisa para localizar tarefas pelo texto.
* **Usuário** — filtro por pessoa, disponível apenas para administradores e supervisores.
* **Prioridade** — mostra somente as tarefas de uma prioridade.
* **Data** — recorta a lista por prazo.
* **Kanban / Calendário** — alterna entre o quadro de colunas e a visão de calendário.
* **Sino 🔔** — abre as preferências de **Alertas de tarefas**.
* **Adicionar** — cria uma nova tarefa.

Cada cartão do quadro mostra:

* o número da tarefa (**#123**);
* a etiqueta de prioridade (quando não é "Sem Pressa");
* o nome e um trecho da descrição;
* ícones indicando quantos **anexos** existem e se há **comentários**;
* a **data limite**, que fica vermelha quando a tarefa está vencida, laranja quando vence hoje e cinza quando está perto do prazo (passe o mouse sobre a data para ver o aviso);
* o responsável — a foto/iniciais do usuário ou uma etiqueta roxa com o nome da equipe;
* a data da última mudança de status (**Alterado Status em**).

Ao passar o mouse sobre o cartão aparecem os botões de ação: **duplicar**, para todos, e também **editar** e **excluir**, para administradores, supervisores e para quem criou a tarefa.

***

## 📋 As colunas do quadro

O quadro (Kanban) é dividido em colunas, cada uma com um status:

| Coluna | O que significa |
| --- | --- |
| **Recusadas** | Tarefas que foram recusadas e não serão executadas |
| **Aguardando Início** | Tarefas criadas que ainda não começaram |
| **Em Andamento** | Tarefas que estão sendo executadas |
| **Em Atraso** | Tarefas que passaram da data limite |
| **Completa** | Tarefas finalizadas |

**Para mudar o status**, arraste o cartão de uma coluna para outra. O sistema salva a mudança na hora e mostra o aviso "Tarefa movida para ...".

> ⚠️ A coluna **Em Atraso** só aparece quando existe alguma tarefa atrasada, e **não aceita cartões arrastados manualmente**. As tarefas atrasadas são gerenciadas automaticamente pelo sistema: ao abrir a tela, tarefas em **Aguardando Início** ou **Em Andamento** com a data limite vencida passam sozinhas para **Em Atraso**.

Na coluna **Completa**, a lista mostra 20 tarefas por vez. Se houver mais, aparece o botão **Carregar mais (n)**, onde **n** é quantas ainda faltam aparecer.

***

## 📅 Visualização em calendário

No seletor **Kanban / Calendário**, escolha **Calendário**. As tarefas aparecem nas datas da **Data Limite**, com uma legenda das cores de cada status.

* Use os botões do calendário para ver **mês**, **semana** ou **dia**.
* **Clique em um dia vazio** para criar uma tarefa já com a data preenchida.
* **Clique em uma tarefa** para abrir os **Detalhes da Tarefa**.
* **Arraste uma tarefa** para outro dia para mudar a data limite. A mudança é salva automaticamente.
* Tarefas **Completas** aparecem riscadas e mais discretas.
* Os cartões do calendário também mostram a prioridade (uma bolinha colorida) e, nas visões de semana e dia, o responsável.

> 💡 Só quem pode editar a tarefa (administrador, supervisor ou quem criou) consegue arrastá-la no calendário.

***

## 🔍 Filtros e busca

Os filtros ficam no topo da tela e funcionam junto com o quadro e com o calendário.

* **Busca** — digite parte do texto e aguarde: a lista é atualizada sozinha.
* **Usuário** — para administradores e supervisores. As opções são **Minhas tarefas**, **Todas as tarefas** ou uma pessoa específica (com bolinha verde para online e vermelha para offline).
* **Prioridade** — mostra apenas as tarefas de uma prioridade. Use o **X** do campo para limpar.
* **Data** — opções **Hoje**, **Esta semana**, **Este mês** e **Atrasadas**.

> 💡 Os filtros não ficam salvos: ao sair e voltar para a tela, a visualização volta ao padrão (Minhas tarefas, sem prioridade e sem data).

***

## 👁️ Detalhes da tarefa

Clique em qualquer cartão do quadro ou do calendário para abrir **Detalhes da Tarefa**. A janela mostra, somente para leitura:

* **Tarefa**, **Descrição**, **Status**, **Data Limite**, **Prioridade**;
* **Alterado Status em** — quando o status mudou pela última vez;
* **Responsável** — com a indicação se é um usuário ou uma equipe;
* **Comentários**;
* **Anexos**;
* **Histórico** das movimentações.

No rodapé ficam os botões **Excluir**, **Editar** e **Fechar**. Os botões **Excluir** e **Editar** aparecem apenas para administradores, supervisores e para quem criou a tarefa.

***

## 📎 Anexos

Cada tarefa pode ter **arquivos anexados** — a foto do problema, o orçamento em PDF, a planilha de valores, o áudio da reunião.

**Como anexar:**

1. Abra a tarefa (nova ou existente) e localize a seção **"Anexos"**.
2. **Arraste o arquivo** para a área tracejada ("Arraste um arquivo aqui ou clique para escolher") **ou clique nela** para escolher no computador. Pode enviar vários de uma vez.
3. Pronto: o arquivo entra na lista com o ícone do tipo e o tamanho.

> 💡 Está criando uma tarefa que ainda não foi salva? Os arquivos escolhidos ficam marcados como **"será enviado ao salvar"** — assim que você salvar a tarefa, eles são anexados automaticamente.

**O que é aceito:** imagens, vídeos, áudios, PDF, documentos do Word, planilhas do Excel, apresentações do PowerPoint, TXT, CSV e ZIP.

### Limites e regras

* **Tamanho:** até **50 MB por arquivo** — o sistema avisa na hora se o arquivo passar disso.
* **Tipos bloqueados:** arquivos **executáveis/instaladores** (como .exe, .bat, .msi, .sh, .php, .html) não são aceitos, por segurança.
* Os anexos ficam **dentro da tarefa**, na lista da seção Anexos — não aparecem no card da lista.

### O que dá para fazer com cada anexo

* **👁️ Visualizar** — abre o arquivo: imagens e vídeos aparecem direto na tela; PDF e demais tipos abrem em outra aba do navegador.
* **⬇️ Baixar** — salva o arquivo no computador, com o nome original.
* **🗑️ Excluir** — remove o anexo da tarefa (quem está editando a tarefa pode fazer isso).

***

## 🕘 Histórico de movimentações

Toda tarefa guarda um **histórico** do que aconteceu com ela. Ele fica no fim da janela **Detalhes da Tarefa**, na seção **Histórico**, e é somente leitura — ninguém edita nem apaga registros.

**O que aparece em cada linha:**

* **Quem fez** — o nome do usuário. Quando a mudança foi feita pelo próprio sistema (por exemplo, a tarefa passou sozinha para **Em Atraso**), aparece **Sistema**;
* **O que aconteceu** — **criou a tarefa**, **alterou** ou **movimentou**;
* **O que mudou** — no formato **Campo: valor antigo → valor novo**. Por exemplo: **Status: Em Andamento → Completa**;
* **Data e hora** da mudança.

O número ao lado do título **Histórico** é o total de registros. A lista mostra os acontecimentos **mais recentes primeiro** e rola dentro da própria seção. Quando há mais registros do que os exibidos, aparece o aviso **Mostrando X de Y**.

**Campos que entram no histórico:** Tarefa (nome), Descrição, Data Limite, Status, Prioridade, Comentários, Responsável e Equipe. Textos muito longos são cortados com "…" na visualização.

**Se algo der errado:** a seção mostra a mensagem **"Não foi possível carregar o histórico."** com o botão **Tentar de novo**. O restante da janela de detalhes continua funcionando.

> 💡 Tarefas criadas antes deste recurso podem aparecer com **"Nenhum registro de histórico"** — isso é normal, o histórico começa a ser gravado a partir das movimentações seguintes.

***

## 🔄 Mudando o status de uma tarefa

Há três formas de mudar o status:

1. **Arrastar o cartão** entre as colunas do quadro Kanban.
2. **Editar a tarefa** e escolher outro **Status** no formulário.
3. **Arrastar a tarefa no calendário** — nesse caso a data limite muda, não o status.

O status **Em Atraso** não pode ser escolhido à mão: ele é aplicado pelo sistema quando a data limite passa. No formulário de edição, essa opção aparece desabilitada.

Cada mudança fica registrada no **Histórico** da tarefa, com o status anterior e o novo.

***

## 🔔 Notificações e alertas

O sistema avisa o que está acontecendo com as suas tarefas de duas formas: pelas **notificações do sistema** e por um **resumo diário**.

### Preferências de alerta

Na tela de **Tarefas**, clique no **sino 🔔** (no topo, ao lado do botão de adicionar) para abrir **"Alertas de tarefas"** e escolher o que quer receber:

| Opção | O que avisa |
| --- | --- |
| **"Tarefa atribuída a mim"** | Alguém criou uma tarefa para você |
| **"Tarefa vencendo ou vencida"** | Uma tarefa sua está no prazo final ou passou dele |
| **"Tarefa concluída"** | Uma tarefa sua foi finalizada |
| **"Notificação do navegador"** | Além do aviso dentro do sistema, o próprio navegador mostra a notificação (ele pede permissão na primeira vez). Se você recusar, os alertas continuam aparecendo dentro do sistema |

As preferências são salvas na hora em que você liga ou desliga cada opção e ficam guardadas para o seu usuário — cada pessoa configura as suas.

### Resumo das suas tarefas

Quando existem tarefas **vencidas** ou **vencendo hoje**, o sistema abre a janela **"Resumo das suas tarefas"** uma vez ao dia, com a contagem de cada situação:

* **"{n} tarefa(s) vencida(s)"**
* **"{n} tarefa(s) vencendo hoje"**
* **"{n} nova(s) tarefa(s) para você"**

Clicando em **vencidas**, a lista abre filtrada em **Atrasadas**; clicando em **vencendo hoje**, abre filtrada em **Hoje**. A linha de **novas tarefas** apenas abre a lista de tarefas, sem filtro. Se você fechar a janela, ela não volta no mesmo dia.

### Sinais visuais na tarefa

* 📌 **"Tarefa vencida"** — passou do prazo.
* ⏰ **"Vence hoje"** — o prazo termina no dia atual.
* 🕐 **"Vence em breve"** — o prazo está chegando.

> ⚠️ As tarefas **atrasadas são gerenciadas automaticamente pelo sistema**: não é preciso movê-las de coluna para "marcar" o atraso.

***

## ⚙️ Permissões e configurações

**Quem pode o quê:**

* **Administradores e supervisores** podem ver as tarefas de qualquer usuário (filtro **Usuário**), além de editar e excluir qualquer tarefa.
* **Demais usuários** editam e excluem apenas as tarefas que criaram.
* **Duplicar** está disponível para todos: o sistema cria uma cópia da tarefa com os mesmos dados.
* **Arrastar cartões no quadro** está disponível na tela para quem tem acesso ao módulo.

**Configurações do sistema:** em **Configurações de Atendimento → Configurações de Tarefas**, na seção **Módulo: Tarefas**, existem dois interruptores:

| Opção | O que muda |
| --- | --- |
| **Permitir que usuários criem tarefas para outros usuários** | Com a opção ativada, usuários comuns podem escolher qualquer pessoa como responsável. Desativada, a lista de responsáveis mostra apenas o próprio usuário |
| **Permitir que usuários criem tarefas para outras equipes** | Com a opção ativada, usuários comuns podem direcionar tarefas para qualquer equipe. Desativada, aparecem apenas as equipes das quais o usuário participa |

> 🔒 Caso as permissões estejam desativadas, o usuário só poderá criar tarefas para si mesmo ou para sua própria equipe.

***

## ❓ O que não foi possível confirmar no frontend

Os pontos abaixo dependem do servidor e não puderam ser verificados apenas pelo código da tela:

* **Busca** — a tela envia o texto digitado para o servidor; não é possível confirmar quais campos são pesquisados (nome, descrição, comentários ou todos).
* **Filtro de Data** — as opções **Hoje**, **Esta semana**, **Este mês** e **Atrasadas** são interpretadas pelo servidor; a regra exata (por exemplo, se "Esta semana" começa no domingo ou na segunda) não está no frontend.
* **Aviso no chat interno** — a documentação anterior afirmava que a criação de uma tarefa gera uma notificação no chat interno. O frontend atual exibe avisos e o resumo de tarefas; não foi possível confirmar se o aviso no chat interno continua sendo enviado.
* **Anexos no histórico** — o histórico registra os campos listados acima; não foi possível confirmar se anexos incluídos ou removidos geram registro.
* **Comentários no histórico** — o campo **Comentários** entra no histórico quando é alterado, mas cada comentário individual não aparece como um registro separado.
* **Arrastar no Kanban** — a tela não bloqueia o arrasto por perfil; não foi possível confirmar se o servidor recusa a mudança de status de uma tarefa que o usuário não criou.
