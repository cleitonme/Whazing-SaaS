---
description: >-
  Como usar um WebChat no botão Chamar Suporte do sistema pela tela White Label,
  incluindo o histórico de conversas anteriores do usuário conectado.
---

# 🛟 Canal de Suporte com WebChat (White Label)

No **Painel SaaS → Sistema → White Label** existe o bloco **Canal de Suporte**. Ele define como o botão de suporte do sistema abre o atendimento para os usuários da sua instalação: por um número de **WhatsApp** ou por um **WebChat** próprio, criado em **Cadastros → Canais → Webchat**.

> 👤 **Quem usa esta tela:** o **administrador do SaaS** (dono da instalação). A tela White Label faz parte da licença Premium — veja [Whitelabel](../whitelabel.md).

> 💬 **O que é o WebChat?** É o chat do Whazing para sites. Guia completo: [WebChat — Atendimento pelo seu site](../canais-disponiveis/webchat.md).

***

## 📍 Onde fica

```text
Painel SaaS → Sistema → White Label → Canal de Suporte
```

Ao abrir a tela, o bloco **Canal de Suporte** mostra:

* a chave **Usar WebChat no lugar do WhatsApp**;
* os campos do canal de suporte conforme a opção escolhida;
* o resumo **Preview do script gerado**, quando o WebChat já tem endereço e Widget ID preenchidos.

> 💡 As alterações desta tela são gravadas sozinhas, assim que você muda a opção ou termina de digitar o campo (a tela espera um instante após a digitação). O aviso **"Configuração alterada!"** confirma que a mudança foi salva. O **segredo** é a exceção: ele tem um botão próprio para salvar — veja abaixo.

***

## 🔀 Usar WebChat no lugar do WhatsApp

A chave **Usar WebChat no lugar do WhatsApp** escolhe qual canal o botão **Chamar Suporte** usa:

* **Desligada (padrão):** o bloco mostra o campo **WhatsApp Suporte**. O botão de suporte abre o WhatsApp com o número informado.
* **Ligada:** o campo de WhatsApp some e entram os campos do WebChat. A própria tela avisa: _\"O botão 'Chamar Suporte' está configurado para abrir o WebChat. O número de WhatsApp será ignorado enquanto esta opção estiver ativa.\"_

***

## 🧩 Campos do WebChat

Com **Usar WebChat no lugar do WhatsApp** ligado, você preenche:

| Campo | O que preencher | Como a tela mostra |
| --- | --- | --- |
| **URL do script WebChat (src)** | URL completa do arquivo `webchat.js` do seu sistema. Exemplo da tela: `https://app.seudominio.com/webchat/public/widget.js` | Etiqueta **OK** quando preenchido; **Não definido** quando vazio |
| **Widget ID do WebChat (data-widget-id)** | ID do widget configurado no painel do WebChat (o mesmo **Widget ID** que aparece na aba **Instalação** do widget) | Etiqueta **OK** quando preenchido; **Não definido** quando vazio |
| **Carregar as conversas anteriores do usuário** | Chave para mostrar o histórico de atendimentos anteriores de quem já está conectado ao sistema. Já vem **ligada** na instalação — veja abaixo | Chave liga/desliga |
| **Segredo de identificação do WebChat** | O segredo gerado na tela do WebChat que atende o suporte. Só aparece quando a chave de histórico está ligada | Etiqueta **Configurado** ou **Não definido** |

> 💡 A URL e o Widget ID saem da própria tela do WebChat: no código de instalação aparecem o endereço do `webchat.js` e o `data-widget-id`. Use os valores do **mesmo widget** que vai atender o suporte.

### 👀 Preview do script gerado

Quando **URL do script WebChat (src)** e **Widget ID do WebChat (data-widget-id)** estão preenchidos, aparece a seção recolhível **Preview do script gerado**. Ela mostra o código que o sistema usa para carregar o WebChat, no formato:

```html
<script src="https://seu-dominio.com/webchat.js"
  data-widget-id="seu-widget-id"></script>
```

> ℹ️ O preview usa os valores que estão nos campos. Se os dois estiverem preenchidos, o botão de suporte passa a usar o WebChat. Se faltar a URL ou o Widget ID, o sistema entende que o WebChat não está pronto e segue com o WhatsApp, se houver número configurado.

***

## 🪪 Carregar as conversas anteriores do usuário

A chave **Carregar as conversas anteriores do usuário** faz o botão de suporte abrir o WebChat já reconhecendo quem são os usuários conectados ao sistema.

**O que a tela explica:** _\"Quem já estiver conectado ao sistema vê o histórico dos atendimentos anteriores ao abrir o suporte, inclusive em outro navegador. Em páginas públicas, como login e cadastro, isso nunca acontece. Para funcionar, cole abaixo o segredo gerado na tela do WebChat que atende.\"_

Em palavras simples:

* Quem está **logado no sistema** e clica no suporte vê as conversas anteriores dele com o suporte, mesmo que esteja em outro navegador.
* Para isso funcionar, o sistema precisa de um **segredo** combinado com o WebChat que atende o suporte — o mesmo segredo gerado na tela desse widget.
* Sem segredo configurado, ou com a chave desligada, o suporte abre normalmente pelo WebChat, só que sem o histórico anterior.
* Nas telas públicas de **login** e **cadastro** o histórico **nunca** é carregado, mesmo com a opção ligada.

### 🔑 Como gerar e salvar o segredo

1. No sistema, abra a tela do canal **Webchat** que vai atender o suporte e vá até a aba **Comportamento**.
2. No bloco **Histórico para usuários já identificados**, clique em **Gerar segredo** (ou **Gerar novo segredo**, se já existir um).
3. Copie o segredo na hora: ele aparece **uma única vez** e não é mostrado de novo. **Gerar novo segredo invalida o anterior** — os tokens assinados com o segredo antigo param de valer.
4. Volte em **Painel SaaS → Sistema → White Label → Canal de Suporte**.
5. Com **Carregar as conversas anteriores do usuário** ligada, cole o segredo no campo **Segredo de identificação do WebChat**.
6. Clique no botão de salvar (ícone de disquete ao lado do campo, com a dica **Salvar segredo**) ou pressione **Enter**. O campo é apagado e a etiqueta muda para **Configurado**. O aviso **"Configuração alterada!"** confirma a gravação.

> ⚠️ O segredo **não é exibido depois de salvo**. Para trocar, gere outro segredo na tela do WebChat e cole o novo aqui. Se você digitar um segredo e sair da tela sem clicar em salvar (ou sem pressionar Enter), ele não é gravado — os demais campos e a chave de histórico são salvos sozinhos.

### 🔄 Como o histórico chega ao WebChat

Quando um usuário conectado abre o suporte, o sistema:

1. monta um **token de identidade assinado** para aquele usuário, usando o segredo configurado;
2. entrega esse token ao WebChat na abertura do chat;
3. o WebChat confere a assinatura, o prazo e se o token pertence a este widget.

Se estiver tudo certo, a pessoa é reconhecida e vê as conversas anteriores dela. Se o token estiver ausente, inválido ou vencido, o suporte abre normalmente, sem histórico e sem mensagem de erro.

**O que aparece no histórico:** as mensagens dos atendimentos anteriores do mesmo contato no canal WebChat usado pelo suporte. Ao abrir a conversa, o widget busca a primeira página de mensagens (até **50**, as mais recentes). Anotações internas e mensagens apagadas não aparecem.

**Detalhes de segurança (confirmados no código):**

* O token é **curto**: vale **5 minutos** e é pedido de novo a cada abertura do suporte. Ele não fica guardado entre uma abertura e outra.
* O token é **por usuário**: cada pessoa do sistema recebe um token com o próprio identificador; duas pessoas da mesma empresa não compartilham o histórico.
* O identificador usado no token sai do **usuário da sessão** no servidor — nada enviado pelo navegador escolhe quem é a pessoa.
* O **segredo** fica apenas no servidor: não é exibido de novo pela tela e não vai para o navegador.
* Em telas públicas (login e cadastro), o sistema **não pede token** e abre o WebChat como visitante anônimo.

> ⚠️ **Use o histórico apenas em locais autenticados.** O token dá acesso às conversas anteriores daquele usuário. Não exponha o segredo e não use o recurso em páginas abertas ou sem login.

***

## 🪜 Passo a passo completo

1. Crie o canal **Webchat** que vai atender o suporte, se ainda não existir: **Cadastros → Canais → Adicionar Canal → Webchat**.
2. Configure e salve o widget (abas **Configuração**, **Aparência** e **Comportamento**) e deixe **Widget Ativo** ligado.
3. Na aba **Instalação** do widget, copie o endereço do script (`webchat.js`) e o **Widget ID**.
4. No **Painel SaaS**, abra **Sistema → White Label** e localize o bloco **Canal de Suporte**.
5. Ligue **Usar WebChat no lugar do WhatsApp**.
6. Preencha **URL do script WebChat (src)** e **Widget ID do WebChat (data-widget-id)**. Confira as etiquetas **OK** e o **Preview do script gerado**.
7. Se quiser o histórico de conversas anteriores: na aba **Comportamento** do widget, clique em **Gerar segredo**, copie o valor e cole em **Segredo de identificação do WebChat** na tela White Label. Salve pelo botão de disquete ou com **Enter** e confira a etiqueta **Configurado**.
8. Confirme que **Carregar as conversas anteriores do usuário** está ligada.
9. Entre com um usuário comum, clique no botão de suporte e confira se o WebChat abre.

> ✅ Deu certo quando o botão de suporte abre o WebChat e, com o histórico configurado, o usuário conectado vê as conversas anteriores dele.

***

## 🆘 Problemas comuns

### O botão de suporte abre o WhatsApp em vez do WebChat

Confira, nesta ordem:

1. A chave **Usar WebChat no lugar do WhatsApp** está **ligada**?
2. **URL do script WebChat (src)** e **Widget ID do WebChat (data-widget-id)** estão preenchidos com as etiquetas **OK**?
3. O **Widget ID** é de um widget salvo e com **Widget Ativo** ligado?

Se faltar a URL ou o Widget ID, o sistema continua usando o WhatsApp, se houver número configurado. Se o script do WebChat não carregar, o botão também tenta abrir o WhatsApp como alternativa.

### O histórico de conversas anteriores não aparece

Confira:

* a chave **Carregar as conversas anteriores do usuário** está ligada?
* a etiqueta do campo **Segredo de identificação do WebChat** está **Configurado**?
* o segredo colado é o segredo **atual** do widget que atende o suporte? Se você gerou um **novo segredo** na tela do WebChat, o anterior deixa de valer: copie o novo e salve aqui;
* o **Widget ID** preenchido é o mesmo widget em que o segredo foi gerado?
* a pessoa está **conectada ao sistema**? Nas telas de login e cadastro o histórico nunca é carregado;
* depois de colar o segredo, você clicou no botão de salvar ou pressionou **Enter**? Sem isso, o segredo não é gravado.

### O segredo não aparece mais na tela do WebChat

É o comportamento esperado: o segredo é mostrado **uma única vez**, na hora de gerar. Se você perdeu, clique em **Gerar novo segredo** na tela do WebChat, copie o novo e cole de novo em **Segredo de identificação do WebChat**. O segredo antigo para de funcionar.

### O campo do segredo fica vazio depois de salvar

É normal: o sistema não devolve o segredo salvo. O campo fica em branco e a etiqueta **Configurado** mostra que já existe um segredo gravado. Para trocar, digite um novo e salve.

***

## ❓ Perguntas frequentes

#### Preciso de um canal Webchat separado só para o suporte?

Não é obrigatório, mas o recomendado é usar um Webchat próprio para o suporte e apontar a tela White Label para esse widget. Assim o atendimento interno fica separado dos chats dos sites dos seus clientes.

#### Posso usar o mesmo WebChat do site no botão de suporte?

Sim, basta preencher a URL do script e o Widget ID desse widget. Nesse caso, os atendimentos do suporte caem no mesmo canal do site.

#### O que acontece se eu desligar "Carregar as conversas anteriores do usuário"?

O botão de suporte continua abrindo o WebChat, mas ninguém recebe o histórico de conversas anteriores. O segredo salvo continua guardado para quando você ligar de novo.

#### Preciso gerar o segredo na tela White Label?

Não. O segredo é gerado na tela do canal **Webchat**, na aba **Comportamento** (bloco **Histórico para usuários já identificados**). Na tela White Label você apenas cola e salva o segredo.

#### Trocar o segredo derruba o histórico de todos?

Sim. Ao gerar um novo segredo na tela do WebChat, o anterior deixa de valer. Atualize o novo segredo em **Segredo de identificação do WebChat** para o histórico voltar a funcionar.

***

## 📚 Veja também

* [💬 WebChat — Atendimento pelo seu site](../canais-disponiveis/webchat.md) — configuração do widget, abas, instalação e histórico para usuários identificados
* [Whitelabel](../whitelabel.md) — personalização da marca e onde fica a tela White Label
* [Canais Disponíveis](../canais-disponiveis/canais-disponiveis.md) — como liberar o Webchat no SaaS e nos planos
