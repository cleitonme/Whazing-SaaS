---
description: Como criar, agendar e acompanhar campanhas de e-mail
icon: envelope-open-text
---

# Campanha de E-mail

Campanha de e-mail é o envio de um **e-mail marketing** para uma lista de contatos, usando uma **conta de e-mail cadastrada** no Whazing.

## ✅ Pré-requisitos

| Requisito | O que significa |
| --- | --- |
| **Conta de e-mail cadastrada** | Precisa existir pelo menos uma **conta de e-mail** em **Canais**. Sem conta, o editor avisa: _"Nenhum canal de e-mail cadastrado — cadastre um em Canais antes de continuar."_ |
| **Adicional "E-mail"** | O recurso é vendido como adicional. Sem ele, a tela mostra como contratar |
| **Contatos com e-mail** | Só quem tem e-mail cadastrado recebe |
| **Perfil admin ou supervisor** | A tela é restrita a esses perfis |

> 💡 A conta de e-mail usada no envio é a mesma configurada em [E-mail — atendimento por e-mail](../../../canais-disponiveis/email.md).

## 📍 Onde encontrar

Menu **Campanhas → E-mail**.

## 🖥️ Tela inicial

| Coluna | O que mostra |
| --- | --- |
| **Nome** | Nome interno da campanha |
| **Assunto** | Assunto do e-mail |
| **Status** | Rascunho, Agendada, Enviando, Pausada, Finalizada ou Cancelada |
| **Contatos** | Quantos contatos estão na campanha |
| **Enviados** | Quantos e-mails já saíram |
| **Abertos** | Quantas aberturas foram registradas |
| **Cliques** | Quantos cliques em links foram registrados |

No topo ficam os botões **Atualizar**, **Templates** (galeria de modelos de e-mail) e **Nova campanha**.

### Ações de cada campanha

| Ação | O que faz | Quando aparece |
| --- | --- | --- |
| 👥 **Destinatários** | Abre a lista de contatos da campanha | Sempre |
| 📊 **Dashboard** | Abre o resumo de resultados | Sempre |
| ✏️ **Editar** | Abre o editor | Só em **rascunho** |
| ▶️ **Ativar** | Começa o envio (ou agenda, se houver data) | Em **rascunho** e **pausada** |
| ⏸️ **Pausar** | Pausa o envio | Em **agendada** e **enviando** |
| ⛔ **Cancelar** | Cancela os envios pendentes | Em **agendada**, **enviando** e **pausada** |
| 📄 **Duplicar** | Cria uma cópia da campanha | Sempre |
| 🗑️ **Excluir** | Apaga a campanha (confirmação obrigatória) | Em **rascunho** e **cancelada** |

## ➕ Criar uma campanha (passo a passo)

Clique em **Nova campanha**. O editor tem **4 etapas**; use **Próximo** para avançar e **Salvar rascunho** para guardar sem ativar.

### 1️⃣ Conteúdo

| Campo | O que preencher |
| --- | --- |
| **Nome interno da campanha** | Só para você organizar (o contato não vê) |
| **Carregar a partir de um template** | Opcional: escolhe um modelo da galeria e preenche assunto e corpo |
| **Assunto** | O assunto do e-mail |
| **Pré-cabeçalho (preheader)** | O texto que aparece logo depois do assunto na caixa de entrada |
| **Editar HTML diretamente** | Liga/desliga o editor de blocos. Ligado, você edita o HTML do e-mail |

O editor de blocos monta o e-mail visualmente. O botão de variáveis mostra os códigos que podem ser usados no texto (por exemplo, dados do contato).

> 💡 Para criar ou editar modelos, use a galeria **Templates** na tela inicial.

### 2️⃣ Remetente

Escolha **uma ou mais contas de e-mail**.

* Com **mais de uma conta**, o sistema distribui os envios em **rodízio** entre elas (a própria tela explica: _"Selecione uma conta de e-mail ou várias para distribuição automática (round-robin)"_).
* Se nenhuma conta aparecer, é porque não há canal de e-mail cadastrado em **Canais**.

### 3️⃣ Agendamento

| Campo | O que faz |
| --- | --- |
| **Agendar envio** | Ligado, o envio espera a data/hora escolhida. Desligado, **envia assim que você ativar** |
| **Data/hora do envio** | Quando a campanha deve começar |
| **Início/Fim da janela** | Faixa de horário em que os envios podem sair |
| **Intervalo entre envios (s)** | Espera entre um e-mail e o próximo, em segundos |
| **Limite por hora** | Máximo de envios por hora (deixe vazio para não limitar) |
| **Dias permitidos** | Dias da semana em que a campanha pode enviar |
| **Criar ticket visível na fila de atendimento ao enviar** | Cria um atendimento para cada contato que receber o e-mail |

### 4️⃣ Revisão

Mostra a **prévia do e-mail** e permite **enviar um e-mail de teste**: escolha a conta remetente e o e-mail de destino e clique em **Enviar teste**.

> ⚠️ O teste só funciona em campanha **já salva** — salve antes.

Os botões finais são **Salvar rascunho** e **Salvar e ativar**. Para ativar, a campanha precisa de **nome, assunto, corpo e pelo menos um remetente**.

## 👥 Destinatários

No botão **Destinatários**, a tela mostra os contatos da campanha com **Nome**, **E-mail**, **Status**, **Aberturas** e **Cliques**, e permite **incluir contatos**, **remover** e **limpar a lista**.

Na hora de incluir, é possível filtrar por:

* **Nunca recebeu** / **Já recebeu** um e-mail seu;
* **Abriu campanha** / **Nunca abriu**;
* **Clicou em link** / **Nunca clicou**;
* **Etiquetas**;
* **Carteira do responsável**;
* **Kanban Pro** e **etapa do Kanban Pro**;
* **Domínio do e-mail**;
* **Nome ou e-mail** (busca).

> 💡 É uma boa forma de evitar mandar a mesma campanha duas vezes para a mesma pessoa, ou de focar em quem já abriu os seus e-mails.

## 📊 Dashboard da campanha

No botão **Dashboard**, você vê os números da campanha:

| Indicador | Como é calculado |
| --- | --- |
| **Enviados** | Total de e-mails enviados |
| **Contatos** | Total de contatos na campanha |
| **Taxa de abertura** | Abertos ÷ enviados |
| **Taxa de clique (CTR)** | Cliques ÷ enviados |
| **CTOR (clique/abertura)** | Cliques ÷ abertos |
| **Taxa de rejeição** | Bounces ÷ enviados |

Abaixo aparecem um gráfico de **Status de envio** (enviados, abertos, cliques, bounce, falhas e pendentes).

> ⚠️ **Aviso da própria tela:** parte das aberturas pode ser **estimada** — clientes como o Apple Mail carregam a imagem de rastreamento automaticamente, o que pode **superestimar** a taxa real de abertura. Use o número como tendência, não como contagem exata de pessoas.

## ⚠️ Limitações e pontos a validar

* A tela **não mostra** quantos e-mails deram **bounce** na lista (só no dashboard, no gráfico e na taxa).
* O frontend **não confirma** como a abertura é medida (pixel), nem se existe **descadastro automático** ou tratamento de reclamações. Confirme com o suporte antes de prometer isso ao cliente.
* **Editar** só é possível em **rascunho**; para mudar uma campanha já ativada, pause/cancele ou duplique.

## 👣 Próximos passos

* [Relatórios e acompanhamento](relatorios-e-acompanhamento.md)
* [Canais → E-mail](../../../canais-disponiveis/email.md)
* [Voltar para Campanhas](README.md)
