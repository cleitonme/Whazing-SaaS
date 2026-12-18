# Resumos por IA

A seção **Resumo por IA** libera, para um grupo, um resumo do que foi conversado num período escolhido. O resumo é gerado pela IA a partir das mensagens que o sistema recebeu do grupo. A aba **Resumos** é onde você pede, lê, copia e apaga os resumos.

> ⚠️ **Resumo não é transcrição.** O texto é gerado por IA e não representa o registro completo da conversa: o sistema não recebe tudo (mensagem apagada, mídia sem legenda, canal que ignora mensagens de grupo). O que falta é avisado na própria tela.

***

## 🧠 Resumo por IA (no modelo)

### Como funciona

* A seção **nasce desligada**. Ligada, o grupo passa a aparecer na aba **Resumos** para pedir resumos.
* O resumo é pedido na aba **Resumos**, por grupo e período. Nada é enviado ao grupo e nenhuma mensagem é alterada — a não ser que você ligue o envio automático no grupo (veja abaixo).
* Desligada, o grupo deixa de aparecer na aba **Resumos**, mas os resumos já gerados continuam guardados.

### Limites e consumo (segundo a tela)

* **Período:** até **31 dias** por resumo.
* **Volume:** até **1.500 mensagens** por resumo. Acima disso, o sistema avisa e pede um período menor, em vez de resumir só um pedaço.
* **Cota:** cada resumo consome a **cota de IA da sua empresa** — a mesma IA e a mesma cota mensal do **Copilot** de atendimento. Conversas longas são resumidas em partes, e cada parte é uma chamada.

> 💡 Os valores de limite são os padrões do sistema; o servidor pode informar valores diferentes, e é ele quem recusa a consulta fora do limite.

### Resumo automático diário

Ligue **Gerar o resumo automaticamente todo dia** para o sistema gerar um resumo sozinho:

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Gerar o resumo automaticamente todo dia** | Uma vez por dia, no horário escolhido, cobrindo o **dia anterior inteiro**. Sem isso, o resumo só é gerado quando alguém pede na aba Resumos. | Desligado |
| **Horário do resumo diário** | Horário no formato `HH:MM`, de `00:00` a `23:59`. É o **horário do servidor**, e o resumo sai **nos 5 minutos seguintes**. | **08:00** |

> 💡 A tela avisa: *“No máximo 20 grupos por empresa com resumo automático ligado ao mesmo tempo.”* (valor padrão informado pelo servidor). Também é possível ver o total no próprio modal.

### Enviar o resumo no grupo

Dentro do resumo automático diário aparece a opção **Enviar o resumo no grupo, como mensagem**:

| Campo | Para que serve | Padrão / limite |
| --- | --- | --- |
| **Enviar o resumo no grupo, como mensagem** | Ligado, o resumo diário é publicado como mensagem no grupo. Desligado, o resumo fica só no painel, na aba Resumos — ninguém no grupo recebe nada. | Desligado |
| **Frase de abertura (opcional)** | Texto enviado antes do resumo. Em branco, não envia nada antes. | Até **300 caracteres** (padrão) |

> ⚠️ **Aviso da tela ao ligar o envio no grupo:** *“Atenção: o texto é gerado por IA, pode conter erros e será lido por TODOS os membros do grupo, em nome da sua empresa. Confira alguns resumos no painel antes de ligar isto.”*

**O que aparece no card do modelo:** quando o resumo está ligado, o card mostra **“Resumo por IA: sob demanda”** ou **“Resumo por IA: diário às (hora)”**. Se o envio no grupo estiver ligado, aparece em vermelho **“publicado no grupo”**.

> ⚠️ **Precisa confirmar:** o frontend não mostra como o servidor escolhe as mensagens que entram no resumo nem o que acontece se a cota de IA acabar durante um resumo automático diário. Confirme no servidor.

***

## 📝 Aba Resumos

No topo da aba, a tela avisa: *“Os resumos usam a mesma IA e a mesma cota mensal do Copilot de atendimento da sua empresa.”* O botão **Configurar IA** leva direto para **Automação e Integrações → Serviços de IA** (veja [Limite de uso da IA](../../atendimento/assistente-ia-menu-copiloto/limite-de-uso-da-ia.md)).

### Filtros e botões

| Item | O que faz |
| --- | --- |
| **Canal de WhatsApp** | Canal a consultar. Ao trocar, o grupo escolhido é limpo e a lista é recarregada. |
| **Pedir um resumo** | Abre a janela para escolher grupo e período. Fica desativado se não houver grupo elegível ou se houver uma geração em andamento. |
| **Atualizar** | Recarrega a lista de resumos e de grupos elegíveis. |

> 💡 **Grupo elegível** é o grupo que tem um modelo aplicado, ligado e com a seção **Resumo por IA** ativada. Se nenhum grupo estiver elegível, a tela mostra: *“Nenhum grupo com resumo por IA ativado”* e explica que é preciso ativar a seção **Resumo por IA** no modelo e aplicar aos grupos.

### Janela “Pedir um resumo”

| Item | O que faz |
| --- | --- |
| **Grupo** | Escolha um dos grupos elegíveis. Se houver só um, ele já vem escolhido. |
| **Início** e **Fim** | Período do resumo. Máximo de **31 dias**. |
| **Ontem** | Atalho: marca o dia de ontem. |
| **Últimos 7 dias** | Atalho: marca os 7 dias terminados ontem. |
| **Últimos 30 dias** | Atalho: marca os 30 dias terminados ontem. |
| **Gerar resumo** | Envia o pedido. Fica desativado sem grupo ou com período inválido. |

A janela também avisa que **cada resumo consome a cota de IA do Copilot** e que períodos com mais de **1.500 mensagens** são recusados — escolha um período menor.

**O que acontece ao gerar:**
* o pedido entra na fila e a geração acontece **em segundo plano** — pode levar alguns minutos em períodos longos, e você pode continuar usando o sistema;
* a tela acompanha o andamento e mostra **“Gerando o resumo”** com o progresso (ex.: “2 de 5 trecho(s) resumido(s)”);
* quando fica **Pronto**, o texto abre sozinho na janela de leitura;
* se o mesmo grupo e período **já tinham um resumo pronto**, ele é **reaproveitado**: a tela avisa que nenhuma cota de IA foi consumida e abre o texto.

### Tabela “Resumos gerados”

| Coluna | O que mostra |
| --- | --- |
| **Grupo** | Nome do grupo e o período coberto (início – fim). |
| **Situação** | **Na fila**, **Gerando**, **Pronto** ou **Falhou**. Quando falha, mostra o motivo. Quando não há conversa suficiente, mostra **“Sem mensagens suficientes no período”**. |
| **Mensagens** | Quantidade de mensagens lidas e, abaixo, quantas chamadas de IA foram feitas (ex.: “3 chamada(s) de IA”). |
| **Pedido em** | Data e hora do pedido. |
| **Ações** | **Abrir** (só aparece ativo quando a situação é **Pronto**) e o ícone de lixeira (**Apagar**). |

> 💡 Segundo a tela, ficam guardados os **resumos mais recentes de cada grupo**; os mais antigos são apagados automaticamente. **Precisa confirmar** o número exato de resumos mantidos por grupo — o frontend não mostra esse valor.

### Janela de leitura do resumo

Ao clicar em **Abrir** (ou quando a geração termina), a janela mostra:

* o nome do grupo, o **período coberto** e **“X mensagens lidas”**;
* o aviso fixo: *“Resumo gerado por IA a partir das mensagens que o sistema recebeu deste grupo no período. Não é a transcrição da conversa nem o registro completo.”*;
* avisos de lacunas, quando existirem:
  * **mensagens apagadas** que não entraram no resumo;
  * **mensagens sem texto** que entraram apenas como o tipo de arquivo (imagem, documento etc.);
  * **tickets truncados**: nem todos os atendimentos do período couberam na consulta, então parte da conversa pode ter ficado de fora;
* o texto do resumo;
* o botão **Copiar texto** e **Fechar**.

Se o período tiver menos de **5 mensagens** (valor padrão do servidor), a janela mostra **“O período tem menos de 5 mensagens: não há conversa suficiente para resumir.”** em vez do texto.

### Erros comuns

| Mensagem | O que significa |
| --- | --- |
| **“Escolha um período válido de até X dias.”** | Datas vazias, invertidas ou acima do limite. |
| **“O período tem mais de X mensagens. Escolha um período menor — o resumo não é cortado pela metade.”** | Volume acima do limite; reduza o período. |
| **“A geração foi interrompida por uma reinicialização do sistema. Peça o resumo de novo.”** | O servidor reiniciou durante a geração; o pedido precisa ser feito de novo. |
| **“A geração do resumo falhou.”** | Falha na geração. Alguns erros mostram a mensagem real do provedor de IA para ajudar a corrigir a configuração. |

### Apagar um resumo

1. Clique no ícone de **lixeira** na linha do resumo.
2. Confira a janela: *“O resumo de (grupo) ((datas)) será apagado. Não há como desfazer, e gerar de novo consome cota de IA.”*
3. Confirme em **Apagar**.

**O que acontece:** o resumo é apagado de vez — não há lixeira nem recuperação. Uma geração em andamento não pode ser apagada (o servidor recusa).

***

## 👣 Próximos passos

* [Estatísticas](estatisticas.md)
* [Modelos de automação](modelos.md)
* [Aplicar modelo aos grupos](grupos.md)
* [Limite de uso da IA](../../atendimento/assistente-ia-menu-copiloto/limite-de-uso-da-ia.md)
* [Voltar para Automação de Grupos](README.md)
