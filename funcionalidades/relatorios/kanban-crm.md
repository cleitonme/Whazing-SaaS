---
icon: table-columns
description: >-
  Os quatro relatórios do Kanban CRM: listagem de cards, vencimentos, etiquetas
  e pipeline por valor.
---

# Kanban CRM

Os relatórios do **Kanban CRM** mostram os cards do funil de contatos (o Kanban da CRM): a lista completa, os vencimentos, a distribuição por etiqueta e o valor por etapa.

**Onde ficam:** menu **Relatórios** → seção **Kanban CRM**.

> 💡 Kanban CRM é o funil ligado aos **contatos**. Para os quadros de tarefas e projetos, veja [Relatórios do Kanban Pro](../kanban-pro/relatorios.md). Para os valores de venda do mês, veja [Meta de Vendas](meta-de-vendas.md).

As quatro telas são restritas a **administradores e supervisores** e oferecem **imprimir** e **Excel** no cabeçalho.

***

## 📋 Relatório Geral do Kanban (listagem)

**Para que serve:** listar os cards do Kanban CRM com filtros — a visão de conferência do funil.

**Filtros:**

| Filtro | O que faz |
| --- | --- |
| **Lanes** | Uma ou mais etapas do funil |
| **Etiquetas** | Filtra pelos rótulos dos cards |
| **Busca** | Procura por nome ou e-mail |
| **Status do prazo** | Situação do prazo dos cards |
| **Valor mínimo / máximo** | Faixa de valor da negociação |

A lista é paginada e pode ser impressa ou exportada.

> 💡 Use este relatório quando precisar responder \"quais contatos estão nesta etapa e quanto valem\" — e não apenas o total.

***

## 📅 Relatório de vencimentos do Kanban

**Para que serve:** acompanhar os **prazos** dos cards do Kanban CRM — o que vence, o que já venceu e o que está dentro do prazo.

**Filtros:** **Lanes**, **prazo de** e **prazo até** (intervalo de datas) e **status**.

**Indicadores no topo:** **Total** de cards, **Vencidos**, **Vencem hoje**, **Sem prazo**, **Valor em risco** (soma dos vencidos) e **Com prazo OK**.

**Seções da tela:**

* **Distribuição por status de prazo** — quantos cards estão em cada situação;
* lista detalhada dos cards do período, com os dados de prazo.

> 💡 É o relatório para a rotina de cobrança interna: veja primeiro o que já venceu e depois o que vence nos próximos dias.

***

## 🏷️ Relatório de Tags do Kanban

**Para que serve:** mostrar como os cards estão distribuídos pelas **etiquetas**, com ranking das mais usadas.

**Filtros:** **Lanes**, **etiquetas** e **busca por contato**.

**Indicadores no topo:** **Contatos**, **Etiquetas em uso**, **Com etiqueta**, **Sem etiqueta**, **Valor com etiquetas** e **Valor sem etiqueta**.

**Seções da tela:**

* **Ranking de etiquetas** — quais aparecem mais nos cards;
* distribuição dos cards por etiqueta.

> 💡 Serve para revisar a organização do funil: etiquetas usadas em poucos cards podem indicar categorias esquecidas ou mal padronizadas.

***

## 💰 Relatório de Pipeline do Kanban

**Para que serve:** mostrar o **valor** do funil — quanto há em cada etapa, por etiqueta e no total.

**Filtros:** **Lanes**, **etiquetas**, **valor mínimo/máximo** e o interruptor **Só com valor** (exclui cards sem valor de negociação).

**Indicadores no topo:** **Contatos**, **Valor total**, **Com valor**, **Ticket médio**, **Maior valor** e **Lanes** (quantidade de lanes no recorte).

**Seções da tela:** distribuição do valor por etapa do funil e por etiqueta, com totais.

> 💡 Use o interruptor **Só com valor** quando quiser analisar apenas oportunidades reais de venda, deixando de fora cards de organização interna.

***

## ❓ Problemas comuns

**\"O relatório não mostra meus cards.\"**
Confira as **lanes** selecionadas e o **status do prazo**. Cards arquivados podem não aparecer conforme o filtro.

**\"Os valores estão zerados.\"**
Os relatórios usam o **valor de negociação** cadastrado no card. Cards sem valor aparecem como zero — no pipeline, use o interruptor **Só com valor** para escondê-los.

**\"A soma por etiqueta é maior que o total de cards.\"**
Um card pode ter **mais de uma etiqueta**, por isso ele entra na contagem de cada uma delas.

**\"O nome do relatório no cartão parece outro.\"**
Algumas versões do menu exibem o mesmo título em mais de um cartão do Kanban CRM. Use a **busca** pelo nome que aparece na tela do relatório ou abra pela seção **Kanban CRM**.

***

## 👣 Próximos passos

* [Relatórios (visão geral)](README.md)
* [Kanban](../kanban.md) — o funil de contatos
* [Meta de Vendas](meta-de-vendas.md)
* [Relatórios do Kanban Pro](../kanban-pro/relatorios.md)
