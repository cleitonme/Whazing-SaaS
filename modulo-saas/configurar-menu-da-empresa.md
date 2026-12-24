---
description: >-
  Como ligar e desligar itens do menu para uma empresa específica e como
  configurar os atalhos de menu (Botão Coringa) dela.
---

# ⚙️ Configurar Menu da Empresa

> **Em palavras simples:** aqui você escolhe **o que a empresa vê no menu** do sistema. Ligado = o item aparece; desligado = o item some. **Nada é apagado** — dá para ligar de novo quando quiser.

> 👤 **Quem usa esta tela:** o **administrador do SaaS** (dono da instalação). O cliente final não abre esta tela; ele apenas vê o resultado no menu dele.

***

## 📍 Onde fica

```text
Painel SaaS → Empresas → (escolha a empresa) → Configurar menu
```

Ao abrir, você vê:

* o título **"Configurar Menu - {nome da empresa}"**;
* as opções em **duas colunas de chaves** (liga/desliga);
* no fim, o bloco **Atalhos de menu** (os antigos Botões Coringa);
* os botões **Cancelar** e **Salvar**.

***

## 🎯 Para que serve

| Situação | O que fazer aqui |
| --- | --- |
| A empresa não contratou o Financeiro | Desligar **Financeiro** |
| A equipe só atende e não usa campanhas | Desligar **Campanha** e **Agendamentos** |
| Você quer um atalho para o painel de um parceiro | Adicionar um atalho no bloco **Atalhos de menu**, com nome, ícone e link |
| A empresa não usa Kanban | Desligar **Kanban** e/ou **Kanban Pro** |

> 💡 O objetivo é **deixar o menu com a cara daquela empresa** — sem itens que ela não usa.

***

## 🧩 O que cada opção mostra

Todas vêm **ligadas** por padrão. Desligar só esconde o item do menu **daquela empresa**.

| Opção | O que aparece no menu | Saiba mais |
| --- | --- | --- |
| **Kanban** | Quadro simples de organização dos atendimentos | [Kanban](../funcionalidades/kanban.md) |
| **Kanban Pro** | Quadros avançados, com etapas, rótulos e relatórios | [Kanban Pro](../funcionalidades/kanban-pro/README.md) |
| **Chat Interno** | Conversa entre os usuários da equipe dentro do sistema | — |
| **Mensagens Rápidas** | Mensagens prontas para responder com poucos cliques | — |
| **Tarefas** | Lista de tarefas da equipe | [Tarefas](../funcionalidades/gestao/tarefas.md) |
| **Despedida** | Mensagem automática enviada ao encerrar o atendimento | [Despedida](../docs/modulos/despedida.md) |
| **Agendamentos** | Área de mensagens agendadas | [Automação](../funcionalidades/automacao/README.md) |
| **Ajuda** | Menu de ajuda com tutoriais e contato do suporte | [Como criar a opção de Ajuda](criarajuda.md) |
| **Financeiro** | Faturas, adicionais, dados de cobrança da empresa e, para o administrador, a opção de solicitar o cancelamento (quando liberada pelo dono do SaaS) | [Área Financeiro do Cliente](area-financeiro-do-cliente.md), [Cancelamento pelo Cliente](cancelamento-pelo-cliente.md) |
| **Encerramento** | Motivos de encerramento do atendimento | [Motivos de Encerramento](../docs/modulos/motivos-de-encerramento-de-tickets.md) |
| **Campanha** | Disparo de mensagens em massa | [Campanhas](../funcionalidades/automacao/campanha/README.md) |
| **Follow-up** | Acompanhamento automático do cliente após o contato | [Follow-up](../docs/modulos/follow-up.md) |

> 🔎 Se o item continuar aparecendo para o cliente depois de desligar, veja [Problemas comuns](#-problemas-comuns).

***

## 🎛️ Atalhos de menu (Botão Coringa)

O bloco **Atalhos de menu** cria **atalhos extras** no menu daquela empresa — por exemplo, abrir o painel do seu parceiro, um sistema externo ou uma documentação. Os atalhos aparecem para **todos os usuários daquela empresa**.

Cada empresa pode ter até **20 atalhos**. Para adicionar, clique em **Adicionar atalho** e preencha:

| Campo | O que preencher | Exemplo |
| --- | --- | --- |
| **Nome no menu** | O texto que aparece no menu lateral (obrigatório, até 60 caracteres) | `Portal do Parceiro` |
| **Endereço da página** | O endereço que abre ao clicar. Precisa começar com `https://` (ou `http://` para uma página interna da sua rede) | `https://parceiro.com.br/painel` |
| **Ícone** | Um ícone **MDI** (sempre com o prefixo `mdi-`). Em branco, usa `mdi-open-in-new` | `mdi-open-in-new` |
| **Como abrir** | **Dentro do sistema** (iframe, padrão) ou **Em nova aba** | **Dentro do sistema** |
| **Mostrar no menu** | Ligado = aparece no menu; desligado = fica guardado, mas invisível | Ligado |
| **Enviar quem está usando o sistema para esta página** | Envia a identidade assinada do usuário para a página aberta | Desligado por padrão |

> 🎨 Não sabe qual ícone usar? A página [🎛️ Botão Coringa e atalhos de menu](botao-coringa.md) tem uma lista pronta por assunto (link externo, ferramentas, atendimento etc.).

> 🪪 **Identidade do usuário:** só funciona com **Como abrir = Dentro do sistema**. Em **Em nova aba**, a opção fica desativada. Mesmo ligada no atalho, ela só envia os dados se o recurso estiver ligado e com chave gerada no **Painel SaaS → Sistema → Atalhos de Menu → Identidade do usuário nos atalhos**. Entregue a chave a quem cuida da página; a página precisa conferir o token para reconhecer o usuário. Detalhes em [Identidade do usuário nos atalhos](botao-coringa.md).

> 🧱 **Atalhos antigos:** os antigos Botões Coringa 1 e 2 da empresa continuam funcionando. Quando a tela encontra um deles, mostra o aviso de formato antigo com o botão **Copiar para a lista acima**. Ao salvar, a chave antiga é desligada para o atalho não aparecer duas vezes; nome, ícone e link antigos não são apagados.

> ℹ️ Para mudar a ordem, use as setas; para editar, o lápis; para esconder sem apagar, a chave **Mostrar no menu**; para remover, a lixeira.

***

## 🪜 Passo a passo

1. No **Painel SaaS**, abra **Empresas** e clique na empresa desejada.
2. Clique em **Configurar menu**.
3. **Desligue** o que aquela empresa não usa (ou ligue o que faltou).
4. Se quiser um atalho, no bloco **Atalhos de menu** clique em **Adicionar atalho** e preencha os campos (veja a tabela acima). Clique em **Salvar** na janela do atalho.
5. Clique em **Salvar**.
6. **Confira como cliente:** entre com um usuário daquela empresa e veja se o menu está como você configurou.

> ✅ Deu certo quando aparece o aviso de que as configurações do menu foram salvas e o menu do cliente reflete a mudança.

***

## 💾 O que acontece ao salvar

* A mudança vale **somente para aquela empresa** — as outras continuam iguais;
* **Nada é apagado**: os dados de Kanban, campanhas, tarefas etc. continuam guardados, apenas escondidos do menu;
* Para voltar atrás, basta **ligar de novo** e salvar;
* O usuário pode precisar **sair e entrar** no sistema para o menu novo aparecer;
* Se você clicar em **Cancelar**, nada é gravado.

***

## 🆘 Problemas comuns

### Desliguei, mas o cliente continua vendo o item

O usuário provavelmente está com a sessão antiga aberta. Peça para **sair e entrar** novamente.

### O atalho não aparece

1. Confira se a chave **Mostrar no menu** do atalho está ligada;
2. Verifique se o endereço começa com `https://` ou `http://`;
3. Salve o atalho e salve a configuração da empresa;
4. Peça para o usuário sair e entrar novamente.

### O atalho com identidade não abre a página

Confira se o recurso **Identidade do usuário nos atalhos** está ligado e com chave gerada no Painel SaaS. Veja as mensagens de erro e o passo a passo em [Botão Coringa e atalhos de menu](botao-coringa.md).

### O ícone aparece em branco (quadradinho)

O nome do ícone está errado ou sem o prefixo. Use o formato `mdi-star` (veja a lista em [Botão Coringa](botao-coringa.md)).

### Desliguei demais e o cliente não acha mais nada

Volte em **Configurar menu**, ligue as opções necessárias e salve. Nenhum dado foi perdido.

### O item continua no menu de **todas** as empresas

Provavelmente é uma configuração **global** (Sistema → Atalhos de Menu) ou a permissão do plano/usuário. Esta tela muda **somente a empresa selecionada** — veja também [Botão Coringa](botao-coringa.md) e [Permissões de Usuários](../funcionalidades/gestao/usuarios/algumas-permissoes-usuarios.md).

***

## ❓ Perguntas frequentes

#### Desligar aqui bloqueia o recurso?

Não. **Só esconde do menu** daquela empresa. O recurso continua existindo e pode ser religado a qualquer momento.

#### Posso ter um menu diferente em cada empresa?

Sim — é exatamente para isso que esta tela existe.

#### As opções vêm ligadas ou desligadas?

As opções de menu vêm **ligadas** por padrão. A empresa começa **sem atalhos** na lista **Atalhos de menu**. Atalhos antigos do Botão Coringa continuam valendo até serem copiados para a lista (o que desliga os antigos ao salvar) ou desligados.

#### Isso substitui o plano contratado?

Não. O **plano** define o que a empresa pode usar; esta tela apenas **mostra ou esconde no menu**. Veja [Liberação de Canais para Empresas](liberacao-de-canais.md).

#### Preciso configurar para cada empresa nova?

Só se quiser esconder algo. Sem mexer, a empresa nova recebe o menu completo.

***

## 📚 Veja também

* [🎛️ Botão Coringa e atalhos de menu](botao-coringa.md) — atalhos de menu, lista de ícones, identidade do usuário e configuração por usuário
* [⚙️ Personalização SaaS](personalizacao-saas.md)
* [Liberação de Canais para Empresas](liberacao-de-canais.md)
* [Como Criar a Opção de Ajuda](criarajuda.md)
* [Permissões de Usuários](../funcionalidades/gestao/usuarios/algumas-permissoes-usuarios.md)
