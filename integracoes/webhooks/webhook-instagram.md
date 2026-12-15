---
icon: instagram
---

# Webhook de Comentários do Instagram

Página da aba **Comentários do Instagram** da tela **Automação e Integrações → Webhooks/N8N**. Ela avisa outro sistema quando chega um **comentário novo** em uma publicação do seu perfil do Instagram.

> 🔐 A página fica disponível para perfis **Admin** e **Supervisor** e depende do recurso **Webhooks** estar liberado no plano. A tela também pode ser aberta direto pela aba do Instagram usando o atalho da tela de automação de comentários.

## 📍 Onde configurar

1. Acesse **Automação e Integrações → Webhooks/N8N**.
2. Abra a aba **Comentários do Instagram**.
3. Clique em **Novo Webhook**.
4. Preencha o formulário, salve e teste.

No topo da aba aparece a explicação:

> *“Cada comentário novo no Instagram é enviado para a URL que você informar. Pela integração você também pode responder ao comentário ou enviar uma mensagem privada.”*

Em **Ver o que é enviado e o que dá para fazer**, a tela mostra um exemplo resumido do conteúdo enviado, os endereços de resposta da API e a regra de mensagem privada. Para o formato completo do evento, veja [Instagram na API](../api/endpoints/instagram.md).

## ⚙️ Campos do formulário

| Campo / Opção | O que faz |
| --- | --- |
| **Integração Ativada** | Liga ou desliga o envio de eventos desta integração. No formulário novo, já começa ligada |
| **Nome da integração** | Nome para identificar na lista. Obrigatório — se ficar vazio, a tela mostra “Informe um nome para a integração” |
| **URL do Webhook/N8N** | Endereço que receberá os eventos. Obrigatório e precisa ser uma URL válida — se ficar vazia: “Informe a URL do webhook”; se estiver malformada: “URL inválida” |
| **Canais do Instagram** | Opcional. Deixe em branco para receber comentários de **todos os canais do Instagram**. A lista mostra apenas canais do tipo `instagram` e `hub_instagram` |
| **Eventos** | Lista de interruptores com os eventos que devem ser enviados (veja abaixo) |
| **Mostrar configurações avançadas** | Abre a seção de autenticação |
| **Bearer Token / API Key** | Token opcional. Deixe em branco se o destino não exigir autenticação. Na edição, se já houver token salvo, a dica mostra “Há um token salvo. Deixe em branco para mantê-lo.” A tela informa que o token vai no cabeçalho **`X-N8N-API-KEY`** (padrão do N8N, não é `Authorization: Bearer`) |
| **Salvar** | Cria ou atualiza o webhook |
| **Testar integração** | Envia uma requisição de teste real pelo servidor. Fica liberado **somente depois de salvar**; com o webhook ainda não salvo, a dica é “Salve o webhook antes de enviar o teste.” |

> 💡 Ao criar um webhook novo, o único evento disponível já vem marcado. Se o canal escolhido em **Canais do Instagram** ficar em branco, a lista mostra **Todos os canais do Instagram**.

## 🔔 Eventos disponíveis

A aba **Comentários do Instagram** tem **1 opção**:

| Evento na tela | Nome enviado no evento | O que dispara |
| --- | --- | --- |
| **Novo comentário no Instagram** | `instagram.comment.created` | *“Quando alguém comenta em uma publicação do seu perfil.”* |

> 💡 Na lista de webhooks, os eventos ficam no formato do nome enviado no evento (`instagram.comment.created`). Para ver os campos completos do corpo enviado, consulte [Instagram na API](../api/endpoints/instagram.md).

### Exemplo de conteúdo mostrado na tela

A tela exibe este exemplo resumido em **Ver o que é enviado e o que dá para fazer**:

```json
{
  "event": "instagram.comment.created",
  "comment": { "id": "9000000000000002", "text": "Top", "isTopLevel": true },
  "from": { "id": "9000000000000001", "username": "perfil.exemplo" },
  "media": { "id": "9000000000000003", "mediaProductType": "REELS" },
  "ticket": { "id": 91, "status": "pending" },
  "privateReply": { "available": true, "used": false, "expiresAt": "..." },
  "automation": { "commentReply": "ai", "directReply": "off" },
  "raw": { "object": "instagram", "entry": [ ... ] }
}
```

A tela também lembra a regra do Instagram:

> *“O Instagram permite uma única mensagem privada por comentário, até 7 dias depois dele. Para continuar a conversa a pessoa precisa responder: é a resposta dela que abre a janela de 24 horas.”*

Para responder ao comentário ou enviar a mensagem privada, use os endpoints da [página do Instagram na API](../api/endpoints/instagram.md).

## 🧪 Como o teste funciona

O **Testar integração** desta aba usa a **configuração já salva** (URL e token), porque o token salvo não volta para o navegador. Por isso, só fica disponível depois de salvar.

O resultado mostra:

* **Requisição enviada com sucesso** ou **Falha ao enviar requisição**;
* **Status HTTP** e **Duração** em milissegundos;
* mensagem de erro, quando houver;
* o aviso: *“Teste real feito pelo servidor, com o mesmo cabeçalho de autenticação usado nos envios de produção.”*
* o aviso: *“O corpo enviado é um exemplo no mesmo formato do evento real, com o campo extra `"test": true`. Use esse campo no seu fluxo para descartar o teste, senão ele será tratado como um evento de verdade.”*

> 💡 O teste não cria comentário nem altera nada no Instagram. Ele só confirma que a URL responde.

## 🗂️ Lista de webhooks e “Últimos envios”

Cada webhook aparece em um card com o nome, o status **Ativo** ou **Inativo** (conforme **Integração Ativada**), o endereço e o resumo dos canais (**Todos os canais do Instagram** ou a quantidade escolhida).

Ações de cada card:

* 🕘 **Últimos envios** — abre o histórico com evento, data/hora, número da tentativa, status HTTP e mensagem de erro, quando houver. Sem envios, mostra **“Nenhum envio registrado ainda.”**
* ✏️ **Editar** — abre o mesmo formulário para alterar nome, URL, canais, eventos e token.
* 🗑️ **Excluir** — remove o webhook depois da confirmação.

## ⚠️ Observações para revisão

* **Cabeçalho do token:** o formulário informa `X-N8N-API-KEY` para todos os escopos, mas a página [Instagram na API](../api/endpoints/instagram.md) lista `Authorization: Bearer <token>` e `X-N8N-API-KEY`. Confirme no backend qual é o comportamento real.
* **Corpo exato do teste:** a tela não mostra o JSON completo enviado no teste, só informa que é um exemplo no mesmo formato do evento real com `"test": true`. O comentário do código do frontend cita um evento de exemplo `instagram.comment.test`; o corpo exato precisa ser confirmado no backend.
* **Nome interno na lista de logs:** a lista mostra o campo de evento devolvido pelo servidor; o nome `instagram.comment.created` está confirmado no seletor de eventos e na página da API.
