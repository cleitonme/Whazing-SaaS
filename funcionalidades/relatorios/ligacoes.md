---
icon: phone
description: >-
  Relatórios de ligações feitas pelo WhatsApp e por telefonia (SIP/ramal), com
  filtros, duração, gravação e transcrição.
---

# Ligações

A seção **Ligações** reúne os registros de chamadas do sistema: as ligações feitas **pelo WhatsApp** e as ligações da **telefonia (SIP/ramal)**.

**Onde ficam:** menu **Relatórios** → seção **Ligações**.

> 💡 As **chamadas internas** (voz e vídeo entre usuários, pelo chat interno) e as chamadas com o cliente pelo navegador têm um guia próprio: [Relatório de Chamadas](../chamadas-internas.md#-relatório-de-chamadas).

***

## 📱 Logs de Chamadas WhatsApp

**Para que serve:** mostrar as ligações de voz feitas pelo WhatsApp, com data, duração, status e gravação.

**Filtros:**

| Filtro | O que faz |
| --- | --- |
| **Usuário** | Ligações de um atendente |
| **Contato** | Ligações com um cliente específico (busque pelo nome) |
| **Ticket** | Ligações de um atendimento (pelo número do ticket) |
| **Canal** | Ligações de um número/conexão |
| **Direção** | **Recebidas**, **Realizadas** ou **Todas** |
| **Data Inicial / Data Final** | Período consultado |

**Cartões de resumo:** **Total de Chamadas**, **Recebidas** e **Realizadas**.

**Situações possíveis:** Chamando, Atendida, Terminada, Gravação e Transferida.

**Na tabela:**

* **Gravação** — quando existe áudio, você pode ouvir a ligação;
* **Transcrever áudio** — converte a gravação em texto (depende de um serviço de transcrição configurado);
* **Ver transcrição** — abre o texto já transcrito, com opção de copiar.

**Excluir gravações:**

* **Excluir gravação** — apaga o áudio de uma chamada, com confirmação;
* **Excluir gravações em massa** — apaga os áudios de um período. A tela informa quantas gravações foram encontradas antes de confirmar.

> ⚠️ A exclusão de gravação **não pode ser desfeita**. O registro da chamada continua; o que some é o arquivo de áudio.

> 💡 Se a transcrição não estiver disponível, a tela avisa que nenhum serviço de transcrição está configurado e indica onde ajustar.

***

## ☎️ Logs de Chamadas SIP

**Para que serve:** mostrar as ligações da telefonia SIP (ramais), com número, direção, duração e transferências.

**Filtros:** **Usuário**, **Direção**, **Contato**, **Ticket**, **Número telefone** e período.

**Informações da tabela:** data, número/ramal, direção (recebida ou realizada), duração da ligação, status e transferência (para quem a chamada foi transferida).

> 💡 Este relatório depende da telefonia SIP estar configurada na sua instalação. Sem servidor SIP, a lista fica vazia.

***

## ❓ Problemas comuns

**\"Não aparece nenhuma ligação do WhatsApp.\"**
Confira o período, o canal e a direção. Se as chamadas do WhatsApp não estiverem habilitadas no canal, não há o que listar.

**\"A gravação não toca.\"**
O arquivo pode ter sido excluído ou a gravação pode não ter sido gerada naquela chamada. A coluna **Gravação** mostra quando existe áudio.

**\"Não consigo transcrever.\"**
A transcrição precisa de um serviço configurado. A própria tela informa quando ele não está disponível.

**\"Apaguei uma gravação por engano.\"**
Não há como recuperar: o arquivo é removido definitivamente. O registro da chamada permanece no relatório.

**\"As ligações SIP não aparecem.\"**
Verifique se o servidor SIP está configurado e registrado. Sem ele, o sistema não recebe os eventos das chamadas.

***

## 👣 Próximos passos

* [Relatórios (visão geral)](README.md)
* [Relatório de Chamadas](../chamadas-internas.md#-relatório-de-chamadas)
* [Chamadas de Voz (WaCalls)](../wacalls-uso.md)
* [Bloquear Chamadas do WhatsApp](../../canais-disponiveis/bloquear-chamadas.md)
