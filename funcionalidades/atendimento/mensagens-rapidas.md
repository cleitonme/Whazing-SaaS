---
description: >-
  Como cadastrar mensagens rápidas, com os novos formatos (localização, botão
  com link, pedir localização e contato) e vários arquivos no mesmo atalho.
---

# Mensagens Rápidas

As **Mensagens Rápidas** são respostas prontas que a equipe cadastra para usar durante o atendimento com poucos cliques. Também são chamadas de **respostas rápidas**.

Nesta página você aprende a **cadastrar** essas mensagens e conhece os formatos disponíveis. Para saber como usar no dia a dia, veja [Mensagens rápidas no atendimento](tela-atendimento.md#mensagens-rápidas-respostas-prontas).

> 💡 **Antes de começar:** os formatos especiais (localização, botão com link, pedir localização e contato) só aparecem para escolher quando a empresa tem pelo menos um **canal compatível**. Você não precisa configurar nada no canal: o sistema confere os canais já cadastrados.

***

## 📍 Onde encontrar

1. No menu lateral, acesse **Cadastros → Mensagens Rápidas**.
2. A tela lista as mensagens já cadastradas, com **busca** para encontrar rapidamente uma mensagem.
3. Para criar uma nova, use o botão de adicionar. Para mudar ou apagar, use as ações de cada linha.

> 👤 **Quem pode cadastrar:** depende da permissão do seu perfil de usuário. Se a opção não aparecer para você, fale com o administrador da empresa.

***

## 📝 Campos da mensagem rápida

Ao criar ou editar uma mensagem rápida, você preenche:

| Campo | Para que serve |
| --- | --- |
| **Chave** | É o atalho que o atendente digita depois de **/**. Use uma palavra curta e fácil de lembrar, sem espaços (ex.: `endereco`, `pix`, `catalogo`). |
| **Tipo de mensagem** | Define o que a mensagem envia: texto com arquivo, localização, botão com link, pedir localização, contato, botões, lista de opções ou PIX. Veja abaixo. |
| **Mensagem** | É o texto que o cliente recebe (ou o texto principal do formato escolhido). |
| **Cor** | Cor da etiqueta que aparece acima do campo de mensagem e na lista do atalho **/**. |
| **Mostrar nos favoritos** | Quando ligada, a mensagem aparece na barra de etiquetas acima do campo (para quem usa a barra de respostas rápidas). |
| **Filas** | Opcional. Escolha as filas em que a mensagem pode ser usada. Sem fila marcada, ela aparece em todas as conversas. Com fila marcada, aparece só nas conversas dessas filas. |

> 💡 **Vários arquivos na mesma mensagem:** em mensagens de texto você pode anexar **até 10 arquivos** (imagens, vídeos, áudios e documentos). Cada arquivo pode ter sua própria legenda, e você pode mudar a ordem de envio com os botões de subir e descer. O texto do campo **Mensagem** vira a **legenda do primeiro arquivo**. Arquivos de áudio são sempre enviados sem legenda. Se o canal não aceitar a legenda de algum arquivo, a própria tela avisa antes de você salvar.

***

## 🧩 Tipos de mensagem

Cada tipo mostra campos próprios e a frase **“Funciona em: ...”** com os canais que entregam aquele formato. Se a empresa não tiver nenhum canal compatível, a opção aparece com um aviso e a mensagem **não vai aparecer no chat** até existir um canal compatível.

> ⚠️ O formato **não** é convertido em outro automaticamente. Por exemplo: uma mensagem de **Botão com link** criada para o WhatsApp Oficial não aparece em conversas da Wuzapi, porque a Wuzapi não entrega esse formato.

### 💬 Texto e arquivo

O tipo padrão, que funciona em **todos os canais**. Nos canais que não enviam arquivos (como SMS), vai só o texto.

* **Como usar:** escreva a mensagem e, se quiser, anexe até 10 arquivos (cada um com legenda própria). O texto vira a legenda do primeiro arquivo.
* **O que esperar:** ao escolher no chat com **um arquivo**, o texto e a prévia do arquivo aparecem no campo para revisar; sem arquivo, só o texto entra no campo. Com **dois ou mais arquivos**, abre uma janela de prévia para conferir tudo antes de enviar.

### 📍 Localização

Envia um **ponto marcado no mapa** (com nome e endereço opcional).

* **Campos:** **Nome do local**, **Endereço** e o ponto no mapa (ou as coordenadas). O endereço é só um texto que acompanha o local; ele não muda o ponto marcado.
* **O que o cliente vê:** um cartão de localização que abre no mapa ao tocar.
* **Funciona em:** WhatsApp Oficial (WABA), WhatsApp via Hub, WhatsApp Plus, Wuzapi e Telegram.

### 🔗 Botão com link

Envia uma mensagem com **um botão** que abre um site.

* **Campos:** **Texto da mensagem**, **Rodapé (opcional)**, **Texto do botão** (até 20 caracteres, ex.: “Ver catálogo”) e **Endereço do link** (começando com `http://` ou `https://`).
* **O que o cliente vê:** o texto e um botão clicável que abre o link no navegador.
* **Funciona em:** WhatsApp Oficial (WABA), WhatsApp via Hub e WhatsApp Plus.

### 🎯 Pedir localização

Pede que o **cliente compartilhe onde está**.

* **Campos:** **Texto do pedido** (ex.: “Pode nos enviar sua localização para calcularmos a entrega?”).
* **O que o cliente vê:** sua mensagem com um botão para enviar a localização atual.
* **Funciona em:** WhatsApp Oficial (WABA), WhatsApp via Hub e WhatsApp Plus.

### 👤 Contato

Envia um **cartão de contato** com nome e telefone.

* **Campos:** **Nome do contato** e **Telefone** (somente números, com país e DDD — ex.: `5511999998888`).
* **O que o cliente vê:** um cartão com o nome e o número, que ele pode salvar ou chamar no WhatsApp.
* **Funciona em:** WhatsApp Oficial (WABA), WhatsApp Plus e Wuzapi.

### 🔘 Botões de resposta

Envia um texto com **até 3 botões** que o cliente toca para responder.

* **Campos:** **Título (opcional)**, **Texto da mensagem** e os botões (**Adicionar botão** / **Texto do botão**).
* **O que o cliente vê:** a mensagem e os botões; ao tocar em um, o texto do botão volta para a conversa.
* **Funciona em:** WhatsApp Oficial (WABA), WhatsApp via Hub, WhatsApp Plus, Instagram, Facebook e Telegram.

### ⚡ Botões de copiar, ligar e link

Botões que fazem uma ação: **copiar um texto**, **ligar para um número** ou **abrir um site**.

* **Campos:** **Texto da mensagem**, **Rodapé (opcional)** e, para cada botão, **O que o botão faz**, **Texto do botão** e o dado da ação (texto a copiar, telefone ou link).
* **Funciona em:** somente **WhatsApp Plus**.

### 📋 Lista de opções

Um menu com grupos e **até 10 opções no total**.

* **Campos:** **Título (opcional)**, **Texto da mensagem**, **Texto do botão que abre a lista**, **Rodapé (opcional)** e os **grupos** com suas **opções** (nome e descrição opcional).
* **O que o cliente vê:** a mensagem com um botão que abre a lista de opções.
* **Funciona em:** WhatsApp Oficial (WABA), WhatsApp via Hub e WhatsApp Plus.

### 💠 Chave Pix (sem valor)

Envia um botão com a **chave Pix cadastrada**, sem valor definido.

* **Campos:** escolher uma **chave Pix** já cadastrada no sistema.
* **Funciona em:** WhatsApp Plus e Wuzapi.

### 💰 Pix com valor

Envia uma **cobrança Pix** com chave e valor já definidos (útil para mensalidade, taxa, plano).

* **Campos:** **chave Pix**, **valor** e informações extras opcionais (texto, título, rodapé, nome do item).
* **Funciona em:** WhatsApp Oficial (WABA) e WhatsApp Plus.

***

## Em quais canais cada tipo funciona

| Tipo | WABA | Hub WhatsApp | WhatsApp Plus | Wuzapi | Telegram | Instagram / Facebook |
| --- | --- | --- | --- | --- | --- | --- |
| Texto e arquivo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Localização | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Botão com link | ✅ | ✅ | ✅ | — | — | — |
| Pedir localização | ✅ | ✅ | ✅ | — | — | — |
| Contato | ✅ | — | ✅ | ✅ | — | — |
| Botões de resposta | ✅ | ✅ | ✅ | — | ✅ | ✅ |
| Botões de copiar, ligar e link | — | — | ✅ | — | — | — |
| Lista de opções | ✅ | ✅ | ✅ | — | — | — |
| Chave Pix (sem valor) | — | — | ✅ | ✅ | — | — |
| Pix com valor | ✅ | — | ✅ | — | — | — |

> 💡 **WABA** e **Hub WhatsApp** são os canais de **API oficial**. **WhatsApp Plus** e **Wuzapi** são APIs **não oficiais**. Cada formato só aparece no cadastro se a empresa tiver pelo menos um dos canais da linha; e só aparece no chat quando a conversa é desse tipo de canal.
>
> 📄 Para usar as mensagens no dia a dia, veja [Tela Atendimento](tela-atendimento.md#mensagens-rápidas-respostas-prontas). Para configurar grupos, veja [Liberar Grupos WhatsApp](../whatsapp/liberar_grupos_whatsapp.md).

***

## ❓ Dúvidas comuns

**Criei uma mensagem rápida, mas ela não aparece para escolher no chat.**
Confira se o **canal da conversa** está na tabela de compatibilidade, se a mensagem está vinculada a uma **fila** diferente da fila da conversa e se o canal permite aquele formato.

**O tipo que quero não aparece na janela de cadastro.**
Esse tipo só é oferecido quando a empresa tem um canal compatível cadastrado. Se a opção aparece com aviso de formato sem canal compatível, ela não vai funcionar no chat até você conectar um canal compatível.

**Posso mandar vários arquivos em uma mensagem rápida?**
Sim, até **10 arquivos** no tipo **Texto e arquivo**. Com dois ou mais, o atendente confere uma prévia antes do envio.

**A legenda do segundo arquivo também é enviada?**
Cada arquivo pode ter sua própria legenda no cadastro. O texto do campo **Mensagem** é a legenda do primeiro arquivo. Áudios não levam legenda em nenhum canal. Se o canal não entregar a legenda de um arquivo, a tela avisa (a legenda pode ser descartada ou chegar em uma segunda mensagem, conforme o canal).
