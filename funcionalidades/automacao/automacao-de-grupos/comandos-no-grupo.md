# Comandos no grupo e Denúncias

A automação **Comandos no grupo** deixa os membros **denunciarem uma mensagem** e os administradores **agirem pelo próprio grupo**, digitando um comando. A aba **Denúncias** mostra as denúncias recebidas e permite que um administrador decida o que fazer.

***

## 💬 Comandos no grupo (no modelo)

### Como funciona

* Todo comando começa com um **prefixo** escolhido no modelo (`/`, `!` ou `#`, conforme a lista do servidor) e só é reconhecido **no início da mensagem**. Texto comum nunca dispara ação.
* Exemplo: `/denunciar` (você escolhe a palavra do comando).
* Existem dois grupos de comandos: **Denúncias feitas pelos membros** e **Comandos de administrador**.

### Prefixo dos comandos

| Campo | Para que serve | Padrão |
| --- | --- | --- |
| **Prefixo dos comandos** | Símbolo que inicia o comando. | `/` (opções padrão: `/`, `!`, `#`) |

> ⚠️ A lista de prefixos vem do servidor. O prefixo só é aceito no início da mensagem.

### Denúncias feitas pelos membros

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Denúncias feitas pelos membros** | Liga ou desliga o comando de denúncia. | Desligado |
| **Palavra do comando** | Palavra que qualquer membro digita (com o prefixo) para denunciar. Só letras e números, sem espaço nem acento. | Mínimo de **2 caracteres**, até **20** |
| **Confirmação para quem denunciou** | Mensagem enviada no grupo confirmando a denúncia, **sem citar o denunciado**. Em branco, não envia nada. | Até **300 caracteres** |
| **Máximo de denúncias por pessoa** | Quantas denúncias a mesma pessoa pode fazer dentro da janela. Acima disso a denúncia não é registrada. | **5** · de **1 a 50** |
| **Janela (horas)** | Período em que o limite é contado. | **24 horas** · de **1 a 168 horas** |
| **Avisar na conversa do grupo no atendimento** | Quando ligado, avisa na conversa do grupo no atendimento que houve denúncia. | **Ligado** |

**Como usar:** a pessoa **responde à mensagem** que quer denunciar e envia o comando. Sem resposta a uma mensagem, a denúncia é registrada **sem mensagem referenciada**.

> 💡 **Denunciar não aplica nenhuma ação contra a pessoa denunciada.** Quem decide é o administrador na aba **Denúncias**.

### Comandos de administrador

| Campo | Para que serve |
| --- | --- |
| **Comandos de administrador** | Liga ou desliga os comandos que só administradores podem executar. |
| **Consultar ajuda** | Responde no grupo a lista de comandos configurados. |
| **Advertir** | Adverte o autor da mensagem respondida e registra no histórico. |
| **Apagar mensagem** | Apaga para todos a mensagem respondida. Exige que a conta conectada seja administradora do grupo. |

Cada comando ativado tem a sua **palavra do comando** (mesmas regras: só letras e números, mínimo de 2 caracteres, sem espaço). A palavra não pode repetir a de outro comando ligado — o sistema bloqueia o salvar e explica o motivo.

**Texto da advertência (só no comando Advertir):** mensagem enviada no grupo, marcando quem escreveu a mensagem respondida. Use `{nome}` para inserir o nome. Em branco, só registra, sem avisar. Limite padrão de **300 caracteres**.

> ⚠️ **Só executa quem o WhatsApp confirma como administrador do grupo.** Quando o provedor não consegue confirmar quem enviou, o comando **não roda** e a pessoa é avisada. Isso acontece com frequência em grupos em que o WhatsApp identifica os participantes por um código interno (LID) — a própria tela avisa antes de ativar.

### Prévia: como o grupo vai usar

No fim da seção, **“Como o grupo vai usar”** mostra a sintaxe exata de cada comando ligado, por exemplo:

* `/denunciar — qualquer membro denuncia a mensagem respondida`
* `/ajuda — administrador vê a lista de comandos`
* `/advertir — administrador adverte quem escreveu a mensagem respondida`
* `/apagar — administrador apaga a mensagem respondida`

**O que aparece no card do modelo:** “Comandos no grupo” e os comandos ativos com o prefixo (ex.: `/denunciar · /ajuda · /advertir`).

> ⚠️ **Precisa confirmar:** o funcionamento detalhado dos comandos (como o sistema confirma o administrador em cada provedor e como o histórico de advertências é guardado) depende do servidor.

***

## 🚩 Aba Denúncias

A aba **Denúncias** lista as denúncias feitas pelos membros dentro dos grupos.

> 💡 **Situações:** **Pendente** = ninguém olhou ainda; **Em análise** = alguém assumiu e está avaliando; **Resolvida** = já foi tratada.

### Filtros

* **Canal de WhatsApp** — denúncias de um canal (ou todas).
* **Situação** — **Todas as situações**, **Pendente**, **Em análise** ou **Resolvida**.

### Colunas

| Coluna | O que mostra |
| --- | --- |
| **Quando** | Data e hora da denúncia. |
| **Grupo** | Grupo onde aconteceu. |
| **Quem denunciou** | Nome e/ou telefone do denunciante. |
| **Quem foi denunciado** | Nome e/ou telefone da pessoa denunciada, quando há mensagem referenciada. Sem referência, mostra **“Sem mensagem referenciada”**. |
| **Mensagem denunciada** | Prévia do texto ou da mídia denunciada. Pode mostrar **“Mensagem já apagada”**, **“Mensagem não encontrada no sistema”** ou **“Mensagem sem texto (tipo)”**. Imagens aparecem em miniatura; outras mídias têm um botão para abrir o arquivo. |
| **Motivo** | O texto escrito pelo denunciante, quando houver. |
| **Situação** | Etiqueta da situação, o nome de quem está tratando (quando houver) e o aviso **“Membro removido do grupo”** se a pessoa tiver sido removida. |

> ⚠️ Segundo o código da tela, o **conteúdo da mensagem denunciada não é gravado** no registro da denúncia: a tela busca o texto/mídia na hora em que você abre. Se a mensagem já foi apagada ou não está no sistema, aparece o aviso correspondente.

### Ações da denúncia

Clique no menu **⋮** (três pontinhos) da linha:

| Ação | O que faz |
| --- | --- |
| **Mudar a situação** | Escolha **Pendente**, **Em análise** ou **Resolvida**. A situação atual fica desativada no menu. |
| **Remover do grupo** | Remove do grupo a pessoa denunciada. Fica desativado se a pessoa já foi removida ou se não há telefone dela. |

**Sobre “Mudar a situação”:**
* só o estado muda — a denúncia em si não é editada;
* **mudar a situação não aplica nenhuma punição** contra a pessoa denunciada;
* o sistema mostra “Situação da denúncia atualizada” e recarrega a lista.

**Sobre “Remover do grupo”:**
* abre uma janela de confirmação com o nome da pessoa e do grupo;
* a tela avisa: **“Não há como desfazer. O WhatsApp não tem banimento: a pessoa pode voltar pelo link de convite, e só ‘aprovação obrigatória’ ligada no grupo barra o retorno. A conta conectada precisa ser administradora do grupo.”**;
* a remoção é uma ação **manual** do administrador — a automação **nunca** remove alguém por causa de uma denúncia.

> 💡 A tabela mostra **20** denúncias por página.

***

## 👣 Próximos passos

* [Moderação](moderacao.md)
* [Termos de entrada](termos-de-entrada.md)
* [Modelos de automação](modelos.md)
* [Aplicar modelo aos grupos](grupos.md)
* [Estatísticas](estatisticas.md)
* [Resumos por IA](resumos.md)
* [Voltar para Automação de Grupos](README.md)
