---
icon: square-up-right
---

# Webhook de Integrações

## 📬 **Webhook - Integrações por Fila (N8N)**

Este modelo de dados corresponde aos webhooks configurados na aba **Integrações por Fila** da tela **Webhooks** (integrações do tipo **N8N**, vinculadas a uma fila).

A cada **nova mensagem recebida ou enviada** em um ticket que esteja na **fila vinculada** à integração, o WHAZING dispara automaticamente uma requisição `POST` para o seu endpoint configurado — respeitando os eventos marcados (**“Mensagem recebida”**, **“Mensagem enviada”**), os filtros de status (**“Mensagens de atendimentos em andamento”** e **“Mensagens de atendimentos pendentes”**) e as opções **“Incluir mensagens de grupos”** e **“Enviar mídia em base64”**.

> 💡 A aba **Fila** também tem o evento **“Alterações em grupos”** no bloco **Eventos de grupo** — ele não é uma mensagem e não depende dos filtros de status. Veja a seção própria mais abaixo.

Se desejar sugerir o envio de novos campos, abra uma **issue** no repositório!

> 💡 **Como funcionam os envios:**
> * Requisição `POST` com `Content-Type: application/json`;
> * Se um **Bearer Token / API Key** estiver configurado na integração, ele vai no cabeçalho **`X-N8N-API-KEY`**;
> * O envio ocorre com um atraso de ~3 segundos e, em caso de falha, o sistema tenta **até 3 vezes** (com 3 minutos de intervalo entre as tentativas).

> ⚠️ **Diferença em relação ao Canal:** a integração por **fila** envia **apenas eventos de mensagem**. Ela **não possui** os eventos de ciclo de vida do ticket (Novo ticket, Ticket transferido, Ticket fechado) — esses existem somente no **Webhook de Canal**.

***

## 📦 Estrutura dos Dados Enviados

> ⚠️ **Atenção:** assim como no evento de mensagem do canal, o webhook de fila **não possui o campo `Type`** — a identificação é feita pelos próprios campos (`fromMe`, `ticket.status`, etc.).

```javascript
const dataToSend = {
  messageId: message.messageId,         // ID único da mensagem
  messageBody: message.body,            // Texto da mensagem
  timestamp: message.timestamp,         // Data/hora da mensagem (timestamp UNIX)
  status: message.status,               // Status da mensagem (ex: "received", "sended")
  fromMe: message.fromMe,               // true = enviada por mim | false = recebida
  mediaType: message.mediaType,         // Tipo de mídia (ex: "image", "video", "audio", "document")
  mediaUrl: message.mediaUrl,           // URL para download da mídia (se aplicável)
  mediaBase64: mediaBase64,             // Conteúdo da mídia em base64 (somente se "Enviar mídia em base64" estiver ativado; caso contrário, null)
  isDeleted: message.isDeleted,         // true = mensagem apagada
  sendType: message.sendType,           // Tipo de envio (ex: "manual", "bot", "API")
  edited: message.edited,               // true = mensagem foi editada
  reactions: message.reactions,         // Reações associadas à mensagem (se houver)
  dataJson: message.dataJson,           // Dados brutos da mensagem (JSON)
  ticket: {                             // Informações do ticket associado
    id: ticket.id,
    status: ticket.status,
    protocol: ticket.protocol,
    queueId: ticket.queueId,
    apiConfig: ticket.apiConfig,        // Chave externa, caso configurada (ver abaixo)
    isGroup: ticket.isGroup             // true = ticket de grupo
  },
  contact: contact ? {                  // Informações do contato do ticket (remetente ou destinatário)
    id: contact.id,
    name: contact.name,
    phoneNumber: contact.number,
    profilePicUrl: contact.profilePicUrl,
    email: contact.email,
    isGroup: contact.isGroup,
    pushname: contact.pushname,
    lid: contact.lid,
    kanbanId: contact.kanbanId,
    followupId: contact.tunelId
  } : null,
  contactmessage:                       // Quem enviou a mensagem dentro de um GRUPO (somente quando o ticket é de grupo)
    contactmessage && ticket.isGroup
      ? {
          id: contactmessage.id,
          name: contactmessage.name,
          phoneNumber: contactmessage.number,
          profilePicUrl: contactmessage.profilePicUrl,
          email: contactmessage.email,
          isGroup: contactmessage.isGroup,
          pushname: contactmessage.pushname,
          lid: contactmessage.lid,
          kanbanId: contactmessage.kanbanId,
          followupId: contactmessage.tunelId
        }
      : null,
  user: user ? {                        // Informações do usuário (caso mensagem enviada manualmente)
    id: user.id,
    name: user.name,
    email: user.email
  } : null,
  whatsapp: {                           // Informações da conexão WhatsApp
    id: whatsapp.id,
    name: whatsapp.name
  }
};
```

> 💡 A estrutura acima é **a mesma** do evento de mensagem do **Webhook de Canal** — a diferença está apenas em **quando** ela é enviada: na fila, apenas para tickets que estejam na **fila vinculada** à integração, e sem os filtros de eventos de ticket.

***

## ⚙️ Como os eventos da fila filtram os envios

| Evento na tela | Regra aplicada antes de enviar |
| --- | --- |
| **Mensagem recebida** | Só envia se a mensagem foi **recebida** (`fromMe = false`). |
| **Mensagem enviada** | Só envia se a mensagem foi **enviada** (`fromMe = true`). |
| **Mensagens de atendimentos em andamento** | Só envia mensagens de tickets com status **Aberto** (`open`). |
| **Mensagens de atendimentos pendentes** | Só envia mensagens de tickets com status **Pendente** (`pending`). |
| **Incluir mensagens de grupos** | Se desligado, mensagens de **grupos** não geram envio. |
| **Enviar mídia em base64** | Se ligado, inclui o conteúdo da mídia em `mediaBase64` (quando houver mídia). |

> ⚠️ Se **“Mensagens de atendimentos em andamento”** e **“Mensagens de atendimentos pendentes”** estiverem **desligados**, nenhuma mensagem será enviada, mesmo com “Mensagem recebida”/“Mensagem enviada” ativadas.

> 💡 **“Alterações em grupos”** não entra nesta tabela: ele não filtra mensagens, e sim dispara envio quando o grupo muda. Veja a seção a seguir.

***

## 👥 Evento de alteração de grupo (aba Fila)

Na aba **Integrações por Fila**, o bloco **Eventos de grupo** tem o interruptor **“Alterações em grupos”**, que vem **desligado** por padrão.

O que a tela informa:

* **Quando dispara:** *“Quando alguém entra, sai ou vira administrador, e quando o nome, a descrição ou as regras do grupo mudam.”*
* **Descrição do bloco:** *“Disparam quando um grupo muda: entrada, saída, administrador, nome, descrição e regras. Não dependem dos filtros de status.”*
* **É um evento, não um filtro:** ele dispara envio por conta própria e não depende de “Mensagens de atendimentos em andamento”/“Mensagens de atendimentos pendentes”. Marcar só “Alterações em grupos” já é uma configuração válida (a tela não mostra aviso de configuração vazia).
* **Um interruptor só:** não existem opções separadas para entrada e para saída de membros.
* **É diferente de “Incluir mensagens de grupos”:** esse outro interruptor fica em **Filtros das mensagens** e controla apenas o envio de **mensagens** de atendimentos de grupo.

> ⚠️ **Para confirmar no backend:** a tela não mostra o formato do JSON nem o nome interno desse evento, e não informa se ele depende de “Incluir mensagens de grupos”, do tipo de canal ou de o ticket estar na fila vinculada. O termo “regras do grupo” também não é detalhado na tela.

***

## 🔑 Sobre o Campo `apiConfig`

O campo `apiConfig` é utilizado para identificar o ticket em **sistemas externos**.

Ele é preenchido automaticamente quando você informa um valor no campo `externalKey` ao criar o ticket via API.

**Exemplo de configuração:**

```json
{
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK"
}
```

Esse campo é extremamente útil para vincular o ticket a alguma operação ou registro no seu sistema próprio.

***

## 🛠️ Observações Importantes

* Os dados são enviados no formato `application/json`, via requisição `POST`;
* O token configurado (opcional) é enviado no cabeçalho **`X-N8N-API-KEY`**;
* Todos os webhooks ocorrem em tempo real (com atraso inicial de ~3s e até 3 tentativas em caso de falha);
* Esteja preparado para receber múltiplos eventos em sequência;
* Novos campos podem ser adicionados futuramente — recomendamos manter o parser do seu sistema flexível!

***

> Conecte suas mensagens, tickets e automações em tempo real com o WHAZING! 🚀
