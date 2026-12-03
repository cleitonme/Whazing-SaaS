---
icon: tags
---

# Etiquetas

Esta página reúne os comandos que **criam, consultam, atualizam e excluem etiquetas** (as "tags") da empresa. É a mesma etiqueta que aparece na aba **Etiqueta** do modal do contato, dentro do sistema.

> 💡 **O que é uma etiqueta?** É um "selo" que você coloca em um ou vários contatos para organizá-los — por exemplo **Lead quente**, **Orçamento enviado** ou **Cliente VIP**. No sistema, você usa essas etiquetas para filtrar contatos e atendimentos.

Antes, pela API, só era possível **anexar etiquetas a um contato** (informando o ID da etiqueta). Agora você também pode **gerenciar as etiquetas em si**, sem precisar abrir o sistema.

***

## 🧰 Antes de começar

* **Token:** todas as chamadas usam o cabeçalho `Authorization: Bearer seu-token-aqui` — veja [Introdução e Autenticação](../introducao-e-autenticacao.md).
* **ID da etiqueta:** cada etiqueta tem um número de identificação. Você descobre esse número com `GET /tags` e depois usa em `GET`, `PUT` e `DELETE /tags/{tagId}` e também no campo `tags` do `POST /updatetag`.

### Campos de uma etiqueta

| Campo | Tipo | O que é |
|---|---|---|
| `id` | número | Identificação da etiqueta (é o valor usado em `{tagId}`) |
| `tag` | texto | **O nome da etiqueta** — é este o campo do nome |
| `color` | texto | Cor em hexadecimal, usada no painel e nas listagens |
| `isActive` | sim/não | Se a etiqueta está ativa |
| `userId` | número | Usuário que criou a etiqueta |
| `createdAt` / `updatedAt` | data e hora | Quando a etiqueta foi criada e quando foi alterada pela última vez |

> ⚠️ Esta entidade **não tem** `name` nem `description`. O nome vai no campo **`tag`**. Um campo `name` enviado no corpo é ignorado.

> ℹ️ O `tenantId` (empresa) **não aparece** na resposta: a empresa é sempre a dona do token.

***

## 📋 Resumo dos comandos

| # | Método | Endereço | Para que serve |
|---|---|---|---|
| 1 | GET | `/tags` | Listar as etiquetas da empresa |
| 2 | POST | `/tags` | Criar uma etiqueta |
| 3 | GET | `/tags/{tagId}` | Consultar uma etiqueta pelo ID |
| 4 | PUT | `/tags/{tagId}` | Atualizar (renomear, trocar a cor, ativar/desativar) |
| 5 | DELETE | `/tags/{tagId}` | Excluir a etiqueta |

***

## 1. Listar etiquetas

**Método:** GET
**Endereço:** `/tags`

Lista as etiquetas da empresa do token, **em ordem alfabética**.

### Parâmetro (opcional)

| Parâmetro | Onde vai | Obrigatório? | O que faz |
|---|---|---|---|
| `isActive` | na URL (query) | Não | `true` = só as ativas; `false` = só as inativas; sem ele vêm **todas** |

### Exemplo de chamada

```http
GET https://seudominio.com/tags?isActive=true
Authorization: Bearer seu-token-aqui
```

### Resposta (200)

```json
{
  "tags": [
    {
      "id": 19,
      "tag": "Lead quente",
      "color": "#FF8800",
      "isActive": true,
      "userId": 7,
      "createdAt": "2026-11-20T12:00:00.000Z",
      "updatedAt": "2026-11-20T12:00:00.000Z"
    },
    {
      "id": 20,
      "tag": "Orçamento enviado",
      "color": "#2E7D32",
      "isActive": true,
      "userId": 7,
      "createdAt": "2026-11-21T09:30:00.000Z",
      "updatedAt": "2026-11-21T09:30:00.000Z"
    }
  ]
}
```

| Campo da resposta | O que é |
|---|---|
| `tags` | Lista de etiquetas da empresa |
| `tags[].id` | ID da etiqueta |
| `tags[].tag` | Nome da etiqueta |
| `tags[].color` | Cor em hexadecimal |
| `tags[].isActive` | Se está ativa |
| `tags[].userId` | Quem criou |
| `tags[].createdAt` / `updatedAt` | Datas de criação e de última alteração |

> ℹ️ A listagem **não tem paginação** documentada: a resposta traz todas as etiquetas em um único objeto `tags`.

### Erros possíveis

| Código | Quando acontece |
|---|---|
| `400` | O parâmetro `isActive` não é um valor booleano válido |
| `403` | Token não informado, inválido ou que não corresponde à conexão configurada para este acesso |
| `429` | Muitas tentativas com token inválido (`ERR_TOO_MANY_ATTEMPTS`) — veja o cabeçalho `Retry-After` |

***
## 2. Criar etiqueta

**Método:** POST
**Endereço:** `/tags`

### Dados enviados (corpo)

| Campo | Tipo | Obrigatório? | O que é |
|---|---|---|---|
| `tag` | texto | ✅ Sim | Nome da etiqueta. Não pode vir vazio |
| `color` | texto | Não | Cor em hexadecimal, nos formatos `#FF8800` ou `#F80`. Sem ela, a etiqueta nasce com `#ffffff` |
| `isActive` | sim/não | Não | Sem ele, a etiqueta nasce **ativa** (`true`) |

### Exemplo de chamada

```http
POST https://seudominio.com/tags
Authorization: Bearer seu-token-aqui
Content-Type: application/json
```

```json
{
  "tag": "Lead quente",
  "color": "#FF8800",
  "isActive": true
}
```

Também é aceito enviar **só o nome**:

```json
{
  "tag": "Lead quente"
}
```

### Resposta (201)

```json
{
  "id": 19,
  "tag": "Lead quente",
  "color": "#FF8800",
  "isActive": true,
  "userId": 7,
  "createdAt": "2026-11-20T12:00:00.000Z",
  "updatedAt": "2026-11-20T12:00:00.000Z"
}
```

### Erros possíveis

| Código | Quando acontece |
|---|---|
| `400` | `tag` ausente ou em branco; `color` fora do formato hexadecimal; token sem usuário dono (`ERR_TAG_API_USER_MISSING`) |
| `403` | Token não informado, inválido ou que não corresponde à conexão configurada para este acesso |
| `409` | A empresa já tem uma etiqueta com esse nome (`ERR_TAG_ALREADY_EXISTS`) |
| `429` | Muitas tentativas com token inválido (`ERR_TOO_MANY_ATTEMPTS`) |

> ⚠️ **Nome repetido:** o nome é único por empresa e a comparação **ignora maiúsculas, acentos e espaços nas pontas**. Ou seja, `Lead Quente`, `lead quente` e `  LEAD QUENTE  ` são o mesmo nome. Nesse caso a resposta é `409` e **nada é alterado** — a etiqueta existente não é devolvida nem atualizada. Para encontrá-la, use `GET /tags`.

***

## 3. Consultar etiqueta

**Método:** GET
**Endereço:** `/tags/{tagId}`

### Parâmetro

| Parâmetro | Onde vai | Obrigatório? | O que é |
|---|---|---|---|
| `tagId` | na URL | ✅ Sim | ID da etiqueta (número inteiro positivo) |

### Exemplo de chamada

```http
GET https://seudominio.com/tags/19
Authorization: Bearer seu-token-aqui
```

### Resposta (200)

A resposta tem o **mesmo formato** de uma etiqueta da listagem/criação: `id`, `tag`, `color`, `isActive`, `userId`, `createdAt` e `updatedAt`.

> ℹ️ O OpenAPI descreve os campos desta resposta, mas **não traz um exemplo pronto** para esta rota. Por isso não reproduzimos aqui um corpo de exemplo inventado.

### Erros possíveis

| Código | Quando acontece |
|---|---|
| `400` | `tagId` inválido (informe um ID inteiro positivo) |
| `403` | Token não informado, inválido ou que não corresponde à conexão configurada para este acesso |
| `404` | A etiqueta não existe nesta empresa (`ERR_NO_TAG_FOUND`). Etiqueta de **outra empresa** também responde `404` |

***
## 4. Atualizar etiqueta

**Método:** PUT
**Endereço:** `/tags/{tagId}`

A atualização é **parcial**: você envia só os campos que deseja mudar e os campos omitidos **ficam como estão**. `tenantId` e `userId` enviados no corpo são **ignorados** — a empresa e o usuário dono da etiqueta não mudam.

### Parâmetro

| Parâmetro | Onde vai | Obrigatório? | O que é |
|---|---|---|---|
| `tagId` | na URL | ✅ Sim | ID da etiqueta |

### Dados enviados (corpo)

| Campo | Tipo | Obrigatório? | O que é |
|---|---|---|---|
| `tag` | texto | Não | Novo nome da etiqueta |
| `color` | texto | Não | Nova cor em hexadecimal |
| `isActive` | sim/não | Não | Ativa (`true`) ou inativa (`false`) |

### Exemplos de chamada

Renomear:

```http
PUT https://seudominio.com/tags/19
Authorization: Bearer seu-token-aqui
Content-Type: application/json
```

```json
{
  "tag": "Lead morno"
}
```

Desativar:

```json
{
  "isActive": false
}
```

Trocar a cor:

```json
{
  "color": "#1565C0"
}
```

### Resposta (200)

Devolve a etiqueta já atualizada, no mesmo formato da criação (`id`, `tag`, `color`, `isActive`, `userId`, `createdAt` e `updatedAt`).

> ℹ️ O OpenAPI descreve os campos desta resposta, mas **não traz um exemplo pronto** para esta rota.

### Erros possíveis

| Código | Quando acontece |
|---|---|
| `400` | `tagId` inválido; `tag` em branco; `color` fora do formato hexadecimal |
| `403` | Token não informado, inválido ou que não corresponde à conexão configurada para este acesso |
| `404` | A etiqueta não existe nesta empresa (`ERR_NO_TAG_FOUND`) |
| `409` | Outra etiqueta da empresa já usa esse nome (`ERR_TAG_ALREADY_EXISTS`) |

***

## 5. Excluir etiqueta

**Método:** DELETE
**Endereço:** `/tags/{tagId}`

Exclui a etiqueta e, junto, **os vínculos dela com os contatos**. Os contatos **continuam existindo** — eles só deixam de ter essa etiqueta.

Atendimentos não guardam etiqueta própria: eles mostram as etiquetas do contato. Por isso, quem filtrava os atendimentos por essa etiqueta **deixa de encontrá-los**.

### Parâmetro

| Parâmetro | Onde vai | Obrigatório? | O que é |
|---|---|---|---|
| `tagId` | na URL | ✅ Sim | ID da etiqueta |

### Exemplo de chamada

```http
DELETE https://seudominio.com/tags/19
Authorization: Bearer seu-token-aqui
```

### Resposta (200)

```json
{
  "deleted": true,
  "id": 19
}
```

| Campo | O que é |
|---|---|
| `deleted` | `true` quando a exclusão foi feita |
| `id` | ID da etiqueta excluída |

### Erros possíveis

| Código | Quando acontece |
|---|---|
| `400` | `tagId` inválido; ou token sem usuário dono (`ERR_TAG_API_USER_MISSING`) |
| `403` | Token não informado, inválido ou que não corresponde à conexão configurada para este acesso |
| `404` | A etiqueta não existe nesta empresa (`ERR_NO_TAG_FOUND`) — ou os vínculos com contatos não puderam ser removidos (`ERR_TAG_CONTACTS_EXISTS`) |

> ⚠️ **A exclusão não tem desfazer.** Se quiser apenas tirar a etiqueta de circulação sem perdê-la, use `PUT /tags/{tagId}` com `{ "isActive": false }`.

***
## 🔗 Ligar etiquetas aos contatos

Gerenciar a etiqueta é uma parte. A outra é **anexá-la aos contatos** — e isso continua sendo feito pelo `POST /updatetag`, descrito em [Contatos](contatos.md).

**Método:** POST
**Endereço:** `/updatetag`

### Dados enviados (corpo)

| Campo | Obrigatório? | O que é |
|---|---|---|
| `number`, `contactId` **ou** `ticketId` | Um dos três | Como localizar o contato: pelo telefone, pelo ID do contato ou pelo ID do atendimento |
| `tags` | Sim | Lista com os **IDs** das etiquetas que o contato deve ter. Envie `[]` para deixar o contato sem etiquetas |

### Exemplo

```json
{
  "contactId": 3649,
  "tags": [25, 26]
}
```

> ⚠️ **A lista substitui as etiquetas anteriores.** Se o contato tinha a etiqueta `25` e você envia `[25, 26]`, ele passa a ter exatamente essas duas. Para **remover todas** as etiquetas do contato, envie `"tags": []`.

Para saber **quais contatos têm uma etiqueta**, use `GET /contacts/tag/{tagId}` (veja [Outros](outros.md)).

> 💡 **Fluxo completo:** crie a etiqueta em `POST /tags` → guarde o `id` da resposta → use esse `id` no campo `tags` do `POST /updatetag`.

***

## 🚫 Erros mais comuns (resumo)

| Código | O que significa, em palavras simples | Onde aparece |
|---|---|---|
| `400` | "Os dados enviados estão errados" — nome vazio, cor fora do hexadecimal, ID inválido ou token sem usuário dono | Em todas as rotas desta página, conforme a tabela de cada uma |
| `403` | "Não autorizado" — token não informado, inválido ou de outra conexão | Em todas |
| `404` | "Não encontrado" — a etiqueta não existe nesta empresa | Consultar, atualizar e excluir |
| `409` | "Conflito" — já existe etiqueta com esse nome | Criar e atualizar |
| `429` | "Muitas tentativas" — excesso de chamadas com token inválido (`ERR_TOO_MANY_ATTEMPTS`); aguarde o tempo do cabeçalho `Retry-After` | Listar e criar |

***

## ❓ Dúvidas comuns

**Enviei `name` e a etiqueta ficou sem nome. Por quê?**
Porque o campo do nome é **`tag`**. `name` não existe nesta entidade e é ignorado.

**Criei uma etiqueta e recebi `409`. O que fazer?**
Já existe uma etiqueta com esse nome na empresa (a comparação ignora maiúsculas e acentos). Use `GET /tags` para encontrar a existente e reutilize o `id` dela.

**Como deixo a etiqueta "fora de uso" sem apagar?**
Use `PUT /tags/{tagId}` com `{ "isActive": false }`. A etiqueta continua existindo.

**Apaguei a etiqueta. Os contatos foram apagados também?**
Não. Os contatos continuam existindo; apenas perdem o vínculo com essa etiqueta.

**A etiqueta some dos atendimentos?**
Sim. Atendimentos exibem as etiquetas do contato, então o filtro por essa etiqueta deixa de encontrá-los.

***

## ℹ️ Divergências entre as fontes (o que precisa ser confirmado)

Ao comparar o `openapi.yaml`, o `API_modelo_postman.json` e a documentação que existia, encontramos estes pontos:

| Ponto | OpenAPI | Postman | Documentação anterior | Situação |
|---|---|---|---|---|
| Comandos de etiquetas | Tag **Etiquetas**, com 5 operações | Pasta **Etiquetas**, com 6 requisições (a listagem aparece duas vezes: com e sem `isActive`) | Não existia | **Documentado agora** nesta página |
| Exemplos de resposta | Traz exemplos para listar, criar e excluir; descreve os campos nas demais | **Não traz exemplos** de resposta | — | Exemplos desta página vieram do OpenAPI; nas rotas sem exemplo não inventamos um corpo |
| Filtro por Follow-up | `GET /contacts/followup/{id}` existe | Existe | Estava **ausente** em [Outros](outros.md) | Corrigido em [Outros](outros.md) |
| `GET /contacts/tag/{id}` | Agrupado em **Contatos** | Pasta **Contatos** | Citado em **Outros** | Mantido em Outros, com link para esta página — é só organização, a rota não muda |
| `ERR_TAG_CONTACTS_EXISTS` | Citado no `404` da exclusão | Não menciona | — | **Confirmar** com o suporte o significado exato desse erro na exclusão |
| Permissões (quem pode criar/editar/excluir) | Não informado | Não informado | — | **Não confirmado** — não documentamos suposições |
| Paginação da listagem | Não informada | Não informada | — | **Não confirmado** — a resposta documentada traz todas as etiquetas |
