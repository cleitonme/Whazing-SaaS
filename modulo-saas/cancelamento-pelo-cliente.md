---
description: >-
  Como o cliente pede o cancelamento do próprio acesso pela área Financeiro e
  como o dono do SaaS configura, acompanha e reativa esse cancelamento.
icon: file-circle-xmark
---

# ❌ Cancelamento pelo Cliente

> 💡 **Em palavras simples:** o administrador da empresa cliente pode pedir o cancelamento do próprio serviço pela área **Financeiro**, sem falar com o suporte. O pedido **não apaga nada na hora**: bloqueia o acesso da empresa, desconecta os usuários e fica registrado para o dono do SaaS decidir o que fazer depois.

> 👤 **Quem usa o quê:** o **dono do SaaS** liga ou desliga o recurso e escolhe o que acontece com as cobranças; o **administrador da empresa cliente** faz o pedido.

***

## 🧭 Visão geral

O fluxo tem dois lados:

| Quem | Onde | O que faz |
| --- | --- | --- |
| Dono do SaaS | **Painel SaaS → Empresas → Cancelamento** | Liga o pedido, escolhe o destino das cobranças em aberto e personaliza os textos e avisos |
| Administrador da empresa | Menu **Financeiro** → cartão **Cancelar o serviço** | Confere os avisos, desconecta os canais ativos e confirma o cancelamento |

> ℹ️ **O recurso já vem ligado.** Sem nenhuma configuração, o cliente administrador já consegue pedir o cancelamento, e as cobranças em aberto são mantidas.

***

## ⚙️ Para o dono do SaaS: configurar

**Onde fica:** **Painel SaaS → Empresas → Cancelamento**

A tela tem o título **Cancelamento pelo cliente** e mostra, no topo, se o pedido está ativado ou desativado.

### Permitir pedido de cancelamento

Chave **Permitir pedido de cancelamento**.

* **Ligado:** na área **Financeiro** do cliente aparece a opção de cancelar o serviço, só para quem tem perfil de **administrador** da empresa.
* **Desligado:** a opção some para todos e o pedido é recusado, mesmo que alguém tente pela API.

### Cobranças em aberto

Escolha o que acontece com as faturas não pagas quando o cliente cancela:

| Opção | O que acontece |
| --- | --- |
| **Manter as cobranças em aberto (o débito continua existindo)** | As faturas continuam como estão (padrão) |
| **Cancelar as cobranças em aberto** | As faturas em aberto passam para o status **Cancelada** |

> ⚠️ Em qualquer uma das opções, **fatura já paga nunca é alterada** e **nenhuma fatura é apagada**. Cancelar apenas muda o status; o que foi aplicado fica registrado na solicitação.

### Textos para o cliente

Dois textos livres, exibidos junto com a lista de avisos (deixe em branco para mostrar só a lista):

| Campo | Onde aparece |
| --- | --- |
| **Texto de abertura** | Antes dos avisos. Use, por exemplo, para orientar o cliente a falar com o suporte antes de cancelar |
| **Aviso extra** | Depois do aviso sobre cobranças. Use para alguma regra do seu contrato |

Nos textos desta tela é possível usar **negrito** (`**negrito**`) e **links** (`[texto do link](https://exemplo.com)`). Cada texto aceita até 2.000 caracteres.

### Avisos mostrados ao cliente

A lista que o cliente lê antes de confirmar. Para cada aviso você escolhe:

* o **ícone**;
* a **cor** do ícone (Vermelho, Amarelo, Cor do tema, Verde ou Cinza);
* o **texto** do aviso.

Os **cinco avisos obrigatórios** não podem ser removidos — aparecem com a etiqueta **Obrigatório** e um cadeado:

1. Irreversibilidade (só o administrador do sistema reativa a empresa);
2. Dados (ficam guardados, mas sem acesso, até a exclusão definitiva);
3. Empresa bloqueada e inativada (não é removida na hora);
4. Usuários (todos são desconectados e não conseguem entrar de novo);
5. Conexões e cobrança (uma conexão ativa pode continuar gerando cobrança).

Você pode reescrever o texto, trocar o ícone e a cor dos obrigatórios, mas não removê-los. Se apagar o texto de um obrigatório, o cliente volta a ver o texto padrão do sistema, traduzido. Também é possível **Adicionar aviso** (até 12 avisos no total); um aviso novo sem texto não aparece para o cliente. O botão **Restaurar textos padrão** devolve os cinco avisos obrigatórios ao texto original.

### Como o cliente verá

A prévia mostra exatamente a primeira etapa do pedido do cliente: o texto de abertura, os avisos com ícone e cor, o quadro de **Cobranças em aberto** e o aviso extra.

### Salvar

Clique em **Salvar configuração**. O botão só fica ativo quando há alterações; aparece também **Descartar alterações** e a etiqueta **Alterações não salvas** enquanto você não grava. Ao salvar, o sistema confirma com **"Configuração de cancelamento salva."**

***

## 👤 Para o administrador da empresa: pedir o cancelamento

**Onde fica:** menu **Financeiro**, no fim da página, no cartão **Cancelar o serviço** (**"Encerrar o uso do sistema e bloquear o acesso desta empresa."**)

> ℹ️ O cartão só aparece para usuários com perfil **administrador** da empresa, e só quando o dono do SaaS mantém o recurso ligado. Se a empresa já estiver cancelada, o cartão mostra o registro **"Serviço cancelado"** com a data, quem pediu e o que foi feito com as cobranças.

Clique em **Solicitar cancelamento**. O pedido abre em três etapas:

### 1. O que vai acontecer

A tela mostra o texto de abertura (se houver), a lista de avisos, um quadro de **Cobranças em aberto** com a quantidade e o valor total das faturas em aberto (ou o aviso de que não há nenhuma) e o aviso extra, se houver. Leia e clique em **Entendi, continuar**. Para sair sem fazer nada, use **Cancelar**.

### 2. Conexões ativas

O sistema confere as conexões da empresa. Para concluir o cancelamento, é preciso **desconectar todos os canais antes**:

* **Nenhuma conexão ativa:** aparece a mensagem verde *"Nenhuma conexão ativa. Você pode continuar."* e o botão **Continuar** fica liberado.
* **Conexão ativa:** cada conexão aparece com nome, número (quando houver) e a etiqueta **Conectado** (vermelha) ou **Não foi possível confirmar** (amarela). Enquanto houver qualquer uma das duas, o botão **Continuar** fica bloqueado.

Como desconectar, conforme o tipo de canal:

| Canal | O que fazer |
| --- | --- |
| WhatsApp não oficial | Desconecte pela tela de **Canais** ou use **Forçar desconexão** no próprio cartão. Depois clique em **Verificar novamente** |
| WhatsApp Oficial (API Oficial) | Siga as instruções de desconexão na Meta exibidas no cartão (com o link para as configurações da Meta) e clique em **Verificar novamente** |
| Outros canais | Desconecte ou remova o canal pela tela de **Canais** e clique em **Verificar novamente** |

> ⚠️ O sistema sempre consulta o servidor antes de liberar: mesmo depois de usar **Forçar desconexão**, o botão só libera quando a verificação confirma que o canal está inativo. Se a situação de uma conexão não puder ser confirmada, o cancelamento continua bloqueado por segurança — tente de novo em alguns minutos.

### 3. Confirmação final

* Leia o aviso vermelho: ao confirmar, o acesso é bloqueado na hora e todos os usuários são desconectados.
* Digite o **nome da empresa** exatamente como aparece na tela.
* Marque **"Li e entendi tudo o que está acima."**
* Clique em **Cancelar o serviço**.

O botão só fica ativo quando o nome confere e a caixa está marcada. Para voltar, use **Voltar**.

### Depois de confirmar

Aparece **"Cancelamento registrado"**: o acesso da empresa foi bloqueado e a solicitação ficou registrada. O sistema mostra a contagem para **sair em 10 segundos** (a empresa já está bloqueada e o acesso não será restabelecido) e também o botão **Sair agora**. Se as sessões abertas não forem encerradas na hora, uma mensagem avisa que podem levar alguns minutos para cair e que o administrador do sistema já foi informado.

Se algo der errado, a própria tela explica o motivo: conexão ativa (volta para a etapa 2), solicitação já em andamento, empresa já cancelada, nome incorreto ou recurso desativado.

***

## 🛠️ Para o dono do SaaS: acompanhar o cancelamento

### Na lista de empresas

Em **Painel SaaS → Empresas → Empresas**:

* ligue o filtro **Canceladas pelo cliente** para ver só as empresas que pediram o cancelamento. Elas continuam no sistema, **com todos os dados**, até você executar a exclusão definitiva;
* na coluna de status, a empresa cancelada aparece com o ícone ✖ vermelho. Clique nele para abrir **Solicitação de cancelamento**.

### Na janela "Solicitação de cancelamento"

A janela mostra:

* **Solicitado em** — data e hora do pedido;
* **Solicitado por** — nome e e-mail do usuário que pediu;
* **Cobranças em aberto** — se foram **Mantidas como estavam** ou **Canceladas** (com a quantidade);
* **Sessões** — quantos usuários foram desconectados;
* **Conexões conferidas** — os canais encontrados no momento do cancelamento.

O aviso laranja **"Aguardando a sua decisão"** reforça que o acesso já está bloqueado, as sessões foram encerradas e **nenhum dado foi apagado**: para excluir de vez, use o botão **Deletar Empresa**.

Se a etapa de encerrar as sessões tiver falhado, aparece o aviso vermelho **"Uma etapa não foi concluída"** com o motivo e o botão **Reprocessar sessões**, que tenta encerrar as sessões de novo sem refazer o resto.

### Reativar a empresa

Para devolver o acesso a uma empresa cancelada pelo cliente, use **Ativar Empresa** na **Central de ações** (menu de ações da empresa). O sistema pede confirmação e avisa o que muda:

* os usuários voltam a conseguir entrar (e todos terão de fazer login de novo);
* o sistema volta a gerar faturas para a empresa;
* as faturas canceladas no processo **não são restauradas**;
* a solicitação passa a constar como revertida, e o histórico é mantido.

> ℹ️ Reativar uma empresa cancelada pelo cliente não é o mesmo que reativar uma empresa que você apenas desativou: por isso os avisos de cobrança e acesso aparecem antes de confirmar.

### Excluir de vez

O cancelamento pelo cliente **não apaga dados**. A exclusão definitiva continua sendo o botão **Deletar Empresa**, na **Central de ações** da empresa — uma ação irreversível, que remove a empresa e todos os seus dados.

***

## ❓ Perguntas frequentes

#### O pedido do cliente apaga os dados da empresa?

Não. Ele bloqueia o acesso, encerra as sessões e registra quem pediu. Os dados continuam guardados até o dono do SaaS usar **Deletar Empresa**.

#### Quem da empresa pode pedir o cancelamento?

Somente um usuário com perfil **administrador** da empresa.

#### O cliente consegue cancelar com um canal ativo?

Não. O sistema exige que todos os canais estejam desconectados — e confirma isso no servidor antes de liberar.

#### As faturas em aberto são canceladas automaticamente?

Só se o dono do SaaS escolher **Cancelar as cobranças em aberto** na configuração. O padrão é **manter**. Faturas já pagas nunca são alteradas.

#### Desliguei o recurso. O que o cliente vê?

A opção de cancelar some da área **Financeiro**. Se alguém tentar usar por fora do sistema, o pedido é recusado.

#### O cliente pode pedir o cancelamento de novo depois que eu reativar?

Sim. Ao reativar, a solicitação anterior passa a constar como revertida, e o cliente pode fazer um novo pedido.

***

## 📚 Veja também

* [Módulo SaaS](README.md)
* [Criação de Planos - Financeiro](criacao-de-planos-financeiro/README.md)
* [💳 Área Financeiro do Cliente (Faturas e Mensalidades)](area-financeiro-do-cliente.md) — a página onde fica o cartão **Cancelar o serviço**
* [⚙️ Configurar Menu da Empresa](configurar-menu-da-empresa.md) — item **Financeiro** do menu do cliente
