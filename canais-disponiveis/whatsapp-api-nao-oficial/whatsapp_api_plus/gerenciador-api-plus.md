---
icon: server
description: >-
  Como usar o Gerenciador API Plus no Painel SaaS: servidores próprios, situação
  do servidor, instâncias, modos de token e a chave de chamadas do WhatsApp Plus.
---

# Gerenciador API Plus

> **Em palavras simples:** o **Gerenciador API Plus** é a tela do **Painel SaaS** onde o dono do sistema configura os canais WhatsApp Plus das empresas. Ele mostra a **situação do servidor**, deixa **gerenciar as instâncias** e controla os **tokens** e as **chamadas** dos canais Plus.

> 📍 **Onde fica:** **Painel SaaS → WhatsApp Plus** (card "WhatsApp Plus" — "Configure canais WhatsApp Plus (UazAPI + Token)").

***

## 🧭 Os dois modos de token

No topo do card **Configuração Admin Uazapi** aparece um aviso com o modo atual:

| Modo | O que significa |
| --- | --- |
| **Modo: servidor próprio** | A chave **UAZAPI** está ligada. Os tokens são gerados automaticamente quando um canal é criado. A área abaixo gerencia as instâncias e o servidor. Para usar tokens cadastrados à mão, desligue a chave UAZAPI. |
| **Modo: tokens cadastrados manualmente** | A chave **UAZAPI** está desligada. Os canais usam os tokens do cadastro manual (Gerenciamento de Tokens Plus). Para gerar tokens automaticamente no seu próprio servidor, ligue a chave UAZAPI e informe a URL e o token de administrador. |

> 💡 **O que decide o modo é a chave UAZAPI.** O nome do servidor ou o formato do token não mudam o modo.

***

## ⚙️ Card "Configuração Admin Uazapi"

Nesse card ficam:

* **Gerar tokens automaticamente (UAZAPI)** — chave geral do modo servidor próprio.
* **Chamadas pelo canal Whatsapp Plus** — libera o discador de voz e vídeo nos canais WhatsApp Plus das empresas. Com esta opção desligada, nenhuma empresa vê o discador, mesmo que o canal dela esteja com chamadas ativadas. Saiba mais em [Chamadas de Voz e Vídeo pelo WhatsApp Plus](../../../integracoes/telefonia/chamadas-whatsapp-plus.md).
* **Server URL UAZAPI** — o endereço do seu servidor Uazapi.
* **Admin Token UAZAPI** — o token de administrador desse servidor.

Os campos **Server URL UAZAPI** e **Admin Token UAZAPI** são salvos automaticamente pouco depois de você parar de digitar. Ao ligar a chave UAZAPI, o sistema grava primeiro a URL e o token e só depois ativa o modo. Ao desligar, ele grava o que estiver pendente antes de voltar ao modo manual.

> ⚠️ **Não foi confirmado pela tela:** se o servidor exige HTTPS, se o token precisa ser exatamente o token de administrador do Uazapi, e qual o comportamento com canais já cadastrados ao trocar de modo. Confirme com o suporte antes de mudar o modo em produção.

***

## 🖥️ Situação do servidor (modo servidor próprio)

Com o modo **servidor próprio** ligado, aparece o card **"Situação do servidor"** — informações que o próprio servidor informa sobre si.

### O que aparece no resumo

| Indicador | O que mostra |
| --- | --- |
| **Versão** | Versão informada pelo servidor. |
| **Total de instâncias** | Quantas instâncias existem no servidor. |
| **Conectadas** | Quantas instâncias estão conectadas. |
| **Desconectadas** | Quantas instâncias estão desconectadas. |
| **Data center** | Data center informado pelo servidor. |
| **Situação** | Situação geral informada pelo servidor. |

Abaixo dos indicadores:

* **Data da contagem:** "Contagem feita em ...".
* **Saúde da instância verificada:** um aviso verde ou laranja diz se a instância que o servidor verificou está saudável ou apresentou problema, com a mensagem do servidor quando houver.
* **Atualizar:** botão de recarregar as informações.

### Mais informações

Ao abrir **"Mostrar mais informações"**, aparecem detalhes técnicos do servidor:

* Revisão do build e data do build;
* Nó e total de instâncias do bloco de situação;
* Reconectando, conectando, na fila de reconexão, hibernadas e outras;
* Última verificação;
* Banco de dados e erro do banco de dados (quando houver).

Campo vazio aparece como **"não informado"**, nunca como zero.

### Servidor compartilhado do sistema

Se a URL configurada for de um **servidor compartilhado do sistema** (os servidores Whazing), a tela mostra o aviso:

> "A URL configurada é de um servidor compartilhado do sistema. É possível ver a situação, mas não apagar instâncias nem reiniciar."

Ou seja: a consulta funciona, mas as ações de apagar e reiniciar ficam bloqueadas.

### Reiniciar o servidor

O botão **Reiniciar servidor** só aparece para servidor próprio (não compartilhado). Ao clicar:

* A tela avisa que **todas as conexões do servidor caem no momento do reinício e voltam sozinhas em seguida, por reconexão automática**, e que nenhum número é desconectado de forma permanente.
* O aviso pede para usar apenas quando houver **instabilidade geral** no servidor.
* Para confirmar, é preciso digitar a palavra **REINICIAR** e clicar em **Reiniciar agora**.

***

## 📱 Instâncias do servidor (modo servidor próprio)

O card **"Instâncias do servidor"** mostra as conexões cadastradas no servidor, com a situação de cada uma.

### Colunas e filtros

* **Nome** da instância;
* **Situação:** Conectada, Conectando, Desconectada ou Hibernada;
* **Em uso por:** o canal do Whazing que usa essa instância e a empresa dona do canal (ou "—" quando não está vinculada);
* **Token:** prévia do token.

Você pode **buscar pelo nome** e **filtrar por situação**, além de **atualizar** a lista.

### Limpar conexões inativas e apagar instâncias

Em servidor próprio aparecem os botões:

* **Limpar conexões inativas** — seleciona as instâncias com situação **Desconectada** ou **Hibernada**.
* **Apagar selecionadas** — apaga as instâncias marcadas na tabela.
* **Apagar** (ícone de lixeira em cada linha) — apaga uma instância individual.

Ao confirmar, uma janela lista **exatamente o que será apagado**, com nome e situação de cada instância. Se alguma delas estiver **em uso por um canal**, aparece um aviso vermelho e só é possível apagá-la marcando também a opção **"Apagar também as que estão em uso"**.

Outros avisos da tela:

* **"Esta ação não pode ser desfeita."**
* As instâncias são processadas em lotes, com barra de progresso e botão **Cancelar**.
* No final, aparece o resumo: **apagadas**, **agendadas** e **ignoradas**.
* Se todas as escolhidas estiverem em uso e você não confirmar apagá-las, aparece **"Nada foi apagado: todas as instâncias escolhidas estão em uso."**

> ⚠️ Em **servidor compartilhado do sistema** a exclusão fica bloqueada, com o aviso: "Este é um servidor compartilhado do sistema. Apagar instâncias aqui não é permitido."

***

## 🔑 Visualizar e gerenciar tokens

Os tokens ficam em dois lugares, conforme o modo:

* **Modo servidor próprio (UAZAPI ligado):** os tokens são gerados automaticamente ao criar o canal. As instâncias e seus tokens aparecem no card **Instâncias do servidor** (coluna **Token**, com prévia). Para gerenciar instâncias, use os botões descritos acima.
* **Modo tokens manuais (UAZAPI desligado):** aparece o card **Gerenciamento de Tokens Plus**, com cadastro, importação, validação, filtros e exclusão de tokens.

> ⚠️ O **Gerenciamento de Tokens Plus** não aparece quando o UAZAPI está ativado. Para ver e cadastrar tokens manualmente, desligue a chave UAZAPI.

👉 Veja o passo a passo completo em [Gerenciamento de Tokens Plus](gerenciamento-de-tokens-plus.md) e [Geração Automática de Token](geracao-automatica-token.md).

***

## ❓ Dúvidas rápidas

**Não consigo apagar instâncias nem reiniciar. Por quê?**
Provavelmente a URL é de um servidor compartilhado do sistema. Nesses servidores, só é possível ver a situação.

**O card de tokens manuais sumiu.**
Isso acontece quando a chave UAZAPI está ligada (modo servidor próprio). Desligue a chave para voltar aos tokens manuais.

**As chamadas não aparecem para as empresas.**
Confira a chave **"Chamadas pelo canal Whatsapp Plus"** neste card. Desligada, nenhuma empresa vê o discador. Depois, confira a opção do canal e a permissão do usuário em [Chamadas de Voz e Vídeo pelo WhatsApp Plus](../../../integracoes/telefonia/chamadas-whatsapp-plus.md).

**A situação do servidor não carrega.**
Verifique a **Server URL UAZAPI** e o **Admin Token UAZAPI**, e se o servidor está no ar. A tela mostra a mensagem de erro retornada pelo servidor.

***

## 📚 Veja também

* [WhatsApp API PLUS](README.md)
* [Gerenciamento de Tokens Plus](gerenciamento-de-tokens-plus.md)
* [Geração Automática de Token](geracao-automatica-token.md)
* [Canais WhatsApp Plus Cadastrados](canais-whatsapp-plus-cadastrados.md)
* [Chamadas de Voz e Vídeo pelo WhatsApp Plus](../../../integracoes/telefonia/chamadas-whatsapp-plus.md)
