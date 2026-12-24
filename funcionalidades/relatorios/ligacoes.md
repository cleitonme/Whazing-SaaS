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

**Para que serve:** mostrar as ligações de voz e vídeo feitas pelo WhatsApp, com data, duração, status e gravação.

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

**Situações possíveis:** Chamando, Atendida, Terminada, Gravação e Transferida. Na coluna **Gravação**, aparecem separadamente a modalidade (**Áudio** ou **Vídeo**) e o estado da gravação: **Gravação concluída**, **Gravação não concluída**, **Falha ao salvar**, **Gravação desativada** ou **Sem gravação**.

**Na tabela:**

* **Gravação** — mostra a modalidade e o estado. Quando existe arquivo de áudio, aparece o **player de áudio**; quando existe arquivo de vídeo, aparece o **player de vídeo** logo abaixo. Os dois podem existir na mesma ligação;
* **Transcrever áudio** — converte a gravação em texto (depende de existir gravação de áudio e de um serviço de transcrição configurado);
* **Ver transcrição** — abre o texto já transcrito, com opção de copiar.

**Excluir gravações:**

* **Excluir gravação** — apaga o áudio e o vídeo de uma chamada (quando existirem), com confirmação;
* **Excluir gravações em massa** — apaga as gravações de um período. A tela informa quantas gravações foram encontradas antes de confirmar. O aviso da tela cita os arquivos de áudio, mas o sistema também apaga as gravações em vídeo do período.

> ⚠️ A exclusão de gravação **não pode ser desfeita**. O registro da chamada continua; o que some são os arquivos de áudio e vídeo (e, sem o áudio, a transcrição não fica disponível na linha).

> 💡 Se a transcrição não estiver disponível, a tela avisa que nenhum serviço de transcrição está configurado e indica onde ajustar. Uma ligação gravada apenas em vídeo, sem gravação de áudio separada, não mostra o botão de transcrição.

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
O arquivo pode ter sido excluído ou a gravação pode não ter sido gerada naquela chamada. A coluna **Gravação** mostra a modalidade, o estado e os players de áudio e/ou vídeo quando os arquivos existem.

**\"Não consigo transcrever.\"**
A transcrição precisa de gravação de áudio e de um serviço configurado. A própria tela informa quando ele não está disponível. Ligação gravada apenas em vídeo não tem botão de transcrição.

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
