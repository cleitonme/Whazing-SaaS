---
description: Como criar e acompanhar campanhas de SMS, com créditos e cálculo de segmentos
icon: comment-sms
---

# Campanha de SMS

Campanha de SMS envia uma **mensagem de texto** para uma lista de contatos por um **canal SMS**. Cada envio consome **créditos de SMS** da sua conta.

## ✅ Pré-requisitos

| Requisito | O que significa |
| --- | --- |
| **Canal SMS configurado** | Precisa existir um canal do tipo **SMS** em **Canais**. A tela só lista canais desse tipo |
| **Créditos de SMS** | Cada mensagem enviada consome créditos (veja abaixo). Sem saldo, a campanha não inicia |
| **Adicional "SMS"** | O recurso é vendido como adicional. Sem ele, a tela mostra como contratar |
| **Perfil admin ou supervisor** | A tela é restrita a esses perfis |

> 💡 A configuração do provedor, das rotas e dos pacotes de créditos está em [SMS](../../../canais-disponiveis/sms.md).

## 💳 Como o custo é calculado

O SMS é cobrado por **parte (segmento)** de mensagem. Uma mensagem longa vira **várias partes** e custa mais:

* o editor mostra **quantas partes** a mensagem ocupa e a **codificação** usada;
* a prévia informa: _"Vai consumir X crédito(s) por contato"_;
* o custo total é **partes × contatos** da campanha.

Exemplo: uma mensagem de **2 partes** para **100 contatos** consome até **200 créditos**.

> 💡 Diminuir o texto (e evitar acentos/caracteres especiais quando possível) reduz o número de partes e o custo por envio. O limite de caracteres por parte está explicado em [SMS](../../../canais-disponiveis/sms.md#13-limite-de-caracteres-do-sms).

## 📍 Onde encontrar

Menu **Campanhas → SMS**.

## 🖥️ Tela inicial

| Coluna | O que mostra |
| --- | --- |
| **#** | Identificação da campanha |
| **Campanha** | Nome da campanha |
| **Status** | Rascunho, Agendada, Enviando, Pausada, Finalizada ou Cancelada |
| **Qtd. contatos** | Quantos contatos estão na campanha |
| **Enviados** | Quantas mensagens já saíram |
| **Falhas** | Quantos envios falharam |

### Ações

| Ação | O que faz | Quando aparece |
| --- | --- | --- |
| 👥 **Lista de contatos** | Abre os contatos da campanha | Sempre |
| ▶️ **Iniciar** | Confirma o custo e começa o envio | Em **rascunho** e **cancelada** |
| ⏸️ **Pausar** | Pausa o envio | Em **agendada** e **enviando** |
| ▶️ **Retomar** | Continua de onde parou | Em **pausada** |
| ⛔ **Cancelar** | Cancela a campanha | Em **agendada**, **pausada** e **enviando** |
| ✏️ **Editar** | Abre o cadastro | Em **rascunho** e **pausada** |
| 🗑️ **Excluir** | Apaga a campanha | Em qualquer status que **não** seja agendada/enviando |

## ➕ Criar uma campanha (passo a passo)

Clique em **Adicionar**. O cadastro é uma janela única:

| Campo | O que preencher |
| --- | --- |
| **Campanha** | Nome interno da campanha |
| **Canal SMS** | O canal que vai enviar |
| **Mensagem** | O texto do SMS. Use as etiquetas de variáveis para inserir dados do contato |
| **Início/Fim da janela** | Faixa de horário permitida para envio (padrão 08:00–18:00) |
| **Agendar para** | Data e hora do envio (opcional) |
| **Intervalo entre envios (segundos)** | Espera entre um SMS e o próximo (padrão 20) |
| **Fechar ticket automaticamente após o disparo** | Ligado, os tickets criados pela campanha são fechados. Desligado, ficam **pendentes na fila** de atendimento |

Variáveis disponíveis: `{{name}}` (nome completo), `{{firstName}}` (primeiro nome), `{{email}}` e `{{phoneNumber}}`.

Ao digitar a mensagem, o sistema calcula as **partes** e avisa quantos créditos serão usados por contato.

Clique em **Salvar**. A campanha nasce como **rascunho**, sem contatos.

## 👥 Adicionar contatos

Na lista, clique em **Lista de contatos** e use **incluir contatos** para escolher quem recebe. A tela mostra **Nome**, **Telefone**, **Status**, **Último erro** e permite **remover** contatos.

Situações de cada contato: **Pendente**, **Na fila**, **Enviando**, **Enviado**, **Entregue**, **Falhou** e **Cancelado**.

## ▶️ Iniciar

Ao clicar em **Iniciar**, o sistema mostra uma confirmação com:

* seu **saldo atual**;
* o **custo estimado** do disparo (partes × contatos);
* a quantidade de contatos.

Se o saldo **não for suficiente**, aparece o aviso **"Saldo insuficiente"** com o botão para abrir **Créditos SMS** (menu SMS → Créditos). A campanha não inicia até você comprar créditos.

Confirme e o envio começa. A mensagem **"Campanha iniciada"** aparece e a lista é atualizada.

## 📊 Acompanhar

A lista mostra **Enviados** e **Falhas** por campanha. Para o detalhe por contato (status e último erro), abra **Lista de contatos**.

Para o consumo de créditos, acompanhe em **SMS → Créditos** (saldo, pacotes e extrato) e no [Relatório de SMS](../../../canais-disponiveis/sms.md#10-relatório-de-sms).

## ⚠️ Limitações e pontos a validar

* O frontend **não mostra** qual provedor/rota entrega o SMS — isso é configurado em **Canais** ([SMS](../../../canais-disponiveis/sms.md)).
* **Não é possível confirmar no frontend** se mensagens **falhadas** devolvem créditos, nem o prazo de entrega. Considere como ponto a validar com o suporte.
* O saldo exibido na confirmação é uma **estimativa** baseada nas partes da mensagem e no número de contatos.

## 👣 Próximos passos

* [SMS — configuração do canal e créditos](../../../canais-disponiveis/sms.md)
* [Relatórios e acompanhamento](relatorios-e-acompanhamento.md)
* [Voltar para Campanhas](README.md)
