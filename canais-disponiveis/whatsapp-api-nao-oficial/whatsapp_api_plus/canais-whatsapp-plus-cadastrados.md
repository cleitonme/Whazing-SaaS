---
icon: display-code
---

# Canais WhatsApp Plus Cadastrados

Essa opção exibe a **lista de todos os canais WhatsApp Plus cadastrados no sistema**, facilitando a **localização, conferência e manutenção** dos canais.

Ela fica no **Painel SaaS → WhatsApp Plus**, no card **"Canais WhatsApp Plus Cadastrados"**, logo abaixo das áreas de configuração do servidor e dos tokens.

Ela é especialmente útil quando for necessário **ajustar alguma informação**, como:

* 🔑 Trocar uma **key/token**
* 🌐 Alterar o **servidor**
* ✏️ Corrigir algum **dado cadastrado incorretamente**

<br>

<figure><img src="../../../.gitbook/assets/image (62).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (2) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

***

## 📋 O que a lista mostra

| Coluna | O que mostra |
| --- | --- |
| **Empresa:** | A empresa dona do canal. |
| **Nome do Canal** | O nome do canal cadastrado. |
| **Server** | O servidor Plus usado pelo canal (ex.: `server6`). |
| **URL** | O endereço salvo do servidor, quando houver. |
| **Token** | O token atual do canal. |
| **Status** | A situação do canal, como aparece no sistema (`CONNECTED`, `OPENING`, etc.). |
| **Ações** | O ícone de lápis para **editar** o canal. |

* Em **CONNECTED** o status aparece em verde;
* em **OPENING**, em laranja;
* nos demais casos, em vermelho.

***

## ✏️ Como editar um canal

1. Clique no ícone de lápis na linha do canal.
2. A janela **"Editar Canal WhatsApp Plus"** abre com:
   * **Empresa** e **Nome do Canal** somente para leitura;
   * **Servidor:** escolha entre **Server 1** até **Server 8** ou **Custom**;
   * **URL:** só aparece quando o servidor escolhido é **Custom** (ex.: `https://seu-servidor.com`);
   * **Token:** campo do token do canal.
3. Clique em **Salvar**.

Regras da janela:

* **Servidor** e **Token** são obrigatórios.
* Quando o servidor é **Custom**, a **URL** também é obrigatória.
* Ao salvar, aparece o aviso **"Canal atualizado com sucesso"**.

> ⚠️ **Atenção à lista de servidores:** na janela de edição do canal aparecem **Server 1 a Server 8 e Custom**. Já no cadastro de token manual aparecem também **Free** e **Server alternativo**. A tela não explica essa diferença; se precisar usar `Free` ou `Server alternativo` em um canal, confirme com o suporte.

***

## ✅ Benefícios

* Visão geral de todos os canais Plus
* Facilidade para manutenção e ajustes rápidos
* Agilidade na administração dos canais
* Menos erros operacionais no dia a dia

***

## 📚 Veja também

* [WhatsApp API PLUS](README.md)
* [Gerenciador API Plus](gerenciador-api-plus.md)
* [Gerenciamento de Tokens Plus](gerenciamento-de-tokens-plus.md)
* [Geração Automática de Token](geracao-automatica-token.md)
