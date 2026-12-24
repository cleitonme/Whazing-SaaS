# Canais Adicionais (venda aos seus clientes)

Os **Canais Adicionais** são uma forma de você, **dono do SaaS**, vender canais extras aos **seus clientes** sem precisar mudar o plano deles.

O plano de cada cliente inclui uma **quantidade de canais** — por exemplo, 2, 5 ou 10. Quando essa quantidade acaba, em vez de trocar de plano, o cliente pode contratar **canais adicionais**: uma oferta **criada por você**, com o **valor que você definir** para cada tipo de canal, cobrada pelo seu financeiro.

> 💡 **Em resumo:** você monta a oferta (tipo de canal + valor), disponibiliza para os planos que quiser e o cliente contrata direto pelo sistema — sem chamado, sem liberação manual, com o pagamento caindo no seu financeiro.

> ⚠️ **Importante:** a oferta de canais adicionais **não é uma venda do Whazing ao cliente final**. Quem cria, define os preços e cobra é **você (dono do SaaS)**. Por isso, os valores e as opções são seus — e podem ser diferentes a qualquer momento.

***

## 🏢 Quem define tudo isso?

O fluxo tem duas pontas — e as duas são suas:

**Você (dono do SaaS) — configura a oferta:**

* cria os adicionais de canal que quiser vender (isso é feito na página [**🛒 Adicionais**](adicionais.md));
* define o **tipo** de cada adicional (WhatsApp Plus, WhatsApp Oficial, Instagram, Facebook ou canais em geral);
* define o **valor** de cada um;
* escolhe em quais planos o adicional fica disponível;
* recebe os pagamentos pelo **seu financeiro** (gateway, PIX etc. configurados por você no sistema).

**Seu cliente — contrata:**

* visualiza somente o que você **disponibilizou** para o plano dele;
* contrata o adicional pelos lugares que o sistema oferece (catálogo de canais ou Financeiro);
* após a contratação, utiliza o canal liberado normalmente — sem abrir chamado.

> 💡 Se você adquiriu o **white label**, essa revenda fica ainda mais completa: a plataforma aparece para o cliente como sua, e os canais adicionais são ofertas suas com os seus preços.

***

> 💡 **Exemplo pronto (Hub MultiAPIWA):** plano com **1 canal** no total e **Instagram = 0**; adicionais **Canal adicional R$ 59,90** e **Instagram R$ 99,90**. Cliente sem canal que adiciona Instagram paga **R$ 99,90/mês**; cliente que já tem 1 WhatsApp paga **R$ 59,90 + R$ 99,90 = R$ 159,80/mês**. O passo a passo completo está em [Ativar e vender o Hub MultiAPIWA](../../canais-disponiveis/hubs/multiapiwa/ativacao.md) (seção **Vender o canal como adicional**).

***

## 🧩 O que são canais adicionais?

Pense assim:

* **Canais incluídos no plano:** a quantidade que já vem na mensalidade que o cliente paga a você. Ele conecta sem pagar nada a mais.
* **Canais adicionais:** quantidades extras que **você disponibilizou para venda** — contratadas separadamente quando o plano acaba.

**Exemplo:** o plano do cliente inclui 3 canais e ele já usa os 3. Chegou um novo número na empresa dele? Em vez de migrar de plano, ele contrata **+1 canal adicional** — pelo valor que **você definiu** para esse tipo de canal — e segue o atendimento.

***

## 💰 Cada tipo de canal pode ter um valor diferente

Um detalhe importante: **você pode criar um adicional para cada tipo de canal**, cada um com **valor próprio**. Os tipos de canal que o sistema trabalha são:

* **WhatsApp Plus** — WhatsApp com botões, listas e recursos interativos;
* **WhatsApp Oficial (WABA)** — a conexão oficial do WhatsApp;
* **Instagram**;
* **Facebook**;
* **Outros tipos de canais** — o adicional geral de canais, usado para os demais tipos (como conexões não oficiais, Telegram, WebChat e outros).

Ou seja: um WhatsApp Oficial pode custar diferente de um canal comum — e o preço de cada um é sempre mostrado na tela antes do cliente confirmar.

> ⚠️ Os valores são **definidos por você**. **O preço exato aparece sempre na tela de contratação**, antes de o cliente confirmar a compra.

***

## 🛒 O que o seu cliente verá ao adicionar um canal

O caminho mais comum de contratação é **direto na tela de Canais**, quando o cliente está conectando um canal novo. O próprio sistema avisa se precisará de um adicional e já oferece a contratação — sem chamado para você.

### 1. Abra a lista de canais

No menu, acesse **Canais** e clique no botão de **adicionar novo canal**.

### 2. Escolha o canal no catálogo

A tela **"Escolha o canal que deseja conectar"** mostra os canais disponíveis: WhatsApp, Instagram, Facebook e outros.

Ao escolher uma categoria, você verá as opções de conexão — por exemplo, em **WhatsApp**, pode aparecer **WhatsApp Oficial**, **WhatsApp Plus** e outras.

### 3. Veja o selo do canal

Cada canal mostra uma informação sobre a disponibilidade no seu plano:

| Selo na tela                                     | O que significa                                                                                                     |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Botão **"Usar este canal"** (sem aviso)          | O canal está disponível dentro do plano do cliente. Conecta sem custo extra                                         |
| **"Adicionar por R$ X/mês"**                     | O limite para este tipo acabou, mas existe adicional disponível — clicando, o sistema oferece a contratação na hora |
| **"É necessário aumentar seu limite de canais"** | O limite geral de canais do plano acabou. A contratação também é oferecida no clique                                |
| **"Não disponível no seu plano"**                | Este tipo de canal não foi disponibilizado no plano — nesse caso, o cliente procura o suporte                       |

<figure><img src="../../.gitbook/assets/whatsappadicional.png" alt=""><figcaption></figcaption></figure>

### 4. Clique em "Usar este canal"

Ao clicar, uma das duas coisas acontece:

* **Se há vaga no plano:** a configuração do canal abre normalmente. ✅
* **Se é necessário um adicional:** a tela de **contratação do adicional** aparece automaticamente. Siga para a próxima seção.

***

## 💳 Como funciona a contratação (e para onde vai o dinheiro)

Quando a contratação é necessária, o sistema mostra a tela **"Você atingiu o limite do seu plano"** com o título **"Liberar canal"**. Nela o cliente confere:

* **O canal que está contratando** — por exemplo, "WhatsApp Oficial (WABA)";
* **O preço:** **"R$ X/mês"** — o valor que **você definiu**;
* **"Total: R$ X/mês"** — o total mensal que ficará na fatura dele;
* **"Hoje (pró-rata): R$ X"** — o valor de hoje, proporcional aos dias restantes do período;
* **"Próxima renovação: R$ X"** — o valor cheio a partir da próxima renovação.

Em seguida, ele clica em **"Continuar para pagamento"** e **"Confirmar compra"** — e a cobrança é gerada **no seu financeiro**, pelo gateway de pagamento que você configurou no sistema.

### 📱 Formas de pagamento

Após confirmar, a fatura é gerada no **seu financeiro** e o cliente recebe as opções de pagamento disponíveis nele:

* **PIX** — com QR Code para escanear ou código para copiar e colar;
* **Link de pagamento** — abre em uma nova aba, na página do meio de pagamento;
* **Chave PIX manual** — em valores maiores, pode aparecer uma chave PIX para pagamento manual, com envio do comprovante ao suporte.

> 💡 Se você clicar em comprar novamente sem ter pago a fatura anterior, o sistema reabre **a mesma fatura** — não são geradas cobranças duplicadas.

### ⚠️ Preciso de mais de um adicional? (compra combinada)

Pode acontecer de faltarem **dois limites ao mesmo tempo**: o limite do tipo de canal **e** o limite geral de canais do plano. Nesse caso, o sistema junta tudo em **uma única tela e uma única fatura**, mostrando cada item com o preço e o **"Total: R$ X/mês"** — você paga uma vez só, e não duas.

***

## ⚡ A ativação é automática?

**Sim, não é preciso abrir chamado nem esperar alguém liberar manualmente.** O que acontece depende do campo **"Exigir pagamento antes de liberar"**, definido por você no adicional:

### Situação 1 — Adicional que exige pagamento antes de liberar

O sistema informa:

> **"Fatura gerada. O adicional será liberado assim que o pagamento for confirmado."**

Assim que o pagamento é confirmado, **o adicional é liberado automaticamente** e o canal fica disponível para uso.

### Situação 2 — Adicional liberado na hora

O sistema informa:

> **"Adicional já está ativo! Finalize o pagamento para manter o acesso."**

Ou seja: **o canal já pode ser usado imediatamente** — o pagamento só precisa ser concluído depois para manter o acesso.

> 💡 **Importante:** em ambos os casos, quando a contratação é feita durante a adição de um canal, **a configuração do canal continua automaticamente de onde parou** — o cliente não precisa começar de novo.

***

## ➕ Depois da contratação: como conectar o canal

O caminho completo fica assim:

```
O cliente adiciona um canal
        ↓
O sistema mostra o adicional correspondente (com o seu preço)
        ↓
O cliente confirma a compra e o pagamento
        ↓
O adicional é liberado (na hora ou após a confirmação do pagamento)
        ↓
A configuração do canal continua normalmente
        ↓
Canal conectado — e o valor entra no seu financeiro 🎉
```

O cliente também pode contratar **antes** de adicionar o canal — ou contratar mais de um canal de uma vez — pela área **Financeiro** dele (próxima seção).

***

## 🧾 Contratando pela área Financeiro do cliente

> ℹ️ A visão geral de todas as seções da página está em [💳 Área Financeiro do Cliente (Faturas e Mensalidades)](../area-financeiro-do-cliente.md).

Além da contratação durante a adição do canal, existe uma área própria onde o cliente contrata canais:

1. O cliente acessa o menu **Financeiro**.
2. Localiza a seção **"Canais adicionais"** — com a descrição _"Adicione mais canais ao seu plano quando precisar."_
3. Cada tipo de canal aparece em um card com:
   * O **preço por canal** (no formato **"R$ X / canal / mês"**) — o valor que **você definiu**;
   * A mensagem **"Seu plano permite {canal}."**;
   * A quantidade já contratada, quando houver — **"{quantidade} canal(is) contratado(s) — R$ X/mês"**.
4. Ele clica em **"+ Adicionar canal"** no card do tipo desejado e segue a tela de confirmação e pagamento.

<figure><img src="../../.gitbook/assets/mensalidadecanais.png" alt=""><figcaption></figcaption></figure>

> 💡 Os cards só aparecem para os tipos de canal que **você disponibilizou** para o plano do cliente — nada de opções que não funcionariam.

***

## 🧪 Exemplos práticos

### Exemplo 1 — WhatsApp Oficial com valor próprio

Você criou um adicional do tipo **WhatsApp Oficial (WABA)** com o valor que definiu. A empresa cliente já usa os 3 canais do plano e quer conectar um **WhatsApp Oficial**.

1. Em **Canais**, eles clicam em adicionar novo canal e escolhem **WhatsApp**.
2. Selecionam **WhatsApp Oficial**. O card mostra **"Adicionar por R$ 49,90/mês"** _(valor de exemplo — o real é o que você cadastrou no adicional)_.
3. Ao clicar em **"Usar este canal"**, aparece a tela **"Liberar canal"** com o total e o valor proporcional do dia.
4. Após **"Continuar para pagamento"** e o PIX, o adicional é liberado conforme a configuração que você definiu (na hora ou após o pagamento).
5. A configuração do WhatsApp Oficial continua automaticamente — e o valor entra no **seu financeiro**. 🎉

### Exemplo 2 — Dois limites ao mesmo tempo

O plano acabou **no geral** e também **no tipo WhatsApp Plus**. Ao tentar adicionar um WhatsApp Plus, o sistema mostra **uma única tela de compra** com os dois itens e o total mensal — uma fatura só, um pagamento só. Depois do pagamento, a configuração do canal segue normalmente.

***

## 🆘 Problemas comuns

### "Aparece 'Não disponível no seu plano'"

Esse tipo de canal não foi disponibilizado no plano do cliente. Se você quer vender esse tipo, crie o adicional correspondente (página [**🛒 Adicionais**](adicionais.md)) e verifique se o plano dele tem o tipo habilitado com **"Ativar limite de canais por tipo"** ligado.

### "Não aparece a seção 'Canais adicionais' no Financeiro do cliente"

Ela só aparece quando existem adicionais de canal disponíveis para o plano. Verifique se você criou o adicional e o vinculou aos **Planos disponíveis** corretos.

### "Comprei, mas o canal ainda não abre"

* Se o adicional **exige pagamento**, ele só é liberado **após a confirmação do pagamento** — verifique se a fatura foi paga;
* Já pagou? Atualize a página e tente novamente. Persistindo, o cliente deve contatar o seu suporte com o número da fatura.

### "Paguei o PIX, mas não confirmou ainda"

A confirmação é automática após o pagamento ser processado pelo meio de pagamento. Se demorar, o cliente guarda o comprovante e aciona o seu suporte.

### "O cliente quer 3 canais de uma vez"

Ele repete a contratação pelo **Financeiro → Canais adicionais** (um clique de **"+ Adicionar canal"** por canal) ou contrata durante a adição de cada canal. Cada contratação gera sua fatura no seu sistema.

***

## ❓ Perguntas frequentes

#### Onde eu crio os adicionais de canal?

Na página [**🛒 Adicionais**](adicionais.md), aqui no módulo **Criação de Planos - Financeiro**. Você escolhe o tipo de canal, define o valor mensal e seleciona os planos em que ele fica disponível.

#### Quem define os preços dos canais adicionais?

**Você.** Cada adicional tem o valor que você cadastrar. Por isso a oferta é sua — o preço que o cliente vê é o que aparece na tela de contratação.

#### O Whazing vende canais direto para o meu cliente?

Não. O Whazing fornece a estrutura para **você** criar e vender os adicionais aos seus clientes. A oferta, o preço e a cobrança são seus.

#### O valor do canal adicional é igual para todos os tipos?

Não precisa ser. **WhatsApp Plus**, **WhatsApp Oficial (WABA)**, **Instagram** e **Facebook** podem ter preços diferentes entre si — definidos por você. O preço de cada tipo aparece sempre na tela antes de o cliente confirmar.

#### O que é o valor "pró-rata"?

É a parte proporcional que o cliente paga pelo período atual. Se contratar no meio do mês, paga apenas os dias restantes. Na próxima renovação, o valor cheio entra na fatura.

#### O cliente consegue usar o canal na hora da compra?

Depende do campo **"Exigir pagamento antes de liberar"** do adicional. Se **desligado**, o canal fica disponível imediatamente e o pagamento é finalizado depois. Se **ligado**, a liberação acontece assim que o pagamento for confirmado.

#### O cliente precisa pedir liberação ao suporte?

Não. A contratação é feita por ele mesmo, dentro do sistema, para os adicionais que você disponibilizou. O suporte só é necessário nos casos de canal "Não disponível no seu plano".

#### E se o cliente já tiver uma fatura em aberto desse adicional?

O sistema reabre **a mesma fatura** para pagamento — não cria uma nova.

#### O cliente pode contratar pelo Financeiro em vez de esperar o limite estourar?

Sim. A seção **"Canais adicionais"** do **Financeiro** permite contratar a qualquer momento, mostrando preço por canal e o que já está contratado.

#### O adicional aparece na mesma fatura do plano?

Sim, o valor mensal do adicional entra junto com a cobrança recorrente do sistema.

#### O que acontece se o cliente não pagar?

Enquanto a fatura estiver em aberto, o acesso ao adicional segue o campo **"Exigir pagamento antes de liberar"**: nos adicionais com liberação imediata, o pagamento precisa ser finalizado para manter o acesso.
