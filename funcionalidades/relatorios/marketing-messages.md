---
icon: arrow-pointer
description: >-
  Cliques em links e visualizações de landing page das mensagens de marketing
  enviadas pela API Oficial do WhatsApp, com as métricas oficiais da Meta.
---

# Desempenho de Mensagens de Marketing

O relatório mostra o que aconteceu **depois que a mensagem de marketing foi entregue**: quem **clicou no link**, quem **abriu a landing page** e o que a própria Meta informa sobre envio, entrega, leitura e custo.

> 💡 **De onde vêm os dados?** A Meta envia eventos de **ações de marketing** (cliques em link e visualizações de landing page) das mensagens enviadas pela **API Oficial do WhatsApp (WABA)**. O sistema guarda cada evento e monta o resumo. As **métricas oficiais** vêm de uma consulta separada, feita **por número**.

## 📍 Onde encontrar

**Relatórios** → seção **Marketing** → **Desempenho de Mensagens de Marketing**.

A tela é restrita a **administradores e supervisores**.

## 🎯 Filtros

| Filtro | O que faz |
| --- | --- |
| **Início** e **Final** | Período analisado (vem preenchido com o mês atual) |
| **Canal** | Número oficial que enviou as mensagens |
| **Tipo de ação** | Clique em link, landing page vista ou ação não reconhecida |
| **Componente clicado** | **Botão (CTA)** ou **Texto** |
| **Buscar** | Localiza por **ID do clique** ou token |

Os filtros atualizam os números automaticamente. Se a data inicial for maior que a final, a tela avisa: _\"A data inicial não pode ser maior que a data final.\"_

> ⚠️ A Meta **não envia o destinatário** nesses eventos. Por isso **nenhum clique pode ser ligado a uma conversa, contato ou campanha** — todos aparecem como **não atribuídos**. O próprio relatório exibe esse aviso no topo.

***

## 📊 Bloco “Recebido da Meta”

São as contagens entregues pela Meta, **sem cálculo do sistema**:

| Indicador | O que mostra |
| --- | --- |
| **Cliques em link** | Toques no link da mensagem. Clique **não é conversão**: indica apenas que o link foi aberto |
| **Visualizações de landing page** | Quando a Meta avisa que a página abriu no navegador interno do WhatsApp. Página aberta fora dele não gera este evento |
| **Cliques no botão (CTA)** | Cliques no botão da mensagem |
| **Cliques no texto** | Cliques em link dentro do texto da mensagem |
| **Cliques sem componente** | A Meta marca o componente como opcional; nesses cliques ele não veio |
| **Ações não reconhecidas** | Tipos de ação que a Meta passou a enviar e o sistema ainda não trata. São guardados como vieram |

## 🧮 Bloco “Cálculo interno”

Derivado das linhas recebidas — **não vem da Meta** e não deve ser comparado com o painel dela:

| Indicador | O que mostra |
| --- | --- |
| **Cliques únicos** | Quantidade de IDs de clique distintos. Só vale para cliques em que a Meta enviou o ID |
| **Cliques sem ID** | Cliques sem identificador; ficam fora do total de únicos, porque não há como afirmar unicidade |
| **Landing pages casadas ao clique** | Visualizações cujo token de rastreio também aparece em um clique do período |
| **Não atribuídos** | Sempre igual ao total de ações, porque a Meta não envia identificador de destinatário |

***

## 📈 Métricas oficiais da Meta

Este bloco é uma **consulta separada**, feita **por canal**. Por isso:

* sem canal escolhido, a tela pede para selecionar um número;
* com canal escolhido, aparece a **categoria de conversa** aceita pela Meta e uma tabela por dia com **Enviadas**, **Entregues**, **Lidas**, **Clicadas** e **Custo**.

> ⚠️ Se a Meta não devolver números, a tela avisa que isso é esperado **enquanto o número não tiver concluído a habilitação na API de mensagens de marketing**. O erro informado pela Meta (com código e mensagem) aparece logo abaixo — o sistema **não estima** esses valores.

***

## 📋 Tabela “Ações recebidas”

Cada linha é uma ação registrada, com:

| Coluna | O que mostra |
| --- | --- |
| **Data e hora** | Quando a ação aconteceu |
| **Tipo de ação** | Clique em link, landing page vista ou ação não reconhecida (com o nome original quando não reconhecida) |
| **Componente clicado** | Botão (CTA), Texto ou “—” |
| **Canal** | Nome e número do canal |
| **Dispositivo** | Navegador/dispositivo informado pela Meta (quando enviado) |
| **Produto** | Produto relacionado, quando houver |
| **ID do clique** | Identificador do clique (passe o mouse para ver completo) |
| **Recebido em** | Quando o evento chegou ao sistema |

A tabela é paginada — escolha **25, 50, 100 ou 200** linhas por página. É possível ordenar por **Data e hora** e por **Recebido em**.

## 📤 Exportar para Excel

O botão de exportação gera uma planilha com as ações do filtro atual, **até 8 mil linhas** (40 páginas de 200). Se o período tiver mais registros, refine os filtros e exporte em partes.

***

## 🆘 Problemas comuns

**\"A lista de ações está vazia.\"**
Confira o período e o canal. A tela só mostra eventos de **mensagens de marketing da API Oficial** — disparos por canais não oficiais não entram aqui.

**\"O indicador ‘Não atribuídos’ é igual ao total.\"**
É o comportamento esperado: a Meta não envia o destinatário nesses eventos.

**\"As métricas oficiais não aparecem.\"**
Escolha um canal e verifique se o número concluiu a habilitação na API de mensagens de marketing. O motivo informado pela Meta aparece na tela.

**\"Os números da Meta são diferentes dos do sistema.\"**
Os blocos “Recebido da Meta” e “Cálculo interno” são contagens de **eventos recebidos**, não os números do painel da Meta. Compare apenas o bloco **Métricas oficiais** com a Meta.

**\"Uma ação aparece como não reconhecida.\"**
A Meta passou a enviar um tipo novo. Ele fica registrado como veio, para não se perder, e ainda não entra nos indicadores por tipo.

***

## 👣 Próximos passos

* [Marketing](marketing.md) — os demais relatórios de divulgação
* [Relatórios (visão geral)](README.md)
* [Campanhas](../automacao/campanha/README.md)
* [Custos da API Oficial do WhatsApp](custos-whatsapp.md)
