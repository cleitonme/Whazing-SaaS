# 🔎 Assistente "Onde fica essa configuração?"

O assistente **"Onde fica essa configuração?"** ajuda quem está começando a encontrar a tela certa. A pessoa escreve com as próprias palavras o que quer fazer, e o assistente indica a tela mais provável e oferece um botão para ir até ela.

> 💡 **Em palavras simples:** você pergunta "onde eu configuro isso?" e o assistente aponta o caminho e leva você até a tela. Ele **não altera nenhuma configuração** — só indica e navega.

O assistente funciona com **busca por palavras** (padrão, sem custo de IA) e pode ter um **reforço de IA**, escolhido pelo dono do SaaS. Ele pode ser desligado, ficar só na busca ou usar IA. Veja **Como o dono do SaaS escolhe o modo** abaixo.

***

## 📍 Onde o assistente aparece

| Onde | Como abrir | O que aparece |
| --- | --- | --- |
| **Configurações** (grade de cards de configuração) | Botão **Não sei onde configurar** no topo, ao lado da busca | Janela **Onde fica essa configuração?** |
| **Dashboard** | Botão de fone de ouvido, com a dica **Ajuda e suporte** | Janela **Como podemos ajudar?** |
| **Atendimento** | Botão de fone de ouvido no topo, com a dica **Ajuda e suporte** | Janela **Como podemos ajudar?** |
| **Menu da conta** (menu lateral) | Item **Ajuda e suporte** | Janela **Como podemos ajudar?** |

Quando o assistente está ligado, o botão de ajuda abre primeiro esta janela. No rodapé dela continua disponível o botão de **suporte humano** (quando a empresa tem canal de suporte configurado). Se o assistente estiver **desligado**, o mesmo botão de ajuda abre o suporte direto, como antes.

> ℹ️ Na tela de configurações no celular, o botão **Não sei onde configurar** aparece só com o ícone de lâmpada; a dica com o nome aparece ao passar o mouse.

***

## 🧭 Como usar

### 1. Abra o assistente

No **Dashboard**, no **Atendimento** ou no menu da conta, clique no botão de ajuda (**Ajuda e suporte**). Nas telas de **Configurações**, clique em **Não sei onde configurar**.

No alto da janela está a pergunta **"Onde fica essa configuração?"** (nas telas de ajuda, o título é **"Como podemos ajudar?"**). O texto de apoio diz:

> *"Escreva com suas palavras o que você quer fazer. Vamos indicar a tela mais provável e levar você até ela."*

### 2. Escreva a dúvida com suas palavras

No campo de pergunta (por exemplo: *"quero configurar a inteligência artificial no atendimento"*):

1. Digite o que você quer fazer, com os termos que você usaria no dia a dia.
2. Clique no botão de enviar (ícone de seta) ou pressione **Enter**.
3. Enquanto o assistente procura, aparece **"Procurando a configuração..."**.

### 3. Ou use uma pergunta comum

Antes de responder, a janela mostra **Perguntas comuns** com atalhos prontos. Basta clicar em uma delas para fazer a mesma busca:

* **Quero configurar a inteligência artificial no atendimento**
* **Onde ficam as notificações?**
* **Como conecto um número de WhatsApp?**
* **Onde configuro os grupos?**
* **Quero criar mensagens prontas para os atendentes**

> 💡 A descrição do campo sugere exatamente o exemplo: *"Ex.: quero configurar a inteligência artificial no atendimento"*.

### 4. Leia a resposta e clique em "Ir para a tela"

Cada resultado mostra:

* **O caminho:** **Configurações › (área) › (tela)**;
* **A descrição** da tela do produto;
* **"Dentro dessa tela, procure por:"** — quando o recurso mora dentro de uma tela, com os nomes exatos para procurar lá;
* **"O que fazer lá:"** — passo a passo, quando a resposta trouxer orientações (no reforço de IA);
* **"Confira também, fora das configurações:"** — causas que não são configuração, quando o problema é um sintoma (por exemplo, um atendimento que não aparece por causa de fila, canal ou arquivado).

O botão **Ir para a tela** fecha o assistente e leva você direto para a tela indicada. Quando a resposta aponta uma configuração que fica dentro de uma tela, o sistema leva junto o termo de busca para a tela abrir já filtrada.

Conforme a certeza, o título da resposta pode ser:

* **Provavelmente é aqui** — o assistente encontrou uma tela com confiança alta;
* **Pode ser esta tela** — uma tela provável, com menos certeza;
* **Isso pode ser uma destas telas. O que você quer fazer?** — a pergunta cabe em mais de uma tela; cada opção aparece como um cartão para você escolher.

Abaixo do primeiro resultado podem aparecer até duas telas em **Outras telas parecidas**.

### 5. Se o assistente não encontrar

Quando nenhuma tela é indicada:

* aparece **"Não encontrei essa configuração"**;
* a dica sugere: *"Tente escrever de outro jeito, com a palavra que você usaria no dia a dia. Você também pode procurar pelas áreas abaixo."*;
* aparece **Procure por área**, com a lista de áreas de configuração. Clique em uma área para ir até ela.

Quando a pergunta é um problema (por exemplo, "o atendimento não aparece"), o assistente pode mostrar **"Veja o que você pode conferir"** com uma lista de passos, mesmo sem indicar uma tela.

***

## 🧠 Como a busca funciona

* **Só telas que você pode abrir:** o assistente usa o mesmo catálogo do menu e da grade de configurações, já filtrado pelo seu perfil, permissões e recursos do plano. Ele não indica uma tela que você não pode acessar.
* **Não inventa tela:** toda resposta é uma tela que já existe no catálogo, com o mesmo nome que aparece no menu.
* **Entende palavras do dia a dia:** a busca por palavras reconhece sinônimos e termos comuns. Exemplos que o código usa: "setor" leva a fila, "funcionário" leva a usuário, "número" ou "conectar WhatsApp" leva a canal, "mensagem pronta" leva a resposta rápida, "robô" leva a chatbot, "marcador" leva a etiqueta.
* **Também procura configurações dentro das telas:** o assistente conhece os nomes das configurações de cada tela e os sintomas conhecidos, e usa isso para indicar o que procurar dentro da tela.
* **Usa só o seu contexto de tela:** na tela de **Atendimento**, a janela mostra o bloco **"Nesta tela, agora:"** com o que está mudando a sua lista — por exemplo, aba **Arquivados**, filtro por fila, filtro por etiqueta, só conversas não lidas ou só os seus atendimentos. Essas informações vão junto da pergunta para a resposta falar da sua situação real. O **texto digitado na busca da lista não é enviado**; o assistente sabe apenas que existe uma busca ativa.
* **Não altera nada:** o assistente apenas mostra e navega. Nenhuma configuração é mudada por ele.

***

## 🤖 Usar a IA para melhorar a resposta

O dono do SaaS escolhe o modo do assistente. Quando o modo é **Ligado (com reforço de IA)**:

* **Toda pergunta** feita no assistente vira uma consulta ao provedor de IA configurado no Painel SaaS, e **cada consulta é paga pelo dono do SaaS**;
* a IA recebe a pergunta, a lista de telas que a pessoa pode abrir (com título, descrição, área e dicas do que procurar dentro delas) e, quando existe, o contexto da tela;
* a IA escolhe telas e pode escrever uma explicação e passos, mas **só pode escolher telas dessa lista**; se devolver outro id, ele é descartado pelo servidor;
* a busca por palavras continua montando a lista de candidatos e quando a chamada de IA falha, o assistente mostra o aviso **"Não foi possível fazer a busca avançada agora. Abaixo está o que encontramos pelas palavras da sua pergunta."** e exibe o resultado da busca local;
* se a IA olhar a lista inteira e não escolher nenhuma tela, a resposta é **"Não encontrei essa configuração"**;
* se a pessoa escrever o nome de um recurso que mora dentro de uma tela (por exemplo, **Recepção Inteligente**), a tela que o contém entra como opção extra, mesmo que a IA não a tenha escolhido.

> 💡 No modo **Ligado (só busca)**, não há chamada de IA nem custo: o assistente responde apenas pela busca por palavras.

***

## ⚙️ Como o dono do SaaS escolhe o modo

A configuração fica no Painel SaaS:

**Painel SaaS → Inteligência Artificial → IA da plataforma**

Na tela **IA da plataforma**, no cartão **Recursos de inteligência artificial da plataforma**, procure o campo **Assistente "onde fica essa configuração"**:

| Opção | O que acontece | Texto de ajuda da tela |
| --- | --- | --- |
| **Desligado** | As empresas não veem o assistente nas áreas de configuração | *"As empresas não veem o assistente nas áreas de configuração."* |
| **Ligado (só busca)** | Padrão. Procura a tela pelas palavras da pergunta, sem IA | *"Padrão. O assistente procura a tela pelas palavras da pergunta. Não consome a inteligência artificial e não tem custo."* |
| **Ligado (com reforço de IA)** | Toda pergunta é enviada à IA; a busca por palavras fica como reserva | *"A inteligência artificial decide o que mostrar: toda pergunta feita no assistente vira uma consulta ao provedor configurado aqui, e cada consulta é paga por você. A busca por palavras continua como reserva, caso a consulta falhe."* |

Regras importantes da tela:

* O próprio campo mostra, logo abaixo da descrição, a frase de ajuda da opção escolhida.
* A opção usa a **mesma conta de IA** do cartão **Conexão com a inteligência artificial**, logo abaixo (provedor, chave de API, modelo). O texto desse cartão avisa: *"A conta de IA que os recursos acima usam. Nenhum cliente informa chave: é esta que paga todas as chamadas."*
* A escolha **só passa a valer depois de clicar em Salvar configuração**, no fim da tela.
* Enquanto houver alterações não salvas, a tela mostra **Você tem alterações não salvas** e oferece **Descartar alterações**. Ao tentar sair sem salvar, o sistema pergunta **Sair sem salvar?** e só descarta com **Descartar e sair**.

> 💡 Para conferir se a conta de IA responde, use **Testar configuração** no cartão **Conexão com a inteligência artificial**. O teste usa a configuração já salva no servidor e faz uma chamada real ao provedor.

> ℹ️ A opção do assistente de onboarding com IA fica na mesma tela, no campo **Assistente de configuração no onboarding**. Veja [Onboarding Inicial](../onboarding-inicial.md).

***

## ❓ Perguntas frequentes

#### O assistente muda alguma configuração por mim?

Não. Ele só indica a tela e leva você até ela. Quem altera é você, na tela de destino.

#### Por que ele não mostrou uma tela que eu sei que existe?

O assistente só considera telas que o seu usuário pode abrir, conforme perfil, permissões e plano. Se a tela existe mas você não tem acesso, ela não aparece. Tente também escrever com outras palavras ou use **Procure por área**.

#### A busca por palavras tem custo?

Não. A opção **Ligado (só busca)** não consome IA e não tem custo.

#### O modo com IA consulta a IA em todas as perguntas ou só quando a busca falha?

Em **Ligado (com reforço de IA)**, toda pergunta feita no assistente é enviada ao provedor configurado, e cada consulta é paga pelo dono do SaaS. A busca por palavras vira a lista de telas candidatas e a resposta de reserva se a chamada falhar.

#### A IA recebe os dados da minha empresa ou das conversas?

A IA recebe a pergunta, a lista de telas que você pode abrir e, na tela de Atendimento, as frases do bloco **"Nesta tela, agora:"** com os filtros ativos. O texto digitado na busca da lista de atendimentos não é enviado.

#### Onde o assistente não aparece?

Em todas as telas quando o modo está em **Desligado**. Nas telas de Configurações, o botão **Não sei onde configurar** só aparece com o assistente ligado.

#### Se eu desligar o assistente, o botão de ajuda some?

Não. Com o assistente desligado, o botão de ajuda/suporte abre o suporte humano direto, como antes.

***

## Pontos que precisam de confirmação

Os itens abaixo não puderam ser confirmados apenas pela leitura do frontend:

1. **Limites de uso do provedor de IA:** não foi verificado no frontend se existe limite de perguntas por empresa/minuto ou tratamento de consumo no relatório de IA para este assistente.
2. **Outras telas com contexto:** no frontend, apenas a tela de **Atendimento** envia o bloco de contexto da tela ("Nesta tela, agora:"). Não foi verificado se o backend ou outras telas futuras também enviam contexto.
3. **Tempo de atualização do modo:** o modo do assistente é lido uma vez por sessão a partir das configurações públicas. Não foi confirmado se a troca feita no Painel SaaS aparece sem o cliente sair e entrar de novo.
