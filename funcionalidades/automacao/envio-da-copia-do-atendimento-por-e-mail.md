# Envio da Cópia do Atendimento por E-mail

> **Disponível a partir da versão 3.0**
>
> O sistema permite enviar automaticamente uma **cópia da conversa por e-mail** para o cliente quando um atendimento for encerrado.
>
> Dessa forma, o cliente recebe por e-mail o histórico do atendimento realizado, com as informações que a sua empresa escolher incluir.

***

## 📌 O que é o Envio da Cópia do Atendimento?

Quando um atendimento é finalizado, o sistema pode enviar automaticamente uma cópia da conversa para o **e-mail cadastrado no contato**.

O envio é feito por um **canal de e-mail configurado no sistema** — ou seja, o e-mail sai do endereço da sua empresa, e não de um endereço genérico da plataforma.

A configuração é feita **por canal**: você escolhe, por exemplo, que o WhatsApp do time comercial envia a cópia, e o do time de suporte não.

### Exemplo

Um cliente entra em contato pelo WhatsApp e conversa com um atendente.

Depois que o atendimento é encerrado:

**Atendimento encerrado**\
⬇️\
**Sistema gera a cópia da conversa**\
⬇️\
**Sistema envia o e-mail para o cliente**\
⬇️\
**Cliente recebe o histórico do atendimento**

***

## 📍 Onde encontrar

No menu do sistema, acesse:

**Configurações → Configurações de Atendimento → Envio da Cópia do Atendimento**

> 💡 A área de Configurações é acessada por usuários com perfil de **administrador** ou **supervisor**.

***

## 🖼️ Como a tela está organizada

A página é montada de cima para baixo, e cada bloco só aparece quando é necessário:

1. **Card de explicação** — um resumo do que a funcionalidade faz.
2. **Card de requisitos** — aparece somente quando algo impede o uso (sem canal de e-mail ativo, plano sem suporte a e-mail ou limite de canais atingido).
3. **Card "Selecione o Canal"** — onde você escolhe para qual canal a configuração vale.
4. **Card de configurações** — só aparece depois que um canal está selecionado e os requisitos estão atendidos. É aqui que ficam o envio automático, o canal de e-mail, os toggles, a assinatura e os modelos.
5. **Botões de ação** — **Salvar Configuração** e **Copiar para outros canais**.

> ⚠️ Se nenhum canal compatível existir na conta, a página mostra apenas o aviso **"Nenhum canal compatível com o envio da cópia do atendimento foi encontrado."** Nesse caso, cadastre um canal de WhatsApp, Instagram, Facebook, Messenger, TikTok, WebChat, WhatsApp Oficial (WABA) ou Telegram.

***

## 1️⃣ Selecionar o canal

No card **Selecione o Canal**, escolha no campo **Canal** onde a configuração será aplicada.

A lista mostra apenas os canais que aceitam esse recurso: **WhatsApp Baileys**, **WhatsApp Plus**, **WhatsApp WuzAPI**, **WhatsApp Hub**, **Instagram**, **Facebook**, **Messenger**, **TikTok**, **WebChat**, **WhatsApp Oficial (WABA)** e **Telegram**.

Ao lado do nome do canal aparece o tipo dele entre parênteses — por exemplo:

> Comercial (WhatsApp Plus)

Canais do tipo **E-mail** e **SMS** não aparecem nessa lista, porque são usados para outra finalidade (o canal de e-mail, por exemplo, é o remetente da cópia, escolhido mais abaixo).

Cada canal guarda a sua própria configuração. Ao trocar o canal no seletor, os campos passam a mostrar os valores daquele canal.

***

## 2️⃣ Requisitos para liberar as configurações

Antes de mostrar os campos, o sistema verifica três coisas. Se alguma falhar, aparece um card explicando o problema no lugar das configurações:

| Situação | O que a tela mostra | O que fazer |
| --- | --- | --- |
| Nenhum canal de e-mail ativo na conta | **"Nenhum canal de e-mail encontrado"** e o texto "Para utilizar esta funcionalidade é necessário possuir pelo menos um canal de e-mail configurado." | Use o botão **Configurar Canal de E-mail** para ir até a tela de canais e cadastrar/ativar um canal do tipo E-mail |
| Plano sem suporte a canais de e-mail | **"Seu plano atual não possui suporte para canais de e-mail."** | Use o botão **Entrar em contato com o suporte** para contratar o recurso |
| Limite de canais do plano atingido | **"Você atingiu o limite de canais disponíveis em seu plano."** | Use o botão **Entrar em contato com o suporte** para aumentar o limite |

Enquanto um desses avisos estiver na tela, os campos de configuração não aparecem e o botão **Salvar Configuração** fica desabilitado.

***

## 3️⃣ Ativar o envio automático

No card de configurações, ligue o interruptor **Ativar envio automático**.

A descrição da opção, na própria tela, é:

> Enviar a conversa para o e-mail informado pelo cliente quando o atendimento for encerrado

Com o interruptor desligado, nada é enviado — mesmo que todo o restante esteja preenchido.

Com ele ligado, os demais campos aparecem logo abaixo: canal de e-mail, nome do remetente, resposta, idioma, opções de inclusão, assinatura e modelos de e-mail.

#### ⚠️ Importante

O cliente precisa ter um **e-mail cadastrado no contato** para que o envio aconteça. Sem e-mail no cadastro, não existe para onde enviar a cópia.

***

## 4️⃣ Canal de E-mail

No campo **Canal de E-mail**, escolha qual canal de e-mail será o **remetente** da cópia.

A dica abaixo do campo diz: "Canal usado para enviar a cópia do atendimento".

A lista mostra somente os canais do tipo **E-mail** que estão **ativos** na conta, identificados pelo alias de e-mail ou pelo nome do canal.

Se não houver nenhum canal de e-mail ativo, aparece em vermelho o aviso:

> Nenhum canal de e-mail ativo cadastrado — cadastre um canal do tipo E-mail antes de continuar.

O campo pode ser limpo com o "x" do próprio seletor. Nesse caso, a cópia não tem remetente definido — por isso, configure-o antes de ativar o envio.

***

## 5️⃣ Nome do remetente

O campo **Nome do remetente (opcional)** define o nome que aparece para o cliente como quem enviou o e-mail.

Por exemplo:

> **Equipe de Atendimento**

ou:

> **Empresa Exemplo**

#### 💡 Dica

Use o nome comercial da empresa ou um nome que deixe claro que o e-mail faz parte do atendimento. Isso reduz a chance de o cliente achar que é propaganda.

***

## 6️⃣ Responder para / Reply-To

O campo **Responder para / Reply-To (opcional)** define para qual endereço vão as respostas do cliente quando ele clicar em **Responder**.

Exemplo: a cópia pode sair de **atendimento@empresa.com.br**, mas as respostas serem direcionadas para **suporte@empresa.com.br**.

Assim, o cliente recebe de um endereço e a conversa continua no endereço que a equipe realmente acompanha.

***

## 7️⃣ Idioma padrão do e-mail

O campo **Idioma padrão do e-mail** define o idioma do modelo usado na cópia. As opções são:

* **Português**
* **English**
* **Español**

Cada idioma tem o seu próprio modelo de e-mail, com assunto e conteúdo separados (veja a seção **Modelos de E-mail**, mais abaixo). O idioma escolhido aqui indica qual desses modelos é o padrão para os envios desse canal.

***

## 8️⃣ Informações que podem ser incluídas

Logo após o idioma há uma lista de interruptores. Cada um decide se uma informação aparece na cópia enviada ao cliente.

| Opção | Quando ligada | Quando desligada |
| --- | --- | --- |
| **Incluir data e hora** | Mostra data e horário das mensagens no histórico | O histórico fica sem data e hora |
| **Incluir nome do atendente** | Mostra o nome de quem atendeu | O nome do atendente não aparece |
| **Incluir departamento/fila** | Mostra o departamento ou a fila do atendimento | Essa informação não aparece |
| **Incluir protocolo** | Inclui o número de protocolo do atendimento | O protocolo não aparece |
| **Incluir arquivos enviados** | Inclui os arquivos enviados no atendimento, quando o conteúdo estiver disponível para envio | Os arquivos não são incluídos |
| **Incluir anotações internas** | Envia também as anotações internas do atendimento | As anotações internas não são enviadas |
| **Anexar PDF da conversa** | Anexa ao e-mail um PDF com o histórico da conversa | O e-mail vai apenas com o conteúdo no corpo |

#### 📅 Incluir data e hora

Mostra a data e o horário de cada mensagem no histórico.

#### 👤 Incluir nome do atendente

Mostra qual atendente participou do atendimento.

#### 🏢 Incluir departamento/fila

Mostra o departamento ou a fila relacionado ao atendimento.

#### 🔢 Incluir protocolo

Inclui o número de protocolo. É útil para o cliente citar esse número em um contato futuro e para a equipe localizar o atendimento no sistema.

#### 📎 Incluir arquivos enviados

Inclui os arquivos trocados durante o atendimento, conforme a disponibilidade do conteúdo para envio.

***

## 9️⃣ Incluir anotações internas

> ⚠️ **Esta opção vem desligada por padrão.** A partir da versão **3.2.1**, as anotações internas deixaram de ser incluídas nas cópias enviadas por e-mail. A inclusão só acontece se você ligar esta opção manualmente.

O interruptor **Incluir anotações internas** aparece em vermelho para chamar atenção, e o próprio sistema explica o efeito:

> As anotações internas do atendimento serão enviadas ao cliente, no corpo do e-mail e no PDF. Mantenha desligado se elas contiverem informação confidencial.

Ou seja: ao ligar, as anotações deixam de ser conteúdo só da equipe e passam a ser visíveis para o cliente, tanto no texto do e-mail quanto no PDF anexado (se o PDF estiver ativado).

Esse padrão vale inclusive para canais antigos, que foram criados antes da existência dessa opção: sem um valor salvo, o sistema considera **desligado**.

### Como ligar a inclusão das anotações

1. Em **Configurações → Configurações de Atendimento → Envio da Cópia do Atendimento**, escolha o **Canal** desejado.
2. Confirme que **Ativar envio automático** está ligado (as opções só aparecem com o envio ativado).
3. Localize o interruptor **Incluir anotações internas** e ligue-o.
4. Leia o aviso em vermelho e confirme que as anotações daquele atendimento podem ser vistas pelo cliente.
5. Clique em **Salvar Configuração** para gravar a mudança.

> 💡 Para voltar ao comportamento seguro, desligue o interruptor e salve novamente.

***

## 🔟 Anexar PDF da conversa

O interruptor **Anexar PDF da conversa** faz o sistema gerar um arquivo PDF com o histórico da conversa e anexá-lo ao e-mail.

A dica da própria opção informa o que acontece em caso de problema na geração:

> Anexa ao e-mail um PDF com o histórico da conversa. Se a geração falhar, o e-mail é enviado sem o anexo.

Ou seja: a falha no PDF não impede o cliente de receber a cópia — ele recebe o e-mail sem o arquivo.

Essa opção também interfere no envio das anotações internas: com ela ligada, as anotações (se habilitadas) vão **no corpo do e-mail e no PDF**.

***

## 1️⃣1️⃣ Enviar apenas se existir troca de mensagens

O interruptor **Enviar apenas se existir troca de mensagens** evita o envio de cópias de atendimentos encerrados sem conversa.

Quando ligado, o sistema só envia a cópia se o atendimento tiver troca de mensagens. Quando desligado, a cópia pode ser enviada mesmo em atendimentos sem conversa.

#### 💡 Recomendação

Para a maioria das empresas, vale manter essa opção ligada, para não encher a caixa de entrada do cliente com e-mails vazios.

***

## 1️⃣2️⃣ Enviar apenas uma vez

O interruptor **Enviar apenas uma vez** evita cópias repetidas do mesmo atendimento.

Quando ligado, a cópia daquele atendimento é enviada uma única vez. Quando desligado, o sistema não faz esse controle e o mesmo atendimento pode gerar mais de um e-mail.

#### 💡 Recomendação

Manter ligado é o mais indicado, para o cliente não receber e-mails duplicados.

***

## 1️⃣3️⃣ Assinatura da empresa

Ligue **Incluir assinatura da empresa (opcional)** para acrescentar uma assinatura ao final do e-mail.

Ao ligar, aparece o campo **Texto da assinatura**, com a dica "Aparece no final do e-mail." Escreva ali o texto que deve ser repetido em todas as cópias, por exemplo:

> Atenciosamente,\
> **Equipe de Atendimento**\
> Empresa Exemplo

O campo só aparece com o interruptor ligado. Se você desligar depois, o texto continua guardado, mas deixa de ser enviado.

***

## 1️⃣4️⃣ Salvar a configuração

Depois de ajustar os campos, clique em **Salvar Configuração**.

* O botão fica **desabilitado** enquanto não houver alteração. Se passar o mouse, aparece a dica **"Não há alterações para salvar"**.
* Também fica desabilitado se nenhum canal estiver selecionado ou se algum requisito estiver pendente.
* Ao salvar com sucesso, aparece a mensagem **"Configuração salva com sucesso!"**.
* Se algo falhar, aparece **"Erro ao salvar a configuração."**

> ⚠️ **Atenção:** os **modelos de e-mail** têm um botão próprio, **Salvar modelos**. O botão **Salvar Configuração** não grava as alterações de assunto e conteúdo — veja a próxima seção.

***

## 1️⃣5️⃣ Copiar para outros canais

O botão **Copiar para outros canais** replica a configuração de cópia do atendimento de um canal para outros canais compatíveis, sem precisar repetir tudo manualmente.

Ele fica **desabilitado** quando existe apenas um canal compatível na conta (não haveria para onde copiar).

Ao clicar, abre a janela **Copiar configuração para outros canais**, com:

* A descrição "Selecione os canais que devem receber a mesma configuração de envio da cópia do atendimento."
* O aviso: "A cópia afeta apenas as configurações de envio da cópia do atendimento. Demais configurações do canal não serão alteradas. Canais novos criados futuramente não herdarão esta configuração automaticamente."
* A opção **Selecionar todos os canais compatíveis**.
* A lista de canais compatíveis, com o canal de origem marcado como **Canal atual** e bloqueado para seleção.
* Os botões **Cancelar** e **Copiar**.

Ao concluir, o sistema informa o resultado:

* **"Configuração copiada para X canal(is) com sucesso!"** quando todos funcionam.
* **"Copiado para X canal(is), mas Y falharam."** quando parte funciona e parte não.
* **"Não foi possível copiar a configuração para os canais selecionados."** quando nada é copiado.

> 💡 A cópia acontece na hora, apenas para os canais marcados. Canais criados depois não recebem a configuração sozinhos.

***

## 📧 Modelos de E-mail

A seção **Modelos de E-mail** define o que o cliente lê no e-mail: assunto, textos, blocos e organização do conteúdo.

Há **três modelos independentes**, um por idioma, em abas:

* **Português**
* **English**
* **Español**

Cada aba tem o seu assunto e o seu conteúdo. O idioma escolhido em **Idioma padrão do e-mail** indica qual modelo é o padrão nos envios.

> ⚠️ O botão **Salvar modelos** grava os três idiomas de uma vez. Se você alterar o assunto ou o conteúdo e não clicar nele, as alterações não são gravadas — mesmo que você clique em **Salvar Configuração**.

### ✍️ Assunto do e-mail

O campo **Assunto do e-mail** define o texto que aparece na caixa de entrada do cliente.

Exemplo:

> **Cópia do seu atendimento**

Ao lado do campo há um botão com o ícone de variáveis. Ele abre a lista de variáveis disponíveis; ao clicar em uma delas, o código correspondente é inserido no final do assunto.

Por exemplo:

> Atendimento {{ticket\_number}} - {{company}}

### 🧱 Editor de blocos

O conteúdo é montado com **blocos**, como peças de Lego. À esquerda fica a lista **Blocos**; ao clicar em um deles, ele é adicionado ao final do e-mail.

Os blocos disponíveis são:

| Bloco | Para que serve |
| --- | --- |
| **Cabeçalho** | Área do topo, com logo e alinhamento |
| **Texto** | Parágrafos do e-mail, com conteúdo em HTML |
| **Imagem** | Imagem por URL, com texto alternativo e link opcional |
| **Botão** | Botão clicável, com texto, link de destino e cor |
| **Colunas** | Divide o conteúdo em colunas de texto |
| **Divisor** | Uma linha divisória |
| **Espaçador** | Espaço em branco, com altura em pixels |
| **Rodapé** | Área final do e-mail |

Cada bloco tem uma barra de ferramentas própria, com:

* **Seta para cima** e **seta para baixo** — mudam a ordem do bloco (a primeira e a última ficam desabilitadas nos extremos).
* **Lixeira** — remove o bloco.

No bloco de **Texto** (e no de **Rodapé**), o campo é **Conteúdo (HTML permitido, use {{variavel}})**: você pode escrever HTML simples e usar variáveis, que serão trocadas pelas informações reais na hora do envio.

### 🧩 HTML no conteúdo

O campo de conteúdo aceita HTML. Isso permite montar e-mails mais organizados, com:

* Parágrafos
* Negrito
* Quebras de linha
* Títulos
* Estruturas personalizadas

Por exemplo:

```html
<p>Olá <strong>{{contact_name}}</strong></p>

<p>Segue abaixo uma cópia do atendimento realizado.</p>

<p>{{conversation}}</p>

<p>Caso possua dúvidas, basta responder este e-mail.</p>
```

> 💡 **Para quem não conhece HTML:** não é necessário saber programar. Você pode manter o modelo padrão e alterar apenas os textos dentro das tags, ou usar o bloco de texto como texto comum.

***

## 🔤 Variáveis

As variáveis são "espaços reservados" que o sistema troca pelas informações reais do atendimento no momento do envio.

A própria tela mostra a lista de variáveis, com estes nomes:

| Variável | Informação |
| --- | --- |
| `{{contact_name}}` | Nome do contato |
| `{{ticket_number}}` | Número do ticket |
| `{{company}}` | Empresa |
| `{{agent}}` | Atendente |
| `{{date}}` | Data |
| `{{time}}` | Hora |
| `{{conversation}}` | Conversa (resumo do atendimento) |
| `{{protocol}}` | Protocolo |
| `{{queue}}` | Fila |
| `{{department}}` | Departamento |

#### Exemplo

Se você escrever:

`Olá {{contact_name}}`

o cliente recebe, por exemplo:

> Olá Maria Souza

> 💡 Na **Pré-visualização**, as variáveis aparecem com dados de exemplo (nome, ticket, empresa, atendente, data, protocolo, fila e departamento fictícios) para você conferir o formato antes de salvar.

***

## 👀 Pré-visualização

Abaixo do editor, a área **Pré-visualização** mostra como o e-mail ficará, já com as variáveis substituídas por dados de exemplo.

Antes de salvar os modelos, confira:

* Assunto
* Nome do contato
* A conversa
* Nome do atendente
* Protocolo
* Data e horário
* Assinatura
* Organização dos blocos e quebras de linha

***

## 🔄 Como funciona na prática?

#### 1️⃣ Cliente entra em contato

O cliente conversa com a sua equipe pelo canal configurado.

⬇️

#### 2️⃣ Atendente realiza o atendimento

O atendente responde às mensagens normalmente.

⬇️

#### 3️⃣ Atendimento é encerrado

O ticket é finalizado.

⬇️

#### 4️⃣ Sistema verifica as configurações

O sistema verifica se:

* O envio automático está ativado para aquele canal.
* Existe um canal de e-mail configurado para o envio.
* O cliente possui e-mail no cadastro.
* Existe troca de mensagens, caso essa opção esteja ativada.
* A cópia ainda não foi enviada, caso **Enviar apenas uma vez** esteja ativado.

⬇️

#### 5️⃣ Sistema monta o e-mail

O sistema usa o modelo do idioma configurado, substitui as variáveis pelas informações reais, aplica as opções de inclusão (data e hora, atendente, fila, protocolo, arquivos, anotações internas) e a assinatura, se estiverem ligadas.

⬇️

#### 6️⃣ Cliente recebe a cópia

O cliente recebe o e-mail com o histórico do atendimento e, se a opção estiver ligada, o PDF anexado.

***

## 📧 Exemplo do e-mail recebido

**Assunto:**

> Cópia do seu atendimento

**Conteúdo:**

> Olá João,
>
> Segue abaixo uma cópia do atendimento realizado.
>
> **Atendente:** Maria\
> **Protocolo:** 123456\
> **Data:** 12/08/2026
>
> **Conversa:**
>
> Cliente: Olá, gostaria de informações sobre o produto.
>
> Atendente: Claro! Vou te ajudar.
>
> Cliente: Obrigado.
>
> Caso possua dúvidas, basta responder este e-mail.
>
> Atenciosamente,\
> Equipe de Atendimento

<figure><img src="../../.gitbook/assets/exemplemail.png" alt=""><figcaption></figcaption></figure>

***

## ⭐ Configuração recomendada

Para quem está começando, uma configuração simples:

| Configuração | Sugestão |
| --- | --- |
| Envio automático | ✅ Ativado |
| Canal de E-mail | Seu canal de e-mail |
| Nome do remetente | Nome da empresa |
| Reply-To | E-mail de atendimento |
| Idioma | Português |
| Data e hora | ✅ Ativado |
| Nome do atendente | ✅ Ativado |
| Departamento/fila | Conforme necessidade |
| Protocolo | ✅ Ativado |
| Arquivos enviados | Conforme necessidade |
| Anotações internas | ❌ Desligado |
| Anexar PDF | Conforme necessidade |
| Somente com mensagens | ✅ Ativado |
| Enviar apenas uma vez | ✅ Ativado |
| Assinatura | Recomendado |

***

## ⚠️ Antes de ativar

Antes de usar o recurso com clientes reais, confira:

* [ ] O canal de e-mail está configurado e ativo.
* [ ] O canal de e-mail consegue enviar mensagens.
* [ ] O cliente possui um e-mail cadastrado.
* [ ] O envio automático está ativado no canal correto.
* [ ] O modelo do e-mail está correto (assunto, blocos e variáveis).
* [ ] O modelo foi salvo com **Salvar modelos**.
* [ ] As anotações internas estão desligadas, caso contenham informação confidencial.
* [ ] A pré-visualização está adequada.
* [ ] Foi feito um teste com um atendimento.

***

## ❓ Perguntas frequentes

#### O cliente precisa ter e-mail cadastrado?

Sim. O sistema precisa de um endereço de e-mail no contato para onde a cópia será enviada.

#### Posso escolher qual e-mail será o remetente?

Sim. Basta selecionar um **Canal de E-mail** ativo no campo correspondente. Esse canal precisa existir na conta antes.

#### Posso personalizar o assunto?

Sim. Cada idioma tem o seu assunto, e você pode usar variáveis nele.

#### Posso personalizar o conteúdo?

Sim. Você monta o e-mail com blocos de texto, imagem, botão, colunas e outros, e pode usar variáveis.

#### Posso colocar o nome do cliente automaticamente?

Sim. Utilize:

`{{contact_name}}`

#### Posso colocar o número do atendimento?

Sim. Utilize:

`{{ticket_number}}`

#### Posso colocar o número do protocolo?

Sim. Utilize:

`{{protocol}}`

#### Posso incluir toda a conversa?

Sim. Utilize:

`{{conversation}}`

#### As anotações internas vão para o cliente?

Só se você ligar **Incluir anotações internas** e salvar. A opção vem desligada por padrão, e o próprio sistema avisa que as anotações serão enviadas ao cliente no corpo do e-mail e no PDF. Mantenha desligada se elas tiverem informação confidencial.

#### Posso receber a conversa em PDF?

Sim. Ligue **Anexar PDF da conversa**. Se a geração do PDF falhar, o e-mail é enviado sem o anexo.

#### A configuração vale para todos os canais?

Não. Ela é feita por canal. Para repetir a mesma configuração em outros canais, use **Copiar para outros canais**.

#### O sistema pode enviar mais de uma cópia?

A opção **Enviar apenas uma vez** serve justamente para evitar o envio duplicado da cópia do atendimento.

#### Posso incluir o nome do atendente?

Sim. Ative **Incluir nome do atendente** e, se quiser citar no texto, utilize a variável:

`{{agent}}`

***

## 🚧 O que não foi possível confirmar

Os pontos abaixo dependem de regras do servidor e não aparecem na tela. Por isso, não são afirmados como fato nesta página:

* O que exatamente conta como **"troca de mensagens"** — por exemplo, se mensagens internas ou anotações contam para liberar o envio.
* Se o **PDF** anexado inclui também os arquivos enviados no atendimento ou apenas o texto da conversa.
* Se, com **Enviar apenas uma vez** desligado, reabrir e encerrar o mesmo atendimento de novo gera um novo envio.
* O que o **Idioma padrão do e-mail** faz quando o contato escreve em outro idioma (a tela apenas grava o campo).
* Limites de tamanho de anexo, tratamento de e-mail inválido no cadastro do contato e se o envio depende do e-mail estar preenchido no contato no momento do encerramento.
