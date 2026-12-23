# 🎛️ Botão Coringa e atalhos de menu

O **Botão Coringa** é um atalho personalizado no menu lateral do sistema. Ele leva a uma página externa ou interna — por exemplo, o painel de um parceiro, um sistema de gestão, uma documentação ou uma ferramenta da sua rede.

Antes, cada nível tinha um número fixo de blocos repetidos (nome, ícone e link). Agora existe um editor único de **Atalhos de menu**, com lista, ordem, modo de abertura e uma opção de identidade do usuário.

> 💡 **Em palavras simples:** você cadastra uma lista de atalhos. Cada atalho pode abrir **dentro do sistema** ou **em nova aba**, pode ficar ligado ou desligado, e pode ou não avisar à página quem é o usuário que clicou.

***


## 🗂️ Onde configurar (três níveis)

O mesmo editor aparece em três lugares. Os atalhos de todos os níveis que estiverem ligados aparecem juntos no menu lateral do usuário.

| Nível | Onde fica | Para quem aparece | Limite |
| --- | --- | --- | --- |
| **SaaS (toda a instalação)** | **Painel SaaS → Sistema → Atalhos de Menu** | Todas as empresas e todos os usuários | Até 20 atalhos |
| **Empresa** | **Painel SaaS → Empresas → (escolha a empresa) → Configurar menu** | Todos os usuários daquela empresa | Até 20 atalhos |
| **Usuário** | **Usuários → editar usuário → aba Avançado → Botões personalizados no menu** | Apenas aquele usuário | Até 20 atalhos |

> 💡 **Limite total:** cada nível aceita até **20 atalhos**. Com os três níveis somados, um usuário pode ver até **60 atalhos**.

> 🔎 O editor mostra um aviso no próprio local dizendo onde configurar cada nível, para você não procurar no lugar errado. Exemplo no nível SaaS: *"Estes atalhos aparecem para todas as empresas. Para um atalho só de uma empresa, abra Empresas, clique na empresa e escolha Configurar menu. Para um atalho de uma pessoa, abra Usuários e edite o usuário."*

***

## 🧱 Atalhos antigos continuam funcionando

Os atalhos gravados no formato antigo (**Botão Coringa 1, 2, 3 e 4** no SaaS, **1 e 2** na empresa, **1 e 2** no usuário) **continuam aparecendo no menu**. Nada foi apagado e não é preciso configurar tudo de novo.

Quando a tela encontra atalhos antigos com link preenchido, aparece um aviso:

> *"Há N atalho(s) salvo(s) no formato antigo. Eles continuam funcionando no menu."*

O botão **Copiar para a lista acima** traz esses atalhos para a lista nova, respeitando o limite de 20. Ao salvar, as chaves antigas são desligadas para o mesmo atalho não aparecer duas vezes. Nome, ícone e link antigos **não são apagados** — apenas a chave que os exibe é desligada.

> ℹ️ Atalhos copiados do formato antigo entram **sem** a opção de identidade do usuário marcada e mantêm o modo de abertura original: no nível SaaS, os botões 1 e 2 abrem em nova aba e os botões 3 e 4 abrem dentro do sistema; nos níveis de empresa e usuário, os dois abrem dentro do sistema.

***

## ➕ Como adicionar ou editar um atalho

1. Abra o editor em um dos três lugares da tabela acima.
2. Clique em **Adicionar atalho** (ou no lápis de um atalho já cadastrado).
3. Preencha os campos da janela **Novo atalho** / **Editar atalho**:

| Campo | O que preencher | Observações |
| --- | --- | --- |
| **Nome no menu** | O texto que aparece no menu lateral | Obrigatório, até 60 caracteres |
| **Endereço da página** | O endereço que abre ao clicar | Obrigatório. Precisa começar com `https://` (ou `http://` para uma página interna da sua rede) |
| **Ícone** | Nome de um ícone MDI, por exemplo `mdi-target` | Até 60 caracteres. Em branco, usa o ícone padrão `mdi-open-in-new` |
| **Como abrir** | **Dentro do sistema** (iframe) ou **Em nova aba** | **Dentro do sistema** é o padrão. Alguns sites bloqueiam esse tipo de abertura; nesse caso use **Em nova aba** |
| **Mostrar no menu** | Ligado = aparece no menu; desligado = fica guardado, mas invisível | Vem ligado por padrão |
| **Enviar quem está usando o sistema para esta página** | Envia a identidade assinada do usuário para a página aberta | Vem desligado por padrão. Só funciona com **Como abrir = Dentro do sistema**. Veja a seção **Identidade do usuário nos atalhos** abaixo |

4. Clique em **Salvar** na janela do atalho.
5. Clique em **Salvar** na tela principal para gravar a lista.

> ⚠️ **No Painel SaaS:** a lista só é gravada ao clicar no botão **Salvar** da tela. Já o cartão **Identidade do usuário nos atalhos** liga, desliga e gera chave **na hora**, sem depender desse botão.

> ⚠️ **No cadastro de usuário** (aba **Avançado → Botões personalizados no menu**) e em **Configurar menu** da empresa, a lista é gravada pelo botão **Salvar** da própria janela.

***

## 🎛️ O que aparece na lista

Cada atalho da lista mostra:

* o **ícone** e o **nome**;
* o **endereço** cadastrado;
* a etiqueta do modo: **Dentro do sistema** ou **Em nova aba**;
* quando marcado, a etiqueta **Identidade** com o ícone de escudo.

À direita ficam as ações:

* **Chave liga/desliga** — mostra ou esconde o atalho no menu (dica: *"Mostrar este atalho no menu"*);
* **Seta para cima** e **Seta para baixo** — mudam a ordem dos atalhos no menu;
* **Lápis** — edita o atalho;
* **Lixeira** — remove o atalho.

No topo aparecem o contador **"X de 20 atalhos"** e o botão **Adicionar atalho**. Ao chegar a 20, o botão de adicionar fica desativado e aparece: *"Você chegou ao máximo de 20 atalhos neste nível. Remova um atalho para adicionar outro."*

Quando não há nenhum atalho: *"Nenhum atalho configurado. Adicione uma página para ela aparecer no menu."*

***

## 🪪 Identidade do usuário nos atalhos

> 🧭 **Sobre o nome:** esta é a função chamada no changelog de *"identificação única do usuário nos sites abertos"*. Na tela e no código ela aparece como **Identidade do usuário nos atalhos** (e o selo do atalho é **Identidade**).
>
> Ela **não** cria um login único nem substitui o [bloqueio de múltiplos logins](../funcionalidades/gestao/usuarios/bloquear-multiplos-logins.md). Ela envia à página aberta, a cada clique, um código assinado que diz quem abriu o atalho. A página precisa conferir esse código para confiar nos dados — isso é explicado abaixo e há um texto pronto para entregar a quem programa a página.

### Para que serve

O atalho normalmente entrega à página do parceiro apenas o endereço, igual para todas as empresas. A página aberta dentro do sistema não sabe quem clicou e por isso pede e-mail e código de verificação a cada abertura.

Com a identidade ligada, o sistema avisa a página quem clicou: **nome, e-mail, empresa e perfil**. A página confere a assinatura e pode abrir direto, sem pedir e-mail nem código de novo.

> 🔐 **Senha e acesso ao sistema nunca são enviados.** Também não vai token de sessão nem refresh token. O que vai é um código curto, assinado, de uso único.

### Como funciona

1. O dono do SaaS liga **Ligar o envio de identidade** e gera uma **chave de assinatura** no Painel SaaS.
2. O administrador marca um atalho com **Enviar quem está usando o sistema para esta página**, no modo **Dentro do sistema**.
3. Ao clicar no atalho, o sistema pede ao servidor a URL assinada daquele atalho, para o usuário logado.
4. O servidor monta a URL com um **token assinado**, válido por **2 minutos** e de **uso único**.
5. A página confere o token de uma das duas formas:
   * validando a assinatura com a chave de assinatura; ou
   * chamando o endpoint de verificação do sistema.
6. Se o token for válido, a página reconhece o usuário. Se for inválido, vencido ou já usado, ela não deve autenticar.

Enquanto o sistema prepara a identidade, a página do atalho mostra **"Preparando o acesso..."**. Se não for possível preparar a identidade, o atalho **não abre** a página: mostra **"Não foi possível abrir com a sua identidade"**, o motivo e o botão **Tentar de novo**.

> ℹ️ A identidade só funciona nos atalhos da **lista nova** marcados para enviar identidade. Atalhos antigos, mesmo copiados para a lista, começam com a opção desligada.

### 📍 Onde configurar no Painel SaaS

**Painel SaaS → Sistema → Atalhos de Menu → cartão "Identidade do usuário nos atalhos"**

O cartão fica separado do cartão de atalhos porque é uma configuração da instalação inteira, não de um atalho. Resumo do cartão: *"Deixa a sua página saber quem abriu o atalho, sem pedir código"*.

#### 1. Ligar o envio de identidade

Chave **Ligar o envio de identidade**.

* Dica na tela: *"Mesmo ligado, cada atalho só envia identidade se estiver marcado para isso."*
* A mudança é gravada **imediatamente** ao virar a chave.
* Desligado, nenhum atalho envia identidade — mesmo os marcados.
* Se alguém abrir um atalho marcado com o recurso desligado, aparece: *"O envio de identidade está desligado no painel. Peça ao responsável para ligar em Configurações, Atalhos de menu."*

#### 2. Chave de assinatura

É a chave secreta com a qual a sua página confere se os dados vieram mesmo deste sistema.

* A etiqueta mostra **Chave já criada** ou **Nenhuma chave criada**.
* O botão é **Gerar chave** (quando ainda não existe) ou **Gerar nova chave**.
* Ao gerar uma chave nova com outra já existente, o sistema pede confirmação:

  > *"A chave atual deixa de valer na hora. As páginas que a usam param de aceitar os acessos até receberem a chave nova. Deseja continuar?"*

* A chave aparece **uma única vez**, no campo **Sua chave de assinatura**, com botão **Copiar**. Aviso na tela: *"Copie agora: por segurança, esta chave não é mostrada de novo. Se perder, gere outra."*
* Depois disso, nem o painel consegue mostrá-la de novo. O sistema guarda a chave cifrada e só informa se ela existe.
* Entregue a chave a quem cuida da página por um canal seguro. **Não cole a chave em conversa com IA** nem no código da página.

#### 3. Como a sua página recebe os dados

O cartão mostra o passo a passo:

1. Ligue o recurso e gere a chave.
2. Marque o atalho com **"Enviar quem está usando o sistema para esta página"**.
3. Ao clicar no atalho, o sistema acrescenta ao endereço o parâmetro `wz_sso` com um código assinado, válido por 2 minutos e de uso único.
4. Sua página confere esse código de duas formas:
   * validando a assinatura com a chave; ou
   * chamando `POST /menu-shortcuts/sso/verify` com o código no campo `token`.
5. Se preferir montar o endereço você mesmo, use na URL do atalho os marcadores e o sistema troca cada um pelo valor.

**Endereço final conforme a URL cadastrada:**

* Se a URL do atalho **não tem nenhum marcador**, o sistema acrescenta `wz_sso=<token>` ao endereço (com `?`, ou `&` se já houver parâmetro).
* Se a URL do atalho **tem pelo menos um marcador**, o sistema troca cada marcador pelo valor e **não acrescenta** `wz_sso`.

| Marcador na URL do atalho | Valor que entra no lugar |
| --- | --- |
| `{{token}}` | O código assinado completo |
| `{{userId}}` | ID do usuário no sistema |
| `{{tenantId}}` | ID da empresa |
| `{{userName}}` | Nome do usuário |
| `{{userEmail}}` | E-mail do usuário |
| `{{profile}}` | Perfil do usuário |

> ℹ️ Os valores são codificados para uso em endereço. O código do token também carrega esses dados: a página deve **conferir a assinatura antes** de confiar neles.

**Dados dentro do código assinado:**

| Campo | O que significa |
| --- | --- |
| `jti` | Identificador único deste token (usado para garantir uso único) |
| `exp` | Validade, em segundos desde 1970 |
| `userId` | ID do usuário |
| `tenantId` | ID da empresa |
| `name` | Nome do usuário |
| `email` | E-mail do usuário |
| `profile` | Perfil: `admin`, `supervisor` ou `user` |
| `superAdmin` | Verdadeiro quando é administrador da empresa dona do painel (empresa 1) |
| `shortcut` | Escopo e ID do atalho que foi clicado (`{ scope, id }`) |

**Detalhes técnicos do código:**

* formato `v1.<payload>.<assinatura>`;
* `payload` é um JSON em base64url — não é segredo, é só identidade;
* a assinatura é HMAC-SHA256 do `payload`, em base64url, usando a chave de assinatura como segredo;
* validade de **120 segundos** (2 minutos) e **uso único**.

**Endpoint de verificação (para quem programa a página):**

* `POST <endereço da API do sistema>/menu-shortcuts/sso/verify`
* Corpo JSON: `{ "token": "<código recebido>" }`
* Resposta de sucesso: `200` com `valid: true` e os dados do usuário.
* A chamada normal **gasta o uso único**. Se a página validar localmente pela assinatura e quiser apenas consultar, o pedido aceita `consume: false` no corpo — mas nesse caso a página precisa controlar o uso único por conta própria.
* A rota é pública (a página não tem sessão no sistema) e tem limite de chamadas.
* A validação precisa rodar no **servidor da sua página**, nunca só no navegador.
* Códigos de erro possíveis: `ERR_MENU_SHORTCUT_SSO_INVALID` (assinatura ou formato inválido), `ERR_MENU_SHORTCUT_SSO_EXPIRED` (passou da validade), `ERR_MENU_SHORTCUT_SSO_USED` (já usado), `ERR_MENU_SHORTCUT_SSO_NO_SECRET` (chave ainda não gerada) e `ERR_MENU_SHORTCUT_SSO_UNAVAILABLE` (indisponibilidade momentânea).

#### 4. Instruções para quem faz a sua página

O cartão tem a seção recolhível **Instruções para quem faz a sua página**, com o resumo *"Copie o pedido pronto e entregue a quem programa, ou cole em uma IA"*. Ela contém:

* explicação do que o texto faz: descreve o que chega no endereço, como conferir a assinatura, quanto tempo o código vale e o que fazer em cada erro; está no idioma selecionado na interface (português, inglês ou espanhol);
* aviso: *"Não cole a chave de assinatura no chat da IA. O texto já manda ler a chave de uma variável de ambiente; entregue a chave direto a quem cuida da página, por um canal seguro."*;
* botão **Copiar pedido pronto** — copia o texto completo para entregar a quem programa ou pedir a implementação a uma IA;
* botão **Copiar exemplo em código** — copia um exemplo de validação em Node.js, para rodar no servidor da página;
* campo somente leitura **Pedido pronto (leia antes de enviar)** com o texto que será copiado.

> 💡 O texto pronto já inclui o endereço da API para a verificação, o nome do parâmetro (`wz_sso`), o prazo de 2 minutos e a orientação de guardar a chave em variável de ambiente.

### ✅ Como marcar um atalho para enviar identidade

1. No Painel SaaS, ligue **Ligar o envio de identidade** e gere a **chave de assinatura**.
2. Entregue a chave a quem cuida da página e use o **pedido pronto** para a pessoa implementar a conferência.
3. No editor de atalhos, clique em **Adicionar atalho** ou edite um atalho existente.
4. Em **Como abrir**, deixe **Dentro do sistema**.
5. Ligue **Enviar quem está usando o sistema para esta página**.
6. Leia o aviso que aparece: *"Marque apenas em páginas suas ou de parceiros de confiança: elas passam a saber quem abriu o atalho."*
7. Salve o atalho e salve a lista.
8. Abra o atalho no menu e confira se a página reconhece o usuário.

> ⚠️ Em **Como abrir = Em nova aba**, a opção fica desativada. Motivo mostrado na tela: *"Só funciona quando o atalho abre dentro do sistema. Em nova aba o navegador bloquearia a janela enquanto o sistema prepara a identidade."*

### 🧯 Erros ao abrir um atalho com identidade

| Mensagem na tela | O que significa | O que fazer |
| --- | --- | --- |
| **O envio de identidade está desligado no painel. Peça ao responsável para ligar em Configurações, Atalhos de menu.** | A chave geral está desligada | Ligue **Ligar o envio de identidade** no Painel SaaS |
| **Falta gerar a chave de assinatura no painel, em Configurações, Atalhos de menu.** | Ainda não existe chave | Clique em **Gerar chave** |
| **O serviço está indisponível neste momento. Tente de novo em instantes.** | Falha momentânea ao preparar o token | Clique em **Tentar de novo** |
| **Este atalho não existe mais ou foi alterado. Atualize a página.** | O atalho foi removido ou trocou de identificador | Atualize a página do sistema |
| **Tente novamente. Se continuar, avise o responsável pelo sistema.** | Outro erro | Clique em **Tentar de novo**; se continuar, chame o responsável |

> 💡 Trocar a chave de assinatura invalida os tokens já emitidos na hora. As páginas que usam a chave antiga param de aceitar os acessos até receberem a nova.

***

## 🎨 Sugestão de Ícones (MDI)

O campo **Ícone** utiliza a biblioteca **Material Design Icons (MDI)**. Sempre utilize o prefixo **`mdi-`** antes do nome do ícone. Em branco, o sistema usa `mdi-open-in-new`.

#### 🔗 Atalho / Link externo

Indicado quando o botão abre outro site ou sistema.

* `mdi-open-in-new` ✅ (recomendado)
* `mdi-launch`
* `mdi-link`
* `mdi-web`

#### ⭐ Genérico (Coringa)

Para uso geral, sem significado específico.

* `mdi-star`
* `mdi-flash`
* `mdi-apps`
* `mdi-dots-horizontal-circle`

#### ⚙️ Ferramentas / Sistema

Quando o botão leva para painéis ou áreas administrativas.

* `mdi-cog`
* `mdi-tools`
* `mdi-view-dashboard`
* `mdi-monitor-dashboard`

#### 🧩 Integrações / Recursos extras

Ideal para integrações ou módulos adicionais.

* `mdi-puzzle`
* `mdi-api`
* `mdi-connection`
* `mdi-power-plug`

#### 💬 Atendimento / Comunicação

Quando o link aponta para suporte ou canais de atendimento.

* `mdi-whatsapp`
* `mdi-message-text`
* `mdi-headset`
* `mdi-lifebuoy`

#### ✅ Boas práticas

* Use ícones simples e fáceis de reconhecer.
* Evite ícones muito genéricos se o botão tiver uma função específica.
* Sugestão padrão:
  * **`mdi-open-in-new`** → para links externos
  * **`mdi-star`** → para uso genérico (coringa)

***

## 🏢 Atalho por empresa específica

Para que um atalho apareça apenas para uma empresa:

1. Acesse o menu **Empresas**.
2. Selecione a empresa desejada.
3. Clique em **Configurar menu**.
4. No bloco **Atalhos de menu**, clique em **Adicionar atalho** e preencha **Nome no menu**, **Endereço da página**, **Ícone**, **Como abrir** e **Mostrar no menu**.
5. Se quiser enviar a identidade do usuário nesse atalho, deixe **Como abrir = Dentro do sistema** e ligue **Enviar quem está usando o sistema para esta página**.
6. Clique em **Salvar** na janela do atalho e depois em **Salvar** na janela de configuração da empresa.

📄 **Passo a passo completo (com todas as opções de menu):** [⚙️ Configurar Menu da Empresa](configurar-menu-da-empresa.md).

<figure><img src="../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption><p>Acesso ao Configurar menu da empresa no Painel SaaS</p></figcaption></figure>

> ✅ O atalho aparece somente para a empresa configurada e não afeta as demais empresas do sistema.
>
> ℹ️ Atalhos antigos do Botão Coringa dessa empresa continuam funcionando e podem ser copiados para a lista pelo aviso de formato antigo.

***

## 👤 Atalho por usuário

No cadastro do usuário, os atalhos ficam na aba **Avançado**, no bloco **Botões personalizados no menu**.

1. Acesse **Usuários**.
2. Clique para **editar** o usuário (ícone de lápis) ou crie um usuário novo.
3. Abra a aba **Avançado**.
4. No bloco **Botões personalizados no menu**, clique em **Adicionar atalho**.
5. Preencha **Nome no menu**, **Endereço da página**, **Ícone**, **Como abrir** e **Mostrar no menu**.
6. Para enviar a identidade do usuário, use **Como abrir = Dentro do sistema** e ligue **Enviar quem está usando o sistema para esta página**.
7. Clique em **Salvar** na janela do atalho e depois em **Salvar** no cadastro do usuário.

Assim, cada usuário pode ter acesso rápido a ferramentas ou sistemas externos diretamente pelo menu do sistema. O editor avisa: *"Estes atalhos aparecem apenas para este usuário. Para um atalho de toda a empresa, use Configurar menu da empresa."*

> ℹ️ Atalhos antigos do usuário continuam funcionando e podem ser copiados para a lista pelo aviso de formato antigo.

***

## ❓ Perguntas frequentes

#### O Botão Coringa ainda existe?

Sim. O nome foi mantido na tela do Painel SaaS, mas agora os botões são cadastrados em uma lista chamada **Atalhos de menu**, com até 20 atalhos por nível.

#### Quantos atalhos posso ter?

Até 20 no nível SaaS, 20 por empresa e 20 por usuário. Um usuário pode ver até 60 somando os três níveis.

#### Qual a diferença entre "Dentro do sistema" e "Em nova aba"?

* **Dentro do sistema:** a página abre em um painel dentro do sistema, sem sair da tela. Alguns sites não permitem esse tipo de abertura.
* **Em nova aba:** a página abre em outra aba do navegador, no endereço cadastrado.

#### O que é a etiqueta "Identidade"?

É o selo que indica que aquele atalho está marcado para enviar a identidade assinada do usuário à página aberta dentro do sistema.

#### A página do parceiro é obrigada a tratar a identidade?

A página só reconhece o usuário se conferir o token. Por isso existe o pedido pronto e o exemplo em código para entregar a quem programa a página.

#### Preciso gerar uma chave para cada atalho?

Não. A chave de assinatura é uma só para a instalação. Cada atalho apenas escolhe se envia ou não a identidade.

#### Perdi a chave. Consigo ver de novo?

Não. Ela aparece uma única vez, na geração. Gere uma chave nova e entregue à pessoa que cuida da página. A chave anterior para de valer na hora.

#### Posso usar a identidade em atalho que abre em nova aba?

Não. A opção fica desativada nesse modo, porque o navegador bloquearia a janela enquanto o sistema prepara a identidade.

#### Troquei o nome ou a URL de um atalho. Preciso reconfigurar a identidade?

Não. A marcação de identidade continua no atalho. Se o endereço mudar, a página nova também precisa saber conferir o token para reconhecer o usuário.

#### Cliquei no atalho e a página abriu sem pedir login, mas sem me reconhecer. Por quê?

A página precisa validar o token para usar os dados. Sem essa validação, ela não tem como confiar na identidade recebida. Use o **pedido pronto** do cartão de identidade para orientar quem programa a página.

#### Remover um atalho apaga a página ou o sistema de fora?

Não. A lixeira remove apenas o item do menu. A página externa continua existindo.

***

## 🖼️ Exemplo do Botão Coringa no menu

<figure><img src="../.gitbook/assets/image (8) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption><p>Exemplo de um atalho exibido no menu lateral do sistema</p></figcaption></figure>
