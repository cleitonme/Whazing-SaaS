# Regras de Automação

Com esse recurso, você pode criar regras para:

* Fechar Tickets automaticamente;
* Avisar o cliente antes de fechar;
* Reabrir Tickets;
* Transferir Tickets para outra fila;
* Colocar Tickets como pendentes;
* Remover ou adicionar atendentes;
* Adicionar ou remover etiquetas;
* Enviar mensagens para o cliente;
* Enviar mensagens no chat interno;
* Criar regras específicas para determinados canais, filas, horários e condições.

O sistema possui **modelos prontos**, para facilitar a configuração, e também uma opção de **Regra avançada**, para criar automações personalizadas.

***

## 📍 Onde encontrar

Existem duas áreas principais:

#### ⚙️ Criar e gerenciar regras

Acesse:

**Configurações de Atendimento → Regras de Automação**

É nessa tela que você cria, edita, ativa ou desativa suas automações.

#### 📜 Consultar execuções

Para verificar o que aconteceu com suas automações, acesse:

**Configurações de Atendimento → Histórico de Automações**

Nessa área você poderá consultar os registros das execuções.

***

## 🚀 Nova automação

Ao clicar em:

**Nova automação**

o sistema apresenta modelos prontos para as situações mais comuns.

Isso permite criar uma automação sem precisar configurar todas as condições manualmente.

***

## 🧩 Modelos prontos

### 🔔 Fechar por inatividade — com aviso

Utilize quando quiser avisar o cliente antes de fechar o Ticket.

O funcionamento é:

**Atendente responde**

↓

**Cliente não responde durante o período configurado**

↓

**Sistema envia um aviso**

↓

**Após o tempo configurado, o Ticket é fechado**

Essa automação não afeta Tickets que estão **pendentes aguardando um atendente**.

#### Exemplo

O atendente responde:

> "Olá! Podemos ajudar em mais alguma coisa?"

O cliente não responde.

Depois do período configurado, o sistema pode enviar:

> "Como não recebemos uma resposta, este atendimento será encerrado."

Depois, o Ticket é fechado.

***

## 🔒 Fechar por inatividade — direto

Funciona de maneira semelhante ao modelo anterior, mas **sem enviar um aviso antes**.

O sistema verifica:

* Ticket aberto;
* Atendente já respondeu;
* Cliente não respondeu pelo período configurado.

Depois do período determinado, o Ticket é fechado automaticamente.

Também não afeta Tickets pendentes aguardando um atendente.

***

## ⏳ Colocar Tickets pendentes

Esse modelo é indicado para situações em que o:

**Cliente enviou uma mensagem**

e o:

**Atendente demora para responder.**

Depois do tempo configurado, o Ticket pode voltar para **Pendente**, ficando novamente disponível na fila para outro atendente.

#### Exemplo

Cliente envia uma mensagem.

O Ticket fica aguardando resposta do atendente.

Se o atendente não responder dentro do período configurado:

→ Ticket volta para **Pendente**.

Isso pode ajudar a evitar que atendimentos fiquem parados com um único atendente.

***

## 🕒 Avisar quem aguarda na fila (Tickets pendentes)

Esse modelo serve para agir em **Tickets que estão Pendentes** — o cliente já foi recebido pelo sistema, já está em uma fila de atendimento, mas **nenhum atendente humano abriu o atendimento ainda**.

É o caso clássico de fila cheia: o cliente está esperando e você quer avisá-lo de que será atendido, sem precisar de alguém digitando a mensagem.

### O que ele faz

Depois do tempo configurado, o sistema envia uma mensagem ao cliente que está esperando na fila.

#### Exemplo

O cliente cai na fila **Suporte**.

Nenhum atendente abre o atendimento.

Depois de **5 minutos**, o sistema envia:

> "Nossos atendentes estão em atendimento no momento.
> Aguarde, em instantes você será atendido(a)."

O Ticket **continua Pendente**: a mensagem é só um aviso. O atendimento segue na fila, esperando alguém assumir.

### Quando usar

* Quando a fila costuma acumular e você quer tranquilizar quem está esperando;
* Quando quer avisar o cliente **antes** de qualquer atendente abrir a conversa;
* Quando quer reduzir a sensação de "ninguém me respondeu".

### Como configurar

1. Acesse **Configurações de Atendimento → Regras de Automação**;
2. Clique em **Nova automação**;
3. Escolha o modelo **Avisar quem aguarda na fila**;
4. Dê um **Nome** para a regra (obrigatório);
5. Se quiser, escreva uma **Descrição**;
6. Deixe **Ativa** ligado;
7. Em **Aplicar em**, escolha a **Fila** e/ou o **Canal**. Se deixar em branco, vale para todas as filas e todos os canais;
8. Em **Quando**, preencha o **Tempo** em minutos (o padrão é **5 minutos**);
9. Em **Então**, ajuste a **Mensagem de aviso** que o cliente vai receber;
10. Confira o **Resumo da automação**;
11. Clique em **Salvar**.

> 💡 A regra aparece no filtro **Inatividade e Pendência** da lista, e o cartão mostra "X min aguardando atendente na fila".

### O que significa cada campo

#### Tempo

É quanto tempo o cliente precisa ficar **esperando na fila** para o aviso ser enviado.

> ⚠️ A contagem começa quando o Ticket **entra na fila** (ou já nasce pendente nela) — **não** conta a partir da última mensagem. Se o cliente mandar outra mensagem enquanto espera, a contagem **não reinicia**.

#### Fila e Canal

Limitam onde a regra vale. Vazio significa todas as filas / todos os canais.

#### Mensagem de aviso

É o texto enviado ao cliente. Já vem preenchido com uma sugestão e pode ser alterado. As variáveis disponíveis são as mesmas da ação "Enviar mensagem".

### O que acontece depois do aviso

* O Ticket **continua Pendente**: a regra não abre, não fecha e não transfere o atendimento sozinha;
* Se um atendente **abrir o atendimento** antes do prazo, o aviso é **cancelado** e não é enviado;
* Se o Ticket for **fechado** ou voltar para um **bot/IA** antes do prazo, o aviso também é cancelado;
* Se o cliente mandar **mais mensagens**, o aviso **continua valendo** e não é reiniciado. Só uma mensagem **do atendente** cancela o aviso;
* A verificação roda **a cada 5 minutos**, então o aviso pode sair até 5 minutos depois do prazo. Prefira tempos múltiplos de 5;
* O aviso é enviado **uma vez** por período de espera. Se o cliente voltar para a fila depois (por exemplo, o atendimento foi devolvido para a fila), uma nova espera é contada.

> 💡 Mesmo que a distribuição automática já tenha indicado um responsável, o cliente continua esperando e a regra vale. O que encerra a espera é o atendente **abrir** o atendimento.

### Em que Tickets a regra não age

* Tickets **Abertos** (já em atendimento) ou **Fechados**;
* Conversas em **grupo**;
* Tickets **sem fila** definida;
* Tickets que estão sendo conduzidos por **bot, IA, integração, Typebot, fluxo de conversa, resposta automática ou chat externo** — nesses casos o cliente não está esperando um humano.

### Quero fazer mais do que avisar

No modelo pronto, a automação **só envia a mensagem**.

Se você precisar de outra ação (transferir para outra fila, adicionar etiqueta, alterar status), ligue o **Modo avançado** e edite os passos. O gatilho continua sendo a espera na fila.

> 💡 Use com cuidado: mudar o status ou transferir tira o Ticket da espera, e a regra deixa de valer para ele.

***

## 🔄 Transferir sem atendente

Esse modelo permite transferir automaticamente o Ticket quando **não houver atendente online na fila**.

#### Exemplo

Ticket está na fila:

**Suporte**

Não existe nenhum atendente disponível.

A automação pode transferir automaticamente para:

**Atendimento Geral**

Isso ajuda a evitar que clientes fiquem esperando em uma fila sem atendentes disponíveis.

> 💡 O modelo já vem com **30 minutos** no campo **Aguardar** antes de transferir. Se a fila destino também estiver sem atendente online, a regra não fica repetindo o aviso.

> 💡 A regra também revisa Tickets que **já estão esperando** na fila sem responsável (pendentes ou abertos), e não só os que acabaram de entrar. Se a fila voltar a ter atendente online antes da transferência, ela é cancelada.

***

## 💬 Avisar cliente — sem encerrar

Esse modelo permite enviar uma mensagem automaticamente quando o cliente está sem responder.

A diferença é que o Ticket **continua aberto**.

#### Exemplo

Após determinado período sem resposta, o sistema envia:

> "Olá! Estamos aguardando sua resposta para continuar o atendimento."

O Ticket permanece aberto.

> 💡 O modelo já vem com **60 minutos** no gatilho, sem espera extra antes de enviar. O Ticket só é fechado se outra regra fizer isso.

***

## 🛠️ Regra avançada

Se nenhum dos modelos prontos atender sua necessidade, utilize:

**Regra avançada**

Ela permite criar uma automação completamente personalizada.

> 💡 O **Modo avançado** não troca o gatilho: o "quando" vem do modelo escolhido em **Nova automação**. Ele libera:

* **Prioridade**;
* **Condições adicionais**;
* **Várias ações** em sequência;
* **Tempo individual** para cada ação.

A **Fila** e o **Canal** ficam disponíveis também no modo simples.

> 💡 Ao editar uma regra que já existe, ela sempre abre no **Modo avançado**, para não perder nenhum passo configurado.

***

## 📝 Criando uma Regra Avançada

Ao criar uma regra avançada, você encontrará campos como:

#### Nome

Digite um nome para identificar a automação.

Exemplo:

**Fechar atendimento sem resposta**

#### Descrição

Campo opcional para explicar o objetivo da regra.

Exemplo:

**Fecha Tickets após 2 horas sem resposta do cliente.**

#### Ativa

Deixe ativado para que a automação possa ser executada.

***

## 🎯 Aplicar em

Você pode limitar onde a automação será executada.

### Fila

Escolha uma fila específica.

Se deixar vazio:

**Todas as filas**

serão consideradas.

### Canal

Escolha um canal específico.

Se deixar vazio:

**Todos os canais**

serão considerados.

#### Exemplo

Você pode criar uma regra que funcione somente:

**Fila: Suporte**

**Canal: WhatsApp**

***

## 🔢 Prioridade

O campo **Prioridade** aparece no **Modo avançado**. O valor padrão é:

**0**

Quando mais de uma regra serve para o mesmo Ticket, o sistema escolhe **uma** delas nesta ordem:

1. A **mais específica** vence: canal + fila > só canal > só fila > regra global (sem canal e sem fila);
2. Em empate, vence a de **maior prioridade**;
3. Se ainda empatar, vence a **regra mais antiga**.

> 💡 Recomendamos utilizar nomes claros e prioridades organizadas quando houver muitas regras.

***

## ⏱️ Quando

Toda automação precisa definir **quando** deve ser executada. Esse é o "gatilho" da regra: ele vem junto com o modelo escolhido em **Nova automação** e aparece logo abaixo do título **Quando**.

Hoje existem quatro gatilhos.

### Cliente não responder por

Espera o cliente parar de responder por um tempo.

#### Exemplo

**120 minutos**

> ⚠️ Vale apenas para Tickets **abertos** em que o atendente **já respondeu** e está esperando o cliente. Tickets pendentes aguardando um atendente **não** entram aqui.

### Atendente não responder por

Espera o atendente demorar para responder depois que o cliente falou.

#### Exemplo

**30 minutos**

> ⚠️ Vale apenas para Tickets **abertos** em que o cliente respondeu e o atendente ainda não respondeu. Tickets que já estão pendentes **não** são afetados.

### Cliente aguardando atendente na fila por

Espera o cliente ficar na fila sem que um atendente humano abra o atendimento.

#### Exemplo

**5 minutos**

> ⚠️ Vale apenas para Tickets **pendentes**, com fila definida e sem bot/IA conduzindo a conversa. Veja a seção "Avisar quem aguarda na fila (Tickets pendentes)".

### Nenhum atendente online nesta fila

Dispara quando a fila **não tem atendente online**.

> 💡 Aqui não existe tempo no gatilho: o tempo usado é o **Aguardar** do passo (veja "Tempo de cada ação"). A regra também revisa Tickets que já estavam esperando na fila, não apenas os que acabaram de entrar.

### Sobre o tempo do gatilho

* O valor é sempre em **minutos**;
* A verificação roda **a cada 5 minutos**, então o horário é **aproximado** — prefira tempos múltiplos de 5;
* O atraso do **primeiro passo** soma em cima desse tempo.

#### Exemplo

**120 minutos** no gatilho + **30 minutos** de espera no primeiro passo = a ação acontece por volta de **150 minutos**.

***

## 🔁 Repetir até

Nos gatilhos por tempo de **inatividade** e de **pendência do atendente**, aparece o campo **Repetir até**.

Ele define **quantas vezes** a regra pode disparar de novo para o mesmo atendimento enquanto o cliente não responde. O padrão é **1** (dispara uma só vez) e o limite é **20**.

#### Como funciona

* A cada repetição, o sistema espera novamente o tempo definido no gatilho;
* A contagem zera assim que o cliente responde;
* Quando o valor é maior que 1, o cartão da regra mostra "repete até Xx".

> 💡 Esse campo **não aparece** no gatilho "Cliente aguardando atendente na fila": ali o aviso é enviado uma única vez por período de espera.

***

## 🔎 Condições extras

Além da condição principal, você pode adicionar várias condições extras.

Isso permite criar regras muito específicas.

As condições disponíveis incluem:

* Status do Ticket;
* Dia da semana;
* Horário;
* Origem do Ticket.

> ⚠️ Não existem mais condições de **etiqueta** nem de **quantidade mínima de mensagens** nesta tela. Elas não são avaliadas pelos gatilhos, e o sistema recusa salvar uma regra com elas. Se você encontrar uma regra antiga com essas condições, remova-as para que a regra volte a disparar.

### Como as condições se combinam

* Condições do **mesmo tipo** funcionam como **OU**. Dois dias da semana marcados = vale em qualquer um deles;
* Condições de **tipos diferentes** funcionam como **E**: todas precisam ser verdadeiras ao mesmo tempo.

#### Exemplo

Dia da semana **Sábado** + Dia da semana **Domingo** + Horário **08:00–18:00**

A regra vale no sábado **ou** no domingo, mas somente entre 08:00 e 18:00.

***

## 📂 Status do Ticket

Permite verificar o status atual do Ticket.

Exemplo:

**Status: Aberto**

A regra somente será executada para Tickets abertos.

As opções mostradas dependem do gatilho:

* **Cliente não responder** e **Atendente não responder** — só aparece **Aberto**;
* **Cliente aguardando atendente na fila** — só aparece **Pendente**;
* **Nenhum atendente online** — aparecem **Aberto** e **Pendente**.

***

## 📅 Dia da semana

Você pode restringir a automação para determinados dias.

Exemplo:

**Domingo**

ou outro dia disponível.

Isso é útil quando o comportamento deve ser diferente durante finais de semana.

> 💡 Para valer em mais de um dia, adicione uma condição para cada dia.

***

## 🕐 Horário

Também é possível definir um intervalo de horário.

Exemplo:

**08:00 até 18:00**

A regra somente será executada dentro desse período.

> ⚠️ O horário de início precisa ser menor que o de fim. Intervalos que atravessam a meia-noite (por exemplo, **22:00–06:00**) não são avaliados — nesse caso, use a regra sem esse filtro ou divida o período em duas regras.

#### Exemplo prático

Você pode criar uma regra para responder automaticamente somente durante o horário comercial.

***

## 🔗 Origem do Ticket

Permite limitar a automação de acordo com a origem do atendimento.

Exemplo:

**Direto**

Isso permite criar comportamentos diferentes dependendo da origem registrada no Ticket.

As opções são:

* **Direto**;
* **Anúncio (Meta Ads)**;
* **Tracking Link**;
* **Desconhecida**.


## ➕ Combinar várias condições

Uma das principais vantagens das Regras de Automação é poder **combinar várias condições na mesma regra**.

Por exemplo:

**Status:** Aberto

**Dia:** Domingo

**Horário:** 08:00–18:00

**Origem:** Direto

Isso significa que a regra somente será executada quando as condições configuradas forem atendidas.

***

## ⚡ Ações

Depois de definir as condições, você escolhe o que o sistema deve fazer.

É possível adicionar **várias ações na mesma automação**.

No **modo simples**, a regra tem no máximo dois passos: o **aviso ao cliente** (opcional) e **uma ação final**. No **modo avançado**, você adiciona quantos passos quiser.

Entre as ações disponíveis estão:

* Enviar mensagem;
* Alterar status;
* Reabrir Ticket;
* Transferir para fila;
* Remover atendente;
* Adicionar etiqueta;
* Remover etiqueta;
* Enviar mensagem no chat interno;
* **Apenas registrar** — não altera o atendimento; serve para deixar o passo registrado no Histórico de Automações.

Em todas as ações, o **Resumo da automação** mostra o detalhe escolhido — qual fila, qual etiqueta, qual status ou um trecho da mensagem.

***

## 💬 Enviar mensagem

Permite enviar uma mensagem automaticamente para o cliente.

Você pode utilizar variáveis.

Exemplos disponíveis:

`{{name}}`

Nome do contato.

`{{fila}}`

Nome da fila.

`{{user}}`

Nome do atendente.

`{{protocol}}`

Número do protocolo.

`{{greeting}}`

Saudação.

> 💡 Em canais do tipo **e-mail** ou **SMS** a ação "Enviar mensagem" é ignorada pela automação e aparece como **ignorada** no Histórico.

#### Exemplo

Você pode configurar:

> Olá \{{name\}}, estamos aguardando seu retorno para continuar o atendimento.

***

## 🔒 Alterar status

Permite alterar automaticamente o status do Ticket.

Exemplo:

**Status: Fechado**

Isso pode ser utilizado depois de um período de inatividade.

> 💡 Ao escolher **Pendente**, o atendente atual é removido e o Ticket volta para a fila.

***

## 🔓 Reabrir Ticket

Permite reabrir automaticamente um Ticket.

Isso pode ser utilizado em fluxos onde o sistema precisa voltar o atendimento para um estado ativo.

***

## 📂 Transferir para fila

Permite enviar o Ticket para outra fila.

Exemplo:

**Fila atual:** Suporte

↓

**Fila destino:** Comercial

> 💡 Ao transferir, o atendente atual é removido e o Ticket passa a aguardar na nova fila.

***

## 👤 Remover atendente

Remove o atendente atualmente associado ao Ticket.

Isso pode ser útil quando você deseja devolver o atendimento para a fila.

***

## 🏷️ Adicionar etiqueta

Adiciona automaticamente uma etiqueta ao contato.

Exemplo:

**Etiqueta: Inativo**

***

## 🏷️ Remover etiqueta

Remove uma etiqueta existente.

Exemplo:

**Remover: Em atendimento**

***

## 💬 Enviar mensagem no chat interno

Permite enviar uma mensagem para o **chat interno da equipe**.

Você pode configurar:

* Mensagem;
* Remetente;
* Destinatários.

Isso pode ser utilizado para avisar outros usuários ou equipes sobre uma situação ocorrida no Ticket.

#### Exemplo

Quando um Ticket for fechado:

> "O atendimento do cliente \{{name\}} foi encerrado automaticamente."

A mensagem pode ser enviada internamente para os responsáveis.

***

## ⏱️ Tempo de cada ação

Cada passo da automação pode ter um tempo de espera antes de acontecer.

No **modo simples**, esse tempo aparece como **Aguardar** (em minutos) ao lado da ação final — e também ao lado do aviso, quando ele existe.

No **modo avançado**, cada passo tem o campo **Depois de** (em minutos). O primeiro passo aparece **sem atraso** (o campo fica desativado); nos demais, o tempo conta **a partir da execução do passo anterior**, não do disparo da regra.

### Os dois tempos

É importante não confundir:

1. **Tempo do gatilho** — quanto tempo o sistema espera para a regra "entrar em ação" (por exemplo, 120 minutos sem resposta do cliente);
2. **Aguardar / Depois de** — quanto tempo o sistema espera, depois disso, antes de executar aquele passo.

Os tempos se **somam**.

#### Exemplo

Gatilho: **Cliente não responder por 120 minutos**

Aguardar (ação final): **30 minutos**

Resultado: a automação começa aos 120 minutos e a ação final acontece por volta dos 150 minutos.

> 💡 Os modelos prontos já vêm com **30 minutos** de espera antes da ação final. Se você não quer essa espera, altere o campo para **0**.

### Tempo zero: executa na mesma verificação

Você pode configurar o tempo como **0 minutos**.

Nesse caso, o passo **não espera** um tempo extra: é executado **na mesma verificação** em que o passo anterior aconteceu (ou no mesmo ciclo do disparo, quando é o primeiro passo).

> ⚠️ Tempo 0 não quer dizer que a ação acontece no mesmo instante exato do relógio. Quer dizer que você não adicionou um atraso configurado antes dela — a verificação roda a cada 5 minutos.

### Quando a automação é cancelada

Antes de executar cada passo, o sistema confere o atendimento de novo. A automação é **cancelada** — e o motivo aparece no Histórico — quando:

* o Ticket foi **fechado** ou não existe mais;
* a regra foi **desativada**;
* o **cliente respondeu** ou o **atendente respondeu** antes do prazo (nos gatilhos de inatividade e de pendência do atendente);
* no gatilho de espera na fila, o atendente **abriu o atendimento**, o Ticket saiu da espera ou voltou para bot/IA;
* no transbordo sem atendente online, a fila **voltou a ter atendente** antes da transferência.

> 💡 A frase "Se o cliente responder antes desse tempo, esta ação é cancelada e o atendimento continua normalmente" aparece na própria tela, abaixo dos passos.

***

## 🔔 Regra “sem usuário online na fila”

Existe um tipo de automação feita para o caso em que a fila **não tem atendente online**.

Nela, a regra pode ser configurada para agir quando essa situação acontecer. Por exemplo:

* avisar o cliente;
* transferir o Ticket para outra fila;
* registrar o evento para a equipe.

> 💡 Ela também revisa Tickets que **já estão esperando** na fila sem responsável (pendentes ou abertos), não apenas os que acabaram de entrar — por isso uma transferência pode acontecer algum tempo depois da entrada.

> 💡 Se a fila **voltar a ter atendente online** antes do passo de transferência, a transferência é cancelada.

Ao configurar essa regra, o sistema avisa se você escolher a **mesma fila como destino**. Isso acontece porque, se o atendimento já está nessa fila, a transferência não tem para onde ir.

Você também pode escolher se a regra deve **avisar mesmo quando o destino for a mesma fila**, caso queira registrar ou avisar sem transferir de verdade.

> 💡 Se você quer transferir de verdade, escolha uma fila diferente da fila atual. Se você só quer avisar, pode deixar a regra avisando mesmo com destino igual.

> 💡 Se algo aconteceu de forma inesperada — como transferência ou mensagem automática —, confira se a regra está relacionada à indisponibilidade da fila e veja o **Histórico de Automações**.

***

## 🧩 Exemplo completo

Imagine que você deseja criar uma automação de inatividade.

#### Quando

**Cliente não responder por: 120 minutos**

#### Condições

* Status: **Aberto**
* Dia: **Domingo**
* Horário: **08:00–18:00**
* Origem: **Direto**

#### Ações

**1. Enviar mensagem**

Avisar o cliente que o atendimento está aguardando retorno.

**2. Depois de 30 minutos**

Alterar status para:

**Fechado**

**3. Depois de 30 minutos**

Reabrir o Ticket, caso essa seja a estratégia desejada.

**4. Depois de 30 minutos**

Transferir para uma fila.

**5. Depois de 30 minutos**

Remover o atendente.

**6. Depois de 30 minutos**

Adicionar uma etiqueta.

**7. Depois de 30 minutos**

Remover outra etiqueta.

**8. Depois de 30 minutos**

Enviar uma mensagem no chat interno.

***

## 📋 Resumo da automação

O sistema apresenta um resumo da regra configurada, com o escopo, as condições, o gatilho e cada passo com o tempo (+X min). No caso do transbordo, ele também avisa se a regra "só avisa" ou "não executa" quando o Ticket já está na fila destino.

Exemplo:

**Todos os canais e filas**

#### Condições

* Status do Ticket: **Aberto**
* Dia da semana: **Domingo**
* Horário: **08:00–18:00**
* Origem do Ticket: **Direto**

#### Quando

**Cliente não responder por 120 minutos**

#### Então

→ Enviar mensagem

→ Alterar status — Fechado (+30 min)

→ Reabrir Ticket (+30 min)

→ Transferir para fila (+30 min)

→ Remover atendente (+30 min)

→ Adicionar etiqueta (+30 min)

→ Remover etiqueta (+30 min)

→ Enviar mensagem no chat interno (+30 min)

→ Enviar mensagem no chat interno (+30 min)

***

## 📜 Histórico de Automações

Depois de criar suas regras, você pode verificar o que realmente foi executado.

Acesse:

**Configurações de Atendimento → Histórico de Automações**

Essa área funciona como um **log das execuções das automações**.

Ela é especialmente útil para descobrir:

* Se uma automação foi executada;
* Quando foi executada;
* Qual Ticket foi afetado;
* Qual regra foi acionada;
* Quais ações foram realizadas.

> 💡 Quando uma automação não estiver funcionando como esperado, o primeiro lugar para verificar é o **Histórico de Automações**.

### Visão geral

No topo da tela aparecem três números:

* **Regras ativas** — quantas automações estão ligadas agora;
* **Execuções nas últimas 24h** — quantos passos de automação foram registrados no último dia;
* **Filas em ausência agora** — quantos períodos de ausência estão ativos neste momento.

### O que você vê no histórico agora

Na tela de histórico, você pode filtrar por:

* **Regra** — para ver as execuções de uma regra específica;
* **Ticket** — para ver o que aconteceu com um atendimento específico;
* **Resultado** — **Sucesso**, **Ignorado**, **Falha** ou **Cancelado**.

Também aparece uma coluna que diz a origem da execução, separando:

* **Regra** — a execução veio de uma automação;
* **Ausência** — a execução veio de um período de ausência configurado.

Isso ajuda a entender a diferença entre “a regra rodou” e “o sistema redirecionou porque tinha uma ausência ativa”.

> 💡 Se você está tentando entender por que um atendimento mudou de fila ou recebeu uma ação, comece por aqui e confira de onde veio a execução.

A tabela mostra:

* **Tipo** — se a execução veio de uma **Regra** ou de uma **Ausência**;
* **Origem** — o nome da regra (ou do período de ausência);
* **Ticket** — o protocolo e o contato;
* **Ação** — o que a automação tentou fazer;
* **Detalhe** — informação extra do passo, quando houver;
* **Resultado** — com ícone verde (sucesso), cinza (ignorado) ou vermelho (falha);
* **Quando** — data e hora.

### Execuções agendadas

O histórico também mostra as execuções **agendadas** e as que foram **canceladas sem executar** — o que a tabela de passos acima não mostra.

Isso é útil porque algumas ações não ocorrem na hora — elas ficam aguardando o tempo configurado.

Nessa parte do histórico, você pode ver:

* **Origem** — qual regra agendou;
* **Ticket** — qual atendimento será afetado;
* **Próximo passo** — qual passo será executado;
* **Próxima execução** — data e hora previstas;
* **Estado** — se está aguardando (`pending`) ou cancelada, com o motivo quando houver.

Nas linhas que estão aguardando aparece o botão **Cancelar**. Ao confirmar, aquele próximo passo não é executado e o cancelamento fica registrado.

> 💡 Se você criou uma regra e não vê a ação acontecendo na hora, verifique se ela está listada como agendada.

***

## 🔍 Como testar uma automação

Para evitar problemas, recomendamos testar novas regras com uma situação controlada.

#### Exemplo

Se você criou uma regra para:

**Fechar após 120 minutos**

Faça um teste utilizando um período menor, quando possível, e acompanhe o **Histórico de Automações**.

Verifique:

1. Se o Ticket atende às condições;
2. Se o tempo configurado foi atingido;
3. Se a automação aparece no histórico;
4. Se a ação esperada foi executada.

Depois do teste, ajuste o tempo definitivo.

***

## ⚠️ Alteração importante na versão 3.0

A partir da **versão 3.0**, algumas configurações antigas foram substituídas pela nova estrutura de **Regras de Automação**.

A configuração existente diretamente no canal para:

**Fechar Ticket automaticamente**

e

**Voltar Ticket para Pendente**

foi **descontinuada**.

Agora essas ações devem ser configuradas através das:

**Configurações de Atendimento → Regras de Automação**

Isso centraliza as automações em um único local e permite criar regras muito mais completas.

***

## 🔄 Antes e depois

#### Versões anteriores

Algumas automações eram configuradas diretamente no canal.

Exemplo:

**Canal → Fechar Ticket automaticamente**

***

#### Versão 3.0+

Agora você pode acessar:

**Configurações de Atendimento → Regras de Automação**

e criar uma regra com:

**Condições**

*

**Tempo**

*

**Ações**

Isso permite muito mais possibilidades.

***

## 💡 Por que utilizar as Regras de Automação?

O novo sistema permite criar automações muito mais personalizadas.

Você pode combinar:

**Qual Ticket?**

→ Status / Origem

**Quando?**

→ Tempo / Dia / Horário

**Onde?**

→ Fila / Canal

**Com que frequência?**

→ Repetir até

E então executar:

→ Mensagem

→ Fechar

→ Reabrir

→ Transferir

→ Adicionar etiqueta

→ Remover etiqueta

→ Remover atendente

→ Avisar equipe pelo chat interno

→ Apenas registrar

***

## 🚀 Resumo

Para criar uma automação:

**Configurações de Atendimento → Regras de Automação**

↓

**Nova automação**

↓

Escolha um **modelo pronto** ou **Regra avançada**

↓

Defina quando a automação deve funcionar

↓

Adicione uma ou várias condições

↓

Adicione uma ou várias ações

↓

Configure os tempos

↓

Confira o resumo

↓

**Salve e ative**

Depois, acompanhe as execuções em:

**Configurações de Atendimento → Histórico de Automações**

> 💡 **Dica para iniciantes:** comece utilizando os modelos prontos. Quando precisar de um comportamento mais específico, utilize a **Regra avançada**, que permite combinar várias condições e executar várias ações em sequência.
