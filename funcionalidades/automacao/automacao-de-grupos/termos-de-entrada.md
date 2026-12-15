# Termos de entrada e Solicitações

A automação **Termos de uso antes de entrar** pede que a pessoa leia e aceite os termos **numa conversa privada** antes de a entrada no grupo ser aprovada. A aba **Solicitações** mostra quem recebeu os termos, quem aceitou e o que aconteceu com cada pedido.

***

## 📜 Termos de uso antes de entrar (no modelo)

### Como funciona

1. Alguém pede para entrar no grupo.
2. O sistema envia as **mensagens dos termos** para a pessoa em conversa privada, na ordem configurada.
3. A pessoa responde com a **palavra de aceite** (ou com a palavra de recusa, se você tiver configurado).
4. Se aceitar, a entrada é aprovada automaticamente. Se recusar, não responder no prazo ou der erro no envio, vale a opção escolhida em **Se recusar, não responder no prazo ou não der para enviar**.

> 💡 Ao responder a palavra de aceite, a pessoa autoriza a automação a aprovar a entrada dela no grupo. Essa explicação é enviada automaticamente junto com a **última mensagem** dos termos.

### Campos

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Ligar/desligar** | Ativa ou desativa os termos. | Desligado |
| **Mensagens dos termos** | Textos enviados em sequência, nesta ordem. Use o botão `{nome}` para inserir o nome da pessoa. | Até **5 mensagens**, cada uma com até **1.000 caracteres** |
| **Palavra de aceite** | A pessoa precisa responder exatamente esta palavra para aceitar. | **ACEITO** · até **20 caracteres** |
| **Palavra de recusa (opcional)** | Palavra que recusa a entrada. Deixe em branco para não oferecer recusa. Não pode ser igual à de aceite. | **RECUSO** · até **20 caracteres** |
| **Frase que pede o aceite** | Texto colocado no fim da última mensagem. Use `{aceite}` para escrever a palavra de aceite. Deixe em branco para usar o texto padrão — a explicação do que o aceite autoriza é **sempre enviada**. | Até **300 caracteres** (padrão) |
| **Frase que oferece a recusa** | Só aparece se houver palavra de recusa. Use `{recusa}` para escrever a palavra de recusa. Em branco usa o texto padrão. | Até **300 caracteres** (padrão) |
| **Espera entre as mensagens (segundos)** | Tempo entre uma mensagem dos termos e a próxima. **0** envia tudo de uma vez. | **0** · máximo padrão de **300 segundos** |
| **Prazo para responder (horas)** | Quanto tempo a pessoa tem para responder. O sistema verifica o prazo **a cada 5 minutos**. | **24 horas** · máximo padrão de **168 horas** |
| **Se recusar, não responder no prazo ou não der para enviar** | Escolha entre **Manter o pedido aguardando decisão manual** ou **Negar o pedido**. Negar descarta o pedido — a pessoa precisa solicitar entrada de novo. | **Manter o pedido aguardando decisão manual** |
| **Oferecer botão de aceite quando o canal permitir** | Mostra botões de aceite e recusa no lugar de exigir que a pessoa digite a palavra. | Desligado |
| **Encerrar a conversa dos termos depois da resposta** | Liga/desliga o fechamento do atendimento aberto por essa conversa privada. | **Ligado** |

### Dicas importantes sobre os campos

* **Mensagens:** use as setas **↑** e **↓** para mudar a ordem e a **lixeira** para remover (não é possível remover a única mensagem). O botão **Adicionar mensagem** para quando atingir o limite.
* **Botão de aceite:** segundo a própria tela, **só funciona no WhatsApp Plus**. No **Wuzapi**, a pessoa responde digitando a palavra, porque a entrega de botões desse provedor não é confiável.
* **Fechar o atendimento depois da resposta:** ligado, o atendimento aberto por essa conversa é fechado e o chatbot e a integração daquele ticket são desarmados, para a pessoa não cair num fluxo que não pediu. **Conversa que já está com um atendente nunca é alterada.**
* **Prévia da conversa:** clique em **Prévia da conversa** para ver as mensagens na ordem, com a frase de aceite/recusa na última e os botões quando a opção de botão estiver ligada.

> ⚠️ **Aviso de risco da tela:** *“Os termos são enviados em conversa privada para quem talvez nunca tenha falado com você. Em grande volume, isso aumenta o risco de o número ser marcado como spam.”*

**O que aparece no card do modelo:** “Termos de uso antes de entrar” e um resumo como *“2 mensagem(ns) · aceite com "ACEITO" · prazo de 24h”*.

> ⚠️ **Precisa confirmar:** o comportamento exato do prazo, da contagem de versões e de como o sistema identifica cada pedido de entrada depende do servidor; a tela não mostra esses detalhes.

***

## 📋 Aba Solicitações

A aba **Solicitações** lista os pedidos de entrada que passaram pelos termos. Ela é **somente para consulta** — não tem botão para aprovar ou negar.

### Filtros

* **Canal de WhatsApp** — mostra só os pedidos de um canal (ou todos).
* **Situação** — **Todas as situações**, **Aguardando resposta**, **Aceito**, **Recusado**, **Expirado** ou **Erro**.

### Colunas

| Coluna | O que mostra |
| --- | --- |
| **Grupo** | Grupo em que a pessoa pediu para entrar. |
| **Pessoa** | Nome e/ou telefone de quem pediu. |
| **Situação** | Etiqueta colorida com a situação. Passe o mouse sobre **Aceito** para ver **“Entrada aprovada em (data)”**, quando disponível. |
| **Versão** | Versão dos termos usada naquele pedido. |
| **Enviado** | Data e hora em que os termos foram enviados. |
| **Respondido** | Data e hora da resposta. |
| **Prazo** | Data e hora limite para resposta. |
| **Detalhe** | Explicação quando houve falha. |

### Significado das situações

| Situação | O que significa |
| --- | --- |
| **Aguardando resposta** | Os termos foram enviados e a pessoa ainda não respondeu. |
| **Aceito** | A pessoa respondeu com a palavra de aceite. |
| **Recusado** | A pessoa respondeu com a palavra de recusa. |
| **Expirado** | O prazo para resposta terminou. |
| **Erro** | Houve uma falha no processo. Veja o **Detalhe**. |

### Detalhes de falha

| Detalhe | O que significa |
| --- | --- |
| **Sem telefone para enviar no privado** | Não foi possível iniciar a conversa privada com a pessoa. |
| **Falha ao enviar os termos** | O envio das mensagens dos termos não funcionou. |
| **Aceitou, mas a aprovação falhou no provedor** | A pessoa aceitou, mas o WhatsApp não confirmou a aprovação da entrada. |
| **Falha ao negar o pedido** | O sistema tentou negar o pedido, mas o provedor não confirmou. |

> 💡 A tabela mostra **20** solicitações por página. Use as setas no rodapé para ver as próximas.

***

## 👣 Próximos passos

* [Modelos de automação](modelos.md)
* [Aplicar modelo aos grupos](grupos.md)
* [Moderação](moderacao.md)
* [Comandos no grupo](comandos-no-grupo.md)
* [Estatísticas](estatisticas.md)
* [Resumos por IA](resumos.md)
* [Voltar para Automação de Grupos](README.md)
