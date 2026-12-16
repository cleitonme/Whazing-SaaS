---
description: Como importar contatos usando uma planilha Excel ou CSV no WHAZING
icon: file-import
---

# Importar Contatos

A importação permite cadastrar ou atualizar **vários contatos de uma vez** usando uma planilha do **Excel** (`.xlsx` ou `.xls`) ou um arquivo **CSV**.

O processo agora acontece em **quatro etapas**: você envia a planilha, confere qual coluna corresponde a cada campo do contato, revisa o que será feito antes de confirmar e acompanha o resultado. Assim, você vê o que vai ser importado antes de alterar qualquer cadastro.

> 💡 **Importante:** a importação pode **criar contatos novos** e **atualizar contatos que já existem**. Na etapa de revisão, você escolhe o que fazer com os contatos já cadastrados e precisa confirmar antes de atualizar.

***

## 🧭 1. Antes de começar

1. Abra **Contatos** no menu lateral.
2. Clique em **Importar / Exportar** e depois em **Importar**.
3. A janela **Importar contatos por planilha** será aberta. Ela começa na etapa **Planilha**.

Se uma importação anterior ainda estiver em andamento, a janela abre direto em **Resultado** para você acompanhar o andamento.

> ℹ️ Se quiser ver um exemplo pronto, clique em **Baixar modelo**. Ele baixa uma planilha Excel chamada `modelo-contatos.xlsx`, com uma aba **Modelo** e três exemplos de preenchimento.

***

## 📄 2. Etapa **Planilha**: envie o arquivo

1. Em **Selecionar planilha**, escolha o seu arquivo **.xlsx**, **.xls** ou **.csv**.
2. O sistema lê o arquivo **no seu navegador**. Enquanto isso, aparece o aviso **“Lendo a planilha...”**.
3. Quando terminar, aparece a mensagem **“Planilha lida: X linha(s) e Y coluna(s).”**
4. Clique em **Continuar** para ir para a etapa **Colunas**.

Regras do arquivo:

* O sistema lê **somente a primeira aba** da planilha, quando o arquivo é do Excel.
* A **primeira linha preenchida** deve conter os nomes das colunas.
* Linhas totalmente em branco são ignoradas.
* O arquivo precisa ter pelo menos uma linha de dados.
* O limite é de **5.000 linhas** de dados. Se passar disso, a mensagem pede para dividir o arquivo em partes menores.

Em **Importações recentes**, você vê as últimas importações feitas pela empresa. Cada item mostra a data e a hora, a situação e o resumo (**linhas, criados, atualizados e ignorados**). As situações possíveis são: **Na fila**, **Em andamento**, **Concluída**, **Concluída com pendências**, **Falhou** ou **Rascunho**.

### Erros ao ler a planilha

| Mensagem | O que significa |
| --- | --- |
| **A planilha não tem abas** | O arquivo não tem nenhuma aba para ler. |
| **A planilha está vazia** | Nenhuma célula preenchida foi encontrada. |
| **A planilha não tem linhas de dados** | Só existe o cabeçalho. Inclua pelo menos um contato. |
| **Arquivo de planilha inválido** | O arquivo está danificado ou não é uma planilha válida. |
| **A planilha tem mais de 5.000 linhas. Divida o arquivo.** | O limite de linhas foi ultrapassado. |

> 💡 **Dica:** o modelo baixado já traz as colunas **Nome**, **Telefone**, **E-mail**, **CPF/CNPJ** e **Data de nascimento**, com exemplos de datas nos formatos aceitos.

***

## 🗂️ 3. Etapa **Colunas**: diga o que é cada coluna

Nesta etapa, o sistema mostra os campos do contato e você escolhe **de qual coluna da planilha** vem cada informação. O sistema já tenta adivinhar pelo nome do cabeçalho (por exemplo, `nome`, `telefone`, `email`, `cpf`, `nascimento`), mas você pode trocar a escolha.

| Campo do contato | Para que serve | Dica exibida na tela |
| --- | --- | --- |
| **Nome** | Nome do contato. É recomendado mapear. | Sem nome, o telefone vira o nome do contato. |
| **Telefone** | Número do WhatsApp. | Telefone com **DDI e DDD**. Quando a validação no WhatsApp está ligada, a linha só entra se o número existir no WhatsApp. |
| **E-mail** | Endereço de e-mail do contato. | Precisa ser um e-mail válido. |
| **CPF/CNPJ** | Documento do contato. | Documento inválido é ignorado e aparece no relatório. |
| **Data de nascimento** | Data de nascimento do contato (usada, por exemplo, nos Avisos de Aniversário). | Aceita data do Excel, `DD/MM/AAAA` ou `AAAA-MM-DD`. |

### Quando a linha pode ser importada

Cada linha precisa ter:

* **um telefone válido**; ou
* **nome e um e-mail válido** (para contatos somente com e-mail, sem telefone).

Se não houver telefone nem e-mail mapeados, ou se houver e-mail sem nome, aparece o aviso: **“Mapeie um telefone ou um e-mail (com nome) para que os contatos possam ser importados.”** O botão **Conferir planilha** fica bloqueado até essa regra ser atendida.

### Formato das datas

Quando a coluna de **Data de nascimento** é mapeada, aparece o campo **Formato das datas**. Ele define a ordem usada quando a data vem com barras ou pontos, como `03/04/1990`:

* **Dia/Mês/Ano** (padrão);
* **Mês/Dia/Ano**;
* **Ano-Mês-Dia**.

Datas no formato `AAAA-MM-DD` são reconhecidas direto. Se o dia e o mês puderem ser confundidos, aparece o aviso **“Há datas em que dia e mês podem ser confundidos. Confira o formato escolhido antes de importar.”**

> ⚠️ Confira o formato antes de importar. Por exemplo, `03/04/1990` pode ser 3 de abril ou 4 de março, conforme a configuração escolhida.

### Informações adicionais

As colunas que **não foram usadas** em nenhum dos campos acima e que têm algum dado preenchido aparecem na lista **Informações adicionais**. Elas viram informações extras do contato (como empresa, cargo ou cidade).

* Você pode **renomear** o nome de cada informação no campo **Nome da informação**.
* Pode **remover** uma informação pelo ícone de lixeira, se não quiser importá-la.
* Colunas totalmente vazias não entram na lista.

O sistema bloqueia o avanço e mostra um aviso quando:

* **Um nome de informação adicional está vazio** — “Informe um nome”.
* **Dois campos usam a mesma coluna da planilha** — aparece um aviso com os nomes dos campos repetidos.
* **Duas informações adicionais têm o mesmo nome** — cada nome só pode ser usado uma vez por contato.

### Validar números no WhatsApp

A opção **Validar números no WhatsApp** vem **ligada** por padrão.

* **Ligada (recomendado):** só entram números que existem no WhatsApp. A consulta deixa a importação mais lenta, porque cada número é verificado.
* **Desligada:** todos os números são importados sem essa verificação, o que acelera planilhas grandes.

> ⚠️ Com a validação desligada, números que não existem no WhatsApp também são cadastrados. Use essa opção apenas quando tiver certeza de que os números são válidos.

Ainda nesta etapa aparece a **Prévia das primeiras linhas**, que mostra como ficaram as primeiras linhas da planilha com as colunas já organizadas. Quando tudo estiver certo, clique em **Conferir planilha**.

***

## ✅ 4. Etapa **Revisão**: confira o que será feito

O sistema analisa as linhas e mostra um resumo antes de importar:

* **Linhas:** total de linhas analisadas;
* **Novos:** contatos que serão criados;
* **Já existem:** contatos que já estão cadastrados;
* **Com pendência:** linhas com erro ou aviso.

Se nenhuma linha puder ser importada, aparece o aviso **“Nenhuma linha válida para importar. Corrija a planilha e confira de novo.”** e o botão **Importar** fica bloqueado.

### Pendências e relatório

Em **Pendências por linha**, cada problema aparece com o número da linha, a mensagem e a situação. Os itens com ícone de **alerta laranja** são avisos; os com ícone de **erro vermelho** impedem a importação da linha.

Alguns exemplos de mensagens:

| Mensagem | O que aconteceu |
| --- | --- |
| **Sem telefone ou e-mail; linha ignorada** | A linha não tem telefone nem e-mail. |
| **Sem nome e sem telefone; linha ignorada** | Faltou nome e também faltou telefone. |
| **E-mail inválido e sem telefone para contato** | O e-mail está inválido e não há telefone para o contato entrar. |
| **E-mail inválido ignorado; o contato entrou pelo telefone** | O telefone foi usado; o e-mail inválido foi deixado de fora. |
| **CPF/CNPJ inválido ignorado** | O documento foi deixado de fora do cadastro. |
| **Data de nascimento inválida ignorada** | A data não foi reconhecida e ficou de fora. |
| **Contato repetido na planilha; esta linha foi ignorada** | O mesmo contato aparece mais de uma vez no arquivo. Só a primeira ocorrência é usada. |
| **Número não encontrado no WhatsApp** | A validação no WhatsApp está ligada e o número não foi encontrado. |

Clique em **Baixar relatório** para baixar uma planilha Excel com **Linha**, **Situação** e **Problema** de cada pendência. Na tela, a lista mostra até 50 pendências e avisa quando existem mais.

Abaixo aparece a **Prévia dos contatos**, com as primeiras linhas já organizadas e a situação de cada uma.

### O que fazer com contatos que já existem

Escolha uma das opções:

| Opção | O que faz |
| --- | --- |
| **Atualizar existentes** (padrão) | Os contatos já cadastrados recebem os dados da planilha. **Campo em branco não apaga** o que já está gravado. |
| **Pular existentes** | Os contatos já cadastrados não são alterados. Só os novos são criados. |

Ao escolher **Atualizar existentes**, aparece a lista **“Campos que podem ser atualizados”** e você precisa marcar **“Confirmo que quero atualizar os contatos que já existem”**. Sem essa confirmação, o botão **Importar** fica bloqueado.

> ⚠️ A lista de campos que podem ser atualizados não inclui **Telefone** e **E-mail**, que são usados para identificar o contato.

### Aplicar a todos os contatos importados (opcional)

Você pode definir configurações que valem para **todos os contatos desta importação**:

| Opção | Para que serve | Observações |
| --- | --- | --- |
| 🏷️ **Etiquetas** | Classifica os contatos com as etiquetas escolhidas. | Pode escolher várias. |
| 🧳 **Carteira** | Define o responsável pelos contatos. | Apenas **1** responsável. |
| 📋 **KANBAN compartilhado** | Coloca os contatos em uma etapa do Kanban (CRM). | Apenas **1** etapa. |
| 🗂️ **Kanban Pro** | Coloca os contatos em um quadro e uma etapa do Kanban Pro. | Escolha o **quadro** e depois a **etapa**. |

Se deixar uma opção vazia, nada é aplicado naquele item. As listas respeitam o que o seu usuário pode acessar.

> ℹ️ **Precisa de confirmação no backend:** o frontend não mostra se as etiquetas, a carteira ou o Kanban escolhidos **substituem** os valores atuais de um contato que já existe ou se são somados a eles.

Quando estiver tudo certo, clique em **Importar**. Para mudar algo nas colunas, use **Voltar às colunas**.

***

## ⏳ 5. Importação em segundo plano

Depois de clicar em **Importar**, a importação é enviada em blocos e processada pelo servidor. Durante o envio, aparece a mensagem:

**“Importando em segundo plano. Você pode fechar esta janela; a importação continua.”**

A tela mostra uma barra de progresso, o contador **“X de Y”** e, quando disponível, quantos contatos já foram criados, atualizados e ignorados.

Se fechar e abrir a janela de novo enquanto a importação está em andamento, ela retorna para a etapa **Resultado** e continua acompanhando o mesmo processamento.

### Planilha já importada

Se o sistema reconhecer que **o mesmo arquivo** já foi importado recentemente, aparece a janela **Planilha já importada** com a data e as contagens da importação anterior. Escolha:

* **Cancelar** — não importa de novo;
* **Importar mesmo assim** — continua com a nova importação.

### Se ocorrer um erro

Na etapa **Resultado**, aparece a mensagem de erro e, quando possível, o botão **Tentar de novo**. O aviso explica: **“Os blocos já confirmados foram importados. Tentar de novo retoma do primeiro bloco não confirmado.”** Ou seja, o que já foi importado não é refeito.

***

## 📊 6. Etapa **Resultado**: veja o que aconteceu

Ao terminar, a tela mostra quatro contadores:

* **Criados:** contatos novos cadastrados;
* **Atualizados:** contatos existentes que receberam os dados da planilha;
* **Ignorados:** linhas que não foram importadas;
* **Com pendência:** linhas com erro ou aviso.

Também aparece o aviso **“Os contatos importados já aparecem na lista.”** A lista de contatos é atualizada quando há contatos criados ou atualizados.

As pendências continuam disponíveis, com **Baixar relatório**, e uma notificação confirma o fim da importação com a contagem de criados e atualizados.

Para terminar, use:

* **Tentar de novo** — aparece quando houve erro e ainda dá para continuar do primeiro bloco não confirmado;
* **Importar outra planilha** — limpa os dados da tela e volta para a etapa **Planilha**.

***

## 🔎 O que ainda precisa ser confirmado no backend

O frontend não mostra estas regras; confirme no backend antes de publicar como definitivo:

* **Como um contato existente é identificado:** se a busca é feita pelo telefone, pelo identificador LID do WhatsApp, pelo e-mail, ou por uma combinação deles.
* **Contatos somente com e-mail:** se a busca considera apenas contatos sem telefone, como dizia a documentação anterior.
* **Regra de atualização:** quais campos exatamente são sobrescritos, como as **Informações adicionais** são tratadas no contato existente e se campos em branco preservam o valor atual em todos os casos.
* **Etiquetas, carteira e Kanban:** se os valores escolhidos substituem os atuais ou são adicionados.
* **Limite de tamanho do arquivo:** o frontend não exibe um limite em MB.
* **Funcionamento do segundo plano:** tempo de retenção dos dados, comportamento ao fechar o navegador e regras de retomada no servidor.

***

## ❓ Perguntas frequentes

**Posso importar um contato só com e-mail, sem telefone?**
Sim. Mapeie **Nome** e **E-mail** e deixe a coluna de telefone sem mapear ou vazia nas linhas. Cada linha somente com e-mail precisa de nome e de um e-mail válido.

**Preciso colocar o código do país no telefone?**
Sim. Informe o telefone com **DDI e DDD** (por exemplo, `55` para Brasil) e use apenas números.

**Posso importar uma planilha do Excel (`.xlsx`)?**
Sim. O sistema aceita **.xlsx**, **.xls** e **.csv**. Ele lê a primeira aba do arquivo.

**Posso importar mais de uma aba?**
Não. Somente a primeira aba é lida.

**As etiquetas antigas do contato são mantidas?**
O frontend não confirma essa regra para a nova importação. Confirme no backend antes de usar etiquetas em contatos que já existem.

**O que acontece com uma linha repetida dentro da mesma planilha?**
Só a primeira ocorrência é usada. As repetições aparecem como **“Contato repetido na planilha; esta linha foi ignorada”**.

**A importação apaga contatos?**
Não. Ela só cria e atualiza. Para excluir, use as ações da [lista de contatos](lista-de-contatos.md).

**Quem pode importar?**
Quem tem acesso à tela de Contatos. Em empresas com a tela restrita por configuração, apenas administradores e supervisores entram na página.

***

## ✅ Resumo rápido

| Quero... | Onde |
| --- | --- |
| Baixar uma planilha de exemplo | **Importar → Planilha → Baixar modelo** |
| Importar um arquivo | **Importar → Planilha → Selecionar planilha** |
| Escolher de qual coluna vem cada campo | **Colunas** |
| Criar informações extras | **Colunas → Informações adicionais** |
| Conferir antes de importar | **Colunas → Conferir planilha** |
| Evitar números sem WhatsApp | **Colunas → Validar números no WhatsApp** (ligado) |
| Escolher o que fazer com contatos existentes | **Revisão → Atualizar existentes** ou **Pular existentes** |
| Classificar todos de uma vez | **Revisão → Aplicar a todos os contatos importados** |
| Baixar os problemas encontrados | **Revisão** ou **Resultado** → **Baixar relatório** |
| Acompanhar a importação | **Resultado** (a janela pode ser fechada e reaberta) |
| Ver os contatos importados | [Lista de Contatos](lista-de-contatos.md) |

> 💬 Em caso de dúvidas, consulte nossa documentação oficial ou fale com o atendimento oficial: [whazing.com.br/#contact](https://www.whazing.com.br/#contact) · WhatsApp/telefone: [+55 48 3197-0877](https://wa.me/554831970877) ou [+55 48 3197-0599](https://wa.me/554831970599) — segunda a sexta-feira, das 09h às 17h (horário de Brasília – BRT).
