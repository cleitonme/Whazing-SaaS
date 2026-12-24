---
icon: settings
description: >-
  Como usar os filtros da tela de Canais e as configurações avançadas do canal,
  incluindo a opção de pausar as automações quando a equipe responde pelo
  celular.
---

# 🗂️ Tela de Canais e Configurações Avançadas

Esta página explica duas coisas do dia a dia de quem gerencia os canais:

* os **filtros da tela de Canais**, que ajudam a encontrar um canal quando a empresa tem vários;
* a aba **Configurações Avançadas** do canal, com foco na opção **"Pausar automações quando a equipe responder pelo celular"** e no card **Chamadas de Voz** (onde fica a opção de pedir autorização para ligar pela API oficial).

> 💡 **Antes de começar:** "canal" aqui é cada conexão cadastrada (um número de WhatsApp, uma conta de Instagram, um WebChat, um e-mail…). Filtrar ou configurar um canal **não afeta os outros**.

***

## 🧭 Onde fica a tela de Canais

1. No menu lateral, acesse **Cadastros → Canais**.
2. A tela mostra todos os canais da empresa, com o status de cada um.

> 👤 **Quem vê esta tela:** administradores e supervisores. O botão **Adicionar canal** e a edição de um canal aparecem apenas para **administradores**.

***

## 🔎 Filtros da tela de canais

Acima da lista de canais existe uma barra de filtros. Ela serve **somente para visualizar**: filtrar **não** desconecta, **não** altera e **não** exclui nenhum canal. O filtro também **não fica salvo** — ao sair da tela e voltar, a lista aparece completa de novo.

### 🔤 Buscar por nome ou número

No campo **"Buscar por nome ou número do canal..."**, digite parte do nome do canal ou do número/identificador.

* A busca **não diferencia maiúsculas de minúsculas** e **ignora acentos** — "whatsapp" encontra "WhatsApp".
* Basta parte do texto: não precisa digitar o nome completo.

### 🔢 Cartões de resumo

No topo da tela há quatro cartões com contagens: **Total de canais**, **Conectados**, **Desconectados** e **Outros**.

* As contagens são sempre da **lista completa**, e não do filtro aplicado — eles mostram o panorama da empresa.
* Cada cartão é **clicável** e aplica o filtro de status correspondente. Para voltar a ver todos, escolha **Todos os status** no filtro (ou clique no cartão **Total de canais**).
* **Outros** reúne os canais que estão em um status intermediário, como aguardando leitura do QR Code, conectando ou pareando.

### 🚦 Filtro de status

No campo **Status**, escolha entre:

| Opção               | Mostra                                                       |
| ------------------- | ------------------------------------------------------------ |
| **Todos os status** | Todos os canais, sem restrição de status                     |
| **Conectados**      | Somente canais conectados e prontos para atender             |
| **Desconectados**   | Somente canais desconectados                                 |
| **Outros**          | Canais em status intermediário (QR Code, conectando, pareando…) |

### 🗂️ Abas por categoria

Abaixo da busca aparecem abas por tipo de canal, cada uma com a **quantidade de canais** daquele tipo:

* **Todos** — mostra tudo;
* **WhatsApp** — conexões não oficiais (Baileys, WuzAPI e WhatsApp PLUS);
* **WhatsApp Oficial** — WABA e WhatsApp via Hub;
* **Instagram**;
* **Facebook**;
* **Telegram**;
* **Webchat**;
* **E-mail**;
* **SMS**;
* **Outros canais** — o que não se encaixa nas categorias acima, como TikTok e outras integrações via Hub.

> 💡 Só aparece a aba de uma categoria que **tem pelo menos um canal cadastrado**. A aba **Outros canais** existe justamente para que nenhum canal fique de fora da tela.

### 🎛️ Cartões ou lista

No canto da barra de filtros há um botão para alternar entre **Cartões** e **Lista**:

* **Cartões** — cada canal em um cartão, com nome, tipo, status e botões de ação;
* **Lista** — os canais em formato de tabela, com colunas (canal, tipo, status, número, fila, chatbot, última atualização e ações) e dividida em páginas.

A troca de visualização **não muda os filtros aplicados**: os mesmos canais continuam sendo mostrados, apenas em outro formato.

### 🧩 Os filtros se somam

Busca, status e categoria funcionam **juntos**: o canal precisa atender a todos ao mesmo tempo. Por exemplo, buscar "vendas" com status **Conectados** mostra apenas os canais conectados que tenham "vendas" no nome ou no número.

Se nenhum canal corresponder, a tela mostra **"Nenhum canal corresponde aos filtros aplicados."** e o botão **"Ver todos os canais"**, que limpa busca, status e categoria de uma vez.

> 📌 Os filtros são aplicados **no próprio navegador**, sobre a lista de canais que já foi carregada. Por isso são instantâneos e não fazem novas consultas ao sistema.

***

## ⚙️ Como chegar às Configurações Avançadas

1. Acesse **Cadastros → Canais**.
2. No canal desejado, clique em **editar** (ou em **Configurações**) para abrir a janela do canal.
3. Clique na aba **Configurações Avançadas**.
4. Localize o card **Filtros de Mensagens**.

> 📌 A aba **Configurações Avançadas** só existe para canais **já salvos** e **não aparece** em canais de **E-mail** e **SMS**.

> 🔗 Outras opções que ficam nessa mesma aba estão em páginas próprias: [Canal Privado](canal-privado.md) e [Bloquear Chamadas do WhatsApp](bloquear-chamadas.md).

***

## 📲 Chamadas de voz e vídeo pelo WhatsApp Plus (API Plus)

No card **Chamadas de Voz** aparece a opção **"Permitir chamadas de voz e vídeo neste canal"** para canais **WhatsApp Plus**.

* Ela **nasce ativada**.
* Ao desligar, o discador e as configurações de chamada somem do atendimento deste canal, e o servidor também passa a recusar qualquer tentativa de ligação por ele.
* A opção só aparece quando o dono do SaaS ligou o módulo **"Chamadas pelo canal Whatsapp Plus"** no Painel SaaS (em **Integrações → WhatsApp Plus**).
* Além dessa chave, o usuário precisa ter **permissão de chamadas** no canal (em **Usuários → Chamadas de Voz (Whatsapp Plus)**).

Com a chave ligada, o mesmo card mostra as opções **Gravar chamadas de áudio** e **Gravar chamadas de vídeo** (as duas nascem ativadas) e o aviso de que o sistema não avisa o contato de que a ligação está sendo gravada. Os detalhes de gravação, vídeo e compartilhamento de tela estão em [Chamadas de Voz e Vídeo pelo WhatsApp Plus (API Plus)](../integracoes/telefonia/chamadas-whatsapp-plus.md).

> 💡 As chamadas pela API Plus são **independentes do WaCalls** e **não oferecem transferência de chamadas**. Veja o passo a passo em [Chamadas de Voz e Vídeo pelo WhatsApp Plus (API Plus)](../integracoes/telefonia/chamadas-whatsapp-plus.md).

***

## ☎️ Chamadas — permitir pedir autorização para ligar (API oficial)

Na aba **Configurações Avançadas** do canal existe o card **Chamadas de Voz**. Além dos campos de chamada (como o token do Wavoip e a opção de não criar ticket para chamadas), ele traz a opção de **chamadas de voz e vídeo pelo WhatsApp Plus** (veja acima) e uma opção específica da **API oficial do WhatsApp (WABA)**:

> **"Permitir pedir autorização para ligar"**

### Para que serve

A API oficial exige a autorização do cliente antes de uma ligação. Com esta opção ligada, o atendente passa a ver no menu **➕ (Mais opções)** do atendimento o item **Solicitar permissão para chamada**.

### O que esperar

* **Desligada (padrão):** o item **Solicitar permissão para chamada** não aparece para os atendentes. Nada muda no atendimento.
* **Ligada:** o atendente escolhe **Solicitar permissão para chamada**, escreve uma mensagem (já vem uma sugestão pronta: “Gostaríamos de ligar para você para ajudá-lo com seu atendimento.”) e clica em **Enviar solicitação**. O cliente recebe essa mensagem com botões para **aceitar ou recusar** a ligação.
* A resposta do cliente aparece na conversa como **“Resposta de permissão de chamada”**, informando se ele **aceitou ou negou** receber chamadas e se a permissão é **Permanente** ou **Temporária** (quando ela expira, aparece **“Expira em”**).

### Em quais canais aparece

| Canal | A opção aparece? |
| --- | --- |
| **WhatsApp API Oficial (WABA)** | ✅ Sim |
| **WhatsApp via Hub** | ❌ Não |
| **WhatsApp não oficial (WhatsApp/Baileys, Plus, Wuzapi)** | ❌ Não |
| **Outros canais (Instagram, Facebook, Telegram, WebChat, E-mail, SMS)** | ❌ Não |

### Como ativar passo a passo

1. Acesse **Cadastros → Canais**.
2. No canal **WhatsApp Oficial (WABA)** desejado, clique em **editar** (ou **Configurações**) para abrir a janela do canal.
3. Clique na aba **Configurações Avançadas**.
4. Localize o card **Chamadas de Voz**.
5. Ligue a chave **Permitir pedir autorização para ligar**.
6. Clique em **Salvar**.
7. Abra um atendimento **Aberto** desse canal e confira se o item **Solicitar permissão para chamada** aparece no menu **➕** do campo de mensagem.

> 💡 Ative somente se a sua equipe usa chamadas. Se não usa, deixe desligada para não mostrar uma ação sem uso aos atendentes.
>
> ⚠️ As regras da Meta sobre duração e tipo de permissão (além do que a tela mostra: Permanente, Temporário, Automática, Manual, Expira em) não puderam ser confirmadas só pelo frontend. Veja também [Limitações e Erros da API oficial](api-oficial/limitacoes-e-erros/README.md).

***

## ⏸️ Pausar automações quando a equipe responder pelo celular

Essa é a opção que aparece dentro do card **Filtros de Mensagens**, com o nome:

> **"Pausar automações quando a equipe responder pelo celular"**

### O que ela faz

Quando alguém da equipe responde ao cliente **pelo aplicativo do celular**, em vez de responder pela plataforma, o sistema entende que um atendente humano assumiu aquela conversa. A partir daí:

* o **robô**, a **inteligência artificial** e o **chatbot** param naquele atendimento;
* a pausa vale **somente para aquele atendimento** — os outros continuam funcionando normalmente;
* as automações voltam quando o atendimento é **encerrado**.

### O que acontece quando está desligada

**Nada muda.** As automações continuam respondendo como sempre, mesmo que alguém tenha respondido pelo celular.

> 💡 A opção vem **desligada** em canais novos. Para manter o comportamento antigo, basta deixá-la desligada.

### Como ativar

1. Abra o canal em **Cadastros → Canais** e vá em **Configurações Avançadas**.
2. No card **Filtros de Mensagens**, ligue a chave **"Pausar automações quando a equipe responder pelo celular"**.
3. Escolha em **"O que fazer depois da resposta pelo celular"** o que deve acontecer com o atendimento (veja a tabela abaixo).
4. Se escolher uma opção que pede fila, selecione a **Fila de destino** — e, no caso de "em atendimento", também o **Atendente responsável**.
5. Clique em **Salvar**.

### O que fazer depois da resposta pelo celular

| Opção                                          | O que acontece                                                                                                                       | Campos necessários                                                       |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| **Somente pausar as automações** (padrão)      | Pausa robô, IA e chatbot no atendimento. O atendimento continua onde está, sem transferência.                                         | Nenhum.                                                                   |
| **Pausar e transferir para uma fila**          | Pausa as automações e **move o atendimento** para a fila escolhida, para que a equipe daquela fila continue o atendimento.            | **Fila de destino** (obrigatória).                                        |
| **Pausar e marcar como "em atendimento"**      | Pausa as automações, coloca o atendimento na fila escolhida e define um **atendente responsável**, já com o status "em atendimento".   | **Fila de destino** e **Atendente responsável** (obrigatórios).           |

Detalhes importantes:

* Na lista de **Fila de destino** aparecem apenas as **filas ativas**.
* Na lista de **Atendente responsável** aparecem apenas os **atendentes que fazem parte da fila escolhida**. Se trocar a fila, o atendente escolhido é limpo e precisa ser selecionado de novo.
* Sem o atendente responsável, o atendimento não apareceria na lista de ninguém — por isso o sistema exige os dois campos nessa opção.
* Se faltar a fila (ou a fila e o atendente), o sistema **não deixa salvar** e mostra um aviso na própria tela.

> ⚠️ **A escolha "O que fazer depois da resposta" fica guardada apenas pelos campos preenchidos.** Por exemplo: se você escolher "transferir para uma fila" e depois limpar a fila, o sistema entende que a configuração é "somente pausar". Confirme a escolha antes de salvar.

### Em quais canais a opção aparece

| Canal                                                        | A opção aparece? |
| ------------------------------------------------------------ | ---------------- |
| WhatsApp não oficial (Baileys, WuzAPI, WhatsApp PLUS)         | ✅ Sim            |
| WhatsApp Oficial (WABA)                                       | ✅ Sim — com uma condição (veja abaixo) |
| WhatsApp via Hub                                              | ✅ Sim            |
| Instagram (Hub e conexão direta)                              | ✅ Sim            |
| Facebook / Messenger (Hub e conexão direta)                   | ✅ Sim            |
| WebChat                                                       | ❌ Não            |
| Telegram                                                      | ❌ Não            |
| E-mail                                                        | ❌ Não            |
| SMS                                                           | ❌ Não            |

O motivo: a opção depende de o sistema **identificar uma mensagem enviada pela própria conta conectada**. WebChat, Telegram, E-mail e SMS não têm esse conceito.

### 📵 Quando a opção fica bloqueada

Em duas situações a chave aparece **desabilitada**, com um aviso na tela:

1. **O canal faz parte de um par em Modo Híbrido** (oficial + não oficial no mesmo número). Nesse modo, a mensagem enviada pelo celular é descartada antes de ser identificada, para evitar mensagens duplicadas — então a pausa não teria efeito.
2. **A opção "Ignorar mensagens enviadas fora da plataforma" está ligada** no mesmo canal. Ela também descarta as mensagens enviadas pelo celular, e as duas opções juntas não funcionam.

> ⚠️ Nesses casos, desligue a outra opção (ou desfaça o par híbrido) para poder usar a pausa. O sistema também recusa salvar o canal com as duas opções conflitantes ligadas.

### 📱 Canal oficial precisa de coexistência

Em canal **oficial (WABA)**, a pausa só funciona se a conta **receber da Meta as cópias das mensagens enviadas pelo aplicativo** — é o recurso de **coexistência**. Sem isso, a resposta enviada pelo celular não chega ao sistema e não há como o Whazing perceber que a equipe respondeu.

> 📄 Veja [Sincronização com o WhatsApp Business (Coexistência)](api-oficial/sincronizacao-whatsapp-business-coexistencia.md) e [Modo Híbrido](modo-hibrido.md).

***

## 🧑‍💼 Exemplos práticos

**Equipe pequena, todo mundo responde pelo celular às vezes**
Ligue a opção com **"Somente pausar as automações"**. Quando alguém responder pelo celular, o robô para naquele atendimento e a equipe conduz a conversa; os demais atendimentos seguem com automação.

**Atendimento organizado por filas**
Use **"Pausar e transferir para uma fila"** e escolha, por exemplo, a fila **Suporte**. A resposta pelo celular pausa as automações e leva o atendimento para a fila certa.

**Precisa que o atendimento apareça para um atendente específico**
Use **"Pausar e marcar como 'em atendimento'"**, escolhendo a fila e o atendente responsável. O atendimento já fica em andamento e visível para essa pessoa.

***

## ❓ Dúvidas comuns

**A pausa vale para todos os canais da empresa?**
Não. A opção é configurada **canal por canal**.

**Os outros atendimentos param também?**
Não. A pausa é só no atendimento em que a equipe respondeu pelo celular.

**Se eu desligar a opção, o que acontece?**
O comportamento volta ao normal: as automações continuam respondendo normalmente, mesmo que alguém tenha respondido pelo celular.

**Preciso reiniciar a conexão depois de salvar?**
O frontend **não pede** reinício para essa opção (diferente de outras configurações do canal, que avisam "necessário reiniciar conexão").

**A opção controla o chatbot, a IA e o robô separadamente?**
Não. Uma única chave pausa as três coisas no atendimento.

***

## ⚠️ Pontos não confirmados no frontend

Os itens abaixo **não puderam ser confirmados apenas pela tela do sistema** e devem ser validados com o suporte antes de orientar um cliente:

* **Atendimento inexistente:** não está claro o que acontece se a resposta pelo celular chegar quando **não existe atendimento aberto** para aquele contato (se a pausa é registrada para o próximo atendimento ou se nada acontece).
* **"Pelo celular" x outros dispositivos:** a tela fala em "aplicativo do celular", mas o sistema identifica qualquer **mensagem enviada pela própria conta conectada**. Não foi possível confirmar se uma resposta enviada pelo **WhatsApp Web** também dispara a pausa.
* **Fim da pausa:** o texto do sistema diz "até o atendimento ser encerrado". O frontend não mostra se, ao **reabrir** um atendimento ou receber uma nova mensagem do mesmo contato, a automação volta automaticamente.
* **Filtros e ações em massa:** o botão **Reiniciar conexões** existe na mesma tela, mas o frontend não indica se ele respeita os filtros aplicados — pela descrição, ele reinicia as conexões de todos os canais.
* **Status "Outros":** a tela agrupa nesse cartão qualquer status intermediário enviado pelo sistema. A lista exata de status pode variar conforme a versão.

***

## 📚 Veja também

* [Canais Disponíveis](canais-disponiveis.md)
* [Canal Privado](canal-privado.md)
* [Bloquear Chamadas do WhatsApp](bloquear-chamadas.md)
* [Limitações e Erros da API oficial](api-oficial/limitacoes-e-erros/README.md)
* [Modo Híbrido](modo-hibrido.md)
* [Sincronização com o WhatsApp Business (Coexistência)](api-oficial/sincronizacao-whatsapp-business-coexistencia.md)
