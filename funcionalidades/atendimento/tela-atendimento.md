---
description: >-
  Guia completo da tela Atendimento do Whazing — como encontrar conversas,
  responder clientes e usar todos os recursos.
---

# Tela Atendimento

A tela **Atendimento** é o coração do Whazing: é nela que sua equipe lê as mensagens dos clientes, responde, transfere conversas e encerra atendimentos. Todo o trabalho do dia a dia acontece aqui.

> 💡 **Nunca usou o sistema?** Veja primeiro o [Glossário de Termos](../../glossario.md) e os [Primeiros Passos](../../primeiros-passos.md).
>
> 📄 Nesta seção você também encontra guias que aprofundam recursos citados aqui: [Avaliação de Atendimento](avaliacao.md), [Formatação de Texto](formatacao-de-texto.md), [Chave PIX](chave-pix.md), [Mensagens Rápidas](mensagens-rapidas.md), [Agendamento pela tela de Atendimento](../agenda/agendamento-pelo-atendimento.md) e [Assistente IA — Menu Copiloto](assistente-ia-menu-copiloto/).

***

## Índice

1. [Conhecendo a tela](tela-atendimento.md#conhecendo-a-tela)
2. [Status dos atendimentos](tela-atendimento.md#status-dos-atendimentos)
3. [A lista de atendimentos em detalhe](tela-atendimento.md#a-lista-de-atendimentos-em-detalhe)
4. [Como encontrar um atendimento](tela-atendimento.md#como-encontrar-um-atendimento)
5. [Itens arquivados](tela-atendimento.md#itens-arquivados)
6. [Como abrir uma conversa](tela-atendimento.md#como-abrir-uma-conversa)
7. [Conversando com o cliente](tela-atendimento.md#conversando-com-o-cliente)
8. [Ações dentro da conversa (mensagens)](tela-atendimento.md#ações-dentro-da-conversa-mensagens)
9. [Silenciar contato](tela-atendimento.md#silenciar-contato)
10. [Ações do atendimento (cabeçalho da conversa)](tela-atendimento.md#ações-do-atendimento-cabeçalho-da-conversa)
11. [Informações do cliente (painel do cliente)](tela-atendimento.md#informações-do-cliente-painel-do-cliente)
12. [Impressão e PDF da conversa](tela-atendimento.md#impressão-e-pdf-da-conversa)
13. [Criar um novo atendimento](tela-atendimento.md#criar-um-novo-atendimento)
14. [Permissões: o que muda entre administrador, supervisor e atendente](tela-atendimento.md#permissões-o-que-muda-entre-administrador-supervisor-e-atendente)
15. [Diferenças por canal (WhatsApp, Instagram, Telegram etc.)](tela-atendimento.md#diferenças-por-canal-whatsapp-instagram-telegram-etc)
16. [Configurações que mudam o que aparece na tela](tela-atendimento.md#configurações-que-mudam-o-que-aparece-na-tela)
17. [Problemas comuns](tela-atendimento.md#problemas-comuns)
18. [Grupos no atendimento](tela-atendimento.md#grupos-no-atendimento)

***

## Conhecendo a tela

Ao entrar no menu **Atendimento**, você verá a tela dividida em algumas áreas principais:

| Área                                 | O que é                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| **Lista de atendimentos** (esquerda) | A fila de conversas, organizada por status (abertos, pendentes, fechados, arquivados) |
| **Barra de busca e filtros**         | Onde você pesquisa e filtra os atendimentos                                           |
| **Área da conversa** (centro)        | As mensagens trocadas com o cliente                                                   |
| **Painel do cliente** (direita)      | Informações do contato: etiquetas, carteira, CRM, anotações, agenda                   |

<figure><img src="../../.gitbook/assets/telaatendimento2.png" alt=""><figcaption></figcaption></figure>

### Ao abrir o Atendimento (sem conversa selecionada)

Quando você entra no **Atendimento** e ainda não há uma conversa aberta, aparece uma **tela inicial** no centro:

* o **logotipo** da empresa;
* a saudação **“Olá, {seu nome}!”** (se o nome não estiver disponível, aparece só “Olá!”);
* a frase **“Selecione uma conversa para continuar ou inicie um novo atendimento.”**;
* **cartões de resumo** com os números do momento: **Em atendimento** e **Aguardando**. Também podem aparecer **Com bot/IA** (quando o sistema usa a pílula “Chatbot”) e **Grupos em atendimento** (quando os grupos estão liberados);
* o botão **Iniciar novo atendimento** (ícone ➕), que abre a janela de novo atendimento.

> 💡 Se todos os números estiverem zerados, os cartões não aparecem: ficam só o logotipo, a saudação e o botão. Enquanto os números estão carregando, aparecem blocos cinza no lugar deles (para não mostrar um zero que ainda pode mudar).
>
> 📱 No celular, a lista de conversas fica guardada em um menu lateral. Nessa tela inicial aparece o botão **☰** no canto superior esquerdo (**Abrir lista de conversas**) para você voltar à lista.

### Botões do topo da lista

No topo da lista de atendimentos há alguns botões rápidos:

* **💬 Chat Interno** — abre a conversa interna da equipe (não é com o cliente, é entre seus colegas de trabalho). Um número vermelho indica mensagens internas não lidas.
* **📋 Criar Tarefa** — cria uma tarefa para você ou um colega. Um número vermelho indica tarefas atrasadas ou que vencem hoje.
* **❓ Suporte** — abre o suporte do sistema.
* **👥 Grupos do WhatsApp** _(ícone de pessoas com ➕; aparece só na aba **Grupos** e para **administradores e supervisores**, no computador)_ — abre a janela para **criar um grupo** ou **entrar em um grupo por convite**. Veja [Grupos no atendimento](tela-atendimento.md#grupos-no-atendimento).
* **📞 Telefone** _(aparece só se sua conta tiver telefone/SIP configurado pelo administrador)_ — abre um discador para fazer ligações.
* No celular aparecem ainda **↻ Atualizar conversas** e **↩ Retornar ao menu**.

> No desktop, a lista de conversas pode ser **recolhida** para dar mais espaço à conversa: passe o mouse na borda direita da lista e clique na setinha que aparece. Para mostrar de novo, clique na seta no canto esquerdo da tela. Você também pode **arrastar a borda** para alargar ou estreitar a lista.

### Abas da lista de atendimentos

Logo abaixo dos botões, a lista é dividida em três abas:

* **Individual** — conversas com um cliente por vez.
* **Grupos** — conversas de grupos (ex.: grupos de WhatsApp). _Esta aba só aparece quando o sistema está configurado para atender grupos._
* **Arquivados** — conversas que alguém arquivou para tirar da lista normal.

Dentro das abas **Individual** e **Grupos** há pílulas de status:

* **Abertos** — conversas em andamento com você ou com algum atendente.
* **Pendentes** — conversas aguardando alguém assumir (normalmente quem chega por robô ou transferência).
* **Fechados** — atendimentos já concluídos.
* **Chatbot** _(aparece só se a função "Chatbot em lane separada" estiver ativada no sistema)_ — conversas que estão sendo atendidas por robô (chatbot/IA). Enquanto ela existir, as pílulas **Pendentes** mostram apenas as conversas que NÃO estão com robô.

Cada pílula mostra um **número**: quantas conversas existem naquele status. Na pílula **Abertos**, esse número fica **vermelho** quando há mensagens não lidas.

> 💡 Abas/pílulas **vazias podem ficar escondidas** — depende da configuração "Ocultar abas vazias" feita pelo administrador. Se você não vê uma pílula, provavelmente é porque ela está vazia ou desativada.

> 💬 **Mensagens de grupo:** o administrador pode configurar o alinhamento por remetente — as mensagens do atendente logado à direita e as dos demais atendentes à esquerda. Veja [Alinhar mensagens por remetente em grupos](../gestao/configuracoes-do-atendimento.md#alinhar-mensagens-por-remetente-em-grupos).

***

## Status dos atendimentos

O Whazing usa estes status para as conversas (os nomes são exatamente os da tela):

| Status       | O que significa em linguagem simples                                                                                                                                        |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Aberto**   | A conversa está com um atendente responsável e ativa. É o único status em que se pode enviar mensagens ao cliente.                                                          |
| **Pendente** | A conversa chegou, mas **ninguém assumiu ainda** — ficou na fila aguardando. O atendente só pode **visualizar** as mensagens (a não ser que seja administrador/supervisor). |
| **Fechado**  | O atendimento terminou. A conversa fica guardada para consulta e pode ser reaberta.                                                                                         |

Abaixo, extras que também mudam o comportamento na lista:

* **Fixado** — o atendimento foi preso no topo da lista com um alfinete 📌, e pode ter **prioridade** (subir/descer entre os fixados).
* **Arquivado** — a conversa saiu da lista normal e foi para a aba **Arquivados** (não é o mesmo que fechar).
* **Sem resposta** — conversa **aberta** em que o cliente mandou mensagem depois da sua última resposta e você ainda não respondeu (a borda do item fica amarela).
* **Mensagens não lidas** — bolinha vermelha com o número de mensagens que você ainda não leu.
* **Com robô (chatbot/IA)** — ícone 🤖 no item indica que um chatbot, Typebot ou IA está atendendo no momento (enquanto o status for _Pendente_).
* **Janela de conversa** — em canais com janela de 24 horas (explicada adiante), um relógio sobre o avatar mostra se a janela está aberta 🟢, perto de expirar 🟡 ou expirada 🔴. Passe o mouse para ver quanto tempo falta.

**Como muda de status:** _Pendente → Aberto_ quando alguém assume o atendimento ("Iniciar Atendimento"); _Aberto → Fechado_ quando alguém clica em "Resolver/Finalizar"; _Fechado → Aberto_ quando alguém reabre (permissão necessária); e _Aberto → Pendente_ quando o atendimento é devolvido à fila ("Retornar Ticket para a Fila").

***

## A lista de atendimentos em detalhe

Cada item da lista mostra:

* **Avatar** do cliente (a foto do WhatsApp, Instagram etc.) — o relógio da janela de conversa aparece sobre ele; em WebChat, um pontinho verde/ cinza mostra se o cliente está online.
* **Nome do cliente** + ícone do canal (WhatsApp, Instagram, Telegram...). Em canal de e-mail, aparece também o nome da conta de e-mail.
* **Hora** da última mensagem ("há 5 minutos"). **Atendimento antigo?** Conversas que estão sem atualização há **mais de 7 dias** passam a mostrar a **data exata** (ex.: `12/05/2026`) no lugar do tempo relativo — facilita achar e navegar pelo histórico de atendimentos antigos.
* **Última mensagem** (resumo) + badge vermelho de **não lidas**.
* **Número do ticket** (#123) — o "protocolo" da conversa.
* **Fila** atual, com bolinha colorida (a cor é a cadastrada da fila). Sem fila aparece "SEM FILA".
* **Ícones menores**: 💼 carteira (nome no passar o mouse), 🏷️ etiquetas (cor e nome no passar o mouse), ✓ verde "Atendimento Resolvido" (fechados), 📢/🔗 origem do lead (anúncio Meta ou link rastreado), 🤖 robô atendendo.
* **Nome do atendente responsável** e o **nome do canal/conexão** conectada (ex.: o número de WhatsApp usado). O nome do canal pode estar escondido por configuração.

### Ações rápidas no item (aparecem ao passar o mouse)

<figure><img src="../../.gitbook/assets/itemticket.png" alt=""><figcaption></figcaption></figure>

* **Iniciar Atendimento** ➤ _(só em conversas Pendentes)_ — assume a conversa para você.
* **Finalizar Atendimento** ✓ _(só em conversas Abertas/Pendentes)_ — encerra o atendimento. Em grupos, o botão aparece para administrador e supervisor — ou para todos, se o administrador ativar "Permitir fechar e transferir tickets de grupos para todos os usuários".

* **Opções** ⋮ (três pontinhos) — abre o menu:
  * **Fixar no topo / Desafixar** — prende o atendimento no começo da lista, para não se perder entre tantas conversas.
  * **Prioridade** _(só aparece quando o item está fixado)_ — **Subir prioridade** e **Descer prioridade** reordenam os fixados entre si. O de cima da lista é o mais prioritário.
  * **Marcar como não lida** — devolve a bolinha vermelha de **mensagens não lidas** na conversa, para você lembrar de voltar nela depois. Só aparece em atendimento **Aberto** que já está lido. Se você marcar a conversa que está aberta, ela fecha na hora (para o contador não zerar de novo).
  * **Arquivar / Desarquivar** — guarda a conversa na aba Arquivados (ou traz de volta). Ao arquivar, o sistema pede confirmação. Não é possível arquivar um atendimento **fechado** que ainda não está arquivado — primeiro feche, depois arquive, ou arquive antes de fechar.

> 💡 **Fixar ≠ Prioridade ≠ Arquivar.** Fixar deixa sempre visível no topo; prioridade ordena entre os fixados; arquivar tira da lista normal. Nenhuma dessas ações muda o status do atendimento.

### Silenciar contato

Para parar de receber avisos de um contato ou grupo **sem perder nenhuma mensagem**:

1. No item da conversa, clique no menu **⋮** (três pontinhos).
2. Escolha **Silenciar notificações**.
3. Selecione por quanto tempo:

| Opção | O que faz |
| --- | --- |
| **Por 8 horas** | Silencia até o fim do dia de trabalho |
| **Por 1 semana** | Silencia por sete dias |
| **Sempre** | Silencia até você reativar manualmente |

Enquanto estiver silenciado, o item mostra um **sino cortado** ao lado do nome (passe o mouse para ver "Notificações silenciadas"). Para voltar a receber avisos, abra o menu **⋮** e escolha **Reativar notificações**.

**O que o silêncio corta:** som, notificação de desktop, push e o badge do sino. **O que continua igual:** a mensagem chega normalmente e continua contando como **não lida**.

> 💡 O silêncio fica **gravado no contato ou grupo**, não no ticket: vale também para atendimentos futuros da mesma conversa.

***

## Como encontrar um atendimento

### Pesquisa (barra acima da lista)

O campo de pesquisa tem **três modos**, e você alterna clicando no ícone dentro do próprio campo (do lado direito):

1. 🔍 **Pesquisar** _(padrão)_ — busca pelo **nome ou número do contato**.
2. 💬 **Pesquisa Mensagens** — busca por **palavras dentro das mensagens** das conversas.
3. \#️⃣ **Buscar Ticket ID...** — busca direto pelo **número do ticket** (protocolo).

A busca é automática: enquanto você digita, a lista já se atualiza. Para limpar, use o ✖ do campo.

### Filtros avançados (ícone de funil)

Clique no **funil** ao lado da busca para abrir os **Filtros Avançados**. Qualquer filtro ativo faz o funil ficar **destacado com uma bolinha laranja** — assim você sabe que a lista está filtrada.

<figure><img src="../../.gitbook/assets/filtrosavancado.png" alt=""><figcaption></figcaption></figure>

**Filtros disponíveis (modo normal):**

| Filtro                                                | Para que serve                                                                                                                                   |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Ordenar por data de criação**                       | Coloca as conversas em ordem pela data (as mais antigas primeiro). Os fixados continuam no topo.                                                 |
| **Com mensagens não lidas**                           | Mostra só as conversas que têm mensagens que você ainda não leu.                                                                                 |
| **Sem resposta**                                      | Mostra só as conversas abertas em que o **cliente** mandou mensagem e a equipe ainda **não respondeu** — ótimo para não deixar cliente no vácuo. |
| **Somente meus tickets**                              | Mostra só as conversas em que você é o responsável.                                                                                              |
| **Filas**                                             | Mostra apenas os atendimentos de determinada(s) fila(s). Como atendente, você escolhe entre **as filas em que você trabalha**.                   |
| **Etiquetas**                                         | Mostra apenas conversas do cliente que têm as etiquetas escolhidas (ex.: "VIP").                                                                 |
| **Usuários**                                          | Mostra apenas conversas responsáveis pelos atendentes escolhidos — inclui conversas em que eles participam como colaboradores.                   |
| **Pesquisa Mensagens** (campo extra)                  | Outro lugar para buscar palavra dentro das mensagens, sem sair do menu.                                                                          |
| **Status** (caixinhas Abertos / Pendentes / Fechados) | Escolhe quais status aparecer na lista. Por padrão já vêm marcados Abertos + Pendentes.                                                          |
| **Temperatura do lead** 🌡️                            | Filtra pela classificação que a **IA** deu ao interesse do cliente: **Muito quente, Quente, Morno, Frio, Muito frio** — ou **"Sem classificação"** para quem a IA ainda não avaliou. Dá para marcar mais de uma. |
| **Fonte do lead** 📢                                  | Filtra de onde o cliente veio: **Meta Ads**, **Link Rastreado**, **Direto** — ou **"Sem fonte"** para quem não tem origem registrada. Dá para marcar mais de uma. |

**Filtros do modo "Ver Todos" (admin/supervisor):** ao ligar **Visualizar Todos Tickets(Admin)**, o menu muda e passa a mostrar:

* **Usuários** (todos, com indicador Online/Offline),
* **Canais** (por qual conexão/número a conversa entrou),
* **Filas** (todas as filas do sistema, não só as suas).

Ou seja: o admin/supervisor consegue enxergar **todos os atendimentos da empresa** e recortar por quem atende, por qual número/canal entrou e por qual setor.

> **Como voltar ao normal:** desligue o "Visualizar Todos Tickets(Admin)" ou desmarque os filtros. Os filtros escolhidos ficam **guardados** — quando você voltar ao Atendimento (mesmo em outro dia ou no celular), a lista já abre como você deixou.

### 🌡️ Temperatura e fonte do lead

Dois filtros do funil mostram **quem é o cliente e de onde ele veio**:

* **Temperatura do lead** — é a classificação que a **IA (Recepção Inteligente)** dá ao interesse do cliente: **Muito quente** (quer comprar agora), **Quente**, **Morno**, **Frio** ou **Muito frio**. A opção **"Sem classificação"** traz quem a IA ainda não avaliou.
* **Fonte do lead** — é o **caminho que trouxe o cliente** até você: um **anúncio do Meta Ads**, um **Link Rastreado** (Tracking Links) ou **Direto** (chegou por conta própria, sem anúncio nem link). A opção **"Sem fonte"** traz quem não tem origem registrada.

Nos dois, você pode **marcar mais de uma opção** — a lista mostra os atendimentos que combinam com qualquer uma delas. Ao escolher, a lista já atualiza na hora; para limpar, é só remover as opções selecionadas (os "chips") do filtro.

**Onde esses dados aparecem também:**

* No **cabeçalho da conversa**, a temperatura aparece como etiqueta 🌡️ **"Temperatura do lead (IA)"** ao lado do nome do cliente;
* Na **lista de atendimentos** e dentro da conversa, a fonte aparece como ícone 📢 (anúncio) ou 🔗 (link rastreado) e no **card de origem do lead**.

> 💡 Os dois filtros funcionam também no modo **"Visualizar Todos Tickets (Admin)"** — útil para o gestor ver, por exemplo, só os leads **quentes** que vieram de **Meta Ads**.

### Carregar mais conversas

A lista carrega as conversas aos poucos. Role até o fim para carregar mais automaticamente, ou clique no botão **📄 Carregar Mais Tickets** ao lado das abas. _(Com "Visualizar Todos" ligado, use o botão — a rolagem automática fica desligada nesse modo.)_

### Itens arquivados

A aba **Arquivados** reúne as conversas que foram guardadas fora da lista normal. Ela usa **os mesmos recursos de busca da aba Individual**:

* os **três modos de pesquisa** no campo do topo — contato, mensagens e Ticket ID;
* os **filtros avançados** do funil (filas, etiquetas, usuários, status e demais filtros);
* o botão **Carregar mais**, no fim da lista, para trazer mais conversas arquivadas.

A aba também tem **seleção e ações em massa** (para administradores e supervisores), incluindo uma ação exclusiva: **Desarquivar**. Veja [Ações em massa](tela-atendimento.md#ações-em-massa-selecionar-vários-atendimentos).

> 💡 Arquivar **não é fechar**: o atendimento continua com o mesmo status, apenas sai da lista normal. Ao receber uma nova mensagem, o ticket arquivado volta automaticamente para a lista.

### Canais desconectados

Se um canal (número de WhatsApp, Instagram...) **desconectar**, um aviso aparece na parte de baixo da lista com o ícone do canal. Passe o mouse para ver o motivo. _(Aparece só se a configuração "Exibir conexões" estiver ativa.)_ Conversas novas desse canal param de chegar até a conexão voltar.

***

## Ações em massa (selecionar vários atendimentos)

Para administradores e supervisores, é possível aplicar uma mesma ação em **vários atendimentos de uma vez**, escolhendo **exatamente quais** participarão. Funciona nas abas **Individual**, **Grupos** e **Arquivados**.

### Como selecionar

1. No topo da lista de atendimentos, clique no botão de **checkbox múltiplo** — o tooltip mostra **"Selecionar atendimentos"**. Ele fica destacado enquanto o modo está ativo e aparece também na aba **Arquivados**.
2. **Aparecem os checkboxes** em cada card da lista. Clique nos cards que quiser — o card inteiro alterna a marcação (no modo seleção, clicar no card **não abre** a conversa, só marca/desmarca).
3. Uma **barra fixa no rodapé** da lista mostra **"{n} selecionado(s)"** e os atalhos:
   * **"Selecionar todos os carregados"** — marca de uma vez todos os atendimentos visíveis naquela aba;
   * **"Limpar seleção"** — desmarca tudo e sai do modo.
4. Para sair do modo, clique no **X** (Limpar seleção) ou no botão de seleção novamente.

### Ações disponíveis

Com um ou mais atendimentos selecionados, clique em **"Ações"** na barra do rodapé:

| Ação                      | O que faz                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------- |
| **Marcar como Aberto**    | Coloca os atendimentos selecionados em status **Aberto**                            |
| **Marcar como Pendente**  | Devolve para a fila (status **Pendente**)                                           |
| **Fechar atendimentos**   | Encerra todos os selecionados — **pede confirmação** com a quantidade               |
| **Transferir fila/setor** | Escolhe a fila de destino para todos                                                |
| **Atribuir atendente**    | Define um responsável para todos                                                    |
| **Desatribuir atendente** | Tira o responsável dos selecionados                                                 |
| **Adicionar etiqueta**    | Aplica uma etiqueta em todos                                                        |
| **Remover etiqueta**      | Tira uma etiqueta de todos                                                          |
| **Desarquivar**           | Devolve os atendimentos para a lista normal — **só aparece na aba Arquivados**       |
| **Excluir atendimentos**  | **Apaga** os selecionados — **pede confirmação** e a ação **não pode ser desfeita** |

Ao concluir, o sistema informa **"{n} atendimento(s) atualizado(s)."** — e, quando algum fica de fora por regra (ex.: já estava naquele status, ou desatribuir um atendimento aberto), avisa quantos foram **ignorados** e por quê.

> 💡 As confirmações só aparecem nas ações difíceis de desfazer. **Fechar** pergunta "Fechar {n} atendimento(s) selecionado(s)?"; **Excluir** pergunta "Excluir {n} atendimento(s) selecionado(s)? Esta ação não pode ser desfeita". As demais são aplicadas direto — vale conferir a seleção antes, pela contagem na barra.

<figure><img src="../../.gitbook/assets/acoesmassaatendomento2.png" alt=""><figcaption></figcaption></figure>

***

## Como abrir uma conversa

1. Localize o atendimento na lista (pela pesquisa, filtro ou rolando a lista).
2. **Clique no item** da lista. A conversa abre no centro da tela e o painel do cliente aparece à direita.
3. Pronto — agora você pode ler as mensagens e, se o atendimento estiver **Aberto**, responder.

**E se a conversa estiver Pendente (ninguém assumiu)?**

* Na lista, passe o mouse sobre o item e clique no botão **➤ Iniciar Atendimento**; ou
* Abra a conversa e clique no botão verde **"Iniciar o atendimento"** no rodapé.

O que acontece depois: a conversa fica **Aberta com você** como responsável, o campo de mensagem é liberado e você já pode responder.

**E se aparecer "Ticket já atribuído"?**

Se você tentou iniciar um atendimento que **outro atendente já assumiu**, o sistema mostra a janela **"Ticket já atribuído"** com quem é o responsável. Ali você pode:

* **Participar deste atendimento** _(se o administrador liberou a função de colaboradores)_ — você entra como ajudante, sem tirar o atendimento do responsável.
* **Enviar mensagem interna** — manda um recadinho pelo Chat Interno para o responsável (ex.: "pode assumir por mim?").
* **Fechar** e seguir com outra conversa.

Já a janela **"Ticket bloqueado"** aparece quando o atendimento está preso a uma **fila, chatbot ou regra** — com a opção **Assumir este atendimento** (quando o administrador permitir assumir tickets bloqueados).

***

## Conversando com o cliente

### Enviar mensagem

1. Clique no campo **"Digite uma mensagem ou / + palavra-chave (respostas rápidas)"** no rodapé.
2. Escreva a mensagem.
3. **Enter** envia. Para pular linha, use **Shift + Enter**.

O que você vê ao enviar: a mensagem aparece na conversa à direita, com os "vistos" (✓ enviada, ✓✓ recebida, ✓✓ azul lida) no cantinho — detalhados em [Ícones e etiquetas nas mensagens](tela-atendimento.md#ações-dentro-da-conversa-mensagens).

> ⚠️ Só é possível enviar mensagens em conversas com status **Aberto**. Em conversas Pendentes o campo mostra o botão "Iniciar o atendimento"; em Fechadas é preciso reabrir.

### Formatação de texto (negrito, itálico...)

Funciona como no WhatsApp. Selecione um trecho do texto e uma **barra de formatação flutua sobre ele**: **N**egrito, _Itálico_, ~~Tachado~~, `Código`, Citação, listas numeradas e com marcadores. Também existem atalhos: **Ctrl+B**, **Ctrl+I**, **Ctrl+X** (tachado), **Ctrl+E** (código), **Ctrl+Q** (citação).

> 📄 Detalhes e exemplos: [Formatação de Texto](formatacao-de-texto.md).

### Emojis e figurinhas

Clique no ícone de **carinha** 😀 à esquerda do campo. Ele abre um painel com **duas abas**, no mesmo estilo do WhatsApp Web: **Emojis** (ícone de carinha) e **Figurinhas** (ícone de figurinha). Passe o mouse sobre cada aba para ver o nome. Escolher um emoji insere no lugar onde o cursor está; escolher uma figurinha envia a figurinha na conversa.

> 💡 A aba **Figurinhas** só aparece em canais que aceitam figurinhas. Nos outros canais, o painel mostra só os emojis. Antes, figurinhas ficavam no menu **➕ (Mais opções)**; agora elas ficam junto dos emojis.

Na aba **Figurinhas** você encontra:

* **⭐ Salvas** — suas figurinhas guardadas: as que você enviou e as que você salvou de mensagens recebidas. Para remover uma, clique no **✕** dela. Se ainda não houver nenhuma, a tela explica como adicionar.
* **🎨 Packs** — categorias prontas de figurinhas de emoji (Smileys, Gestos, Pessoas, Animais, Comida, Esportes, Viagem, Objetos, Símbolos). Escolha uma categoria na fileira de ícones e clique na figurinha que quiser enviar.
* **+ Adicionar Figurinha** — botão no rodapé do painel. Escolha uma imagem do seu computador ou celular para enviar como figurinha.

**Salvar uma figurinha recebida:** em uma mensagem que é figurinha, abra o menu da mensagem (no computador, o menu **⋮**; no celular, o botão de abrir o menu do balão) e escolha **Salvar figurinha**. A mensagem “Figurinha salva nas suas figurinhas!” confirma. A figurinha vai para a aba **Salvas**.

> 💡 **Figurinhas animadas** continuam animadas quando você envia ou salva.
>
> 💾 As figurinhas salvas ficam **guardadas na sua conta no sistema**, e não no navegador. Por isso continuam disponíveis mesmo depois de você limpar o cache ou trocar de computador.

**Figurinha com áudio (som):** algumas figurinhas têm um som junto. Elas mostram um ícone de alto-falante; clique na imagem para **tocar ou pausar o áudio** e use o menu da mensagem para **baixar** o áudio quando disponível.

> ⚠️ **Envio de figurinha com áudio:** só a **Wuzapi** envia a figurinha com o som. Nos outros canais, ao escolher uma figurinha com áudio aparece a pergunta **“Este canal não envia figurinha com som. Deseja enviar apenas a imagem, sem áudio?”**. Clique em **Enviar sem áudio** para mandar só a imagem, ou cancele.

### Mensagens rápidas (respostas prontas)

São respostas que a equipe cadastrou antes para agilizar o dia a dia. O cadastro é feito por quem tem permissão na tela **Mensagens Rápidas** — veja [Mensagens Rápidas](mensagens-rapidas.md).

* **Atalho "/":** digite **/** no campo de mensagem e um painel abre listando as mensagens rápidas disponíveis (com prévia do texto, ícone do tipo, aviso de mídia e quantidade de arquivos). Continue digitando para filtrar (ex.: `/endereco`), use as **setas ↑↓** e **Enter** para escolher.
* **Etiquetas acima do campo:** quando o campo está vazio, aparecem as mensagens rápidas **favoritas** como etiquetas coloridas prontas para clicar (se o administrador não tiver ocultado essa barra).
* **Texto e arquivo:** ao escolher uma mensagem de texto, o conteúdo entra no campo para você revisar e enviar. Com **um arquivo**, ele também entra na prévia para você enviar junto. Com **dois ou mais arquivos** (até **10** por mensagem), abre uma **janela de prévia** com cada arquivo, a legenda de cada um e avisos do canal; confira e clique em **Enviar**. O texto da mensagem rápida vira a **legenda do primeiro arquivo**; áudios não recebem legenda em nenhum canal.
* **Formatos especiais:** quando a mensagem rápida foi cadastrada como **Localização**, **Botão com link**, **Pedir localização**, **Contato**, **Botões de resposta**, **Botões de copiar, ligar e link**, **Lista de opções** ou **PIX**, ela é **enviada direto** ao ser escolhida, sem passar pelo campo de texto (o conteúdo já está pronto).
* Se a mensagem rápida for vinculada a filas, ela só aparece em conversas dessas filas.

> ⚠️ **Compatibilidade:** os formatos especiais só podem ser criados quando a empresa tem pelo menos um **canal compatível**, e só aparecem no chat em conversas desse tipo de canal. Veja a tabela em [Mensagens Rápidas](mensagens-rapidas.md#em-quais-canais-cada-tipo-funciona). Se um formato não aparece, provavelmente o canal da conversa não o suporta.

> 💡 Em canais que não entregam arquivos (SMS), se a mensagem rápida tiver arquivos, o sistema avisa e coloca só o texto no campo. Se o canal não aceitar a legenda de algum arquivo, a prévia mostra o aviso antes do envio.

### Anexos (arquivos, imagens, documentos)

Pelo **botão ➕ (Mais opções)** ao lado do campo:

* **📎 Enviar arquivo** — escolha um ou vários arquivos (até 20; imagens, PDF, DOC, planilhas, vídeos, áudios, ZIP e mais). Alguns canais têm limites de tamanho/tipo — veja a seção [Diferenças por canal](tela-atendimento.md#diferenças-por-canal-whatsapp-instagram-telegram-etc).

Outras formas rápidas:

* **Arraste e solte** o arquivo sobre a área de mensagens;
* **Cole uma imagem** copiada (Ctrl+V) direto no campo.

Nos dois casos abre uma **prévia** para você confirmar o envio (dá para escrever um texto junto).

### Gravar e enviar áudio

* O botão **🎙️ Enviar áudio** fica à direita do campo (aparece quando o campo de texto está vazio).
* Clique para começar a gravar — o campo se transforma em painel de gravação com o tempo decorrido.
* Clique de novo para **parar**: você recebe uma **prévia** do áudio e escolhe:
  * **Enviar** — manda o áudio como mensagem;
  * **Transcrever** — a IA transforma o áudio em texto (se a transcrição estiver configurada no sistema); o texto abre em um editor para você conferir e **enviar como texto**, ou ainda **melhorar com IA** antes;
  * **Descartar** ou **Gravar novamente**.

### Menu ➕ (Mais opções) completo

<figure><img src="../../.gitbook/assets/opcao+.png" alt=""><figcaption></figcaption></figure>

| Opção                                            | O que faz                                                                                                     | Onde aparece                                      |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| **Marcar Usuários / Marcação Usuários Fantasma** | Marca participantes do grupo na mensagem (com notificação; a versão "fantasma" marca sem aparecer para todos) | Só em conversas de grupo                          |
| **📎 Enviar arquivo**                            | Abre o seletor de arquivos                                                                                    | Todos, menos SMS                                  |
| **💰 Enviar Chave PIX**                          | Envia chave PIX/pagamento formatado ao cliente                                                                | WhatsApp Plus, Wuzapi e API Oficial (WABA)        |
| **👤 Enviar Contato**                            | Envia o cartão de um contato cadastrado                                                                       | Canais de WhatsApp (não oficiais, WABA, MultiAPI) |
| **📞 Atendimento por chamada**                   | Cria uma **chamada de vídeo ou áudio** interna e manda o link para o cliente; a chamada abre na sua tela. O áudio é **gravado automaticamente** e pode ser transcrito — veja [Chamadas Internas](../chamadas-internas.md) | Todos                                             |
| **📝 Enviar template**                           | Envia mensagem modelo aprovada pela Meta (para conversas fora da janela de 24h)                               | Hub WhatsApp e WABA                               |
| **☎️ Solicitar permissão para chamada**          | Envia mensagem pedindo autorização para ligar (regra da API oficial). Só aparece quando a opção **Permitir pedir autorização para ligar** está ativada nas configurações do canal | Só WABA, com a opção ativada                          |
| **🗒️ Adicionar anotação no ticket**             | Cria uma anotação interna (o cliente não vê)                                                                  | Todos                                             |

> 📄 A Chave PIX tem guia próprio: [Chave PIX](chave-pix.md).

### Assinatura

O botão de **assinatura ✍️** (dentro do campo, à direita) liga/desliga se o sistema inclui automaticamente **seu nome** no início das mensagens (ex.: `*João*:\n Bom dia!`). Fica **guardado** — na próxima conversa a assinatura já está como você deixou. _(Pode ser desativada para os atendentes pelo administrador; aí só o admin a controla.)_

### Rascunho automático

Se você estava digitando e trocou de conversa sem enviar, **não se preocupe**: o que você escreveu fica salvo como rascunho daquela conversa por até 7 dias. Ao voltar para ela, o texto (e as marcações de grupo) volta ao campo.

### Contador de SMS

Em conversas do canal **SMS**, ao digitar aparece um aviso com a quantidade de caracteres e quantos **créditos SMS** a mensagem vai gastar (SMS longo é dividido em partes). Serve para você dimensionar a mensagem antes de enviar.

### Janela de 24 horas (WhatsApp oficial)

Nos canais com API oficial (WABA, Hub WhatsApp etc.) existe a **janela de atendimento de 24 horas**: você só pode mandar mensagem livre até 24h depois da última mensagem do cliente. Depois disso:

* Ao tentar enviar, o sistema **avisa que a janela expirou** e oferece **abrir o envio de template** (mensagem modelo aprovada) — veja [Templates](../../canais-disponiveis/api-oficial/como-enviar-template.md);
* Na lista de conversas, o relógio sobre o avatar mostra a situação da janela: aberta 🟢 / quase expirando 🟡 / expirada 🔴 (passe o mouse para ver o tempo).

Esse aviso vale para mensagens de texto, áudio e chamadas — não para os templates.

### Chat externo (link de conversa na web)

Em canais **Hub WhatsApp e WABA** existe o botão **"Enviar link do chat externo"** (ícone de janelinha). Ele manda ao cliente um **link para conversar por uma página web parecida com o WhatsApp** — útil quando a janela de 24h fecha e você não quer gastar template. Enquanto o chat externo está ativo, um **aviso verde** aparece acima do campo ("Chat externo ativo — suas mensagens vão pelo chat, não pelo WhatsApp"), mostrando se o cliente está online, com o botão **"Voltar para WhatsApp"** para encerrar o modo.

### IA (Copiloto)

O botão **✨ Assistente IA** (à direita do campo) abre o menu do Copiloto. Se a IA não estiver configurada no sistema, os itens abrem a tela de configuração:

* **Melhorar Texto** — reescreve o texto que você digitou, mostrando **original e sugestão lado a lado** para você comparar, editar e escolher.
* **Perguntar ao Copiloto IA** — faça perguntas para a IA sobre a conversa.
* **Resumir Conversa com IA** — gera um resumo do atendimento (bom para pegar o contexto rapidamente).
* **Sugerir Resposta com IA** — a IA lê a conversa e preenche uma sugestão de resposta no campo, que você revisa antes de enviar.

> 🔋 **E o limite de IA?** Esses recursos podem usar a **IA compartilhada do sistema**, que tem um **limite mensal**. Se o limite da empresa acabar, o sistema informa o que fazer: quem é **administrador/supervisor** recebe na hora a opção de **adquirir mais acesso** (adicional), e quem é **atendente** vê a orientação para **solicitar a um administrador ou supervisor**. Detalhes em [Limite de uso da IA](assistente-ia-menu-copiloto/limite-de-uso-da-ia.md).

> 📄 Guia completo: [Assistente IA — Menu Copiloto](assistente-ia-menu-copiloto/).

### Conversas de e-mail

Quando o atendimento é do canal **E-mail**, o rodapé muda: aparece um **editor de e-mail completo** (Para, CC, CCO, Assunto, texto rico com formatação, **anexos**), com os modos **Responder / Responder a todos / Encaminhar**, botão para **salvar rascunho** no servidor (reabre sozinho depois) e opção de **maximizar** o editor. Funciona como um e-mail dentro do atendimento: a mensagem e a resposta ficam no histórico da conversa.

***

## Ações dentro da conversa (mensagens)

Cada mensagem tem ações próprias.

* **No computador:** ao **passar o mouse** sobre a mensagem (ou ao deixá-la em foco), aparece uma **barra de ações** ao lado do balão com três botões: **reagir** (carinha 😀), **responder** (seta ↩) e **mais opções** (**⋮**, três pontinhos). Os mesmos itens também aparecem no botão **⌄** da mensagem.
* **No celular (telas sem mouse):** aparece **um botão só** no canto do balão (**⌄**). Ele abre um menu único com as **reações rápidas no topo** e, abaixo, todas as ações. Assim o menu não sai da tela.

### Responder citando (responder uma mensagem específica)

No computador, clique no ícone **↩ (Responder)** da barra ao lado da mensagem. No celular, abra o menu **⌄** → **Responder**. A mensagem citada aparece acima do campo de texto; a sua resposta vai "grudada" nela, como no WhatsApp. Para cancelar, clique no **✖** da citação. _(Disponível nos canais WhatsApp, Telegram e variações; some quando o atendimento não está Aberto.)_

### Reagir com emoji

No computador, clique no ícone de **reagir** (carinha 😀) ao lado da mensagem. No celular, as reações ficam no **topo do menu ⌄**. Aparecem **reações rápidas** (👍 ❤️ 😂 😮 😢...) e um **➕** para escolher qualquer emoji. A reação aparece na mensagem para todos, como no WhatsApp. Os emojis que você mais usa ficam no topo automaticamente. _(Canais WhatsApp, Telegram e variações; só em conversas Abertas.)_

### Menu da mensagem — todas as opções

<figure><img src="../../.gitbook/assets/opcoesmensagens.png" alt=""><figcaption></figcaption></figure>

Abra o menu pelo botão **⋮** (computador) ou **⌄** (celular):

* **Fixar / Desafixar** — prende **uma** mensagem no topo da conversa. Aparece uma **faixa fixa** acima das mensagens com um resumo ("Mensagem fixada"); clique nela para ir direto à mensagem, ou no alfinete com tracejado para desafixar. Fixar outra mensagem substitui a anterior. _(Só em conversas Abertas.)_
* **Encaminhar** — envia a mensagem para **contatos** (clientes) ou para a **equipe**:
  * _Contatos:_ busque e selecione (até **5** contatos por envio), escolha o **canal** e a **fila** de saída; o sistema valida se o contato tem WhatsApp válido e avisa sobre conversas já em andamento.
  * _Equipe:_ encaminha como **mensagem interna** para colegas (usuários) ou **equipes** inteiras, pelo Chat Interno.
* **Marcar (encaminhar várias)** — modo de seleção: vá clicando nas mensagens que quer levar (até **10**), uma barra aparece no rodapé com o total e os botões **Cancelar** e **Enviar** para escolher o destino.
* **Salvar nos arquivos do contato** — guarda o arquivo da mensagem (imagem, PDF...) na **pasta de arquivos daquele cliente** (menu 📁 do painel do cliente).
* **Download** _(áudios)_ — baixa o arquivo de áudio.
* **Editar Mensagem** — corrige uma mensagem **que você enviou** (só canais WhatsApp não oficial, Wuzapi e Telegram, e só se ela já foi entregue). Aparece "editada" na mensagem.
* **Deletar** — abre a janela "Apagar mensagem" com duas escolhas:
  * **Apagar para todos** — some para o cliente também (vira "Mensagem apagada em...").
  * **Apagar para mim** — apaga **permanentemente** só do seu sistema (com aviso de ação irreversível; admin/supervisor podem apagar mensagens de qualquer um).
* **Abrir Ticket Privado** _(só em grupos)_ — abre um atendimento **individual** com a pessoa que mandou aquela mensagem no grupo.
* **Salvar figurinha** _(só em mensagem de figurinha)_ — guarda a figurinha recebida na sua coleção. Veja [Emojis e figurinhas](tela-atendimento.md#emojis-e-figurinhas).
* **Ver JSON da mensagem** _(avançado, só para administradores)_ — mostra os dados técnicos enviados pelo provedor; útil para diagnóstico com o suporte.

> 💡 **Os detalhes de erro saíram deste menu.** O antigo item “Ver JSON/ACK” foi substituído: agora o erro aparece resumido **dentro do próprio balão da mensagem**, com o botão **Ver detalhes**. Veja [Quando uma mensagem falha](tela-atendimento.md#quando-uma-mensagem-falha).

### Ícones e etiquetas nas mensagens

* **Mensagens não lidas:** ao abrir um atendimento com mensagens novas, uma linha **“Mensagens não lidas”** aparece no meio do histórico, antes da primeira que você ainda não viu — e a conversa rola direto para esse ponto. Nova mensagem do cliente chegando com a conversa aberta ganha o marcador também. A linha só existe se o administrador não tiver desligado o **Marcador de mensagens não lidas** (veja [Configurações que mudam o que aparece na tela](tela-atendimento.md#configurações-que-mudam-o-que-aparece-na-tela)).
* **Vistos (suas mensagens):** 🕐 enviando · ✓ enviada · ✓✓ recebida · ✓✓ azul lida · **✖ vermelho** erro no envio · 🌐 fora do WhatsApp.

### Quando uma mensagem falha

Quando uma mensagem sua não foi enviada, ela fica marcada com um **✖ vermelho** (o “X” de erro), para você localizar facilmente a mensagem que falhou no meio da conversa. No próprio balão dela aparece:

1. um **ícone de alerta** com um **resumo curto** do problema. Exemplos: “Fora do prazo para enviar”, “O número não está no WhatsApp”, “Problema com o arquivo enviado”, “Limite de envios atingido”, “Só administradores podem falar”, “Conexão indisponível no momento”.
2. o botão **Ver detalhes** — abre a janela **“Por que a mensagem não foi enviada”**, com:
   * uma **explicação** do que aconteceu;
   * uma **orientação** do que fazer (ex.: trocar o arquivo, esperar alguns minutos, pedir a um administrador do grupo para liberar o envio, conferir a conexão);
   * os **detalhes técnicos** (JSON), com botão **Copiar**, para enviar ao suporte. O JSON completo da mensagem também fica no menu **⋮ → Ver JSON da mensagem** (administradores).
3. o botão **Tentar novamente** — reenvia a mesma mensagem. Ele **não aparece** quando o canal bloqueia o reenvio (por exemplo, quando o número não está no WhatsApp ou o cliente pediu para não receber). Em alguns erros temporários ou sem causa identificada, o sistema **pede confirmação** antes de reenviar, avisando que a mensagem pode falhar de novo.

> 💡 Esse resumo de erro vale para **todos os canais** (oficial e não oficial). As causas de rejeição da **API oficial** ficam em [Limitações e Erros](../../canais-disponiveis/api-oficial/limitacoes-e-erros/README.md).
* **Dispositivo (mensagens do cliente):** ícone discreto de Apple/Android/Web/Desktop mostrando de onde o cliente escreve.
* **Mensagem encaminhada** — etiqueta **"Mensagem encaminhada"** com o ícone de compartilhar. Ela aparece nas mensagens que chegam marcadas como encaminhadas, inclusive as recebidas pela **API oficial do WhatsApp**.
* **Resposta de status (Stories)** — cartão com a miniatura do status que o cliente está respondendo e botão **Visualizar**.
* **Origem de anúncio** — etiqueta mostrando que o cliente veio de um anúncio (Meta Ads).
* **Comentário do Instagram/Facebook/TikTok** — card com a plataforma, o autor e o texto do comentário, com o botão **Responder comentário** que responde o comentário na própria rede social.
* **Mídia:** imagens e stickers abrem em tela cheia ao clicar; vídeos tocam ali mesmo; **PDF** aparece em miniatura; todos com botão **Baixar** com o nome do arquivo. Várias mídias em sequência viram um **card de download ZIP** ("Baixar X arquivos") para baixar tudo de uma vez — a menos que o administrador tenha desligado o **Pacote de Arquivos no Chat** (veja [Configurações que mudam o que aparece na tela](tela-atendimento.md#configurações-que-mudam-o-que-aparece-na-tela)).
* **Localização** — mostra o mapa e abre no Google Maps ao clicar.
* **Enquete/botões/listas/templates** — aparecem formatados; botões e listas permitem clicar para responder (o sistema envia o texto da opção escolhida); enquetes recebidas mostram aviso de indisponibilidade de resposta.
* **Anotações internas** (mediaType nota) aparecem destacadas na conversa — só a equipe vê.
* **Mensagens agendadas** mostram um calendário com o horário programado.

### Buscar dentro da conversa

No menu **⋮ Mais ações** do cabeçalho (explicado adiante) → **Pesquisar...**. Digite pelo menos **3 letras** e o sistema lista as mensagens encontradas; use as **setas ↑ ↓** para navegar entre os resultados — a conversa rola e **destaca** a mensagem encontrada por alguns segundos.

> Em conversas de **e-mail** a busca tem sua própria janela, adaptada ao histórico de e-mails.

***

## Ações do atendimento (cabeçalho da conversa)

O cabeçalho (topo da conversa) mostra **foto, nome do cliente**, para quem o atendimento está **"Atribuido à:"**, o **número do Ticket**, e possíveis etiquetas extras (🌡️ temperatura do lead classificada por IA, 📢 origem em anúncio, presença do cliente em WebChat, avatares dos colaboradores). Clicar no **nome/avatar** abre o painel do cliente.

À direita ficam os botões de ação:

<figure><img src="../../.gitbook/assets/cabecalho.png" alt=""><figcaption></figcaption></figure>

> 📱 **No celular** os botões ficam dentro de um menu **"Ações"** que abre para baixo — são os mesmos recursos.

### Finalizar (Resolver) ✓

* **O que faz:** encerra o atendimento (status **Fechado**).
* **Quando usar:** quando o atendimento foi concluído e não há mais nada a resolver.
* **Como fazer:** clique no **✓ Resolver** no cabeçalho (ou no botão **Finalizar Atendimento** no item da lista).
* **O que acontece depois:** se a equipe tiver configurado, o sistema pede, em sequência: escolher uma **mensagem de despedida** para enviar ao cliente (ou enviar nenhuma) e escolher um **motivo de encerramento** (ex.: "Resolvido", "Sem resposta"). Se não houver motivos cadastrados, encerra direto. Em seguida a conversa sai da lista de abertos, o cliente pode receber uma **avaliação** (se ativada) e a conversa fica consultável na pílula **Fechados**.

> Em conversas de **grupo**, só administrador e supervisor veem o botão Resolver/Transferir/Retornar.

### Retornar Ticket para a Fila ↩

* **O que faz:** devolve o atendimento para **Pendente**, liberando-o para outro atendente assumir.
* **Quando usar:** quando você não vai conseguir atender (fim do expediente, não é o seu assunto...) e não quer transferir para uma pessoa específica.
* **Como fazer:** botão **↩ Retornar** no cabeçalho → confirme "Retornar à fila?".
* **O que acontece depois:** o atendimento volta para a pílula **Pendentes**, você deixa de ser o responsável e a conversa sai da sua tela.

### Reabrir Ticket ↻

* **O que faz:** volta um atendimento **Fechado** para **Aberto**.
* **Quando usar:** quando o cliente voltou a falar de um assunto já encerrado (assim não se perde o histórico).
* **Como fazer:** com a conversa fechada aberta na tela, use o menu **⋮ Mais ações → Reabrir Ticket** (no celular o botão ↻ aparece direto no cabeçalho).
* **O que acontece depois:** a conversa volta a ser **Aberta** e você pode responder normalmente. _Observação:_ o sistema pode **recusar reabrir tickets muito antigos** (aviso "Não é possível reabrir um ticket mais antigo") e criar uma conversa nova em vez disso — a permissão "Reabrir Ticket" precisa estar liberada para o seu perfil.

### Transferir ⇢

* **O que faz:** manda o atendimento para **outra fila** e/ou **outro atendente**.
* **Quando usar:** quando o assunto pertence a outro setor (Financeiro, Suporte...) ou quando você vai passar o atendimento para um colega.
* **Como fazer:** botão **⇢ Transferir** no cabeçalho → na janela **"Selecione o destino:"** escolha a **Fila** (obrigatória) e, se quiser, o **Usuário** (mostrando Online/Offline/Indisponível; ao escolher uma fila, a lista de usuários passa a mostrar só quem faz parte dela) → **Salvar**.
* **O que acontece depois:**
  * Com **fila + usuário** → o atendimento vai direto para o atendente escolhido (**Aberto**).
  * Com **só a fila** → o atendimento volta como **Pendente** naquela fila, aguardando alguém assumir.
  * Você deixa de ser o responsável e a conversa sai da sua lista.

### Transferir ChatBot 🤖

* **O que faz:** entrega a conversa para um **chatbot** da automação continuar.
* **Quando usar:** quando a conversa deve voltar para o robô (ex.: atendimento simples).
* **Como fazer:** menu **⋮ Mais ações → Transferir ChatBot** → procure e selecione o bot → **Salvar**. _(Não aparece para grupos, e-mail ou quando a conversa tem resposta bloqueada.)_
* **O que acontece depois:** a conversa sai da sua tela e passa a ser conduzida pelo chatbot escolhido.

### Colaboradores 👥

* **O que faz:** permite que **outros atendentes participem** da conversa com você, ao mesmo tempo.
* **Quando usar:** quando um colega precisa ajudar no mesmo atendimento (um suporte técnico junto com o vendedor, por exemplo).
* **Como fazer:** botão **👥 Colaboradores** no cabeçalho → **Adicionar colaborador** (escolha quem) → escreva uma mensagem interna opcional → **Adicionar e enviar** (ou só **Adicionar apenas**). Quem pode gerenciar: o **dono do atendimento** e administradores/supervisores.
* **O que acontece depois:** o colega recebe um convite pelo **Chat Interno**; ao aceitar, passa a ver e responder a conversa. Os avatares dos colaboradores aparecem no cabeçalho; para remover, volte no 👥 e clique no ✖ do nome. _(Função habilitada pelo administrador — e só em conversas individuais Abertas.)_

### Agendamento de mensagem 🕐

* **O que faz:** agenda uma mensagem para ser enviada **automaticamente** numa data/hora futura.
* **Quando usar:** lembretes, confirmações, cobranças — qualquer mensagem que deva sair mais tarde.
* **Como fazer:** menu **⋮ Mais ações → Agendamento de mensagem** → escreva a mensagem, escolha data/hora e confirme. _(Canais de WhatsApp: oficial e não oficiais.)_
* **O que acontece depois:** a mensagem agendada aparece na aba **Atividade** do painel do cliente (em "Mensagens Agendadas"), com a data e um botão de **🗑️ excluir** caso você mude de ideia. Ao chegar na hora, o sistema envia sozinho.
* No painel do cliente também aparece a **Agenda** (agendamentos da funcionalidade Agenda da empresa — ex.: horários de serviços). Veja [Agendamento pela tela de Atendimento](../agenda/agendamento-pelo-atendimento.md).

### Chamadas 📞

No menu **⋮ Mais ações** do cabeçalho podem aparecer até três formas de ligar (todas só em conversas Abertas, individuais e com número do cliente):

* **Iniciar Chamada** — discador interno (SIP) do sistema; aparece se seu usuário tiver telefonia SIP configurada.
* **Iniciar Chamada pelo Whatsapp (Wavoip)** — liga usando o próprio WhatsApp conectado via Wavoip; aparece se o canal do atendimento tiver Wavoip ativo.
* **Chamada WaCalls** — chamada pelo serviço WaCalls; aparece se o canal tiver WaCalls ativo.

> 📞 Além dessas, existe a **chamada com o cliente** no menu ➕ do campo de mensagem (link no chat, cliente entra pelo navegador). O áudio dessas chamadas é **gravado automaticamente** e pode ser transcrito no **Relatório de Chamadas** — veja [Chamadas Internas](../chamadas-internas.md).

### Lançar Pedido 🧾

* Em sistemas integrados ao cardápio/pedidos (Menu Integrado), aparece o botão **Lançar Pedido**, que abre o painel do parceiro já com os dados do cliente para registrar um pedido. _(Só quando essa integração está ativada; desligado em conversas Pendentes/Fechadas.)_

### Pesquisar... 🔍

Abre a **busca dentro da conversa** (explicada acima). Também fica no menu ⋮.

***

## Informações do cliente (painel do cliente)

À direita da conversa fica o **painel do cliente** — um resumo de tudo que o sistema sabe sobre aquele contato. Ele abre automaticamente quando você entra numa conversa; para fechar/mostrar, clique no **nome do cliente no cabeçalho**.

<figure><img src="../../.gitbook/assets/lateralatendimento.png" alt=""><figcaption></figcaption></figure>

### Cabeçalho do painel

Mostra **foto, nome e telefone** (o telefone pode estar oculto por configuração — e clicável para ligar quando visível), e os botões:

* **✏️ Editar** — abre o cadastro do contato para alterar nome, e-mail etc.
* **📁 Arquivos** — todos os arquivos salvos do cliente.
* **🖼️ Central de mídias** — galeria com todas as imagens/vídeos/áudios já trocados.
* **⋮ Mais ações** — abre o menu com:
  * **Desativar bot deste atendimento** _(aparece só quando um robô está atendendo)_ — tira a conversa do chatbot/IA e deixa ela Pendente para humanos.
  * **Sincronizar Mensagens** _(só canais WhatsApp Plus/Wuzapi, com conversa aberta)_ — importa de novo as últimas mensagens que não chegaram; você escolhe a quantidade (até 100).
  * **Imprimir / PDF** — abre a conversa completa em uma janela própria, com os botões **Imprimir** e **Baixar PDF** (veja [Impressão e PDF da conversa](tela-atendimento.md#impressão-e-pdf-da-conversa)).
  * **Logs** — linha do tempo do ticket: quem assumiu, transferiu, adicionou colaborador etc. (com data e hora). Também registram **menções em anotações**: quando alguém cria uma anotação marcando um usuário ou equipe, aparece "Mencionou {nome} na anotação" — veja [Anotação Tickets](../gestao/anotacao-tickets.md).
  * **Ações automáticas da IA** — abre uma janela com a linha do tempo do que a IA fez neste atendimento (classificação, etiquetas, catálogo, falhas...) e um filtro por tipo de ação. Veja [Histórico de ações da IA](../../modulo-saas/ia-integrada/classificacao-automatica-jev.md#histórico-de-ações-da-ia).
  * **Deletar Ticket** _(só admin/supervisor)_ — **exclui permanentemente** o atendimento, com confirmação. Cuidado: não tem volta.

### Impressão e PDF da conversa

Para guardar ou enviar o histórico do atendimento:

1. No **painel do cliente**, abra o menu **⋮ Mais ações**.
2. Escolha **Imprimir / PDF** (ícone de impressora).
3. A janela **"Ticket {número}"** abre com a conversa completa.
4. No rodapé, escolha:
   * **Imprimir** — abre a janela de impressão do navegador;
   * **Baixar PDF** — gera o arquivo **`atendimento_{número}_mensagens.pdf`**.

O documento sai com um **cabeçalho** identificando o ticket e o contato, e o sistema **carrega todo o histórico** antes de gerar o arquivo — enquanto isso, aparece o aviso **"Gerando documento..."** com o progresso.

**O que esperar do arquivo:**

* todas as mensagens do atendimento, em ordem;
* anexos (áudio, vídeo, imagem, documento) **não são incluídos**: no lugar deles aparece uma observação;
* em atendimentos de **e-mail**, as mensagens são abertas por completo para sair no documento;
* se não for possível carregar todas as mensagens, o sistema avisa que é preciso tentar novamente antes de exportar.

> 💡 Em conversas de **e-mail**, cada mensagem também tem um botão de **imprimir** no próprio cabeçalho, para imprimir apenas aquela mensagem.

### Aba Perfil

* **Etiquetas** 🏷️ — rótulos do cliente (ex.: "VIP", "Cliente novo"). Adicione/remova no próprio campo; salvam na hora e aparecem na lista de conversas. Se não houver etiquetas, aparece o aviso de que elas são cadastradas pelo administrador.
* **Follow-up (túnel)** — seleciona em qual fluxo de follow-up o cliente está (acompanhamento automático pós-atendimento).
* **Carteira** 💼 _(só em conversas individuais)_ — define o **responsável pela carteira** deste cliente: quando o cliente falar de novo, o atendimento vai direto para essa pessoa.
* **Card de origem do lead** — quando o cliente veio de **link rastreado** (Tracking Links) ou de **anúncio Meta**, aparece um card com nome da campanha, origem, primeiro clique, cliques e botão de estatísticas _(estatísticas só para admin/supervisor)_.
* **Dados do cadastro** — usuário (@ do Instagram, por exemplo), país, **e-mail** (clicável; em sistemas com canal e-mail, clicar nele já prepara um novo atendimento de e-mail com o cliente).
* **Informações extras** — campos adicionais cadastrados no cliente; **clique no valor para copiar**.

### Aba KANBAN (CRM)

* **KANBAN** — mostra/em qual **coluna de quadro Kanban** o cliente está (funil de vendas etc.); altere direto aqui e a mudança aparece no Kanban do sistema.
* **Preço** — se o contato tiver valor cadastrado no Kanban, aparece formatado (R$).
* **Painel Kanban Pro** — se o sistema usa Kanban Pro, aparecem os cards do cliente nesse quadro.

> 📄 Veja [Kanban](../kanban.md) e [Kanban Pro](../kanban-pro/).

### Aba Atividade

* **Anotações** 🗒️ — notas internas sobre o cliente (o cliente **não vê**). Botão **Adicionar anotação no ticket**: escreva a nota e, se quiser, marque **usuários/equipes** para serem notificados no Chat Interno. Cada nota mostra autor e data; **ver mais** abre o texto completo; **excluir** (admin/supervisor).
* **Mensagens Agendadas** 🕐 _(canais de WhatsApp)_ — as mensagens agendadas deste cliente, com data e botão de excluir.

### Aba Agenda

Mostra os **agendamentos da Agenda** (serviços, profissionais) ligados a este cliente, separados em **Próximos** e **Anteriores**, com o status (agendado, confirmado, concluído, cancelado). Quem tem permissão cria um agendamento pelo botão **Agendar** — pré-preenchido com este cliente. _(A aba aparece para administradores, supervisores e usuários com acesso a algum calendário.)_

***

## Grupos no atendimento

O Whazing pode receber conversas de **grupos do WhatsApp** e, nos canais compatíveis, também **gerenciar** esses grupos. Antes, confirme que os grupos estão liberados na sua empresa — veja [Liberar Grupos WhatsApp](../whatsapp/liberar_grupos_whatsapp.md).

> ⚠️ **Importante:** a **API oficial do WhatsApp não tem suporte a grupos**. Criar grupos, administrar grupos, marcar membros com **@**, bloquear grupos só de administradores e apagar mensagens de outros participantes funcionam apenas nos canais não oficiais **API Plus** e **WuzAPI**. A API oficial continua sem esses recursos.

### Criar um grupo ou entrar por convite

O ponto de partida fica no topo da lista de atendimentos, na aba **Grupos**: o botão **👥 Grupos do WhatsApp** (só aparece para **administradores e supervisores**, no computador). Ele abre a janela **Grupos do WhatsApp**.

**Para criar um grupo:**

1. Escolha o **Canal** (número conectado) que vai criar o grupo. Só aparecem canais conectados que oferecem administração de grupos.
2. Na aba **Criar grupo**, digite o **Nome do grupo**.
3. Em **Participantes**, escolha contatos da agenda ou digite um número com DDI e DDD. É opcional: sem participantes, o grupo nasce só com o número conectado.
4. Clique em **Criar grupo**. Se o provedor informar alguém que não entrou, o sistema mostra “Não entraram: ...”.
5. Depois de criado, o sistema oferece **abrir um atendimento deste grupo agora**: escolha a **Fila do atendimento** e clique em **Abrir atendimento** (se o grupo já tiver atendimento, o existente é aberto).

**Para entrar em um grupo por convite:**

1. Escolha o **Canal**.
2. Abra a aba **Entrar por convite** e cole o **Link ou código do convite** (ex.: `https://chat.whatsapp.com/...` ou só o código).
3. Clique em **Consultar**. O sistema mostra nome, quantidade de participantes, data de criação, descrição e avisos como **“Só administradores publicam”** ou **“Entrada precisa de aprovação”**.
4. Confira os dados e clique em **Entrar no grupo**. O sistema pede confirmação e nunca entra sem você clicar.
5. Depois de entrar, você também pode escolher a fila e abrir o atendimento do grupo.

> 💡 Quando alguém manda um **convite de grupo** em uma mensagem, aparece o botão **Ver convite de grupo** no balão. Ele leva à mesma consulta do convite — o sistema mostra os dados e só entra no grupo depois da sua confirmação.

> ⚠️ Se nenhum canal conectado oferecer administração de grupos, a janela avisa: **“Nenhum canal conectado oferece administração de grupos. Só os canais API Plus e WuzAPI suportam estas ações.”**

### Administrar um grupo

Em uma conversa de **grupo**, o menu **⋮ Mais ações** do cabeçalho (no celular, o menu **Ações**) mostra **Administrar grupo** para **administradores e supervisores**, quando o canal oferece esses recursos (Plus e WuzAPI). A janela **Administração do grupo** tem três abas:

* **Informações** — mudar **nome**, **descrição** e **imagem** do grupo (a imagem vira JPEG, no máximo 640x640); ligar/desligar **Somente administradores enviam mensagens** (grupo de anúncios: os demais só leem), **Somente administradores editam as informações**, **Somente administradores adicionam participantes** e **Aprovar novos participantes** (quem entra pelo link fica aguardando um administrador); ver, **copiar** e **redefinir** o **link de convite**; e **Sair do grupo** (o número conectado deixa de receber as mensagens do grupo).
* **Participantes** — ver a lista, **adicionar participante** pelo número (com DDI e DDD), **promover a administrador**, **retirar administrador** e **remover do grupo**.
* **Solicitações** — pedidos de entrada aguardando aprovação, com **Aprovar** ou **Rejeitar**.

Cada alteração pede confirmação antes de aplicar. Se o número conectado **não for administrador** do grupo, a tela avisa que as alterações não podem ser aplicadas. Algumas ações dependem do que o provedor do canal oferece: a tela só mostra as que existem para aquele canal.

### Marcar membros com @

Em conversas de **grupo** de canais não oficiais compatíveis (**API Plus** e **WuzAPI**):

1. No campo de mensagem, digite **@**. Abre um painel **“Mencionar participante”** com a lista de membros do grupo.
2. Continue digitando para filtrar (ex.: `@Maria`); use as **setas ↑↓** e **Enter** para escolher, ou clique no nome. Para fechar sem marcar, clique no **✖**, pressione **Esc** ou continue escrevendo.
3. O nome escolhido entra no texto como **@Nome**, e o participante é marcado ao enviar a mensagem. A opção **@todos** marca todos os participantes do grupo.

> 💡 O menu **➕ (Mais opções)** também tem **Marcar Usuários** e **Marcação Usuários Fantasma** (marca os participantes sem mostrar o @ no texto para todos).
>
> ⚠️ A marcação com @ **não funciona** na API oficial, no WhatsApp via Hub nem no Telegram. Nesses canais, esses itens não aparecem.

### Grupo que só aceita mensagens de administradores

Nos canais **Plus** e **WuzAPI**, o sistema confere antes se o grupo é do tipo **“Somente administradores enviam mensagens”** e se o número conectado é administrador. Se o grupo só aceita administradores e o número conectado não é um deles:

* aparece um **aviso amarelo** acima do campo: **“Este grupo aceita mensagem apenas de administradores, e este número não é administrador. O envio está bloqueado.”**;
* o botão de enviar fica desativado e, se você tentar enviar, o sistema mostra **“Não é possível enviar: o grupo aceita mensagem apenas de administradores.”**

### Apagar mensagem de outro participante do grupo

Em um atendimento de **grupo** que esteja **Aberto**, com canal **Plus ou WuzAPI**, conexão ativa e o **número conectado como administrador** do grupo, o menu da mensagem de outro participante permite **apagar para todos no grupo**. A opção pede confirmação e avisa que a ação não pode ser desfeita. Sem essas condições, a opção não aparece.

> 📄 Veja também [Liberar Grupos WhatsApp](../whatsapp/liberar_grupos_whatsapp.md).
>
> 🤖 Para **automatizar** os grupos (boas-vindas, aprovação de entrada, termos, moderação, comandos, estatísticas e resumos por IA), veja o módulo separado [Automação de Grupos](../automacao/automacao-de-grupos/README.md) — disponível só nos canais **WhatsApp Plus** e **Wuzapi**, com o adicional **Automação de grupos**.

***

## Criar um novo atendimento

Além de responder quem te chamou, você pode **iniciar** uma conversa:

### Botão ➕ (novo ticket rápido)

Clique no **➕** ao lado dos filtros. Na janela **"Novo Ticket"**:

1. **Tipo de canal** — WhatsApp, Telegram, WebChat, E-mail ou SMS (conforme o que a empresa usa).
2. **Cliente** — procure um **contato já cadastrado** (digitando o nome), **ou** informe o **Telefone** (com DDI, ex.: 55...), **ou** o **E-mail** (no canal e-mail).
3. **Canal** — o número/conexão que vai enviar (aparecem os que **você** tem permissão e estão conectados).
4. **Fila** — o setor responsável.

Clique em **Salvar**: a conversa é criada e já abre para você começar a falar.

**Avisos que podem aparecer:**

* _"Já existe um atendimento para este contato"_ → perguntando se você quer **abrir o atendimento existente** (o sistema não cria duas conversas iguais).
* _"Ticket já atribuído"_ / _"Ticket bloqueado"_ → abre as opções [Participar/Assumir](tela-atendimento.md#como-abrir-uma-conversa) explicadas antes.
* Mensagens sobre **permissão de canal**, **canal desconectado** ou **nenhuma fila vinculada a você** → fale com o administrador (para ele liberar canal, reconectar a conexão ou te vincular à fila).

### Botão 👤 Contatos

O botão de **Contatos** ao lado do funil abre a tela de gerenciamento de contatos da empresa. _(Aparece para todos; se o administrador ativar "ContactAdmin", fica restrito a admin/supervisor.)_

***

## Permissões: o que muda entre administrador, supervisor e atendente

O Whazing tem perfis de usuário (veja [Perfil de Usuário](../gestao/perfil_usuario.md)). Na **tela Atendimento**, o código confirma estas diferenças:

| Recurso                                                     | Admin | Supervisor                             | Supervisor de Fila | Atendente                         |
| ----------------------------------------------------------- | ----- | -------------------------------------- | ------------------ | --------------------------------- |
| Ver todos os tickets da empresa (filtro "Visualizar Todos") | ✅     | ✅                                      | —                  | —                                 |
| Filtrar por todos os canais/usuarios/filas                  | ✅     | ✅                                      | —                  | —                                 |
| Finalizar/Retornar/Transferir conversas de **grupos**       | ✅     | ✅                                      | ✅                  | —                                 |
| Reabrir ticket fechado                                      | ✅     | conforme configuração "Reabrir Ticket" | —                  | conforme configuração             |
| Deletar Ticket (excluir conversa)                           | ✅     | ✅                                      | —                  | —                                 |
| Ver Logs do ticket                                          | ✅     | ✅                                      | ✅                  | ✅                                 |
| Excluir anotações do cliente                                | ✅     | ✅                                      | —                  | —                                 |
| Gerenciar colaboradores de conversa que não é dele          | ✅     | ✅                                      | ✅                  | só se for o responsável           |
| Ver o número do cliente com "Ocultar Número" ligado         | ✅     | ✅                                      | —                  | número fica oculto                |
| Apagar mensagens de qualquer pessoa na conversa             | ✅     | ✅                                      | —                  | só as suas (em canais suportados) |
| Criar/entrar em grupo e administrar grupo (Plus/WuzAPI)     | ✅     | ✅                                      | —                  | —                                 |
| Ver o botão de Contatos com "ContactAdmin" ligado           | ✅     | ✅                                      | —                  | —                                 |
| Estatísticas dos Tracking Links no card do lead             | ✅     | ✅                                      | —                  | —                                 |
| Ler mensagens de conversa **Pendente** (sem assumir)        | ✅     | ✅                                      | —                  | precisa assumir¹                  |

¹ _Exceto se o administrador ativar a configuração "Espionar ticket" (`spyticket`), que libera a leitura para todos; e leitura é permitida quando a conversa tem resposta bloqueada._

> 💡 Resumo para leigos: **admin e supervisor enxergam e mexem em quase tudo**; o **atendente enxerga suas conversas e as das filas que faz parte** — e algumas ações sensíveis (excluir ticket, apagar mensagem alheia, ver todos os tickets) são exclusivas dos cargos de gestão.

***

## Diferenças por canal (WhatsApp, Instagram, Telegram etc.)

A tela muda conforme o canal da conversa. O resumo do que **só aparece** em cada um:

| Recurso                                | WhatsApp (todas as variações) | WABA / Hub (API oficial) | Telegram | Instagram / Facebook           | WebChat     | E-mail          | SMS |
| -------------------------------------- | ----------------------------- | ------------------------ | -------- | ------------------------------ | ----------- | --------------- | --- |
| Responder citando mensagem             | ✅                             | ✅                        | ✅        | —                              | —           | —¹              | —   |
| Reações com emoji                      | ✅                             | ✅                        | ✅        | —                              | —           | —               | —   |
| Encaminhar mensagem                    | ✅                             | ✅                        | —²       | —                              | —           | —               | —   |
| Fixar mensagem na conversa             | ✅                             | ✅                        | ✅        | ✅                              | ✅           | ✅               | ✅   |
| Editar mensagem enviada                | ✅ (não oficial/Wuzapi)        | —                        | ✅        | —                              | —           | —               | —   |
| Mensagem agendada                      | ✅                             | ✅                        | —        | —                              | —           | —               | —   |
| Template (mensagem modelo)             | —                             | ✅                        | —        | —                              | —           | —               | —   |
| Enviar Chave PIX                       | ✅ (Plus/Wuzapi)               | ✅ (WABA)³                | —        | —                              | —           | —               | —   |
| Enviar Contato / Sticker               | ✅                             | ✅⁴                       | ✅        | —                              | ✅ (sticker) | —               | —   |
| Solicitar permissão p/ chamada         | —                             | ✅ (se ativada no canal) | —        | —                              | —           | —               | —   |
| Figurinha com áudio (envio)            | ✅ (só Wuzapi)                | —                        | —        | —                              | —           | —               | —   |
| Marcar membros do grupo com @          | ✅ (Plus/WuzAPI)              | —                        | —        | —                              | —           | —               | —   |
| Criar e administrar grupos             | ✅ (Plus/WuzAPI)              | —                        | —        | —                              | —           | —               | —   |
| Sincronizar Mensagens                  | ✅ (Plus/Wuzapi)               | —                        | —        | —                              | —           | —               | —   |
| Chat externo (link web)                | —                             | ✅ (Hub/WABA)             | —        | —                              | —           | —               | —   |
| Responder comentário (post/story)      | —                             | —                        | —        | ✅                              | —           | —               | —   |
| Presença do cliente (online/digitando) | —                             | —                        | —        | —                              | ✅           | —               | —   |
| Composer de e-mail próprio             | —                             | —                        | —        | —                              | —           | ✅               | —   |
| Janela de 24 horas                     | —                             | ✅                        | —        | ✅                              | —           | —               | —   |
| Anexos                                 | ✅ (até 100 MB)                | ✅ (limites por tipo)     | ✅        | ✅ (até 25 MB, tipos restritos) | ✅           | ✅ (no composer) | —   |
| Contador de créditos SMS               | —                             | —                        | —        | —                              | —           | —               | ✅   |

¹ No canal e-mail a resposta funciona pelo composer de e-mail, sem citação estilo WhatsApp. ² No Telegram existem responder e reações, mas o encaminhamento de mensagem é exclusivo dos canais de WhatsApp. ³ PIX: Plus, Wuzapi e WABA. ⁴ Envio de contato: WhatsApp não oficial, WABA e MultiAPI.

> ⚠️ Tamanhos e tipos de anexo são validados pelo próprio seletor: em **Instagram/Facebook** o limite é 25 MB (imagens, GIF, mp4, áudios); em **WhatsApp (Hub/WABA)** existem limites menores por tipo (vídeo/áudio \~16 MB, imagem \~5 MB); nos demais canais até 100 MB por arquivo.

***

## Configurações que mudam o que aparece na tela

Estas opções são definidas pelo administrador em **Configurações do Atendimento** (veja o guia). Elas fazem recursos **aparecerem ou sumirem** para todos os usuários:

| Configuração | Efeito na tela Atendimento |
| --- | --- |
| **Ocultar abas vazias** (`hidetab`) | Pílulas de status sem conversas ficam escondidas |
| **Chatbot em lane separada** (`chatbotLane`) | Cria a pílula "Chatbot" e tira os robôs da pílula "Pendentes" |
| **Exibir conexões** (`ExibirConexao`) | Mostra o aviso de canais desconectados no fim da lista |
| **Mostrar nome do canal** (`ShowChannelName`) | Exibe/oculta o nome da conexão em cada conversa |
| **Ocultar número** (`HideNumber`) | Esconde o telefone do cliente de quem não é admin/supervisor |
| **Barra de respostas rápidas** (`QuickMessagesBarEnabled`) | Mostra/oculta as respostas rápidas favoritas acima do campo de mensagem |
| **Último ticket fechado** (`GroupClosedTicket`) | Na lista de fechados, mostra só o ticket mais recente de cada contato |
| **Ocultar encerrados de outros usuários** (`isNotViewAssignedClosedTickets`) | Esconde tickets fechados atribuídos a outros atendentes |
| **Espionar ticket** (`spyticket`) | Permite ler conversas Pendentes sem assumi-las |
| **Reabrir Ticket** (`userReopenTicket`) | Libera o botão "Reabrir Ticket" para atendentes |
| **Assinatura do usuário** (`userDisableSignature`) | Quando ligada, atendentes não podem desligar a assinatura |
| **Reação como mensagem** (`reactionResponse`) | Mostra as reações também como mensagens na conversa |
| **Pacote de arquivos no chat** (`MediaZipGroupEnabled`) | Quando desligada, some o card "Baixar todos em ZIP" e cada mídia volta a aparecer sozinha |
| **Marcador de mensagens não lidas** (`UnreadDividerEnabled`) | Quando desligada, some a linha "Mensagens não lidas" e a conversa abre sempre no fim |
| **Alinhar mensagens por remetente em grupos** (`GroupTicketMessageAlignment`) | Em grupos, separa as mensagens do atendente logado (direita) das dos colegas (esquerda) |

> 📄 O significado de cada opção, os valores padrão e as demais configurações estão no guia [Configurações do Atendimento](../gestao/configuracoes-do-atendimento.md).
>
> Se algum recurso deste guia **não está aparecendo** para você, pode ser uma dessas configurações — ou a permissão do seu perfil. Confira com o administrador.

***

## Problemas comuns

**"Não encontrei meu atendimento / ele não aparece na lista."** Confira: (1) a **pílula de status** certa (Abertos/Pendentes/Fechados); (2) os **filtros do funil** — se o funil está laranja, algo está filtrando; desligue "Somente meus tickets" ou limpe as etiquetas/filas; (3) se a conversa foi **arquivada**, procure na aba **Arquivados**; (4) no modo "Visualizar Todos" a rolagem automática fica desligada — use **Carregar Mais Tickets**; (5) ainda sem achar? Use a busca por **Ticket ID** (o número # da conversa).

**"A lista sumiu / quero mais espaço para a conversa."** No desktop, passe o mouse na borda direita da lista e clique na setinha para **recolher**; clique na seta do canto esquerdo para trazer de volta.

**"Não consigo enviar mensagem."** Verifique: (1) o atendimento precisa estar **Aberto** — se estiver Pendente, clique em "Iniciar o atendimento"; (2) se aparecer o aviso de **janela de 24 horas expirada** (WhatsApp oficial), envie um **template** pelo botão indicado no próprio aviso, ou use o **chat externo**; (3) se o atendimento foi Fechado, é preciso **reabrir** (com permissão).

**"A mensagem ficou com um X vermelho."** Clique em **Ver detalhes** dentro do balão para ler a explicação e a orientação, e use **Tentar novamente** quando o botão aparecer. Se for **"Só administradores podem falar"**, o grupo só aceita mensagens de administradores e o número conectado não é um deles. Se o envio continuar falhando, copie os detalhes técnicos e fale com o suporte.

**"Meu anexo foi rejeitado."** Cada canal tem limites: Instagram/Facebook aceitam 25 MB com tipos restritos (ex.: não aceitam PDF); Hub WhatsApp/WABA têm limites menores por tipo (vídeo/áudio/imagem). Os avisos do sistema mostram o motivo exato.

**"Não aparece a opção X" (transferir, resolver, reabrir, deletar...).** Pode ser **permissão do seu perfil** (veja a tabela de permissões) ou **uma configuração do administrador** (veja a tabela acima). Em conversas de **grupo**, resolver/transferir/retornar são exclusivos de admin/supervisor/supervisor de fila.

**"Não consigo transferir o atendimento."** A **fila é obrigatória** na janela de transferência — escolha uma fila e, se quiser, um usuário. Se transferir só para a fila, o atendimento fica Pendente aguardando alguém assumir (isso é o esperado).

**"Tentei iniciar um atendimento e disse que já tem responsável."** É a janela "Ticket já atribuído": peça para **participar como colaborador** (se habilitado), mande uma mensagem interna ao responsável ou atenda outra conversa.

**"Não consigo reabrir um atendimento."** A reabertura precisa de permissão (admin tem sempre; atendente depende da configuração "Reabrir Ticket") — e o sistema **bloqueia reabrir tickets muito antigos** para evitar confusão de histórico.

**"Marquei como não lida, mas a bolinha sumiu de novo."** O contador de não lidas zera automaticamente quando a conversa é **aberta** (é o comportamento esperado: abrir a conversa = ler). Se você marcou a conversa que estava aberta, ela fecha sozinha justamente para o contador continuar valendo. Uma mensagem nova do cliente também volta a contar como não lida normalmente.

**"O canal desconectou e as conversas pararam de chegar."** Veja o aviso no rodapé da lista de conversas; o administrador deve reconectar o canal em **Sessões/Conexões** até a conversa voltar ao normal.

***

_Documentação baseada no funcionamento atual do sistema (frontend Whazing). Os nomes de botões e opções citados aqui são os mesmos que aparecem na tela._
