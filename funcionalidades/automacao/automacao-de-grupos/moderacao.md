# Moderação

A **Moderação de conteúdo** verifica as mensagens recebidas no grupo e aplica uma ação para cada tipo de conteúdo: palavras e expressões proibidas, links e tipos de mídia. A aba **Moderação** mostra o histórico das ocorrências.

> ⚠️ A moderação depende do **número conectado ser administrador do grupo** para apagar mensagens e remover membros. Sem essa permissão, a tela só consegue registrar a ocorrência.

***

## 🛡️ Moderação de conteúdo (no modelo)

### Como funciona

Ligue a seção e escolha uma ou mais categorias:

* **Palavras e expressões proibidas**
* **Links**
* **Tipos de mídia**

Cada categoria tem a sua própria ação:

| Ação | O que faz |
| --- | --- |
| **Só registrar** | Anota a ocorrência no histórico, sem mexer na mensagem. |
| **Avisar no grupo** | Registra e envia a **mensagem de aviso** no grupo. |
| **Apagar e avisar** | Registra, **apaga a mensagem para todos** e envia a mensagem de aviso (se houver). |

> ⚠️ **Apagar é irreversível** e exige que o número conectado seja administrador do grupo. Sem isso, a mensagem é apenas registrada com o motivo.

### Palavras e expressões proibidas

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Palavras e expressões proibidas** | Ligue e adicione as palavras ou expressões que não podem aparecer no grupo. Adicione pelo menos uma para ativar. | Até **50 palavras**, cada uma com até **60 caracteres** |
| **O que fazer** | Ação para essa categoria. | **Só registrar** |

**Como a verificação funciona (segundo a tela):**
* ignora maiúsculas e acentos e só considera a **palavra inteira** — “ação” não casa com “acionamento”;
* também vale para a **legenda de uma mídia** e para a **transcrição de áudio**;
* palavras repetidas (mesmo com acento ou maiúscula diferente) não são aceitas duas vezes.

### Links

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Links** | Ligue para moderar links enviados no grupo. | Desligado |
| **Domínio liberado** | Domínios cujos links **nunca** são moderados, inclusive os subdomínios. Ex.: `minhaempresa.com.br`. | Até **20 domínios** |
| **O que fazer** | Ação para essa categoria. | **Só registrar** |

**O que é detectado:** links escritos com `http://`, `https://` ou `www`. Endereço sem isso (como `meusite.com`) **não é detectado**, para não confundir texto comum com link.

Ao adicionar um domínio, o sistema limpa o texto (remove `https://`, `www.`, caminho e porta). Domínios repetidos não são aceitos.

### Tipos de mídia

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Tipos de mídia** | Ligue e marque os tipos que não são permitidos. Escolha pelo menos um para ativar. | Desligado |
| **Tipos disponíveis** | **Imagem**, **Vídeo**, **Áudio**, **Documento**, **Figurinha**, **Contato**, **Localização** e **Enquete** (a lista vem do servidor; podem variar os tipos mostrados). | — |
| **O que fazer** | Ação para essa categoria. | **Só registrar** |

> 💡 O **conteúdo** da mídia não é analisado: o sistema identifica apenas o **tipo de arquivo**.

### Aviso e marcação

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Mensagem de aviso enviada no grupo** | Texto enviado quando a ação é **Avisar** ou **Apagar**. Use `{nome}` para o nome de quem enviou. Em branco, nada é enviado: a mensagem é apagada em silêncio e só o registro fica. | Até **300 caracteres** |
| **Marcar quem enviou (@) no aviso** | Marca quem enviou a mensagem no aviso. | Desligado |
| **Não moderar administradores do grupo** | Isenta administradores confirmados pelo WhatsApp de sofrerem ação. | **Ligado** |

**Sobre isentar administradores:** segundo a tela, só fica isento quem o WhatsApp confirmar como administrador. Quando não for possível confirmar quem enviou, a ação configurada é aplicada do mesmo jeito, e o registro avisa que não houve confirmação.

### Punição por reincidência

Ligue **Punir quem repetir a violação** para remover do grupo quem acumular violações. Essa opção fica ligada à moderação: só contam as violações em que alguma ação foi aplicada.

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Remover após quantas violações** | Quantas violações dentro do período levam à remoção. | **3** · de **2 a 10** |
| **Contar dentro de quantas horas** | Período em que as violações são contadas. Violações mais antigas não contam. | **24 horas** · de **1 a 168 horas** |
| **Último aviso, enviado antes de remover** | Mensagem enviada no grupo quando falta uma violação para a remoção. Use `{nome}`. Em branco, nada é enviado. | Até **300 caracteres** |
| **Marcar o membro (@) no último aviso** | Marca a pessoa no último aviso. | **Ligado** |

> ⚠️ **O WhatsApp não tem banimento de grupo:** a única ação possível é **remover o membro**. Remover exige que o número conectado seja administrador do grupo, e a ação não pode ser desfeita — a pessoa pode voltar por um link de convite.

### Prévia

No fim da seção, **“O que vai acontecer”** mostra uma frase por categoria ativa, por exemplo:

* “Ao detectar uma das 5 palavras proibidas, a automação vai apenas registrar a ocorrência na conversa do grupo.”
* “Ao detectar um link fora dos 2 domínios liberados, a automação vai registrar, apagar a mensagem para todos e enviar o aviso no grupo.”
* Inclui também se administradores estão isentos e a regra de punição, quando ligada.

**O que aparece no card do modelo:** “Moderação de conteúdo” com o resumo (ex.: “5 palavras monitoradas · links · 2 tipos de mídia”), o destaque **“Apaga a mensagem quando detectar”** e a punição (ex.: “Remove do grupo na 3ª violação em 24h”).

> ⚠️ **Precisa confirmar:** a tela mostra as regras e os limites, mas o funcionamento exato do motor (como a transcrição de áudio é obtida, como a contagem de violações é guardada e o que acontece quando o provedor não confirma a remoção) depende do servidor.

***

## 📋 Aba Moderação (histórico de ocorrências)

A aba **Moderação** mostra tudo o que a moderação detectou, com a regra acionada e o resultado. Ela é **somente para consulta**.

> 💡 **O conteúdo da mensagem não é guardado.** A linha mostra a regra e o resultado, não o texto completo da mensagem moderada.

### Filtros

* **Canal de WhatsApp** — ocorrências de um canal (ou todas).
* **Tipo de regra** — **Todas as regras**, **Palavra proibida**, **Link não permitido**, **Tipo de mídia** ou **Comando de administrador**.
* **O que foi feito** — **Tudo**, **Só registrada**, **Aviso no grupo** ou **Mensagem apagada**.

### Colunas

| Coluna | O que mostra |
| --- | --- |
| **Quando** | Data e hora da ocorrência. |
| **Grupo** | Grupo onde aconteceu. |
| **Quem enviou** | Nome e/ou telefone de quem enviou a mensagem. O telefone já chega mascarado do servidor. |
| **Regra** | Tipo de regra e, abaixo, o trecho que foi encontrado (quando houver). |
| **Solicitado por** | Nas linhas de **Comando de administrador**, mostra quem pediu o comando. Nas automáticas, aparece “-”. |
| **Resultado** | Etiqueta com a ação aplicada. Pode mostrar também **“Configurado: (ação)”** quando a ação aplicada foi diferente da configurada, e **“Membro removido do grupo”** quando houve punição. |

### Por que a ação aplicada pode ser diferente da configurada

Quando o resultado mostra **“Configurado: (ação)”**, a ação que você definiu não foi aplicada naquele caso. Os motivos mais comuns são:

* a pessoa é **administrador isento**;
* **não foi possível confirmar** quem enviou a mensagem;
* o **provedor recusou** a ação (por exemplo, o número conectado não é administrador do grupo).

> 💡 A tabela mostra **20** ocorrências por página.

***

## 👣 Próximos passos

* [Comandos no grupo](comandos-no-grupo.md)
* [Termos de entrada](termos-de-entrada.md)
* [Modelos de automação](modelos.md)
* [Aplicar modelo aos grupos](grupos.md)
* [Estatísticas](estatisticas.md)
* [Resumos por IA](resumos.md)
* [Voltar para Automação de Grupos](README.md)
