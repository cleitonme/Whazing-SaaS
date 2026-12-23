# Configurações da empresa pela IA

A área **Configurações da empresa**, dentro de **Conexões de IA**, permite que o assistente de IA:

* consulte configurações da empresa com explicação em linguagem simples;
* descubra qual configuração pode explicar um problema relatado;
* consulte o comportamento de um canal;
* altere uma configuração permitida, com confirmação e registro na Auditoria.

São **4 ferramentas**:

| Ferramenta | Tipo |
| --- | --- |
| **Descobrir qual configuração causa um problema** | 🟢 Consulta |
| **Consultar as configurações da empresa** | 🟢 Consulta |
| **Consultar o comportamento de um canal** | 🟢 Consulta · usa o alcance |
| **Alterar uma configuração da empresa** | 🔴 Alto impacto |

> ⚠️ **Nenhuma ferramenta desta área é recomendada.** Elas não entram no atalho **Começar pelo recomendado** e precisam ser ligadas manualmente no Passo 2 (**O que a IA pode fazer**).
>
> Para alterar configurações, a conexão precisa estar em **Leitura e alterações autorizadas** e a ferramenta **Alterar uma configuração da empresa** precisa ser liberada com aceite de alto impacto.

***

## 🔒 O que nunca é exposto

As configurações da empresa ficam guardadas em uma estrutura que também contém chaves e tokens. Por isso, este módulo trabalha com uma **lista permitida**:

* Só configurações declaradas no catálogo podem ser lidas ou alteradas.
* **Chave de API, token e senha nunca saem** por essas ferramentas, em nenhuma circunstância.
* Chave que não está na lista não existe para a IA — a resposta nem confirma se ela existe no sistema.
* A consulta de canal **não traz** token, sessão, proxy, credencial de e-mail nem configuração da Meta.

Na versão atual, o catálogo de configurações da empresa tem **58 configurações** em **11 grupos**; **52 podem ser alteradas pela IA** e **6 são somente leitura**.

***

## 📋 Consultar as configurações da empresa

Ferramenta: **Consultar as configurações da empresa**.

Mostra, para cada configuração:

* a chave interna;
* o nome que aparece na tela;
* o que ela faz, em linguagem simples;
* onde fica no menu;
* o grupo;
* o valor atual e como está em palavras (**Ligada** / **Desligada**, por exemplo);
* se nunca foi configurada (usando o padrão);
* o tipo e os valores aceitos;
* se pode ser alterada pela IA;
* quando não pode ser alterada, o motivo.

Ela aceita filtrar por:

* **Grupo** — uma das áreas abaixo;
* **Busca** — palavra procurada no nome, na explicação ou na chave;
* **Limite** — 25 itens por padrão, no máximo 50.

### Grupos de configurações (11)

| Grupo na tela | Exemplos do que contém |
| --- | --- |
| **Exibição na tela de atendimento** | Guia de Chatbots, ocultar guia sem tickets, exibir conexões desconectadas, nome do canal |
| **Quem enxerga o quê** | Tickets privados de outros usuários, tickets encerrados, tickets no chatbot |
| **O que o atendente pode fazer** | Desabilitar assinatura, reabrir ticket, entrar como participante |
| **Carteira de clientes** | Forçar atendimento via carteira, contatos visíveis, ocultar contatos sem carteira |
| **Grupos do WhatsApp** | Ignorar mensagens de grupo, notificações de grupos, transferir tickets de grupos |
| **Comportamento das mensagens** | Agrupar mensagens de tickets diferentes, reações como resposta, pacote de arquivos |
| **API Oficial (WABA / Hub)** | Envio sem template, concatenador de mensagens e modo |
| **Limites de carregamento da lista** | Quantos atendimentos em atendimento, aguardando e encerrados carregar por página |
| **Kanban** | Compartilhar Kanban entre usuários, contatos de tickets sem usuário, tickets fechados |
| **Tarefas** | Criar tarefas para outras equipes ou usuários, supervisor acompanhar tarefas |
| **Inteligência artificial** | Menu de IA no atendimento, Copiloto usar catálogo/base, prompt do Melhorar Texto, provedores do Copiloto/concatenador, fila da classificação automática |

> 💡 Os textos de nome, explicação e localização são os mesmos da tela de configurações do produto.

***

## 🩺 Descobrir qual configuração causa um problema

Ferramenta: **Descobrir qual configuração causa um problema**.

1. Chamada **sem argumento**: devolve a lista de problemas reconhecidos.
2. Chamada com o **sintoma** escolhido: compara as configurações que podem causar aquele problema com o valor atual da empresa.

A resposta separa:

* **Configurações que explicam o problema** — estão no estado que causa o problema, com o valor atual, o motivo e o que fazer;
* **Configurações que já estão corretas**;
* **Também confira** — causas que **não** são configuração, como fila, canal ou permissão de usuário, para a IA não afirmar que está tudo certo quando o problema é outro.

Problemas reconhecidos na versão atual (11):

| Sintoma na IA | Descrição |
| --- | --- |
| `atendimento-nao-aparece` | O atendente não vê um atendimento que deveria aparecer na lista |
| `mensagem-nao-aparece` | As mensagens da conversa não aparecem para o atendente |
| `grupo-nao-abre-atendimento` | Mensagem de grupo do WhatsApp não vira atendimento |
| `contato-nao-aparece` | Um contato não aparece na lista de contatos |
| `kanban-vazio` | O Kanban está vazio ou faltam contatos nele |
| `nao-consigo-enviar-fora-24h` | Não consigo enviar mensagem no canal oficial e aparece aviso de template |
| `atendente-nao-consegue-agir` | O atendente não consegue assumir, reabrir ou entrar num atendimento |
| `atendimento-vai-para-pessoa-errada` | O atendimento foi para o atendente errado, ou o bot não atendeu |
| `menu-de-ia-nao-aparece` | O menu de IA não aparece na tela de atendimento |
| `tarefa-nao-aparece` | Tarefas de outras pessoas não aparecem, ou não consigo criar tarefa para alguém |
| `mensagens-demais-no-canal-oficial` | A empresa está gastando muitas mensagens na API Oficial |

***

## 📱 Consultar o comportamento de um canal

Ferramenta: **Consultar o comportamento de um canal**.

Mostra como **um canal** está configurado, em grupos. Só consulta canais que estão dentro do **Alcance da consulta** da conexão; o `canalId` vem da ferramenta **Listar os canais que esta conexão pode consultar**.

Grupos de comportamento do canal (9, com 53 campos na versão atual):

| Grupo | Exemplos do que mostra |
| --- | --- |
| **Identificação e conexão** | Nome, tipo, situação da conexão, número/identificador, canal ativo, canal padrão, presença, fila padrão, fluxo (chatbot) |
| **Mensagens automáticas** | Mensagem e texto ao iniciar; mensagem e texto ao transferir; mensagem de despedida |
| **Encerramento do atendimento** | Encerrar atendimento parado, tempo até encerrar, mensagem de encerramento, palavras que encerram, resposta ao encerrar por palavra-chave |
| **Áudio do cliente** | Aceitar áudio do cliente, mensagem quando o áudio é recusado |
| **Transcrição de áudio** | Transcrever áudio em texto, áudio do atendente, áudio em grupos, enviar transcrição ao cliente |
| **Avaliação de atendimento** | Pedir avaliação ao encerrar, avaliação voluntária, formato de lista, tempo para responder, textos, comentário em nota baixa, avaliação por IA, intervalo entre avaliações |
| **Filtros de mensagem** | Ignorar grupos neste canal, ignorar mensagens do próprio número, ignorar mensagens de fora do sistema, pausar bot quando responderem pelo celular, situação ao pausar, não abrir atendimento para comentário |
| **Chamadas de voz e vídeo** | Recusar chamadas recebidas, mensagem ao recusar, não abrir atendimento para chamada, pedir permissão antes de ligar, chamadas pelo Orkesio, gravar chamadas de voz/vídeo |
| **Horário de atendimento** | Horário de atendimento do canal, mensagem fora do horário |

A ferramenta é **somente leitura**. Para alterar o comportamento do canal, a pessoa precisa abrir a tela indicada em **ondeFica**.

***

## ✏️ Alterar uma configuração da empresa

Ferramenta: **Alterar uma configuração da empresa** — **Alto impacto**.

Ela aceita **uma configuração por chamada**, com a **chave** e o **valor novo**. Regras confirmadas no código:

* Só funciona para configurações marcadas como alteráveis pela IA. Chave fora do catálogo ou não alterável é recusada com o motivo.
* Só aceita valores previstos em **valores aceitos**:
  * **liga/desliga:** `enabled` ou `disabled`;
  * **opções:** apenas as opções da lista;
  * **número:** número inteiro entre **1 e 1000**.
* Se o valor já for o atual, nada é alterado.
* A mudança vale **imediatamente para todos os atendentes da empresa**.
* A alteração fica registrada na **Auditoria**, no nome do administrador que criou a conexão de IA.
* Com a confirmação ligada, a operação pede aprovação antes de executar (como as demais de alto impacto).
* A resposta informa o nome da configuração, onde fica, de qual valor mudou para qual valor e avisa que já vale para todos.
* Algumas configurações não têm desfazer prático. Exemplo dado pela própria tela: desligar **Ignorar mensagens de grupo** passa a abrir atendimento para todo grupo, e ligar de novo não apaga os atendimentos já criados.

### Configurações somente leitura (6)

Estas podem ser consultadas, mas **não alteradas** pela IA:

| Configuração | Por que não pode ser alterada |
| --- | --- |
| **Texto da mensagem do link do chat externo** | É texto livre que o cliente final lê. Alterar exige revisão humana da redação |
| **Texto do botão do chat externo** | É texto livre que o cliente final lê. Alterar exige revisão humana da redação |
| **Prompt do recurso Melhorar Texto** | É texto livre que muda como a IA responde a todos os atendentes. Escrever um prompt é decisão humana |
| **Provedor de IA do Copiloto** | Trocar o provedor envolve chave de API e cobrança. É decisão do administrador, na tela |
| **Provedor de IA do concatenador** | Trocar o provedor envolve chave de API e cobrança. É decisão do administrador, na tela |
| **Fila para onde a classificação automática transfere** | É o ID de uma fila. Gravar um valor errado quebra a transferência para humano em silêncio |

***

## ❓ Dúvidas rápidas

**Preciso ligar qual ferramenta para o assistente responder "como está configurado?"**
**Consultar as configurações da empresa** (e, se quiser explicar problemas, **Descobrir qual configuração causa um problema**).

**A IA consegue ver minha chave de API?**
Não. Chave de API, token e senha nunca saem pela lista permitida.

**A IA pode mudar qualquer configuração?**
Não. Só as **52** marcadas como alteráveis, e só com os valores aceitos. As outras **6** são somente leitura.

**A mudança feita pela IA aparece para todos?**
Sim, vale na hora para a empresa inteira. E fica registrada na Auditoria no nome do administrador que criou a conexão.

**Para consultar o comportamento de um canal, preciso liberar o alcance?**
Sim. A ferramenta usa o mesmo **Alcance da consulta** de atendimentos; canal fora do alcance não pode ser consultado.
