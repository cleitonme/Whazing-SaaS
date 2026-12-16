---
description: Os tipos de campanha do Whazing, para que serve cada um e onde acompanhar os resultados
icon: bullhorn
---

# Campanhas

Campanha é o envio de uma **mesma mensagem** (ou de uma sequência delas) para **uma lista de contatos**. O Whazing tem **seis tipos de campanha** e o módulo de **Avisos de Aniversário**. Cada tipo usa um canal diferente:

| Tipo | O que envia | Onde fica no menu |
| --- | --- | --- |
| **WhatsApp Não Oficial** | Mensagens (sequência, com variações) por número comum de WhatsApp | Campanhas → **WhatsApp Não Oficial** |
| **WhatsApp Não Oficial (modelo anterior)** | As campanhas criadas no modelo antigo | Botão **Campanhas anteriores**, dentro da tela acima |
| **Campanha de chamadas** | Uma **ligação** que toca um áudio gravado | Campanhas → **Campanha de chamadas** |
| **WhatsApp Oficial** | **Templates** aprovados, pela API Oficial (Meta) | Campanhas → **WhatsApp Oficial** |
| **E-mail** | E-mails de marketing | Campanhas → **E-mail** |
| **SMS** | Mensagens de texto por SMS, com créditos | Campanhas → **SMS** |
| **Avisos de Aniversário** | Mensagens automáticas para contatos com data de nascimento cadastrada | Campanhas → **Avisos de Aniversário** (ou busca por “aniversário”) |

> ⚠️ **Campanha tem risco.** Envio em massa pode gerar denúncias e bloqueio do número — no WhatsApp não oficial, o risco é de **banimento permanente**. Use listas menores, intervalos variados e envie só para quem espera o seu contato. As campanhas de WhatsApp oficial e de e-mail respeitam as regras de cada canal, mas nenhuma configuração elimina o risco.

## 🆕 O que mudou no WhatsApp não oficial

O cadastro de campanhas de WhatsApp **não oficial** passou para o **módulo novo** (sequência de mensagens, variações, intervalos variados, pausas, horários e limite por dia).

A tela antiga saiu do menu e **não cria mais campanhas novas**. Ela continua acessível pelo botão **"Campanhas anteriores"**, dentro da tela nova, para **consultar, editar e acompanhar** o que já foi criado.

* Para criar uma campanha: [Campanha WhatsApp Não Oficial](campanha-whatsapp-nao-oficial.md)
* Para consultar as antigas: [Campanhas do modelo anterior](campanhas-modelo-anterior.md)

## 🧭 Qual usar?

| Você quer… | Use |
| --- | --- |
| Enviar mensagens em massa por um número **comum** de WhatsApp (não oficial) | **WhatsApp Não Oficial** |
| Fazer uma **ligação** e tocar um áudio gravado | **Campanha de chamadas** (só WhatsApp Plus) |
| Enviar **template aprovado** pela Meta, com a conta oficial | **WhatsApp Oficial** |
| Enviar **e-mail marketing** | **E-mail** |
| Enviar **SMS** | **SMS** (precisa de créditos) |
| Parabenizar automaticamente contatos que fazem aniversário | **Avisos de Aniversário** |

> 💡 **WhatsApp não oficial × oficial:** no não oficial você escreve a mensagem livremente, mas o envio é monitorado e pode ser bloqueado. No oficial você usa **templates aprovados pela Meta** — o envio é permitido e cobrado pela Meta, mas o conteúdo precisa passar pela aprovação.

## 🔑 Antes de começar (vale para todos)

* **Perfil admin ou supervisor** — as telas de campanha e de Avisos de Aniversário são restritas a esses perfis.
* **Recurso no plano ou adicional** — cada tipo tem o seu adicional (WhatsApp não oficial, Chamadas, WhatsApp Oficial, E-mail, SMS). Sem ele, a tela mostra como contratar. Para **Avisos de Aniversário**, a tela do módulo não informa a disponibilidade no plano; confirme no seu plano ou com o suporte.
* **Canal conectado** — o tipo de canal precisa combinar com a campanha:
  * WhatsApp não oficial → número não oficial conectado;
  * Chamadas → canal **WhatsApp Plus**;
  * WhatsApp Oficial → canal **WABA/API Oficial** conectado;
  * E-mail → conta de e-mail cadastrada em **Canais**;
  * SMS → canal **SMS** configurado e com créditos.
  * Avisos de Aniversário → canal de WhatsApp **oficial ou não oficial** conectado (os formatos aceitos dependem do canal).
* **Contatos com opt-out respeitado** — quem pediu para não receber campanhas é ignorado automaticamente.

## 📄 As páginas deste módulo

* [Campanha WhatsApp Não Oficial (módulo novo)](campanha-whatsapp-nao-oficial.md) — sequências, variações, grupos e ritmo de envio.
* [Campanhas do modelo anterior](campanhas-modelo-anterior.md) — a tela antiga, mantida para consulta e edição.
* [Campanha de Chamadas (áudio)](campanha-de-chamadas.md) — ligações com áudio no WhatsApp Plus.
* [Campanha WhatsApp Oficial (API Oficial)](campanha-api-oficial.md) — envio de templates aprovados pela Meta.
* [Campanha de E-mail](campanha-email.md) — editor, remetentes, agendamento e dashboard.
* [Campanha de SMS](campanha-sms.md) — créditos, segmentos e disparo.
* [Disparo de mensagens de aniversário](disparo-aniversario.md) — avisos automáticos para contatos com data de nascimento cadastrada.
* [Relatórios e acompanhamento](relatorios-e-acompanhamento.md) — onde ver o resultado de cada tipo.

## 🧰 Recursos que ajudam as campanhas

* **[Tracking Links](tracking-links.md)** — crie links com origem identificada para colocar nas mensagens e descobrir de onde vieram os cliques e as conversas.
* **[Formulários](formularios.md)** — páginas de captação que podem ser vinculadas a um Tracking Link. Cada envio conta como **conversão** do link e gera um lead. **Formulários não enviam campanhas.**
* **Rastreamento de Site** — mostra os visitantes no site em tempo real e identifica quem chegou por um Tracking Link. Veja [Rastreamento de Site](../../site-tracking.md).

## 📊 Como acompanhar

Cada tipo tem o seu acompanhamento (lista da campanha, tela de andamento ou relatório próprio). A página [Relatórios e acompanhamento](relatorios-e-acompanhamento.md) mostra **onde olhar em cada caso** e o que cada número significa.

Para as mensagens enviadas pela **API Oficial**, os relatórios ficam em **Relatórios → Marketing**: [Desempenho de Mensagens de Marketing](../../relatorios/marketing-messages.md) (cliques e visualizações dos templates) e [Meta Ads](../../relatorios/meta-ads.md) (anúncios).
