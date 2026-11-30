---
icon: headset
description: >-
  Estatísticas de atendimentos por contato, fila e usuário, relatório de
  tickets, protocolos e anotações.
---

# Atendimento

Os relatórios de **Atendimento** respondem às perguntas do dia a dia: quantos atendimentos cada cliente abriu, como cada fila está se saindo, quanto tempo a equipe leva, o que foi combinado nas conversas e quais protocolos foram gerados.

**Onde ficam:** menu **Relatórios** → seção **Atendimento**.

> 💡 Esta página cobre os relatórios de **estatísticas, tickets, protocolos e anotações**. Os demais relatórios de atendimento têm guias próprios: [Dashboard de SLA](dashboard-de-sla.md), [Palavras Monitoradas](palavras-monitoradas.md), [Avaliações](../atendimento/avaliacao.md#-monitoramento-do-desempenho) e [Vendas da Recepção Inteligente](../catalogo/relatorios.md#-vendas-da-recepção-inteligente).

***

## 📇 Estatísticas de Atendimentos por Contato

**Para que serve:** mostrar, para cada cliente, quantos atendimentos ele abriu no período e como esses atendimentos terminaram.

**Filtros:** **Início** e **Final** (padrão: últimos 30 dias), **fila**, **usuário** e **canal**.

**Colunas:**

| Coluna | O que mostra |
| --- | --- |
| **Contato** | Nome do cliente (ou “Não Informado”) |
| **WhatsApp** | Número do contato |
| **Total** | Atendimentos abertos no período |
| **Pendentes** | Aguardando atendimento |
| **Aberto** | Em atendimento no momento da consulta |
| **Fechados** | Atendimentos encerrados |
| **Tempo médio / Menor tempo / Maior tempo** | Duração dos atendimentos |
| **Tempo humano** | Tempo médio até a primeira resposta de uma pessoa |
| **Mensagens recebidas / enviadas / total** | Volume de mensagens trocadas |
| **Último atendimento** | Data e hora do atendimento mais recente |

No topo, um gráfico mostra os **10 contatos com mais atendimentos** do período. Você pode alternar o tipo de gráfico (barras horizontais ou verticais).

> 💡 Use este relatório para identificar clientes que abrem muitos atendimentos — pode ser dúvida recorrente, problema não resolvido ou contato que fala por vários canais.

***

## 🧵 Estatísticas de Atendimentos por Fila

**Para que serve:** comparar o desempenho das filas no período.

**Filtros:** **Início** e **Final**, **fila**, **usuário** e **canal**.

**Cartões de resumo:** tempos médios de espera e de atendimento, **taxa de resolução** e **total de transferências**.

**Colunas da tabela:** Fila, Total, Pendentes, Aberto, Fechados, **Taxa de resolução** e tempos médios (espera e atendimento).

**Gráficos:**

* **Atendimentos por fila** — participação de cada fila no total (donut, pizza ou barras);
* **Via Bot × Diretos** — quanto passou pelo chatbot e quanto chegou direto à fila.

> 💡 Fila com **taxa de resolução baixa** e **tempo de espera alto** costuma indicar equipe insuficiente ou atendimentos que deveriam ser resolvidos antes de chegar ali.

***

## 👤 Resumo Atendimentos Usuários

**Para que serve:** ver a carga de trabalho e os tempos de cada atendente.

**Filtros:** **Início** e **Final** (padrão: últimos 30 dias).

**Colunas:** Nome, E-mail, **Pendentes**, **Em atendimento**, **Resolvidos**, **Total**, **Menor tempo**, **Maior tempo** e **Tempo médio**.

No topo, um gráfico de barras compara os usuários em três séries: pendentes, em atendimento e resolvidos.

> 💡 É o relatório para conversas de capacidade: quem está com muitos atendimentos abertos, quem resolve mais e quem demora mais.

***

## 🎫 Relatório dos tickets

**Para que serve:** encontrar atendimentos específicos usando vários filtros ao mesmo tempo.

**Buscas disponíveis:**

* **Buscar contato** — nome ou número;
* **Buscar mensagem** — texto dentro das mensagens da conversa;
* **Buscar 1ª mensagem** — texto da primeira mensagem do atendimento;
* **Buscar informação extra** — dados adicionais registrados no ticket.

**Filtros:** **status** (pode marcar mais de um), **grupo**, **filas**, **etiquetas** e **usuário**.

**Como usar:**

1. Escolha o filtro principal (contato, mensagem ou informação extra).
2. Refine com status, fila, etiqueta ou usuário.
3. Use **Gerar** para atualizar e **Excel** para levar a lista para a planilha.

> 💡 O filtro de mensagem procura o texto dentro das conversas — útil para localizar um pedido, um código de rastreio ou uma reclamação específica.

***

## 🔢 Relatório dos Protocolos

**Para que serve:** consultar os **protocolos** gerados nos atendimentos.

**Filtros:** busca por texto (**Localize**), **contato**, **usuário** e período.

**Colunas:** Ticket, Protocolo, Contato, Usuário e Data.

> 💡 Protocolo é o número de registro do atendimento usado para acompanhamento. Use a busca para localizar um protocolo informado pelo cliente.

***

## 📝 Relatório das Anotações

**Para que serve:** reunir as **anotações internas** feitas nos atendimentos.

**Filtros:** busca por texto (**Localize**), **contato** e **usuário**.

**Colunas:** Ticket, Anotação, Contato, Usuário, Data e **Ações**.

**Ações da tabela:**

* **Ver mais** — abre o texto completo da anotação;
* **Excluir** — remove a anotação, com confirmação (_\"Deseja realmente deletar a anotação?\"_).

> ⚠️ A exclusão é definitiva. Se a anotação for importante para o histórico, copie o conteúdo antes de apagar.

> 💡 Anotação é o que a equipe registra para si mesma — não é enviada ao cliente. Este relatório serve para auditoria e para recuperar combinados internos.

***

## ❓ Problemas comuns

**\"O relatório de estatísticas está vazio.\"**
Confira o período. O padrão é o **último mês** — atendimentos anteriores ficam de fora.

**\"Meu filtro de mensagem não acha nada.\"**
A busca procura o texto exato. Tente uma palavra-chave menor, sem acentos ou pontuação.

**\"A anotação não aparece para o atendente.\"**
Anotações ficam no atendimento; este relatório é restrito a **administradores e supervisores**.

**\"A soma de atendimentos por usuário não bate com o total geral.\"**
Atendimentos sem responsável (na fila, por exemplo) não entram na linha de nenhum usuário.

***

## 👣 Próximos passos

* [Relatórios (visão geral)](README.md)
* [Tela Atendimento](../atendimento/tela-atendimento.md)
* [Dashboard de SLA](dashboard-de-sla.md)
* [Relatório de Palavras Monitoradas](palavras-monitoradas.md)
