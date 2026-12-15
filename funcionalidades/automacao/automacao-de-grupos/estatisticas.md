# Estatísticas

A seção **Estatísticas do grupo** registra entradas e saídas de membros nos grupos que usam o modelo. A aba **Estatísticas** mostra os números do período escolhido.

> 💡 **Regra que vale para toda a tela:** cada número mostra **só o que o sistema recebeu dos conectores**. Nada é estimado.

***

## 📊 Estatísticas do grupo (no modelo)

| Item | O que faz |
| --- | --- |
| **Ligar/desligar** | Liga ou desliga o registro de entradas e saídas daquele grupo. **Nasce ligado** por padrão. |
| **O que coleta** | Entradas e saídas de membros, e a contagem das mensagens que o sistema já recebe do grupo. |
| **O que não coleta** | Reações, leituras, respostas e o total de membros — o WhatsApp não envia esses eventos. |
| **Sem retroativo** | A coleta vale a partir do momento em que você liga: não existe dado retroativo. |

**O que acontece ao desligar:**
* entradas e saídas daquele grupo deixam de ser registradas;
* o grupo deixa de aparecer na aba **Estatísticas**;
* o que já foi registrado **continua guardado**.

> 💡 Esta seção **não envia nenhuma mensagem** e **não age sobre ninguém**. Só mede. Por isso, um modelo “só para medir” é uma configuração válida.

**O que aparece no card do modelo:** uma linha sempre visível com **“Estatísticas ativas: registra entradas e saídas”** ou **“Estatísticas desligadas: não registra entradas e saídas”**.

> ⚠️ **Se o canal ou a empresa estiver configurado para ignorar mensagens de grupo**, a contagem de mensagens fica em zero — a própria aba avisa isso. **Precisa confirmar** se, nesse caso, a moderação e os resumos também deixam de receber mensagens.

***

## 📈 Aba Estatísticas

A aba só mostra grupos com **automação ativa e estatísticas ligadas** no modelo.

### Filtros

| Campo | O que faz |
| --- | --- |
| **Canal de WhatsApp** | Canal a consultar. Ao trocar, o filtro de grupo volta para **Todos os grupos**. |
| **Grupo** | **Todos os grupos** ou um grupo específico. |
| **Início** e **Fim** | Período da consulta. **Obrigatórios**, com teto de **92 dias**. O padrão ao abrir é dos últimos 30 dias. |
| **Atualizar** | Faz a consulta com os filtros escolhidos. |

> ⚠️ Se as datas estiverem vazias, invertidas ou o período passar de **92 dias**, a tela mostra: *“Escolha um período válido de até 92 dias.”* e não consulta.

### Avisos antes dos números

Quando há dados, a tela mostra avisos importantes para interpretar os números:

* **Coleta desde:** *“A coleta de entradas e saídas deste filtro começou em (data).”*
* **Período antes da coleta:** se as datas começam antes dessa data, os dias anteriores aparecem como zero porque **não havia coleta**, não porque nada aconteceu.
* **Mensagens desligadas:** a contagem de mensagens fica em zero porque o canal (ou a empresa) está configurado para ignorar mensagens de grupo.
* **Tickets truncados:** há mais atendimentos do grupo do que a consulta considera; a contagem de mensagens usa os mais recentes.

### Indicadores

| Indicador | O que significa |
| --- | --- |
| **Entradas registradas** | Entradas de membros que o provedor do WhatsApp avisou e o sistema gravou, a partir do início da coleta. |
| **Saídas registradas** | Saídas avisadas pelo provedor. Inclui quem saiu sozinho e quem foi removido. |
| **Saldo do período** | Entradas menos saídas no período. **Não é o total de membros do grupo**, que o sistema não acompanha. |
| **Mensagens observadas** | Mensagens dos membros que o sistema recebeu e gravou. **Não é o total de interações:** reação, leitura e resposta não são informadas pelo WhatsApp. |
| **Mensagens enviadas pelo canal** | Mensagens enviadas pelo seu número dentro do grupo, incluindo avisos e boas-vindas da automação. |

Passe o mouse no ícone de ajuda ao lado de cada indicador para ver essa explicação na tela.

### Gráfico “Atividade por dia”

Mostra a evolução diária de **entradas**, **saídas** e **mensagens observadas** no período. No canto do gráfico você pode trocar o tipo de visualização entre **linha**, **área**, **barras** e **barras empilhadas**.

### Tabela “Comparação entre grupos”

Uma linha por grupo, com:

* **Grupo**
* **Entradas registradas**
* **Saídas registradas**
* **Saldo do período**
* **Mensagens observadas** — quando a coleta de mensagens está desligada, aparece **“sem coleta”** com a explicação ao passar o mouse
* **Coleta desde** — data em que a coleta de entradas e saídas começou naquele grupo

Clique no título das colunas para ordenar. A tabela mostra **10, 20 ou 50** grupos por página.

### Tabela “Membros com mais mensagens observadas”

Mostra os membros ordenados pelas mensagens observadas no período e no filtro atual, com o nome (ou **“Sem nome salvo”**) e o telefone. Mensagem que o sistema não recebeu não entra na conta.

### Limitações (aviso fixo no fim da aba)

* O sistema **não mede** reações, leituras, respostas nem o total de membros do grupo — o WhatsApp não envia esses eventos.
* **Entradas e saídas valem a partir do início da coleta;** não há dado retroativo.

### Mensagens vazias

* **“Escolha o período e atualize para ver os números”** — nenhuma consulta foi feita ainda (aparece ao abrir a aba, antes de a consulta terminar ou quando ela não retorna dados).
* **“Nenhum grupo com automação ativa”** — nenhum grupo tem modelo aplicado e ligado com estatísticas ativas. A tela lembra: *“As estatísticas são coletadas nos grupos que têm um modelo aplicado e ligado.”*
* **“Sem dados no período”** — a consulta funcionou, mas não há registros no período.

***

## 👣 Próximos passos

* [Resumos por IA](resumos.md)
* [Modelos de automação](modelos.md)
* [Aplicar modelo aos grupos](grupos.md)
* [Moderação](moderacao.md)
* [Comandos no grupo](comandos-no-grupo.md)
* [Termos de entrada](termos-de-entrada.md)
* [Voltar para Automação de Grupos](README.md)
