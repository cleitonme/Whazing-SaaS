---
description: >-
  Como usar o card "Testar configuração" para enviar uma mensagem de teste das
  notificações do WhatsApp, incluindo a mensagem de boas-vindas, e conferir o
  resultado.
---

# 🧪 Testar Notificações WhatsApp (mensagem de teste)

> **Em palavras simples:** antes de depender das notificações automáticas, você pode pedir ao sistema para **mandar uma mensagem de teste** para o seu próprio WhatsApp. Se ela chegar, a configuração está funcionando. Se não chegar, a tela mostra o motivo.

> 👤 **Quem usa esta tela:** o **administrador do SaaS**.

***

## 📍 Onde fica

```text
Painel SaaS → Comunicação → Notificações WhatsApp → card "Testar configuração"
```

O card fica **no fim da página**, abaixo das opções de notificação.

***

## 🧭 O que o card mostra

| Item | O que é |
| --- | --- |
| **Como configurar e testar (guia rápido)** | Um bloco que abre e fecha com 4 passos e uma lista de erros comuns |
| Aviso azul | "Nenhuma mensagem é enviada sozinha. O teste só acontece quando você clicar em Enviar teste e usa dados fictícios, sem criar empresas, faturas ou eventos reais." |
| **Telefone de destino** | O número que vai receber o teste |
| **Tipo de notificação** | Qual mensagem você quer testar |
| **Enviar teste** | Botão que dispara o envio |
| Faixa de resultado | Verde quando deu certo, vermelha quando falhou |

***

## 🪜 Passo a passo

1. Abra **Painel SaaS → Comunicação → Notificações WhatsApp**.
2. Confira a **URL DA API** e o **Token** (ou use o **Assistente de API (opcional)** — veja [Assistente de API e Montar JSON](assistente-de-api-e-montar-json.md)).
3. Ligue a notificação que quer testar e preencha a mensagem dela.
   * No caso de **boas-vindas**, veja também [Mensagem de boas-vindas teste](mensagem-boas-vindas-teste.md).
   * No caso de **cobrança vencida**, é preciso adicionar pelo menos um aviso e clicar em **Salvar avisos** (esse bloco tem botão de salvar próprio).
4. No card **Testar configuração**, digite o **Telefone de destino**.
5. Escolha o **Tipo de notificação**.
6. Clique em **Enviar teste**.
7. Leia o resultado na faixa que aparece abaixo do botão.

> ✅ Deu certo quando a mensagem chega no WhatsApp informado e a faixa fica **verde**.

> ℹ️ **As alterações são gravadas na hora.** Não existe botão "Salvar" geral: ao mudar um campo, o sistema grava e mostra o aviso **"Configuração alterada!"**. A exceção é a lista de **cobrança vencida**, que tem o botão **Salvar avisos**.

***

## 📱 Regras do telefone de destino

| Situação | Mensagem que aparece |
| --- | --- |
| Campo vazio | **Informe o telefone de destino.** |
| Menos de 8 ou mais de 15 dígitos | **Telefone inválido. Informe entre 8 e 15 dígitos, com DDD e código do país.** |

* A dica do campo diz: **"Com DDD e código do país, apenas números. Ex.: 5511999999999."**
* Ao digitar, a tela **remove tudo o que não é número**.
* O campo aceita até 20 caracteres digitados.

***

## 🔔 Tipos de notificação para testar

| Opção no menu | O que envia |
| --- | --- |
| **Boas-vindas** | A mensagem de boas-vindas do cadastro de teste |
| **Boas-vindas (afiliado)** | A mensagem enviada ao cadastrar um afiliado |
| **Fatura próxima do vencimento** | O aviso de fatura em aberto |
| **Confirmação de pagamento** | A mensagem enviada após a confirmação do pagamento |
| **Cobrança vencida** | Um aviso de cobrança vencida. Aparece um item para **cada aviso salvo**, com a quantidade de dias: **Cobrança vencida (3 dias)**, por exemplo |

### Quando a opção fica indisponível

O menu mostra o motivo quando o tipo não pode ser testado:

| Motivo | O que fazer |
| --- | --- |
| **Ative a notificação correspondente e salve antes de testar.** | Ligue a chave da notificação na parte de cima da página |
| **Preencha a mensagem deste tipo de notificação e salve antes de testar.** | Escreva a mensagem do tipo escolhido |
| **Adicione e salve ao menos um aviso de cobrança vencida antes de testar.** | Em **Cobrança vencida**, clique em **Adicionar aviso** e depois em **Salvar avisos** |

> 💡 O tipo **Boas-vindas** depende do bloco de boas-vindas aparecer na tela. Esse bloco só aparece quando **Permitir solicitação de teste** está ligado em **Painel SaaS → Sistema → Configuração de Teste**.

***

## 📋 O guia rápido que a própria tela mostra

O bloco **Como configurar e testar (guia rápido)** resume o caminho:

1. Conecte o WhatsApp em **Sessões** e deixe o canal conectado. Em **Automação e Integrações - API**, crie ou abra uma API vinculada a esse canal e copie a URL e o token gerados.
2. Cole a URL no campo **URL DA API** e o token no campo **Token** desta página, ou use o assistente para selecionar uma API e clicar em **Usar esta API**. O sufixo `/apioficial` (WABA/Hub) ou `/apiplus` (WhatsApp Plus) é sugerido automaticamente. Ligue o **envio no formato JSON** somente se o seu provedor exigir JSON.
3. Ative o tipo de notificação desejado e escreva a mensagem. Use **Montar JSON**, se quiser, para gerar um JSON de texto, um template oficial aprovado ou um modelo da API Plus; você pode editar o resultado. Para cobrança vencida, salve também a lista de avisos.
4. Digite o telefone de destino com DDD e código do país (somente números, de 8 a 15 dígitos), escolha o tipo de notificação e clique em **Enviar teste**. Aguarde a confirmação na tela. Dados como nome da empresa, valores e vencimento são fictícios.

> ℹ️ A tela avisa: *"Esta tela não fornece credenciais de provedores externos. A URL e o token vêm da API cadastrada em Automação e Integrações - API ou do provedor que você contratou; se não souber qual usar, confirme com quem administra a integração."*

***

## 🆘 Erros mais comuns (e o que conferir)

| Mensagem na lista de erros | O que conferir |
| --- | --- |
| **Token rejeitado** | Confira se copiou o token correto e se a API está ativa |
| **Sessão desconectada ou API inativa** | Reconecte o canal em **Sessões** e confira a API vinculada |
| **Configuração incompleta ou notificação desativada** | Preencha URL, token e a mensagem e salve antes de testar |
| **JSON inválido** | Com o envio JSON ligado, a mensagem precisa ser um JSON válido; use **Montar JSON** ou desligue a opção se o seu provedor usa texto simples |
| **URL inacessível ou não encontrada** | Confira o endereço configurado e se o servidor está no ar |

### Outros avisos que podem aparecer

| Mensagem | Motivo |
| --- | --- |
| **Escolha um tipo de notificação.** | Nenhum tipo selecionado |
| **Esta notificação não está disponível para teste. Confira os campos acima.** | O tipo escolhido está indisponível |
| **Não foi possível concluir o teste de envio.** | O servidor respondeu sem um resultado válido |
| **Não foi possível falar com o servidor. Verifique sua conexão e tente novamente.** | Falha de conexão entre o navegador e o sistema |

O resultado aparece em uma faixa verde (com ícone de confirmação) ou vermelha (com ícone de alerta). Use o **X** da faixa para fechá-la.

***

## ❔ O que não é possível confirmar

* Se o teste usa os valores **já gravados** ou o texto que está sendo digitado no momento — a tela grava cada campo assim que ele muda, então na prática os dois costumam coincidir, mas o texto da dica só confirma "configuração atual";
* Quais **dados fictícios** exatos o sistema coloca no lugar das variáveis (nome da empresa, valores, vencimento) — a tela só informa que são fictícios;
* Se o tipo **Boas-vindas** aparece no menu mesmo com **Permitir solicitação de teste** desligado em **Configuração de Teste** (o bloco de boas-vindas fica escondido nesse caso, então a opção tende a ficar indisponível por falta de mensagem).

***

## 📚 Veja também

* [Integração API — Envio de Mensagens e Alertas](README.md)
* [Mensagem de boas-vindas teste](mensagem-boas-vindas-teste.md)
* [Assistente de API e Montar JSON](assistente-de-api-e-montar-json.md)
* [Integração API — Envio de Mensagens e Alertas (Formato JSON)](integracao-api-envio-de-mensagens-e-alertas-formato-json.md)
* [Envio WhatsApp aviso fatura em aberto](envio-whatsapp-aviso-fatura-em-aberto.md)
* [Verificação de Contato no Cadastro de Teste](../verificacao-de-contato-no-cadastro-de-teste.md)
