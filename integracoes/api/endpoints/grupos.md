---
icon: people-group
---

# Grupos do WhatsApp

Página dos endpoints para **administrar grupos de WhatsApp** pela API: listar, criar, entrar por convite, editar dados, alterar permissões, gerenciar participantes e solicitações de entrada, consultar/redefinir o link de convite e sair do grupo.

> 🔐 A autenticação é igual à dos demais endpoints: token no cabeçalho `Authorization: Bearer seu-token-aqui` (veja [Introdução e Autenticação](../introducao-e-autenticacao.md)). O **canal usado é o que está amarrado ao token** — nenhuma rota pede o id do canal. Enviar `whatsappId` no corpo **não tem efeito**.

## 🧭 Antes de começar

| Assunto | O que saber |
| --- | --- |
| **Canais compatíveis** | A **escrita** de grupo funciona só nos canais `plus_whatsapp` (WhatsApp Plus) e `wuzapi_whatsapp` (Wuzapi). O canal `whatsapp` (Baileys) aparece no `GET /groups` (e no `GET /grupos`), mas devolve `400 ERR_CHANNEL_NOT_SUPPORTED_GROUPS` nas escritas e na leitura de membros. WhatsApp oficial (WABA), Instagram e Facebook não têm grupos. |
| **Precisa ser administrador** | Alterar nome, descrição, imagem e permissões, mexer em participantes, aprovar/rejeitar entradas e gerenciar o link de convite exigem que o **número conectado seja administrador do grupo**. Quando não é, a resposta é `403 ERR_GROUP_ACCOUNT_NOT_ADMIN`. |
| **Como identificar o grupo** | Nas rotas com `{groupId}` no endereço, você pode usar o `id` devolvido por `GET /groups` (`120363000000000000`) ou o JID completo (`120363000000000000@g.us`). |
| **Limites** | Nome do grupo: **1 a 25 caracteres**. Descrição: até **512 caracteres** (string vazia apaga a descrição). Imagem: só **data URL JPEG** (`data:image/jpeg;base64,...`) de no máximo **2 MiB** — URL comum de imagem não é aceita. |
| **Operações `PUT` não são atômicas** | Cada campo enviado é uma chamada ao provedor, na ordem fixa indicada em cada rota. Se a segunda falhar, a primeira já pode ter sido aplicada. Sempre leia o campo `applied` da resposta em vez de supor que tudo foi aplicado. |
| **Campos `null`** | Em geral significam **“o provedor não informou”** ou **“não foi possível confirmar”** — nunca “desligado”, “não é administrador” ou “todos deram certo”. Isso vale, por exemplo, para `isAdmin`, `isSuperAdmin`, `requestedAt`, `failed` e `participants` (quando vem como retorno de uma ação). |

## 📋 Lista de endpoints

| # | Para que serve | Método | Endereço |
|---|---|---|---|
| 1 | Listar os grupos da conexão | `GET` | `/groups` |
| 2 | Listar os grupos pela rota antiga | `GET` | `/grupos` |
| 3 | Criar um grupo | `POST` | `/groups` |
| 4 | Consultar os dados de um convite **sem entrar** | `POST` | `/groups/invite-info` |
| 5 | Entrar em um grupo pelo convite | `POST` | `/groups/join` |
| 6 | Editar nome, descrição e/ou imagem | `PUT` | `/groups/{groupId}` |
| 7 | Alterar as permissões do grupo | `PUT` | `/groups/{groupId}/permissions` |
| 8 | Listar os membros do grupo | `GET` | `/groups/{groupId}/participants` |
| 9 | Adicionar, remover, promover ou rebaixar participantes | `PUT` | `/groups/{groupId}/participants` |
| 10 | Listar quem aguarda aprovação para entrar | `GET` | `/groups/{groupId}/join-requests` |
| 11 | Aprovar ou rejeitar solicitações de entrada | `PUT` | `/groups/{groupId}/join-requests` |
| 12 | Consultar o link de convite atual | `GET` | `/groups/{groupId}/invite-link` |
| 13 | Gerar um novo link de convite | `POST` | `/groups/{groupId}/invite-link/reset` |
| 14 | Sair do grupo | `DELETE` | `/groups/{groupId}` |

> 💡 A referência técnica completa também está no arquivo **OpenAPI** (`openapi.yaml`) e na pasta **Grupos** da coleção do **Postman**.

*** 

## 1️⃣ Listar grupos

* **Método:** `GET`
* **Endereço:** `/groups`

Lista os grupos da conexão WhatsApp amarrada ao token, com o mesmo formato de resposta do antigo `GET /grupos`.

| Parâmetro (query) | Obrigatório? | O que faz |
| --- | --- | --- |
| `forceRefresh` | Opcional | `true` consulta o provedor na hora, ignorando o cache de **5 minutos**. Padrão: `false`. |

**Resposta de sucesso (`200`):** a lista pode vir **vazia**.

```json
{
  "groups": [
    {
      "name": "Grupo Exemplo",
      "id": "120363000000000000",
      "address": "120363000000000000@g.us"
    }
  ],
  "count": 1
}
```

| Campo | O que é |
| --- | --- |
| `name` | Nome do grupo |
| `id` | Id do grupo no provedor |
| `address` | Endereço do grupo no formato JID (`@g.us`) — use este valor no campo `number` para enviar mensagens ao grupo |
| `count` | Quantos grupos foram encontrados |

**Erros:** `400` (`ERR_CHANNEL_NOT_SUPPORTED_GROUPS` — canal sem suporte à listagem), `403` (`ERR_SESSION_NOT_AUTH_TOKEN` / `ERR_WAPP_NOT_INITIALIZED` — token inválido ou conexão offline), `404` (`ERR_NO_WHATSAPP_FOUND` — conexão não encontrada), `429` (limite de requisições por IP excedido), `502` (`ERR_FETCH_WAPP_GROUPS` — falha no provedor).

### Rota antiga: `GET /grupos`

Continua existindo, **não recebe parâmetros** e devolve a mesma resposta de `GET /groups` (compatível com Baileys, Plus e Wuzapi na listagem). Para criar, editar, mexer em permissões, participantes, convites ou entrar/sair, use as rotas abaixo.

*** 

## 2️⃣ Criar um grupo

* **Método:** `POST`
* **Endereço:** `/groups`

Cria um grupo na conexão amarrada ao token. O número conectado entra como **administrador**.

| Campo | Tipo | Obrigatório? | O que é |
| --- | --- | --- | --- |
| `name` | texto | ✅ Sim | Nome do grupo, de **1 a 25 caracteres** |
| `participants` | lista de textos | Opcional | Números em formato internacional só com dígitos (`5511999999999`) ou JIDs completos. Grupo só com o próprio número é válido |

```json
{
  "name": "Equipe Vendas",
  "participants": ["5511999999999", "5511888888888"]
}
```

**Resposta de sucesso (`201`):**

```json
{
  "group": {
    "id": "120363000000000000",
    "address": "120363000000000000@g.us",
    "name": "Equipe Vendas",
    "description": null,
    "participantCount": 3,
    "onlyAdminsPost": false,
    "onlyAdminsEdit": null,
    "memberAddMode": null,
    "requiresApproval": null,
    "createdAt": "2026-12-07T10:00:00Z"
  },
  "contactId": 77,
  "failed": []
}
```

| Campo | O que significa |
| --- | --- |
| `group` | Dados do grupo criado. Pode vir `null` quando o provedor não devolve o endereço do grupo |
| `contactId` | Contato do grupo já registrado na empresa, para abrir atendimento sem esperar a primeira mensagem. Vem `null` quando o provedor não devolveu o endereço — nesse caso o atendimento nasce na primeira mensagem |
| `failed` | Lista de participantes que o provedor não conseguiu incluir, em geral por privacidade do contato. **Só o canal Plus informa:** `null` significa “o provedor não informou”, nunca “todos entraram” |

> 💡 Em criar e entrar, `onlyAdminsEdit` e `memberAddMode` podem vir `null` porque o provedor não os informa nessa resposta.

**Erros:** `400` (nome ausente/acima de 25 caracteres ou canal sem suporte: `ERR_CHANNEL_NOT_SUPPORTED_GROUPS` / `ERR_GROUP_ACTION_NOT_SUPPORTED` / `ERR_NO_WHATSAPP_TOKEN`), `403` (token inválido), `404` (conexão não encontrada), `429` (limite por IP), `502` (`ERR_UPDATE_WAPP_GROUP` — falha na criação no provedor).

*** 

## 3️⃣ Consultar os dados de um convite (sem entrar)

* **Método:** `POST`
* **Endereço:** `/groups/invite-info`

Consulta **nome, descrição e tamanho** do grupo de um convite, **sem entrar nele**. Serve para decidir antes de chamar `POST /groups/join`. Não altera nada.

| Campo | Tipo | Obrigatório? | O que é |
| --- | --- | --- | --- |
| `inviteCode` | texto | ✅ Sim | Link completo do convite ou só o código. Ex.: `https://chat.whatsapp.com/AbCdEfGhIjKl` |

```json
{
  "inviteCode": "https://chat.whatsapp.com/AbCdEfGhIjKl"
}
```

**Resposta de sucesso (`200`):**

```json
{
  "group": {
    "id": "120363000000000000",
    "address": "120363000000000000@g.us",
    "name": "Grupo Exemplo",
    "description": "Regras do grupo",
    "participantCount": 42,
    "onlyAdminsPost": false,
    "onlyAdminsEdit": null,
    "memberAddMode": null,
    "requiresApproval": true,
    "createdAt": null
  }
}
```

**Erros:** `400` (convite inválido ou canal sem suporte), `403` (token inválido), `404` (conexão não encontrada), `429` (limite por IP), `502` (`ERR_UPDATE_WAPP_GROUP` — convite expirado ou revogado).

*** 

## 4️⃣ Entrar em um grupo

* **Método:** `POST`
* **Endereço:** `/groups/join`

Entra no grupo pelo convite.

| Campo | Tipo | Obrigatório? | O que é |
| --- | --- | --- | --- |
| `inviteCode` | texto | ✅ Sim | Link completo (`https://chat.whatsapp.com/<código>`, inclusive o formato antigo com `/invite/`) ou só o código |

* Query string e trecho após `#` colados junto ao link são descartados; só o código vai para o provedor.
* Link malformado é recusado com `400` **antes** de qualquer chamada ao provedor.

```json
{
  "inviteCode": "AbCdEfGhIjKl"
}
```

**Resposta de sucesso (`200`):**

```json
{
  "group": {
    "id": "120363000000000000",
    "address": "120363000000000000@g.us",
    "name": "Grupo Exemplo",
    "description": "Regras do grupo",
    "participantCount": 42,
    "onlyAdminsPost": false,
    "onlyAdminsEdit": null,
    "memberAddMode": null,
    "requiresApproval": false,
    "createdAt": "2026-12-07T10:00:00Z"
  },
  "contactId": 88
}
```

> ⚠️ Quando o grupo exige aprovação de administrador (`requiresApproval: true`), a chamada devolve `200`, mas a entrada fica **pendente**: o número só passa a participar depois que um administrador aprovar.

**Erros:** `400` (convite inválido — no Postman aparece a mensagem `O link de convite do grupo é inválido` — ou canal sem suporte), `403` (token inválido), `404` (conexão não encontrada), `429` (limite por IP), `502` (`ERR_UPDATE_WAPP_GROUP` — convite expirado, revogado ou grupo cheio).

> ⚠️ **Para revisão:** a descrição desta rota no OpenAPI diz “não existe endpoint de sair do grupo na API externa”, mas a mesma especificação e o Postman têm `DELETE /groups/{groupId}` (“Sair do grupo”, item 14). Veja as observações finais.

*** 

## 5️⃣ Editar o grupo (nome, descrição e imagem)

* **Método:** `PUT`
* **Endereço:** `/groups/{groupId}`

Altera nome, descrição e/ou imagem. Envie **pelo menos um** campo; campo ausente não é alterado.

| Campo | Tipo | Obrigatório? | O que é |
| --- | --- | --- | --- |
| `name` | texto | Pelo menos um dos três | Novo nome, até **25 caracteres** |
| `description` | texto | Pelo menos um dos três | Nova descrição, até **512 caracteres**. `""` (vazio) apaga a descrição |
| `image` | texto | Pelo menos um dos três | Imagem como **data URL JPEG** (`data:image/jpeg;base64,...`), no máximo **2 MiB**. URL de imagem não serve |

```json
{
  "name": "Equipe Vendas",
  "description": "Combinados e metas do time."
}
```

**Ordem de aplicação:** `name` → `description` → `image`. A operação **não é atômica**: se uma falhar, as anteriores já podem ter sido aplicadas.

**Resposta de sucesso (`200`):**

```json
{
  "applied": ["name", "description"],
  "group": {
    "id": "120363000000000000",
    "address": "120363000000000000@g.us",
    "name": "Equipe Vendas",
    "description": "Combinados e metas do time.",
    "participantCount": 3,
    "onlyAdminsPost": false,
    "onlyAdminsEdit": true,
    "memberAddMode": "admin_add",
    "requiresApproval": false,
    "createdAt": null
  }
}
```

| Campo | O que significa |
| --- | --- |
| `applied` | Lista dos campos que **realmente** foram aplicados, na ordem em que foram aplicados |
| `group` | Estado do grupo relido no provedor depois das alterações. Vem `null` quando essa releitura falha — o que está em `applied` continua valendo |

> 💡 `group.createdAt` não vem preenchido aqui (o provedor não devolve essa data na leitura do grupo).

**Erros:** `400` (nenhum campo informado, nome/descrição/imagem fora dos limites, grupo não informado ou canal sem suporte), `403` (token inválido **ou** o número conectado não é administrador: `ERR_GROUP_ACCOUNT_NOT_ADMIN`), `404` (conexão não encontrada), `429` (limite por IP), `502` (falha no provedor).

*** 

## 6️⃣ Alterar permissões do grupo

* **Método:** `PUT`
* **Endereço:** `/groups/{groupId}/permissions`

Altera quem pode publicar, quem pode editar os dados do grupo, quem pode adicionar participantes e se a entrada depende de aprovação. Envie **pelo menos um** campo.

| Campo | Tipo | O que faz |
| --- | --- | --- |
| `announce` | booleano | `true` = só administradores **enviam mensagens** no grupo |
| `locked` | booleano | `true` = só administradores **alteram os dados** do grupo |
| `memberAddMode` | texto | Quem pode adicionar participantes: `admin_add` (só administradores) ou `all_member_add` (qualquer membro) |
| `joinApproval` | booleano | `true` = novos participantes precisam de aprovação de um administrador |

> 💡 `announce` e `locked` são permissões **distintas**: uma nunca é deduzida da outra.

```json
{
  "announce": true,
  "joinApproval": true
}
```

**Ordem de aplicação:** `announce` → `locked` → `memberAddMode` → `joinApproval`. A operação **não é atômica**: confira `applied`.

**Resposta de sucesso (`200`):**

```json
{
  "applied": ["announce", "joinApproval"],
  "group": {
    "id": "120363000000000000",
    "address": "120363000000000000@g.us",
    "name": "Equipe Vendas",
    "description": "Combinados e metas do time.",
    "participantCount": 3,
    "onlyAdminsPost": true,
    "onlyAdminsEdit": true,
    "memberAddMode": "admin_add",
    "requiresApproval": true,
    "createdAt": null
  }
}
```

**Erros:** `400` (nenhum campo informado, `memberAddMode` fora de `admin_add`/`all_member_add`, grupo não informado ou canal sem suporte), `403` (token inválido **ou** número conectado não é administrador), `404` (conexão não encontrada), `429` (limite por IP), `502` (falha no provedor).

*** 

## 7️⃣ Listar os membros do grupo

* **Método:** `GET`
* **Endereço:** `/groups/{groupId}/participants`

Lista os participantes com o nome salvo na empresa (quando houver) e quem é administrador.

| Parâmetro (query) | Obrigatório? | O que faz |
| --- | --- | --- |
| `forceRefresh` | Opcional | `true` consulta o provedor na hora, ignorando o cache de **10 minutos**. Padrão: `false`. Uma promoção feita no celular não invalida o cache |

**Resposta de sucesso (`200`):**

```json
{
  "participants": [
    {
      "key": "5511999999999@s.whatsapp.net",
      "jid": "5511999999999@s.whatsapp.net",
      "lid": null,
      "phonenumber": "5511999999999",
      "name": "Maria Silva",
      "isAdmin": true,
      "isSuperAdmin": true
    }
  ],
  "count": 1,
  "self": {
    "isParticipant": true,
    "isAdmin": true,
    "isSuperAdmin": false,
    "canSend": true
  },
  "group": {
    "id": "120363000000000000",
    "address": "120363000000000000@g.us",
    "name": "Equipe Vendas",
    "description": "Combinados e metas do time.",
    "participantCount": 2,
    "onlyAdminsPost": false,
    "onlyAdminsEdit": true,
    "memberAddMode": "admin_add",
    "requiresApproval": false,
    "createdAt": null
  }
}
```

| Campo | O que significa |
| --- | --- |
| `key` | Identificador de cruzamento do participante — use como chave estável na sua integração |
| `jid` / `lid` | Identificadores como o provedor informou (`lid` só com dígitos, sem `@lid`) |
| `phonenumber` | Só dígitos. Pode vir `null` em grupo com endereçamento por LID |
| `name` | Nome do contato salvo na empresa; se não houver, o nome exibido pelo provedor; se não houver nenhum, vem vazio |
| `isAdmin` | `true`/`false`/`null` (`null` = não foi possível confirmar) |
| `isSuperAdmin` | `null` quando o provedor não informa (caso do `plus_whatsapp`); nunca é rebaixado para `false` |
| `self` | Permissão da **própria conexão** no grupo. `null` em qualquer campo = “não foi possível confirmar”, nunca “não”. `canSend: false` acontece em grupo só-admins quando a conexão não é administradora |
| `group` | Dados do grupo |

**Erros:** `400` (grupo não informado ou canal sem suporte à leitura de grupo — **o canal `whatsapp`/Baileys entra aqui**), `403` (token inválido), `404` (conexão não encontrada), `429` (limite por IP), `502` (`ERR_FETCH_WAPP_GROUP_INFO`).

*** 

## 8️⃣ Alterar participantes

* **Método:** `PUT`
* **Endereço:** `/groups/{groupId}/participants`

Adiciona, remove, promove a administrador ou rebaixa participantes. **Uma ação por requisição**, aplicada a toda a lista.

| Campo | Tipo | Obrigatório? | O que é |
| --- | --- | --- | --- |
| `action` | texto | ✅ Sim | `add` (adicionar), `remove` (remover), `promote` (promover a administrador) ou `demote` (rebaixar) |
| `participants` | lista de textos | ✅ Sim | Pelo menos 1 item. Números em formato internacional só com dígitos ou JIDs completos. Lista vazia é recusada com `400` |

```json
{
  "action": "add",
  "participants": ["5511999999999", "5511888888888"]
}
```

**Resposta de sucesso (`200`):**

```json
{
  "action": "add",
  "participants": [
    {
      "jid": "5511999999999@s.whatsapp.net",
      "ok": true,
      "errorCode": 0,
      "inviteCode": null
    },
    {
      "jid": "5511888888888@s.whatsapp.net",
      "ok": false,
      "errorCode": 403,
      "inviteCode": "AbCdEfGhIjKl"
    }
  ]
}
```

| Campo | O que significa |
| --- | --- |
| `action` | A ação que você enviou, repetida na resposta |
| `participants` | Retorno **por participante**. Só o canal Plus informa; quando vem `null`, significa “o provedor não detalhou”, nunca “todos deram certo” |
| `ok` | Só a confirmação explícita do provedor é sucesso; campo ausente não é tratado como sucesso |
| `errorCode` | `0` é sucesso; `403` é bloqueio pela privacidade do contato |
| `inviteCode` | Quando a adição é barrada por privacidade, o provedor devolve este código de convite individual para você convidar a pessoa em conversa privada |

**Erros:** `400` (`action` inválida, lista vazia, grupo não informado ou canal sem suporte), `403` (token inválido **ou** número conectado não é administrador), `404` (conexão não encontrada), `429` (limite por IP), `502` (falha no provedor).

> 💡 O Postman traz exemplos prontos para `add` e `promote`; para `remove` e `demote`, use a mesma rota trocando o valor de `action`.

*** 

## 🔟 Listar quem aguarda aprovação

* **Método:** `GET`
* **Endereço:** `/groups/{groupId}/join-requests`

Lista as solicitações **pendentes** de entrada no grupo — quem pediu para entrar e ainda não foi aprovado nem rejeitado. Só existem pedidos quando o grupo tem `requiresApproval: true`. Exige que o número conectado seja **administrador** do grupo.

**Resposta de sucesso (`200`):**

```json
{
  "requests": [
    {
      "jid": "5511777777777@s.whatsapp.net",
      "lid": null,
      "phonenumber": "5511777777777",
      "name": "Pedro Souza",
      "profilePicUrl": "https://pps.whatsapp.net/v/t61.0-24/...",
      "requestedAt": "2026-12-07T09:30:00Z"
    }
  ],
  "count": 1
}
```

| Campo | O que significa |
| --- | --- |
| `jid` | Identificador **como o provedor devolveu**. É este valor que volta em `PUT /groups/{groupId}/join-requests` — não normalize o número antes de decidir |
| `lid` | Identificador LID, quando existir |
| `phonenumber` | Número só com dígitos, quando resolvido |
| `name` | Nome resolvido em melhor esforço; vem vazio quando não foi possível |
| `profilePicUrl` | Foto de perfil, quando resolvida |
| `requestedAt` | Data do pedido, quando o provedor informa. Vem `null` no canal Plus (`plus_whatsapp`), que não informa a data do pedido |

> 💡 Nome e foto são buscados em melhor esforço. Pedido sem identidade resolvida aparece com `name` vazio — o identificador em `jid` continua servindo para aprovar ou rejeitar.

**Erros:** `400` (grupo não informado, canal sem suporte ou conexão sem token), `403` (token inválido **ou** número conectado não é administrador), `404` (conexão não encontrada), `429` (limite por IP), `502` (`ERR_LIST_GROUP_JOIN_REQUESTS`).

*** 

## 1️⃣1️⃣ Aprovar ou rejeitar solicitações de entrada

* **Método:** `PUT`
* **Endereço:** `/groups/{groupId}/join-requests`

Decide solicitações pendentes. **Uma decisão por requisição**, aplicada a toda a lista. Exige que o número conectado seja **administrador** do grupo.

| Campo | Tipo | Obrigatório? | O que é |
| --- | --- | --- | --- |
| `action` | texto | ✅ Sim | `approve` (aprovar) ou `reject` (rejeitar) |
| `participants` | lista de textos | ✅ Sim | Pelo menos 1 item, com os identificadores **como a listagem devolveu** (campo `jid` de cada pedido) |

```json
{
  "action": "approve",
  "participants": ["5511777777777@s.whatsapp.net"]
}
```

> ⚠️ **Rejeitar descarta o pedido:** a pessoa precisa solicitar entrada de novo. Não é desfazível.

**Resposta de sucesso (`200`):**

```json
{
  "action": "approve",
  "participants": [
    {
      "jid": "5511777777777@s.whatsapp.net",
      "ok": true,
      "errorCode": 0,
      "inviteCode": null
    }
  ]
}
```

A resposta segue o mesmo formato da ação em participantes (`participants` só é detalhado no canal Plus; `null` significa “o provedor não detalhou”).

**Erros:** `400` (`action` fora de `approve`/`reject`, lista vazia, grupo não informado ou canal sem suporte), `403` (token inválido **ou** número conectado não é administrador), `404` (conexão não encontrada), `429` (limite por IP), `502` (falha no provedor).

*** 

## 1️⃣2️⃣ Consultar o link de convite

* **Método:** `GET`
* **Endereço:** `/groups/{groupId}/invite-link`

Devolve o link de convite atual do grupo. **Consultar não invalida o link anterior** — para isso existe a rota de redefinir. Exige que o número conectado seja administrador do grupo.

**Resposta de sucesso (`200`):**

```json
{
  "inviteLink": "https://chat.whatsapp.com/AbCdEfGhIjKl"
}
```

`inviteLink` vem `null` quando o provedor não devolveu o link.

> ⚠️ **Trate a resposta como credencial:** o link dá entrada no grupo a qualquer pessoa que o receba. Não registre em log nem repasse fora do fluxo pretendido.

**Erros:** `400` (grupo não informado ou canal sem suporte), `403` (token inválido **ou** número conectado não é administrador), `404` (conexão não encontrada), `429` (limite por IP), `502` (falha no provedor).

*** 

## 1️⃣3️⃣ Redefinir o link de convite

* **Método:** `POST`
* **Endereço:** `/groups/{groupId}/invite-link/reset`

Gera um **link novo** e **invalida o anterior**: quem tiver o link antigo deixa de conseguir entrar. Não é desfazível. Exige que o número conectado seja administrador do grupo.

Não envia corpo.

**Resposta de sucesso (`200`):**

```json
{
  "inviteLink": "https://chat.whatsapp.com/NovoCodigo123"
}
```

**Erros:** `400` (grupo não informado ou canal sem suporte), `403` (token inválido **ou** número conectado não é administrador), `404` (conexão não encontrada), `429` (limite por IP), `502` (falha no provedor).

*** 

## 1️⃣4️⃣ Sair do grupo

* **Método:** `DELETE`
* **Endereço:** `/groups/{groupId}`

Remove a conexão do grupo.

> ⚠️ **Irreversível por esta API:** não existe rota que desfaça a saída. Para voltar, é preciso um convite novo (`POST /groups/join`). Sair **não apaga** o grupo nem os atendimentos já abertos dele — o grupo apenas deixa de aparecer em `GET /groups`.

**Resposta de sucesso (`200`):**

```json
{
  "left": true,
  "id": "120363000000000000"
}
```

| Campo | O que significa |
| --- | --- |
| `left` | `true` quando a saída foi concluída |
| `id` | O `groupId` como foi recebido no caminho |

**Erros:** `400` (grupo não informado ou canal sem suporte), `403` (token inválido), `404` (conexão não encontrada), `429` (limite por IP), `502` (falha no provedor).

*** 

## ⚠️ Observações para revisão (divergências e lacunas)

* **Contradição sobre sair do grupo:** a descrição de `POST /groups/join` no `openapi.yaml` diz que “não existe endpoint de sair do grupo na API externa”, mas a mesma especificação e o Postman têm `DELETE /groups/{groupId}` (“Sair do grupo”). Esta página documenta a saída pela rota `DELETE`; a frase da descrição de `join` precisa ser corrigida.
* **Postman sem exemplos de `remove` e `demote`:** a pasta **Grupos** do Postman traz exemplos de corpo para `add` e `promote`; `remove` e `demote` só aparecem na descrição e no schema do OpenAPI. Vários itens também estão sem respostas salvas no Postman.
* **Variável `groupId` vazia:** no Postman, `groupId` é uma variável sem valor — preencha com o `id` ou o JID completo antes de testar as rotas com `{groupId}`.
* **Baileys (`whatsapp`):** a listagem `GET /grupos` (e `GET /groups`) funciona no Baileys, mas as escritas e a leitura de membros devolvem `400 ERR_CHANNEL_NOT_SUPPORTED_GROUPS`.
* **`429`:** aparece nas rotas `/groups` do OpenAPI como “limite de requisições por IP da API externa excedido”, mas não está listado nos erros de `GET /grupos` nem na tabela de erros da introdução (que foi atualizada com esta página).
* **Retornos que só o canal Plus detalha:** `failed` (na criação) e `participants` (nas ações de participantes e solicitações). `null` significa “não informado”, nunca “todos deram certo”.
* **Campos que podem vir `null`:** `isAdmin`, `isSuperAdmin`, `self.*`, `requestedAt` (sempre no Plus), `group` (na releitura após `PUT`) e `inviteLink`. Trate como “não foi possível confirmar/não informado”, não como “não”.

*** 

## 👣 Veja também

* [Mensagens](mensagens.md) — envio para grupos usando o `address` no campo `number`
* [Agendamentos](agendamentos.md) — agendamento para grupos (o grupo precisa existir como contato)
* [Outros](outros.md) — rota antiga `GET /grupos`
* [Introdução e Autenticação](../introducao-e-autenticacao.md)
* [Endpoints](README.md)
