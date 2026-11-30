---
description: Como enviar templates aprovados pela Meta pela API Oficial do WhatsApp
icon: check-decagram
---

# Campanha WhatsApp Oficial (API Oficial)

Esta campanha envia **templates aprovados pela Meta** para uma lista de contatos, usando um canal da **API Oficial do WhatsApp (WABA)**. É o caminho indicado quando você precisa enviar mensagem em massa **dentro das regras** do WhatsApp oficial.

> 💡 **Em palavras simples:** você escolhe um **modelo de mensagem já aprovado** pela Meta, preenche as informações que variam (nome, valor, link…), escolhe para quem enviar e programa o horário.

## ✅ Pré-requisitos

| Requisito | O que significa |
| --- | --- |
| **Canal oficial conectado** | A campanha só oferece canais dos tipos **WABA** e **Hub WhatsApp** (API Oficial). Sem canal oficial, não há como enviar |
| **Adicional "WhatsApp Oficial"** | O recurso é vendido como adicional. Sem ele, a tela mostra como contratar |
| **Template aprovado** | O modelo precisa existir na sua conta e estar **aprovado pela Meta**. A tela lista as categorias e os templates disponíveis para o canal escolhido |
| **Perfil admin ou supervisor** | A tela é restrita a esses perfis |

## 📍 Onde encontrar

Menu **Campanhas → WhatsApp Oficial**.

## 🖥️ Tela inicial

A lista mostra as campanhas oficiais com as mesmas colunas do modelo anterior de WhatsApp: **Campanha**, **Início**, **Janela de envio**, **Status**, **Qtd. contatos**, **A enviar**, **Erro de envio**, **A entregar**, **Recebidas** e **Lidas**.

Status possíveis: **Pendente**, **Programada**, **Processando**, **Cancelada** e **Finalizada**.

### Ações

| Ação | O que faz |
| --- | --- |
| 👥 **Lista de contatos** | Abre os contatos da campanha |
| 📅 **Programar envio** | Inicia a campanha (em pendente/cancelada) |
| ⛔ **Cancelar campanha** | Cancela (em programada/processando) |
| ✏️ **Editar campanha** | Abre a campanha — em campanha de template, **só a data de envio pode ser alterada** |
| 📄 **Duplicar campanha** | Cria uma cópia |
| 🗑️ **Excluir campanha** | Apaga a campanha, com confirmação |

## ➕ Criar uma campanha (passo a passo)

Clique em **Adicionar**. O cadastro é um assistente com **5 etapas**.

### 1️⃣ Enviar por

Escolha **um canal oficial** (WABA/Hub WhatsApp). A lista mostra apenas canais compatíveis.

### 2️⃣ Selecionar a categoria do template

Escolha a **categoria** do template (por exemplo, Marketing ou Utilidade). A lista vem dos templates disponíveis no canal escolhido.

> ⚠️ Se não houver template disponível, a tela avisa: **"Nenhum template disponível"**. Nesse caso, crie e aguarde a aprovação do template na API Oficial antes de montar a campanha.

### 3️⃣ Selecionar o template

Use a **busca** para localizar o template pelo nome e clique nele. A tela mostra uma **prévia** do conteúdo.

### 4️⃣ Configurar o template

Aqui você preenche o que o template pede. Os campos aparecem conforme o template escolhido:

| Campo | Quando aparece | O que preencher |
| --- | --- | --- |
| **Variáveis (Header)** | Header do tipo texto com variáveis | O valor de cada variável do cabeçalho |
| **Variáveis (Body)** | Corpo com variáveis | O valor de cada `{{1}}`, `{{2}}`… O botão de variáveis insere dados do contato |
| **Parâmetros de botões (URL)** | Botão de link com parte variável | O trecho final do link, quando o template pede |
| **Botão copiar código** | Botão do tipo "copiar código" | O código que o cliente vai copiar (ex.: código Pix) |
| **Pagamento** | Botão de pagamento | Tipo (**Boleto**, **Pix – código dinâmico** ou **Link de pagamento**) e os dados pedidos |

Mídias de cabeçalho, quando o template pede:

| Tipo | Formatos aceitos | Tamanho máximo |
| --- | --- | --- |
| **Imagem** | JPG, JPEG, PNG | 5 MB |
| **Documento** | PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX | 100 MB |
| **Vídeo** | MP4, 3GP | 16 MB |
| **Localização** | Latitude, longitude e endereço (há botão para usar sua localização) | — |

> 💡 Os campos de variável são obrigatórios: o sistema não deixa avançar com um campo vazio.

### 5️⃣ Programar envio

| Campo | O que preencher |
| --- | --- |
| **Nome da campanha** | Nome interno, só para você organizar |
| **Data e hora de início** | Quando o envio deve começar |
| **Delay** | Intervalo entre um envio e outro, em segundos |
| **Janela de envio** | Hora inicial e final em que a campanha pode enviar |

Depois de salvar, a campanha nasce **pendente** com os contatos vazios — o próximo passo é adicionar contatos.

## 👥 Adicionar contatos

A campanha oficial usa a **mesma tela de contatos** das campanhas de WhatsApp:

1. Na lista, clique em **Lista de contatos**.
2. Clique em **Incluir Contatos**.
3. Filtre os contatos (estado, etiqueta, CRM, etapa do Kanban Pro, carteira, nome/telefone).
4. Clique em **Gerar**, selecione os contatos e clique em **Adicionar**.

> ⚠️ Só entram contatos com **número válido** e que **não pediram para sair** das campanhas.

## ▶️ Iniciar

Com contatos e data válida (hoje ou futura), clique em **Programar envio**. A mensagem **"Campanha iniciada"** aparece e a lista é atualizada.

## 📊 Acompanhar

A lista mostra **A enviar**, **Erro de envio**, **A entregar**, **Recebidas** e **Lidas**, e o status da campanha. Para o resultado **em cliques e visualizações dos templates**, use os relatórios de marketing:

* [Desempenho de Mensagens de Marketing](../../relatorios/marketing-messages.md) — cliques em links e visualizações de landing page das mensagens enviadas pela API Oficial;
* [Meta Ads](../../relatorios/meta-ads.md) — anúncios (quando usados junto com a campanha).

Veja também [Relatórios e acompanhamento](relatorios-e-acompanhamento.md).

## ⚠️ Limitações e pontos a validar

* **Somente a data** pode ser alterada depois de criada — nome, template, janela e delay não são editáveis nesta tela.
* O **template precisa estar aprovado**; a tela não mostra o status de aprovação de cada template, apenas os disponíveis.
* **Não é possível confirmar no frontend** se o servidor valida opt-in/qualidade do contato antes de enviar, nem se a janela de envio é aplicada pelo servidor. Trate como configuração desejada, não como garantia.
* **Custo por mensagem** não é exibido nesta tela — o acompanhamento de gastos fica em [Custos da API Oficial do WhatsApp](../../relatorios/custos-whatsapp.md).

## 👣 Próximos passos

* [Relatórios e acompanhamento](relatorios-e-acompanhamento.md)
* [Gerenciar o canal WABA](../../../canais-disponiveis/api-oficial/gerenciar-canal-waba.md)
* [Como criar templates](../../../canais-disponiveis/api-oficial/criar_template.md)
* [Voltar para Campanhas](README.md)
