---
description: Guia simples do modal de cadastro e edição de contatos no WHAZING
icon: address-card
---

# Modal de Edição de Contatos

O **modal de contatos** é a janela que abre quando você cadastra ou edita um contato no sistema. É nela que ficam todas as informações do cliente: nome, telefone, e-mail, etiquetas, carteira, dados de CRM, anotações e muito mais.

Para facilitar a navegação, o modal foi **reorganizado em poucas abas**, e cada aba reúne assuntos relacionados em **cartões**. Assim você não precisa mais pular de aba em aba para encontrar uma opção: dados básicos, preferências, notificações e carteira, por exemplo, estão todos na mesma aba.

> 💡 **Dica:** o título da janela muda sozinho — **"Adicionar contato"** quando é um cadastro novo e **"Editar contato"** quando você abriu um contato que já existe. No topo também aparecem a **foto do perfil** (quando o contato tem uma), o **nome dele** e os **logotipos dos canais** por onde o contato chegou.

***

## 🗂️ Como o modal está organizado

| Aba | O que tem dentro | Quando aparece |
| --- | --- | --- |
| **Dados Contato** | Origem do lead, dados básicos, **Preferências e Automações**, **Notificações da conversa** e **Carteira** | Sempre |
| **Etiqueta** | Rótulos coloridos do contato | Sempre |
| **Adicionais** | Informações extras (nome e valor), com busca e exportação | Só em contato **já salvo** |
| **KANBAN** | **Kanban simples** (quadro, data, valor, comentário) e os **cards do KanbanPro** | Sempre, exceto em **grupos** |
| **Anotações** | Histórico de notas sobre o contato, com busca | Só em contato **já salvo** |
| **Histórico** | **Atendimentos**, **Agendadas** e **Ações da IA**, em sub-abas | Só em contato **já salvo** |
| **Participantes** | Pessoas do grupo | Só em **grupo** de WhatsApp, para **administrador** ou **supervisor** |

> 💡 **Por que menos abas?** Antes, Carteira, Kanban Pro, Mensagens agendadas, Atendimentos e IA tinham abas próprias. Agora elas ficam **dentro** da aba do assunto principal, em cartões ou sub-abas — o que reduz a quantidade de cliques e a rolagem.

## 🕹️ Como navegar nas abas

* 💻 **Computador e tablet:** as abas aparecem na parte de cima do modal, em uma linha. Se houver muitas abas, surgem **setas ( ← → )** nas bordas para deslizar e ver todas.
* 📱 **Celular:** a linha de abas vira um **seletor (menu de lista)** na parte de cima. Toque nele e escolha a aba que quer abrir.

Os nomes e os ícones de cada aba são os mesmos em qualquer tamanho de tela.

***

## 📋 Aba **Dados Contato**

É a aba principal: reúne tudo o que identifica o cliente e o comportamento do sistema com ele.

### 🌱 Origem do lead

Uma faixa no topo mostra **por qual canal** o contato foi cadastrado (ex.: "WhatsApp da Loja"), com a cor configurada daquele canal. Se o contato não tem canal, a faixa não aparece.

### 👤 Dados do contato

| Campo | O que preencher | Regras |
| --- | --- | --- |
| **Nome** | O nome do cliente | **Obrigatório**, até 50 caracteres |
| **Número** | Telefone do contato | Campo com **bandeira do país** (padrão Brasil) que **formata o número automaticamente**. No **cadastro manual**, é obrigatório |
| **ID do grupo** | Somente leitura | Aparece no lugar do número quando o contato é um **grupo** |
| **E-mail** | E-mail do cliente | Validado pelo sistema; se o e-mail estiver inválido, o aviso aparece no próprio campo |
| **Documento** | CPF ou CNPJ | Usado pelos **gateways de cobrança** (Asaas, Mercado Pago etc.). Aceita só números, confere o dígito verificador e **salva apenas os dígitos** |
| **Data de nascimento** | Data de nascimento do contato | **Opcional**. Campo de data com ícone de bolo. Abre o calendário ou aceita digitação no formato `AAAA-MM-DD`. Data inválida mostra o aviso **“Informe uma data de nascimento real. Use o calendário ou digite no formato AAAA-MM-DD.”** Pode ser limpo pelo **X**; se ficar vazio, o contato é salvo sem data |

> ℹ️ **Grupos:** o campo de número vira o **ID do grupo**, e o sistema mostra um aviso com o código `...@g.us` — é esse código que você usa para enviar mensagens ao grupo pela API.

> 🎂 **Data de nascimento:** o campo aparece na aba **Dados Contato**, logo abaixo de **Documento**, tanto no cadastro novo quanto na edição. Uma data trazida pela [importação de contatos](importarcontatos.md) também aparece aqui quando você edita o contato. Ela é usada, por exemplo, pelos **Avisos de Aniversário**.

> 💡 **Campos que só aparecem quando existem:** **@username** (Telegram/Instagram) e **código do país** ficam visíveis apenas se o contato já tiver esses dados.

### ✅ Validar se o número possui WhatsApp

Abaixo dos dados aparece o interruptor **"Validar se o número possui WhatsApp"**, que só é exibido quando há um número preenchido (não aparece em grupos).

* **Ligado (padrão):** ao salvar, o sistema **confere no WhatsApp** se o número existe. Se existir, ele guarda também a **foto do perfil**, o **identificador do WhatsApp (LID)** e o **apelido do perfil (pushname)** — o **nome digitado por você é mantido**. Se **não** existir, o cadastro **não é concluído** e aparece o aviso **"Não encontramos Whatsapp no número que você tentou cadastrar"**.
* **Desligado:** o sistema grava o número **sem conferir** no WhatsApp — útil para um número novo, que ainda não está no aplicativo. Com o interruptor desligado, a tela mostra o aviso: _"Nesta gravação a validação não será feita, porque você a desligou aqui."_

Ao lado do interruptor aparece um **selo** com o resultado da **última verificação gravada** para o número. O interruptor indica apenas o que você quer fazer na próxima gravação; ele ligado não significa que o número já foi confirmado.

| Selo | O que significa |
| --- | --- |
| **Validado** | Confirmamos que este número tem WhatsApp. |
| **Não validado** | Ninguém confirmou se este número tem WhatsApp. O cadastro foi salvo do jeito que você digitou. |
| **Não foi possível validar** | A verificação não pôde ser feita. Pode ser porque nenhum canal conectado permite essa consulta — a API oficial do WhatsApp não oferece essa verificação — ou porque a consulta falhou. Se a consulta falhou, o número pode estar certo; para tentar de novo, salve o contato outra vez mais tarde. |

> ⚠️ **Grupos não passam por essa validação** e não mostram o selo, porque o identificador de grupo é diferente de um número de telefone.

### 🔒 Número escondido (configuração HideNumber)

Se o administrador ativou a opção **HideNumber** nas configurações, o campo de número fica **escondido dos usuários comuns** ao editar um contato. Só **administradores e supervisores** continuam vendo e editando o número. No **cadastro novo**, o campo aparece para todos.

### 🤖 Preferências e Automações

No mesmo cartão de dados, mais abaixo, ficam os interruptores que controlam o comportamento do sistema **para aquele contato**:

| Opção | Para que serve | Quem vê |
| --- | --- | --- |
| **Desativar BOT Interno** | Impede que o chatbot responda a esse contato | Administrador e supervisor |
| **Desativar Integrações** | Desliga integrações (Typebot, N8N etc.) para o contato | Todos |
| **Desativar Campanha** | Tira o contato das campanhas de WhatsApp | Todos |
| **Desativar Campanha de Email** | Tira o contato das campanhas por e-mail | Todos |
| **Desativar KANBAN** | Não mostra o contato no quadro Kanban | Todos |
| **Ignorar contato** | Faz o sistema tratar o contato como "ignorado" | Administrador e supervisor |
| **Desativar avaliação** | Não envia a pesquisa de avaliação ao encerrar o atendimento | Administrador e supervisor |
| **Desativar Transcrição** | Não transcreve os áudios enviados por esse contato | Todos |

### 🔔 Notificações da conversa (silenciar)

Ainda na aba **Dados Contato** existe o campo **Notificações da conversa**, que controla os avisos das mensagens desse contato:

| Opção | O que faz |
| --- | --- |
| **Ativadas** | O contato volta a notificar normalmente |
| **Silenciadas por 8 horas** | Para de notificar por 8 horas |
| **Silenciadas por 1 semana** | Para de notificar por 7 dias |
| **Silenciadas sempre** | Para de notificar até você mudar |

> 💡 **Silenciar não bloqueia o contato:** as mensagens continuam chegando e aparecendo no atendimento. O que muda é só o aviso.

> ⚠️ Este campo aparece **apenas ao editar um contato já salvo**, porque o silenciamento é gravado separadamente e precisa do contato criado.

### 👛 Carteira

Ainda na aba **Dados Contato**, o cartão **Carteira** define o **responsável** pelo contato:

* Toque no campo e escolha um **usuário** — a lista mostra a **foto do atendente** e uma bolinha indicando se ele está **online ou offline** no momento.
* Pode-se escolher **apenas 1 responsável** por vez (para trocar, remova o atual e escolha outro).
* Em **grupos**, o cartão não aparece.

> 💡 Quando a carteira está ativa, os atendimentos desse contato vão **direto para o responsável**.

***

## 🏷️ Aba **Etiqueta**

Classifique o contato com **rótulos coloridos** (ex.: VIP, Pendente):

* Pode escolher **quantas etiquetas quiser** — cada uma aparece com sua cor.
* Se nenhuma etiqueta estiver cadastrada, o aviso **"Ops... Sem etiquetas disponíveis!!"** aparece na lista.
* Em caso de dúvida, veja o [Glossário — Etiqueta](../../../glossario.md).

***

## ℹ️ Aba **Adicionais**

Campos livres para qualquer informação extra do cliente (ex.: "empresa", "cidade", "cargo"). Cada item tem um **nome** (Descrição) e um **valor** (Informação), e você pode adicionar ou remover quantos quiser.

A aba também tem:

* 🔎 **Busca:** filtra os itens pelo texto digitado, útil quando o contato tem muitas informações;
* 📤 **Exportar Excel:** baixa as informações adicionais em uma planilha.

> 💡 É aqui que as colunas extras da [importação de contatos](importarcontatos.md) ficam salvas.

***

## 📊 Aba **KANBAN**

Reúne o funil de vendas em dois cartões.

### Kanban simples

| Campo | O que preencher |
| --- | --- |
| **Quadro** | Selecione em qual coluna/etapa do Kanban o contato está — a lista mostra a cor de cada quadro |
| **Data** | Prazo ou data de referência |
| **Valor** | Valor do negócio, já com o símbolo da moeda do sistema |
| **Comentário** | Texto livre para anotações da venda |

### KanbanPro

O cartão **KanbanPro** mostra os **cards do Kanban Pro** ligados a esse contato. Ele aparece **somente em contatos já salvos** (não no cadastro novo). Detalhes em [Kanban Pro](../../kanban-pro/README.md).

> ⚠️ A aba **KANBAN** não aparece para **grupos**.

***

## 📝 Aba **Anotações**

Histórico de notas sobre o contato:

* 🔎 **Buscar nas anotações:** procure pelo texto das notas. A busca funciona a partir de **3 letras**; com 1 ou 2, a tela avisa que é preciso digitar mais.
* Cada anotação mostra o **texto**, **quem escreveu** (o nome do usuário ou **Bot**, quando foi o robô), a **data** e o **número do atendimento**, que é um **link** para abrir a conversa onde a nota foi criada.
* 🗑️ **Excluir:** o ícone de lixeira aparece **apenas para administradores** e o sistema pede **confirmação** ("Deseja realmente deletar a anotação?").
* Se não houver notas, aparece **"Nenhuma anotação cadastrada."**; se a busca não encontrar nada, **"Nenhuma anotação encontrada para esta busca."**

> ⚠️ **Detalhe da versão atual:** na tela, os rótulos **"TicketID"** e **"Criado em"** aparecem trocados — o número do atendimento é exibido ao lado de "Criado em", e a data ao lado de "TicketID". O conteúdo está certo; apenas os rótulos estão invertidos.

***

## ⏰ Aba **Histórico**

As três listas que antes eram abas separadas agora ficam em **sub-abas** dentro de **Histórico**, para evitar uma rolagem muito longa:

### 🎧 Atendimentos

Histórico completo de **tickets** do contato:

* **Data inicial** e **Data final** filtram os atendimentos pelo período;
* quando há filtro ativo, aparece um **contador** com a quantidade encontrada e o botão **Limpar filtro**;
* cada linha mostra **#número do atendimento**, a **data** e o **atendente** responsável (quando houver);
* clique na linha (ou no ícone de chat) para **abrir a conversa completa**, sem sair do modal;
* sem resultados no período, aparece **"Nenhum atendimento no período selecionado."**

### ⏰ Agendadas

Mostra as **mensagens agendadas** para esse contato:

* cada item traz **"Agendado para:"** com a data e a hora do envio e **"Msg:"** com o texto ou o nome do arquivo que será enviado;
* 🗑️ é possível **excluir** um agendamento — o sistema pede confirmação antes de apagar e avisa que a ação **não pode ser revertida**.

Quer saber como criar? Veja a doc de [Agenda](../../agenda/README.md).

### 🤖 Ações da IA

Lista as **ações automáticas que a Inteligência Artificial** realizou com esse contato:

* botão **Atualizar** para buscar as ações mais recentes;
* filtro **Filtrar por ação**, com opções como **Classificação automática**, **Etiquetas aplicadas**, **Interesse classificado**, **Movido no kanban**, **Encaminhado p/ humano**, **Fila alterada** e **Anotação interna**;
* cada item mostra a **ação**, o **número do atendimento**, o **motivo** (quando registrado) e a **data**;
* se não houver nada, aparece **"Nenhuma ação registrada pela IA."**; se a carga falhar, aparece a mensagem de erro com o botão **Tentar de novo**.

***

## 👥 Aba **Participantes** (só para grupos)

Aparece apenas quando o contato é um **grupo** e você é **administrador ou supervisor** (e o grupo está em um canal WhatsApp):

* Lista todas as pessoas que participam do grupo (nome, número, LID).
* 🔄 **Atualizar:** busca novamente a lista mais recente.
* 📤 **Exportar Excel:** baixa a lista dos participantes em planilha `.xlsx` (o nome do arquivo leva o nome do grupo).

***

## 💾 Salvando o contato

1. Clique em **Salvar** no rodapé.
2. O sistema verifica os campos obrigatórios — se faltar o **nome** (ou ele passar de 50 caracteres) ou o **e-mail** for inválido, aparece o aviso **"Ops! Verifique os erros..."** e nada é salvo.
3. No **cadastro manual de um contato novo**, o **número** também é obrigatório. Se o interruptor **Validar se o número possui WhatsApp** estiver ligado, o número é conferido no WhatsApp antes de gravar.
4. Com tudo certo, o contato é gravado junto com **etiquetas** e **quadro do Kanban**, e uma notificação confirma a ação ("Contato criado!" ou "Contato editado!").
5. O **silenciamento das notificações** é gravado no mesmo clique em **Salvar**, mas por um caminho separado — por isso o campo só aparece em contatos já salvos.
6. **Cancelar** fecha o modal **sem salvar** nada.

> ⚠️ **Cuidado com alterações não salvas:** mudanças nas abas (etiquetas, Kanban, adicionais, carteira, preferências) só valem depois de clicar em **Salvar**.

### 🧾 Erros comuns ao salvar

| Mensagem | O que significa |
| --- | --- |
| **Ops! Verifique os erros...** | Nome vazio ou com mais de 50 caracteres, ou e-mail inválido |
| **Já existe um cadastro com esse telefone!** | O número já está cadastrado em outro contato |
| **Esse WhatsApp já pertence a outro cadastro, com um telefone diferente. Procure o contato pelo nome para conferir qual é o número certo.** | O identificador do WhatsApp já está em outro contato; procure o contato pelo nome e ajuste o número |
| **Não encontramos Whatsapp Conectado** | Não há um canal de WhatsApp ativo na empresa |
| **Não encontramos Whatsapp no número que você tentou cadastrar** | O número não existe no WhatsApp — confira o número ou desligue a validação |
| **Informação adicional duplicada!** | Duas informações adicionais com o mesmo nome |
| **Ocorreu um erro!** | Erro não previsto. Um **CPF/CNPJ com dígito inválido** não tem mensagem própria e cai aqui |

***

## ✅ Resumo rápido

| Quero... | Onde |
| --- | --- |
| Cadastrar/editar nome, telefone, e-mail, documento, data de nascimento | **Dados Contato** |
| Bloquear bot / integrações / campanhas / avaliação / transcrição | **Dados Contato → Preferências e Automações** |
| Silenciar os avisos de um contato | **Dados Contato → Notificações da conversa** |
| Definir o responsável | **Dados Contato → Carteira** |
| Etiquetar/classificar | **Etiqueta** |
| Informações extras, com busca e exportação | **Adicionais** |
| Colocar o contato em um Kanban e ver o KanbanPro | **KANBAN** |
| Ver o que já foi anotado | **Anotações** |
| Ver atendimentos, mensagens agendadas e ações da IA | **Histórico** |
| Ver quem está no grupo | **Participantes** |
