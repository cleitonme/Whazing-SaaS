---
icon: webhook
---

# Webhook e N8N

## 🌐 **WebHook - Visão Geral**

O sistema **Whazing** oferece suporte a **WebHooks** de duas maneiras principais, configuradas em um **único lugar**:

> **Automação e Integrações → Webhooks/N8N**

Na tela, há **seis abas**:

* 🧩 **Integrações por Canal** — o webhook é aplicado a **todos os atendimentos de um canal** (ex.: um número de WhatsApp conectado). Também pode enviar **Alterações em grupos**.
* ⚙️ **Integrações por Fila** — o webhook é aplicado **somente aos atendimentos de uma fila** (integrações do tipo **N8N**). Também pode enviar **Alterações em grupos**.
* 📅 **Webhook da Agenda** — eventos de agendamento.
* 📊 **Webhook do Kanban** — eventos dos cards do Kanban.
* 📈 **Webhook do Kanban Pro** — eventos dos cards do Kanban Pro.
* 📸 **Comentários do Instagram** — evento de comentário novo no Instagram. Veja a página própria [Webhook de Comentários do Instagram](../webhook-instagram.md).

> 💡 A visão geral de todas as abas, com os links para cada guia, está em [Webhooks](../README.md).

***

### 🧩 **1. Pela Fila (Integrações por Fila)**

**Caminho:** `Automação e Integrações → Webhooks/N8N → aba Integrações por Fila`

1. Clique em **Nova Integração N8N**.
2. Preencha os campos:
   * **Nome da integração** (obrigatório — serve para você identificar)
   * **URL do Webhook/N8N** (obrigatória — é para onde o Whazing fará o `POST`)
   * **Eventos** — marque quais eventos deseja receber
3. (Opcional) Em **Mostrar configurações avançadas**, informe o **Bearer Token / API Key**.
4. Clique em **Testar integração** para confirmar que a URL responde.
5. Clique em **Salvar**.
6. Na lista, clique no botão **foguete (Vincular à fila)**. O assistente vai:
   * procurar uma fila já vinculada a essa integração **ou** criar uma nova fila com o mesmo nome da integração;
   * vincular a integração à fila, deixando-a **ativa automaticamente** (a opção **“Inicia Integração ao transferir”** já vem marcada para integrações N8N);
   * (opcional) permitir escolher os **canais** que serão associados a essa fila.

> 💡 **Importante:** se você preferir, pode vincular a integração a uma fila **existente** por **Cadastros → Filas** (editando a fila e selecionando a integração). A opção **“Inicia Integração ao transferir”** fica disponível na edição da fila.

**Quando os eventos são enviados?**

* Quando um ticket é **transferido para a fila vinculada**, a integração é ativada para aquele ticket;
* Se **“Inicia Integração ao transferir”** estiver marcado, a integração dispara **imediatamente** ao transferir (usando a última mensagem recebida);
* A partir daí, **cada nova mensagem** (recebida ou enviada) daquele ticket dispara o webhook, respeitando os eventos marcados.

***

### 🔧 **2. Pelo Canal (Integrações por Canal)**

**Caminho:** `Automação e Integrações → Webhooks/N8N  → aba Integrações por Canal`

1. A aba lista os canais disponíveis (WhatsApp, WhatsApp Oficial, etc. — os canais de **E-mail** e **SMS** não aparecem, pois não usam webhook por canal).
2. Clique em **Configurar** no canal desejado.
3. Ative o interruptor **Integração Ativada**.
4. Informe a **URL do Webhook/N8N** (obrigatória — endereço que receberá os eventos).
5. Marque os **Eventos** desejados.
   * Para receber mudanças nos grupos, marque **Alterações em grupos** no bloco **Eventos de grupo**.
   * Caso **nenhum evento** (de mensagem, de atendimento ou de grupo) esteja marcado, **nenhuma requisição será enviada**.
6. (Opcional) Em **Mostrar configurações avançadas**, informe o **Bearer Token / API Key** — usado para validar a origem do webhook no destino.
7. Clique em **Testar integração** e depois em **Salvar**.

> 💡 O status do canal muda para **Ativo** assim que a opção **Integração Ativada** estiver ligada. Na aba de filas, o status fica **Ativo** quando a integração está vinculada a pelo menos uma fila.

***

## 📋 **Campos da tela (explicados um a um)**

### Na aba **Integrações por Canal**

| Campo / Opção                       | O que faz                                                                                                                   |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Integração Ativada**              | Liga ou desliga o envio de eventos do canal para o webhook. Se estiver desligada, nada é enviado, mesmo com URL preenchida. |
| **URL do Webhook/N8N**              | Endereço (`https://...`) que receberá as requisições `POST`. Obrigatória e precisa ser uma URL válida.                      |
| **Eventos**                         | Lista de interruptores que escolhem **quais acontecimentos** geram envio (ver tabela abaixo).                               |
| **Mostrar configurações avançadas** | Expande a seção de autenticação.                                                                                            |
| **Bearer Token / API Key**          | Token opcional enviado no cabeçalho da requisição. Deixe em branco se o destino não exigir autenticação.                    |
| **Testar integração**               | Envia uma requisição de teste real (feita pelo servidor) para a URL informada e mostra o resultado.                         |
| **Salvar**                          | Grava a configuração do canal.                                                                                              |

### Na aba **Integrações por Fila**

| Campo / Opção                       | O que faz                                                                                       |
| ----------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Nome da integração**              | Nome de identificação. Obrigatório.                                                             |
| **URL do Webhook/N8N**              | Endereço que receberá as requisições `POST`. Obrigatória e precisa ser uma URL válida.          |
| **Eventos**                         | Lista de interruptores que escolhem **quais acontecimentos** geram envio (ver tabela abaixo).   |
| **Mostrar configurações avançadas** | Expande a seção de autenticação.                                                                |
| **Bearer Token / API Key**          | Token opcional enviado no cabeçalho da requisição.                                              |
| **Testar integração**               | Envia uma requisição de teste real para a URL.                                                  |
| **Salvar**                          | Cria/atualiza a integração. Ao criar, o sistema já abre o assistente de **vínculo com a fila**. |

Na lista de integrações por fila também existem os botões de ação em cada card:

* 🚀 **Vincular à fila** — abre o assistente que cria/víncula a fila e ativa a integração;
* ✏️ **Editar** — abre o mesmo formulário para alterar nome, URL, eventos e token;
* 📄 **Duplicar** — cria uma cópia da integração com o nome `(cópia)`;
* 🗑️ **Excluir** — remove a integração (confirme na janela).

***

## 🔔 **Eventos disponíveis**

> ⚠️ Os nomes abaixo são os que aparecem na tela atual. Não invente outros: o que não estiver nesta lista não gera webhook.

Nas abas **Canal** e **Fila**, a tela separa os interruptores em blocos:

| Bloco na tela | O que significa |
| --- | --- |
| **Eventos de mensagem** | Disparam a cada mensagem do atendimento. Só saem se o status do atendimento estiver marcado em **Filtros das mensagens**, abaixo. |
| **Eventos de atendimento** (só na aba Canal) | Disparam quando o atendimento em si muda. Não dependem dos filtros de status. |
| **Eventos de grupo** | *“Disparam quando um grupo muda: entrada, saída, administrador, nome, descrição e regras. Não dependem dos filtros de status.”* |
| **Filtros das mensagens** | Não disparam envio por conta própria: decidem de quais atendimentos as mensagens acima são enviadas. Se desligar os dois status, nenhuma mensagem é enviada. |
| **Formato do envio** | Muda o conteúdo do JSON enviado, sem alterar quando o envio acontece. |

### Na aba **Integrações por Canal** (10 opções)

| Bloco | Evento na tela | O que dispara / faz |
| --- | --- | --- |
| Eventos de mensagem | **Mensagem recebida** | *“Quando o cliente envia uma mensagem.”* |
| Eventos de mensagem | **Mensagem enviada** | *“Quando o atendente ou o bot envia uma mensagem.”* |
| Eventos de atendimento | **Novo ticket** | *“Quando um atendimento é aberto.”* — tanto quando o usuário cria o ticket quanto quando ele é aberto automaticamente por uma mensagem recebida |
| Eventos de atendimento | **Ticket transferido** | *“Quando o atendimento muda de fila ou de atendente.”* |
| Eventos de atendimento | **Ticket fechado** | *“Quando o atendimento é encerrado.”* |
| Eventos de grupo | **Alterações em grupos** | *“Quando alguém entra, sai ou vira administrador, e quando o nome, a descrição ou as regras do grupo mudam.”* Não depende dos filtros de status |
| Filtros das mensagens | **Mensagens de atendimentos em andamento** | *“Desligado, as mensagens de atendimentos com status Aberto não são enviadas.”* |
| Filtros das mensagens | **Mensagens de atendimentos pendentes** | *“Desligado, as mensagens de atendimentos com status Pendente não são enviadas.”* |
| Filtros das mensagens | **Incluir mensagens de grupos** | *“Desligado, nenhuma mensagem vinda de grupo é enviada.”* |
| Formato do envio | **Enviar mídia em base64** | *“Inclui o arquivo no campo mediaBase64 do JSON. Deixa o envio mais pesado.”* |

### Na aba **Integrações por Fila** (7 opções)

| Bloco | Evento na tela | O que dispara / faz |
| --- | --- | --- |
| Eventos de mensagem | **Mensagem recebida** | Uma mensagem **recebida** em um ticket que esteja na fila vinculada |
| Eventos de mensagem | **Mensagem enviada** | Uma mensagem **enviada** em um ticket que esteja na fila vinculada |
| Eventos de grupo | **Alterações em grupos** | *“Quando alguém entra, sai ou vira administrador, e quando o nome, a descrição ou as regras do grupo mudam.”* Não depende dos filtros de status |
| Filtros das mensagens | **Mensagens de atendimentos em andamento** | Filtro: envia webhook de **mensagem** apenas para tickets com status **Aberto** |
| Filtros das mensagens | **Mensagens de atendimentos pendentes** | Filtro: envia webhook de **mensagem** apenas para tickets com status **Pendente** |
| Filtros das mensagens | **Incluir mensagens de grupos** | Desligado, mensagens de **grupos** não geram envio |
| Formato do envio | **Enviar mídia em base64** | Inclui o conteúdo da mídia em `mediaBase64`, quando houver mídia |

> 👥 **“Alterações em grupos” não é a mesma coisa que “Incluir mensagens de grupos”:** “Alterações em grupos” é um **evento** e dispara envio quando o grupo muda; “Incluir mensagens de grupos” é um **filtro** e só decide se as mensagens de atendimentos de grupo saem. **Não há opções separadas para entrada e para saída de membros:** o mesmo interruptor “Alterações em grupos” cobre entrada, saída, promoção a administrador e mudanças de nome, descrição e regras.
>
> ⚠️ **Para confirmar no backend:** a tela não mostra o formato do JSON nem o nome interno do evento de alteração de grupos, e não informa se ele depende de “Incluir mensagens de grupos”, do tipo de canal ou de o ticket estar na fila vinculada. O termo “regras do grupo” também não é detalhado na tela.

### Valores iniciais ao abrir o formulário

* **Canal:** **Integração Ativada** começa desligada e todos os eventos começam desligados, **exceto** os dois filtros de status (**Mensagens de atendimentos em andamento** e **Mensagens de atendimentos pendentes**), que já vêm ligados.
* **Fila:** **Mensagem recebida** e os dois filtros de status já vêm ligados; os demais (inclusive **Alterações em grupos** e **Incluir mensagens de grupos**) vêm desligados.

### Avisos que a tela mostra

Nas abas Canal e Fila, o seletor de eventos mostra um aviso vermelho em duas situações:

* Nenhum evento de mensagem, de atendimento ou de grupo marcado: **“Nenhum evento marcado: nada será enviado para a URL. Marque ao menos um evento de mensagem, de atendimento ou de grupo.”**
* Eventos de mensagem marcados, mas nenhum status marcado em **Filtros das mensagens**: **“Nenhuma mensagem será enviada: os eventos de mensagem estão ligados, mas nenhum status está marcado em "Filtros das mensagens". Marque "Mensagens de atendimentos em andamento" e/ou "Mensagens de atendimentos pendentes".”**

Marcar **somente “Alterações em grupos”** é uma configuração válida: esse evento não passa pelos filtros de status e a tela não mostra o aviso de “sem status”.

> 🔀 **Diferença importante entre as abas:** a aba **Canal** possui os eventos de **ciclo de vida do ticket** (Novo ticket, Ticket transferido, Ticket fechado). A aba **Fila** **não** possui esses eventos — ela envia apenas eventos de **mensagem** (com os filtros de status) e **Alterações em grupos**, e somente para tickets que estejam na fila vinculada (a dependência da fila para o evento de grupo precisa ser confirmada no backend).

***

## 🎯 **Entendendo “Tickets em aberto” e “Tickets pendentes”**

Essa configuração é **muito importante** e costuma gerar dúvidas.

Ela define **de quais tickets você quer receber o webhook de mensagem**.

#### 📌 Regra simples:

* Se **“Mensagens de atendimentos em andamento” (Aberto) estiver ativado** → você receberá webhook das **mensagens** de tickets com status **Aberto**.
* Se **“Mensagens de atendimentos pendentes” estiver ativado** → você receberá webhook das **mensagens** de tickets com status **Pendente**.
* Se **os dois estiverem desativados** ❌ → você **não receberá nenhum webhook de mensagem**.

#### 🧠 Exemplo prático

Existe 1 ticket **Aberto** e 1 ticket **Pendente**:

| Cenário | Aberto       | Pendente     | Resultado                                                    |
| ------- | ------------ | ------------ | ------------------------------------------------------------ |
| 1       | ✅ Ativado    | ❌ Desativado | Webhook **apenas das mensagens** do ticket Aberto            |
| 2       | ❌ Desativado | ✅ Ativado    | Webhook **apenas das mensagens** do ticket Pendente          |
| 3       | ❌ Desativado | ❌ Desativado | **Nenhum webhook de mensagem**, mesmo com mensagens chegando |

> ⚠️ **Atenção:** se você ativar “Mensagem recebida” / “Mensagem enviada”, mas deixar **Aberto e Pendente desativados**, **nenhuma mensagem será enviada** para o seu webhook.

> 💡 Esses dois interruptores influenciam **apenas os eventos de mensagem**. Os eventos de **Novo ticket, Ticket transferido e Ticket fechado** (aba Canal) e **Alterações em grupos** (abas Canal e Fila) são enviados independentemente deles.

***

## 🧪 **Testando o webhook**

O botão **Testar integração** funciona de forma diferente conforme a aba:

* **Canal e Fila:** fica liberado quando a **URL** já está preenchida — pode ser usado antes de salvar. O teste usa a URL e o token digitados no formulário.
* **Agenda, Kanban, Kanban Pro e Comentários do Instagram:** só fica liberado **depois de salvar**, porque usa a URL e o token já gravados (o token salvo não volta para o navegador). Com o webhook ainda não salvo, a dica é **“Salve o webhook antes de enviar o teste.”**

Ao clicar, o Whazing envia uma requisição de **teste real** pelo servidor, com o mesmo cabeçalho de autenticação usado nos envios reais. A janela **Teste de Integração** mostra **Status HTTP** e **Duração**:

* ✅ **Requisição enviada com sucesso** → a URL respondeu com status **2xx**;
* ❌ **Falha ao enviar requisição** → a URL não respondeu ou respondeu com erro (status **4xx/5xx**, tempo excedido, URL inacessível etc.);
* no teste de Canal/Fila, o tempo limite é de **15 segundos** (valor definido no serviço do frontend). Para os demais escopos, o frontend não mostra o tempo limite — confirme no backend.

A tela avisa que o **corpo enviado é um exemplo no mesmo formato do evento real, com o campo extra `"test": true`**:

> *“O corpo enviado é um exemplo no mesmo formato do evento real, com o campo extra "test": true. Use esse campo no seu fluxo para descartar o teste, senão ele será tratado como um evento de verdade.”*

> ⚠️ **Para confirmar no backend:** o frontend não mostra o JSON completo do teste. A versão anterior desta página trazia um corpo fixo com `"event": "test"` e `"origin": "webhook-config"`; esse formato precisa ser confirmado antes de ser usado como referência. Nos testes de Agenda, Kanban, Kanban Pro e Instagram, os comentários do código do frontend citam eventos de exemplo (`appointment.test`, `kanban.test`, `kanbanpro.test`, `instagram.comment.test`), mas o corpo exato também não aparece na tela.

> 💡 O teste **não** depende dos eventos marcados: ele serve apenas para confirmar que a URL está acessível e aceita a requisição. Para confirmar que os **eventos** estão funcionando, gere um evento real (ex.: envie uma mensagem ou faça uma alteração em um grupo) e verifique se o destino recebeu.

***

## 🔑 **Como o token é enviado (autenticação)**

O campo **Bearer Token / API Key** é opcional. Quando preenchido, o Whazing envia o token no **cabeçalho da requisição**:

```
X-N8N-API-KEY: seu-token-aqui
```

> ⚠️ **Importante:** apesar do nome na tela (“Bearer Token”), o campo de autenticação informa: **“Token enviado no cabeçalho X-N8N-API-KEY das requisições (padrão do N8N, não é Authorization: Bearer).”** Se o seu destino validar o cabeçalho `Authorization`, a autenticação não será reconhecida — nesse caso, valide pela `X-N8N-API-KEY`.
>
> 🔎 **Para confirmar no backend:** essa descrição aparece no mesmo formulário para Canal, Fila, Agenda, Kanban, Kanban Pro e Instagram. A página [Instagram na API](../../api/endpoints/instagram.md) cita também `Authorization: Bearer` nos envios do Instagram; confirme no backend o cabeçalho real de cada escopo.

***

## 🔁 **Retentativas e comportamento de envio**

* O envio é feito via requisição `POST`, com `Content-Type: application/json`;
* O primeiro envio acontece com um pequeno **atraso de 3 segundos** após o evento;
* Se a URL falhar, o Whazing tenta **mais 2 vezes** (total de **3 tentativas**), com intervalo fixo de **3 minutos** entre elas;
* Após as tentativas, se ainda falhar, o envio fica registrado como **falha** (você pode acompanhar na fila **SendWebhook** do Bull Board e nos logs do servidor).

***

## 🛠️ **Problemas comuns e como verificar**

### 1. Nada chega no destino

Verifique, nesta ordem:

1. **Integração Ativada** (canal) está ligada? Ou a integração (fila) está **vinculada a uma fila** e o ticket está **nessa fila**?
2. A **URL** está correta e acessível (use o botão **Testar integração**)?
3. Os **eventos** estão marcados? Lembre-se: sem eventos de mensagem, de atendimento ou de grupo marcados, nada é enviado.
4. **“Mensagens de atendimentos em andamento” / “Mensagens de atendimentos pendentes”** estão ativados? Se ambos estiverem desligados, **nenhuma mensagem** gera webhook (os eventos de atendimento e **Alterações em grupos** não dependem deles).
5. É uma **mensagem de grupo**? Então **“Incluir mensagens de grupos”** precisa estar ativada.
6. É uma **alteração em grupo** (alguém entrou, saiu ou virou administrador; nome, descrição ou regras mudaram)? Então **“Alterações em grupos”** precisa estar ativada no bloco **Eventos de grupo**.
7. O envio pode estar em **retentativa** (atraso de 3s + até 2 novas tentativas com 3 min de intervalo).

### 2. Teste falha

* Confira se a URL usa `https://` e está acessível de fora (firewall/SSL);
* Se o destino exige autenticação, confira o **token**;
* Se o destino responde com erro (ex.: 401/403/404/500), o teste mostra o **status HTTP** — corrija no destino;
* No teste de **Canal e Fila**, o tempo limite é de **15 segundos** (valor definido no serviço do frontend): URLs muito lentas podem falhar no teste, mas funcionar em produção. Nos demais escopos, o frontend não mostra o tempo limite — confirme no backend.

### 3. Como confirmar que está funcionando de verdade

* **Testar integração** → confirma que a URL aceita requisições;
* **Gere um evento real** (envie/receba uma mensagem no canal/fila) e veja se o destino recebeu;
* **N8N**: abra o fluxo → aba **Executions** e veja se o nó _Webhook_ recebeu a requisição;
* **Servidor**: na fila **SendWebhook** do **Bull Board** você vê os envios, tentativas e falhas. Em caso de erro, os logs do backend registram `WebHook -> Webhook: error`.

***

## 🔄 **Diferença entre WebHook e API**

| Tipo        | Função principal                             | Exemplo de uso                                               |
| ----------- | -------------------------------------------- | ------------------------------------------------------------ |
| **WebHook** | Receber informações do Whazing em tempo real | Ser notificado sobre novas mensagens ou alterações           |
| **API**     | Enviar ou alterar informações no Whazing     | Enviar mensagens, atualizar contatos, mudar status de ticket |

**Resumo:**

* 🔔 **WebHook** → O Whazing envia informações para você.
* 🧭 **API** → Você envia informações para o Whazing.

> 📢 **Importante:** para usar WebHooks e APIs corretamente, é essencial configurar os **endpoints** do seu sistema para receber os dados enviados pelo Whazing.

***

## 📚 **Modelos para Estudo**

* [Baixe e importe o exemplo de fluxo compatível com o Whazing](https://github.com/cleitonme/Whazing-SaaS/blob/main/docs/integra%C3%A7%C3%B5es/Webhook%20e%20N8N/Modelo_Whazing_n8n.json)
* [Baixe e importe o modelo com exemplos de endpoints adicionais](https://github.com/cleitonme/Whazing-SaaS/blob/main/docs/integra%C3%A7%C3%B5es/Webhook%20e%20N8N/modelo_com_alguns_endpoints.json)

> 🙌 Agradecimento especial a **Elizeu Garcez** e **Ricardo Schonfelder Filho** por compartilharem os modelos.

***

## 🧠 **Node Whazing para N8N**

Recomenda-se sempre consultar a **documentação oficial da API**, pois o pacote pode não conter todos os endpoints disponíveis.

📦 [https://www.npmjs.com/package/n8n-nodes-whazing-api](https://www.npmjs.com/package/n8n-nodes-whazing-api)

***

<figure><img src="../../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt="Exemplo de fluxo N8N integrado ao Whazing"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt="Configuração de WebHook no Whazing"><figcaption></figcaption></figure>
