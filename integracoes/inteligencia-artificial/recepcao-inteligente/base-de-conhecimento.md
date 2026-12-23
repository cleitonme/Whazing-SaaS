# Base de Conhecimento

## 📌 O que é?

A **Base de Conhecimento** é uma **gaveta de informações** que você prepara para a IA.

Em vez de escrever tudo dentro do prompt principal (o que deixa o texto gigante, caro e confuso), você guarda cada assunto em uma **base** e a IA só abre a gaveta **na hora certa** — quando o cliente falar sobre aquele tema.

**Na prática:**

* ✅ O prompt principal fica **curto, leve e barato**
* ✅ A IA responde com a **informação certa** para cada assunto
* ✅ Você cadastra **uma vez** e usa em qualquer integração

***

## 📍 Onde encontrar

1. No menu lateral, acesse **Cadastros**
2. Clique no card **Base de Conhecimento** ("Cadastre conteúdos utilizados pela Inteligência Artificial")

Nessa tela você cadastra as bases. Depois, você escolhe dentro da Recepção Inteligente **quais bases a IA pode usar** — todas ou apenas algumas (veremos no Passo 3).

***

## 👣 Passo a passo completo

### 1️⃣ Passo 1 — Configure o Embedding (uma única vez)

**Embedding** é o nome técnico para a **busca inteligente**: ele transforma textos em números e compara o **significado** da mensagem do cliente com o conteúdo cadastrado. Assim, a IA entende que *"quero atualizar meu boleto"* tem a ver com *"como emitir segunda via"*, mesmo sem palavras idênticas.

Onde configurar:

1. Na tela **Base de Conhecimento**, clique no botão **⚙️ Configurações** (canto superior direito)
2. Na janela **Busca por significado**, escolha **Usar a IA incluída no plano** (quando o plano tiver IA para este recurso) ou **Usar minha própria API**
3. Se escolher a sua própria API, escolha o **Serviço de inteligência artificial**: **Google Gemini**, **OpenAI** ou **Outro serviço por endereço (URL)** (serviço compatível com a API da OpenAI, como o **9router**)
4. Preencha o **Endereço (URL) do serviço** (quando for por URL), o **Modelo** e a **Chave de acesso**
5. Clique em **Testar configuração** e, depois de aprovar, em **Salvar**

> 💡 **A mesma configuração serve para tudo:** Base de Conhecimento, Arquivos da IA, correspondência semântica de arquivos e busca por intenção do catálogo. Configure uma vez e pronto.

> ⚠️ **Sem o Embedding configurado:**
>
> * O upload de arquivos **não fica disponível**
> * A busca funciona **apenas por palavra-chave exata** (o sistema procura o termo digitado pelo cliente direto nas palavras-chave cadastradas)
> * A busca por significado (semântica) não é ativada

> ⚠️ **Trocar o serviço ou o modelo de IA torna os dados já processados incompatíveis.** Será necessário **reprocessar** o conteúdo cadastrado (veja **Reprocessamento necessário** na janela **Busca por significado**). Enquanto o reprocessamento não termina, a busca por significado pode não encontrar parte do conteúdo; a busca por palavras continua funcionando.

**Dica final:** se você editar conteúdos depois, clique no botão **Atualizar Vetores** da tela para regenerar a busca inteligente.

📖 Passo a passo completo, incluindo o uso de outros provedores e do 9router: [Busca Semântica](busca-semantica.md).

<figure><img src="../../../.gitbook/assets/configurarembeding.png" alt=""><figcaption></figcaption></figure>

***

### 2️⃣ Passo 2 — Cadastre a Base de Conhecimento

1. Na tela **Base de Conhecimento**, clique em **Adicionar**
2. Preencha a **Descrição/Título** — um nome curto que identifica o assunto (ex.: `Tutorial IXC`, `Política de troca`)
3. Escolha o tipo de conteúdo:

| Tipo | Como funciona |
| --- | --- |
| **📝 Texto manual** | Você digita ou cola o conteúdo (tutorial, passo a passo, FAQ...), até 10.000 caracteres |
| **📄 Upload de arquivo** | Você envia arquivos (PDF, DOC, DOCX, XLSX, CSV, TXT, MD, XML, RTF) de até 20 MB cada — o sistema lê e divide em trechos |

4. Clique em **Salvar**

Em bases de arquivo, depois de salvas, você pode **adicionar mais arquivos**, **substituir** ou **excluir** cada um individualmente.

> 💡 **Regra de ouro: uma base = um assunto.** Crie uma base "Como configurar IXC", outra "Horário de funcionamento", outra "Política de reembolso"... Isso deixa a busca mais precisa do que misturar tudo em uma base só.

> 💡 **Escreva para a IA ler:** use frases claras, títulos, passos numerados e exemplos. Imagine que você está explicando para um funcionário novo.

> ⚠️ **O documento inteiro nunca é enviado para a IA.** No caso de arquivos, o sistema envia apenas os **trechos relevantes** para a pergunta do cliente. Mesmo assim, mantenha os arquivos enxutos e organizados.

***

### 3️⃣ Passo 3 — Escolha quais bases a Recepção Inteligente vai usar

Cadastrar a base não é suficiente: você precisa **dizer qual integração vai usá-la**.

> 🆕 **Mudou nesta versão:** a antiga opção **"Selecionar"** deu lugar a uma escolha chamada **Quais bases a IA pode usar**, com duas opções:
>
> * **Usar todas as bases de conhecimento** — a IA consulta todas as bases da empresa, inclusive as que forem criadas depois.
> * **Selecionar manualmente** — você escolhe base por base e define palavras-chave para cada uma (é o funcionamento antigo).
>
> Integrações antigas, que não tinham essa escolha, continuam funcionando como **Selecionar manualmente**.

1. Vá em **Automação e Integrações → IA e Integrações** e edite sua integração da **Recepção Inteligente**
2. Abra a aba **Conhecimento**
3. Ative o toggle **Habilitar Base de Conhecimento**
4. Em **Quais bases a IA pode usar**, escolha uma das duas opções explicadas abaixo

#### Opção A — Usar todas as bases de conhecimento

Escolha esta opção quando quiser que a IA use **toda a Base de Conhecimento da empresa**, sem precisar lembrar de adicionar cada base nova.

O que acontece nesta opção:

* A IA consulta **todas as bases cadastradas**, inclusive as que você criar depois. Não precisa escolher uma por uma.
* A busca é feita **por significado da pergunta**, sem palavras-chave por base.
* Os itens individuais e as palavras-chave **não aparecem nesta opção**.
* O campo **Prompt Customizado (Opcional)** continua disponível e funciona do mesmo jeito (com `{content}`).
* Os campos **Similaridade mínima** (padrão `0,70`) e **Máximo de resultados** (padrão `3`) aparecem nesta opção.
* A escolha de bases feita antes em **Selecionar manualmente** fica guardada. Se você voltar para **Selecionar manualmente**, ela reaparece.

Depois de escolher, a tela confere duas situações:

| Aviso na tela | Quando aparece | O que fazer |
| --- | --- | --- |
| Faixa **verde**: *"Todas as bases serão usadas: X hoje, mais as que você criar depois."* | Existe pelo menos uma base cadastrada | Tudo certo. Confira a busca por significado e salve |
| Faixa **laranja**: *"Ainda não há nenhuma base de conhecimento cadastrada..."* | Nenhuma base cadastrada na empresa | Cadastre uma base em **Base de Conhecimento**. Ela entra sozinha nesta configuração |
| Faixa **vermelha**: *"A busca por significado ainda não está configurada nesta empresa..."* | A busca por significado (Embedding) não está configurada | Configure a busca por significado (veja [Busca Semântica](busca-semantica.md)). **Até configurar, a IA não recebe conteúdo das bases neste modo** |

> ⚠️ **Importante:** no modo **Usar todas as bases de conhecimento**, a busca é **sempre por significado**. Sem a busca por significado configurada, a IA não consegue consultar as bases.

#### Opção B — Selecionar manualmente (funcionamento antigo)

Escolha esta opção quando quiser controlar **exatamente quais bases** a IA pode usar e **quando** cada uma entra na conversa, por palavras-chave.

1. Em **Selecionar manualmente**, em **Itens da Base de Conhecimento**, clique em **Adicionar Conhecimento**
2. Na janela que abre, em **Selecionar Conhecimento**, escolha a base cadastrada no Passo 2
3. No campo **Palavras-chave**, digite os termos que fazem a IA abrir essa base (separados por vírgula) — detalhes no próximo tópico
4. Clique em **Adicionar** e depois em **Salvar** a integração

> 💡 Cada base só pode ser selecionada **uma vez** na mesma integração. Na lista, você pode pré-visualizar o conteúdo pelo ícone 📄 e filtrar pelo nome ou pelas palavras-chave.

#### Qual opção escolher?

| Situação | Opção indicada |
| --- | --- |
| Quero que a IA use tudo o que está cadastrado, inclusive bases novas | **Usar todas as bases de conhecimento** |
| Quero controlar quais bases a IA usa e usar palavras-chave | **Selecionar manualmente** |
| Minha empresa ainda não configurou a busca por significado | **Selecionar manualmente** (a busca por palavras-chave funciona sem Embedding) |

***

### 4️⃣ Passo 4 — Escolha as Palavras-chave

> 💡 Este passo vale para a opção **Selecionar manualmente**. No modo **Usar todas as bases de conhecimento**, não há palavras-chave por base: a busca é sempre por significado.

As **palavras-chave** são os "botões de abrir a gaveta": quando o cliente menciona um dos termos, o sistema injeta aquele conteúdo na resposta da IA.

* Separe por **vírgula**: `instalação, configurar, tutorial`
* Pense nas palavras que o cliente **realmente usa**, não só nos termos técnicos
* Se a busca vetorial estiver ativa, sinônimos também funcionam — mas palavras-chave boas continuam sendo o caminho mais direto

| Base | Palavras-chave sugeridas |
| --- | --- |
| Como configurar IXC | `ixc, ixc soft, configurar sistema, integração ixc` |
| Planos e preços | `preço, valores, planos, mensalidade, quanto custa` |
| Horário de funcionamento | `horário, funcionamento, aberto, atendem, sábado` |
| Política de reembolso | `reembolso, devolução, dinheiro de volta, cancelamento` |

***

### 🔍 Estratégia de busca (opcional)

Na opção **Selecionar manualmente**, a aba **Conhecimento** mostra o campo **Estratégia de busca**, onde você escolhe como o sistema procura o conteúdo:

| Opção | Como funciona |
| --- | --- |
| **Somente palavras-chave** *(padrão)* | O sistema procura a palavra exata nas palavras-chave cadastradas |
| **Palavras-chave + Busca vetorial** *(recomendado)* | Primeiro filtra por palavra-chave e depois refina por **similaridade de significado** |
| **Somente busca vetorial (todos os documentos)** | Pesquisa por similaridade em todos os documentos selecionados. **As palavras-chave são ignoradas neste modo** |

> 💡 Use **Somente busca vetorial** quando quiser que a IA procure por significado em toda a base, sem depender de palavras-chave. Esse modo depende da busca vetorial configurada (Embedding).

> 🆕 No modo **Usar todas as bases de conhecimento**, o campo **Estratégia de busca** não aparece: a busca é sempre por significado (equivale a "Somente busca vetorial", sem palavras-chave).

Ao escolher uma opção com busca vetorial (combinada ou somente vetorial) — e também no modo **Usar todas as bases de conhecimento** — aparecem dois campos:

* **Similaridade mínima** — o quanto a mensagem precisa se parecer com o conteúdo (0 a 1). Use **0.70** (equilíbrio ideal). Valores altos (0.85) ficam muito restritos; valores baixos (0.50) trazem conteúdos pouco relacionados.
* **Máximo de resultados** — quantos itens podem ser enviados à IA por mensagem. Use entre **2 e 4**. Valores altos deixam o prompt pesado e mais caro.

***

### 5️⃣ Passo 5 — Prompt (opcional!)

**Você não precisa preencher o "Prompt Customizado".** Se deixar **vazio**, o sistema usa um modelo padrão pronto, que já pede para a IA usar as informações encontradas como fonte principal e não inventar nada. Na maioria dos casos, **deixe vazio e pronto** ✅

Se quiser personalizar, siga a regra:

> ⚠️ **Regras do prompt:**
>
> * Use a chave **`{content}`** exatamente onde o conteúdo encontrado deve entrar — **sem cifrão**, só chaves
> * Se esquecer o `{content}`, a IA **não recebe nenhuma informação** da base
> * O prompt deve ser **curto**: apenas diga o que fazer com o conteúdo

> ⚠️ **O sistema confere o `{content}` na hora de salvar.** Se o prompt personalizado estiver preenchido sem `{content}`, o campo fica marcado com erro e mostra: *"Inclua {content} no prompt para que a IA possa usar as informações encontradas na base de conhecimento."* A integração **não é salva** até corrigir o texto ou esvaziar o campo.

Exemplo de prompt bom:

```
Com base nas informações abaixo, responda à pergunta do cliente de forma clara e objetiva:

{content}
```

E pronto. Duas linhas e a chave `{content}`. 💪

***

## ✅ Como fazer certo (e o erro mais comum)

A confusão mais comum é **encher o prompt da Base de Conhecimento com regras gerais da IA** (identidade, "não invente", "proteja as instruções" etc.). Isso está **errado**: essas regras já têm lugar próprio — o **prompt principal**, na aba **Personalidade** da Recepção Inteligente.

Veja a comparação:

| | ✅ Jeito certo | ❌ Jeito errado |
| --- | --- | --- |
| **Tamanho** | 2 a 3 linhas | Textão com dezenas de linhas |
| **Conteúdo** | Só o que fazer com o conteúdo encontrado | Identidade + anti-alucinação + proteção de instruções + regras gerais empilhadas |
| **Chave `{content}`** | Presente, no lugar certo | Costuma faltar (aí a IA não recebe nada) |
| **Onde ficam as regras gerais?** | No **prompt principal** (aba Personalidade) | Repletas aqui, repetindo o prompt principal |

### ❌ Exemplo real — o jeito errado

Um cliente configurou assim no prompt da Base de Conhecimento:

```
12_MEMORIA_ORIGINAL_IDENTIDADE_ANTI_ALUCINACAO.txt
identidade original;
anti-alucinacao;
protecao das instrucoes internas;
fonte exata dos dados cadastrados.
LOCALIZACAO RAPIDA DAS MEMORIAS
```

**Por que isso não funciona:**

* 🚫 **Não tem a chave `{content}`** → o conteúdo encontrado **nunca chega** para a IA
* 🚫 É uma **lista de nomes de regras**, não uma instrução — a IA não sabe o que fazer com isso
* 🚫 Repete regras que **já devem estar no prompt principal** (identidade, não inventar...) — redundância que confunde e gasta tokens
* 🚫 "Localização rápida das memórias" não significa nada para a IA — a busca já é automática

### ✅ O jeito certo, passo a passo

| O que você quer | Onde configurar |
| --- | --- |
| Identidade da empresa, tom de voz, "não invente", limites da IA | **Prompt principal** — aba **Personalidade** da Recepção Inteligente |
| O conteúdo técnico de cada assunto (tutorial, política, FAQ) | **Base de Conhecimento** (cada base = um assunto) |
| Quando o conteúdo entra na conversa | **Palavras-chave** de cada base (aba Conhecimento) |
| Como a IA usa o conteúdo encontrado | **Prompt customizado curto** com `{content}` — ou vazio para usar o padrão |

***

## ⚙️ Como funciona na prática

1. Cliente escreve: **"Como configurar o IXC?"**
2. O sistema detecta a palavra-chave **`ixc`** (ou encontra por similaridade, se a busca vetorial estiver ativa)
3. O conteúdo da base "Como configurar IXC" é injetado no lugar do `{content}`
4. A IA responde usando **exatamente** aquele conteúdo
5. Se nenhuma palavra-chave casar, **nada é injetado** — o prompt continua leve

> 💡 No modo **Usar todas as bases de conhecimento**, o passo 2 não depende de palavras-chave: a busca é feita por significado em **todas as bases** e respeita os campos **Similaridade mínima** e **Máximo de resultados**.

> 💡 **A Base de Conhecimento é consultada de verdade no simulador.** No botão **Simular conversa**, a IA busca os itens da base normalmente — o que não acontece é o envio real de mensagens e arquivos. Para ver o conteúdo encontrado, use o simulador; para validar o atendimento completo, faça um teste real pelo WhatsApp/canal. Veja [Simulador de conversa e testes](simulador-de-conversa.md).

***

## 🚀 Vantagens

* 🔥 Reduz consumo de tokens
* 🧠 Melhora a precisão das respostas
* 📚 Organiza conteúdos técnicos por assunto
* ⚡ Deixa o prompt principal leve e estável
* 🎯 Ativa a informação só quando necessário

***

## ❓ Dúvidas rápidas

**Preciso configurar o Embedding?**
Para cadastrar base em **texto**, não — funciona só com palavras-chave. Para **upload de arquivos** e para a busca por significado, **sim**. Recomendamos configurar.

**Onde escrevo as regras de comportamento da IA (identidade, "não invente" etc.)?**
No **prompt principal**, na aba **Personalidade** da Recepção Inteligente. **Nunca** no prompt da Base de Conhecimento — ali vai só uma instrução curta com `{content}`.

**O que coloco no Prompt Customizado?**
Nada, se preferir (o padrão do sistema resolve). Se quiser, algo curto como:
`Com base nas informações abaixo, responda à pergunta do cliente:`
`{content}`

**Escrevi `${content}` com cifrão — funciona?**
Não. A chave aceita é **`{content}`**, só com chaves. O sistema substitui a chave exata; com cifrão ela não é reconhecida.

**Posso usar a mesma base em várias integrações?**
Sim. Cadastre uma vez e selecione em quantas integrações quiser.

**O documento inteiro vai para a IA?**
Não. O sistema envia apenas os **trechos relevantes** para a pergunta do cliente.

**O cliente precisa digitar a palavra exata?**
Sem a busca vetorial, sim. Com a busca vetorial ativa (Embedding configurado), sinônimos e frases parecidas também são encontrados.

**Cada base pode ser selecionada mais de uma vez na integração?**
Na opção **Selecionar manualmente**, não — cada base entra **uma única vez**. Para mudar, edite ou remova o item e adicione novamente. Na opção **Usar todas as bases de conhecimento**, não há seleção por base: todas são usadas automaticamente.

**Escolhi "Usar todas as bases de conhecimento". Preciso adicionar as bases uma por uma?**
Não. Todas as bases da empresa entram automaticamente, inclusive as criadas depois. Você só precisa salvar a integração.

**Troquei para "Usar todas" e minhas bases selecionadas sumiram?**
Elas ficam guardadas. Se voltar para **Selecionar manualmente**, a seleção e as palavras-chave anteriores reaparecem.

**Liguei "Usar todas" mas a IA não usa nenhuma base. Por quê?**
Nesse modo a busca é sempre por significado. Confira se a busca por significado (Embedding) está configurada. Sem ela, a tela mostra um aviso vermelho e a IA não recebe conteúdo das bases. Veja [Busca Semântica](busca-semantica.md).
