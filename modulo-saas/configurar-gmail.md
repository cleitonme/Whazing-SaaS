# Guia Simples para Configurar o Gmail e Lembrar a Senha no Whazing

Este guia explica de forma simples como configurar o envio de e-mails pelo Gmail usando o Whazing. Siga o passo a passo abaixo para evitar erros.

## 1. Criando uma Senha de App no Gmail

Para utilizar seu e-mail do Gmail em aplicativos de terceiros, como o Whazing, você precisa gerar uma "Senha de App".

### Como obter a Senha de App:

1. Acesse o link abaixo: [Criar senha de app no Google](https://support.google.com/accounts/answer/185833?hl=pt-BR)
2. Faça login na sua conta do Google.
3. Selecione a opção **"Senhas de App"**.
4. Escolha **"E-mail"** como aplicativo e **"Outro"** para nomear a senha (ex: "Whazing").
5. Clique em **Gerar** e anote a senha fornecida (será usada na configuração do Whazing).

## 2. Configuração no Whazing

Agora que você tem a senha de app, siga os passos para configurar o SMTP no Whazing.

Acesse:

**Painel SaaS → Comunicação → Recuperação de Senha (SMTP)**

Nessa tela estão as configurações de envio de e-mail para recuperação de senha. No topo ficam duas chaves:

* **Permitir recuperação de senha** — libera o link "Esqueci minha senha" na tela de login. Desligada, as rotas públicas de recuperação ficam fechadas. Também exige o envio de e-mails abaixo ligado.
* **Habilitar envio Emails** — liga o servidor de envio. Os campos abaixo (SMTP, usuário, senha etc.) só aparecem com esta chave ligada.

> ℹ️ As alterações são gravadas na hora: ao mudar um campo, aparece o aviso **"Configuração alterada!"**. Não existe botão "Salvar".

### Configurações SMTP

* **Servidor SMTP:** `smtp.gmail.com`
* **Usuário SMTP:** `seuemail@gmail.com` _(Substitua pelo seu e-mail do Gmail)_
* **Senha SMTP:** _(Senha de app gerada no passo anterior)_
* **From (Remetente):** `Recuperar Senha <seuemail@gmail.com>`
* **Porta SMTP:** `465`
* **Habilitar SSL/TLS:** ✅ Ativado

> <img src="../.gitbook/assets/email.png" alt="print" data-size="original">

## 3. Conferindo as Configurações

Após preencher todas as informações no Whazing:

1. Confirme que **Permitir recuperação de senha** e **Habilitar envio Emails** estão ligados e que apareceu o aviso **"Configuração alterada!"**.
2. Role a página até o botão **Testar envio de e-mail** (abaixo dos campos de personalização) e clique nele.
3. Na janela **Teste de envio de e-mail**, digite em **Enviar para** um e-mail que você possa abrir agora (a dica do campo diz: **"Use um e-mail que você possa abrir agora."**).
4. Clique em **Enviar teste**.
5. Leia o resultado:
   * verde: o e-mail de teste saiu (a tela mostra também o tempo, em **"Concluído em ... ms."**);
   * vermelho: a tela mostra a mensagem de erro do servidor e o que fazer. Se quiser ver o erro completo para mandar ao suporte, abra **Detalhes técnicos (para o suporte)** e use **Copiar detalhes**.

> ℹ️ O teste usa os dados preenchidos na tela. Ele mostra o erro exato do servidor, se houver, e não precisa de nenhum outro cadastro.

Caso tenha problemas, confira:

* Se a senha de app foi gerada corretamente.
* Se o e-mail e senha foram digitados sem erros.
* Se a opção "Acesso a apps menos seguros" está ativada na sua conta Google (caso necessário);
* Se **Permitir recuperação de senha** está ligado (sem ele, o link "Esqueci minha senha" não aparece no login).

Pronto! Agora seu Whazing está configurado para enviar e-mails pelo Gmail. 🚀
