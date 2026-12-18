# Integração API — Envio de Mensagens e Alertas

O sistema permite enviar **notificações automáticas via WhatsApp**, como novos cadastros, avisos de vencimento e outros comunicados administrativos.

Para isso, é necessário configurar um canal de API que receba os envios.

***

## Onde configurar

Acesse:

**Painel SaaS → Comunicação → Notificações WhatsApp**

> Configure o canal utilizado para enviar notificações automáticas da plataforma, como novos cadastros, avisos de vencimento e outros comunicados administrativos.

***

## Atalhos da tela

### Assistente de API (opcional)

No topo da página. Permite escolher uma API já cadastrada na empresa e clicar em **Usar esta API** para preencher e gravar **URL DA API** e **Token** automaticamente. O preenchimento manual continua valendo.

### Montar JSON

Abaixo de cada campo de mensagem. Com **Habilitar envio no formato JSON** ligado, abre a janela que gera o JSON a partir de:

* **Texto da mensagem atual**;
* **Template oficial aprovado (WABA/Hub)**;
* **Modelo API Plus (Postman)** (Botão, Lista, Link ou Botão dinâmico).

### Testar configuração

No fim da página. Envia uma **mensagem de teste** para um telefone informado, usando o tipo de notificação escolhido. Nenhuma mensagem é enviada sozinha e o teste usa dados fictícios.

Detalhes em [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md).

***

## Campos principais

### URL DA API

Informe a URL da API que receberá os envios.

### Token

Informe o token da API.

***

## Opções disponíveis

### Habilitar envio no formato JSON

Os dados enviados pela API serão no formato **JSON**, útil para integração com APIs de botões ou com a API oficial do WhatsApp (templates).

### Habilitar envio WhatsApp enviar solicitar teste

Vai enviar um WhatsApp de **boas-vindas** quando um novo teste for solicitado.

> 💡 Esta opção só aparece quando **Permitir solicitação de teste** está ligado em **Painel SaaS → Sistema → Configuração de Teste**.

### Habilitar envio WhatsApp aviso fatura em aberto

Vai enviar um WhatsApp **7 dias, 3 dias, 1 dia e no dia do vencimento** da fatura em aberto.

### Habilitar envio WhatsApp confirmando pagamento

Envia uma mensagem no WhatsApp após a **confirmação do pagamento** da fatura.

### Habilitar avisos automáticos de cobrança vencida

Envia mensagens de cobrança **1 ou mais dias após o vencimento**, uma única vez por fatura e por prazo configurado.

Ao ligar esta opção, a tela mostra uma lista de avisos. Para cada aviso:

| Campo | O que é |
| --- | --- |
| **Dias após o vencimento** | Quantos dias depois do vencimento o aviso é enviado (número inteiro maior que zero) |
| Mensagem | O texto que será enviado |

* **Adicionar aviso** cria um novo aviso (até **20**);
* O ícone de lixeira (**Remover aviso**) apaga o aviso da lista;
* **Salvar avisos** grava a lista. **Os avisos só passam a valer depois de clicar neste botão**;
* A mesma quantidade de dias **não pode se repetir**, e nenhuma mensagem pode ficar em branco.

Mensagens de erro que a tela mostra ao salvar: **"Informe dias válidos (número inteiro maior que zero)"**, **"Não é permitido repetir a quantidade de dias"** e **"Toda mensagem de aviso é obrigatória"**.

### Enviar mensagem WhatsApp ao cadastrar afiliado

Mensagem enviada quando um novo **afiliado** se cadastra pela página pública.

Usa as mesmas configurações de URL/token acima.

***

## Guias

* [Integração API — Envio de Mensagens e Alertas (Formato JSON)](integracao-api-envio-de-mensagens-e-alertas-formato-json.md)
* [Mensagem de boas-vindas teste](mensagem-boas-vindas-teste.md)
* [Envio WhatsApp aviso fatura em aberto](envio-whatsapp-aviso-fatura-em-aberto.md)
* [Testar Notificações WhatsApp](testar-notificacoes-whatsapp.md)
* [Assistente de API e Montar JSON](assistente-de-api-e-montar-json.md)
