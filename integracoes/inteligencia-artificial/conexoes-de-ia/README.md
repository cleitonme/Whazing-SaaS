---
description: >-
  Conexões de IA (MCP) permitem que um assistente de IA que você usa no seu
  computador consulte e opere os dados da sua empresa, com permissões
  escolhidas por você.
icon: robot
---

# Conexões de IA

## 📌 O que é

**Conexões de IA** é o módulo que expõe um **endpoint MCP** do Whazing. MCP é a sigla de **Model Context Protocol**: um jeito padrão de conectar um assistente de IA a sistemas externos.

Na prática, você libera um assistente de IA que **você mesmo usa** — por exemplo **Claude Code**, **Cursor**, **Visual Studio Code com Copilot**, **Claude para computador** ou **opencode** — para consultar e operar os dados da sua empresa a partir do seu computador:

* atendimentos
* mensagens
* agenda
* catálogo
* cobranças
* kanban
* configurações da empresa

Você escolhe **uma a uma** quais operações o assistente pode fazer. Também pode **revogar o acesso a qualquer momento**.

> 💡 A conexão só age quando **você pede algo ao seu assistente**. Ela não responde clientes sozinha.

***

## 🆕 O que é novo e o que mudou

> 🆕 **Módulo novo.** O changelog registra: *"Módulo Conexões de IA — Expõem endpoint MCP para IAs compatíveis"*.

O que o módulo oferece:

* Várias **conexões**, cada uma com um apelido, um canal, uma chave própria e permissões próprias.
* Escolha de **quais ferramentas** o assistente pode usar, separadas por área.
* **Alcance da consulta**: quais canais, filas, situações e atendentes o assistente pode consultar.
* **Nível de acesso**: somente leitura ou leitura com alterações autorizadas.
* **Confirmação antes de operações de alto impacto**.
* **Chave de conexão** exibida uma única vez, com opção de gerar chave nova.
* **Guia de conexão** com o trecho de configuração pronto para cada assistente de IA.
* **Testar conexão**, que mostra um diagnóstico do que está liberado e do que está bloqueando.

> 🔄 **O que mudou:** a tela pede apenas o **canal** da conexão. O sistema cria ou reaproveita a **configuração de API** necessária por trás. Você não precisa preencher token nem escolher uma configuração de API.

> ⚠️ **Não confunda com a Recepção Inteligente:** o recurso **MCP / Ferramentas de IA** da [Recepção Inteligente](../recepcao-inteligente/mcp-e-ferramentas-de-ia.md) é o caminho oposto. Lá, a IA que atende o cliente consulta um servidor MCP externo. Aqui, em **Conexões de IA**, o **seu assistente** consulta e opera os dados do Whazing.

***

## ✅ Para que serve

Exemplos de uso:

* Pedir ao assistente para listar os atendimentos que estão aguardando nos canais e filas autorizados.
* Consultar a conversa de um atendimento ou a ficha de um contato.
* Consultar produtos do catálogo, agenda ou cobranças.
* Pedir ao assistente para explicar como uma configuração da empresa está hoje e, se liberado, alterar uma configuração simples.
* Enviar uma mensagem pelo canal da conexão — **somente** se a ferramenta de envio for liberada e a confirmação for aprovada.

***

## 🚫 O que não faz

* **Não é atendimento automático.** Nada em Conexões de IA responde o cliente sozinho no WhatsApp.
* A conexão **só age quando você pede** algo ao seu assistente.
* Não troca de canal depois de criada. Para usar outro canal, crie uma conexão nova.
* Não mostra nem devolve chaves de API, tokens ou senhas de outras configurações.

> 💡 Quer que uma IA **atenda o cliente sozinha**, dentro do atendimento? Isso se configura na [Recepção Inteligente](../recepcao-inteligente/README.md), em **Automação e Integrações → IA e Integrações**.

***

## 👤 Quem pode acessar

A tela é **exclusiva para o perfil Admin**. O card não aparece para Usuário nem Supervisor, e o sistema também bloqueia o acesso no servidor para quem não é administrador.

**Onde acessar:**

**Automação e Integrações → Conexões de IA**

**Antes de começar:**

* Tenha pelo menos um **canal conectado** na empresa. Sem canal, a criação da conexão não avança.
* Tenha em mãos a **chave da conexão**. Ela aparece uma única vez, quando você cria a conexão ou gera uma chave nova.

***

## 🚀 Passo a passo rápido

1. Abra **Automação e Integrações → Conexões de IA** e clique em **Nova conexão**.
2. Dê um **apelido** e escolha o **canal**.
3. Ligue as **ferramentas** que o assistente pode usar. Tudo começa desligado.
4. Defina o **Alcance da consulta** (canais, filas, situações e atendentes).
5. Escolha o **Nível de acesso** e se as operações de alto impacto pedem confirmação.
6. Confira tudo na **Revisão** e clique em **Criar e gerar a chave**.
7. **Guarde a chave** exibida na hora. Ela não aparece de novo.
8. Abra o **guia de conexão** e siga os passos do assistente de IA que você usa.
9. Use **Testar conexão** para ver o diagnóstico.

📖 [Criar e gerenciar conexões de IA →](criar-e-gerenciar-conexoes.md)

***

## 🧩 Como funciona por dentro (em palavras simples)

* Cada conexão pertence a **um canal** e tem **uma chave própria**, que começa com `wzmcp_`.
* O assistente se conecta ao endereço **`https://<endereço da sua instalação>/v1/mcp`** usando a chave no cabeçalho `Authorization: Bearer SUA_CHAVE`.
* A empresa, o canal e as permissões são identificados pela **chave**, não pelo endereço.
* A conexão nova começa **somente leitura** e **sem nenhuma ferramenta ligada**.
* Ferramenta desligada o assistente **nem chega a ver**. Ferramenta ligada aparece para ele conforme o nível de acesso.
* Operação de **alto impacto** pode exigir uma segunda chamada de confirmação, depois que o assistente mostra um resumo para você aprovar.
* Mudar permissões ou alcance vale na **chamada seguinte**, sem precisar reconfigurar o programa de IA.

***

## 📚 Páginas desta seção

* [Criar e gerenciar conexões de IA](criar-e-gerenciar-conexoes.md) — passo a passo de cada etapa, campos, opções, chave e ações da lista.
* [Ferramentas e permissões](ferramentas-e-permissoes.md) — áreas, tipos de ferramenta, conjunto recomendado e lista completa.
* [Conectar o assistente de IA](conectar-o-assistente-de-ia.md) — endereço, chave, guia para cada programa, teste e erros comuns.
* [Testar a conexão e diagnóstico](testar-conexao-e-diagnostico.md) — o que a janela de diagnóstico mostra e como interpretar os avisos.
* [Segurança, limites e auditoria](seguranca-e-limites.md) — camadas de proteção, chave, limites de uso e detalhes técnicos.
* [Configurações da empresa pela IA](configuracoes-da-empresa-pela-ia.md) — ferramentas de consulta, diagnóstico e alteração de configurações.

***

## ❓ Dúvidas rápidas

**Isso substitui a Recepção Inteligente?**
Não. São coisas diferentes. A Recepção Inteligente atende o cliente automaticamente. Conexões de IA deixam o seu assistente consultar e operar os dados da empresa quando você pede.

**A conexão já nasce com acesso a tudo?**
Não. Nasce em **Somente leitura**, com **nenhuma ferramenta ligada** e com o menor alcance possível.

**Perdi a chave. E agora?**
Ela não pode ser mostrada de novo. Use **Gerar chave nova** na conexão e atualize a configuração do assistente com a chave nova. A anterior para de funcionar na hora.

**Posso desligar o acesso sem apagar a configuração?**
Sim. Desligue o botão **Permitir acesso do assistente** no card da conexão. A chave para de funcionar na hora e a configuração fica guardada.

**Mudei uma permissão. Preciso reconfigurar o assistente?**
Não. A mudança vale na chamada seguinte. O assistente só recebe a lista de ferramentas permitidas.
