# Envio WhatsApp aviso fatura em aberto

Siga estes passos simples para configurar o envio de aviso de fatura em aberto:

#### Passo 1: Acessar as Notificações WhatsApp

1. Acesse **Painel SaaS → Comunicação → Notificações WhatsApp**

#### Passo 2: Configurar URL e Token da API

1. Preencha o campo **URL DA API** com a URL da API que receberá os envios
2. Preencha o campo **Token** com o token da API

> 💡 Se preferir, abra **Assistente de API (opcional)**, escolha a API e clique em **Usar esta API** para preencher os dois campos. Veja [Assistente de API e Montar JSON](assistente-de-api-e-montar-json.md).

<figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

#### Passo 3: Habilitar o aviso de fatura em aberto

1. Habilite a opção **"Habilitar envio WhatsApp aviso fatura em aberto"**

Será enviado um WhatsApp **7 dias, 3 dias, 1 dia e no dia do vencimento** da fatura em aberto.

#### Passo 4: Personalizar a mensagem

No campo da mensagem você pode:

* **Digitar** o texto normalmente;
* **Inserir variáveis** pelo botão redondo de variável (`mdi-variable`);
* **Inserir emoji** pelo botão redondo da carinha feliz;
* Com **Habilitar envio no formato JSON** ligado, clicar em **Montar JSON** para gerar um JSON de texto, um template oficial aprovado ou um modelo da API Plus.

As alterações são gravadas na hora — aparece o aviso **"Configuração alterada!"**.

#### Mensagem padrão

```
💰 Aviso Importante — Fatura Disponível! 💰

Olá! 👋 Sua fatura já está disponível para pagamento diretamente na opção *Financeiro* do sistema.
Acesse sua conta e confira os detalhes.

👉 www.seusite.com.br

Se precisar de qualquer ajuda, nossa equipe de suporte está à disposição! 😊
```

> ℹ️ O texto acima é um **exemplo**. O que vale é o que está no campo de mensagem da sua tela.

Suporta variáveis para personalizar a mensagem.

#### Passo 5: Testar o envio (recomendado)

1. No card **Testar configuração**, no fim da página, informe o **Telefone de destino** (com DDD e código do país, só números).
2. Em **Tipo de notificação**, escolha **Fatura próxima do vencimento**.
3. Clique em **Enviar teste** e confira a faixa de resultado (verde ou vermelha).

> ℹ️ Se a opção não estiver disponível, a tela informa o motivo: ative a notificação e preencha a mensagem antes de testar.
>
> Veja [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md).

#### Aviso de cobrança vencida

Depois do vencimento, existe uma opção separada: **"Habilitar avisos automáticos de cobrança vencida"**. Nela você monta uma lista de avisos por quantidade de dias após o vencimento e precisa clicar em **Salvar avisos** para gravar. Veja em [Integração API — Envio de Mensagens e Alertas](README.md) e teste com o tipo **Cobrança vencida**.
