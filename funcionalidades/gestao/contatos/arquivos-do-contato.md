---
icon: folder
---

# Arquivos do Contato

No sistema, você pode **salvar arquivos diretamente em um contato** para ter acesso rápido sempre que precisar. A janela **Arquivos do Contato** funciona como uma **pasta do cliente**: guarda documentos, imagens, áudios, planilhas e outros arquivos importantes, com nome, descrição e tamanho.

Isso é útil para não precisar procurar mensagens antigas quando o cliente pede um contrato, uma nota fiscal ou uma foto já enviada.

***

## 📍 Onde abrir os arquivos do contato

Os arquivos ficam disponíveis em vários pontos do sistema:

* Na **lista de contatos**, no ícone de **pasta** da coluna de ações;

<figure><img src="../../../.gitbook/assets/listacontatosarquivos.png" alt=""><figcaption></figcaption></figure>

* No **cartão do contato na tela Kanban**, no ícone de **pasta**;

<figure><img src="../../../.gitbook/assets/kanbanarquivos.png" alt=""><figcaption></figcaption></figure>

* Na **tela de atendimento**, no **cabeçalho do painel do contato** (o painel lateral direito), no ícone de **pasta** ao lado do lápis de edição.

> 💡 Em todos os pontos abre a **mesma janela**, já identificada com o **nome do contato** no topo.

***

## 🪟 Como a janela funciona

A janela **Arquivos do Contato** mostra os arquivos em uma **grade de cartões** — dois por linha no celular e até quatro por linha no computador.

Cada cartão traz:

* 🖼️ **Miniatura da imagem**, quando o arquivo é uma foto; nos demais tipos, um **ícone colorido** conforme o tipo (PDF em vermelho, Word em azul, Excel em verde, vídeo em roxo, áudio em verde-água, ZIP em laranja e assim por diante);
* 📄 **Nome do arquivo** (o nome com que ele foi enviado);
* 📝 **Descrição**, quando você preencheu uma (o texto aparece em até duas linhas);
* 📦 **Tamanho do arquivo**.

Os arquivos são listados **dos mais recentes para os mais antigos**.

Se o contato ainda não tiver nenhum arquivo, aparece o aviso **"Nenhum arquivo encontrado"** com o botão **Adicionar primeiro arquivo**.

> ℹ️ **A janela não tem busca, filtros nem pastas.** Para achar um arquivo, use a rolagem ou a **Central de Mídias** da conversa (que pesquisa por nome, legenda, data, fila e responsável).

***

## ➕ Como adicionar arquivos

### Pela própria janela

1. Abra os arquivos do contato.
2. Clique em **Adicionar** (no topo da janela) — ou em **Adicionar primeiro arquivo**, quando a pasta está vazia.
3. Escolha um ou **vários arquivos** de uma vez.
4. Ao terminar, aparece o aviso **"Arquivo(s) enviado(s) com sucesso!"** e a grade é atualizada.

> 💡 **Vários de uma vez:** pode selecionar vários arquivos na mesma escolha; o sistema envia um por um e mostra o resultado no final.

### Pela conversa do atendimento

Se o arquivo já foi trocado com o cliente, você pode salvá-lo na pasta do contato:

1. Durante a conversa, localize a mensagem com o arquivo.
2. Abra o **menu de opções da mensagem** (a setinha ao lado da mensagem).
3. Escolha **"Salvar nos arquivos do contato"**.

<figure><img src="../../../.gitbook/assets/encaminharsalvarcontatos.png" alt=""><figcaption></figcaption></figure>

✅ Funciona tanto para arquivos **enviados** quanto para arquivos **recebidos**.

Se o arquivo já estiver na pasta, o sistema avisa **"Este arquivo já está nos arquivos do contato"**. Se a conversa não tiver um contato vinculado, avisa **"Nenhum contato vinculado a este ticket"**.

***

## 🛠️ O que dá para fazer com cada arquivo

Cada cartão tem quatro botões:

| Botão | O que faz |
| --- | --- |
| 👁️ **Visualizar** (ícone de olho ou clique na miniatura) | Abre o arquivo sem baixar |
| ⬇️ **Baixar** | Salva o arquivo no seu computador ou celular |
| ✏️ **Editar descrição** | Abre uma janela para escrever ou alterar a descrição do arquivo |
| 🗑️ **Excluir** | Remove o arquivo da pasta do contato, com confirmação |

### 👁️ Visualizar

O visualizador abre por cima da tela e mostra:

* **imagens** — a foto em tamanho maior;
* **vídeos** — com os controles de reprodução;
* **áudios** — com o player para ouvir;
* **PDFs** — o documento na própria janela;
* **outros tipos** (planilhas, documentos do Word, ZIP etc.) — o aviso de que **não há prévia**, com o botão para **baixar**.

No topo do visualizador ficam o **nome do arquivo**, o botão de **baixar** e o botão de **abrir em uma nova aba** do navegador.

> ⚠️ A prévia depende do tipo do arquivo e de o conteúdo conseguir carregar. Se o arquivo não abrir, use o botão de **baixar**.

### ✏️ Editar descrição

1. Clique no ícone de lápis do cartão.
2. Escreva a descrição (por exemplo: "Contrato assinado em janeiro").
3. Clique em **Salvar**. A mensagem **"Descrição atualizada!"** confirma.

> 💡 A descrição serve para você reconhecer o arquivo depois. Ela **não muda o nome do arquivo** — o sistema não permite renomear o arquivo pela pasta do contato.

### 🗑️ Excluir

1. Clique no ícone de lixeira.
2. Confirme em **Excluir arquivo?** (a janela mostra o nome do arquivo).
3. A mensagem **"Arquivo excluído!"** confirma a remoção.

> ⚠️ Excluir da pasta do contato **não apaga a mensagem** na conversa. O arquivo continua no histórico da conversa e pode ser salvo de novo.

***

## 📏 Limites e permissões

| Item | O que vale hoje |
| --- | --- |
| **Tipos aceitos** | A janela **não filtra tipo**: aceita o arquivo que você escolher |
| **Tamanho** | O servidor recusa arquivos acima de **100 MB** (esse limite não aparece na tela) |
| **Quantidade** | A interface **não informa** um limite de quantidade de arquivos por contato |
| **Quem pode usar** | Não existe uma permissão separada de "arquivos": vale o acesso ao contato e à tela onde a pasta é aberta |

> ℹ️ Como o limite de 100 MB é do servidor e não é mostrado na janela, um arquivo muito grande pode ser recusado sem uma mensagem específica de tamanho. Se isso acontecer, reduza o arquivo e envie de novo.

***

## 🧾 Mensagens e erros comuns

| Mensagem | O que significa |
| --- | --- |
| **Arquivo(s) enviado(s) com sucesso!** | O envio terminou |
| **Erro ao enviar arquivo(s)** | Falha no envio; verifique o tamanho e tente de novo |
| **Nenhum arquivo encontrado** | A pasta do contato está vazia |
| **Erro ao carregar arquivos** | Não foi possível listar os arquivos; feche e abra a janela de novo |
| **Descrição atualizada!** | A descrição foi salva |
| **Erro ao salvar descrição** | Falha ao gravar a descrição; tente de novo |
| **Arquivo excluído!** | O arquivo saiu da pasta |
| **Erro ao excluir arquivo** | Falha ao excluir; tente de novo |
| **Arquivo salvo nos arquivos do contato!** | A mídia da conversa foi salva na pasta |
| **Este arquivo já está nos arquivos do contato** | A mídia já havia sido salva |
| **Nenhum contato vinculado a este ticket** | A conversa não tem contato para receber o arquivo |
| **Erro ao salvar arquivo no contato** | Falha ao salvar a mídia da conversa |

***

## ❓ Perguntas frequentes

**Qual a diferença entre "Arquivos do Contato" e "Histórico de Mídias"?**
Os **Arquivos do Contato** são uma pasta montada por você: só entram os arquivos que alguém adicionou ou salvou ali. O **Histórico de Mídias** ([veja aqui](historico-de-midias-por-contato.md)) mostra tudo o que foi trocado na conversa, com filtros por data, fila e responsável.

**O arquivo salvo na pasta some da conversa?**
Não. As duas coisas são independentes: excluir da pasta não apaga a mensagem, e apagar a mensagem não remove o arquivo da pasta.

**Posso editar o nome do arquivo?**
Não pela pasta do contato. É possível apenas **editar a descrição**.

**Posso enviar vários arquivos de uma vez?**
Sim. Use **Adicionar** e selecione mais de um arquivo na mesma escolha.

**Preciso ficar na janela enquanto envia?**
O envio é feito na hora, um arquivo por vez, com o aviso **"Arquivo(s) enviado(s) com sucesso!"** ao final. Em arquivos grandes, aguarde o término antes de fechar.

**Quem pode excluir arquivos?**
Não existe permissão específica de arquivos no sistema. Quem consegue abrir a pasta do contato consegue adicionar, descrever e excluir.

***

## 💡 Dica

Salvar os arquivos importantes no contato evita ter que procurar mensagens antigas. Uma boa prática é **adicionar uma descrição curta** em cada documento (ex.: "Contrato 2026", "Nota fiscal de janeiro") — assim você acha o arquivo só de bater o olho na grade.

***

## 👣 Próximos passos

* [Lista de Contatos](lista-de-contatos.md)
* [Modal de Edição de Contatos](modal-de-edicao-de-contatos.md)
* [Histórico de Mídias por Contato](historico-de-midias-por-contato.md)
