---
description: >-
  Como configurar, montar e testar a mensagem de boas-vindas enviada quando
  alguém solicita uma conta de teste.
---

# Mensagem de boas-vindas teste

> **Em palavras simples:** quando uma pessoa pede uma conta de teste, o sistema pode mandar uma **mensagem de boas-vindas no WhatsApp**. Aqui você liga essa mensagem, escreve o texto (ou monta um JSON) e **envia um teste para o seu próprio número** antes de tudo.

> 👤 **Quem usa esta tela:** o **administrador do SaaS**.

***

## 📍 Onde fica

```text
Painel SaaS → Comunicação → Notificações WhatsApp
```

> 📌 A mensagem de boas-vindas aparece **depois da opção "Habilitar envio no formato JSON"**.

> 💡 O bloco de boas-vindas só aparece quando **Permitir solicitação de teste** está ligado em **Painel SaaS → Sistema → Configuração de Teste**. Se você não encontrar a opção, ligue primeiro "Permitir solicitação de teste".

***

## 🪜 Passo a passo

### Passo 1: Acessar as Notificações WhatsApp

1. Acesse **Painel SaaS → Comunicação → Notificações WhatsApp**.

### Passo 2: Configurar URL e Token da API

1. Preencha o campo **URL DA API** com a URL da API que receberá os envios;
2. Preencha o campo **Token** com o token da API.

> 💡 **Atalho:** se a empresa já tem uma API cadastrada, abra **Assistente de API (opcional)**, escolha a API em **Selecione a API da empresa** e clique em **Usar esta API**. A URL e o token são preenchidos e gravados para você. Veja os detalhes em [Assistente de API e Montar JSON](assistente-de-api-e-montar-json.md).

<figure><img src="../../.gitbook/assets/image (65).png" alt=""><figcaption></figcaption></figure>

### Passo 3: Habilitar o envio da mensagem de boas-vindas

1. Ligue a opção **"Habilitar envio WhatsApp enviar solicitar teste"**.
2. Será enviado um WhatsApp de **boas-vindas** quando um novo teste for solicitado.
3. O campo de mensagem aparece logo abaixo.

### Passo 4: Escrever ou montar a mensagem

Você tem três formas de preencher o texto. Pode misturar as duas primeiras:

* **Digitar normalmente** no campo de mensagem.
* **Inserir variáveis**: clique no botão redondo do ícone de variável (`mdi-variable`) e escolha uma variável. Ela entra **onde está o cursor**.
* **Inserir emoji**: clique no botão redondo da carinha feliz e escolha o emoji. Ele entra **onde está o cursor**.
* **Montar JSON**: com **Habilitar envio no formato JSON** ligado, clique em **Montar JSON** para gerar o JSON a partir do texto atual, de um template oficial aprovado ou de um modelo da API Plus. O JSON gerado pode ser editado antes de usar.

> ⚠️ **Com o envio em JSON ligado**, a mensagem precisa ser um **JSON válido**. Se não for, a mensagem não é enviada. Use **Montar JSON** ou desligue o envio em JSON se o seu provedor usa texto simples.

#### Mensagem padrão

```text
🌟 Bem-vindo(a) à plataforma Whatsapp! 🌟

Se precisar de ajuda para configurar, não hesite em enviar uma mensagem para o suporte. Estamos prontos para fornecer todo o auxílio necessário! 😊

🕒 Aproveite seu teste de 3 dias!

www.seusite.com.br
```

> ℹ️ O texto acima é um **exemplo**. O que vale é o que está no campo de mensagem da sua tela.

### Passo 5: Testar o envio (recomendado)

1. Role a página até o card **Testar configuração**.
2. Em **Telefone de destino**, digite o número que vai receber o teste (com DDD e código do país, só números — ex.: `5511999999999`).
3. Em **Tipo de notificação**, escolha **Boas-vindas**.
4. Clique em **Enviar teste**.
5. O resultado aparece em uma faixa: **verde** quando deu certo, **vermelha** quando falhou.

> ✅ Deu certo quando a mensagem chega no WhatsApp informado.
>
> ℹ️ O teste usa dados fictícios e **não cria empresas, faturas nem eventos reais**. Veja todos os detalhes em [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md).

***

## 🔤 Variáveis disponíveis na mensagem

Use as seguintes variáveis para personalizar a mensagem:

| Variável | Vira, na mensagem |
| --- | --- |
| `{{nomeempresa}}` | Nome da empresa |
| `{{nomeresponsavel}}` | Nome do responsável |
| `{{email}}` | E-mail cadastrado |
| `{{senha}}` | Senha de acesso |
| `{{number}}` | Número do WhatsApp |

> 💡 Também é possível inserir pelo botão de **Variáveis** ao lado do campo: ele coloca a variável na posição do cursor.

***

## 💾 O que acontece ao mudar

* As alterações são **gravadas na hora**: ao mudar a chave ou o texto, aparece o aviso **"Configuração alterada!"**;
* Não existe botão "Salvar" nesta opção;
* A mensagem vale para **todos os novos testes** solicitados a partir de então.

***

## 🆘 Problemas comuns

### A opção de boas-vindas não aparece

Ligue **Permitir solicitação de teste** em **Painel SaaS → Sistema → Configuração de Teste**. O bloco de boas-vindas só aparece com essa opção ligada.

### O menu de teste não deixa escolher "Boas-vindas"

A tela mostra o motivo:

* **"Ative a notificação correspondente e salve antes de testar."** — ligue a chave de boas-vindas;
* **"Preencha a mensagem deste tipo de notificação e salve antes de testar."** — escreva a mensagem.

### O teste falha

Confira a lista de erros comuns em [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md), incluindo **Token rejeitado**, **Sessão desconectada ou API inativa**, **JSON inválido** e **URL inacessível ou não encontrada**.

### A mensagem chega sem as informações da empresa

Confira se as variáveis estão escritas exatamente no formato `{{nomeempresa}}`, com as duas chaves de cada lado, ou use o botão de **Variáveis** para inserir.

***

## ❔ O que não é possível confirmar

* Quais dados fictícios o teste coloca no lugar das variáveis (nome da empresa, senha etc.);
* Se o botão **Montar JSON** funciona com o envio em JSON desligado — pela tela, ele fica apagado e mostra "Ative o envio em JSON para montar a mensagem.";
* Se a mensagem de boas-vindas é enviada em todos os caminhos de solicitação de teste (página pública, API etc.) — o frontend só confirma o cadastro pela página de teste.

***

## 📚 Veja também

* [Integração API — Envio de Mensagens e Alertas](README.md)
* [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md)
* [Assistente de API e Montar JSON](assistente-de-api-e-montar-json.md)
* [Integração API — Envio de Mensagens e Alertas (Formato JSON)](integracao-api-envio-de-mensagens-e-alertas-formato-json.md)
* [Verificação de Contato no Cadastro de Teste](../verificacao-de-contato-no-cadastro-de-teste.md)
