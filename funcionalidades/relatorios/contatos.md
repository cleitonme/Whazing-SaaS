---
icon: address-book
description: >-
  Os sete relatórios de contatos: lista geral, etiquetas, qualificação, lane da
  CRM, carteira, túnel e estado.
---

# Contatos

Os relatórios de **Contatos** mostram a sua base de clientes por diferentes recortes: lista completa, etiquetas, qualificação, funil da CRM, carteira (responsável), túnel de follow-up e estado.

**Onde ficam:** menu **Relatórios** → seção **Contatos**.

Em todas as telas, o cabeçalho traz **Gerar**, **Imprimir** e **Excel**. A tabela padrão mostra **Nome**, **WhatsApp** e **E-mail** — cada relatório acrescenta a coluna do seu recorte.

***

## 👥 Contatos

**Para que serve:** listar os contatos cadastrados no sistema em um período.

**Filtros:** **Início** e **Final** (vêm preenchidos com os últimos 30 dias).

**Colunas:** Nome, WhatsApp e E-mail.

Use quando precisar de uma visão simples da base para conferência ou para trabalhar a lista no Excel.

***

## 🏷️ Contatos por Etiqueta

**Para que serve:** mostrar os contatos que receberam as etiquetas escolhidas.

**Filtro:** **etiquetas** — selecione uma ou várias. É obrigatório escolher ao menos uma; sem isso, o sistema avisa e não gera o relatório.

**Colunas:** Nome, WhatsApp, E-mail e **Etiquetas** (todas as etiquetas do contato, separadas por vírgula).

> 💡 Útil para campanhas e ações segmentadas: gere a lista do público de uma etiqueta e use o Excel como base.

***

## ✅ Contatos por Qualificação

**Para que serve:** consultar os contatos pela situação da qualificação — **Qualificado**, **Não qualificado** ou **Em avaliação**.

**Filtros:** **situação** (pode marcar mais de uma) e **período** (início e final).

**Colunas:** Nome, WhatsApp, E-mail, **Situação**, **Atualizada em**, **Resumo** e **Respostas**.

A coluna **Respostas** reúne as perguntas e respostas da qualificação no formato _pergunta: resposta_. Quando não há respostas, a tela avisa: _\"Sem respostas registradas\"_.

> 💡 A qualificação é feita pela Recepção Inteligente/IA. Este relatório mostra o resultado que ficou salvo no contato.

***

## 🧭 Contatos por Lane da CRM

**Para que serve:** listar os contatos que estão nas **lanes** (etapas) escolhidas do Kanban CRM.

**Filtro:** **lanes** — selecione uma ou várias. É obrigatório escolher ao menos uma.

**Colunas:** Nome, WhatsApp, E-mail, **Lane** e **Valor** da negociação. No rodapé, a tabela soma os valores das negociações listadas.

> 💡 Serve para medir quantos contatos estão parados em cada etapa e quanto vale o que está ali.

***

## 💼 Contatos por Carteira

**Para que serve:** mostrar os contatos distribuídos por **responsável (carteira)**.

**Filtro:** **usuário** — selecione um ou mais responsáveis. É obrigatório escolher ao menos um.

A lista de usuários mostra quem está **online** e quem está **offline** no momento.

**Colunas:** Nome, WhatsApp, E-mail e **Usuário** (o responsável pela carteira).

> 💡 Bom para conferir a divisão de clientes entre a equipe e identificar carteiras sobrecarregadas.

***

## 🧪 Contatos por Túnel

**Para que serve:** listar os contatos inscritos nos **túneis de follow-up** escolhidos.

**Filtro:** **túneis** — selecione um ou mais. É obrigatório escolher ao menos um.

**Colunas:** Nome, WhatsApp, E-mail e **Follow-up** (o nome do túnel).

> 💡 Mostra quem está dentro de uma sequência de acompanhamento — útil para revisar listas antes de pausar ou editar um túnel.

***

## 🗺️ Contatos por Estado

**Para que serve:** separar os contatos por **estado (UF)**, considerando o **DDD** do número.

**Filtro:** **estados** — selecione um ou mais. É obrigatório escolher ao menos um.

**Colunas:** Nome, WhatsApp, E-mail e **Estado**.

> ⚠️ O estado é calculado pelo DDD do telefone. Números sem DDD válido (ou fora do padrão brasileiro) aparecem sem estado.

***

## ❓ Perguntas comuns

**Preciso escolher um filtro para gerar?**
Nos relatórios de etiqueta, lane, carteira, túnel e estado, sim. Sem a seleção, a tela avisa e não carrega os dados. A lista geral e a de qualificação funcionam apenas com o período.

**Os relatórios mostram contatos excluídos?**
Não. Eles consultam os contatos que existem na base no momento da geração.

**O que significa “Não Informado”?**
É o nome exibido quando o contato não tem nome cadastrado (aparece assim na lista de qualificação).

**Por que a lista de carteira mostra usuários offline?**
Porque a carteira continua vinculada ao usuário mesmo quando ele não está conectado. O indicador serve para você saber quem está disponível agora.

***

## 👣 Próximos passos

* [Relatórios (visão geral)](README.md)
* [Contatos](../gestao/contatos/README.md) — cadastro e edição de contatos
* [Kanban CRM](kanban-crm.md) — os relatórios do funil
