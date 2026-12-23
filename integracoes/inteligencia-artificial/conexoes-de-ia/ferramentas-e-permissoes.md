# Ferramentas e permissões

Nesta página estão todas as ferramentas que o assistente de IA pode usar, separadas por área.

**Regra principal:** a ferramenta **desligada** não aparece para o assistente. Ele não vê a descrição e não consegue chamá-la. Se ele tentar usar algo que não foi liberado, recebe uma recusa dizendo que a ferramenta não está liberada naquela conexão.

📖 Para ligar e desligar ferramentas, veja [Criar e gerenciar conexões de IA](criar-e-gerenciar-conexoes.md).

***

## 🏷️ Tipos de ferramenta

| Selo | Tipo | O que significa |
| --- | --- | --- |
| 🟢 | **Consulta** | Só lê dados. Não cria, altera, apaga nem envia nada |
| 🟠 | **Alteração** | Altera dados (criar, editar, atualizar, mover, aplicar...) |
| 🔴 | **Alto impacto** | Operação sem desfazer ou que fala com cliente real. Para ligar, exige ler o que a operação afeta e marcar a autorização |
| ⭐ | **Recomendada** | Entra no atalho **Começar pelo recomendado** |
| 🎯 | **Usa o alcance** | Obedece ao **Alcance da consulta** (canais, filas, situações atendentes) definido no Passo 3 |

> 💡 **Nível de acesso:** no modo **Somente leitura**, as ferramentas de alteração ficam bloqueadas mesmo que estejam ligadas. Para usá-las, a conexão precisa estar em **Leitura e alterações autorizadas**.

> 💡 **Confirmação:** com **Pedir confirmação antes de cada alteração de alto impacto** ligado (padrão), a IA recebe primeiro um resumo do que vai fazer e só executa depois de uma segunda chamada com a confirmação aprovada por você.

***

## 📊 Resumo das áreas (versão atual)

A conexão tem **92 ferramentas**, separadas em **7 áreas**:

| Área | Total | Consulta | Alteração | Alto impacto | Recomendadas |
| --- | --- | --- | --- | --- | --- |
| **Atendimento** | 25 | 12 | 13 | 2 | 6 |
| **Mensagens** | 11 | 3 | 8 | 8 | 0 |
| **Agenda** | 6 | 3 | 3 | 1 | 2 |
| **Catálogo** | 12 | 5 | 7 | 2 | 2 |
| **Cobranças** | 21 | 9 | 12 | 5 | 0 |
| **Kanban Pro** | 13 | 6 | 7 | 2 | 0 |
| **Configurações da empresa** | 4 | 3 | 1 | 1 | 0 |
| **Total** | **92** | **41** | **51** | **21** | **10** |

> 💡 As áreas de **Configurações da empresa** não têm nenhuma ferramenta recomendada de propósito. Elas não entram no atalho "Começar pelo recomendado" e precisam ser ligadas manualmente.

***

## ⭐ Conjunto recomendado (10 ferramentas)

O atalho **Começar pelo recomendado** liga estas consultas:

| Área | Ferramenta |
| --- | --- |
| Atendimento | **Buscar contato** |
| Atendimento | **Ver o atendimento mais recente de um contato** 🎯 |
| Atendimento | **Ler as mensagens de um atendimento** |
| Atendimento | **Listar etiquetas** |
| Atendimento | **Listar anotações internas** |
| Atendimento | **Ver o status do canal** |
| Agenda | **Listar calendários, profissionais ou serviços** |
| Agenda | **Listar compromissos** |
| Catálogo | **Listar produtos** |
| Catálogo | **Consultar produto** |

***

## 🎯 Ferramentas que usam o Alcance da consulta

Estas ferramentas de consulta obedecem aos canais, filas, situações e atendentes definidos no Passo 3:

* **Listar atendimentos da empresa**
* **Listar os canais que esta conexão pode consultar**
* **Listar as filas que esta conexão pode consultar**
* **Ver o atendimento mais recente de um contato**
* **Listar todos os atendimentos de um contato**
* **Consultar o comportamento de um canal** (área Configurações da empresa)

> 💡 O **Alcance da consulta** só restringe **leitura**. Enviar mensagem e transferir atendimento continuam acontecendo apenas pelo canal escolhido no Passo 1.

***

## 📋 Ferramentas por área

### 💬 Atendimento (25)

| Ferramenta | Tipo |
| --- | --- |
| **Listar atendimentos da empresa** | 🟢 Consulta · 🎯 |
| **Listar os canais que esta conexão pode consultar** | 🟢 Consulta · 🎯 |
| **Listar as filas que esta conexão pode consultar** | 🟢 Consulta · 🎯 |
| **Buscar contato** | 🟢 Consulta · ⭐ |
| **Listar contatos por etiqueta, funil, follow-up ou carteira** | 🟢 Consulta |
| **Ver o atendimento mais recente de um contato** | 🟢 Consulta · ⭐ · 🎯 |
| **Listar todos os atendimentos de um contato** | 🟢 Consulta · 🎯 |
| **Ler as mensagens de um atendimento** | 🟢 Consulta · ⭐ |
| **Listar etiquetas** | 🟢 Consulta · ⭐ |
| **Listar colunas do funil (CRM)** | 🟢 Consulta |
| **Listar anotações internas** | 🟢 Consulta · ⭐ |
| **Ver o status do canal** | 🟢 Consulta · ⭐ |
| **Criar contato** | 🟠 Alteração |
| **Atualizar contato** | 🟠 Alteração |
| **Aplicar etiquetas em um contato** | 🟠 Alteração |
| **Mover contato no funil (CRM)** | 🟠 Alteração |
| **Definir follow-up do contato** | 🟠 Alteração |
| **Abrir atendimento** | 🟠 Alteração |
| **Transferir atendimento de fila** | 🟠 Alteração |
| **Alterar status ou responsável do atendimento** | 🟠 Alteração |
| **Criar anotação interna** | 🟠 Alteração |
| **Criar etiqueta** | 🟠 Alteração |
| **Atualizar etiqueta** | 🟠 Alteração |
| **Apagar anotação interna** | 🔴 Alto impacto |
| **Excluir etiqueta** | 🔴 Alto impacto |

### ✉️ Mensagens (11)

| Ferramenta | Tipo |
| --- | --- |
| **Listar mensagens agendadas** | 🟢 Consulta |
| **Consultar uma mensagem agendada** | 🟢 Consulta |
| **Verificar se um número tem WhatsApp** | 🟢 Consulta |
| **Enviar mensagem de texto** | 🔴 Alto impacto |
| **Enviar arquivo por link** | 🔴 Alto impacto |
| **Enviar localização** | 🔴 Alto impacto |
| **Enviar um cartão de contato** | 🔴 Alto impacto |
| **Enviar SMS** | 🔴 Alto impacto |
| **Agendar mensagem de texto** | 🔴 Alto impacto |
| **Cancelar mensagem agendada** | 🔴 Alto impacto |
| **Apagar mensagem na conversa** | 🔴 Alto impacto |

> ⚠️ **Todas as ferramentas de envio ou alteração desta área são de alto impacto.** A mensagem sai em nome da sua empresa e não pode ser cancelada depois de enviada. O SMS consome crédito contratado. O envio sai apenas pelo canal escolhido na conexão.
>
> A ferramenta **Apagar mensagem na conversa** só funciona nas primeiras 2 horas, não pode ser desfeita e, em alguns canais, a mensagem continua no celular de quem recebeu.

### 📅 Agenda (6)

| Ferramenta | Tipo |
| --- | --- |
| **Listar calendários, profissionais ou serviços** | 🟢 Consulta · ⭐ |
| **Listar compromissos** | 🟢 Consulta · ⭐ |
| **Consultar um compromisso** | 🟢 Consulta |
| **Marcar compromisso** | 🟠 Alteração |
| **Remarcar ou alterar compromisso** | 🟠 Alteração |
| **Cancelar compromisso** | 🔴 Alto impacto |

### 🛒 Catálogo (12)

| Ferramenta | Tipo |
| --- | --- |
| **Ver o catálogo da empresa** | 🟢 Consulta |
| **Listar produtos** | 🟢 Consulta · ⭐ |
| **Consultar produto** | 🟢 Consulta · ⭐ |
| **Listar coleções** | 🟢 Consulta |
| **Listar links da vitrine** | 🟢 Consulta |
| **Criar produto** | 🟠 Alteração |
| **Atualizar produto** | 🟠 Alteração |
| **Criar coleção** | 🟠 Alteração |
| **Renomear coleção** | 🟠 Alteração |
| **Adicionar produtos a uma coleção** | 🟠 Alteração |
| **Excluir produto** | 🔴 Alto impacto |
| **Excluir coleção** | 🔴 Alto impacto |

### 💳 Cobranças (21)

| Ferramenta | Tipo |
| --- | --- |
| **Listar cobranças** | 🟢 Consulta |
| **Consultar cobrança** | 🟢 Consulta |
| **Ver o histórico de uma cobrança** | 🟢 Consulta |
| **Ver as tentativas de pagamento** | 🟢 Consulta |
| **Listar formas de pagamento** | 🟢 Consulta |
| **Ver a prévia de um aviso de cobrança** | 🟢 Consulta |
| **Listar recorrências** | 🟢 Consulta |
| **Consultar recorrência** | 🟢 Consulta |
| **Listar as faturas de uma recorrência** | 🟢 Consulta |
| **Criar cobrança ou orçamento** | 🟠 Alteração |
| **Editar cobrança** | 🟠 Alteração |
| **Gerar link de pagamento (sem enviar)** | 🟠 Alteração |
| **Converter orçamento em cobrança** | 🟠 Alteração |
| **Editar recorrência** | 🟠 Alteração |
| **Pausar recorrência** | 🟠 Alteração |
| **Reativar recorrência** | 🟠 Alteração |
| **Enviar cobrança pelo WhatsApp** | 🔴 Alto impacto |
| **Enviar aviso de cobrança** | 🔴 Alto impacto |
| **Dar baixa manual (marcar como paga)** | 🔴 Alto impacto |
| **Cancelar cobrança** | 🔴 Alto impacto |
| **Encerrar recorrência** | 🔴 Alto impacto |

### 🧩 Kanban Pro (13)

| Ferramenta | Tipo |
| --- | --- |
| **Listar quadros (boards)** | 🟢 Consulta |
| **Listar colunas de um quadro** | 🟢 Consulta |
| **Listar cards de um quadro** | 🟢 Consulta |
| **Consultar um card** | 🟢 Consulta |
| **Listar os cards de um contato** | 🟢 Consulta |
| **Listar itens de checklist de um card** | 🟢 Consulta |
| **Criar ou mover card de um contato** | 🟠 Alteração |
| **Atualizar card** | 🟠 Alteração |
| **Criar item de checklist** | 🟠 Alteração |
| **Atualizar item de checklist** | 🟠 Alteração |
| **Reordenar itens de checklist** | 🟠 Alteração |
| **Arquivar card** | 🔴 Alto impacto |
| **Excluir item de checklist** | 🔴 Alto impacto |

### ⚙️ Configurações da empresa (4)

| Ferramenta | Tipo |
| --- | --- |
| **Descobrir qual configuração causa um problema** | 🟢 Consulta |
| **Consultar as configurações da empresa** | 🟢 Consulta |
| **Consultar o comportamento de um canal** | 🟢 Consulta · 🎯 |
| **Alterar uma configuração da empresa** | 🔴 Alto impacto |

📖 Explicação completa em [Configurações da empresa pela IA](configuracoes-da-empresa-pela-ia.md).

***

## ⚠️ Operações de alto impacto (21)

Estas operações pedem autorização explícita para serem ligadas na conexão e, por padrão, pedem confirmação antes de executar:

| Área | Operações |
| --- | --- |
| **Mensagens** | Enviar mensagem de texto; Enviar arquivo por link; Enviar localização; Enviar um cartão de contato; Enviar SMS; Agendar mensagem de texto; Cancelar mensagem agendada; Apagar mensagem na conversa |
| **Cobranças** | Enviar cobrança pelo WhatsApp; Enviar aviso de cobrança; Dar baixa manual (marcar como paga); Cancelar cobrança; Encerrar recorrência |
| **Agenda** | Cancelar compromisso |
| **Atendimento** | Apagar anotação interna; Excluir etiqueta |
| **Catálogo** | Excluir produto; Excluir coleção |
| **Kanban Pro** | Arquivar card; Excluir item de checklist |
| **Configurações da empresa** | Alterar uma configuração da empresa |

> ⚠️ Dê preferência a liberar somente o que o assistente realmente vai usar. Se cometer um erro de permissão, você pode desligar a ferramenta ou desligar o acesso a qualquer momento.

***

## 📏 Limites das listagens

Nas ferramentas de listagem que aceitam o campo `limite`:

* O padrão é trazer **25 itens**.
* O máximo é **50 itens** por chamada.
* A IA pode pedir **menos** itens, nunca mais.

A resposta também informa o total encontrado e quantos itens estão sendo mostrados.

***

## ❓ Dúvidas rápidas

**A IA consegue usar uma ferramenta que está desligada?**
Não. Ferramenta desligada não aparece para o assistente e a chamada é recusada com a mensagem de que ela não está liberada nesta conexão.

**Qual a diferença entre Alto impacto e Alteração?**
**Alteração** muda dados que podem ser corrigidos depois. **Alto impacto** é operação sem desfazer ou que fala com cliente real — por exemplo, enviar mensagem, apagar algo, cancelar cobrança, dar baixa em pagamento.

**Preciso ligar ferramenta por ferramenta?**
Não. Você pode usar os atalhos por área ou do topo, mas as de alto impacto sempre pedem autorização uma a uma — exceto no atalho **Ligar tudo**, que também pede uma confirmação própria com aceite.

**As ferramentas de consulta mostram conversas de qualquer canal?**
Não. Elas respeitam o **Alcance da consulta** definido no Passo 3 e nunca incluem canais privados.
