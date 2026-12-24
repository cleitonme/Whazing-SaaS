---
description: >-
  Como o cliente acompanha e paga as faturas, altera o plano e a recorrência,
  vê adicionais e regulariza o armazenamento pela área Financeiro do painel da
  empresa.
icon: file-invoice-dollar
---

# 💳 Área Financeiro do Cliente (Faturas e Mensalidades)

> 💡 **Em palavras simples:** a área **Financeiro** é o menu do painel da empresa onde o cliente vê a mensalidade do plano, paga as faturas, troca de plano ou de ciclo de cobrança, contrata adicionais e vê as notas fiscais. Quem prepara essa área é o **dono do SaaS** (planos, gateways de pagamento, adicionais, NFS-e e cancelamento).

> 🧭 **Não confunda:** o **Painel SaaS → Comercial → Receitas** é o financeiro do **dono do SaaS** (todas as empresas). Esta página descreve o **menu Financeiro da empresa cliente**: é nele que o cliente vê e paga a própria mensalidade.

*** 

## 👤 Quem consegue abrir a página

| Quem | Vê a página? |
| --- | --- |
| **Administrador** ou **supervisor** da empresa com a permissão **Financeiro** marcada no usuário | Sim |
| Usuário sem a permissão **Financeiro** | Não. Aparece um cartão de acesso bloqueado |

O cartão de acesso bloqueado mostra **"Opa! 👋"**, o texto **"Parece que o plano da sua conta venceu e o acesso foi bloqueado temporariamente."** e a orientação **"Entre em contato com o administrador do sistema para renovar o plano e voltar a usar normalmente."**. Se houver suporte configurado, aparece o botão **Chamar Suporte**.

> ⚠️ Quando o plano vence e passa do período de carência configurado em **Painel SaaS → Comercial → Receitas → Configurações de Pagamento**, o sistema leva o usuário para a área **Financeiro** e avisa **"Seu plano está vencido. Por favor, renove seu plano."**. Saiba mais sobre a carência em [Gateways de Pagamento](gateways-pagamentos/README.md).

> ℹ️ O item **Financeiro** do menu pode ser desligado para uma empresa específica pelo dono do SaaS. Veja [⚙️ Configurar Menu da Empresa](configurar-menu-da-empresa.md).

***

## 🧭 O que aparecerá na página

No topo ficam o título **Mensalidade / Fatura** e o subtítulo **"Gerencie faturas e planos da sua empresa"**.

### Botões do cabeçalho

| Botão | Quando aparece | O que faz |
| --- | --- | --- |
| **Dados Fiscais** | Só quando a emissão de NFS-e está habilitada no painel SaaS | Abre a janela para preencher os dados fiscais da empresa usados na nota |
| **Chamar Suporte** | Só quando o dono do SaaS configurou um suporte (WhatsApp ou WebChat) | Abre o canal de suporte com uma mensagem já iniciada sobre o financeiro |
| **Espaço em Uso** | Sempre | Abre a janela com o armazenamento utilizado pela empresa (veja [Espaço em Uso](#-espaço-em-uso)) |
| **Migrar Plano** | Sempre | Abre a janela para trocar de plano ou de ciclo de cobrança (veja [Migrar plano e recorrência](#-migrar-plano-e-recorrência)) |
| Filtro de status | Sempre | Escolhe quais faturas aparecem na lista |

### Cards de resumo

| Card | O que conta |
| --- | --- |
| **Total de Faturas** | Todas as faturas da empresa, **sem considerar o filtro** |
| **Em Aberto** | Faturas que não estão pagas nem canceladas (inclui as vencidas) |
| **Pago** | Faturas com status **Pago** |
| **Vencido** | Faturas não pagas nem canceladas com o vencimento já passado |

> 🗓️ Uma fatura com vencimento **hoje** continua contando como **Em Aberto**. Ela só passa para **Vencido** depois que a data de vencimento passa.

### Faixa do plano atual

Quando a empresa tem um plano identificado, aparece uma faixa com **"Plano Atual:"**, o nome do plano, o ciclo contratado (Mensal, Bimestral, Trimestral, Semestral ou Anual), o valor com o período e o botão **Alterar plano**, que abre a mesma janela do botão **Migrar Plano**.

### Aviso de vencimento do plano

O sistema consulta a data de vencimento do ciclo atual e mostra uma das três mensagens:

| Situação | Mensagem |
| --- | --- |
| Há fatura em aberto | **"Vencimento do plano: {data}"** |
| Não há fatura em aberto | **"A próxima fatura será gerada em {data}"** |
| A empresa ainda não tem data de vencimento | **"A data será exibida quando a próxima fatura for gerada."** |

> ℹ️ As faturas de renovação são criadas automaticamente **20 dias antes do vencimento** (uma para cada data de vencimento). Veja [Criação de Planos - Financeiro](criacao-de-planos-financeiro/README.md).

### Seções da página, de cima para baixo

1. **Adicionais contratados** (aparece só quando a empresa tem adicionais);
2. **Canais adicionais** (aparece só quando existem canais adicionais disponíveis para o plano);
3. **Faturas** — a lista de faturas e mensalidades;
4. **Cancelar o serviço** — no fim da página, só para o perfil administrador e quando o recurso está liberado (veja [❌ Cancelamento pelo Cliente](cancelamento-pelo-cliente.md)).

***

## 🧾 A lista de faturas

A seção **Faturas** mostra quantas faturas estão sendo exibidas e uma linha para cada fatura.

### Filtro de status

O filtro começa em **Em Aberto** e tem estas opções:

| Opção | Mostra |
| --- | --- |
| **Em Aberto** (padrão) | Faturas não pagas e não canceladas, incluindo as vencidas |
| **Pago** | Apenas faturas pagas |
| **Cancelada** | Apenas faturas canceladas |
| **Todas** | Todas as faturas |

Quando não há nenhuma fatura para o filtro escolhido, aparece **"Nenhuma fatura encontrada"**.

### Colunas

| Coluna | O que mostra |
| --- | --- |
| **Plano** | A descrição da fatura (nome do plano, adicional, serviço avulso etc.) |
| **Ciclo** | O ciclo de cobrança (Mensal, Bimestral, Trimestral, Semestral ou Anual) ou a etiqueta **Avulsa** |
| **Data Venc.** | A data de vencimento da fatura, no formato dd/mm/aaaa |
| **Valor** | O valor da fatura com o símbolo da moeda (R$ ou $, conforme o idioma) |
| **Status** | **Pago**, **Em Aberto**, **Vencido** ou **Cancelada** |
| **Pagamento** | Data e forma de pagamento (PIX, Boleto, Cartão de Crédito ou Manual) das faturas pagas |
| **NFS-e** | Botões para baixar o **PDF** e o **XML** da nota fiscal |
| **Ações** | O botão de pagamento (veja abaixo) |

> ℹ️ As colunas **Pagamento** e **NFS-e** só aparecem quando a lista exibida tem esse tipo de informação:
>
> * **Pagamento:** aparece quando alguma fatura exibida está paga e tem data ou forma de pagamento registrada;
> * **NFS-e:** aparece quando a emissão global de NFS-e está habilitada e alguma fatura exibida tem nota fiscal.

### Ações de cada fatura

| Status da fatura | O que aparece em **Ações** |
| --- | --- |
| **Pago** | Botão **Pago** desativado |
| **Cancelada** | Texto **Cancelada**, sem ação |
| **Em Aberto** ou **Vencido** | Botão **Pagar** |

> 💡 **Fatura avulsa:** é uma cobrança criada pelo dono do SaaS fora do ciclo de renovação. O pagamento dela **não renova nem adianta** o ciclo de cobrança do plano; ela aparece com a etiqueta **Avulsa** na coluna **Ciclo**.

### Baixar a NFS-e

Na coluna **NFS-e**:

* o botão com ícone de PDF vermelho baixa o **PDF** da nota;
* o botão com ícone de XML verde baixa o **XML** da nota;
* se a nota já existe, mas o arquivo ainda não está disponível, aparece um ícone de relógio com a dica **"NFS-e em processamento — PDF ainda não disponível"** (ou o equivalente para o XML);
* sem nota fiscal, a coluna mostra **—**.

Em caso de falha no download, o sistema avisa **"Erro ao baixar o PDF da NFS-e"** ou **"Erro ao baixar o XML da NFS-e"**. O passo a passo de configuração está em [Configuração da Emissão de NFS-e com Asaas](emissao-de-nfs-e-com-asaas.md).

***

## 💳 Pagar uma fatura

1. Na lista de faturas, clique em **Pagar** na fatura desejada.
2. Se for uma **renovação do plano** e a empresa estiver acima do limite de armazenamento, o sistema abre a janela de bloqueio antes do pagamento (veja [Regularizar o armazenamento](#-regularizar-o-armazenamento)).
3. O sistema gera a cobrança pelo gateway de pagamento configurado no seu painel SaaS e mostra uma destas telas:

| Forma de pagamento | O que o cliente vê |
| --- | --- |
| **PIX com QR Code** | A janela **QR Code de Pagamento** (**"Pagamento via PIX"**) com o QR Code, a instrução **"Faça leitura do QR Code no aplicativo de seu banco"** e o campo **Código PIX Copia e Cola** com botão de copiar |
| **Link de pagamento** | O sistema abre o link em uma nova aba e avisa **"Ao realizar o pagamento, atualize a página!"**. Se a nova aba for bloqueada, aparece o aviso **"Se a página de pagamento não abriu, "** com a ação **"clique aqui para acessar."** |
| **Chave PIX manual** | A janela **Pagamento PIX manual** (usada quando o valor passa do limite configurado no gateway). Veja [PIX manual](#-pix-manual) |

> ℹ️ A forma de pagamento depende do gateway configurado por você em **Painel SaaS → Comercial → Receitas → Configurações de Pagamento** e do valor da fatura. Veja [Gateways de Pagamento](gateways-pagamentos/README.md).

### Na janela do QR Code

* **Faça o pagamento** escaneando o QR Code ou colando o código no aplicativo do banco.
* Use o botão de copiar (ou **Copiar código QR**) para copiar o código PIX. Mensagens exibidas: **"Código Pix copiado com sucesso!"** ou **"Erro ao copiar código Pix."**
* **Gerar novo PIX** pede uma cobrança nova quando o código veio vazio, expirado ou inválido. Se já existir uma cobrança válida, o sistema reaproveita a mesma e não duplica o pagamento. Ao gerar, aparece **"Novo código PIX gerado."**; em caso de erro, **"Não foi possível gerar um novo PIX. Tente novamente."**
* **Cancelar** fecha a janela sem pagar.

> ⚠️ Erros de geração aparecem como **"Erro ao processar pagamento. Tente novamente mais tarde."**. Se o sistema identificar que a fatura já foi paga, a janela fecha e aparece **"Pagamento já identificado. Atualizando faturas."**, com a lista atualizada.

### PIX manual

Quando o valor da fatura é maior que o limite configurado para o gateway (por exemplo, o PushinPay), o pagamento não usa QR Code: a janela **Pagamento PIX manual** mostra a etiqueta **Aguardando comprovante** e os dados da chave:

* **Valor a pagar**;
* **Tipo da chave**, **Chave PIX** e **Beneficiário**;
* **Descrição** (quando houver);
* botão **Copiar chave PIX** (com o aviso **"Chave PIX copiada!"**).

A janela explica: **"Este pagamento é feito por uma chave PIX manual (sem QR Code)."** e **"Após realizar o pagamento, envie o comprovante para o suporte para que a baixa seja feita manualmente. Seu acesso será liberado assim que o pagamento for confirmado."**

### CPF ou CNPJ (quando o gateway exige)

Se o gateway configurado (Asaas, por exemplo) pedir o documento para gerar o PIX, aparece a janela **"Informe seu CPF ou CNPJ"**:

* o texto **"Para gerar o Pix, o Asaas exige um CPF ou CNPJ cadastrado."**;
* o campo **CPF ou CNPJ** (11 ou 14 dígitos);
* a opção **Salvar no cadastro para não pedir novamente**;
* os botões **Cancelar** e **Gerar Pix**.

Se o documento for inválido, aparece **"CPF ou CNPJ inválido"**.

### Boa prática depois de pagar

O pagamento é confirmado automaticamente quando o gateway envia a confirmação ao sistema (webhook). Se a fatura continuar em aberto por alguns minutos, atualize a página ou clique em **Atualizar** na lista. Se demorar mais, guarde o comprovante e fale com o suporte.

***

## 📍 Regularizar o armazenamento

Quando a empresa está acima do limite de armazenamento, o pagamento de uma **fatura de renovação do plano** é bloqueado e aparece a janela **"Regularize seu armazenamento antes de renovar"**:

> *"Seu armazenamento utilizado ultrapassou o limite contratado. Antes de renovar seu plano, escolha uma das opções abaixo para regularizar sua conta."*

A janela mostra **Espaço contratado**, **Espaço utilizado** e **Quanto excedeu**, e oferece três caminhos:

| Botão | O que faz |
| --- | --- |
| **Comprar armazenamento adicional** | Abre a compra de um adicional de espaço (quando o plano não é ilimitado) |
| **Apagar mídias antigas** | Abre a janela para apagar arquivos antigos e liberar espaço |
| **Migrar para um plano com maior capacidade** | Abre a janela **Migração de Plano** |

No rodapé ficam **Chamar Suporte** e **Fechar**.

> ℹ️ Empresas com armazenamento **ilimitado** (plano com 0 GB) não passam por esse bloqueio. O mesmo bloqueio também aparece se o servidor recusar a cobrança por excesso de armazenamento na hora de gerar o pagamento.

O bloqueio é apenas uma etapa antes de renovar: **nenhum arquivo é apagado automaticamente**. Todos os detalhes de armazenamento e dos adicionais de espaço estão em [Controle de Espaço em Uso e Venda de Adicionais de Armazenamento](controle-de-espaco-em-uso-e-venda-de-adicionais-de-armazenamento.md).

***

## ➕ Adicionais contratados

Quando a empresa tem adicionais, aparece a seção **Adicionais contratados** com a quantidade de adicionais **ativos**.

* O botão **Mostrar cancelados (N)** / **Ocultar cancelados** mostra ou esconde os adicionais já cancelados.
* Cada card mostra: o nome do adicional (com a quantidade, quando maior que 1), quanto ele acrescenta (por exemplo, **+2 usuários**), o valor mensal, o status (**Ativo**, **Aguardando pagamento**, **Suspenso** ou **Cancelado**) e, quando for o caso, o aviso **"Este serviço foi contratado diretamente com a administração. Para alterações, entre em contato com o suporte."**

### Cancelar um adicional

Os adicionais ativos (e os aguardando pagamento) comprados pelo próprio cliente têm o botão de cancelar (ícone de X com a dica **Cancelar adicional**). Ao clicar:

1. O sistema pede confirmação: **"Deseja realmente cancelar o adicional \"{nome}\"?"**.
2. Confirme para cancelar. Mensagem de sucesso: **"Adicional cancelado com sucesso."**

Casos especiais:

* **Adicionais contratados pela administração:** não mostram o botão de cancelar; o cliente deve falar com o suporte.
* **Adicional de espaço com armazenamento ilimitado:** mesmo contratado pela administração, pode ser cancelado pelo cliente. O card avisa **"Sua empresa possui armazenamento ilimitado. Este adicional de espaço é desnecessário e pode ser cancelado."**
* **Adicional de agenda com agendamentos vinculados:** o sistema avisa quantos agendamentos existem e pede para escolher uma das ações:
  * **Cancelar adicional e excluir agendamentos futuros (recomendado)**;
  * **Cancelar adicional e cancelar agendamentos futuros**.

  Agendamentos passados não são alterados. Ao concluir, aparece **"Adicional cancelado. {N} agendamento(s) futuro(s) tratado(s)."**

> ℹ️ Cancelar um adicional recalcula a fatura de renovação em aberto: a lista de faturas é atualizada na hora. Se ocorrer um erro, o sistema mostra a mensagem recebida do servidor.

***

## 📱 Canais adicionais

Quando o plano permite comprar canais extras, aparece a seção **Canais adicionais**, com o texto **"Adicione mais canais ao seu plano quando precisar."**.

Cada tipo de canal disponível aparece em um card com:

* o **preço por canal**: **"R$ {valor} / canal / mês"**;
* a mensagem **"Seu plano permite {canal}."**;
* a quantidade já contratada, quando houver: **"{quantidade} canal(is) contratado(s) — R$ {total}/mês"**;
* o botão **+ Adicionar canal**, que abre a contratação e o pagamento.

Os cards só aparecem para os tipos de canal que o dono do SaaS disponibilizou ao plano. Veja o passo a passo completo em [Canais Adicionais (venda aos seus clientes)](criacao-de-planos-financeiro/adicionais-de-canais.md).

***

## 💾 Espaço em Uso

O botão **Espaço em Uso** do cabeçalho abre a janela **Espaço em Uso** (**"Armazenamento utilizado"**), que mostra:

* o status do armazenamento (por exemplo, **Dentro do limite** ou **Limite excedido**);
* o **Espaço Total Utilizado** em GB e a quantidade de **arquivos**;
* uma barra com o percentual utilizado ou o símbolo de ilimitado;
* o limite do plano (**Máx. armazenamento (GB)**), o **Espaço adicional**, o **Total disponível** e a **Última atualização**.

Se a empresa estiver acima do limite, a janela permite comprar espaço adicional, apagar mídias antigas e recalcular o armazenamento. Veja os detalhes em [Controle de Espaço em Uso e Venda de Adicionais de Armazenamento](controle-de-espaco-em-uso-e-venda-de-adicionais-de-armazenamento.md).

***

## 🔄 Migrar plano e recorrência

Clique em **Migrar Plano** (no cabeçalho) ou em **Alterar plano** (na faixa do plano atual). Abre a janela **Migração de Plano**, com o subtítulo **"Altere seu plano ou recorrência de cobrança"**.

### 1. Situação atual

Mostra o plano atual, o ciclo, o valor, o máximo de usuários e de canais. Se não houver plano identificado, aparece **"Plano atual não identificado"**.

### 2. Selecione o plano

Lista os planos que a empresa pode escolher. Cada card mostra:

* o nome do plano e a etiqueta **Atual** (no plano em uso);
* o valor mensal do plano;
* o máximo de usuários e de canais;
* a descrição do plano, quando houver;
* os **Canais disponíveis** no plano;
* a marcação **em uso** no plano atual.

Se nenhum plano estiver disponível, aparece **"Nenhum plano compatível encontrado"**.

### 3. Período de cobrança

Aparece depois que um plano é selecionado. O sistema mostra somente os ciclos habilitados no plano, com o valor de cada um:

* **Mensal**, **Bimestral**, **Trimestral**, **Semestral** ou **Anual**;
* o desconto do ciclo, quando houver (por exemplo, **-10%**);
* nos ciclos diferentes do mensal com economia, a mensagem **"você economiza R$ {valor}/ano vs mensal"** e **"Equivale a R$ {valor} mês"**.

### 4. Resumo da alteração

Compara a **Situação atual** com o **Novo** plano e ciclo, mostrando nome, ciclo e valor. Abaixo, o aviso:

> *"A migração será aplicada imediatamente. Caso haja fatura em aberto, ela será cancelada e uma nova fatura será gerada."*

### 5. Confirmar Migração

O botão **Confirmar Migração** só fica ativo quando o plano ou o ciclo muda. Ao confirmar:

* a troca é aplicada na hora;
* as **faturas em aberto do plano** (não avulsas) são removidas e uma **nova fatura** é gerada conforme o novo plano — faturas já pagas não são alteradas;
* aparece a mensagem **"Plano migrado com sucesso!"** e a página recarrega as faturas e o plano atual.

> ⚠️ O servidor pode recusar a troca e mostrar o motivo na tela. Isso acontece, por exemplo, quando:
>
> * o novo plano não suporta um adicional contratado — **"Seu novo plano não suporta os seguintes adicionais: {nomes}. Cancele-os ou escolha outro plano."**;
> * a empresa já usa mais usuários, canais ou outros itens do que o novo plano permite — a mensagem informa o uso atual, o novo limite e o que precisa ser removido.
>
> Resolva o ponto indicado (cancele o adicional em **Adicionais contratados** ou remova os itens excedentes) e tente de novo.

Em caso de falha genérica, aparece **"Erro ao migrar plano. Tente novamente."**.

***

## 🧾 Dados Fiscais

O botão **Dados Fiscais** só aparece para o administrador quando a emissão global de NFS-e está habilitada pelo dono do SaaS. Ele abre a janela para informar os dados fiscais da empresa usados nas notas. A configuração do lado do SaaS está em [Configuração da Emissão de NFS-e com Asaas](emissao-de-nfs-e-com-asaas.md).

***

## ❌ Cancelar o serviço

No fim da página, para o perfil **administrador** da empresa e quando o dono do SaaS liberou o recurso, aparece o cartão **Cancelar o serviço**. O fluxo completo (avisos, desconexão dos canais, confirmação e o que acontece depois) está em [❌ Cancelamento pelo Cliente](cancelamento-pelo-cliente.md).

***

## ❓ Perguntas frequentes

#### Como a fatura da mensalidade é criada?

O sistema gera automaticamente as faturas de renovação **20 dias antes do vencimento**, uma para cada data de vencimento. Se a empresa estiver com o Financeiro desligado ou cancelada, não são geradas faturas novas. Veja [Criação de Planos - Financeiro](criacao-de-planos-financeiro/README.md).

#### Onde o cliente paga uma fatura vencida?

Na própria lista de faturas: faturas **Em Aberto** e **Vencido** têm o botão **Pagar**.

#### Por que a coluna Pagamento não aparece?

Ela só aparece quando pelo menos uma fatura da lista exibida está paga e tem data ou forma de pagamento registrada. Faturas pagas manualmente sem esses dados não mostram a coluna sozinhas.

#### Por que a coluna NFS-e não aparece?

A emissão global de NFS-e precisa estar habilitada no painel SaaS e pelo menos uma fatura da lista exibida precisa ter nota fiscal.

#### Paguei o PIX e a fatura continua em aberto. O que fazer?

A confirmação chega automaticamente pelo webhook do gateway. Atualize a página após alguns minutos. Se continuar em aberto, guarde o comprovante e fale com o suporte. O mesmo vale para o **PIX manual**, que só é baixado depois que o comprovante for conferido.

#### O que significa "Avulsa" no ciclo da fatura?

É uma cobrança avulsa criada pelo dono do SaaS. O pagamento dela não renova nem adianta o ciclo de cobrança recorrente do plano.

#### Posso voltar para um plano anterior depois?

Sim, desde que o plano continue disponível para a empresa e a troca passe pelas mesmas regras (adicionais compatíveis e limites do plano). Cada troca aplica o novo valor e gera a fatura conforme o novo plano.

#### Preciso desconectar canais para pagar a fatura?

Não. A desconexão de canais só é exigida no pedido de **Cancelar o serviço**. Para pagar a fatura, o único bloqueio possível é o de **armazenamento acima do limite** na renovação do plano.

#### O cliente consegue trocar o plano mesmo com uma fatura em aberto?

Sim. Ao confirmar a troca, as faturas em aberto do plano são removidas e uma nova fatura é gerada conforme o novo plano.

#### Onde o cliente acompanha o uso de armazenamento?

No botão **Espaço em Uso**. Se a empresa estiver acima do limite, a janela permite comprar espaço adicional, apagar mídias antigas e recalcular o armazenamento.

***

## 📚 Veja também

* [Módulo SaaS](README.md)
* [Criação de Planos - Financeiro](criacao-de-planos-financeiro/README.md)
* [🛒 Adicionais](criacao-de-planos-financeiro/adicionais.md)
* [Canais Adicionais (venda aos seus clientes)](criacao-de-planos-financeiro/adicionais-de-canais.md)
* [Gateways de Pagamento](gateways-pagamentos/README.md)
* [Configuração da Emissão de NFS-e com Asaas](emissao-de-nfs-e-com-asaas.md)
* [Controle de Espaço em Uso e Venda de Adicionais de Armazenamento](controle-de-espaco-em-uso-e-venda-de-adicionais-de-armazenamento.md)
* [❌ Cancelamento pelo Cliente](cancelamento-pelo-cliente.md)
* [⚙️ Configurar Menu da Empresa](configurar-menu-da-empresa.md)
