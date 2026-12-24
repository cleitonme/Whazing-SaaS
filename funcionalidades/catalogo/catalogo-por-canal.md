# Catálogo por Canal

O **catálogo por canal** permite escolher em quais conversas cada produto aparece. Você pode deixar o produto no **catálogo geral** (aparece em todas as conversas) ou ligá-lo a um **canal específico** da empresa.

> 💡 **Em palavras simples:** cada produto tem um campo **Canal**. Se ficar **Sem canal**, ele aparece em todas as conversas. Se você escolher um canal, ele só aparece nas conversas daquele canal.

---

## 🎯 O que significa controlar o catálogo por canal?

O campo **Canal** do produto aceita duas escolhas:

| Escolha | O que significa |
| --- | --- |
| **Sem canal (aparece em todas as conversas)** | O produto fica no **catálogo geral** e aparece em conversas de qualquer canal |
| Um canal da empresa | O produto aparece apenas nas conversas desse canal |

Pontos importantes:

* **Sem canal é o padrão.** Os produtos novos e os que já existiam antes deste recurso ficam no catálogo geral.
* **Cada produto tem um único Canal.** Para aparecer em todas as conversas, use **Sem canal (aparece em todas as conversas)**. Para aparecer só em um canal, escolha esse canal.
* A lista mostra os **canais cadastrados da empresa** (os não excluídos). Canais privados aparecem apenas para o dono do canal.
* Se um canal for excluído, os produtos, as lojas de importação e os links ligados a ele voltam para **Sem canal**, sem apagar esses itens.
* O **Canal** do produto é diferente do **Canal do WhatsApp** do cartão de sincronização. O primeiro define em quais conversas o produto aparece; o segundo escolhe o número que vai receber o produto no catálogo do WhatsApp (veja [Catálogo no WhatsApp](whatsapp-plus.md)).

> 📌 **Não existe uma chave geral para ligar ou desligar o catálogo por canal.** O controle é feito escolhendo o **Canal** em cada produto, importação ou link.

---

## 🛠️ Onde configurar

### Cadastro do produto

1. Acesse **Cadastros → Produtos e catálogo**.
2. Clique em **Novo produto** ou em **Editar** em um produto existente.
3. Na seção **Organização**, localize o campo **Canal**.
4. Escolha **Sem canal (aparece em todas as conversas)** ou um canal da empresa.
5. Clique em **Salvar**.

A tela explica: **"Sem canal, o produto aparece em todas as conversas. Escolhendo um canal, ele só aparece nas conversas daquele canal."**

> 💡 Ao **Duplicar** um produto, o canal do produto original é mantido. Ajuste o campo **Canal** se o novo produto for de outro canal.
>
> ⚠️ Trocar o **Canal** de um produto que já foi publicado no catálogo do WhatsApp **não remove** o produto de lá. Para removê-lo, use as ações do canal onde ele foi publicado (veja [Catálogo no WhatsApp](whatsapp-plus.md)).

Se o canal escolhido não estiver mais disponível, o sistema mostra **"Canal não encontrado nesta empresa."** Escolha outro canal ou **Sem canal (aparece em todas as conversas)**.

### Filtrar e identificar os produtos na lista

Na barra de filtros de **Cadastros → Produtos e catálogo**, o filtro **Canal** permite:

* **Sem canal** — mostra apenas os produtos do catálogo geral;
* o nome de um canal — mostra apenas os produtos daquele canal (os produtos **Sem canal** não entram nesse filtro).

Quando um produto tem canal, aparece um **selo azul com o nome do canal**:

* na **lista**, junto de **Visível** ou **Oculto** na coluna **Situação**;
* na **grade**, abaixo do preço.

Produtos **Sem canal** não mostram selo de canal.

> 💡 O filtro **Canal** mostra quem é o dono do produto. Não confunda com o seletor **Canal do WhatsApp** do cartão de sincronização: ele escolhe o número que vai receber os produtos no catálogo do WhatsApp.

### Importar produtos de uma planilha

1. Abra **Cadastros → Produtos e catálogo → Importar produtos → De uma planilha (Excel ou CSV)**.
2. Avance até a etapa **3. Revisão**, depois de clicar em **Conferir os dados**.
3. Abaixo da prévia dos produtos, selecione o **Canal**.
4. Conclua a importação clicando em **Importar produtos**.

A tela explica: **"Vale para os produtos criados agora. Produto que já existe mantém o canal que tem."**

* A escolha vale para **todos os produtos criados** por aquela importação.
* Produtos que já existem **não mudam de canal**, mesmo no modo **Atualizar produtos existentes**.
* A planilha não tem uma coluna de canal por linha.

Veja o passo a passo completo em [Importar Produtos de uma Planilha](importar-produtos-planilha.md).

### Importar produtos da loja virtual

1. Abra **Cadastros → Produtos e catálogo → Importar produtos → Da sua loja virtual**.
2. Ao conectar a loja, avance até a etapa **3. Manter atualizado**.
3. Escolha o **Canal** e conclua com **Importar agora**.

A tela explica: **"Vale para os produtos criados por esta origem daqui em diante. Produto que já veio dela mantém o canal que tem."**

* A escolha fica **salva na loja**. As atualizações automáticas e o botão **Sincronizar agora** usam esse canal apenas ao criar produtos novos.
* Produtos que já vieram da loja **mantêm o canal** com que entraram.
* Para alterar depois, abra a loja em **⋮ → Alterar o endereço**, avance até **Manter atualizado**, ajuste o **Canal** e clique em **Importar agora**.

Veja o passo a passo completo em [Importar Produtos da Loja](importar-produtos-da-loja.md).

### Trazer produtos do catálogo do WhatsApp

No cartão **Canal do WhatsApp**, escolha o canal e clique em **Trazer do WhatsApp**:

* abre a janela **Importar o catálogo do WhatsApp**, com o aviso de que produto que já existe aqui não é duplicado nem muda de canal;
* marque **Deixar os produtos novos só neste canal** se quiser que os produtos criados por essa importação pertençam a este canal;
* se deixar a caixa desmarcada (padrão), os produtos novos entram em **Sem canal (aparece em todas as conversas)**.

Produtos que já existem no Whazing apenas passam a ficar vinculados ao catálogo do WhatsApp desse número; eles não mudam de canal. Veja [Catálogo no WhatsApp](whatsapp-plus.md).

### Link público da vitrine

Em **Cadastros → Produtos e catálogo → Compartilhar**:

1. Escolha em **O que mostrar** entre **Todos os produtos** ou uma **coleção**.
2. Escolha em **Canal** entre **Sem canal (aparece em todas as conversas)** ou um canal da empresa.
3. Clique em **Gerar link**.

Como o canal afeta a vitrine:

* **Sem canal** — a página mostra todo o catálogo visível da empresa (comportamento dos links já existentes).
* **Com canal** — a página mostra os produtos visíveis daquele canal mais os produtos visíveis do catálogo geral (**Sem canal**). Produtos de outros canais não aparecem.

O link é único por **conteúdo + canal**: pedir de novo o mesmo conteúdo com o mesmo canal reaproveita (e reativa) o endereço existente; o mesmo conteúdo com outro canal gera outro link. Na lista, o link com canal mostra um selo com o nome do canal.

> ℹ️ O botão **Enviar link** da aba **Link do catálogo**, no Atendimento, usa sempre o link **Sem canal** do conteúdo escolhido. Para enviar um link de um canal específico, copie o endereço na janela **Compartilhar**.

Veja todos os detalhes em [Link Público e Vitrine](link-publico.md).

---

## 🔄 Como o canal afeta o uso do catálogo

| Onde o catálogo é usado | Como o canal interfere |
| --- | --- |
| **Atendimento — aba Produtos** | A busca mostra apenas os produtos visíveis do canal da conversa e os do catálogo geral (**Sem canal**). Produtos de outro canal não aparecem |
| **Atendimento — aba Coleção** | A coleção não é de um canal; no envio, entram apenas os produtos visíveis dela que sejam do canal da conversa ou do catálogo geral |
| **Atendimento — aba Link do catálogo** | Usa o link **Sem canal** do conteúdo escolhido |
| **Recepção Inteligente** | Em uma conversa com canal identificado, a IA consulta os produtos desse canal mais os do catálogo geral. No **Simulador de Conversa** ou em conversa sem canal, não há filtro por canal |
| **Vitrine pública** | Link **Sem canal** mostra todo o catálogo visível; link com canal mostra os produtos visíveis daquele canal mais os do catálogo geral |
| **Catálogo do WhatsApp (WhatsApp Plus)** | Só podem ser enviados produtos **Sem canal** ou do canal selecionado. Produtos de outro canal ficam de fora; a situação de sincronização é por canal |
| **Cobranças** | O seletor de produto do catálogo na cobrança não usa o canal de uma conversa; continua mostrando o catálogo visível |

> 💡 Produtos **ocultos** continuam fora da vitrine, do Atendimento e da IA, independentemente do canal.

---

## ❓ Perguntas frequentes

**Preciso escolher um canal em todos os produtos?**
Não. **Sem canal (aparece em todas as conversas)** é o padrão e mantém o comportamento de sempre. Escolha um canal apenas quando quiser que o produto apareça só nas conversas daquele canal.

**Um produto pode aparecer em mais de um canal?**
O produto tem um único **Canal**. Se quiser que ele apareça em todas as conversas, use **Sem canal (aparece em todas as conversas)**. Para ter o mesmo item restrito a canais diferentes, cadastre produtos separados (você pode usar **Duplicar** e ajustar o **Canal**).

**O que acontece com os produtos que já existiam?**
Continuam como estavam: ficam **Sem canal** (catálogo geral) e aparecem em todas as conversas. O mesmo vale para as lojas e links já cadastrados.

**Onde vejo o canal de um produto?**
O nome do canal aparece como um selo azul na lista (coluna **Situação**) e nos cartões da grade. O filtro **Canal** permite mostrar só um canal ou só os produtos **Sem canal**.

**Como a IA consulta o catálogo quando a conversa tem canal?**
A IA considera os produtos do canal da conversa mais os do catálogo geral, além das coleções e categorias liberadas na configuração da Recepção Inteligente. Veja [Catálogo na Recepção Inteligente](../../integracoes/inteligencia-artificial/recepcao-inteligente/catalogo-na-recepcao-inteligente.md).

**Por que um produto não aparece na busca do Atendimento?**
Porque ele pode pertencer a outro canal. A busca mostra apenas os produtos do canal da conversa e os **Sem canal**. Para mudar, edite o produto e ajuste o campo **Canal**.

**Por que não consigo enviar um produto para o catálogo do WhatsApp deste número?**
Porque o produto pertence a outro canal. Escolha o canal dele no cartão **Canal do WhatsApp** ou altere o **Canal** do produto no cadastro. Produtos **Sem canal** podem ser enviados para qualquer canal.

**Posso ter links públicos diferentes para o mesmo catálogo em canais diferentes?**
Sim. O link é único por conteúdo e canal: **Todos os produtos** (ou uma coleção) com **Sem canal** é um endereço; o mesmo conteúdo com um canal específico gera outro endereço.

**Como mudar o canal de todos os produtos de uma loja ou de uma planilha?**
Os produtos já importados não mudam de canal por uma nova importação. Para mudar um produto que já existe, edite-o pelo botão **Editar** e ajuste o campo **Canal**.

---

## 👣 Próximos passos

* [Produtos e Coleções](produtos-e-colecoes.md)
* [Enviar Produto no Atendimento](envio-no-atendimento.md)
* [Link Público e Vitrine](link-publico.md)
* [Importar Produtos de uma Planilha](importar-produtos-planilha.md)
* [Importar Produtos da Loja](importar-produtos-da-loja.md)
* [Catálogo no WhatsApp](whatsapp-plus.md)
