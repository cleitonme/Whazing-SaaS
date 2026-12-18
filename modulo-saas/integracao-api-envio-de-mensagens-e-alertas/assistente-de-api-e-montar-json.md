---
description: >-
  Como usar o Assistente de API para preencher URL e token e o botão Montar JSON
  para gerar o texto, um template oficial ou um modelo da API Plus.
---

# 🤝 Assistente de API e Montar JSON

> **Em palavras simples:** esta página explica dois atalhos da tela **Notificações WhatsApp**:
>
> * o **Assistente de API (opcional)**, que preenche **URL** e **Token** sozinho a partir de uma API já cadastrada;
> * o **Montar JSON**, que escreve o JSON da mensagem para você — a partir do texto, de um template aprovado ou de um modelo da API Plus.

> 👤 **Quem usa esta tela:** o **administrador do SaaS**.

***

## 📍 Onde fica

```text
Painel SaaS → Comunicação → Notificações WhatsApp
```

* O **Assistente de API (opcional)** fica **no topo da página**, acima dos campos **URL DA API** e **Token**.
* O botão **Montar JSON** fica **logo abaixo de cada campo de mensagem**.

O **Montar JSON** e o **Assistente de API (opcional)** também aparecem em **Painel SaaS → Sistema → Configuração de Teste**, na mensagem do código por WhatsApp — veja [Verificação de Contato no Cadastro de Teste](../verificacao-de-contato-no-cadastro-de-teste.md).

***

# 🧩 Assistente de API (opcional)

O painel começa fechado. Clique no título para abrir. O texto abaixo do título diz: *"Preencha URL e token com uma API já cadastrada, se quiser."* e *"O preenchimento é opcional. Você pode continuar editando a URL e o token manualmente ou usar uma URL própria (n8n, por exemplo)."*

## Como usar

1. Abra o painel **Assistente de API (opcional)**.
2. No campo **Selecione a API da empresa**, escolha uma API da lista. Cada opção mostra o **nome da API** e o **canal** ligado a ela.
   * A lista é carregada sozinha; para atualizar, clique em **Recarregar APIs**.
   * Se a empresa não tiver nenhuma: **"Nenhuma API cadastrada para esta empresa."**
3. Ao escolher, a tela mostra:
   * **Canal:** nome do canal e uma etiqueta com o tipo;
   * **URL base sugerida:** o endereço que será usado.
4. Clique em **Usar esta API**.
   * Se já existir URL ou token preenchido, aparece a confirmação **"Substituir URL e token atuais?"**: *"A URL e o token atuais serão substituídos pelos da API "{name}". Deseja continuar?"* — clique em **Confirmar**.
   * Ao aplicar, a tela avisa: **"URL e token preenchidos com a API "{name}"."**
5. Os campos **URL DA API** e **Token** ficam preenchidos e gravados. Você ainda pode editá-los à mão.

## Avisos do assistente

| Aviso | Quando aparece | O que fazer |
| --- | --- | --- |
| **Não foi possível carregar as APIs da empresa.** | Erro ao buscar a lista | Tente de novo pelo botão **Recarregar APIs** |
| **Canal não encontrado** | A API aponta para um canal que não está mais na lista | Confira o canal em **Sessões** |
| **Esta API não possui token. Gere um novo token em Automação e Integrações - API.** | A API escolhida está sem token | Gere um token novo e recarregue |
| **Não foi possível montar a URL. Confira a configuração do servidor.** | O sistema não conseguiu montar o endereço | Fale com quem cuida do servidor |

## Dica do sufixo

A própria tela explica:

> *"A URL base é usada para texto. Templates oficiais e modelos Plus ajustam o final para /apioficial ou /apiplus somente com o JSON ativado."*

Ou seja: para mensagens de texto comuns, use a URL base. Para template oficial e modelo Plus com JSON ligado, veja a seção **Ajustar URL** abaixo.

> 💡 Escolher uma API na lista **não altera nada sozinho**. A troca só acontece depois de clicar em **Usar esta API**.

***

# 🧱 Montar JSON

O botão **Montar JSON** fica abaixo de cada campo de mensagem (boas-vindas, confirmação de pagamento, cobrança vencida e afiliado).

* Ele só funciona com **Habilitar envio no formato JSON** ligado. Com a opção desligada, o botão fica apagado e a dica diz: **"Ative o envio em JSON para montar a mensagem."**
* Ele abre a janela **Montar JSON da mensagem**, que diz: *"Escolha um ponto de partida. O JSON gerado vai para o campo de mensagem e pode ser editado livremente."*

## Passo a passo

1. Ligue **Habilitar envio no formato JSON**.
2. No campo da mensagem, clique em **Montar JSON**.
3. Em **Ponto de partida**, escolha uma das três opções:

| Ponto de partida | O que faz | Quando aparece |
| --- | --- | --- |
| **Texto da mensagem atual** | Transforma o texto que já está no campo em um JSON simples (`number` e `body`) | Disponível em canais não oficiais |
| **Template oficial aprovado (WABA/Hub)** | Gera o JSON de um template já aprovado pela Meta | Só com um canal **oficial (WABA/Hub)** selecionado no assistente de API |
| **Modelo API Plus (Postman)** | Gera um modelo pronto da API Plus | Só com um canal **WhatsApp Plus** selecionado no assistente de API |

4. Complete os campos que aparecerem (veja abaixo).
5. Confira o texto em **JSON gerado (editável)**. Você pode corrigir o que quiser ali.
6. Clique em **Usar este JSON**.
   * O JSON é colocado no campo da mensagem e a tela avisa: **"JSON inserido no campo de mensagem."**
   * Se o texto não for um JSON válido, a tela avisa **"O JSON gerado está inválido. Corrija antes de usar."** e não aplica.
7. Para sair sem aplicar, clique em **Cancelar** ou no **X**.

## Se você escolher "Template oficial aprovado (WABA/Hub)"

* A janela busca os templates **aprovados** do canal oficial escolhido no assistente.
* Escolha a **Categoria** e o **Template**.
* O template **hello_world** padrão não aparece na lista.
* Se o canal não estiver selecionado no assistente: **"Selecione uma API de canal WABA ou Hub no assistente para carregar os templates aprovados."**
* Se não houver nenhum aprovado: **"Nenhum template aprovado encontrado para este canal."**
* Se der erro ao carregar: **"Não foi possível carregar os templates do canal."**
* Em canais oficiais, o ponto de partida **Texto da mensagem atual** fica bloqueado, porque a tela mostra o aviso: **"Canal oficial exige template aprovado por causa da janela de 24h do WhatsApp."**

## Se você escolher "Modelo API Plus (Postman)"

Escolha em **Modelo API Plus**:

| Modelo | O que monta |
| --- | --- |
| **Botão** | Mensagem com botões de resposta rápida |
| **Lista** | Mensagem com lista de opções |
| **Link** | Mensagem com botão de link (`cta_url`) |
| **Botão dinâmico** | Mensagem com botões de copiar, ligar e abrir link |

> ℹ️ Os textos dos modelos vêm com exemplos ("Botão 1", "SEU_LINK", etc.). **Troque pelos seus dados** no quadro **JSON gerado (editável)** antes de clicar em **Usar este JSON**.
>
> Se nenhum canal WhatsApp Plus estiver selecionado no assistente, aparece: **"Selecione uma API do canal WhatsApp Plus no assistente para usar os modelos Plus."**

## Ajustar URL (`/apioficial` ou `/apiplus`)

Quando o JSON escolhido precisa de um final diferente na URL, a janela mostra um aviso laranja:

> **"Este JSON precisa que a URL termine com /apioficial."** (ou `/apiplus`)

Clique em **Ajustar URL**. Aparece a confirmação **"Ajustar URL da API?"**: *"A URL atual será ajustada para terminar com /apioficial e salva. Deseja continuar?"*. Ao confirmar, a URL é alterada e gravada, e a tela avisa **"URL ajustada para terminar com /apioficial."**

> ⚠️ A URL é **a mesma** para todas as notificações da página. Ao ajustar o final para `/apioficial` ou `/apiplus`, as mensagens de texto também passam a usar esse endereço.

## Outros botões ao lado da mensagem

Além do **Montar JSON**, os campos de mensagem continuam com os botões redondos:

* **Variáveis** (ícone `mdi-variable`): abre a lista de variáveis e insere a escolhida **onde está o cursor**;
* **Emoji** (ícone de carinha feliz): abre o seletor e insere o emoji **onde está o cursor** (disponível em boas-vindas, confirmação de pagamento e cobrança vencida).

As variáveis disponíveis em cada tipo de mensagem estão em [Formato JSON](integracao-api-envio-de-mensagens-e-alertas-formato-json.md).

***

## 💾 O que acontece ao usar

* **Usar esta API** grava a URL e o token na hora e mostra o aviso com o nome da API escolhida;
* **Usar este JSON** substitui o conteúdo do campo de mensagem pelo JSON e grava a mensagem;
* **Ajustar URL** grava a URL com o novo final depois da confirmação;
* Nenhum desses atalhos envia mensagem. Para testar, use o card **Testar configuração** — veja [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md).

***

## ❔ O que não é possível confirmar

* Se a lista do assistente mostra **todas** as APIs da empresa ou apenas as vinculadas a canais de WhatsApp — o texto da tela diz "API da empresa" e mostra o canal de cada API;
* Se o template gerado preenche corretamente exemplos de mídia (imagem, vídeo, documento) com links reais — o modelo gerado usa links de exemplo (`https://exemplo.com/...`) que você precisa trocar;
* Se todos os provedores aceitam o formato `{"number": "{{number}}", "body": "..."}` gerado em **Texto da mensagem atual** — a tela não valida isso.

***

## 📚 Veja também

* [Integração API — Envio de Mensagens e Alertas](README.md)
* [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md)
* [Mensagem de boas-vindas teste](mensagem-boas-vindas-teste.md)
* [Integração API — Envio de Mensagens e Alertas (Formato JSON)](integracao-api-envio-de-mensagens-e-alertas-formato-json.md)
* [Verificação de Contato no Cadastro de Teste](../verificacao-de-contato-no-cadastro-de-teste.md)
