# Automação de Grupos

A **Automação de Grupos** é um módulo à parte para cuidar dos **grupos de WhatsApp**: mandar boas-vindas, aprovar ou recusar entradas, pedir aceite dos termos, moderar mensagens, oferecer comandos no grupo, medir a atividade e gerar resumos por IA.

A ideia principal é simples: você cria **um modelo** com todas as regras que quiser e depois **aplica esse mesmo modelo em vários grupos de uma vez**. Para mudar o que o modelo faz, basta editá-lo — a mudança vale para todos os grupos que usam ele.

> 🧭 **Esta documentação foi feita a partir das telas do sistema.** Alguns comportamentos dependem do servidor e estão marcados com **“precisa confirmar”** ao longo dos guias.

***

## 📍 Onde encontrar

1. Acesse **Automação e Integrações**.
2. Clique no card **Automação de Grupos**.
3. A tela abre na aba **Modelos**.

> 💡 A tela só aparece para **administradores e supervisores**. Usuários comuns não têm acesso a este módulo.

***

## ✅ Antes de começar: o que é necessário

Para o módulo funcionar, três pontos precisam estar certos:

| Requisito | O que verificar |
| --- | --- |
| **Adicional contratado** | O plano ou um adicional precisa incluir **Automação de grupos** (`groupAutomation`). Sem isso, a tela mostra o aviso de recurso indisponível e a opção de contratar o adicional. |
| **Canal compatível conectado** | A automação só funciona nos canais **WhatsApp Plus** e **Wuzapi**. A API oficial do WhatsApp, os hubs e o Telegram não são compatíveis. |
| **Mensagens de grupo chegando** | O canal e a empresa precisam estar configurados para **não ignorar mensagens de grupos**. Veja [Liberar Grupos WhatsApp](../../whatsapp/liberar_grupos_whatsapp.md). |

**Sem um canal compatível**, a página mostra **“Nenhum canal compatível conectado”** e o botão **Ir para Canais**. O botão de comprar o adicional só aparece quando existe um canal **Plus** ou **Wuzapi** conectado; se não houver, a tela pede para conectar um desses canais antes de comprar.

> ⚠️ **Precisa confirmar:** o frontend verifica apenas o adicional **Automação de grupos**. Não foi possível confirmar se o módulo também exige a opção **Grupos** do plano (a mesma usada para receber conversas de grupos no Atendimento).

***

## 🗂️ As abas do módulo

No topo da tela ficam sete abas:

| Aba | Para que serve |
| --- | --- |
| **Modelos** | Criar, editar, aplicar e excluir os modelos de automação. |
| **Grupos** | Ver os grupos do canal, aplicar um modelo, ligar/desligar e remover a automação de cada grupo. |
| **Moderação** | Ver o histórico de tudo o que a moderação detectou e o que foi feito. |
| **Denúncias** | Ver as denúncias feitas pelos membros e agir sobre elas. |
| **Solicitações** | Ver os pedidos de entrada que passaram pelos termos de uso. |
| **Estatísticas** | Ver entradas, saídas e mensagens observadas nos grupos com automação ativa. |
| **Resumos** | Pedir, ler, copiar e apagar resumos de conversas gerados por IA. |

***

## 🚀 Primeiros passos (ordem recomendada)

1. **Crie um modelo** na aba **Modelos** e ative as automações que quiser: boas-vindas, aprovação de entrada, termos, moderação, comandos, estatísticas e/ou resumo por IA. Veja [Modelos de automação](modelos.md).
2. **Aplique o modelo aos grupos** na aba **Grupos**. Ao aplicar, os grupos selecionados já ficam com a automação ligada. Veja [Aplicar modelo aos grupos](grupos.md).
3. **Acompanhe o dia a dia** nas abas de acompanhamento:
   * [Termos de entrada e aba Solicitações](termos-de-entrada.md)
   * [Moderação e aba Moderação](moderacao.md)
   * [Comandos no grupo e aba Denúncias](comandos-no-grupo.md)
   * [Estatísticas](estatisticas.md)
   * [Resumos por IA](resumos.md)

> 💡 Você pode começar com um modelo “só para testar” em um grupo pequeno e, quando estiver satisfeito, aplicar o mesmo modelo nos demais grupos.

***

## ⚠️ O que este módulo não faz

* **Não funciona na API oficial do WhatsApp (WABA), em hubs nem no Telegram.** A API oficial não oferece suporte a grupos.
* **Não substitui as ações manuais de grupos no Atendimento.** Criar grupo, administrar participantes, marcar com @ e apagar mensagens manualmente continuam em [Grupos no atendimento](../../atendimento/tela-atendimento.md#grupos-no-atendimento) e em [Liberar Grupos WhatsApp](../../whatsapp/liberar_grupos_whatsapp.md).
* **Não tem “banimento” de grupo.** O WhatsApp não oferece essa ação. Quando a moderação ou uma denúncia remove alguém, a pessoa **sai do grupo**, mas pode voltar por um link de convite — a menos que o grupo use **Aprovar novos participantes**.
* **Não mede tudo.** O sistema só mostra o que o provedor do WhatsApp avisa: não existem dados de reações, leituras, respostas nem total de membros.

***

## ❓ Perguntas frequentes

**Mudei o modelo. Preciso aplicar de novo em todos os grupos?**
Não. Ao editar um modelo, a mudança vale para todos os grupos que já usam aquele modelo.

**Posso ter configurações diferentes por grupo?**
Sim, usando modelos diferentes: aplique um modelo em alguns grupos e outro modelo em outros. Não existe configuração individual “só deste grupo”.

**O que acontece se eu excluir um modelo?**
Os grupos que usavam esse modelo ficam **sem automação**. A tela avisa quantos grupos serão afetados antes de confirmar.

**Desligar uma seção do modelo apaga o que eu já escrevi?**
Não. Os textos, listas e ajustes continuam salvos para você ligar de novo quando quiser.

**Os resumos gastam algo?**
Sim. Os resumos por IA usam a **mesma IA e a mesma cota mensal do Copilot** da sua empresa. Veja [Resumos por IA](resumos.md).

***

## 👣 Próximos passos

* [Modelos de automação](modelos.md)
* [Aplicar modelo aos grupos](grupos.md)
* [Liberar Grupos WhatsApp](../../whatsapp/liberar_grupos_whatsapp.md)
* [Canais Disponíveis](../../../canais-disponiveis/canais-disponiveis.md)
* [Automação](../README.md)
