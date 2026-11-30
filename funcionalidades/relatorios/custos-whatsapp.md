---
icon: cash-multiple
description: >-
  Gasto com a API Oficial do WhatsApp por canal, franquia mensal grátis e
  calculadora para estimar o custo de migrar um canal não oficial.
---

# Custos da API Oficial do WhatsApp

O relatório mostra **quanto sua empresa gasta com a API Oficial do WhatsApp** no período, quanto ainda cabe na **franquia mensal grátis** de cada número e — para canais que ainda não são oficiais — **quanto custaria migrar**.

**Onde encontrar:** menu **Relatórios** → seção **Financeiro** → **Custos da API Oficial do WhatsApp**.

A tela é restrita a **administradores e supervisores**.

## 🎯 Filtros

| Filtro | O que faz |
| --- | --- |
| **Início** e **Final** | Período analisado |
| **Canais** | Canal a consultar. A lista mostra uma etiqueta **Oficial** ou **Não oficial** em cada item |

> 💡 **Dica da tela:** canais oficiais mostram o **gasto real**; canais não oficiais mostram **quanto custaria migrar**.

## 📱 Canal oficial

### Franquia mensal grátis

O bloco **“Franquia mensal grátis do WhatsApp”** acompanha as mensagens de serviço gratuitas do mês:

| Indicador | O que mostra |
| --- | --- |
| **Uso deste mês** | Quanto da franquia já foi usado |
| **Utilizadas** | Mensagens de serviço enviadas |
| **Gratuitas** | Quantas ainda são gratuitas |
| **Restantes** | Quanto falta para atingir o limite |
| **Excedentes** | Mensagens acima da franquia |
| **Custo estimado do excedente** | Quanto o excedente pode custar |
| **Renova em** | Data em que o contador reinicia |

> 💡 A franquia é de **mensagens de serviço**: as que você envia **respondendo o cliente, sem modelo**. O contador reinicia todo mês e **não acumula**. Modelos aprovados não entram nessa franquia.

### Gasto e comparação

A tela mostra o **gasto atual** do período e, quando a cobrança muda de regra, um **gasto estimado a partir de** uma data — com um aviso do aumento aproximado e um resumo do tipo: _\"Hoje, X mensagens já são cobradas e Y ainda são gratuitas. A partir de DD/MM, todas as Z mensagens do período passam a ser cobradas.\"_

### Gráficos

* **Mensagens: cobradas vs grátis** — quanto do volume já é cobrado e quanto ainda é gratuito;
* **Gasto atual vs projetado por canal** — comparação lado a lado.

### Modo híbrido

Quando a empresa usa **Modo Híbrido** (API Oficial + Não Oficial), a tela avisa que os valores são uma **estimativa**, porque mensagens não oficiais não têm dados de cobrança da Meta. Aparecem:

* **Custo real no modo híbrido**;
* **Custo estimado se tudo fosse oficial**;
* **Economia estimada**;
* a contagem de mensagens por API Oficial e Não Oficial (incluindo as enviadas por **fallback automático**).

## 🔁 Canal não oficial

Canais não oficiais **não têm histórico de cobrança da Meta**. A tela avisa:

> _\"Esse canal ainda não é a API Oficial, então não existe histórico de cobrança da Meta. Mas você pode calcular quanto custaria migrar.\"_

Use o botão **Calcular custo de migração** (ou **Abrir calculadora**, no topo) para estimar o valor.

## 🧮 Calculadora de migração

A calculadora estima o custo de levar um número para a API Oficial com base no volume de mensagens. É uma **estimativa** para planejamento — não substitui a conferência na tabela oficial da Meta.

> 💡 As mensagens de atendimentos que começaram por **anúncio** têm uma janela gratuita própria (até 72 horas) e ficam fora do custo e da franquia. Mensagens enviadas pelo **aplicativo no celular** também não são cobradas.

## 👥 Quem pode usar

Administradores e supervisores. A tela não possui botão de Excel: a leitura é feita na própria página.

***

## ❓ Problemas comuns

**\"O canal que quero não aparece na lista.\"**
A lista traz os canais da empresa. Canais recém-criados podem levar alguns instantes para aparecer após recarregar a página.

**\"O gasto está zerado em um canal oficial.\"**
Confira o período e se houve envio no intervalo. Sem mensagens, não há cobrança a exibir.

**\"A franquia não desconta minhas respostas.\"**
Só entram na franquia as **mensagens de serviço** (respostas sem modelo, dentro da janela de 24 horas). Modelos aprovados são cobrados desde o primeiro envio.

**\"Os valores divergem da fatura da Meta.\"**
O relatório usa os dados de cobrança disponíveis no sistema. Moeda, impostos e regras da conta podem mudar o valor final — confira sempre o painel oficial da Meta.

***

## 👣 Próximos passos

* [Financeiro](financeiro.md) — os demais relatórios financeiros
* [Franquia mensal grátis](../../canais-disponiveis/api-oficial/franquia-mensal-gratis.md)
* [Economizar mensagens da API Oficial](../../canais-disponiveis/api-oficial/economizar-mensagens.md)
* [Modo Híbrido](../../canais-disponiveis/modo-hibrido.md)
