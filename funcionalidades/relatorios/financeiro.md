---
icon: wallet
description: >-
  Relatórios financeiros: meta de vendas, caixa da empresa, orçamentos,
  recorrências, produtos faturados e custos do WhatsApp Oficial.
---

# Financeiro

A seção **Financeiro** reúne os relatórios de resultado: quanto a equipe vendeu, quanto entrou no caixa, quanto foi proposto, o que é recorrente, quais produtos foram faturados e quanto custa a API Oficial do WhatsApp.

**Onde ficam:** menu **Relatórios** → seção **Financeiro**.

***

## 🎯 Meta de Vendas

**Para que serve:** comparar o valor ganho no mês com a **meta definida**, mostrar o percentual atingido e o quanto falta, além do ranking de vendedores e da origem dos leads.

**Como funciona:** os valores vêm das **negociações do Kanban** — quando uma negociação chega à etapa marcada como **ganha**, o valor entra no mês. Só administradores definem a meta.

📖 Guia completo: **[Meta de Vendas](meta-de-vendas.md)**.

***

## 💵 Relatório Financeiro da Empresa

**Para que serve:** mostrar o retrato do caixa no período — **recebidos**, **em aberto**, **vencidos**, **despesas** (previstas e realizadas) e o **resultado líquido**.

**Filtros:** **Início/Final** e **Categoria** (para as despesas).

**Exportação:** Excel com as abas **Resumo**, **Por categoria** e **Por mês**.

📖 Guia completo: **[Relatórios de cobranças — Financeiro da Empresa](../cobrancas/relatorios-de-cobrancas.md#-relatório-financeiro-da-empresa)**.

***

## 🧮 Orçado vs realizado (Orçamentos)

**Para que serve:** comparar o que foi **orçado**, o que **virou cobrança** e o que foi **recebido**, com a diferença em valor e percentual.

**Filtros:** **Início** e **Final**.

**Exportação:** Excel com **Resumo**, **Orçamentos do período** e **Por mês**.

📖 Guia completo: **[Orçado vs realizado](../cobrancas/relatorios-de-cobrancas.md#-orçado-vs-realizado-orçamentos)**.

***

## 📈 Recorrências e previsão

**Para que serve:** projetar a **receita** e a **despesa recorrente** para os próximos meses, com o valor por ocorrência e as sugestões de despesas “a marcar”.

**Filtro:** horizonte de previsão (**3, 6, 12 ou 24 meses**).

**Exportação:** Excel com **Previsão**, **Receitas**, **Despesas** e **A marcar**.

📖 Guia completo: **[Recorrências e previsão](../cobrancas/relatorios-de-cobrancas.md#-recorrências-e-previsão)**.

***

## 📦 Produtos em faturas e orçamentos

**Para que serve:** mostrar quanto cada produto do catálogo saiu em **faturas e orçamentos**, quanto já foi pago e em quais documentos ele foi usado.

**Filtros:** **Início/Final** e **Situação** (rascunho, orçamento, em aberto, pago, cancelado).

📖 Guia completo: **[Produtos em faturas e orçamentos](../cobrancas/relatorios-de-cobrancas.md#-produtos-em-faturas-e-orçamentos)**.

***

## 💬 Custos da API Oficial do WhatsApp

**Para que serve:** mostrar o **gasto real** com a API Oficial no período, a **franquia mensal grátis** de cada número e, para canais não oficiais, **quanto custaria migrar**.

📖 Guia completo: **[Custos da API Oficial do WhatsApp](custos-whatsapp.md)**.

***

## ❓ Problemas comuns

**\"A meta não aparece para mim.\"**
Só **administradores** definem a meta. Supervisores e demais perfis apenas consultam o resultado.

**\"Os números do financeiro não batem com a lista de cobranças.\"**
Confira o **campo de data** usado. No Financeiro da Empresa, os recebidos contam pela **data do pagamento**; em aberto e vencidos, pelo **vencimento**. A lista de cobranças, por padrão, filtra pela data de criação.

**\"A previsão de recorrências é maior do que o valor que entrou.\"**
A previsão é bruta: usa o valor e as datas do molde, sem descontar inadimplência. Uma recorrência que só gera com a anterior paga pode não gerar a ocorrência prevista.

**\"O relatório de custos não mostra o gasto de um canal.\"**
Canais não oficiais não têm histórico de cobrança da Meta. Nesse caso, a tela oferece a **calculadora de migração**.

***

## 👣 Próximos passos

* [Relatórios (visão geral)](README.md)
* [Meta de Vendas](meta-de-vendas.md)
* [Relatórios de cobranças](../cobrancas/relatorios-de-cobrancas.md)
* [Custos da API Oficial do WhatsApp](custos-whatsapp.md)
