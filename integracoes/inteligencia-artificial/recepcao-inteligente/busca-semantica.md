# Busca Semântica

A **busca semântica** (também chamada de **busca por significado** ou **Embeddings**) permite que o sistema encontre o conteúdo certo mesmo quando o cliente usa palavras diferentes das que estão cadastradas.

Exemplo:

* Cliente escreve: "Preciso atualizar meu boleto"
* Base de conhecimento tem: "Como emitir segunda via"

O sistema entende que os dois assuntos são parecidos e encontra a resposta.

Essa busca é usada em:

* **Base de Conhecimento** (textos e arquivos)
* **Base de Conhecimento no modo "Usar todas as bases de conhecimento"** — nesse modo a busca é sempre por significado, sem palavras-chave por base
* **Arquivos da IA**
* **Busca por intenção do catálogo** na Recepção Inteligente
* **Correspondência semântica de arquivos**

***

## ⚙️ Como abrir a configuração

1. Na tela **Base de Conhecimento**, clique no botão **Configurações** (canto superior direito)
2. A janela **Busca por significado** se abre

> 💡 A mesma janela também é aberta pelo botão **Configurar** da busca por intenção no catálogo e pelo botão **Configurações** da tela **Arquivos da IA**. A configuração é por empresa e vale para todas essas telas.

***

## 1️⃣ Escolha de onde vem a inteligência artificial

No topo da janela aparecem as opções de escolha:

| Opção | O que significa |
| --- | --- |
| **Usar a IA incluída no plano** | O sistema já traz a IA pronta para uso. Tem limite mensal e para quando o limite acaba. Não precisa de chave. Essa opção só aparece se o seu plano incluir IA para este recurso. |
| **Usar minha própria API** | Você usa a sua própria conta em um provedor de IA e paga direto a ele. Não consome o limite da IA incluída. |

A escolha é **salva na hora** em que você clica nela.

Não confunda esta escolha com a configuração de IA da **Recepção Inteligente** (que conversa com o cliente). Aqui a escolha vale apenas para a **busca por significado**.

***

## 2️⃣ Veja a configuração em uso agora

O quadro **Configuração em uso agora** mostra:

* Um selo **IA do sistema** ou **Configuração da empresa**
* Quando usa a IA do sistema, aparece o texto: *"Sua empresa está usando a inteligência artificial incluída no plano. Não há nada para configurar aqui."*
* Quando usa a configuração da empresa, aparecem o **Serviço** e o **Modelo** ativos
* Se a configuração ainda não foi testada nesta tela: *"Ainda não testada nesta tela. Use \"Testar configuração\" para conferir."*

Se nenhuma configuração estiver ativa, a janela mostra: *"Nenhuma configuração de busca por significado está ativa."* (ou o motivo informado pelo sistema).

***

## 3️⃣ Configure a sua própria API

Ao escolher **Usar minha própria API**, preencha os campos abaixo.

### Serviço de inteligência artificial *

Escolha uma das opções:

| Opção | Quando usar |
| --- | --- |
| **Google Gemini** | Conta no Google Gemini |
| **OpenAI** | Conta na OpenAI |
| **Outro serviço por endereço (URL)** | Qualquer serviço **compatível com a API da OpenAI** — por exemplo, o **9router** |

### Endereço (URL) do serviço *

Só aparece para **Outro serviço por endereço (URL)**.

* Informe apenas o **endereço base** do serviço, **sem** `/embeddings` no fim.
* Exemplo: `https://meu-servico.exemplo.com/v1`
* Se você colar um endereço terminado em `/embeddings` (ou com barra sobrando no fim), o sistema tira essa parte sozinho e avisa: *"Ajustamos o endereço: a parte final /embeddings é acrescentada pelo sistema."*

**Exemplo com o 9router:** use o endereço base do seu 9router, como `https://9router.seusite.com.br/v1`. Confirme o endereço na documentação ou no painel do seu 9router.

### Modelo *

Escolha o modelo que será usado para transformar os textos em números.

* A lista já traz modelos conhecidos de cada serviço. Exemplos:
  * Google Gemini: `gemini-embedding-001` (recomendado) e `text-embedding-004`
  * OpenAI: `text-embedding-3-small` (recomendado), `text-embedding-3-large` e `text-embedding-ada-002`
* Cada opção mostra a quantidade de **dimensões** e um selo **Recomendado**, quando houver
* A opção **✏️ Digitar o nome do modelo** abre o campo **Nome do modelo**, onde você digita o nome exatamente como aparece na documentação do serviço (exemplo: `text-embedding-3-small`). É o caminho indicado para serviços por URL, como o 9router
* O botão **Carregar modelos do serviço** busca a lista de modelos no próprio serviço. Ele só funciona depois que você informa a chave de acesso (ou quando já existe uma chave salva)
  * A lista pode mostrar também: *"O serviço confirmou que este modelo faz busca por significado."* ou *"O serviço não confirma se este modelo faz busca por significado."*
  * Se o serviço não confirmar, a lista é apenas uma **sugestão**: confira na documentação do serviço qual modelo faz busca por significado
  * Se a lista falhar ou vier vazia, a própria tela mostra a mensagem

> ⚠️ Para o serviço **Outro serviço por endereço (URL)**, o sistema não conhece a lista de modelos. Digite o nome do modelo de embedding conforme a documentação do serviço (no caso do 9router, o nome do modelo de embeddings disponível nele).

### Chave de acesso *

* Na primeira vez, cole a chave de acesso criada no provedor (ou no 9router)
* A chave fica guardada no sistema e **nunca é mostrada de volta** nesta tela
* Se já existe uma chave salva, o campo aparece como **Substituir a chave de acesso**, com o aviso *"Deixe em branco para manter a chave atual. Preencha apenas para trocá-la."*

### Aviso sobre modelos que não reduzem o vetor

Quando o modelo escolhido não aceita gerar vetores reduzidos, a tela mostra:

* *"Este modelo não aceita gerar vetores reduzidos. A busca por significado do catálogo continua funcionando, mas cobre menos produtos de uma vez; a busca por palavras segue cobrindo o catálogo inteiro."*

Isso não impede o uso. Apenas indica que a busca por significado do catálogo pode cobrir menos produtos de uma vez.

***

## 🧪 Testar a configuração

O botão **Testar configuração** usa o que está preenchido nos campos **naquele momento**, mesmo sem salvar.

* O teste só fica disponível quando o serviço, o modelo (e o endereço, se for por URL) estão preenchidos, e quando há uma chave digitada ou uma chave já salva
* Depois de digitar algo ainda não salvo, a tela avisa: *"O teste usa o que está nos campos acima, mesmo sem salvar. Depois de aprovar, salve para a busca passar a usar essa configuração."*

O **Resultado do teste** mostra o **Modelo testado** e uma lista de etapas, cada uma com um ícone:

| Etapa | O que confere |
| --- | --- |
| **Conexão com o serviço** | Se o endereço responde e aceita a chave |
| **Resposta recebida** | Se o serviço devolveu a resposta esperada |
| **Teste de busca** | Se a busca por significado funcionou |

* Ícone verde = etapa ok
* Ícone vermelho = etapa com falha (a mensagem abaixo explica o motivo)
* Ícone cinza = etapa não executada (porque uma etapa anterior falhou)

No fim, a linha **Configuração em uso agora** também passa a mostrar *"Testada agora: funcionando."* ou *"Testada agora: com problema. Veja o resultado abaixo."*

> ⚠️ Testar não salva. Depois de aprovar o teste, clique em **Salvar**.

***

## 💾 Salvar e reprocessar o conteúdo

Ao clicar em **Salvar**, o sistema valida os campos obrigatórios (serviço, modelo, endereço quando for por URL e chave de acesso).

### Aviso antes de salvar

Se você **trocou o serviço ou o modelo**, aparece um aviso:

* **Título:** *"Isso exige reprocessar o conteúdo"*
* **Mensagem:** *"Ao trocar o serviço ou o modelo, o conteúdo já processado deixa de ser usado pela busca por significado até ser lido de novo. A busca por palavras continua funcionando. Deseja salvar mesmo assim?"*

Clique em **Salvar** para confirmar ou em **Cancelar** para voltar.

> ⚠️ **Importante:** cada serviço de inteligência artificial entende os textos à sua maneira. Por isso, trocar o **serviço** ou o **modelo** torna os dados já processados **incompatíveis** com a nova escolha. Será necessário **reprocessar** o conteúdo já cadastrado (Base de Conhecimento, arquivos e catálogo) para a busca por significado voltar a encontrar esse conteúdo. Enquanto isso não termina, a busca por palavras continua funcionando normalmente.

A mesma regra vale ao **mudar entre IA do sistema e chave própria**: o sistema recarrega a configuração em uso e pode ser necessário reprocessar o conteúdo.

### Quadro "Reprocessamento necessário"

Quando existe conteúdo processado com outra configuração, aparece o quadro **Reprocessamento necessário**, com:

* **Resumo:** *"Conteúdo a reprocessar: X item(ns) da base de conhecimento e Y produto(s) do catálogo."*
* **Explicação:** *"Cada serviço entende os textos à sua maneira, então o conteúdo já processado precisa ser lido de novo pelo serviço escolhido. Enquanto isso não termina, a busca por significado pode não encontrar parte do conteúdo. A busca por palavras continua funcionando normalmente."*
* **Consumo:**
  * Com a sua própria API: *"O reprocessamento usa a sua própria chave e consome o que o serviço cobrar por ela."*
  * Com a IA do sistema: *"O reprocessamento usa a IA do sistema e consome o seu limite mensal, como qualquer outro uso."*
* **Botão Reprocessar agora**

Ao clicar em **Reprocessar agora**:

1. O sistema calcula o que será reprocessado e inicia o trabalho
2. Aparece uma barra de progresso com **processados / total**
3. O aviso diz: *"Reprocessando em segundo plano. Pode fechar esta janela: o trabalho continua."*
4. Ao terminar, a tela mostra o resultado:
   * **Concluído:** *"Concluído: X item(ns) reprocessado(s)."*
   * **Concluído em parte:** *"Concluído em parte: X reprocessado(s), Y com falha. Você pode repetir."*
   * **Interrompido:** *"O reprocessamento foi interrompido. Você pode tentar de novo."*

O botão **Reprocessar agora** fica desligado enquanto um reprocessamento está em andamento e quando a configuração ativa não está disponível.

***

## 🔄 Reprocessar pela tela Base de Conhecimento

Na tela **Base de Conhecimento** também existe o botão **Atualizar Vetores**.

* Ele reprocessa os itens da Base de Conhecimento (não os produtos do catálogo)
* Ao terminar, mostra: *"Vetores atualizados! Total: X | Sucesso: Y | Ignorados: Z | Falhas: W"*
* Se houver falhas, uma faixa vermelha fica na tela com o motivo (por exemplo, cota da chave de IA ou chave inválida), em: *"Não foi possível atualizar todos os vetores"*

> 💡 Use **Atualizar Vetores** depois de editar conteúdos da base. Use **Reprocessar agora** (na janela **Busca por significado**) depois de trocar o serviço ou o modelo, porque ele cuida também dos produtos do catálogo.

***

## 📄 Arquivos e catálogo

* Para a busca por significado funcionar em **Arquivos da IA** e na **Base de Conhecimento**, é preciso ter uma configuração ativa e testada
* Sem a busca por significado, a Base de Conhecimento em texto continua funcionando apenas por **palavras-chave exatas**
* No modo **Usar todas as bases de conhecimento**, a configuração da busca por significado é **obrigatória**: sem ela configurada, a IA não recebe conteúdo das bases (a tela mostra um aviso vermelho)
* O upload de arquivos na Base de Conhecimento fica indisponível sem a busca por significado configurada
* No catálogo, a **busca por intenção** usa esta mesma configuração. Se você trocar o serviço ou o modelo, os produtos também precisam ser reprocessados (o quadro **Reprocessamento necessário** já mostra a quantidade de produtos)

> ⚠️ A mensagem de aviso de upload indisponível na tela ainda pode citar "Gemini" no texto. Isso é apenas texto da tela; a configuração aceita Google Gemini, OpenAI ou outro serviço por URL.

***

## ❓ Dúvidas rápidas

**Posso usar o 9router como provedor de busca por significado?**
Sim. Escolha **Usar minha própria API** → **Outro serviço por endereço (URL)**. Informe o endereço base do seu 9router (por exemplo, `https://9router.seusite.com.br/v1`), digite o nome do modelo de embeddings conforme o 9router e informe a chave de acesso. Depois, clique em **Testar configuração** e em **Salvar**.

**Qual a diferença entre usar a IA do plano e a minha própria API?**
Com a IA do plano, o serviço já vem configurado e o uso conta no limite mensal do plano. Com a sua API, você usa a sua chave, paga direto ao provedor e não consome o limite da IA incluída.

**Preciso salvar antes de testar?**
Não. O teste usa o que está nos campos. Mas o teste não salva: depois de aprovar, clique em **Salvar**.

**Troquei o modelo e a busca parou de achar alguns conteúdos. Por quê?**
Porque cada serviço ou modelo gera os vetores de uma forma diferente. Os dados já cadastrados ficam incompatíveis até serem reprocessados. Use **Reprocessar agora** no quadro **Reprocessamento necessário**.

**A busca por palavras-chave continua funcionando durante o reprocessamento?**
Sim. A busca por palavras continua funcionando normalmente.

**Uso "Usar todas as bases de conhecimento" e a IA não recebe conteúdo. O que falta?**
Nesse modo a busca é sempre por significado e depende desta configuração. Configure a busca por significado (Embedding) nesta janela. Enquanto ela não estiver configurada, a Recepção Inteligente mostra um aviso vermelho no modo "Usar todas" e a IA não consulta as bases.

**Onde vejo a configuração que está valendo agora?**
No quadro **Configuração em uso agora**, no topo da janela **Busca por significado**.
