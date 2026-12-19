---
icon: key-skeleton-left-right
---

# Gerenciamento de Tokens Plus

O **Gerenciamento de Tokens Plus** foi criado para clientes que adquiriram **tokens avulsos ou pacotes de tokens** e precisam administrá-los de forma prática dentro do sistema.

O objetivo é permitir que os tokens sejam **atribuídos automaticamente aos canais**, tanto ao **cadastrar novos canais** quanto ao **migrar entre APIs**, tornando todo o processo **transparente e simples** no dia a dia.

Também é possível **importar tokens**, **validar** se cada token funciona e **identificar** quais estão em uso, disponíveis ou com problema.

> 🧭 **Faz parte do Gerenciador API Plus.** Veja também [Gerenciador API Plus](gerenciador-api-plus.md) e [Geração Automática de Token](geracao-automatica-token.md).

***

## 📍 Onde encontrar essa opção?

Essa funcionalidade está disponível no **Painel SaaS → WhatsApp Plus** (card "WhatsApp Plus" — "Configure canais WhatsApp Plus (UazAPI + Token)").

> ⚠️ O Gerenciamento de Tokens Plus **não aparece quando a chave UAZAPI está ligada** (modo servidor próprio). Nesse modo, os tokens são gerados automaticamente no seu servidor Uazapi — veja [Geração Automática de Token](geracao-automatica-token.md).

***

## 📋 O que aparece na tela

O card **Gerenciamento de Tokens Plus** traz:

* a chave **Atribuição Automática de Tokens**;
* os botões **Adicionar Token**, **Importar tokens**, **Validar selecionados** e **Excluir selecionados**;
* filtros por **Token** e por **Status**;
* a tabela de tokens, com seleção por caixa de marcação.

### Atribuição automática de tokens

A chave **Atribuição Automática de Tokens** tem o texto:

> "Quando ativado, o sistema atribuirá automaticamente um token disponível ao cadastrar novos canais Plus. Se não houver tokens disponíveis, será exibido um erro."

### Tabela de tokens

| Coluna | O que mostra |
| --- | --- |
| **Empresa:** | A empresa dona do canal que usa o token (ou "-" quando não está em uso). |
| **Token** | O token **mascarado** (só os últimos dígitos aparecem). Use o ícone de **olho** para mostrar/esconder e o ícone de **copiar** para copiar o token. |
| **Servidor** | O servidor Plus do token (ex.: Server 6). |
| **Status** | **Em uso** (laranja) ou **Disponível** (verde). |
| **Validação** | Resultado da última validação: **Válido**, **Inválido**, **Instância não encontrada**, **Servidor não mapeado** ou **Não verificado**. Abaixo aparece a data e a hora da última validação, quando houver. |
| **Conexão** | Situação da conexão informada pelo servidor (`CONNECTED`, etc.), quando disponível. |
| **Telefone** | Número da instância, quando o servidor informa. |
| **Ações** | **Validar este token**, **Editar** e **Deletar**. |

### Filtros

* **Filtrar por Token:** busca pelo token.
* **Filtrar por Status:** **Todos**, **Em uso** ou **Disponível**.

***

## ⚙️ Como cadastrar um token manualmente

1. Clique em **Adicionar Token**.
2. Preencha o **Token**.
3. Selecione o **Servidor**:
   * **Free**;
   * **Server 1** até **Server 8**;
   * **Server alternativo**.
4. Se quiser, clique em **Testar token** antes de salvar.
5. Clique em **Salvar**.

O token e o servidor são obrigatórios.

### Testar o token antes de salvar

O botão **Testar token** consulta o servidor escolhido sem gravar nada. O resultado aparece em um aviso colorido, com a mensagem e, quando o servidor informa, a **Conexão** e o **Telefone**.

| Resultado | O que significa |
| --- | --- |
| **Token válido** (verde) | O servidor aceitou o token. |
| **Token inválido** ou **Instância não encontrada** (vermelho) | O servidor recusou o token ou não achou instância com ele. |
| **Servidor não mapeado** ou **sem resposta do servidor** (laranja) | Não foi possível validar agora. |

### Editar um token

No ícone de lápis abre a edição do token. Quando o token está **em uso**, o campo **Em uso** aparece com a chave e a tela mostra a **Empresa** que o utiliza.

> ⚠️ A tela exibe a dica **"Token em uso não pode ser deletado ou alterado"** ao passar o mouse nos botões de editar e deletar. Não foi possível confirmar pelo frontend como o sistema bloqueia a alteração de um token em uso; trate tokens em uso com cuidado.

***

## 📥 Importar tokens (planilha ou copiar e colar)

O botão **Importar tokens** abre uma janela para trazer vários tokens de uma vez. O texto da tela explica:

> "Envie um arquivo CSV (separado por ponto e vírgula) ou cole as linhas no formato servidor + token. Tokens já cadastrados são apenas ignorados, nunca apagados ou substituídos."

Você pode:

* escolher um **arquivo CSV ou TXT** (`.csv` ou `.txt`); ou
* **colar as linhas** no campo **Linhas para importar**.

### Formatos aceitos

O sistema reconhece o formato pelas linhas. A prévia na tela mostra **as primeiras linhas como serão lidas**, com o servidor e o token de cada uma.

#### 1. CSV com ponto e vírgula (com ou sem cabeçalho)

É o formato oferecido pelo **Gestor**. Com cabeçalho, as colunas seguem esta ordem:

```csv
servidor;status;token;criado_em;ultima_sincronizacao
server 6;disconnected;c1362cdb-3d3a-4d14-aaaa-c79fed99e39d;2026-09-08 10:05:10;2026-12-16 01:45:16
server 4;connected;b36f9a45-e6db-4bbb-bbbb-5479cb7ddfd7;2026-09-08 10:05:10;2026-12-16 01:45:16
```

* A tela identifica o cabeçalho (linha com **servidor/server** e **token**) e usa os nomes das colunas para achar o servidor e o token.
* Sem cabeçalho, a ordem considerada é **servidor;status;token** (o restante é ignorado).
* A coluna **status** do arquivo é lida apenas para informação. Ela **não** é usada como prova de que o token está válido ou conectado — quem diz isso é a validação feita depois.

#### 2. Lista simples: servidor + token

Cada linha tem o **servidor** e depois o **token**, separados por **tabulação** ou **espaços**:

```text
server 6	c1362cdb-3d3a-4d14-aaaa-c79fed99e39d
server 4	b36f9a45-e6db-4bbb-bbbb-5479cb7ddfd7
```

* O token é sempre o **último campo** da linha. O que vem antes é o nome do servidor, que pode ter espaço (ex.: `server 6`).
* O nome do servidor é normalizado: **"server 6"**, **"SERVER 6"** e **"server6"** valem como **server6**.

### Regras de leitura

* Linhas vazias são ignoradas.
* O token não pode ter espaço no meio e precisa ter **pelo menos 10 caracteres**.
* A linha precisa ter servidor e token.
* Tokens repetidos dentro do mesmo arquivo são ignorados a partir da segunda vez (a primeira linha é mantida).
* Tokens que já existem no sistema são **ignorados** — nunca são apagados ou substituídos.
* Linhas com problema aparecem em **"Ver linhas com erro"**, com o número da linha e o motivo.

### Validar depois de importar

A opção **"Validar os tokens depois de importar"** já vem ligada. Quando a importação termina, o sistema valida os tokens importados (exceto os que ficaram com servidor não mapeado) e mostra o resultado.

> 💡 Uma falha na validação **não desfaz a importação** nem apaga tokens.

### Resultado da importação

Após importar, a janela mostra:

* **importados** (verde);
* **já existiam** (laranja);
* **com erro** (vermelho);
* o botão **Ver linhas com erro**;
* um aviso laranja quando algum token ficou com **servidor que o sistema não conhece**: esse token **não pode ser validado nem usado** até que o servidor seja cadastrado.

Arquivos grandes são processados em blocos, com barra de progresso.

> ✅ **Dica:** use exatamente o arquivo ou o conteúdo no formato disponibilizado pelo **Gestor** (CSV com ponto e vírgula ou lista simples servidor + token). Não é preciso alterar o arquivo.

***

## ✅ Validação dos tokens

A validação consulta o servidor do token para saber se a credencial funciona. Ela ajuda a **identificar e gerenciar os acessos**: mostra quais tokens estão válidos, quais foram recusados, quais o servidor não encontrou e quais estão em uso.

### Como validar

* **Vários de uma vez:** marque os tokens na tabela e clique em **Validar selecionados**. O botão mostra a quantidade selecionada.
* **Um token só:** clique no ícone de **selo com check** na linha do token.
* **Antes de cadastrar:** use **Testar token** na janela de cadastro.

Durante o lote, aparece o progresso (etapa **Validando** e contagem). Ao final, um aviso resume: **X válido(s), Y inválido(s), Z sem resposta do servidor.**

### O que cada resultado significa

| Resultado na tela | O que significa |
| --- | --- |
| **Válido** (verde) | O servidor aceitou o token. A tela pode mostrar a **Conexão** e o **Telefone** da instância. |
| **Inválido** (vermelho) | O servidor recusou a credencial (token inválido ou expirado). |
| **Instância não encontrada** (vermelho) | O servidor não achou nenhuma instância com esse token. |
| **Servidor não mapeado** (laranja) | O servidor do token não tem endereço conhecido no sistema; não é possível validar. |
| **Não verificado** (cinza) | O token ainda não passou por validação. |

### O que a validação faz (e não faz)

* Grava o resultado, a data da validação, a situação da conexão e o telefone (quando o servidor informa) apenas quando a resposta é conclusiva: **válido**, **inválido** ou **instância não encontrada**.
* Se o servidor estiver fora do ar ou não responder, o token **mantém o status que já tinha** — uma falha temporária não transforma um token bom em inválido.
* **Nunca apaga tokens.**

> 💡 A validação mostra o **Telefone** e a **Conexão** quando o servidor informa. Isso ajuda a descobrir, por exemplo, qual número está conectado a cada token e se ele está em uso por alguma empresa.

***

## 🗑️ Excluir tokens

### Um token

No ícone de lixeira da linha, o sistema pede confirmação mostrando o token mascarado.

### Vários tokens

1. Marque os tokens na tabela.
2. Clique em **Excluir selecionados** (mostra a quantidade).
3. Confirme: **"Excluir N token(s) do cadastro? Esta ação não pode ser desfeita."**

Durante a exclusão em lote aparece o progresso (etapa **Excluindo**) e, no final, o resumo: **excluídos** e **com falha**.

***

## 🔄 Uso automático dos tokens

* Ao **cadastrar um novo canal** ou **migrar um canal entre APIs**, o sistema irá:
  * Buscar automaticamente um **token disponível** (quando a atribuição automática está ativada);
  * Atribuir esse token ao canal.
* Caso **não exista nenhum token disponível**, o sistema exibirá um **erro** informando a indisponibilidade.
* Ao **apagar um canal** ou **migrar para outra API**, o token utilizado:
  * Será **liberado automaticamente**;
  * Ficará disponível para uso em outro canal.

***

## 🔍 Consulta e controle

É possível:

* Buscar tokens pelo campo **Filtrar por Token**;
* Verificar quais tokens estão **em uso** e em qual **empresa**;
* Identificar tokens **disponíveis**;
* Ver o **servidor**, a **validação**, a **conexão** e o **telefone** de cada token;
* Mostrar, copiar, testar, importar, validar e excluir tokens.

<figure><img src="../../../.gitbook/assets/image (3) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

***

## ⚠️ Pontos não confirmados no frontend

* **Tokens em uso:** a tela mostra a dica de que token em uso não pode ser alterado nem deletado, mas o botão de editar continua clicável. Não foi possível confirmar se o servidor bloqueia a ação.
* **"Conexão" e "Telefone":** dependem do que o servidor responde; podem aparecer vazios ("—").
* **Valores de "Conexão":** o sistema mostra o texto exatamente como o servidor manda (ex.: `CONNECTED`); não há tradução na tela.
* **Limite de linhas por importação:** o processamento é feito em blocos e a tela mostra progresso; o limite exato não aparece para o usuário.

***

## ✅ Benefícios

* Automatiza a gestão de tokens
* Evita erros manuais
* Permite importar tokens em lote (planilha ou copiar e colar)
* Valida os tokens e mostra quais estão bons, ruins ou em uso
* Facilita migração entre APIs
* Garante melhor controle de uso
* Ideal para quem trabalha com múltiplos canais

***

## 📚 Veja também

* [Gerenciador API Plus](gerenciador-api-plus.md)
* [Geração Automática de Token](geracao-automatica-token.md)
* [Canais WhatsApp Plus Cadastrados](canais-whatsapp-plus-cadastrados.md)
* [WhatsApp API PLUS](README.md)
