---
description: Como configurar e usar o envio automático de mensagens de aniversário aos contatos
icon: birthday-cake
---

# 🎂 Disparo de mensagens de aniversário

O módulo **Avisos de Aniversário** envia mensagens automáticas para os contatos que têm a **data de nascimento** cadastrada.

Ele serve para parabenizar clientes sem precisar disparar uma campanha manual todo mês. Você configura uma vez o canal, o dia, o horário, a sequência de mensagens e o ritmo de envio. Depois, é só ativar.

> 💡 **Aviso da própria tela:** só recebem os contatos que aceitam campanhas. Quem não tem data de nascimento, não tem número ou pediu para não receber é ignorado e aparece no relatório.

> ⚠️ **Envio em massa tem risco.** Mensagens automáticas também podem gerar denúncias e bloqueio do número no WhatsApp. Use intervalos, um limite diário e mensagens que façam sentido para quem recebe. Nenhuma configuração elimina o risco.

***

## 📍 Onde encontrar

* No menu, procure o card **Avisos de Aniversário** — ele pode aparecer na busca por “aniversário”, “parabéns”, “data de nascimento” ou “birthday”.
* A tela é restrita aos perfis **admin** e **supervisor**.
* A disponibilidade do módulo no plano ou como adicional **não aparece nesta tela**. Se o módulo não abrir para você, confirme no seu plano ou com o suporte.

***

## 🖥️ Tela inicial

A tela lista os avisos de aniversário já criados. No topo ficam os botões **Atualizar** e **Novo aviso**.

| Coluna | O que mostra |
| --- | --- |
| **Nome** | O nome que você deu ao aviso |
| **Canal** | O WhatsApp escolhido; quando é oficial, aparece a etiqueta **API Oficial** |
| **Situação** | Rascunho, Ativo, Pausado ou Encerrado |
| **Quando envia** | “No dia, às HH:MM” ou “X dia(s) antes, às HH:MM” |
| **Envios** | Quatro contadores: **Agendado** (azul), **Enviado** (verde), **Falhou** (vermelho) e **Ignorado** (cinza) |
| **Ações** | Botões para gerenciar o aviso |

Quando não há nenhum aviso criado, a tela mostra **“Nenhum aviso de aniversário criado”** e a dica **“Crie um aviso para parabenizar seus contatos automaticamente.”**

### Situações de um aviso

| Situação | Significado |
| --- | --- |
| **Rascunho** | Configurado, mas ainda não ativado |
| **Ativo** | Em funcionamento |
| **Pausado** | Pausado temporariamente e pode ser ativado de novo |
| **Encerrado** | Finalizado; não pode ser reativado |

### Ações de cada aviso

Os botões aparecem conforme a situação:

| Ação | Quando aparece | O que faz |
| --- | --- | --- |
| 📊 **Relatório** | Sempre | Abre o relatório de envios do aviso |
| ✏️ **Editar** | Quando o aviso não está ativo | Abre a configuração para mudar |
| ▶️ **Ativar** | Em rascunho ou pausado | Ativa o aviso e valida a configuração |
| ⏸️ **Pausar** | Quando está ativo | Pausa o aviso |
| ⏹️ **Encerrar** | Quando está ativo ou pausado | Encerra o aviso e cancela o que ainda não foi enviado |
| 📄 **Duplicar** | Sempre | Cria uma cópia como rascunho |
| 🗑️ **Excluir** | Quando o aviso não está ativo | Apaga a configuração, a sequência e o histórico |

Ao **encerrar**, a tela confirma: *“O que ainda não foi enviado será cancelado e o aviso não poderá ser reativado. Para usar de novo, duplique a configuração.”*

Ao **excluir**, a tela confirma: *“A configuração, a sequência e o histórico de envios serão apagados.”*

Ao **duplicar**, o sistema avisa: **“Aviso duplicado como rascunho.”**

> 💡 Ao **ativar**, o sistema confere a configuração inteira no servidor: formatos aceitos pelo canal, templates e canal conectado. Se algo estiver errado, a ativação é recusada e a mensagem de erro explica o motivo.

***

## ➕ Como criar um aviso (passo a passo)

Clique em **Novo aviso**. A janela **Novo aviso de aniversário** abre em tela cheia e tem cinco partes: **Aviso e canal**, **Quando enviar**, **Ritmo de envio**, **Atendimento** e **Sequência de mensagens**.

No rodapé ficam os botões **Cancelar**, **Enviar teste**, **Salvar rascunho** e **Salvar e ativar**. Eles ficam disponíveis quando você preenche o nome, escolhe o canal, usa somente formatos aceitos pelo canal e mantém o intervalo mínimo menor ou igual ao máximo.

### 1️⃣ Aviso e canal

* **Nome do aviso** — obrigatório. Serve para identificar o aviso na lista.
* **Canal de WhatsApp** — escolha o número que vai enviar. As opções mostram o nome do canal, se é **API Oficial** (ou o tipo do canal) e a situação do canal. Se só houver um canal disponível, ele já vem selecionado.
  * Depois que o aviso já foi ativado alguma vez, o campo de canal fica bloqueado para edição.
* **Aviso do canal escolhido** — mostra um quadro azul com as orientações e a lista de formatos disponíveis naquele canal (veja abaixo).

#### Canal oficial × canal não oficial

* **API Oficial do WhatsApp** — a própria tela explica: *“O aviso parte da empresa, então só templates aprovados pela Meta podem ser enviados. Texto livre, imagem e botões exigem que o contato tenha escrito nas últimas 24 horas.”*
* **WhatsApp não oficial** — a tela explica: *“Texto e imagem ou arquivo estão disponíveis. Os botões dependem do tipo do canal.”*

O quadro azul do canal mostra cada formato com um ícone de **confirmação** (disponível) ou de **recusa** (indisponível). Quando um formato não está disponível, aparece também o motivo informado pelo servidor.

### 2️⃣ Quando enviar

* **Antecedência** — escolha **No próprio dia** ou de **1 a 30 dias antes**.
* **Horário** — hora do envio. O valor inicial é **09:00**.

A tela informa que o dia e o horário seguem o **horário do sistema**, o mesmo usado no envio das campanhas. Também informa duas regras:

* Quem nasceu em **29/02** é avisado em **28/02** nos anos não bissextos.
* Se o horário de hoje já passou quando você ativar o aviso pela primeira vez, o **primeiro envio é amanhã**.

### 3️⃣ Ritmo de envio

Os envios são espalhados ao longo do tempo, com um intervalo **sorteado** entre os valores mínimo e máximo.

* **Mínimo** e **Máximo** — faixa de tempo em **segundos** entre um envio e outro. Começam em **45** e **90** segundos. O mínimo não pode ser maior que o máximo; se ficar, a tela mostra **“O tempo mínimo não pode ser maior que o tempo máximo.”**
* **Limite diário (opcional)** — máximo de envios por dia. Pode ficar vazio para não ter limite. Quem passar do limite é **ignorado** e aparece no relatório.

> 💡 Avisos no mesmo canal entram em **fila**, um depois do outro.

### 4️⃣ Atendimento

Escolha o que deve acontecer com o atendimento do contato:

| Opção | O que acontece |
| --- | --- |
| **Não mudar nada** | O atendimento fica exatamente como está, antes e depois do envio |
| **Entrar na fila de atendimento** | Quem não tiver atendimento em andamento fica pendente na fila que você escolher no campo **Fila** |
| **Ser encerrado** | Quem não tiver atendimento em andamento fica com o atendimento fechado |

> ⚠️ **Regra exibida na tela:** se o contato já estiver em atendimento **aberto ou pendente**, nada é alterado — o envio não interrompe uma conversa em andamento.

Quando a sequência tem **mais de uma mensagem**, aparece também a opção **Parar as mensagens seguintes se o contato responder**:

* Quem responder não recebe as mensagens que faltam.
* Os outros contatos seguem normalmente.
* A verificação acontece antes de cada mensagem seguinte. Se o tempo entre as mensagens for muito curto, o contato pode não ter tempo de responder antes do próximo envio.

### 5️⃣ Sequência de mensagens

Aqui você monta as mensagens que o contato vai receber, na ordem em que aparecem. O aviso aceita de **1 a 10 etapas**.

Use os botões de **seta para cima** e **seta para baixo** para mudar a ordem, a **lixeira** para remover uma etapa e **Adicionar etapa** para incluir outra. A única etapa da sequência não pode ser removida.

Em cada etapa, escolha o **Formato**:

* **Texto** — escreva a mensagem no campo **Texto da mensagem**. O campo pede um texto antes de salvar.
* **Imagem ou arquivo** — envie o arquivo no campo **Imagem ou arquivo**. A **Legenda (opcional)** fica em outro campo. Se o envio do arquivo falhar, a tela mostra **“Não foi possível enviar o arquivo.”**
* **Botões** — monte a mensagem que o contato vai ver:
  * **Imagem de cabeçalho (opcional)** — aceita JPG, JPEG, PNG, WEBP e imagens de até 5 MB. Dá para remover a imagem.
  * **Mensagem Principal** — o texto principal.
  * **Abaixo da mensagem principal** — texto de rodapé.
  * **Botões** — clique em **+** para adicionar botões e na lixeira para remover. Cada botão tem **Tipo de botão**, **Texto** e mais um campo conforme o tipo:
    * **Resposta** — campo **Resposta** (identificador do botão);
    * **Cópia** — campo **Texto Copiar**;
    * **Chamada** — campo **Número telefone**;
    * **Link** — campo **URL**.
* **Template aprovado (API Oficial)** — disponível apenas para canal oficial. Escolha o template na lista; os itens mostram o **nome** e o **idioma**, e os templates não suportados aparecem desabilitados com o motivo. Depois de escolher, a tela mostra o texto do corpo do template e pede o valor de cada variável encontrada no cabeçalho e no corpo. Para cabeçalho de mídia, o campo pede o **link público** da imagem, vídeo ou documento; para cabeçalho de texto com variável, pede o valor da variável.

> 💡 **Variáveis disponíveis nos textos:** `{{firstname}}`, `{{name}}` e `{{birthday}}`. Essas mesmas variáveis são aceitas nos campos de variável do template.

**Intervalo até a próxima etapa** — aparece entre uma etapa e a seguinte. Defina o **Mínimo** e o **Máximo** em segundos; o sistema sorteia um valor dentro da faixa. Novas etapas começam com 3 e 8 segundos.

Os formatos disponíveis dependem do canal escolhido. Se você trocar de canal e uma etapa ficar incompatível, ela aparece com erro e o botão de salvar fica bloqueado até você ajustar ou remover a etapa.

***

## 💾 Salvar, testar e ativar

* **Salvar rascunho** — grava o aviso sem ativar. A tela mostra **“Aviso salvo.”**
* **Salvar e ativar** — grava e tenta ativar. Se a ativação for recusada, o aviso fica salvo como rascunho e a tela mostra o motivo do erro.
* **Enviar teste** — abre a janela **Enviar teste**.

### 🧪 Enviar teste

O teste envia a **sequência** para um destino escolhido de duas formas:

* **Contato existente** — clique em **Escolher contato**, busque e selecione um contato. O botão **Trocar** permite escolher outro.
* **Informar número** — digite o número com **código do país**, por exemplo `5511999999999`. O número precisa ter pelo menos 8 dígitos.

A própria tela explica:

* O teste envia a **sequência salva**.
* O teste **não conta** como envio de aniversário, **não aparece no relatório** e **não impede o envio real**.
* Ao enviar o teste, o sistema **grava a configuração atual antes de disparar**.
* No fim, aparece a mensagem **“Teste enviado: X de Y mensagens.”**

> 💡 Use o teste para conferir textos, mídias, botões, templates e intervalos antes de ativar o aviso.

***

## 📊 Relatório do aviso

Clique no botão **Relatório** na lista para abrir a tela do aviso. No topo aparecem o nome do aviso, o canal, a situação e os botões **Atualizar** e **Voltar**.

### Totais

O relatório mostra cartões com:

| Cartão | O que significa |
| --- | --- |
| **Agendado** | Mensagens que estão na fila para envio |
| **Enviado** | A mensagem saiu para o provedor do canal |
| **Entregues** | Confirmadas como entregues pelo canal (inclui as lidas) |
| **Lidas** | Confirmadas como lidas pelo canal |
| **Sem confirmação** | Enviadas, mas o canal ainda não confirmou a entrega |
| **Falhou** | Envios com falha |
| **Ignorado** | Contatos que ficaram de fora (por exemplo, por limite diário ou por não aceitarem campanhas) |
| **Cancelado** | Envios cancelados |

> 💡 **Enviado não é o mesmo que entregue ou lido.** A tela só mostra “Entregue” ou “Lido” quando o canal confirma. Sem confirmação, o envio fica em “Sem confirmação”. Os totais acompanham os filtros aplicados.

### Filtros

* **Situação** — Agendado, Enviando, Enviado, Falhou, Ignorado ou Cancelado;
* **Etapa** — Etapa 1, Etapa 2 etc., conforme a quantidade de etapas do aviso;
* **Aniversário de** e **Aniversário até** — intervalo de datas do aniversário;
* **Filtrar por contato** — escolha um contato;
* **Filtrar** — aplica os filtros;
* **Limpar** — apaga os filtros e atualiza a lista.

### Tabela de envios

| Coluna | O que mostra |
| --- | --- |
| **Contato** | Nome e número do contato |
| **Aniversário** | Data do aniversário considerada no ciclo |
| **Etapa** | Número da etapa e formato da mensagem |
| **Canal** | Nome e tipo do canal usado |
| **Situação** | Agendado, Enviando, Enviado, Falhou, Ignorado ou Cancelado |
| **Entrega** | Aguardando, Entregue, Lido, Erro na entrega — ou “Sem confirmação” quando o canal não informou; aparece como “-” quando a mensagem ainda não foi enviada |
| **Agendado para** | Data e hora previstas para o envio |
| **Enviado em** | Data e hora em que a mensagem saiu |
| **Motivo / erro** | Mensagem de erro, quando houver; se houve mais de uma tentativa, aparece também um selo com o número de tentativas |

Quando há mais registros do que os exibidos, aparece o botão **Carregar mais**. Sem resultados, a tela mostra **“Nenhum registro para os filtros escolhidos”**.

***

## ✅ Checklist antes de ativar

1. O contato tem **data de nascimento** cadastrada e aceita receber campanhas.
2. O **canal** escolhido está conectado e aceita os formatos usados nas etapas.
3. O **horário** e a **antecedência** estão de acordo com o que você quer enviar.
4. O **intervalo mínimo** é menor ou igual ao **máximo** e o **limite diário** foi definido, se necessário.
5. A **sequência** está na ordem certa e as variáveis foram revisadas.
6. Você enviou um **teste** e recebeu as mensagens como esperado.
7. A opção de **atendimento** e, se houver várias etapas, a regra de **parar ao responder** estão configuradas.

***

## ❓ O que precisa ser confirmado no backend

O frontend não mostra todos os detalhes de funcionamento. Estes pontos não foram confirmados e devem ser conferidos no backend ou com o suporte antes de prometer um comportamento:

* **Disponibilidade por plano ou adicional** — esta tela não exibe aviso de contratação nem bloqueio por plano.
* **Regra completa de quem é ignorado** — a tela informa que contatos sem data de nascimento, sem número ou que pediram para não receber são ignorados e aparecem no relatório, mas não detalha como cada caso é registrado.
* **Tentativas e reenvios** — o relatório mostra um selo de tentativas, mas a tela não explica quantas tentativas são feitas, o intervalo entre elas nem em quais erros há nova tentativa.
* **Fuso horário** — a tela diz apenas que segue o horário do sistema, o mesmo das campanhas; não informa qual fuso é usado.
* **Encerramento** — a tela avisa que o que ainda não foi enviado é cancelado e que o aviso não pode ser reativado, mas não detalha o que acontece com um envio que já está saindo no momento do encerramento.
* **Capacidades e motivos por canal** — a lista de formatos disponíveis e os motivos de indisponibilidade vêm do servidor e dependem do tipo e da configuração de cada canal.
* **Templates e cabeçalho de mídia** — a tela mostra os campos de variáveis do cabeçalho e do corpo, mas não confirma o comportamento de outros componentes do template (como botões ou rodapé).
* **Contagem de “Agendado” e “Ignorado”** na lista inicial — os contadores vêm do servidor; a tela não explica se incluem ciclos anteriores nem por quanto tempo ficam visíveis.

***

## 📄 Veja também

* [Campanhas](README.md) — visão geral dos tipos de campanha
* [Relatórios e acompanhamento](relatorios-e-acompanhamento.md) — onde acompanhar cada tipo de envio
* [Importar Contatos](../../gestao/contatos/importarcontatos.md) — inclua a coluna `aniversario` na importação da planilha
