# MCP e Ferramentas de IA

> 🧭 **Esta página trata do MCP que a Recepção Inteligente consulta** (o servidor MCP externo que a IA que atende o cliente pode usar). Se você procura o módulo que expõe o Whazing como **servidor MCP** para um assistente de IA que você mesmo usa (Claude Code, Cursor, VS Code com Copilot, Claude para computador ou opencode), veja [Conexões de IA](../conexoes-de-ia/README.md).

A **Recepção Inteligente** suporta o uso de **MCP (Model Context Protocol)**.

Com esse recurso, a Inteligência Artificial pode utilizar ferramentas externas configuradas no MCP para **pesquisar informações e consultar conteúdos disponíveis em outras fontes**.

Isso é especialmente útil quando você deseja que a IA consulte sua documentação antes de responder uma dúvida do cliente.

> 🆕 **Novidade nesta atualização:** agora a integração pode **autenticar no servidor MCP** (com token, chave de API ou cabeçalhos HTTP personalizados) e **testar a conexão** antes de salvar. Veja a seção **Autenticação do servidor MCP**.

***

## 🔎 O que é MCP?

MCP significa **Model Context Protocol**.

De forma simples, ele permite conectar a Inteligência Artificial a **ferramentas e fontes externas de informação**.

Em vez de a IA responder somente utilizando o conhecimento que já possui, ela pode consultar uma ferramenta disponível através do servidor MCP quando isso for necessário.

#### Exemplo

Imagine que seu cliente pergunte:

> "Como faço a integração com o IXC Soft?"

Se sua documentação estiver disponível através do MCP, a Recepção Inteligente poderá pesquisar essa documentação e utilizar as informações encontradas para responder ao cliente.

Isso ajuda a IA a utilizar informações **específicas da sua empresa ou sistema**.

***

## 📚 MCP para documentação

O Whazing possui suporte para configurar um **servidor MCP** que pode disponibilizar ferramentas de pesquisa.

Um exemplo de servidor MCP para documentação é:

[https://doc.whazing.com.br/\~gitbook/mcp](https://doc.whazing.com.br/~gitbook/mcp)

> ⚠️ O endereço utilizado na sua configuração deve ser o endereço do servidor MCP que você deseja utilizar.

***

## ⚙️ Como ativar

Na tela de edição da integração, abra a aba **Conhecimento** e procure pela seção:

**MCP / Ferramentas de IA**

Ative a opção:

#### Permitir que a IA utilize ferramentas disponíveis

Quando ativada:

> A IA poderá consultar ferramentas configuradas quando as instruções adicionais indicarem que é necessário.

Depois, informe a:

#### URL do servidor MCP

Cole nesse campo a URL do servidor MCP que será utilizado pela IA.

* Use um endereço **completo**, começando com `http://` ou `https://`
* Não inclua usuário e senha dentro do endereço (no formato `https://usuario:senha@...`)
* Exemplo de preenchimento: `https://meu-mcp.com/mcp`

O campo mostra a dica: *"Endereço do servidor MCP (Model Context Protocol) que disponibiliza as ferramentas. Padrão HTTP/SSE, ex: https://meu-mcp.com/mcp"*.

<figure><img src="../../../.gitbook/assets/mcpconfig.png" alt=""><figcaption></figcaption></figure>

> 💡 Os campos de autenticação, teste de conexão e instruções adicionais aparecem somente depois que o toggle **Permitir que a IA utilize ferramentas disponíveis** está ligado.

***

## 🔐 Autenticação do servidor MCP

> 🆕 **Funcionalidade nova.**

### Para que serve

Alguns servidores MCP são **públicos** (não pedem nenhuma credencial). Outros são **protegidos** e só respondem a quem enviar um token, uma chave de API ou cabeçalhos específicos.

O campo **Autenticação do servidor MCP** define **como a Recepção Inteligente se identifica** em cada consulta ao servidor MCP.

* **Servidor público** → mantenha **Sem autenticação (servidor público)**. Nada a mais é enviado, igual ao funcionamento anterior.
* **Servidor protegido** → escolha o tipo de credencial que o servidor exige. Consulte a documentação do servidor ou de quem o forneceu para saber qual é o tipo certo.

> ⚠️ Esta configuração vale para a **conexão da integração com o servidor MCP externo**. Ela não muda a forma como a IA conversa com os clientes.

### Opções de autenticação

O campo **Autenticação do servidor MCP** mostra a dica: *"Use "Sem autenticação" para servidores públicos. Para servidores protegidos, escolha como enviar a credencial."*

| Opção | Quando usar | Campos que aparecem | O que é enviado em cada consulta |
| --- | --- | --- | --- |
| **Sem autenticação (servidor público)** | O servidor não pede credencial | Nenhum | Nada extra |
| **Token (Bearer)** | O servidor pede um token de acesso. É o formato padrão do protocolo MCP | **Token de acesso** | Cabeçalho `Authorization: Bearer SEU_TOKEN` |
| **Chave de API em um cabeçalho** | O servidor pede uma chave de API em um cabeçalho específico | **Nome do cabeçalho** e **Chave de API** | O cabeçalho informado com a chave como valor |
| **Cabeçalhos HTTP personalizados** | O servidor exige um ou mais cabeçalhos com nomes e valores próprios | Lista de pares **Nome do cabeçalho** e **Valor do cabeçalho** | Todos os cabeçalhos informados |

### Como preencher cada opção

#### Token (Bearer)

1. Em **Token de acesso**, cole somente o token fornecido pelo servidor.
2. Não digite a palavra "Bearer": o sistema acrescenta `Bearer` sozinho.

A dica da tela diz: *"Enviado em cada consulta como "Authorization: Bearer ...", que é o formato padrão do protocolo MCP."*

> 💡 O token é enviado no **cabeçalho** da consulta, não no endereço.

#### Chave de API em um cabeçalho

1. Em **Nome do cabeçalho**, digite o nome exato que o servidor espera.
2. Se deixar o nome em branco, o sistema usa `x-api-key`.
3. Em **Chave de API**, cole a chave fornecida pelo servidor.

A dica diz: *"Nome exato que o servidor espera. Se ficar em branco, usamos x-api-key."*

#### Cabeçalhos HTTP personalizados

1. Em **Nome do cabeçalho**, digite o nome do cabeçalho. Exemplo: `Authorization`.
2. Em **Valor do cabeçalho**, digite o valor correspondente. Exemplo: `Bearer seu-token`.
3. Clique em **Adicionar cabeçalho** para incluir mais linhas.
4. Para remover uma linha, clique no ícone de lixeira (**Remover cabeçalho**).

A dica da tela diz: *"Informe os cabeçalhos que o servidor exige. Eles são enviados em todas as consultas."*

Use esta opção quando o servidor pedir mais de um cabeçalho ou cabeçalhos com nomes que não sejam `Authorization` e `x-api-key`.

### Credencial salva: o que acontece depois de salvar

* Os **valores** das credenciais ficam guardados de forma **criptografada** no sistema e **nunca são mostrados de volta** na tela.
* Depois de salvar, os campos de segredo aparecem vazios, com o texto **"Credencial salva — deixe em branco para manter"**.
* A dica do campo mostra: *"Já existe uma credencial salva: deixe o campo em branco para mantê-la."*
* Se você **não mudar nada**, deixe o campo em branco e salve: a credencial atual é mantida.
* Se você digitar um valor novo, a credencial antiga é substituída pela nova.
* Os **nomes** dos cabeçalhos personalizados ficam visíveis na tela, porque não são segredo. Só os **valores** ficam ocultos.

> ⚠️ **Ao trocar o tipo de autenticação**, digite a credencial correspondente ao novo tipo. Por exemplo, ao passar de **Token (Bearer)** para **Chave de API em um cabeçalho**, informe a chave de API.

### Requisitos e limites

* **Uma opção de autenticação por integração.** Escolha apenas o tipo que o servidor usa.
* **Cabeçalhos personalizados:**
  * Use **pelo menos 1** e **no máximo 10** cabeçalhos.
  * O nome do cabeçalho deve ser um nome HTTP válido e **não pode se repetir** na lista (sem diferenciar maiúsculas e minúsculas).
  * O valor **não pode conter quebras de linha**.
  * Os cabeçalhos `Content-Type`, `Accept`, `Host` e `Content-Length` são reservados: o sistema os usa para falar com o servidor e não permite substituí-los.
* **Nome do cabeçalho em Chave de API:** se ficar em branco, o padrão é `x-api-key`.
* **Credencial recusada:** quando o servidor responde com erro de acesso (401 ou 403), a IA entende que a credencial foi recusada — é uma mensagem diferente de "servidor fora do ar". Nesse caso, confira o token, a chave ou os cabeçalhos e teste de novo.
* **Endereço do servidor:** o teste de conexão recusa endereços fora do formato `http://` ou `https://` ou que tenham usuário e senha embutidos.

### Testar a conexão

Antes de salvar, use o botão **Testar conexão** dentro do card **MCP / Ferramentas de IA**.

* A própria tela explica: *"Verifica o servidor sem salvar a configuração."*
* O botão fica desativado enquanto não houver **URL do servidor MCP** preenchida.
* O teste usa os dados que estão **na tela naquele momento**, mesmo sem salvar.
* Em uma integração **já salva**, se você deixar o campo de segredo em branco, o teste usa a credencial já gravada.
* Em uma integração **nova** (ainda não salva), digite a credencial antes de testar.

Resultados possíveis:

| Resultado | O que significa |
| --- | --- |
| **Conectado** (faixa verde) | O servidor respondeu. A mensagem mostra quantas ferramentas ele expõe: *"Servidor MCP respondeu e expõe X ferramenta(s)."* |
| **Erro na conexão** (faixa vermelha) | O servidor não respondeu, recusou a credencial, devolveu uma resposta inesperada ou o endereço é inválido. A própria tela mostra a orientação do que revisar |

* Se faltar algum dado de autenticação, a mensagem pede para revisar os campos antes de testar.
* Se você mudar a **URL** ou o **tipo de autenticação**, o resultado anterior é apagado — teste de novo depois de corrigir.

> ⚠️ Testar **não salva**. Depois de ver "Conectado", clique em **Salvar** na integração para a configuração passar a valer.

> 💡 O teste confirma que o servidor aceita os dados e mostra quantas ferramentas existem. Ele não garante que a IA vai usar a ferramenta: para isso, configure as instruções adicionais (próximo tópico).

***

## 📝 Configurar as instruções da IA

Depois de ativar o MCP, é importante informar à IA **quando ela deve utilizar a ferramenta**.

Isso é feito no campo **Instruções adicionais para a IA**, que fica **dentro do card MCP / Ferramentas de IA**, logo abaixo do teste de conexão.

A dica do campo diz: *"Use este campo para orientar a IA sobre situações específicas em que ela deve consultar informações externas ou utilizar ferramentas disponíveis."*

Um exemplo de instrução é:

> #### Pesquisa técnica e links
>
> Quando a dúvida for técnica, pesquise primeiro na documentação disponível via MCP e use as informações encontradas para responder.
>
> Ao incluir links:
>
> * Preserve a URL exatamente como retornada pelo MCP.
> * Nunca coloque pontuação (`.`, `,`, `!`, `?`, `;`) dentro da URL.
> * A pontuação deve ficar após o fechamento do link Markdown.
>
> Exemplo correto: https://doc.whazing.com.br/integracoes/erp-provedor/ixc-soft/integracao-com-ixc-soft-gateway-sms
>
> Exemplo incorreto: https://doc.whazing.com.br/integracoes/erp-provedor/ixc-soft/integracao-com-ixc-soft-gateway-sms.

Essa instrução orienta a IA a **pesquisar primeiro na documentação** quando o cliente fizer uma pergunta técnica.

> 💡 Não confunda com o campo **Instruções adicionais (opcional)** do card **Estilo de atendimento**, na aba **Personalidade**. São campos diferentes: aqui, no MCP, você orienta **quando consultar ferramentas externas**.

***

## 🧰 Opção avançada: tools nativas da API

Dentro do card **MCP / Ferramentas de IA** existe o toggle:

**Usar tools nativas da API (avançado)**

* Vem **desativado** por padrão.
* **Desativado:** a IA consulta a ferramenta escrevendo um pequeno código interno na resposta. Funciona em qualquer modelo.
* **Ativado:** a IA passa a usar o recurso nativo de **"function calling"** da API. É mais eficiente, mas só funciona bem em modelos que suportam isso de verdade (ex.: GPT-4.1/4o, Claude, Gemini).
* Se o modelo configurado não suportar, o sistema volta sozinho para o modo padrão.

> 💡 Na dúvida, deixe desativado. Só ative se souber que o modelo configurado suporta "function calling".

***

## 💡 Por que utilizar MCP na Recepção Inteligente?

O MCP pode ser útil quando sua IA precisa consultar informações que mudam ou que são específicas da sua empresa.

#### Exemplos de utilização

**Documentação técnica**

A IA pode pesquisar procedimentos, configurações e integrações.

**Base de conhecimento**

Pode consultar informações disponibilizadas por ferramentas externas.

**Links**

Pode retornar ao cliente o endereço exato da documentação encontrada.

**Informações atualizadas**

Em vez de depender apenas do conhecimento interno do modelo, a IA pode consultar a fonte disponibilizada pelo MCP.

***

## 🧪 Exemplo prático

Imagine que um cliente pergunte:

> "Como configurar o Gateway SMS do IXC Soft?"

A Recepção Inteligente recebe a pergunta.

#### 1. Identifica que é uma dúvida técnica

A instrução configurada informa que dúvidas técnicas devem ser pesquisadas.

#### 2. Consulta o MCP

A IA utiliza a ferramenta MCP configurada para pesquisar a documentação, enviando a credencial configurada (se o servidor exigir).

#### 3. Encontra a informação

O MCP retorna o conteúdo relevante e, se disponível, o link da documentação.

#### 4. A IA responde

A Recepção Inteligente utiliza as informações encontradas para montar uma resposta para o cliente.

#### 5. Pode apresentar a documentação

Caso seja necessário, a IA pode enviar o link da página encontrada.

***

## ⚠️ Importante: MCP não substitui o prompt

Ativar o MCP **não significa que a IA irá pesquisar tudo automaticamente**.

A IA poderá utilizar as ferramentas disponíveis quando as instruções indicarem que isso é necessário.

Por isso, recomendamos deixar claro nas instruções da Recepção Inteligente:

* Quando pesquisar;
* Qual fonte deve ser utilizada;
* Como utilizar as informações encontradas;
* Como apresentar links;
* O que fazer quando não encontrar uma resposta.

***

## 📌 Exemplo de configuração completa

Para uma empresa que possui uma documentação técnica, você pode utilizar uma configuração semelhante a esta:

#### Conhecimento MCP / Ferramentas de IA

**Permitir que a IA utilize ferramentas disponíveis:**\
✅ Ativado

**URL do servidor MCP:**

`https://doc.whazing.com.br/~gitbook/mcp`

**Autenticação do servidor MCP:**\
**Sem autenticação (servidor público)** — se o seu servidor for público.

Se o seu servidor pedir credencial, troque por **Token (Bearer)**, **Chave de API em um cabeçalho** ou **Cabeçalhos HTTP personalizados** e preencha os campos conforme a documentação do servidor.

**Usar tools nativas da API (avançado):**\
Desativado (padrão)

#### Instruções adicionais para a IA

```text
### Pesquisa técnica e links

Quando a dúvida for técnica, pesquise primeiro na documentação disponível via MCP e use as informações encontradas para responder.

Ao incluir links:

- Preserve a URL exatamente como retornada pelo MCP.
- Nunca coloque pontuação (.,!? ;) dentro da URL.
- A pontuação deve ficar após o fechamento do link Markdown.
```

> 💡 Você pode adaptar essas instruções de acordo com as necessidades da sua empresa e das ferramentas disponibilizadas pelo seu servidor MCP.

***

## 🚀 Resumo

Com o **MCP na Recepção Inteligente**, você pode permitir que a IA utilize ferramentas externas para pesquisar informações antes de responder.

O processo é:

**Ativar ferramentas MCP**

↓

**Informar a URL do servidor MCP**

↓

**Escolher a autenticação (sem autenticação, token, chave de API ou cabeçalhos)** — só se o servidor exigir

↓

**Testar a conexão** (não salva)

↓

**Orientar a IA através das instruções adicionais**

↓

**Salvar a integração**

↓

**Cliente faz uma pergunta**

↓

**IA consulta o MCP quando necessário**

↓

**IA utiliza as informações encontradas**

↓

**Cliente recebe a resposta**

Isso permite criar uma Recepção Inteligente muito mais integrada com sua **documentação, bases de conhecimento e ferramentas externas**.

***

## ❓ Dúvidas rápidas

**Meu servidor MCP é público. Preciso configurar autenticação?**
Não. Mantenha **Sem autenticação (servidor público)**. Nada extra é enviado.

**Esqueci qual token configurei. Onde vejo?**
O valor da credencial não é mostrado de volta, por segurança. A tela só informa que existe uma credencial salva. Para trocar, digite um valor novo no campo e salve.

**O teste deu "Conectado". Já está valendo?**
O teste não salva. Clique em **Salvar** na integração.

**Posso usar mais de um cabeçalho personalizado?**
Sim. Até 10 cabeçalhos, sem nomes repetidos. Os cabeçalhos `Content-Type`, `Accept`, `Host` e `Content-Length` são reservados e não podem ser usados.

**Posso testar sem salvar a integração?**
Sim. O botão **Testar conexão** usa os dados preenchidos na hora e não grava nada. Em integrações já salvas, você pode deixar o campo de segredo em branco para o teste usar a credencial gravada.
