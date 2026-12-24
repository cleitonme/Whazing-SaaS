# Onboarding Inicial

O Onboarding Inicial é um assistente que aparece logo no primeiro acesso da empresa ao sistema. Ele ajuda o administrador a montar a base de atendimento em poucos minutos: filas, etiquetas, colunas do Kanban, mensagens rápidas, mensagens de despedida e motivos de encerramento — tudo a partir de um modelo pronto do segmento escolhido.

No final, o assistente indica o próximo passo: conectar o primeiro canal (WhatsApp, Instagram, Facebook e outros).

Tudo o que o assistente cria pode ser editado ou excluído depois, nas telas normais de **Filas**, **Etiquetas**, **Kanban**, **Mensagens Rápidas**, **Despedidas** e **Motivos de Encerramento**.

{% hint style="info" %}
As imagens deste artigo foram capturadas em versões diferentes do sistema. O conteúdo das telas (campos, botões e ordem das etapas) é o descrito no texto; pequenas diferenças de cor, largura ou quantidade de etapas na barra de progresso são normais.
{% endhint %}

***

## Para quem o assistente aparece

O assistente é exclusivo do **perfil Administrador**. Atendentes, supervisores e outros perfis não veem a janela.

Ele é verificado sempre que o administrador abre o **Dashboard**. A janela aparece quando:

* A empresa **não tem nenhum canal ativo** conectado; **ou**
* A empresa **não tem nenhuma fila** cadastrada.

Se a empresa já tem filas e canais ativos, nada é exibido.

### Se já existem filas, mas nenhum canal

Nesse caso o assistente abre **direto na última etapa (Canal)**, sem pedir segmento, filas ou etiquetas. Assim ele não desfaz nada do que já foi configurado.

### Se o assistente estiver desativado no Painel SaaS

O administrador da plataforma pode desligar a janela de onboarding para toda a instalação (chave **Onboarding de novos tenants** — veja [Configuração global do Onboarding](#configuracao-global-do-onboarding)). Com ela desligada, a janela não aparece para nenhuma empresa.

Além disso, a opção de configurar com o **assistente de IA** tem configuração própria, na tela **IA da plataforma**. Veja a seção **Onboarding com IA (assistente de configuração)** abaixo.

### Se não existir nenhum modelo cadastrado

Sem modelos de segmento ativos no Painel SaaS, o assistente não tem o que oferecer e simplesmente não abre. Essa condição continua valendo mesmo com o assistente de IA ligado: a janela carrega a lista de modelos ao abrir e fecha quando a lista está vazia.

{% hint style="warning" %}
Fechar a janela sem concluir não marca a configuração como feita. Enquanto a empresa continuar sem canal ativo ou sem fila, o assistente volta a aparecer no próximo acesso ao Dashboard.
{% endhint %}

***

## 🤖 Onboarding com IA (assistente de configuração)

> 🆕 **Novidade:** na primeira configuração, a empresa pode escolher responder algumas perguntas sobre o negócio e receber uma **sugestão pronta** de setores, etiquetas, etapas do funil e mensagens — tudo para revisar antes de criar.

Essa opção aparece **apenas no wizard completo**, ou seja, quando a empresa ainda não tem filas ou não tem canal ativo e o onboarding não abre direto na etapa de canal. Quando a empresa já tem filas e só falta o canal, o fluxo continua indo direto para **Conecte seu primeiro canal**, sem a escolha de modo e sem a IA.

A IA **não cria nada sozinha**. Ela só monta uma sugestão. A criação acontece somente depois que a pessoa revisa, desmarca o que não quer e confirma.

### Como o administrador do SaaS libera

A opção fica em:

**Painel SaaS → Inteligência Artificial → IA da plataforma → Recursos de inteligência artificial da plataforma → Assistente de configuração no onboarding**

Ela tem três valores:

| Opção | O que a empresa vê | Texto de ajuda da tela |
| --- | --- | --- |
| **Desligado** | Só a configuração manual (padrão) | *"A empresa configura tudo passo a passo, como sempre."* |
| **Os dois modos** | Na primeira tela, escolhe entre configurar sozinha ou com o assistente | *"A empresa escolhe entre configurar sozinha ou com o assistente. Começa marcada a opção de configurar sozinha."* |
| **Somente o assistente** | Entra direto no assistente, sem tela de escolha | *"O onboarding abre direto no assistente, sem tela de escolha. Se a inteligência artificial não responder, a empresa cai no modo passo a passo para não ficar sem saída."* |

Detalhes da configuração:

* O assistente do onboarding usa a **mesma conta de IA** do cartão **Conexão com a inteligência artificial**, na mesma tela, junto com o provedor, a chave e o modelo. Cada uso é pago pelo dono do SaaS.
* A escolha só vale depois de clicar em **Salvar configuração**, no fim da tela **IA da plataforma**.
* A descrição do campo diz: *"Permite que a empresa escolha, na primeira configuração, responder algumas perguntas e receber uma sugestão de setores, etiquetas e mensagens. Usa o mesmo provedor configurado acima. A sugestão sempre passa pela confirmação da empresa antes de criar qualquer coisa."*
* Na janela **Configuração de Onboarding** do Painel SaaS, o estado do assistente aparece apenas como informação (somente leitura), com o botão **Abrir configurações de IA**, que leva direto à tela onde o interruptor fica. Veja [Configuração global do Onboarding](#configuracao-global-do-onboarding).

### Escolha do modo (com "Os dois modos")

A janela **Configuração inicial** abre na etapa **Como você quer configurar**, com o texto *"Escolha como prefere deixar sua conta pronta para atender."* e dois cartões:

* **Configurar eu mesmo** — *"Você escolhe um modelo pronto do seu ramo e marca item por item. É o jeito de sempre."* Este cartão já vem selecionado.
* **Deixar o assistente ajudar** — *"Responda algumas perguntas sobre a empresa e receba uma sugestão pronta para revisar."*

Clique no cartão desejado e depois em **Começar**. Abaixo dos cartões, o texto lembra: *"Você pode trocar de jeito a qualquer momento. Nada é alterado sem a sua confirmação."*

No assistente, o link **Trocar de jeito** (seta para voltar) retorna a essa escolha. Ele não aparece na opção **Somente o assistente**.

Se o assistente de IA não estiver disponível para a empresa, o cartão dele fica desativado e aparece o aviso **O assistente não está disponível agora** — *"O responsável pelo sistema ainda não liberou esse recurso. Siga com a configuração manual: ela faz tudo o que você precisa."*

### Perguntas feitas à empresa

O assistente mostra **Pergunta 1 de 4** e faz as perguntas uma por vez:

| # | Pergunta | Tipo de resposta | Obrigatória? |
| --- | --- | --- | --- |
| 1 | **Qual é o ramo da sua empresa?** | Texto curto (até 120 caracteres). Campo **Ramo de atividade**. Exemplo: *clínica odontológica, loja de roupas, escritório de advocacia* | Sim |
| 2 | **Quantas pessoas vão atender?** | Escolha única: **Só eu**, **De 2 a 5 pessoas** ou **Mais de 5 pessoas** | Sim |
| 3 | **Quer contar mais alguma coisa? (opcional)** | Texto livre (até 600 caracteres). Campo **Como seu atendimento funciona** | Não |
| 4 | **O que você quer configurar agora?** | Marcação múltipla das 6 categorias abaixo. Marque só o que faz sentido; dá para voltar depois e configurar o resto | Sim (pelo menos uma) |

Opções da pergunta 4:

* **Setores de atendimento** — para quem a conversa vai: vendas, suporte, financeiro;
* **Etiquetas** — marcas para organizar e encontrar conversas depois;
* **Etapas do funil** — as colunas do quadro que mostram em que pé está cada cliente;
* **Mensagens prontas** — textos que o atendente envia com um clique;
* **Mensagens de despedida** — o que é enviado quando o atendimento termina;
* **Motivos de encerramento** — por que a conversa foi finalizada, para ver nos relatórios.

Use **Continuar** para avançar entre as perguntas e **Ver sugestão** na última. Enquanto o sistema prepara a resposta, aparece *"Preparando a sugestão. Isso leva alguns segundos."*.

### Revisão da sugestão

Antes de revisar, a tela mostra o aviso **Nada foi alterado ainda**: *"Esta é apenas uma sugestão. Desmarque o que não quiser e só depois confirme."*

A revisão mostra uma lista recolhível para cada categoria com itens (com contador **selecionados/total**). Todos os itens sugeridos começam **marcados**. Você pode:

* desmarcar itens que não quiser;
* usar **Marcar todos** e **Desmarcar todos** em cada categoria;
* abrir **Ver e corrigir suas respostas** e clicar em uma pergunta para voltar direto a ela;
* clicar em **Gerar outra sugestão** para pedir uma nova proposta com as mesmas respostas;
* clicar em **Voltar às perguntas**.

Quando terminar, clique em **Criar os N itens marcados** (o botão fica desativado se nenhum item estiver marcado). O sistema pergunta:

> **Confirmar criação** — *"Vamos criar N itens na sua conta agora. Itens com o mesmo nome que já existem não são duplicados. Deseja continuar?"*

Escolha **Sim, criar agora** para criar ou **Revisar antes** para voltar.

### O que a IA pode sugerir

A sugestão é separada nas mesmas **6 categorias**:

* Setores de atendimento (filas);
* Etiquetas;
* Etapas do funil (colunas do Kanban);
* Mensagens prontas (mensagens rápidas);
* Mensagens de despedida;
* Motivos de encerramento.

A IA **não** cria o canal nem outras configurações fora dessas categorias.

### Resultado e conclusão

Depois de confirmar, a tela **Criando o que você confirmou** cria apenas os itens marcados e mostra o que o servidor confirmou ter criado:

* **Pronto!** — *"Veja abaixo o que foi criado de verdade na sua conta."*, com a contagem por categoria;
* se você confirmou mais itens do que os criados: *"Você confirmou X itens e Y foram criados. Os demais já existiam e não foram duplicados."*;
* **Nada foi criado** — *"Os itens escolhidos já existiam na sua conta, então nada precisou ser criado."*;
* se um erro acontecer no meio: **Criado só em parte** — *"Parte dos itens foi criada antes do erro. Veja abaixo o que já existe na sua conta e tente o restante de novo."*.

Ao clicar em **Concluir**, o onboarding segue para a etapa **Conecte seu primeiro canal**, com o resumo do que foi criado. Conectar o canal continua sendo uma ação manual: use **Ir para Canais**.

### Mensagens de erro do assistente

| Mensagem | Quando aparece |
| --- | --- |
| **O assistente com inteligência artificial está desligado. Use a configuração manual ou fale com o responsável pelo sistema.** | O recurso foi desligado no Painel SaaS |
| **A inteligência artificial ainda não foi configurada pelo responsável pelo sistema. Use a configuração manual por enquanto.** | Falta configurar o provedor/chave de IA no Painel SaaS |
| **A sugestão veio em um formato que não conseguimos ler. Tente de novo ou use a configuração manual.** | A IA respondeu em formato inválido |
| **Não foi possível falar com o assistente agora. Tente de novo em alguns instantes ou use a configuração manual.** | Falha momentânea |

Na opção **Somente o assistente**, se o recurso estiver desligado ou a IA não estiver configurada, o onboarding cai no modo passo a passo e mostra o aviso **"O assistente não está disponível agora. Você pode configurar passo a passo, como de costume."**. Nos demais erros, a mensagem aparece na própria tela do assistente, com opção de tentar de novo.

***

## O que o assistente cria (modo manual)

A tabela abaixo descreve o fluxo **Configurar eu mesmo**, com modelo pronto do segmento.

| Etapa | O que é criado | Pode pular? |
| :--- | :--- | :--- |
| **Segmento** | Define o modelo que será usado como base | Não (é preciso escolher um modelo ou "Personalizar depois") |
| **Filas** | Filas de atendimento, com o nome do modelo | Sim (botão **Pular esta etapa**) |
| **Etiquetas** | Etiquetas para categorizar atendimentos | Sim |
| **Kanban** | Colunas do quadro Kanban (funil de atendimento) | Sim |
| **Mensagens Rápidas** | Respostas prontas para o atendente | Sim |
| **Despedidas** | Mensagens de encerramento de atendimento | Sim |
| **Motivos de Encerramento** | Motivos usados para classificar o fechamento | Sim |
| **Canal** | Nada é criado nesta etapa: ela apenas encaminha para a conexão do canal | Não |

Todas as etapas de modelo já vêm com todos os itens **marcados**. Desmarque o que não quiser criar.

***

## Visão geral das etapas (modo manual)

<figure><img src="../.gitbook/assets/onboarding.png" alt=""><figcaption></figcaption></figure>

No topo da janela aparece a barra de progresso com as oito etapas: **Segmento**, **Filas**, **Etiquetas**, **Kanban**, **Mens. Rápidas**, **Despedidas**, **Motivos** e **Canal**. As etapas já concluídas ficam com um "check".

Etapas que o modelo escolhido não possui são **puladas automaticamente** — por exemplo, se o segmento não tem mensagens de despedida, a etapa "Despedidas" não é exibida.

***

## Etapa 1 — Escolher o segmento

<figure><img src="../.gitbook/assets/onboarding.png" alt=""><figcaption></figcaption></figure>

A janela abre com a mensagem: "Escolha um modelo pronto para o seu tipo de negócio. Você poderá personalizar depois."

Cada cartão mostra:

* **Ícone** do segmento;
* **Nome** do segmento (ex.: Atendimento Geral, Clínica Médica, Odontologia, Restaurante / Delivery, Imobiliária, Advocacia, E-commerce);
* **Descrição** curta, escrita pelo administrador da plataforma.

Para escolher, clique no cartão. O cartão selecionado fica destacado e recebe um ícone de confirmação.

O último cartão é **Personalizar depois** ("Pule e configure filas e etiquetas manualmente quando quiser"). Ele não importa nada: leva direto para as etapas seguintes, sem sugestões.

Clique em **Avançar**. O botão fica desabilitado até que um cartão seja escolhido.

{% hint style="info" %}
O segmento escolhido aqui serve **apenas para montar a configuração inicial**. Ele não altera o ramo de atividade da empresa nem aparece em outras telas.
{% endhint %}

***

## Etapa 2 — Selecionar as filas

<figure><img src="../.gitbook/assets/selecaofilasonboard.png" alt=""><figcaption></figcaption></figure>

O sistema lista as filas sugeridas para o segmento, todas marcadas. Exemplo para uma assistência técnica: Recepção, Orçamentos, Oficina, Peças, Financeiro.

Você pode:

* **Desligar** a chave de uma fila para não criá-la;
* Usar **Selecionar todos** ou **Desmarcar todos**;
* Clicar na linha inteira para marcar/desmarcar.

Botões desta etapa:

* **Voltar** — retorna ao segmento;
* **Pular esta etapa** — segue sem criar nenhuma fila;
* **Avançar** — cria as filas marcadas. Fica desabilitado se nenhuma fila estiver marcada (nesse caso, use **Pular esta etapa**).

As filas são criadas apenas quando o assistente chega ao resumo final, junto com as etiquetas. Se você fechar a janela antes disso, nada é criado.

***

## Etapa 3 — Selecionar as etiquetas

<figure><img src="../.gitbook/assets/selecaoetiquetas.png" alt=""><figcaption></figcaption></figure>

O texto da tela explica: "As etiquetas ajudam a categorizar atendimentos. Esta etapa é opcional."

O funcionamento é igual ao das filas: todas vêm marcadas, você desmarca o que não quiser e pode usar **Selecionar todos** / **Desmarcar todos**.

Botões: **Voltar**, **Pular esta etapa** e **Avançar**.

{% hint style="info" %}
As etiquetas marcadas são criadas junto com as filas, no fim do assistente. A tela de resumo mostra quantas filas e quantas etiquetas foram criadas.
{% endhint %}

***

## Etapa 4 — Colunas do Kanban

Nesta etapa são sugeridas as colunas do quadro Kanban, que representam as etapas do funil de atendimento. Você pode desmarcar as que não quiser.

Botões: **Voltar**, **Pular esta etapa** e:

* **Avançar** — quando nenhuma coluna está marcada;
* **Importar e avançar** — quando há colunas marcadas; cria as colunas e segue.

As colunas são criadas na hora, ao clicar em **Importar e avançar**. O texto de apoio lembra que você poderá renomear, remover ou adicionar colunas depois, na tela do Kanban.

***

## Etapa 5 — Mensagens Rápidas

Lista as mensagens rápidas do modelo (textos prontos que o atendente pode inserir na conversa com um clique). Todas vêm marcadas; desmarque o que não quiser.

Botões: **Voltar**, **Pular esta etapa** e **Avançar** / **Importar e avançar**.

***

## Etapa 6 — Mensagens de Despedida

Lista as mensagens de despedida exibidas ao encerrar um atendimento. Mesmo funcionamento: desmarque, pule ou importe e avance.

***

## Etapa 7 — Motivos de Encerramento

Lista os motivos usados para classificar o fechamento do atendimento (importantes para os relatórios).

Esta é a **última etapa de modelo**. Ao clicar em **Avançar** (ou **Importar e avançar**), o sistema:

1. Cria os motivos marcados;
2. Cria as filas e etiquetas marcadas nas etapas 2 e 3;
3. Vai para a etapa do canal, mostrando o resumo do que foi criado.

***

## Etapa 8 — Conectar o primeiro canal

<figure><img src="../.gitbook/assets/canaisonboard.png" alt=""><figcaption></figcaption></figure>

A última etapa mostra:

* Um **aviso verde** com o resumo do que foi importado — por exemplo, "5 fila(s) criada(s) · 6 etiqueta(s) criada(s)";
* O título **Conecte seu primeiro canal** e a explicação "Conecte um canal para começar a receber atendimentos via WhatsApp, Instagram, Facebook e mais.";
* Três cartões ilustrativos: **WhatsApp**, **Instagram** e **Facebook** (são apenas ilustrações, não são botões de conexão);
* O botão **Ir para Canais**, que fecha o assistente e abre a tela de Canais;
* O botão **Concluir**, que apenas fecha o assistente.

Para conectar de fato, use **Ir para Canais** e siga o passo a passo do tipo de canal desejado (veja os artigos de [Canais Disponíveis](../canais-disponiveis/canais-disponiveis.md)).

{% hint style="info" %}
Quando o assistente abre direto nesta etapa (empresa que já tem filas e ainda não tem canal), o resumo verde não aparece, porque nada foi importado nessa execução.
{% endhint %}

***

## Depois de concluir

Ao abrir a tela de **Canais** sem nenhum canal cadastrado, o sistema mostra um aviso de que ainda não há canais, com o botão **Adicionar Canal**. É por ele que se inicia a conexão do WhatsApp, Instagram, Facebook, e-mail ou outro canal habilitado no plano.

Enquanto a empresa não tiver um canal conectado e ativo, o assistente continuará aparecendo no Dashboard — a não ser que ele esteja desativado no Painel SaaS.

***

## Importar modelos depois

Os mesmos modelos podem ser usados a qualquer momento, sem passar pelo assistente. Em cada tela existe um botão de importação com ícone de download:

| Tela | Botão | O que importa |
| :--- | :--- | :--- |
| Filas | **Importar filas do modelo** | Filas |
| Etiquetas | **Importar etiquetas do modelo** | Etiquetas |
| Kanban | — | Não há botão de importação nesta tela; as colunas são criadas pelo assistente |
| Mensagens Rápidas | **Importar Mensagens rápidas do modelo** | Mensagens rápidas |
| Despedidas | **Importar mensagem de despedida do modelo** | Mensagens de despedida |
| Motivos de Encerramento | **Importar Motivos do modelo** | Motivos de encerramento |

Como funciona a janela de importação avulsa:

1. Escolha o modelo no campo **Escolher modelo de segmento** (a lista mostra os modelos cadastrados no Painel SaaS);
2. A lista de itens aparece com todas as opções marcadas;
3. Desmarque o que não quiser;
4. Clique em **Importar**.

Se o modelo escolhido não tiver itens para aquela categoria, aparece o aviso "Este segmento não possui dados para importar nesta categoria". Se nenhum modelo for escolhido, a tela pede para selecionar um modelo acima.

Esses botões aparecem para os perfis **Administrador** e **Supervisor**.

### Importar filas

<figure><img src="../.gitbook/assets/importarfilasmodelo.png" alt=""><figcaption></figcaption></figure>

Na tela de **Filas**, o botão **Importar filas do modelo** abre a janela já na etapa de filas, com o seletor de modelo no topo. As etiquetas não são importadas por aqui — para isso, use o botão da tela de Etiquetas.

***

## Painel SaaS — modelos do Onboarding

Os modelos usados pelo assistente são cadastrados pelo administrador da plataforma, no Painel SaaS.

### Onde gerenciar

<figure><img src="../.gitbook/assets/onboardisaas.png" alt=""><figcaption></figcaption></figure>

Caminho: **Painel SaaS → Empresas → Onboarding**.

A tela mostra a lista de modelos com as colunas:

* **#** — número do registro;
* **Ícone (mdi-\*)** — ícone do segmento;
* **Nome do Segmento**;
* **Descrição**;
* **Filas** — etiquetas visuais com os nomes das filas do modelo;
* **Etiquetas** — etiquetas visuais com os nomes das etiquetas do modelo;
* **Ativo** — ícone verde (ativo) ou vermelho (inativo);
* **Ações** — lápis para editar e lixeira para excluir.

No topo ficam os botões:

* **Configuração de Onboarding** — abre a configuração global (veja abaixo);
* **Novo Modelo** — abre o formulário de criação.

Ao excluir, o sistema pede confirmação com o nome do modelo e avisa que a ação não pode ser desfeita.

### Configuração global do Onboarding

O botão **Configuração de Onboarding** abre uma janela com a chave **Onboarding de novos tenants**:

* **Ativado** — "novos tenants verão o wizard de onboarding";
* **Desativado** — "novos tenants pulam o onboarding".

A mudança é salva no momento em que você liga ou desliga a chave, e uma mensagem confirma a atualização. Se o salvamento falhar, a chave volta ao estado anterior e aparece um aviso de erro.

Além dessa chave, a janela mostra o cartão **Assistente de configuração com IA**, **somente para leitura**:

* o cartão informa o estado atual do assistente e o que as empresas veem:
  * **Desligado** — *"As empresas veem apenas a configuração manual."*;
  * **Os dois modos** — *"As empresas podem escolher responder perguntas e receber uma sugestão pronta."*;
  * **Somente o assistente** — *"O onboarding abre direto no assistente. As empresas não veem a configuração passo a passo."*;
* o interruptor do assistente **não fica aqui**. O texto lembra: *"O interruptor fica em Configurações, na aba de IA, junto do provedor."*;
* o botão **Abrir configurações de IA** fecha a janela e leva direto para **Painel SaaS → Inteligência Artificial → IA da plataforma**, onde ficam o provedor, a chave e o campo **Assistente de configuração no onboarding**.

> ℹ️ O botão **Abrir configurações de IA** tem a dica: *"Leva direto para a tela onde ficam o provedor, a chave e este interruptor."*

### Criando ou editando um modelo

<figure><img src="../.gitbook/assets/formulariocriacaoomodelo.png" alt=""><figcaption>A imagem deste formulário está pendente de atualização.</figcaption></figure>

O formulário é o mesmo para criar (**Novo Modelo**) e editar (lápis na lista). Ele é dividido em blocos:

**Informações do modelo**

| Campo | Para que serve |
| :--- | :--- |
| **Ícone (mdi-\*)** | Nome do ícone exibido no cartão do segmento. O botão de lupa abre o catálogo de ícones (pictogrammers.com) em outra aba. Exemplos da dica do campo: `mdi-tooth-outline`, `mdi-food-fork-drink` |
| **Nome do Segmento** | Nome que o cliente vê no cartão. **Obrigatório** — sem ele, o sistema não salva e avisa "O nome do segmento é obrigatório" |
| **Descrição** | Texto curto exibido abaixo do nome |
| **Ativo** | Chave que indica se o modelo está ativo |
| **Prompt do Smart Reception** | Texto sugerido de prompt para a Recepção Inteligente desse segmento. A dica do campo informa: "só aparece como modelo se preenchido" |

**Listas do modelo**

Cada lista tem o botão de adicionar e a lixeira para remover cada item:

* **Filas** — nome de cada fila sugerida;
* **Etiquetas** — nome de cada etiqueta;
* **Kanban** — nome de cada coluna;
* **Mensagens Rápidas** — texto de cada mensagem;
* **Mensagens de Despedida** — texto de cada mensagem;
* **Motivos de Encerramento** — nome de cada motivo.

Itens deixados em branco são descartados ao salvar.

No rodapé, **Cancelar** fecha sem salvar e **Salvar** grava o modelo. Mensagens de confirmação aparecem no topo da tela.

{% hint style="info" %}
O **Prompt do Smart Reception** cadastrado aqui também é oferecido como sugestão dentro do assistente de configuração da Recepção Inteligente do canal/fila — mas apenas para modelos em que esse campo está preenchido.
{% endhint %}

***

## Evitando retrabalho

* Antes de criar uma fila ou etiqueta manualmente, confira se ela já não veio de uma importação de modelo.
* Prefira importar o modelo uma vez e ajustar depois, em vez de recriar tudo à mão.
* Mantenha os modelos com nomes curtos e listas enxutas: tudo o que estiver no modelo será oferecido ao cliente.
* Revise os modelos quando o segmento mudar (novos serviços, novas etapas de funil).

{% hint style="warning" %}
Não confirmamos no frontend como o sistema trata **nomes repetidos** ao importar duas vezes. O resumo do assistente informa apenas quantos registros foram criados. Se for reimportar um modelo, confira antes as telas de Filas e Etiquetas.
{% endhint %}

***

## Pontos que precisam de confirmação

Os itens abaixo não puderam ser confirmados apenas pela leitura do frontend e precisam de validação com a equipe técnica:

1. **Criação de filas e etiquetas quando etapas do meio são puladas automaticamente.** No código, filas e etiquetas são enviadas ao servidor na saída da etapa de Motivos de Encerramento. Se o modelo não tiver Kanban, mensagens rápidas, despedidas nem motivos, o assistente salta da etapa de Etiquetas direto para Canal — é preciso confirmar se as filas e etiquetas marcadas são criadas nesse caminho.
2. **Bloqueio de nomes duplicados.** A mensagem de confirmação do assistente com IA informa que itens com o mesmo nome que já existem não são duplicados. Não foi reverificado no frontend se a mesma regra vale para todas as importações manuais.
3. **Modelos inativos.** A lista do Painel SaaS mostra modelos ativos e inativos, mas não é possível ver no frontend se os inativos são escondidos do assistente do cliente (provavelmente o filtro é feito no servidor).
4. **Abertura automática do cadastro de canal.** A documentação anterior dizia que o modal de criação de canal abre sozinho ao entrar em Canais sem conexão. Na versão atual encontramos apenas a tela vazia com o botão **Adicionar Canal**.
5. **Imagem do formulário de modelo.** O arquivo `formulariocriacaoomodelo.png` não foi encontrado na pasta de imagens; a referência foi mantida e precisa de uma captura nova.
6. **Aplicação automática de modelos ao criar a empresa.** A descrição do menu do Painel SaaS fala em presets "aplicados automaticamente ao criar uma nova empresa", mas esse comportamento não é visível no frontend aqui analisado.
7. **Assistente de IA sem modelos cadastrados.** No frontend, a lista de modelos é carregada ao abrir a janela e, se estiver vazia, o onboarding fecha mesmo com o assistente de IA ligado. Não foi confirmado no backend se o modo **Somente o assistente** deveria funcionar sem modelos.
8. **Erros não previstos em "Somente o assistente".** No frontend, a queda automática para o modo manual só acontece quando o recurso está desligado ou a IA não está configurada. Em outros erros (formato inválido ou falha momentânea), a mensagem aparece na tela do assistente e o modal completo não tem botão de fechar. Confirmar se existe outra saída prevista.
