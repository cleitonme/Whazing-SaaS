# Comportamento do catálogo na IA

Quando a consulta ao catálogo está ligada na Recepção Inteligente, a aba **Produtos** mostra o card **Como a IA consulta e apresenta os produtos**. É nele que você escolhe **o estilo das respostas com produtos**: quando a IA mostra opções, como ordena, o que destaca e o que faz quando não encontra um produto.

> 💡 **Em palavras simples:** o catálogo diz **quais produtos existem**. Este card diz **como a IA deve apresentá-los** na conversa.

> ⚠️ Estas opções **não alteram preços, estoque nem as regras de segurança** do sistema. A IA continua usando somente os dados vindos da consulta ao catálogo.

---

## 📍 Onde configurar

1. Acesse **Automação e Integrações → IA e Integrações**.
2. Clique em **Editar** na integração da **Recepção Inteligente**.
3. Abra a aba **Produtos**.
4. Ligue **Permitir que a IA consulte e apresente produtos**.
5. O card **Como a IA consulta e apresenta os produtos** aparece no topo da aba.

> ⚠️ As alterações só valem depois de clicar em **Salvar** na integração.

---

## 🧭 Quando o cliente pedir um produto

| Opção | O que acontece | Exemplo |
| --- | --- | --- |
| **Mostrar opções direto** | A IA já mostra algumas opções adequadas | O cliente pede "tênis" e recebe opções sem perguntas antes |
| **Perguntar antes de recomendar** | A IA faz uma ou mais perguntas antes de buscar e mostrar | A IA pergunta o orçamento ou o modelo antes de listar |
| **Destacar uma opção principal** | A IA recomenda a opção mais adequada e depois cita alternativas | "A que mais combina com você é..." e depois outras opções |

### O que a IA pode perguntar antes

Esta lista só aparece no modo **Perguntar antes de recomendar**. Você pode escolher uma ou mais:

* **Orçamento (quanto pretende pagar)**
* **Modelo ou compatibilidade**
* **Categoria ou tipo de produto**
* **Marca de preferência**

A tela explica: *"Sem seleção, a IA faz uma pergunta curta e genérica. Se o cliente já informou, ela não repete."*

---

## ↕️ Ordem das opções

Define a ordem em que os produtos aparecem na resposta:

| Opção | Ordem |
| --- | --- |
| **Relevância (padrão)** | Os mais ligados ao pedido primeiro |
| **Menor preço primeiro** | Do mais barato para o mais caro |
| **Maior preço primeiro** | Do mais caro para o mais barato |
| **Agrupar por categoria** | Produtos da mesma categoria ficam juntos |

> 💡 A ordenação é aplicada pelo sistema **antes** de a IA responder.

---

## 🔢 Quantos produtos por resposta

Você escolhe um botão pronto ou digita outro valor:

* **Poucos (3)**
* **Moderado (6)**
* **Mais opções (10)**
* **Outro valor (1–20)** — campo numérico de 1 a 20

> 💡 Poucas opções costumam funcionar melhor na conversa. Use valores altos quando o cliente pedir uma lista mais completa.

> ℹ️ O campo aceita de **1 a 20** produtos. Fora desse intervalo, o sistema ajusta o valor ao salvar o campo.

---

## 🔄 Produtos parecidos

Ligue **Produtos parecidos** para a IA sugerir itens da mesma categoria ou coleção cadastrada.

* **Quando sugerir parecidos** — só funciona com a opção acima ligada:
  * **Quando o cliente pedir opções parecidas**
  * **Ao detalhar um produto**

A tela avisa: *"Produtos parecidos vêm da mesma categoria ou coleção cadastrada. A IA não inventa itens nem os chama de complementares."*

---

## 🏷️ O que destacar em cada produto

**Nome e preço aparecem sempre.** Você escolhe o que mais a IA deve mostrar por iniciativa própria:

* **Descrição curta**
* **Categoria**
* **Marca**

A tela explica: *"Se o cliente perguntar por outro campo, ela usa o dado da consulta se existir."*

> 💡 **Disponibilidade, fotos e links** continuam nas opções da seção **"O que a IA pode dizer e enviar"**, na mesma aba.

---

## 🔎 Quando não encontrar produto

| Opção | O que a IA faz |
| --- | --- |
| **Perguntar se quer ajustar a busca** | Avisa que não encontrou e pergunta se o cliente quer mudar o modelo ou a categoria |
| **Oferecer falar com atendente** | Avisa que não encontrou e oferece a conversa com uma pessoa |
| **Apenas informar que não encontrou** | Diz que não encontrou e segue a conversa |

> ⚠️ **A opção "Oferecer falar com atendente" precisa de um destino.** Se não houver fila nem atendente configurado na aba **Automação**, a tela mostra um aviso: a IA **não oferece atendimento humano** — ela avisa que não encontrou e pergunta se o cliente quer ajustar a busca.

---

## 🧩 Quando houver várias opções semelhantes

| Opção | O que a IA faz |
| --- | --- |
| **Listar as opções com os preços** | Mostra as variantes com preço |
| **Perguntar qual variante antes de listar** | Pergunta qual o cliente prefere antes de mostrar |

---

## ❓ Quando faltar uma informação

Define o que a IA faz quando o cliente pergunta algo que **não está cadastrado** no produto (por exemplo, uma informação sem registro):

| Opção | O que a IA faz |
| --- | --- |
| **Avisar que pode confirmar com a equipe** | Diz que a informação não está cadastrada e que pode confirmar com a equipe |
| **Avisar e oferecer atendente** | Diz que pode confirmar com a equipe ou passar para um atendente |
| **Apenas avisar que não está disponível** | Diz que a informação não está disponível na consulta |

> ⚠️ Também depende de haver fila ou atendente na aba **Automação** para oferecer o atendimento humano.

---

## 📝 Orientações extras para o catálogo (opcional)

Campo de texto livre para ajustes finos. Exemplo da tela: *"Fale de forma direta e pergunte a cidade antes de informar prazo."*

* Limite: **2.000 caracteres**.
* Nunca substitui as regras de preço, estoque ou segurança.
* Não pode autorizar a IA a inventar dados.

---

## 👀 Ver exemplo de conversa

O card tem uma seção **Ver exemplo de conversa** (fechada por padrão). Ao abrir, ela mostra uma conversa ilustrativa com **produtos fictícios**, para você ver como as escolhas mudam o estilo da resposta.

O exemplo inclui:

* a resposta da IA conforme o modo escolhido;
* os produtos com os campos que você marcou para destacar;
* linhas de exemplo para **quando não encontrar produto** e **quando faltar uma informação**.

> ⚠️ O exemplo é **ilustrativo**. A resposta real usa apenas os dados retornados pela consulta ao catálogo.

---

## ♻️ Restaurar o padrão

Use o botão **Restaurar padrão** no canto superior direito do card.

Ao confirmar, o sistema avisa: *"As preferências de apresentação, a quantidade de produtos por resposta e os produtos parecidos voltarão ao padrão. Catálogo ligado/desligado, escopo, estoque, fotos, links, ferramentas e regras de escolha não serão alterados."*

Depois de restaurar:

* as preferências de apresentação voltam ao padrão;
* a quantidade de produtos por resposta volta para **3**;
* os produtos parecidos voltam para **desligado**;
* aparece a mensagem **"Configuração padrão do catálogo restaurada."**

---

## ✅ Como saber se deu certo

* A consulta ao catálogo está ligada na aba **Produtos**.
* O card **Como a IA consulta e apresenta os produtos** está preenchido como você quer.
* Você clicou em **Salvar**.
* No **Simulador de conversa**, a IA responde com produtos reais do catálogo seguindo o estilo escolhido. O envio de fotos e links e a transferência ficam apenas simulados. Veja [Simulador de conversa e testes](simulador-de-conversa.md).

---

## ❓ Perguntas frequentes

**Isso muda o preço ou o estoque mostrados?**
Não. A IA usa somente os dados da consulta ao catálogo. Preço, promoção e disponibilidade continuam vindo do cadastro.

**Preciso mexer neste card para o catálogo funcionar?**
Não. Ele é opcional: serve para ajustar o estilo das respostas.

**Qual a diferença entre este card e o estilo de atendimento?**
O [Estilo de atendimento da IA](estilo-de-atendimento.md), na aba **Personalidade**, escolhe o formato geral da apresentação (resumo curto, descrição completa ou comparativo). Este card escolhe quando e como os produtos são buscados, ordenados e exibidos.

**Por que a IA não oferece atendente quando não encontra um produto?**
Porque não há fila nem atendente configurado na aba **Automação**.

**O exemplo de conversa usa meus produtos?**
Não. O exemplo usa produtos fictícios e serve só para ilustrar o estilo.

---

## 👣 Próximos passos

* [Recepção Inteligente](README.md)
* [Catálogo na Recepção Inteligente](catalogo-na-recepcao-inteligente.md)
* [Estilo de atendimento da IA](estilo-de-atendimento.md)
* [Simulador de conversa e testes](simulador-de-conversa.md)
