# Criar e gerenciar conexões de IA

Esta página mostra **cada etapa** da janela **Nova conexão de IA**, as opções da tela e as ações disponíveis na lista de conexões.

**Onde acessar:**

**Automação e Integrações → Conexões de IA**

> 💡 A tela é exclusiva do perfil **Admin** e mostra a explicação de abertura:
>
> *"Aqui você libera um assistente de IA que você mesmo usa (Claude Code, Cursor, VS Code com Copilot, Claude para computador ou opencode) para consultar e operar os dados desta empresa a partir do seu computador: atendimentos, mensagens, agenda, catálogo, cobranças, kanban e configurações. Você escolhe, uma a uma, quais operações ele pode fazer, e pode revogar o acesso a qualquer momento."*
>
> *"Não é atendimento automático: nada aqui responde o cliente sozinho no WhatsApp. A conexão só age quando você pede algo ao seu assistente."*

***

## 🧭 Visão geral da tela

No topo ficam dois botões:

* **Nova conexão** — abre a janela de criação.
* **Guias de conexão** — abre o guia com o trecho pronto para configurar o assistente de IA. [Veja como conectar →](conectar-o-assistente-de-ia.md)

Quando ainda não existe nenhuma conexão, a tela mostra **Nenhuma conexão de IA ainda** e o botão **Criar primeira conexão**.

***

## 👣 Passo a passo: Nova conexão de IA

A janela tem **5 passos**: **Nome e canal**, **O que a IA pode fazer**, **Alcance da consulta**, **Nível de acesso** e **Revisão**.

Use **Próximo** para avançar e **Voltar** para retornar. Ao final, o botão é **Criar e gerar a chave**.

### 1️⃣ Passo 1 — Nome e canal

A ajuda do passo diz: *"Dê um apelido para reconhecer esta conexão depois e escolha por qual canal o assistente vai falar com os clientes."*

| Campo | Como preencher |
| --- | --- |
| **Apelido da conexão** | Nome curto para reconhecer a conexão. Exemplo da tela: **Assistente do time comercial**. Obrigatório. Aceita até 120 caracteres |
| **Canal** | Escolha o canal por onde o assistente pode consultar e enviar mensagem. A lista mostra o nome do canal e o tipo (ex.: whatsapp, waba, instagram) como apoio |

A dica do campo **Canal** diz: *"O assistente vai consultar e enviar mensagem por este canal."*

Regras importantes:

* Você só avança com o **apelido preenchido** e um **canal escolhido**.
* Se não houver canal conectado, aparece o aviso: *"Nenhum canal foi conectado ainda. Conecte um canal em Canais e volte aqui."*
* **O canal não pode ser trocado depois.** Na edição, o campo fica bloqueado com a frase: *"O canal não pode ser trocado depois. Para usar outro canal, crie uma conexão nova."*
* Uma conexão usa **um canal**. Se quiser trabalhar com outro canal, crie outra conexão.
* Nos bastidores, o sistema resolve a **configuração de API** do canal: reaproveita uma configuração ativa do mesmo canal ou cria uma. É por isso que a tela pede só o canal.
* Se o canal escolhido tiver sido apagado depois, o card mostra **Canal não encontrado**. Se a configuração de API da conexão for desativada ou removida, aparece uma faixa vermelha: *"A configuração de API desta conexão está desativada ou foi removida. Enquanto isso, nenhuma ferramenta funciona."*

> 💡 **Canal privado nunca entra no alcance de consulta.** Nem mesmo o canal da própria conexão, se ele for privado.

### 2️⃣ Passo 2 — O que a IA pode fazer

A ajuda diz: *"Ligue só o que o assistente precisa. Tudo começa desligado, e o que ficar desligado ele nem chega a ver."*

No topo aparece uma legenda com os tipos de ferramenta:

| Selo | Significado |
| --- | --- |
| 🟢 **Consulta** | A ferramenta só lê dados. Não altera nada |
| 🟠 **Alteração** | A ferramenta altera dados (criar, editar, enviar, mover...) |
| 🔴 **Alto impacto** | Operação sem desfazer ou que fala com cliente real. Exige autorização explícita para ligar |
| ⭐ **Recomendada** | Faz parte do conjunto mínimo sugerido para um assistente de consulta |

**Atalhos (no topo do passo):**

* **Começar pelo recomendado** — liga as consultas recomendadas (10 na versão atual), de atendimento, agenda e catálogo.
* **Ligar todas as consultas** — liga todas as ferramentas de consulta (41 na versão atual). O assistente só lê dados.
* **Todas as alterações comuns** — liga as alterações que podem ser corrigidas depois (30 na versão atual). As de alto impacto ficam de fora. Também muda o nível de acesso para **Leitura e alterações autorizadas**.
* **Ligar tudo** — liga todas as ferramentas (92 na versão atual), inclusive as de alto impacto (21). Abre uma confirmação com caixa de aceite: *"Entendi o que estou liberando e autorizo."* O texto do diálogo avisa o que entra junto: enviar mensagem ao cliente, apagar mensagem, cancelar cobrança e dar baixa em pagamento. Sem marcar o aceite, nada é ligado.
* **Desligar tudo** — deixa a lista de ferramentas vazia.

**Por área:** cada área aparece recolhida e mostra quantas ferramentas estão ligadas nela. Dentro da área há:

* **Ligar só as consultas desta área** (quando a área tem consultas).
* **Ligar as alterações comuns** (quando a área tem alterações comuns). A dica explica: *"Liga em lote só as alterações comuns. As de alto impacto continuam uma a uma, porque cada uma pede autorização lida e marcada."*
* A lista de ferramentas com o **rótulo**, o **selo do tipo**, a **explicação** e, nas de alteração, a frase **o que esta operação pode afetar**. Cada ferramenta tem um botão de ligar/desligar.

**Ao ligar uma ferramenta de alto impacto:** abre um diálogo **Liberar "nome da ferramenta"?** com a explicação e o que ela afeta. Para ligar, é preciso marcar *"Entendi o que esta operação faz e autorizo o assistente a usá-la."* e clicar em **Autorizar**. Sem marcar, a ferramenta não é liberada. Ao autorizar, o nível de acesso passa para **Leitura e alterações autorizadas**.

**Aviso de nível de acesso:** se você ligar ferramentas de alteração com o nível ainda em **Somente leitura**, aparece um aviso: *"Você ligou ferramentas de alteração, mas o nível de acesso está em somente leitura. Nesse modo elas continuam bloqueadas."* Use **Liberar alterações** para mudar o nível para **Leitura e alterações autorizadas**.

📖 A lista completa de áreas e ferramentas está em [Ferramentas e permissões](ferramentas-e-permissoes.md).

### 3️⃣ Passo 3 — Alcance da consulta

Ajuda do passo: *"Aqui você decide quais atendimentos o assistente pode consultar. Isto vale só para consulta: nada aqui permite alterar dados. Enviar mensagem e transferir atendimento continuam acontecendo apenas pelo canal escolhido no primeiro passo."*

> 💡 Este passo só tem efeito prático nas ferramentas de consulta de atendimento. Se nenhuma delas estiver ligada, aparece o aviso: *"Nenhuma ferramenta de consulta de atendimento está ligada no passo anterior. Você pode definir o alcance agora, mas ele só passa a valer quando ligar, por exemplo, 'Listar atendimentos da empresa'."*

#### Quais canais o assistente pode consultar

Canal é por onde o cliente fala com você: cada número de WhatsApp, cada conta de Instagram ou Facebook.

| Opção | O que significa |
| --- | --- |
| **Só o canal desta conexão (mais seguro)** *(padrão)* | O assistente só consulta atendimentos do canal escolhido no Passo 1 |
| **Canais que eu escolher** | Abre o campo **Canais incluídos** para escolher um ou mais canais |
| **Todos os canais da empresa (N)** | Inclui todos os canais disponíveis para consulta |

* A ajuda diz: *"Canal é por onde o cliente fala com você: cada número de WhatsApp, cada conta de Instagram ou Facebook. Atendimento de canal que ficar de fora nunca aparece para o assistente. Canais privados nunca entram, mesmo escolhendo 'todos'."*
* No campo **Canais incluídos**, a dica é: *"Escolha um ou mais. Canal que não estiver aqui fica fora da consulta."*
* Se não houver canal disponível, aparece: *"Nenhum canal está disponível para consulta nesta empresa. Conecte um canal antes de definir o alcance."*
* Canal privado fica de fora sempre, inclusive quando você escolhe **Todos os canais da empresa**.

#### Quais filas o assistente pode consultar

Fila é o setor que atende o cliente, como Vendas ou Suporte.

| Opção | O que significa |
| --- | --- |
| **Todas as filas da empresa (N) e atendimentos sem fila** *(padrão)* | Inclui todas as filas ativas da empresa e também os atendimentos que ainda não foram encaminhados |
| **Filas que eu escolher** | Abre o campo **Filas incluídas** |

* A ajuda diz: *"Fila é o setor que atende o cliente, como Vendas ou Suporte. Atendimento de fila que ficar de fora nunca aparece para o assistente."*
* No campo **Filas incluídas**, a dica é: *"Escolha uma ou mais. Inclua 'Sem fila definida' para ver quem ainda não foi encaminhado."*
* A opção **Sem fila definida** aparece na lista mesmo quando nem toda fila está escolhida.

#### Quais atendimentos entram (situação)

Marque uma ou mais situações. **É obrigatório marcar pelo menos uma** para avançar.

| Situação | O que representa |
| --- | --- |
| **Aguardando** | Quem está na fila esperando atendimento |
| **Em atendimento** | Quem já está com um atendente |
| **Encerrados** | O histórico de atendimentos encerrados |

* Por padrão, **Aguardando** e **Em atendimento** vêm marcados. **Encerrados** vem desmarcado.
* A ajuda avisa: *"Encerrados é o histórico: pode ser muita coisa."*
* Sem nenhuma situação marcada, aparece: *"Marque pelo menos uma situação, senão o assistente não encontra nada."*

**Incluir atendimentos arquivados**

* Vem **desligado** por padrão.
* Ajuda: *"Arquivados são atendimentos que a equipe tirou da lista principal. Normalmente não interessam para a consulta do dia a dia."*
* Arquivados só entram se você ligar esta opção. A IA não consegue incluir arquivados por conta própria.

#### De quais atendentes

* Por padrão, **De toda a equipe**: o assistente vê os atendimentos de toda a equipe, dentro dos canais e filas acima.
* Você pode escolher **Só de atendentes que eu escolher** e selecionar as pessoas no campo **Atendentes incluídos**.

#### Resumo do alcance

No fim do passo, o quadro **O que o assistente vai conseguir consultar** escreve em português o resultado das escolhas, por exemplo:

> *"O assistente poderá consultar atendimentos de 1 canal(is) e 3 fila(s), nas situações Aguardando, Em atendimento. Atendimentos arquivados ficam de fora."*

Se alguma escolha deixar o alcance vazio (nenhum canal, nenhuma fila ou nenhuma situação), o quadro avisa que o assistente não vai encontrar atendimento nenhum. Se nenhuma ferramenta de consulta de atendimento estiver ligada, o quadro também avisa que nada disso vale ainda.

> 💡 O **Testar conexão** mostra o alcance real, já descontando canais apagados e filas desativadas. [Veja o diagnóstico →](testar-conexao-e-diagnostico.md)

### 4️⃣ Passo 4 — Nível de acesso

A ajuda diz: *"Escolha até onde o assistente pode ir. O modo mais restritivo é o padrão."*

| Opção | O que significa |
| --- | --- |
| **Somente leitura** *(padrão)* | O assistente consulta os dados liberados, mas não cria, altera, apaga nem envia nada |
| **Leitura e alterações autorizadas** | O assistente também pode usar as ferramentas de alteração que você ligar, uma a uma |

**Pedir confirmação antes de cada alteração de alto impacto**

* Vem **ligado** por padrão.
* Ajuda: *"Com isto ligado, o assistente mostra um resumo do que pretende fazer e espera você aprovar antes de executar."*
* Se você desligar e existir ferramenta de alto impacto ligada, aparece um aviso vermelho: *"Sem a confirmação, o assistente executa as operações de alto impacto direto, sem mostrar nada antes."*

> 💡 Na prática: com a confirmação ligada, na primeira chamada o assistente recebe um resumo (operação, o que vai acontecer, o que isso afeta, dados informados). Ele deve mostrar esse resumo para você e só depois chamar a ferramenta de novo com a confirmação.

### 5️⃣ Passo 5 — Revisão

A ajuda diz: *"Confira antes de salvar. Você pode mudar tudo isso depois, a qualquer momento."*

A revisão mostra:

* **Apelido da conexão**
* **Canal**
* **Nível de acesso** (Somente leitura ou Leitura e alterações autorizadas)
* **Ferramentas** ligadas (quantas de consulta, de alteração e de alto impacto)
* **Alcance da consulta** em uma frase

Se nenhuma ferramenta estiver ligada, aparece o aviso: *"Nenhuma ferramenta foi ligada. O assistente vai conseguir conectar, mas não vai encontrar nada para fazer."*

Clique em **Criar e gerar a chave**.

***

## 🔑 A chave de conexão

Depois de criar a conexão, abre a janela **Sua chave de conexão**:

> ⚠️ *"Guarde esta chave agora. Por segurança ela não fica gravada e não pode ser mostrada de novo. Se perder, é só gerar outra."*

* A chave aparece em um campo com botão **Copiar chave**.
* A chave começa com `wzmcp_`.
* A frase abaixo orienta: *"Agora abra o guia de conexão e siga os passos do assistente de IA que você usa."*
* Botões: **Abrir o guia** (já leva a chave para o trecho de configuração) e **Já guardei**.

Depois de fechar, a chave **não é mostrada de novo**. Na lista você vê apenas o **início da chave** (prefixo) para reconhecer qual é qual.

> 💡 No sistema, só fica gravado um código derivado da chave (hash). O valor completo nunca é guardado nem exibido pela API. [Detalhes de segurança →](seguranca-e-limites.md)

***

## 🗂️ Lista de conexões: o que cada card mostra

Cada conexão aparece em um card com:

* **Nome da conexão**
* **Selo do nível de acesso**: **Somente leitura** ou **Leitura e alterações**
* **Canal** (ou **Canal não encontrado**)
* **Quantas ferramentas estão ligadas** (ex.: *3 ligada(s)*)
* **Alcance da consulta** (aparece quando há ferramenta ligada que usa o alcance): **Todos os canais**, **N canal(is)** ou **Só o canal desta conexão**
* **Prefixo da chave** (ex.: `wzmcp_AbCdEf…`)
* **Último uso** ou **Nunca usada**
* **Criada por** (nome de quem criou, com data e hora ao passar o mouse)
* Faixa vermelha se a configuração de API estiver desativada ou removida

### Ações do card

| Ação | O que faz |
| --- | --- |
| **Permitir acesso do assistente** (interruptor) | Liga ou desliga o acesso. Ao desligar, a chave para de funcionar na hora e a configuração fica guardada. Mensagens: *"Conexão ligada."* e *"Conexão desligada. A chave parou de funcionar agora."* |
| **Editar permissões** (ícone de lápis) | Abre a janela de edição com os mesmos passos. O canal não pode ser trocado |
| **Testar conexão** (ícone de estetoscópio) | Abre o **Diagnóstico da conexão**. [Veja o que aparece →](testar-conexao-e-diagnostico.md) |
| **Gerar chave nova** (ícone de setas) | Pede confirmação: *"A chave atual de 'nome' vai parar de funcionar na hora. Você vai precisar atualizar a configuração do assistente de IA com a chave nova. Deseja continuar?"* A chave nova aparece uma única vez |
| **Ver guia de conexão** (ícone de livro) | Abre o **Guias de conexão**. [Como usar →](conectar-o-assistente-de-ia.md) |
| **Remover conexão** (ícone de lixeira) | Pede confirmação: *"A conexão 'nome' e a chave dela serão apagadas. O assistente perde o acesso na hora e isso não pode ser desfeito. Deseja continuar?"* |

> 💡 Ao editar uma conexão já salva, o botão final é **Salvar**. Você pode mudar ferramentas, alcance, nível de acesso e confirmação a qualquer momento. A mudança passa a valer na chamada seguinte do assistente.

***

## ❓ Dúvidas rápidas

**Posso ter mais de uma conexão?**
Sim. A lista mostra todas as conexões criadas.

**Por que o canal fica bloqueado na edição?**
Porque trocar o canal de uma chave já entregue mudaria, sem aviso, por onde a IA fala com os clientes. Para usar outro canal, crie uma conexão nova.

**Liguei uma ferramenta de alteração, mas o assistente diz que está em somente leitura. Por quê?**
O nível de acesso está em **Somente leitura**, que bloqueia alterações mesmo com a ferramenta ligada. Edite a conexão, mude para **Leitura e alterações autorizadas** e salve.

**Desliguei o acesso. Preciso apagar a conexão?**
Não. O interruptor **Permitir acesso do assistente** desliga o acesso na hora e guarda a configuração. Depois você pode ligar de novo.

**Se eu remover a conexão, dá para recuperar?**
Não. A conexão e a chave são apagadas e não há como desfazer.
