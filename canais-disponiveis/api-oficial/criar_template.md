# Como criar template

## Templates do WhatsApp (API Oficial)

Os **templates do WhatsApp** são mensagens **pré-aprovadas pelo Meta**.

Eles são obrigatórios para:

* **Iniciar uma conversa com o cliente**
* **Enviar campanhas pela API Oficial**

No **Whazing**, você pode usar templates de duas formas:

1️⃣ Criando diretamente no **Meta (Facebook Business)**

2️⃣ Criando **templates simples diretamente no Whazing (conexão direta sem HUB)**

***

## ✅ Como criar meus templates no Meta

## Conexão direta sem HUB

Quando o WhatsApp está conectado **diretamente ao Whazing (sem HUB intermediário)**, é possível criar **templates simples dentro da própria plataforma**.

Para isso:

1. Acesse **Configurações**
2. Clique em **Canais / API**
3. Acesse **Templates**

<figure><img src="../../.gitbook/assets/image (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

Nesta área você pode:

* Criar templates simples
* Editar templates
* Gerenciar templates utilizados nas campanhas e atendimentos

## Criando templates pelo Meta (Facebook Business)

### 1️⃣ Acesse o Gerenciador de Templates do WhatsApp

Entre no Facebook Business pelo link abaixo:

👉 [https://business.facebook.com/latest/whatsapp\_manager/message\_templates](https://business.facebook.com/latest/whatsapp_manager/message_templates)

***

### 2️⃣ Escolha a Business Manager (BM)

Caso você possua mais de uma BM (Business Manager), selecione aquela que deseja usar para criar o template.

***

### 3️⃣ Clique em **“Criar Modelo”**

Nesta etapa você deve informar:

* **Categoria** do template
* **Nome** do template
* **Idioma**

Depois, clique em **“Continuar”**.

***

### 4️⃣ Configure o template

Agora você vai montar a mensagem que será enviada aos clientes.

#### 🖼 Cabeçalho (opcional)

* Se desejar usar uma imagem, selecione **“Imagem”**
* Envie a imagem que será exibida no topo da mensagem

#### 📝 Corpo da mensagem

* Escreva o texto principal do template
* Você pode usar **variáveis numéricas**, que serão preenchidas no momento do envio

Exemplo de variáveis:

* `{{1}}` → Nome do cliente
* `{{2}}` → Nome do atendente ou agente que envia a mensagem

> ⚠️ Importante: sempre utilize **Tipo de variável: Número**

#### 🔻 Rodapé (opcional)

* Texto adicional, como avisos ou informações complementares

#### 🔘 Botões (opcional)

* Você pode adicionar botões de ação, como links ou respostas rápidas

***

### 5️⃣ Pré-visualize e envie para aprovação

* Confira se o texto está correto
* Clique em **“Enviar”**
* Depois em **“Confirmar”**
* Quando aparecer a segunda mensagem, clique em **“Concluir”**

***

### 6️⃣ Aguarde a aprovação do Meta

O Meta irá analisar o template. Quando o status aparecer como **“Ativo”**, ele já poderá ser utilizado.

***

## 🔄 Após a aprovação do template

Após o template ficar **Ativo**, é necessário sincronizá-lo no Whazing:

1. Acesse o **canal do WhatsApp** na plataforma
2. Clique em **“Sincronizar templates”**

Assim, o template ficará disponível para envio.

<figure><img src="../../.gitbook/assets/image (3) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

***

## 📣 Templates de marketing: o padrão da Meta

A Meta trata os templates de **Marketing** de forma mais rígida do que os de utilidade e autenticação. Antes de enviar um template promocional, confira:

### Opt-out obrigatório

Todo template de **Marketing** precisa oferecer uma forma clara de o cliente **sair da lista**. Na prática:

* uma instrução no **rodapé** (ex.: _"Para não receber mais, responda SAIR"_), ou
* um botão de **resposta rápida** de descadastro.

O editor do Whazing avisa quando um template de Marketing **não tem rodapé**:

> _"Templates de Marketing devem incluir mecanismo explícito de opt-out (ex.: instrução no rodapé ou botão QUICK_REPLY para descadastro)."_

O rodapé do template aceita até **60 caracteres**.

### Alertas de conteúdo promocional

O editor também analisa o texto e avisa quando encontra expressões típicas de promoção — inclusive em templates que **não** estão marcados como Marketing:

| Aviso | O que significa |
| --- | --- |
| **Termos promocionais de alto risco** | O conteúdo pode ser **recategorizado como Marketing** pela Meta |
| **Possível conteúdo promocional** | Vale revisar se a mensagem não caracteriza Marketing |
| **Expressões sensíveis** | Confirme se o contexto está ligado a uma transação ativa (ex.: preço especial dentro de uma cobrança) |

> ⚠️ Os avisos do editor são um **apoio**, não uma garantia. Quem define a categoria final do template e aprova (ou rejeita) o conteúdo é a **Meta**.

> 💡 Sempre utilize **Tipo de variável: Número** nas variáveis (`{{1}}`, `{{2}}`). Variável com nome costuma ser rejeitada.

***

## 🔗 Ferramenta para ajudar a criar templates

Você pode usar o site abaixo para gerar ideias e estruturar seus templates:

👉 [https://poli.digital/gerador-template-whatsapp/](https://poli.digital/gerador-template-whatsapp/)
