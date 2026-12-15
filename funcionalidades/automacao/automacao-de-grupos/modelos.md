# Modelos de automação

Um **modelo** é um pacote de automações para grupos. Ele guarda as regras e pode ser aplicado em **quantos grupos você quiser**. Alterar o modelo muda o comportamento de todos os grupos que o usam.

Na aba **Modelos**, cada modelo aparece em um card com:

* o **nome** do modelo;
* em quantos grupos ele está aplicado e quantos estão **ligados** (ex.: “Em 4 grupo(s) · 3 ligado(s)”);
* um resumo do que está ativo: boas-vindas, aprovação de entrada, termos, moderação, comandos, estatísticas e resumo por IA;
* os botões **Editar**, **Aplicar em grupos** e o ícone de lixeira (**excluir**).

> 📄 Para aplicar o modelo e ligar/desligar grupos, veja [Aplicar modelo aos grupos](grupos.md).

***

## ➕ Criar um modelo

1. Na aba **Modelos**, clique em **Novo modelo**.
2. Preencha o **Nome do modelo** — é só para você identificar (ex.: “Boas-vindas padrão”). O limite padrão é de **60 caracteres**.
3. Ligue as seções que quiser e preencha os campos de cada uma. As seções estão detalhadas nos guias abaixo.
4. Clique em **Salvar**.

**O que acontece ao salvar:**
* o sistema mostra **“Modelo salvo”** e fecha a janela;
* o card aparece (ou é atualizado) na aba **Modelos**;
* se você mudou o nome de um modelo já aplicado, a nova lista de grupos e a tabela da aba **Grupos** também são atualizadas.

> 💡 O botão **Salvar** só fica disponível quando o modelo tem um nome e **pelo menos uma automação ativa e válida**. Se nada estiver ligado, a tela avisa: *“Ative pelo menos uma automação para salvar.”*

### Seções do modelo

No cadastro, cada automação fica em um cartão com um **botão de ligar/desligar**:

* **Boas-vindas a novos membros** → [veja abaixo](modelos.md#boas-vindas-a-novos-membros)
* **Aprovação automática de entrada** → [veja abaixo](modelos.md#aprovação-automática-de-entrada)
* **Termos de uso antes de entrar** → [Termos de entrada](termos-de-entrada.md)
* **Moderação de conteúdo** → [Moderação](moderacao.md)
* **Comandos no grupo** → [Comandos no grupo](comandos-no-grupo.md)
* **Estatísticas do grupo** → [Estatísticas](estatisticas.md)
* **Resumo por IA** → [Resumos por IA](resumos.md)

> 💡 Quando você desliga uma seção, os textos e listas já preenchidos **continuam salvos**. Se ligar de novo depois, não precisa digitar tudo outra vez.

***

## 👋 Boas-vindas a novos membros

Serve para enviar uma mensagem automática quando uma pessoa nova entra no grupo.

### Campos

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Ligar/desligar** | Decide se a mensagem de boas-vindas é enviada. | Desligado |
| **Mensagem** | Texto enviado a quem entra. Obrigatório para ativar. | Até **1.000 caracteres** |
| **Botão `{nome}`** | Ao clicar, insere a variável `{nome}` no texto — o sistema troca pelo nome de quem entrou. | — |
| **Marcar quem entrou (@)** | Ligado, a pessoa recebe notificação e o nome aparece destacado. Desligado, só escreve o nome. | Desligado |
| **Esperar antes de enviar (segundos)** | Tempo de espera antes de mandar a mensagem. **0** envia na hora. | **0** (máximo padrão: **300 segundos**) |

### Como usar no dia a dia

Exemplo de mensagem:

> Olá, {nome}! Bem-vindo(a) ao grupo da loja. Leia as regras fixadas no topo.

* Com **Marcar quem entrou** ligado, a pessoa é marcada com `@` na mensagem.
* Com **Esperar** maior que zero, o envio acontece alguns segundos depois da entrada.

**O que aparece no card do modelo:** “Boas-vindas a novos membros” quando está ativa; “Boas-vindas desativadas (mensagem salva)” quando há texto salvo mas a seção está desligada; “Sem mensagem de boas-vindas” quando não há texto. O card também mostra o texto, um selo **“Marca quem entrou”** e **“Espera Xs”** quando configurados.

> ⚠️ **Precisa confirmar:** a tela mostra o campo de espera e a marcação, mas o comportamento exato do envio (por exemplo, se o atraso é contado por pessoa e o que acontece se a pessoa sair antes do envio) depende do servidor.

***

## ✅ Aprovação automática de entrada

Serve para **aprovar sozinho** pedidos de entrada de pessoas cujo número começa com um **DDI** (código do país) da sua lista. Por exemplo: aprovar automaticamente números do Brasil (`55`) e de Portugal (`351`).

### Campos

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Ligar/desligar** | Decide se a aprovação automática funciona. | Desligado |
| **DDI para aprovar** | Lista de códigos de país aprovados automaticamente. Digite o número e clique em **Adicionar** (ou pressione Enter). Use de **1 a 3 dígitos, sem zero inicial**. | Máximo padrão: **20 DDIs** |
| **Quem não tem DDI da lista** | Escolha o que fazer com quem tem DDI fora da lista: **Aguarda aprovação manual** ou **Recusar o pedido**. | **Aguarda aprovação manual** |
| **Número isento da recusa (com DDI)** | Só aparece quando a opção anterior é **Recusar o pedido**. Esses números nunca são recusados e continuam aguardando aprovação manual. Informe de **8 a 15 dígitos com DDI, sem zero inicial**. | Máximo padrão: **20 números** |

### O que acontece em cada escolha

* **Aprovar DDI da lista:** o pedido de entrada é aprovado sem ninguém clicar.
* **Aguarda aprovação manual:** quem não está na lista continua esperando um administrador aprovar, como hoje.
* **Recusar o pedido:** quem não está na lista tem o pedido **descartado**. A própria tela avisa: *“Recusar descarta o pedido no WhatsApp: a pessoa precisa solicitar entrada de novo.”*
* **Número isento:** mesmo com **Recusar** escolhido, os números isentos continuam aguardando aprovação manual.
* **Número não identificado:** segundo o aviso da tela, quem não puder ser identificado pelo número **nunca é recusado** e continua aguardando aprovação manual.

> 💡 Para remover um DDI ou um número da lista, clique no **✕** dele.

**O que aparece no card do modelo:** “Aprovação automática de entrada”, a lista de DDIs e, quando a opção é recusar, o aviso **“Recusa quem não tem DDI da lista”**.

> ⚠️ **Precisa confirmar:** o frontend não mostra como o sistema trata cada tipo de pedido de entrada do WhatsApp (por link de convite, por adição de administrador etc.). Confirme no servidor antes de orientar um cliente sobre todos os casos.

***

## ✏️ Editar um modelo

1. No card do modelo, clique em **Editar**.
2. A janela abre com todos os valores já salvos.
3. Faça as mudanças e clique em **Salvar**.

A mudança vale para todos os grupos que usam o modelo. Se você desligar uma seção, os dados dela continuam guardados.

***

## 🗑️ Excluir um modelo

1. Clique no ícone de **lixeira** no card do modelo.
2. Confira a janela de confirmação. Se o modelo estiver aplicado em grupos, ela avisa: **“Isso vai desligar a automação em X grupo(s).”**
3. Confirme.

**O que acontece:** o modelo é apagado e os grupos que o usavam ficam **sem automação**. Essa ação não pode ser desfeita.

***

## 👣 Próximos passos

* [Aplicar modelo aos grupos](grupos.md)
* [Termos de entrada](termos-de-entrada.md)
* [Moderação](moderacao.md)
* [Comandos no grupo](comandos-no-grupo.md)
* [Estatísticas](estatisticas.md)
* [Resumos por IA](resumos.md)
* [Voltar para Automação de Grupos](README.md)
