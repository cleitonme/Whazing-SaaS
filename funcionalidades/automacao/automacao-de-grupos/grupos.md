# Aplicar modelo aos grupos

A aba **Grupos** é onde você vê os grupos de um canal e decide **qual modelo vale em cada grupo**. É aqui que a automação realmente começa a funcionar.

> 💡 A configuração fica no **modelo**, não no grupo. No grupo você só escolhe **qual modelo** usar e se a automação está **ligada** ou **desligada**.

***

## 🖥️ O que aparece na aba Grupos

No topo ficam os filtros:

| Filtro | O que faz |
| --- | --- |
| **Canal de WhatsApp** | Escolhe qual canal conectado usar. Só aparecem canais compatíveis (**WhatsApp Plus** e **Wuzapi**). Ao trocar de canal, a lista de grupos é recarregada. |
| **Buscar grupo pelo nome** | Procura pelo nome do grupo. |
| **Filtrar** | Mostra **Todos os grupos**, **Com automação**, **Sem automação** ou um modelo específico. |

A tabela mostra:

| Coluna | O que mostra |
| --- | --- |
| **Grupo** | Nome do grupo. |
| **Modelo** | Nome do modelo aplicado ou **Sem automação**. |
| **Ligada** | Botão de ligar/desligar a automação **naquele grupo**. |

> ⚠️ Se o canal selecionado estiver **desconectado**, a tela avisa: *“Este canal está desconectado. Reconecte-o para ver os grupos.”* Reconecte o canal em **Canais** e volte para esta aba.

> 💡 Se não aparecer nenhum grupo, confira se o canal está conectado e se as mensagens de grupo estão liberadas — veja [Liberar Grupos WhatsApp](../../whatsapp/liberar_grupos_whatsapp.md).

***

## ⚙️ Ligar ou desligar um grupo

Na coluna **Ligada**, clique no botão do grupo:

* **Desligado → Ligado:** a automação passa a valer no grupo, usando o modelo que já está aplicado.
* **Ligado → Desligado:** a automação para naquele grupo. O vínculo com o modelo continua; os dados e textos do modelo não são apagados.

O botão fica **bloqueado** quando o grupo ainda está **Sem automação**. Ao passar o mouse, a tela explica: *“Aplique um modelo neste grupo antes de ligar.”*

***

## ➕ Aplicar um modelo em grupos

Você pode aplicar de dois jeitos:

### Pelo card do modelo

1. Na aba **Modelos**, clique em **Aplicar em grupos** no card do modelo.
2. A janela **Aplicar modelo em grupos** abre com o modelo já escolhido.
3. Escolha o **Canal** e marque os grupos.
4. Clique em **Aplicar em X grupo(s)**.

### Pela aba Grupos (seleção em lote)

1. Na aba **Grupos**, marque a caixa dos grupos que vão usar o modelo.
2. Na barra que aparece, clique em **Aplicar modelo**.
3. Na janela, escolha o **Modelo** (se veio pela seleção em lote, o primeiro já aparece sugerido; você pode trocar).
4. Escolha o **Canal**, confira os grupos marcados e clique em **Aplicar em X grupo(s)**.

> 💡 Se você ainda não criou nenhum modelo, a tela avisa: **“Crie um modelo antes de aplicar nos grupos”**.

### O que tem na janela “Aplicar modelo em grupos”

| Item | O que faz |
| --- | --- |
| **Modelo** | Qual modelo será aplicado nos grupos marcados. |
| **Canal de WhatsApp** | De qual canal são os grupos. Ao trocar, a lista é recarregada. |
| **Buscar grupo pelo nome** | Filtra a lista pelo nome do grupo. |
| **Selecionar os visíveis** | Marca só os grupos que estão aparecendo na lista com o filtro atual. |
| **Limpar seleção** | Desmarca todos. |
| **Lista de grupos** | Cada linha tem uma caixa de seleção, o nome do grupo e o modelo que ele já usa (ou **Sem automação**). |
| **Aplicar em X grupo(s)** | Confirma. Fica desativado enquanto não houver grupo marcado e modelo escolhido. |

**O que acontece ao confirmar:**
* o sistema aplica o modelo nos grupos marcados e **liga a automação** neles;
* mostra o aviso **“Aplicado em X grupo(s)”**;
* a janela fecha e as abas **Modelos** e **Grupos** são atualizadas.

> ⚠️ **Precisa confirmar:** o frontend recebe do servidor um limite de grupos por aplicação (valor padrão de 200), mas a janela não mostra aviso de quantidade máxima. Quem recusa a aplicação acima do limite é o servidor.

***

## 🧰 Ações em lote na aba Grupos

Depois de marcar um ou mais grupos, aparece uma barra de ações:

| Ação | O que faz |
| --- | --- |
| **Aplicar modelo** | Abre a janela para aplicar um modelo aos grupos marcados. |
| **Desligar** | Desliga a automação dos grupos marcados que já têm modelo. Fica desativado se nenhum grupo marcado tiver modelo. |
| **Remover automação** | Tira o modelo dos grupos marcados. Pede confirmação: **“Remover a automação de X grupo(s)?”**. |

> 💡 **Desligar** só pausa a automação — o grupo continua usando o mesmo modelo e você pode ligar de novo quando quiser. **Remover automação** desfaz o vínculo com o modelo; para voltar, será preciso aplicar um modelo novamente.

***

## 🔎 Ordenação e paginação

* Clique no título das colunas **Grupo**, **Modelo** ou **Ligada** para ordenar a lista.
* A tabela mostra **20, 50 ou 100** grupos por página (você escolhe no rodapé).

***

## 👣 Próximos passos

* [Modelos de automação](modelos.md)
* [Termos de entrada](termos-de-entrada.md)
* [Moderação](moderacao.md)
* [Comandos no grupo](comandos-no-grupo.md)
* [Estatísticas](estatisticas.md)
* [Resumos por IA](resumos.md)
* [Voltar para Automação de Grupos](README.md)
