# Importar Produtos de uma Planilha

Se você já tem a sua lista de produtos em uma **planilha do Excel** ou em um **arquivo CSV**, não precisa digitar tudo de novo: o sistema lê o arquivo, você indica qual coluna é qual, confere o resultado e importa.

---

## 📌 Planilha ou loja virtual?

O catálogo tem **dois caminhos de importação**, no mesmo botão **Importar produtos**:

| Caminho | Como funciona | Ideal para |
| --- | --- | --- |
| **De uma planilha (Excel ou CSV)** | Você envia um arquivo com a lista de produtos | Uma lista pronta, um fornecedor, uma migração pontual |
| **Da sua loja virtual** | Você informa o endereço do feed da loja e o sistema pode atualizar sozinho todo dia | Quem vende em loja virtual e quer preço e estoque sempre em dia |

Esta página explica a **planilha**. Para o caminho da loja virtual, veja [Importar Produtos da Loja](importar-produtos-da-loja.md).

> 💡 **Em palavras simples:** na planilha você **envia o arquivo** uma vez. Na loja virtual você **conecta um endereço** que o sistema consulta sozinho depois.

---

## 📍 Onde encontrar

1. No menu lateral, acesse **Cadastros → Produtos e catálogo**.
2. Clique em **Importar produtos** (o botão abre um menu).
3. Escolha **De uma planilha (Excel ou CSV)**.

> ℹ️ **Quem pode usar:** a opção aparece para quem tem a permissão de **criar** produtos no catálogo. Para **atualizar** produtos que já existem, é preciso também a permissão de **editar** — sem ela, o sistema recusa a atualização e avisa **"Você não tem permissão para esta ação no catálogo."**

---

## ✅ Antes de começar

| Item | Regra |
| --- | --- |
| **Formatos aceitos** | Excel (`.xlsx` e `.xls`) e `.csv` |
| **Abas do arquivo** | Apenas a **primeira aba** é lida. Deixe nela a lista que você quer importar |
| **Primeira linha** | Precisa ter os **nomes das colunas** (o cabeçalho) |
| **Linhas seguintes** | Uma linha por produto |
| **Linhas em branco** | São ignoradas |
| **Limite de linhas** | Até **5.000** linhas por arquivo |
| **Campo obrigatório** | Somente o **nome do produto**. Os demais são opcionais |

> ⚠️ Se a planilha tiver mais de 5.000 linhas, o sistema avisa e não continua. Divida em arquivos menores e importe um por vez.

### Baixar o modelo

Na primeira etapa existe o botão **Baixar modelo de planilha**. Ele gera o arquivo `modelo-produtos.xlsx` com as colunas já na ordem certa e **três produtos de exemplo**.

Os nomes das colunas do modelo são:

```text
nome | codigo | preco | preco promocional | estoque | descricao |
categoria | marca | link | disponibilidade | moeda
```

> 💡 **O caminho mais seguro para quem nunca importou:** baixe o modelo, apague os exemplos, cole a sua lista nas colunas e envie o arquivo. Assim os nomes das colunas já são reconhecidos sozinhos.

---

## 🧭 Passo 1 — Enviar a planilha

Clique em **Escolher a planilha** e selecione o arquivo.

O sistema lê o arquivo **no seu navegador** e mostra:

* a confirmação **"Planilha lida: X linhas e Y colunas encontradas"**;
* ou um aviso explicando o problema, quando o arquivo não pode ser usado.

Depois de ler, clique em **Continuar**.

> ℹ️ Nada é gravado nesta etapa: o arquivo é apenas lido e mostrado na tela.

### Avisos desta etapa

| Mensagem | O que significa |
| --- | --- |
| **Não foi possível ler o arquivo. Tente enviar novamente.** | O arquivo pode estar corrompido ou incompleto |
| **A planilha não tem nenhuma aba com dados.** | O arquivo não tem abas |
| **A planilha está vazia. A primeira linha precisa ter os nomes das colunas.** | Não foi encontrada nenhuma linha com conteúdo |
| **A planilha só tem o cabeçalho. Acrescente uma linha por produto abaixo dele.** | Há só a primeira linha, sem produtos |
| **Este arquivo não é uma planilha válida. Envie um arquivo .xlsx, .xls ou .csv.** | O formato não é aceito |
| **A planilha tem mais de 5.000 linhas. Divida em arquivos menores e importe um por vez.** | Passou do limite de linhas |

---

## 🧩 Passo 2 — Dizer qual coluna é qual

Nesta etapa, cada **campo do sistema** recebe uma **coluna da sua planilha**.

O sistema já tenta adivinhar pelo nome do cabeçalho. Confira cada linha e ajuste o que estiver errado.

| Campo do sistema | O que vai para o produto | Dica da tela |
| --- | --- | --- |
| **Nome do produto** | O nome que o cliente vê | **Obrigatório.** Exemplo: Camiseta branca |
| **Código (SKU)** | Seu código interno | Identifica o produto e evita repetição. Exemplo: CAM-001 |
| **Preço** | Valor normal | Exemplo: 59,90 |
| **Preço promocional** | Valor em promoção | Não pode ser maior que o preço |
| **Estoque** | Quantidade disponível | Número inteiro. Exemplo: 12 |
| **Descrição** | Texto que aparece na vitrine | Texto livre |
| **Categoria** | Agrupamento do produto | Exemplo: Roupas |
| **Marca** | Fabricante ou marca | Exemplo: Marca Exemplo |
| **Link do produto** | Página do produto na sua loja | Começa com `https://` |
| **Disponibilidade** | Disponível ou sem estoque | **Disponível** ou **Indisponível** |
| **Moeda** | Moeda do preço | Três letras. Em branco usa **BRL** |

### Nomes de coluna reconhecidos automaticamente

Não é obrigatório usar exatamente estes nomes, mas eles são reconhecidos na hora:

| Campo | Nomes aceitos (exemplos) |
| --- | --- |
| **Nome** | nome, produto, titulo, title, name |
| **Código** | codigo, sku, referencia, cod, id, codigodebarras |
| **Preço** | preco, preco de, valor, price, regularprice |
| **Preço promocional** | preco promocional, precopromocional, precodesconto, promocao, saleprice |
| **Estoque** | estoque, quantidade, qtd, stock, quantity |
| **Descrição** | descricao, detalhes, observacao, description |
| **Categoria** | categoria, secao, category, producttype |
| **Marca** | marca, fabricante, brand |
| **Link** | link, url, linkproduto, producturl |
| **Disponibilidade** | disponibilidade, situacao, stockstatus, availability |
| **Moeda** | moeda, currency |

> 💡 Maiúsculas, minúsculas, acentos e espaços não atrapalham: **"Preço de"**, **"preco"** e **"PREÇO"** são reconhecidos como a mesma coluna.

> ⚠️ **Confira a sugestão automática.** Se a sua planilha tiver duas colunas parecidas (por exemplo, "preço" e "preço promocional"), o sistema escolhe uma delas — a tela mostra qual, e você pode trocar ou deixar em branco.

### Campo em branco = não importar

Se você **não escolher** uma coluna para um campo, aquele dado simplesmente **não é importado**. O produto novo nasce com o padrão do sistema e o produto que já existe mantém o que está gravado.

O único campo que não pode ficar sem coluna é o **nome**.

> ⚠️ **Célula vazia na planilha também não apaga nada.** Se uma linha não tiver preço, o preço que já estava cadastrado continua. Para limpar um campo, edite o produto depois.

### Prévia das primeiras linhas

Abaixo dos campos aparece **"Primeiras linhas da sua planilha"**, com as **5 primeiras linhas** já traduzidas para os campos do sistema. Use essa prévia para confirmar que cada coluna caiu no lugar certo.

Quando estiver tudo certo, clique em **Conferir os dados**.

### Números na planilha

O sistema entende os dois formatos comuns:

* `59,90` (vírgula decimal);
* `1.234,56` (ponto de milhar e vírgula decimal);
* `1,234.56` (formato inglês).

> ⚠️ Com **um único separador**, o valor é ambíguo: `1.234` pode ser mil e duzentos e trinta e quatro ou um vírgula duzentos e trinta e quatro. O sistema decide pelo **último separador** e mostra o valor já convertido na prévia — confira antes de importar.

Se a célula não virar número, o valor é mantido como estava escrito e a linha aparece com problema na conferência, para você corrigir na planilha.

### Disponibilidade

A coluna de disponibilidade aceita palavras em português e em inglês, como:

* **Disponível:** disponível, em estoque, sim, 1, in stock, true;
* **Sem estoque:** indisponível, esgotado, sem estoque, fora de estoque, não, 0, out of stock.

> 💡 Palavra desconhecida **não vira "disponível"**: o campo é ignorado e o produto mantém o que já estava (ou nasce com o padrão). Isso evita reexibir na vitrine um produto que você marcou como esgotado.

---

## 🔍 Passo 3 — Revisar antes de importar

Ao clicar em **Conferir os dados**, o sistema analisa as linhas **sem gravar nada** e mostra os contadores:

| Contador | O que significa |
| --- | --- |
| **Linhas na planilha** | Quantas linhas de produto foram lidas |
| **Produtos novos** | Linhas cujo código ainda não existe no catálogo |
| **Já existem** | Linhas cujo código já está cadastrado em outro produto |
| **Com problema** | Linhas que não podem ser importadas |

### Aviso quando não há coluna de código

Se você não escolheu uma coluna de **código (SKU)**, aparece o aviso:

> _"Você não escolheu uma coluna de código (SKU). Sem ele não há como reconhecer produtos repetidos, então todas as linhas entrarão como produtos novos."_

> ⚠️ **Sem código, importar a mesma planilha duas vezes cria produtos repetidos.** Use o código sempre que possível.

### Linhas com problema

As linhas com problema aparecem em uma lista, cada uma com o **número da linha** e o motivo. A tela mostra **50 linhas**; se houver mais, use **Baixar relatório** para receber todas em uma planilha (`problemas-importacao.xlsx`).

O número da linha é o **mesmo da sua planilha**, então dá para abrir o arquivo, ir até aquela linha e corrigir.

**Código repetido dentro do arquivo:** se o mesmo código aparece em duas linhas, **só a primeira é usada** e a repetida entra na lista de problemas.

### Canal dos produtos novos

Na etapa **3. Revisão**, abaixo da prévia e antes das opções de duplicados, aparece o campo **Canal**. Escolha:

* **Sem canal (aparece em todas as conversas)** — padrão; os produtos novos entram no catálogo geral; ou
* um canal da empresa — os produtos criados por esta importação ficam ligados a esse canal.

A tela explica: **"Vale para os produtos criados agora. Produto que já existe mantém o canal que tem."** O canal escolhido vale para todos os produtos criados nessa importação; produtos existentes não mudam de canal nem no modo **Atualizar produtos existentes**. A planilha não tem uma coluna de canal por linha. Veja [Catálogo por Canal](catalogo-por-canal.md).

### Produtos que já existem

Quando há produtos com código já cadastrado, escolha o que fazer:

| Opção | O que acontece |
| --- | --- |
| **Pular produtos que já existem** (padrão) | Os produtos com código já cadastrado ficam **como estão**. Só os novos entram. É a opção mais segura |
| **Atualizar produtos existentes** | Os produtos com código já cadastrado **recebem os dados da planilha**, substituindo o que está gravado hoje |

Ao escolher **Atualizar produtos existentes**, a tela:

* avisa quais **campos poderão ser alterados**;
* exige marcar **"Entendi e quero atualizar os produtos que já existem"** antes de liberar o botão de importar.

> ⚠️ **Atualizar substitui os dados dos campos que você mapeou.** Se a planilha tem preço diferente do que está no sistema, o preço da planilha passa a valer. Campos **não mapeados** e **células vazias** não são alterados.

> 💡 **Atualizar exige também a permissão de editar.** Quem só pode criar consegue importar produtos novos, mas não sobrescrever os existentes.

### Importar

Clique em **Importar produtos**. A importação é feita **em blocos**, com uma barra de progresso e o texto **"Importando… bloco X de Y"**.

* Você pode acompanhar na tela;
* se algum bloco falhar, os blocos **já concluídos continuam valendo**.

---

## 📊 Passo 4 — Ver o resultado

Ao terminar, a tela mostra:

| Indicador | O que significa |
| --- | --- |
| **Criados** | Produtos que entraram no catálogo agora |
| **Atualizados** | Produtos que já existiam e receberam os dados da planilha |
| **Ignorados** | Produtos que já existiam e foram pulados |
| **Não importadas** | Linhas que não puderam ser gravadas (com o motivo na lista) |

Também aparece o aviso:

> _"Importar não publica nada no WhatsApp e não adiciona fotos. As fotos continuam sendo enviadas produto por produto, ao editar cada um."_

### Botões do resultado

| Botão | O que faz |
| --- | --- |
| **Baixar relatório** | Gera uma planilha com as linhas que deram problema e o motivo |
| **Tentar de novo** | Refaz a importação **a partir do primeiro bloco não confirmado** — o que já entrou não é importado de novo |
| **Importar outra planilha** | Limpa a tela para começar de novo com outro arquivo |

> ⚠️ **Atenção ao tentar de novo:** linhas **sem código (SKU)** podem entrar duas vezes se um bloco tiver falhado pela metade. O sistema avisa isso na própria tela. Por isso o código é tão importante.

---

## 🙅 O que a planilha não faz

| Não faz | Onde resolver |
| --- | --- |
| **Não envia fotos** | Edite o produto e envie a foto principal e as extras |
| **Não cria nem vincula coleções** | Edite o produto ou use **Coleções** |
| **Não marca produto como oculto** | Edite o produto e ligue **Ocultar este produto** |
| **Não publica no WhatsApp** | Use o envio para o catálogo do WhatsApp depois |
| **Não define um canal diferente por linha** | Escolha um **Canal** na etapa **3. Revisão**; ele vale para todos os produtos criados pela importação |
| **Não apaga produtos ausentes** | A planilha só cria e atualiza; ela não compara o catálogo com a lista |

> 💡 A coluna de **categoria** entra como texto no produto (mesma regra do cadastro manual). Se preferir, ajuste a categoria depois na edição do produto.

---

## 🧾 Erros comuns nas linhas

Estas mensagens aparecem na lista de problemas, sempre com o **número da linha**:

| Mensagem | O que fazer |
| --- | --- |
| **o nome do produto está em branco** | Preencha o nome naquela linha |
| **o nome passa de 256 caracteres** | Encurte o nome |
| **a descrição passa de 4096 caracteres** | Encurte a descrição |
| **o código passa de 256 caracteres** | Encurte o código |
| **o preço não é um número válido — escreva por exemplo 19,90** | Corrija a célula do preço |
| **o preço é maior do que o sistema aceita** | Revise o valor |
| **o preço promocional está acima do preço cheio** | Diminua a promoção ou aumente o preço |
| **a moeda precisa ter três letras, como BRL** | Use BRL, USD ou EUR |
| **o link precisa começar com http:// ou https://** | Corrija o endereço |
| **o estoque precisa ser um número inteiro igual ou maior que zero** | Use um número inteiro, sem vírgula |
| **a categoria passa de 100 caracteres** | Encurte a categoria |
| **a marca passa de 100 caracteres** | Encurte a marca |
| **este código já é de outro produto** | Troque o código ou deixe a célula vazia |
| **este código aparece mais de uma vez na planilha — só a primeira linha foi usada** | Apague a linha repetida |
| **não foi possível gravar esta linha** | Tente de novo; se continuar, revise os dados |

E, para o arquivo inteiro:

| Mensagem | O que fazer |
| --- | --- |
| **Nenhuma linha está pronta para importar. Corrija os problemas abaixo na planilha e envie de novo.** | Corrija as linhas apontadas e refaça o envio |
| **Você não tem permissão para esta ação no catálogo.** | Fale com o administrador |
| **Opção de importação inválida.** | Recarregue a página e comece de novo |
| **Nenhuma linha para importar.** | A planilha não tem linhas de produto |
| **Bloco de linhas acima do limite aceito.** | Recarregue a página e tente de novo |

---

## ❓ Perguntas frequentes

**Posso definir o canal dos produtos importados?**
Sim. Na etapa **3. Revisão**, escolha o **Canal** antes de importar. A escolha vale só para os produtos criados agora; os que já existem mantêm o canal que têm, mesmo com **Atualizar produtos existentes**. Veja [Catálogo por Canal](catalogo-por-canal.md).

**Preciso saber programar para importar uma planilha?**
Não. Você envia o arquivo, confere as colunas e clica em importar.

**Minha planilha só tem nome e preço. Funciona?**
Sim. Só o **nome** é obrigatório. Os campos sem coluna escolhida não são importados.

**A importação cria produtos repetidos?**
Só se você não usar a coluna de **código (SKU)**. Com código, o sistema reconhece o que já existe e, no modo **Pular**, não duplica.

**Posso importar a mesma planilha de novo depois?**
Sim. Com **Pular produtos que já existem**, nada é duplicado e nada é alterado. Com **Atualizar**, os dados são reaplicados.

**A importação apaga produtos que não estão na planilha?**
Não. A planilha só cria e atualiza. Ela não compara o catálogo com a lista — isso é o comportamento do feed da loja virtual.

**A planilha precisa ter todas as colunas do modelo?**
Não. O modelo é só uma ajuda. Você pode montar a sua planilha com as colunas que tiver.

**Posso importar mais de uma aba do mesmo arquivo?**
Não. Apenas a **primeira aba** é lida. Para outras abas, salve cada uma em um arquivo separado.

**O que acontece com as fotos?**
Nada. A planilha não traz imagens; as fotos continuam sendo enviadas produto por produto.

**Importar já publica no WhatsApp?**
Não. A importação é só para o catálogo do Whazing.

**Existe limite de tamanho do arquivo?**
Os arquivos analisados **não informam** um limite de tamanho para a planilha. O que existe é o limite de **5.000 linhas** por importação.

---

## ⚠️ Cuidados importantes

* **Use o código (SKU).** É o que evita duplicar produtos e permite atualizar os existentes.
* **Confira a etapa de revisão.** Ela mostra os produtos novos, os que já existem e as linhas com problema — nada é gravado antes disso.
* **Prefira "Pular produtos que já existem"** na primeira importação. Atualizar é para quando você tem certeza de que a planilha é a versão correta.
* **Célula vazia não apaga dado.** Se quiser limpar um campo, edite o produto.
* **Importar não publica no WhatsApp e não envia fotos.**

---

## 👣 Próximos passos

* [Catálogo por Canal](catalogo-por-canal.md)
* [Importar Produtos da Loja](importar-produtos-da-loja.md)
* [Produtos e Coleções](produtos-e-colecoes.md)
* [Catálogo no WhatsApp](whatsapp-plus.md)
* [Link Público e Vitrine](link-publico.md)
