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

O administrador da plataforma pode desligar o assistente para toda a instalação (veja [Configuração global do Onboarding](#configuracao-global-do-onboarding)). Com ele desligado, a janela não aparece para nenhuma empresa.

### Se não existir nenhum modelo cadastrado

Sem modelos de segmento ativos no Painel SaaS, o assistente não tem o que oferecer e simplesmente não abre.

{% hint style="warning" %}
Fechar a janela sem concluir não marca a configuração como feita. Enquanto a empresa continuar sem canal ativo ou sem fila, o assistente volta a aparecer no próximo acesso ao Dashboard.
{% endhint %}

***

## O que o assistente cria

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

## Visão geral das etapas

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

Essa é a única chave da janela; não há outras opções de configuração nela.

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
2. **Bloqueio de nomes duplicados.** A documentação anterior afirmava que filas e etiquetas com o mesmo nome não são criadas de novo; essa regra não aparece no frontend e deve ser confirmada no backend.
3. **Modelos inativos.** A lista do Painel SaaS mostra modelos ativos e inativos, mas não é possível ver no frontend se os inativos são escondidos do assistente do cliente (provavelmente o filtro é feito no servidor).
4. **Abertura automática do cadastro de canal.** A documentação anterior dizia que o modal de criação de canal abre sozinho ao entrar em Canais sem conexão. Na versão atual encontramos apenas a tela vazia com o botão **Adicionar Canal**.
5. **Imagem do formulário de modelo.** O arquivo `formulariocriacaoomodelo.png` não foi encontrado na pasta de imagens; a referência foi mantida e precisa de uma captura nova.
6. **Aplicação automática de modelos ao criar a empresa.** A descrição do menu do Painel SaaS fala em presets "aplicados automaticamente ao criar uma nova empresa", mas esse comportamento não é visível no frontend aqui analisado.
