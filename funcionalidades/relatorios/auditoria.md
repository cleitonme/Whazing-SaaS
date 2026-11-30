---
icon: shield-halved
description: >-
  Logs de exclusão, logs de alteração e as decisões da Distribuição Automática.
---

# Auditoria

A seção **Auditoria** mostra **o que foi excluído**, **o que foi alterado** e **como a Distribuição Automática decidiu** quem recebe cada atendimento.

**Onde ficam:** menu **Relatórios** → seção **Auditoria**.

As três telas são restritas a **administradores e supervisores**.

***

## 🗑️ Relatório dados Deletados (Logs de exclusão)

**Para que serve:** registrar os itens excluídos do sistema (contatos, tickets, filas, etiquetas e outros), com **quem excluiu**, **quando** e **o conteúdo que existia antes da exclusão**.

**Filtros:**

| Filtro | O que faz |
| --- | --- |
| **Usuário** | Quem fez a exclusão |
| **Tipo de registro** | Limita a um tipo de item (contato, ticket, fila etc.) |
| **Pesquisar nos logs** | Busca por nome, e-mail ou palavra do registro excluído |
| **Período** | Início e fim |

**Colunas:** Tipo, ID do recurso e **Dados Deletados**.

No topo aparece o **Total de Registros**. A tabela é paginada e permite escolher quantos resultados ver por página (_\"Mostrando X de Y\"_).

**Ver detalhes:** abre o conteúdo completo do registro excluído, para conferência.

> ⚠️ O log **registra** a exclusão; ele **não recupera** o item. Para restaurar, é preciso ter backup.

> 💡 Se a busca não retornar nada, a tela sugere ajustar o período ou os filtros.

***

## ✏️ Relatório dados alterados (Logs de alterações)

**Para que serve:** registrar as alterações feitas em cadastros do sistema, mostrando **quem alterou**, **quando** e **comparando o conteúdo anterior com o novo**.

**Filtros:** os mesmos do relatório de exclusões — **Usuário**, **Tipo de registro**, **Pesquisar nos logs** (nome, e-mail ou palavra do registro alterado) e **Período**.

**Colunas:** Tipo, ID do recurso, **Anterior** e **Novo**.

**Ações:**

* **Comparar** — mostra o que mudou, com marcações de **Removido**, **Adicionado** e **Alterado**;
* **Ver JSON** — abre o conteúdo bruto do registro;
* **Copiar** — copia o conteúdo exibido.

> 💡 Use **Comparar** quando precisar saber exatamente qual campo mudou — é mais rápido do que ler os dois blocos inteiros.

> 💡 Como no relatório de exclusões, ajuste o período e os filtros se a lista vier vazia.

***

## 🔀 Distribuição Automática

**Para que serve:** mostrar **cada decisão** da Distribuição Automática — qual atendimento foi entregue a quem, em que fila, por qual regra e quantas pessoas estavam disponíveis naquele instante.

**Filtros:**

| Filtro | O que faz |
| --- | --- |
| **Início** e **Final** | Período |
| **Fila** | Só decisões de uma fila |
| **Regra usada** | Aleatória, Balanceada, Porcentagem ou Rodízio por ordem de cadastro |
| **Resultado** | Entregue a alguém ou ninguém disponível |
| **Usuário** | Decisões que envolveram um atendente |
| **Só os que ignoraram presença** | Mostra apenas distribuições feitas ignorando online/disponível |

**Colunas:** Data e hora, Fila, **Regra usada**, **Quem recebeu**, **Por que**, **Disponíveis no momento** e **Atendimento** (clique no número para abrir o ticket).

**Resultados possíveis:**

* **Entregue** — com o nome de quem recebeu;
* **Ninguém disponível** — o atendimento ficou na fila.

**Motivos exibidos:** era a vez do usuário no rodízio; sorteado entre os disponíveis; tinha menos atendimentos em aberto; porcentagem definida para o usuário; nenhum vendedor da divisão disponível (valeu o critério de menos atendimentos); ninguém disponível e o atendimento ficou na fila.

Quando a decisão foi tomada **ignorando presença**, aparece um ícone de relógio ao lado do motivo, com a explicação.

**Ver detalhes:** abre a **situação da fila no momento da distribuição** — cada usuário vinculado, com perfil, se estava online, se estava disponível, se estava no escopo, se podia receber, quantos atendimentos tinha em aberto e se recebeu. A tela também mostra o **responsável atual** e o **último a receber antes desta vez** (o “cursor” do rodízio).

> ⚠️ Se a fila tiver mais usuários do que o retrato guarda, a tela avisa que a lista está incompleta.

**Exportar:** o botão de Excel gera a planilha com as decisões do filtro atual.

📖 Como configurar as regras: **[Distribuição Automática](../gestao/distribuicao-automatica.md)**.

***

## ❓ Problemas comuns

**\"Não encontro uma exclusão que aconteceu hoje.\"**
Confira o período e limpe os filtros de usuário e tipo. A busca livre precisa de uma palavra que exista no registro excluído.

**\"O log não traz o que eu esperava.\"**
Os logs cobrem cadastros do sistema (contatos, tickets, filas, etiquetas e outros). Ações que não passam por esse registro não aparecem.

**\"A distribuição mostra ‘Ninguém disponível’, mas havia gente online.\"**
Abra **Ver detalhes** para ver a situação de cada usuário no instante da decisão: perfil, disponibilidade, atendimentos em aberto e se estava no escopo da fila.

**\"O rodízio entregou para a mesma pessoa duas vezes.\"**
Confira no detalhe o **último a receber antes desta vez**. Se o ciclo reiniciou, a tela mostra “Nenhum (início do ciclo)”.

**\"Posso recuperar um registro excluído pelo log?\"**
Não. O log guarda o conteúdo para consulta; a recuperação depende de backup do banco.

***

## 👣 Próximos passos

* [Relatórios (visão geral)](README.md)
* [Distribuição Automática](../gestao/distribuicao-automatica.md)
* [Rodízio Automático de Atendimentos](../automacao/chatbotinterno-1/rodizio-automatico-de-atendimentos.md)
* [Usuários](../gestao/usuarios/README.md)
