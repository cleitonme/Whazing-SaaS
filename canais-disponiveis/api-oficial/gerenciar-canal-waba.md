---
icon: shield-halved
description: >-
  Como ler o status do canal oficial, acompanhar os eventos da conta WABA
  enviados pela Meta e por que a exclusão do canal pode ficar bloqueada.
---

# Gerenciar o canal WABA (status, eventos e exclusão)

Depois de conectar um número na **API Oficial do WhatsApp (WABA)**, três coisas precisam de acompanhamento: o **status do canal**, os **avisos que a Meta envia sobre a conta** e a **hora de excluir o canal** (que depende de uma desconexão feita no aplicativo).

## 📍 Onde encontrar

Tudo fica na tela **Canais**:

* o **status** aparece no próprio cartão do canal;
* os **eventos da conta** ficam no menu do canal, em **Eventos da conta WABA**;
* a **exclusão** é feita no menu do canal, em **Excluir**.

## 🚦 Status do canal

O cartão do canal mostra a situação atual:

| Status | O que significa |
| --- | --- |
| **Ativo** | O canal está conectado e pode enviar e receber mensagens |
| **Inativo** | O canal está cadastrado, mas não está operando |
| **Desconectado** | A conexão caiu ou foi encerrada — é preciso reconectar |

Quando o canal aparece como **Desconectado**, o realinhamento é feito pela própria tela de Canais (reconectar o canal). O sistema **não** reconecta sozinho um número oficial desconectado.

> ⚠️ O envio pela API Oficial depende da conexão ativa. Se o canal estiver desconectado, as mensagens não saem até a reconexão.

## 📋 Eventos da conta WABA

**Onde fica:** menu do canal → **Eventos da conta WABA**.

A janela reúne os **avisos que a Meta enviou sobre aquela conta**: **restrições, violações, banimentos e mudanças de nível**. O histórico cobre os **últimos 12 meses**.

Cada evento mostra:

* o **tipo do evento** (o nome que a Meta envia, como `RESTRICTION`, `VIOLATION` e similares) — eventos de restrição, violação, bloqueio ou exclusão aparecem em **vermelho**;
* a **data e hora**;
* um **resumo** com o tipo de violação, o estado do bloqueio e a data, quando enviados;
* o **conteúdo completo (payload)** da mensagem da Meta, que pode ser aberto e **copiado**.

A lista carrega em páginas de 50 eventos, com o botão **Carregar mais**. É possível atualizar a qualquer momento pelo ícone de recarregar.

> 💡 Este painel é o lugar para entender **por que** a Meta restringiu um número. O payload copiado ajuda no atendimento com o suporte da Meta.

> 💡 Se nenhum evento tiver sido recebido, a tela mostra _\"Nenhum evento registrado para esta conta.\"_

## 🚫 Por que o canal não pode ser excluído

Ao tentar excluir um canal oficial, o sistema consulta a Meta antes de apagar. Se a **conta WhatsApp Business ainda estiver vinculada à integração**, a exclusão é **bloqueada** e aparece um aviso com o título **“Desconecte a integração no WhatsApp Business”**.

As duas situações possíveis:

| Situação | Mensagem |
| --- | --- |
| Conta ainda vinculada | _\"Esta conta WhatsApp Business ainda está vinculada à integração, por isso o canal não pode ser excluído.\"_ |
| Não foi possível confirmar na Meta | _\"Não foi possível confirmar na Meta a situação desta conta WhatsApp Business. A exclusão foi bloqueada por segurança. Tente novamente em alguns minutos.\"_ |

### Como liberar a exclusão

A desconexão precisa ser feita **no aplicativo WhatsApp Business**, no celular:

1. Abra o **WhatsApp Business**.
2. Vá em **Configurações → Conta → Plataforma comercial** (em algumas versões: **Apps e serviços comerciais**).
3. Selecione a **integração ativa**.
4. Toque em **Desconectar**.
5. Volte ao Whazing e tente excluir o canal novamente.

> ⚠️ O sistema **não desconecta por você**. Essa etapa é manual, no aplicativo — é uma proteção para não deixar a conta vinculada a uma integração que não existe mais.

> 💡 Se a mensagem for a de “não foi possível confirmar”, aguarde alguns minutos e tente de novo. A exclusão fica bloqueada por segurança enquanto a Meta não responder.

## ❓ Problemas comuns

**\"Meu canal está Desconectado e não volta sozinho.\"**
Reconecte o canal pela tela de Canais. Em números oficiais, a reconexão pode exigir passar novamente pelo fluxo de conexão (Embedded Signup), dependendo do tipo de canal.

**\"Não vejo o menu de Eventos da conta.\"**
O item aparece nos canais oficiais (WABA). Em canais não oficiais não há eventos de conta da Meta.

**\"O evento aparece em vermelho, o que faço?\"**
Abra o evento, copie o payload e verifique o motivo (violação, restrição ou bloqueio). Ajuste o conteúdo das mensagens/templates e, se necessário, use o suporte da Meta com o payload em mãos.

**\"Desconectei no aplicativo e a exclusão continua bloqueada.\"**
A Meta pode levar alguns instantes para refletir a desconexão. Aguarde e tente novamente; se persistir, confira se a integração realmente sumiu da lista de plataformas comerciais.

**\"Excluí o canal por engano.\"**
A exclusão remove o canal do sistema. Para voltar a usar o número, é preciso conectar novamente.

***

## 👣 Próximos passos

* [API Oficial do WhatsApp](api-oficial-do-whatsapp-meta.md) — conexão do canal
* [Configuração do WABA Incorporado (Coexistência)](configuracao-do-waba-incorporado-coexistencia.md)
* [Sincronização com o WhatsApp Business (Coexistência)](sincronizacao-whatsapp-business-coexistencia.md)
* [COEX — Problemas de conexão e reconexão](limitacoes-e-erros/coex-api-oficial-problemas-de-conexao-e-reconexao.md)
