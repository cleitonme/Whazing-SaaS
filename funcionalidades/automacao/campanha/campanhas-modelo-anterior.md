---
description: A tela antiga de campanhas de WhatsApp não oficial, mantida apenas para consulta e edição
icon: clock-rotate-left
---

# Campanhas do modelo anterior

Esta é a **tela antiga** de campanhas de WhatsApp não oficial. Ela **saiu do menu** e **não cria mais campanhas novas**: serve para **consultar, editar e acompanhar** as campanhas que já foram criadas nesse modelo.

> 🆕 Para **criar** uma campanha de WhatsApp não oficial, use o módulo novo: [Campanha WhatsApp Não Oficial](campanha-whatsapp-nao-oficial.md). O cadastro novo tem sequência de mensagens, variações de texto, intervalos variados, pausas, horários e limite por dia.

## 📍 Onde encontrar

1. No menu, abra **Campanhas → WhatsApp Não Oficial**.
2. Clique em **"Campanhas anteriores"** (botão no topo da tela).
3. A tela abre com o título **"Modelo anterior"**.

Se você clicar em **Adicionar** nesta tela, o sistema avisa que **o cadastro de campanhas mudou de lugar** e oferece o botão **"Criar na tela atual"**, que abre o módulo novo.

> 💡 O acesso continua restrito a **admin** e **supervisor**, e o recurso precisa estar liberado no plano/adicional (**Campanhas de WhatsApp não oficial**).

## 🖥️ O que a tela mostra

| Coluna | O que mostra |
| --- | --- |
| **#** | Número de identificação da campanha |
| **Campanha** | O nome que você deu à campanha |
| **Início** | Data e hora marcadas para o envio |
| **Janela de envio** | Faixa de horário em que a campanha pode enviar (ex.: 08:00 às 18:00) |
| **Status** | Situação da campanha (veja abaixo) |
| **Qtd. contatos** | Quantos contatos estão na campanha |
| **A enviar** | Quantos ainda não receberam |
| **Erro de envio** | Quantos envios falharam |
| **A entregar** | Quantos foram enviados e ainda não tiveram confirmação de entrega |
| **Recebidas** | Quantos contatos receberam a mensagem |
| **Lidas** | Quantos contatos leram a mensagem |

### Status da campanha

| Status | Significado |
| --- | --- |
| **Pendente** | Criada, aguardando ser programada/iniciada |
| **Programada** | Programada para a data e hora definidas |
| **Processando** | Enviando agora |
| **Cancelada** | O envio foi cancelado |
| **Finalizada** | Terminou de enviar para a lista |

> 💡 As colunas **A enviar**, **A entregar**, **Recebidas** e **Lidas** são calculadas a partir dos totais da campanha — a tela não atualiza sozinha; use o botão de atualizar/recarregar para ver os números mais recentes.

## 🛠️ Ações disponíveis

| Ação | O que faz | Quando aparece |
| --- | --- | --- |
| 👥 **Lista de contatos** | Abre os contatos da campanha | Sempre |
| 📅 **Programar envio** | Inicia a campanha na data marcada | Em campanhas **pendentes** ou **canceladas** |
| ⛔ **Cancelar campanha** | Cancela a campanha | Em campanhas **programadas** ou **processando** |
| ✏️ **Editar campanha** | Abre a campanha para edição | Somente em **pendente** ou **cancelada** — em outros status o sistema avisa que não é possível editar |
| 📄 **Duplicar campanha** | Cria uma cópia da campanha | Sempre |
| 🗑️ **Excluir campanha** | Apaga a campanha (pede confirmação) | Sempre |

> ⚠️ **Programar envio** só funciona se a data for hoje ou futura e a campanha tiver contatos. Fora disso, o sistema mostra um aviso e não inicia.

## 👥 Contatos da campanha

Na tela de contatos:

1. Clique em **Incluir Contatos**.
2. Use os **filtros** para escolher os contatos (estado, etiqueta, CRM, etapa do Kanban Pro, carteira, nome/telefone).
3. Clique em **Gerar** — dependendo da quantidade, a lista pode levar alguns segundos.
4. Selecione os contatos e clique em **Adicionar**.

Para incluir mais contatos, repita o processo. Ao terminar, clique em **Listar Campanhas** para voltar.

## ⚙️ Como era o cadastro (hoje no módulo novo)

O cadastro desta tela tinha:

* **Nome da campanha** — só para organização interna;
* **Data e hora de início**;
* **Enviar por** — a conta de WhatsApp que faria o disparo;
* **Delay** — intervalo entre um envio e outro;
* **Mídia** — opcional (imagem, vídeo ou documento);
* **Mensagens (1, 2, 3)** — até **3 variações de texto**; o sistema sorteava uma delas para cada contato, para reduzir a repetição.

Esse cadastro **não está mais disponível aqui**: novas campanhas são criadas no [módulo novo](campanha-whatsapp-nao-oficial.md), que tem sequência de mensagens, variações, intervalos variados, pausas, horários e limite diário.

## 🔄 Variáveis dinâmicas

As mensagens podiam ser personalizadas com informações do contato, usando `{{nome_da_informação}}`.

Exemplos:

* `{{CPF}}` → retorna o CPF cadastrado;
* `{{plano}}` → retorna o plano do contato;
* `{{endereco}}` → retorna o endereço cadastrado.

> 💡 As informações adicionais são as mesmas que aparecem no cadastro do contato.

## ⚠️ Riscos

Campanhas de WhatsApp não oficial têm **risco alto de bloqueio**. A própria tela mostra um aviso na primeira vez que você entra:

* o envio em massa é **monitorado** e pode levar ao **banimento permanente** do número;
* o WhatsApp **proíbe disparos automáticos** (spam);
* se **2% dos contatos denunciarem** a mensagem, o número pode ser bloqueado.

Use intervalos maiores, listas menores e, de preferência, um número separado só para campanhas.

## 👣 Próximos passos

* [Campanha WhatsApp Não Oficial (módulo novo)](campanha-whatsapp-nao-oficial.md)
* [Relatórios e acompanhamento](relatorios-e-acompanhamento.md)
* [Voltar para Campanhas](README.md)
