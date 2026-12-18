# Estilo de atendimento da IA

O card **Estilo de atendimento da IA** fica na aba **Personalidade** da Recepção Inteligente. Ele permite escolher **como a IA fala com os clientes** — tom de voz, formalidade, tamanho das respostas e outras preferências — sem precisar reescrever o prompt.

> 💡 **Em palavras simples:** o prompt principal diz **o que** a IA deve fazer. O estilo diz **como** ela deve falar. As duas coisas se somam.

> ⚠️ As opções de estilo **não substituem** as regras de segurança, de preço e de transferência do sistema. A própria tela avisa isso no topo do card.

---

## 📍 Onde configurar

1. Acesse **Automação e Integrações → IA e Integrações**.
2. Clique em **Editar** na integração da **Recepção Inteligente**.
3. Abra a aba **Personalidade**.
4. O card **Estilo de atendimento da IA** fica no topo da aba, acima dos modelos de atendimento e do prompt principal.

> ⚠️ As alterações só valem depois de clicar em **Salvar** na integração.

---

## 🎛️ Opções do card

### 🗣️ Tom de voz

Escolha o jeito geral da conversa:

| Opção | Como a IA fala |
| --- | --- |
| **Profissional e direto** | Vai direto ao assunto, sem rodeios |
| **Amigável e acolhedor** | Atende com calma e simpatia |
| **Empático e atencioso** | Demonstra cuidado com a situação do cliente |
| **Descontraído e leve** | Conversa de forma mais solta e informal |

### 🧾 Nível de formalidade

| Opção | Como a IA trata o cliente |
| --- | --- |
| **Neutro (educado e natural)** | Trato educado, sem ser formal demais |
| **Informal (você, linguagem do dia a dia)** | Fala com o cliente de forma próxima |
| **Formal (senhor/senhora)** | Usa tratamento mais respeitoso e formal |

### 📏 Tamanho das respostas

| Opção | Resultado |
| --- | --- |
| **Médias (equilibradas)** | Respostas nem curtas nem longas |
| **Curtas (até 2 frases)** | Respostas rápidas e objetivas |
| **Detalhadas (explica com calma)** | Respostas mais completas, com explicação |

### 👋 Como cumprimentar

| Opção | Resultado |
| --- | --- |
| **Natural (cumprimenta no início e segue)** | Dá um "oi" e já continua o atendimento |
| **Caloroso, usando o nome do cliente** | Cumprimenta de forma mais afetuosa, com o nome do cliente |
| **Direto ao ponto (sem cumprimentar)** | Já vai ao assunto, sem saudação |

### 📝 Informações que a IA pode pedir

Você pode escolher **uma ou mais** informações que a IA pode solicitar ao cliente:

* **Nome do cliente**
* **Telefone/WhatsApp**
* **E-mail**
* **Cidade**
* **Produto ou serviço de interesse**
* **Motivo do contato**

A tela explica: *"A IA pede só o que ainda falta, uma coisa por vez. Ex.: nome e telefone para retorno."*

> 💡 Deixe em branco se não quiser que a IA peça dados ao cliente.

### 🛍️ Como apresentar produtos do catálogo

Esta opção só tem efeito quando o **catálogo está ligado na aba Produtos**. Se o catálogo estiver desligado, o campo fica bloqueado e a tela avisa: *"Ative o catálogo na aba Produtos para usar esta opção."*

| Opção | Como a IA apresenta os produtos |
| --- | --- |
| **Resumo curto (nome, preço e uma frase)** | Apresenta o essencial de cada produto |
| **Descrição mais completa** | Mostra mais detalhes do produto quando existe |
| **Comparar opções lado a lado** | Compara 2 ou 3 opções, destacando diferenças |

> 💡 Para escolher **quando** a IA mostra produtos, **quanto** mostra e **o que destacar**, use o card **Como a IA consulta e apresenta os produtos**, na aba **Produtos**. Veja [Comportamento do catálogo na IA](comportamento-do-catalogo-na-ia.md).

### 🔁 Quando encaminhar para uma pessoa

Define em que momento a IA deve passar o atendimento para um atendente:

| Opção | Quando a IA encaminha |
| --- | --- |
| **Quando o cliente pedir** | Somente se o cliente pedir ou demonstrar que quer falar com alguém |
| **Quando a dúvida for complexa** | Quando o assunto foge do que ela consegue resolver |
| **Em negociação ou pedido de desconto** | Quando o cliente pede desconto, negocia valor ou condição |
| **Só se o cliente insistir** | A IA tenta resolver primeiro e só passa para uma pessoa se o cliente insistir |

> ⚠️ **A transferência depende da aba Automação.** Se não houver fila nem atendente configurado lá, o campo mostra: *"Sem fila ou atendente configurado, a IA não promete encaminhamento."*

### ✏️ Instruções adicionais (opcional)

Campo de texto livre para detalhes do seu negócio, em linguagem simples. Exemplo da tela: *"Pergunte a cidade antes de falar de prazo."*

* Limite: **4.000 caracteres**.
* Não pode autorizar invenção de dados.
* Não remove regras de segurança, preço ou transferência.
* Nunca substitui o **prompt principal**.

---

## ♻️ Restaurar a configuração padrão

Use o botão **Restaurar configuração padrão** no canto superior direito do card.

Ao clicar, o sistema pergunta: **"Restaurar configuração padrão?"**, com o aviso: *"As preferências de estilo serão substituídas pelos padrões do sistema. O prompt principal e as demais configurações não serão alterados."*

Se confirmar:

* o card volta aos valores padrão do sistema;
* aparece a mensagem **"Configuração padrão restaurada."**;
* o **prompt principal**, os modelos de atendimento e as demais configurações **não mudam**.

---

## ✅ Como saber se deu certo

* O estilo escolhido está preenchido no card **Estilo de atendimento da IA**.
* Você clicou em **Salvar** na integração.
* Ao conversar com a IA (no simulador ou em um teste real), as respostas seguem o tom, o tamanho e o cumprimento escolhidos.
* Se escolheu uma opção de transferência, lembre-se de conferir se há fila ou atendente configurado na aba **Automação**.

> 💡 Use o **Simulador de conversa** para comparar estilos antes de publicar. O simulador reproduz o prompt e o estilo, mas não envia mensagens reais. Veja [Simulador de conversa e testes](simulador-de-conversa.md).

---

## ❓ Perguntas frequentes

**O estilo substitui o prompt principal?**
Não. O estilo ajusta como a IA fala; o prompt principal continua sendo as instruções principais.

**As opções de estilo podem liberar desconto ou mudar o preço?**
Não. Preço, estoque e regras de segurança continuam sendo controlados pelo sistema.

**Posso escolher várias informações que a IA pode pedir?**
Sim. O campo **Informações que a IA pode pedir** aceita várias opções. A IA pede uma coisa por vez e só o que ainda falta.

**Por que a opção de catálogo está bloqueada?**
Porque o catálogo está desligado na aba **Produtos**. Ligue o catálogo para liberar o campo.

**Por que a IA não promete encaminhar para um atendente?**
Porque não há fila nem atendente configurado na aba **Automação**. Configure um destino para a transferência funcionar.

**Preciso restaurar o padrão se mudar de ideia?**
Não. Basta escolher outra opção e clicar em **Salvar**. O botão **Restaurar configuração padrão** serve para voltar todos os campos do card de uma vez.

---

## 👣 Próximos passos

* [Recepção Inteligente](README.md)
* [Criar e ativar a integração](como-ativar-a-integracao.md)
* [Instruções eficientes para a IA](como-criar-instrucoes-eficientes-para-atendimento-automatico-com-ia.md)
* [Comportamento do catálogo na IA](comportamento-do-catalogo-na-ia.md)
* [Simulador de conversa e testes](simulador-de-conversa.md)
