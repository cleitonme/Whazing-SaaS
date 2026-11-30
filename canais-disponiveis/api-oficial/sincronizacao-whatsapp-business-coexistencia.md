---
icon: arrows-rotate
description: >-
  Como importar contatos e histórico de mensagens do aplicativo WhatsApp
  Business ao conectar um número em coexistência, com a janela de 24 horas.
---

# Sincronização com o WhatsApp Business (Coexistência)

Quando um número está conectado em **coexistência** com o aplicativo **WhatsApp Business**, o Whazing pode importar os **contatos** e, quando o cliente autoriza, o **histórico de mensagens** que já existia no aplicativo.

Assim, a conversa não recomeça do zero: o atendente vê o que já foi conversado antes de o número entrar no sistema.

> 💡 A conexão do canal **não depende** desta sincronização. O número funciona na API Oficial mesmo que você não importe nada.

## 📍 Onde encontrar

**Canais** → menu do canal oficial → **Sincronização do WhatsApp App** (o item aparece nos canais em coexistência).

A janela se chama **“Sincronização do WhatsApp Business App”** e explica: _\"Importa os contatos e, quando permitido, o histórico de mensagens do aplicativo WhatsApp Business deste número. A conexão do canal não depende desta sincronização.\"_

Se o número **não estiver em coexistência**, a tela avisa: _\"Este número não está em coexistência com o WhatsApp Business App.\"_

## 👥 Sincronizar contatos

* **Como funciona:** importa os contatos salvos no aplicativo WhatsApp Business.
* **Já vem ligado** por padrão e pode ser desligado a qualquer momento.
* Depois que o pedido é enviado à Meta, o interruptor **trava**: a Meta aceita **uma solicitação de contatos por conexão**. A tela informa: _\"Os contatos desta conexão já foram solicitados à Meta.\"*

## 💬 Sincronizar histórico de mensagens

* **Como funciona:** importa as **conversas individuais dos últimos 180 dias**.
* **Depende do plano** ter o recurso de importação liberado — sem isso, a opção fica bloqueada e a tela indica o motivo.
* **Depende da autorização do cliente** no aplicativo. Se ele não autorizar, o status mostra: _\"Não compartilhado pelo cliente\"_.

> ⚠️ O compartilhamento do histórico **não é garantido**: quem decide é o cliente, no aplicativo WhatsApp Business. Sem a autorização, só os contatos podem ser importados.

### A janela de 24 horas

A sincronização precisa ser **iniciada em até 24 horas** após a conclusão da conexão. Enquanto o prazo está aberto, a tela mostra: _\"Janela de sincronização: restam Xh.\"_

Passadas as 24 horas, o status vira **Janela expirada** e a mensagem explica: _\"A janela de 24h para sincronizar expirou. Para sincronizar novamente, o cliente precisa concluir o Embedded Signup outra vez.\"_

### Uma solicitação por conexão

A Meta aceita **um pedido de histórico por conexão**. Depois que o pedido é enviado:

* o interruptor de histórico **trava no estado atual**;
* a tela avisa: _\"O histórico já foi solicitado à Meta. Cada conexão permite uma única solicitação.\"_;
* para tentar de novo, é preciso **reconectar o canal** (novo Embedded Signup), pelo botão **Reconectar canal** que aparece no aviso.

## 🔄 Status que podem aparecer

| Status | O que significa |
| --- | --- |
| **Aguardando** | Ainda não houve solicitação |
| **Solicitada à Meta** | O pedido foi enviado e está em análise |
| **Importando** | As mensagens estão sendo trazidas (o percentual aparece ao lado) |
| **Concluída** | A importação terminou |
| **Não compartilhado pelo cliente** | O cliente recusou o compartilhamento |
| **Não disponível para este número** | O recurso não se aplica a este número |
| **Sem permissão na Meta** | Falta permissão para concluir a importação |
| **Janela expirada** | Passaram-se as 24 horas |
| **Bloqueado pelo plano** | O plano não libera a importação de histórico |
| **Não se aplica** | O número não está em coexistência |
| **Falhou (nova tentativa automática)** | Houve erro; o sistema tenta novamente |

## 📥 O que acontece com as mensagens importadas

* Elas entram em **conversas fechadas**.
* **Não disparam** bots, automações, integrações nem notificações — são histórico, não atendimento novo.
* A Meta **não envia o arquivo das mídias antigas**. Alguns tipos de mensagem (**enquetes, mensagens editadas, pedidos e convites de grupo**) não são suportados pela API oficial: essas mensagens entram no histórico **com um aviso no lugar do conteúdo**.

> 💡 Por isso o histórico pode ficar incompleto em relação ao que aparece no celular. É uma limitação da API, não uma falha da importação.

## 🧭 Passo a passo

1. Conecte o número em **coexistência** (veja [Configuração do WABA Incorporado](configuracao-do-waba-incorporado-coexistencia.md)).
2. Abra **Canais** → menu do canal → **Sincronização do WhatsApp App**.
3. Deixe **Sincronizar contatos** ligado (é o padrão).
4. Ligue **Sincronizar histórico de mensagens**, se o plano permitir.
5. Acompanhe o status na própria janela.
6. Se a janela de 24h expirar ou o histórico já tiver sido solicitado, use **Reconectar canal** para recomeçar o ciclo.

## ❓ Problemas comuns

**\"A opção de sincronização não aparece.\"**
Ela existe apenas para canais oficiais em **coexistência** com o WhatsApp Business.

**\"O histórico ficou bloqueado antes de eu escolher.\"**
O pedido já foi enviado à Meta nesta conexão. Só uma nova conexão (Embedded Signup) permite outro pedido.

**\"O cliente autorizou, mas poucas mensagens vieram.\"**
A importação cobre os **últimos 180 dias** e depende do que a Meta consegue entregar. Mídias antigas e tipos não suportados não são importados.

**\"As mensagens importadas abriram atendimentos.\"**
Não deveriam: elas entram em conversas fechadas e sem automações. Se isso acontecer, verifique com o suporte.

**\"Perdi a janela de 24h.\"**
Reconecte o canal para abrir uma nova janela e faça a solicitação novamente.

***

## 👣 Próximos passos

* [Configuração do WABA Incorporado (Coexistência)](configuracao-do-waba-incorporado-coexistencia.md)
* [Gerenciar o canal WABA](gerenciar-canal-waba.md)
* [Modo Híbrido](../modo-hibrido.md)
* [Importar mensagens (API Plus/WuzAPI)](../../funcionalidades/whatsapp/importar-mensagens-whatsapp.md)
