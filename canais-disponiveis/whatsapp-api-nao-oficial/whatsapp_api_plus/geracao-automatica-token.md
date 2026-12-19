---
icon: key
---

# Geração Automática de Token

Esta configuração está disponível no **Painel SaaS → WhatsApp Plus** (card "WhatsApp Plus"), no card **Configuração Admin Uazapi**.

Com essa configuração ativada, ao **cadastrar um novo canal**, o sistema irá:

1. Gerar automaticamente um **token no seu servidor Uazapi**
2. Cadastrar esse token automaticamente no **Whazing**

Isso torna o processo de conexão **mais simples, rápido e transparente**, sem necessidade de configurações manuais a cada novo canal.

> 🧭 **Faz parte do Gerenciador API Plus.** Veja o passo a passo da tela em [Gerenciador API Plus](gerenciador-api-plus.md).

***

## ⚙️ O que é necessário para usar?

Para habilitar a geração automática de token, basta:

1. Ligar a chave **UAZAPI** ("Gerar tokens automaticamente").
2. Informar:
   * 🌐 **Server URL UAZAPI** — a URL do seu servidor Uazapi;
   * 🔐 **Admin Token UAZAPI** — o token de administrador desse servidor.

Com apenas esses dois dados, o sistema já consegue criar e registrar os tokens automaticamente.

> 💡 Os campos de URL e token são salvos automaticamente pouco depois de você parar de digitar. Ao ligar a chave UAZAPI, o sistema grava a URL e o token antes de ativar o modo.

### Modos de token

No topo do card aparece o modo atual:

* **Modo: servidor próprio** (chave UAZAPI ligada): os tokens são gerados automaticamente quando um canal é criado. Abaixo você gerencia as instâncias e o servidor. Para usar tokens cadastrados à mão, desligue a chave UAZAPI.
* **Modo: tokens cadastrados manualmente** (chave UAZAPI desligada): os canais usam os tokens do cadastro manual em [Gerenciamento de Tokens Plus](gerenciamento-de-tokens-plus.md). Para gerar tokens automaticamente no seu próprio servidor, ligue a chave UAZAPI e informe a URL e o token de administrador.

> ⚠️ O **Gerenciamento de Tokens Plus** não aparece quando o modo servidor próprio (UAZAPI) está ativado.

***

## 🖥️ Informações do servidor e instâncias

Com o modo servidor próprio ligado, a mesma tela mostra:

* **Situação do servidor:** versão, total de instâncias, conectadas, desconectadas, data center, situação geral, saúde da instância verificada e detalhes técnicos. Também permite **reiniciar o servidor** (em servidor próprio).
* **Instâncias do servidor:** lista das conexões cadastradas no servidor, com nome, situação, canal/empresa que usa a instância e prévia do token. Permite **limpar conexões inativas** e **apagar instâncias**.

> ⚠️ Em **servidor compartilhado do sistema** é possível ver a situação, mas **não apagar instâncias nem reiniciar**.

👉 Detalhes de todos os indicadores e ações em [Gerenciador API Plus](gerenciador-api-plus.md).

***

## ⚠️ Regras importantes

* ✅ Essa configuração **vale somente para novos canais**
* ❌ Canais que já estiverem cadastrados **não serão alterados**
* 🚫 Caso ocorra algum erro ao gerar o token, o canal **não será cadastrado nem atualizado**
* 🔁 Ao desligar a chave UAZAPI, o sistema volta ao **modo de tokens manuais**

***

## 💡 Dica

Recomendado para quem cria vários canais e quer evitar erros manuais na configuração de tokens.

***

## ⚠️ Pontos não confirmados no frontend

* O que acontece com os canais já existentes ao trocar entre modo servidor próprio e modo manual.
* Se a URL do servidor precisa ser HTTPS e se existe algum formato obrigatório para o Admin Token.

***

## 📚 Veja também

* [Gerenciador API Plus](gerenciador-api-plus.md)
* [Gerenciamento de Tokens Plus](gerenciamento-de-tokens-plus.md)
* [Canais WhatsApp Plus Cadastrados](canais-whatsapp-plus-cadastrados.md)
* [WhatsApp API PLUS](README.md)
