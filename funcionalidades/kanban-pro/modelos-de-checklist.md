---
icon: list-check
description: >-
  Crie modelos de checklist reutilizáveis e aplique nos cards do Kanban Pro com
  um clique.
---

# Modelos de Checklist

Os **modelos de checklist** são listas de atividades prontas, reutilizáveis, que você aplica aos cards do Kanban Pro. Em vez de digitar as mesmas etapas em cada card, você cria o modelo uma vez e o reaproveita.

**Exemplo:** um modelo “Onboarding de cliente” com as atividades _Enviar contrato_, _Criar grupo_, _Agendar treinamento_ e _Confirmar pagamento_. Ao abrir um card novo, você aplica o modelo e o checklist já vem preenchido.

## 📍 Onde encontrar

No **quadro do Kanban Pro**, na barra superior, clique no ícone de **checklist** (✔). O botão aparece apenas para quem pode **gerenciar modelos** (administradores e responsáveis pelo quadro).

A janela **“Modelos de Checklist”** abre com a lista dos modelos já criados e o botão **Criar modelo**.

## ➕ Criar um modelo

1. Na janela **Modelos de Checklist**, clique em **Criar modelo**.
2. Dê um **nome** ao modelo (obrigatório).
3. Em **Atividades**, digite a atividade no campo **“Nova atividade (Enter para adicionar)”** e pressione **Enter** (ou clique no **+**).
4. Repita para cada atividade.
5. Arraste as atividades pela alça (ícone de linhas) para mudar a ordem.
6. Clique em **Salvar**.

O modelo só pode ser salvo com **nome preenchido** e **pelo menos uma atividade** — o botão Salvar fica desabilitado enquanto faltar algum dos dois.

> 💡 A ordem das atividades no modelo é a ordem em que elas entram no card. Deixe primeiro o que precisa ser feito primeiro.

## ✏️ Editar um modelo

Na lista, clique no ícone de **lápis** ao lado do modelo. A janela abre o nome e as atividades atuais:

* edite o texto de uma atividade diretamente no campo;
* use a lixeira para remover uma atividade;
* digite novas atividades no campo de baixo.

Clique em **Salvar** para confirmar.

> ⚠️ Editar o modelo **não altera** cards que já usaram esse modelo. As atividades aplicadas viram uma **cópia própria** de cada card.

## 🗑️ Excluir um modelo

Clique no ícone de **lixeira** ao lado do modelo e confirme. A exclusão remove o modelo da lista, mas **mantém intactos** os checklists já aplicados nos cards.

## ✅ Aplicar um modelo em um card

1. Abra o **card** desejado.
2. Vá até a aba **Checklist**.
3. Clique em **Selecionar modelo**.
4. Escolha o modelo na lista (cada item mostra o nome e quantas atividades tem).
5. **Se o card ainda não tem itens**, o checklist é preenchido na hora.
6. **Se o card já tem itens**, o sistema pergunta o que fazer:
   * **Acrescentar** — mantém os itens atuais e soma os do modelo;
   * **Substituir** — troca o checklist atual pelos itens do modelo.

Ao aplicar, uma mensagem confirma: _\"Modelo “X” aplicado ao card.\"_ Se algum item for ignorado, a mensagem informa quantos foram.

> 💡 Cada card recebe uma **cópia** dos itens do modelo. Pode editar, marcar, atribuir responsável e prazo em cada item sem medo de mexer no modelo original.

## 🧭 Quando usar modelos

* **Processos repetitivos** — onboarding, orçamento, implantação, suporte.
* **Padronização da equipe** — todos seguem as mesmas etapas mínimas.
* **Conferência rápida** — ao mover um card de etapa, o checklist mostra o que falta.

> 💡 Combine os modelos com as **etapas** do quadro: um modelo para a etapa “Negociação”, outro para “Implantação”. Ao mover o card, aplique o modelo da nova fase.

## ❓ Problemas comuns

**\"Não encontro o botão de modelos.\"**
Ele aparece só para quem gerencia modelos. Peça a um administrador para criar/ajustar os modelos.

**\"O botão Salvar está desabilitado.\"**
Falta o nome ou pelo menos uma atividade no modelo.

**\"Editei o modelo e os cards antigos não mudaram.\"**
É o comportamento esperado: cada card guarda a própria cópia das atividades.

**\"Apliquei o modelo e dupliquei atividades.\"**
Na pergunta de confirmação, escolha **Substituir** em vez de **Acrescentar**.

**\"Excluí o modelo e perdi os checklists dos cards.\"**
Não perdeu: a exclusão afeta apenas usos futuros.

***

## 👣 Próximos passos

* [Cards](cards.md) — a aba Checklist e os demais campos do card
* [Etapas (Colunas)](etapas-colunas.md)
* [Kanban Pro](README.md)
