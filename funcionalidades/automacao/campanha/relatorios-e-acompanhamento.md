---
description: Onde acompanhar o resultado de cada tipo de campanha e como ler os números
icon: chart-line
---

# Relatórios e acompanhamento das campanhas

Cada tipo de campanha tem uma tela de acompanhamento. O módulo de **Avisos de Aniversário** tem um relatório próprio. Esta página mostra **onde olhar** e **o que cada número significa**.

## 🧭 Onde acompanhar cada tipo

| Tipo de campanha | Onde acompanhar | O que a tela mostra |
| --- | --- | --- |
| **WhatsApp Não Oficial (novo)** | Campanhas → WhatsApp Não Oficial → **Acompanhar** | Total, enviadas, aguardando, entregues, lidas, não enviadas e ignorados; progresso, previsão e **histórico por contato** (com canal e rodada) |
| **WhatsApp Não Oficial (modelo anterior)** | Campanhas → WhatsApp Não Oficial → **Campanhas anteriores** | A enviar, erro de envio, a entregar, recebidas e lidas, por campanha |
| **Campanha de chamadas** | Campanhas → Campanha de chamadas → **Acompanhar** | Aguardando, em andamento, encerradas, não atendidas, ignoradas, falhas e sem confirmação; histórico de chamadas |
| **WhatsApp Oficial** | Campanhas → WhatsApp Oficial + **Relatórios → Marketing** | A enviar, erro, a entregar, recebidas e lidas na lista; cliques e visualizações no relatório de Marketing |
| **E-mail** | Campanhas → E-mail → **Dashboard** | Enviados, taxa de abertura, CTR, CTOR, rejeição e gráfico de status |
| **SMS** | Campanhas → SMS (+ **Créditos SMS**) | Enviados e falhas por campanha; status por contato; saldo e extrato de créditos |
| **Tracking Links** | Campanhas → Tracking Links + **Relatórios → Tracking Links** | Cliques, visitantes únicos, conversas, conversão, origem, dispositivo, localização |
| **Avisos de Aniversário** | Campanhas → Avisos de Aniversário → **Relatório** | Agendados, enviados, entregues, lidos, sem confirmação, falhas, ignorados e cancelados; histórico por contato, etapa e canal |

## 📣 Relatórios da API Oficial

As mensagens enviadas por **template** pela API Oficial são acompanhadas em **Relatórios → Marketing**:

* **[Desempenho de Mensagens de Marketing](../../relatorios/marketing-messages.md)** — mostra os **cliques em links** das mensagens de marketing e as **visualizações de landing page**, com as métricas oficiais enviadas pela Meta separadas dos cálculos internos do Whazing. É a tela para saber se o template gerou acesso ao site.
* **[Meta Ads](../../relatorios/meta-ads.md)** — resultados dos anúncios, quando você usa anúncios junto com a campanha.

> 💡 Os relatórios de **Marketing** e **Meta Ads** ficam no menu **Relatórios**, e não dentro da campanha. A campanha mostra se a mensagem **saiu, foi entregue e foi lida**; o relatório mostra o que a pessoa **fez depois** (clicou, abriu a página).

## 🎂 Relatório dos Avisos de Aniversário

O relatório fica no botão **Relatório** de cada aviso, na tela **Avisos de Aniversário**. Ele mostra:

* **Totais:** agendados, enviados, entregues, lidos, sem confirmação, falhas, ignorados e cancelados;
* **Filtros:** situação, etapa, intervalo de datas do aniversário e contato;
* **Histórico:** contato, aniversário, etapa e formato, canal, situação, entrega, data agendada, data de envio e motivo/erro, com o número de tentativas quando houver mais de uma.

> 💡 **Enviado, entregue e lido são coisas diferentes.** “Enviado” significa que a mensagem saiu para o provedor do canal. “Entregue” e “Lido” só aparecem quando o canal confirma; caso contrário, fica em “Sem confirmação”.

Veja todos os campos e regras em [Disparo de mensagens de aniversário](disparo-aniversario.md).

## 🔗 Tracking Links

O **relatório geral** de Tracking Links fica em **Relatórios → Tracking Links**. Ele mostra o funil de cada link: **cliques → conversas → atendimentos → finalizações**, além de origem, campanha, dispositivo, navegador, cidade e país.

No próprio link, o botão de **estatísticas** abre o relatório individual, com gráficos, mapa de cliques, mapa de calor e cliques recentes.

Detalhes em [Tracking Links](tracking-links.md).

## 📈 Como ler os números

* **Enviadas** — a mensagem saiu do sistema.
* **Entregues** — o canal confirmou a entrega (quando o canal informa).
* **Lidas** — o contato abriu a mensagem.
* **Cliques** — alguém clicou em um link da mensagem (depende de o link ter rastreamento, como um Tracking Link).
* **Conversas** — contatos que iniciaram atendimento a partir daquele link.
* **Atendimentos / Finalizações** — o andamento da conversa no atendimento.

> ⚠️ **Enviado não é o mesmo que lido**, e **lido não é o mesmo que clicado**. Use os três números juntos para avaliar a campanha: uma campanha com muitas entregas e poucos cliques pode ter mensagem ou oferta fraca; muitas leituras e poucas conversas pode indicar problema no atendimento.

## ⚠️ Pontos de atenção

* **E-mail:** a taxa de abertura pode ser **estimada** (o Apple Mail carrega o pixel automaticamente). Veja o aviso em [Campanha de E-mail](campanha-email.md), na seção “Dashboard da campanha”.
* **WhatsApp Oficial:** o relatório de Marketing depende dos **eventos enviados pela Meta**; se a Meta não enviar o evento, o número aparece menor.
* **Chamadas:** o custo por chamada não aparece no frontend.
* **SMS:** o consumo de créditos depende do número de **partes** de cada mensagem.

## 👣 Próximos passos

* [Tracking Links](tracking-links.md)
* [Disparo de mensagens de aniversário](disparo-aniversario.md)
* [Formulários](formularios.md)
* [Voltar para Campanhas](README.md)
