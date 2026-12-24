# Controle de Espaço em Uso e Venda de Adicionais de Armazenamento

> **Disponível a partir da versão 3.0**

O Whazing permite controlar quanto espaço de armazenamento cada empresa pode utilizar e oferecer **espaço adicional como uma compra separada**.

Esse recurso permite que o administrador do SaaS defina um limite de armazenamento no plano e, quando necessário, venda GB adicionais para o cliente.

***

### 📌 O que é o espaço em uso?

O sistema calcula automaticamente o espaço utilizado pela empresa para armazenar arquivos, mídias e outros conteúdos.

O armazenamento pode ser controlado diretamente pelo plano contratado.

Por exemplo:

* Plano com **5 GB** → empresa pode utilizar até 5 GB.
* Plano com **20 GB** → empresa pode utilizar até 20 GB.
* Plano com **0 GB** → armazenamento **ilimitado**.

> 💡 **Importante:** quando a empresa atinge **100% ou mais** do limite de armazenamento, o sistema pode **ocultar os arquivos das conversas na tela de atendimento**, conforme a configuração de bloqueio explicada abaixo. **Nenhum arquivo é apagado** e o sistema não apaga arquivos automaticamente.
>
> O bloqueio não acontece quando o plano tem armazenamento **ilimitado** (`0 GB`) nem quando a empresa ainda não tem um cálculo de uso registrado. O sistema usa o último cálculo de armazenamento guardado para a empresa.

O status do espaço aparece na janela **Espaço Usado**:

| Uso do limite | Status exibido |
| ------------- | -------------- |
| Abaixo de 80% | **Dentro do limite** |
| De 80% a 94,99% | **Atenção: perto do limite** |
| De 95% a 99,99% | **Uso crítico** |
| 100% ou mais | **Limite excedido** |

> 📌 O percentual mostrado na barra é arredondado para exibição. O status e o bloqueio usam o valor exato do cálculo.

***

## 🏢 Configurando o limite no plano

Para configurar o espaço disponível:

**Painel SaaS → Comercial → Planos**

Ao criar ou editar um plano, localize:

#### Limite de armazenamento (GB)

Informe a quantidade de GB permitida para as empresas daquele plano.

| Valor | Significado             |
| ----- | ----------------------- |
| `0`   | Armazenamento ilimitado |
| `1`   | 1 GB                    |
| `5`   | 5 GB                    |
| `10`  | 10 GB                   |
| `50`  | 50 GB                   |

#### 📸 Sugestão de imagem

**Captura de tela:** tela de cadastro/edição de plano destacando o campo **"Limite de armazenamento (GB)"**.

<figure><img src="../.gitbook/assets/cadastroplanoespaço.png" alt=""><figcaption></figcaption></figure>

***

## 💰 Criando um adicional de armazenamento

Quando o espaço incluído no plano não for suficiente, o SaaS pode oferecer um adicional de armazenamento.

Acesse:

**Painel SaaS → Comercial → Adicionais**

Clique em **Criar Adicional**.

Na tela de cadastro, configure:

#### Nome

Nome que será apresentado para o cliente.

Exemplo:

**Armazenamento adicional**

#### Descrição

Explique o que o adicional oferece.

Exemplo:

> Adicione espaço de armazenamento à sua conta.

#### Tipo

Selecione:

**Armazenamento (GB)**

#### Quantidade

Informe quantos GB serão adicionados.

Exemplo:

**1 GB**

Se quiser vender um pacote maior:

**10 GB**

#### Valor mensal

Informe o preço mensal do adicional.

Exemplo:

**R$ 1,00**

***

### 🧾 Tipo de contratação

O campo **Tipo de contratação** determina quem pode contratar o adicional.

#### Compra pelo cliente

Permite que o próprio cliente contrate o adicional pelo sistema, quando estiver disponível para o plano.

Também existe a possibilidade de o adicional ser utilizado como um serviço privado, dependendo da configuração realizada pelo administrador do SaaS.

***

## 💵 Valor mínimo de cobrança proporcional

O cadastro possui o campo:

**Valor mínimo de cobrança proporcional**

Exemplo:

**R$ 5,00**

Esse valor é utilizado quando o cálculo proporcional gerar uma cobrança muito baixa.

Isso é importante porque algumas plataformas de pagamento possuem um **valor mínimo permitido para uma cobrança**.

#### Exemplo

Um cliente contrata um adicional próximo da data de vencimento.

O sistema calcula somente alguns dias de utilização e o valor proporcional poderia resultar em:

**R$ 0,80**

Se o valor mínimo configurado for:

**R$ 5,00**

o sistema utiliza o valor mínimo definido para evitar uma cobrança abaixo do limite.

> 💡 O valor mínimo deve ser configurado de acordo com as regras da plataforma de pagamento utilizada pelo SaaS.

***

## 📋 Planos disponíveis

Ao cadastrar o adicional, é possível definir quais planos podem utilizar esse adicional.

Por exemplo:

**Armazenamento adicional — 1 GB**

Disponível para:

* Plano Inicial
* Plano Premium
* Plano Empresarial

Isso permite criar adicionais diferentes para diferentes planos.

<figure><img src="../.gitbook/assets/cadastroadicional.png" alt=""><figcaption></figcaption></figure>

***

## ⚙️ Outras opções do adicional

O cadastro também possui opções como:

#### Ativo

Define se o adicional está disponível para utilização.

#### Disponível para Trial

Define se o adicional poderá ser utilizado durante o período de teste.

#### Exigir pagamento antes de liberar

Quando ativado, o adicional somente será liberado após a confirmação do pagamento.

***

## 🛒 Cliente comprando espaço adicional

Depois que o adicional estiver configurado e disponibilizado para o plano do cliente, ele poderá contratar espaço adicional diretamente pelo sistema, quando essa opção estiver disponível no **Dashboard** ou no **Financeiro**.

O cliente poderá visualizar a necessidade de aumentar o armazenamento e contratar o adicional disponível.

Quando a empresa está sem espaço, o administrador ou supervisor também pode comprar o adicional pelo botão **Comprar espaço adicional** no card do fim da conversa, na tela de atendimento. Veja a seção **Comprar espaço adicional pelo atendimento**.

<figure><img src="../.gitbook/assets/vendaespacoaviso.png" alt=""><figcaption></figcaption></figure>

***

## 👨‍💼 Adicionando espaço manualmente pela empresa

O administrador do SaaS também pode adicionar um adicional diretamente para uma empresa.

Acesse:

**Painel SaaS → Empresas → Empresas**

Abra a empresa desejada e utilize a área de **adicionais contratados**.

Essa opção é útil quando o administrador deseja liberar um adicional diretamente para o cliente.

***

## 📦 Adicionais contratados

Depois que os adicionais forem contratados ou adicionados à empresa, eles podem aparecer na lista de **Adicionais contratados**.

Exemplo:

| Adicional          | Status | Cliente | Quantidade |     Valor |
| ------------------ | ------ | ------- | ---------: | --------: |
| Embeddings         | Ativo  | Cliente |         +1 |  R$ 10,00 |
| Integrações        | Ativo  | Cliente |         +1 | R$ 100,00 |
| Armazenamento (GB) | Ativo  | Cliente |      +1 GB |   R$ 1,00 |

<figure><img src="../.gitbook/assets/fiannceiroadicionais.png" alt=""><figcaption></figcaption></figure>

***

## 🌙 Cálculo automático do armazenamento

O cálculo do espaço utilizado é realizado **automaticamente durante a madrugada**.

Essa rotina foi criada para evitar que o cálculo constante do armazenamento prejudique o desempenho do sistema durante o horário comercial.

O sistema verifica o espaço utilizado pelas empresas e atualiza as informações de armazenamento.

### 🔄 Atualização manual

Também é possível atualizar o uso sem esperar a madrugada:

* No painel SaaS, abra **Painel SaaS → Empresas → Empresas → ⋮ (Ações) → Central de ações → Ver espaço usado** e clique em **Atualizar agora**. O administrador do SaaS pode usar esse botão sem limite de frequência.
* Do lado da empresa, o botão **Recalcular armazenamento** só pode ser usado uma vez a cada **6 horas**. Enquanto o botão estiver bloqueado, a tela mostra **Aguarde** com o tempo restante. Se o limite de 6 horas for atingido no servidor, aparece a mensagem **"Você só pode atualizar o armazenamento a cada 6 horas."**.

Se o S3 estiver indisponível no momento da atualização feita pelo painel SaaS, o sistema mostra **"Local atualizado, mas o S3 está indisponível no momento — mantendo o último valor conhecido. Tente novamente em instantes."** e mantém o último valor de S3 conhecido.

O uso também é ajustado logo após uma exclusão de arquivos, sem esperar a madrugada. Depois de comprar um adicional, o novo limite passa a valer na hora; o uso já calculado continua o mesmo até o próximo cálculo.

***

## 🚫 O que o cliente vê quando o espaço acaba

Quando a empresa está com **100% ou mais** do limite e o bloqueio está ativo:

* Na tela de atendimento, **cada foto, vídeo, áudio, figurinha, arquivo ou gravação de chamada** das conversas é substituído por um selo com o texto **Arquivo indisponível: sem espaço**. A prévia de mensagens citadas que contêm arquivo também mostra o selo, em tamanho menor.
* A explicação e os botões aparecem **uma única vez, no fim da conversa**, em um card com o título **Arquivos bloqueados por falta de espaço**. O card só aparece se a conversa tiver pelo menos um arquivo.
* Para os perfis **admin** e **supervisor**, o card mostra os botões **Comprar espaço adicional** e **Apagar mídias antigas**, com o texto: *"A empresa passou do limite de armazenamento. Compre mais espaço ou apague arquivos antigos para voltar a ver os arquivos das conversas. Durante a exclusão, os arquivos voltam a aparecer até o processo terminar."*
* Para os demais perfis, o card não mostra botões e o texto é: *"A empresa passou do limite de armazenamento. Peça ao administrador para comprar mais espaço ou apagar arquivos antigos."*
* O bloqueio é **apenas de exibição na tela de atendimento**: nenhum arquivo é apagado. Mensagens de texto continuam aparecendo normalmente.
* Enquanto uma **exclusão de mídias antigas** está em andamento, o bloqueio é suspenso para **todos os usuários da empresa** e os arquivos voltam a aparecer até o processo terminar. Se, ao terminar, a empresa continuar em 100% ou mais, os arquivos são ocultados novamente; se voltar a ficar abaixo do limite, continuam visíveis.
* As mudanças valem na hora para os usuários da empresa, sem precisar sair ou recarregar a página.

***

## ⚙️ Configurando o bloqueio no painel SaaS

O bloqueio vem **ligado por padrão** para todas as empresas. Para mudar o padrão:

1. Acesse **Painel SaaS → Integrações → Storage / Backblaze / S3**.
2. Localize o card **Bloqueio de arquivos por falta de espaço**.
3. Em **Ativar para todas as empresas**, ligue ou desligue a chave.

O card explica: *"Quando uma empresa passa do limite de armazenamento, os arquivos das conversas deixam de aparecer na tela de atendimento e no lugar deles entra um aviso. Nenhum arquivo é apagado: é só a exibição que fica bloqueada até a empresa adquirir mais espaço ou apagar arquivos antigos."*

A descrição da chave informa: *"Padrão aplicado a todas as empresas que não tenham exceção própria. Enquanto uma exclusão de arquivos estiver em andamento, todos os usuários da empresa voltam a ver os arquivos até o processo terminar."*

* A alteração é salva na hora, ao mexer na chave.
* Com a chave **ligada**, empresas acima do limite que não tenham exceção própria têm os arquivos ocultos.
* Com a chave **desligada**, os arquivos continuam visíveis para essas empresas, mesmo acima do limite; o sistema continua mostrando o status **Limite excedido** e as orientações para regularizar.
* A própria tela mostra o aviso: *"Para abrir exceção a uma empresa, use o botão de espaço usado na lista de empresas: lá é possível deixar a regra ativada, desativada ou seguindo este padrão global."*

***

## 🏢 Exceção por empresa e janela Espaço Usado

Para ver o uso e definir uma exceção para uma empresa:

1. Acesse **Painel SaaS → Empresas → Empresas**.
2. Na linha da empresa, clique no botão de ações (três pontos).
3. Na janela **Central de ações**, localize **Ver espaço usado** e clique em **Ver**.

A janela **Espaço Usado** mostra o nome da empresa e:

* o status (**Dentro do limite**, **Atenção: perto do limite**, **Uso crítico** ou **Limite excedido**) e a **Última atualização**;
* a barra de percentual ou **Ilimitado**, quando o plano não tem limite;
* os valores de **Local** e **S3 / Nuvem**. O S3 pode aparecer como **Indisponível** (erro ao consultar) ou **Ainda não calculado**;
* **Total utilizado** (**Local + S3**);
* **Limite de armazenamento (GB)** (o limite do plano; `0` aparece como **Ilimitado**), **Espaço adicional** e **Total disponível**;
* a quantidade de arquivos por tipo (imagens, áudios, vídeos, documentos, outros e total);
* **Tempo do último cálculo**, quando disponível.

No rodapé ficam os botões **Atualizar agora** e **Fechar**. Se a empresa nunca tiver sido calculada, a janela mostra **Ainda não calculado**.

### 🔒 Bloquear arquivos quando faltar espaço

Na mesma janela **Espaço Usado**, a seção **Bloquear arquivos quando faltar espaço** explica: *"Acima do limite, os arquivos das conversas deixam de aparecer e dão lugar a um aviso. Nenhum arquivo é apagado."*

Escolha uma das três opções:

| Opção | O que faz |
| ----- | --------- |
| **Padrão global** | A empresa segue a chave **Ativar para todas as empresas** do painel SaaS. |
| **Ativado** | Bloqueia os arquivos desta empresa mesmo que o padrão global esteja desligado. |
| **Desativado** | Não bloqueia os arquivos desta empresa mesmo que o padrão global esteja ligado. |

A tela explica: *"O valor escolhido aqui vale só para esta empresa e vence o padrão global. Com \"Padrão global\", a empresa segue a configuração geral do painel."*

A escolha é salva na hora. Em caso de sucesso, aparece **Configuração da empresa salva.** Em caso de erro, aparece **Não foi possível salvar a configuração da empresa.** e o seletor volta para a opção anterior. A mudança vale na hora para os usuários da empresa.

***

## 💸 Comprar espaço adicional pelo atendimento

No card **Arquivos bloqueados por falta de espaço**, o administrador ou supervisor clica em **Comprar espaço adicional**. Abre a janela **Você atingiu o limite do seu plano**:

* O sistema busca os adicionais de armazenamento (**Armazenamento (GB)**) disponíveis para o plano da empresa.
* Se houver **um** adicional disponível, ele já aparece selecionado para confirmação. Se houver **mais de um**, o usuário escolhe um deles.
* Na confirmação, aparecem o adicional, o valor mensal e o botão **Continuar para pagamento**.
* Se não houver adicional disponível para o plano, aparece **Não há adicionais disponíveis para o seu plano no momento.** O botão **Falar com o suporte** fica disponível no rodapé.

O pagamento segue o fluxo configurado no adicional, inclusive a opção **Exigir pagamento antes de liberar**. Quando o adicional passa a valer, o novo limite entra em vigor na hora. Se a empresa voltar a ficar abaixo de 100%, os arquivos voltam a aparecer para os usuários da empresa.

***

## 🗑️ Apagar mídias antigas pelo atendimento

No card **Arquivos bloqueados por falta de espaço**, o administrador ou supervisor clica em **Apagar mídias antigas**. Abre a janela **Apagar Mídias em Massa**, com os avisos:

* **Arquivos com menos de 30 dias não podem ser removidos por segurança.**
* **Após remover os arquivos não será possível recuperá-los.**

A janela mostra **Espaço utilizado atualmente** e a quantidade de **Arquivos**. Depois, os campos **Data e hora Inicial criação ticket** e **Data e hora Final criação ticket**. Por padrão, o período começa **90 dias atrás** e termina **60 dias atrás**.

* A data final não pode ser mais recente que **30 dias atrás**; o calendário impede escolher datas posteriores.
* Se a data final for inválida, aparece **"Escolha uma data final até {data} — arquivos dos últimos 30 dias não podem ser removidos por segurança."**
* A seção **Estimativa para o período selecionado** mostra **Arquivos estimados** e **Espaço estimado a liberar**. A estimativa é atualizada quando as datas mudam.

Ao clicar em **Apagar Mídias**, o sistema pede confirmação antes de iniciar. A exclusão acontece **em segundo plano** e pode ser acompanhada na própria janela:

* aparece **Exclusão em andamento em segundo plano...**, a barra de progresso e o texto **{feitos} de {total} arquivos processados**;
* o aviso **Você pode fechar esta janela — o processo continua e o espaço será atualizado ao final.** permite fechar a janela sem interromper a exclusão;
* se a janela for aberta de novo enquanto a exclusão estiver rodando, o sistema retoma o acompanhamento do processo em andamento;
* durante a exclusão, todos os usuários da empresa voltam a ver os arquivos das conversas; ao terminar, o bloqueio volta se a empresa continuar acima do limite.

Ao final, aparece **Resultado da operação** com **Encontradas** e **Apagadas**, e o sistema avisa **"{X} mídias apagadas com sucesso"**. O uso é atualizado na hora.

Na área de resultado também aparece o botão **Recalcular armazenamento**, que força uma nova contagem exata. Ele respeita o limite de **6 horas** desde a última atualização: enquanto o botão estiver bloqueado, a tela mostra **Aguarde** com o tempo restante.

Se a data escolhida violar a regra de 30 dias, o sistema mostra a mesma mensagem de data inválida. Em falhas, aparece a mensagem de erro retornada pelo sistema ou **Erro ao apagar mídias**.

***

## ⚠️ O que acontece quando o cliente ultrapassa o limite?

Quando uma empresa atinge **100% ou mais** do espaço disponível (status **Limite excedido**):

1. Se o bloqueio estiver **ativado** para a empresa (pelo padrão global ou por exceção), os arquivos das conversas deixam de aparecer na tela de atendimento e dão lugar ao selo **Arquivo indisponível: sem espaço**. No fim de conversas com arquivos aparece o card **Arquivos bloqueados por falta de espaço**.
2. Se o bloqueio estiver **desativado**, os arquivos continuam aparecendo normalmente; o sistema continua informando que o espaço utilizado está acima do limite e mostra as orientações para regularizar.
3. Em nenhum dos casos os arquivos são apagados automaticamente.

O atendimento continua funcionando: o bloqueio é somente da exibição dos arquivos das conversas.

O administrador ou supervisor da empresa pode regularizar a situação com:

* **Comprar espaço adicional** (pelo card do atendimento, Dashboard ou Financeiro); ou
* **Apagar mídias antigas** (pelo card do atendimento).

O atendente que não tem permissão de administrador ou supervisor vê apenas o aviso para pedir ao administrador.

#### Exemplo

Plano:

**5 GB**

Espaço utilizado:

**6,2 GB**

Nesse caso, o uso passou de 100% e o status é **Limite excedido**.

Com o bloqueio ativo, os arquivos das conversas ficam ocultos. Se a empresa comprar **2 GB adicionais**, o limite total passa a **7 GB** e o uso fica abaixo de 100%; os arquivos voltam a aparecer. Se apagar mídias antigas suficientes para ficar abaixo do limite, os arquivos também voltam a aparecer ao final da exclusão.

***

## 💳 O que acontece na renovação da mensalidade?

Existe uma regra importante para empresas que estão acima do limite de armazenamento.

Quando o cliente tentar renovar/pagar a mensalidade, o sistema verifica novamente o espaço utilizado.

Se a empresa estiver acima do limite permitido, ela deverá **regularizar o armazenamento antes de renovar o plano**.

O cliente poderá:

#### Opção 1 — Comprar armazenamento adicional

Contratar um adicional de armazenamento disponível para o plano.

#### Opção 2 — Apagar arquivos

Excluir arquivos antigos ou desnecessários para ficar dentro do limite contratado.

Somente depois de regularizar o armazenamento a renovação poderá prosseguir.

<figure><img src="../.gitbook/assets/espacocomprar.png" alt=""><figcaption></figcaption></figure>

***

## 📅 Cálculo proporcional

Quando um adicional é contratado no meio do ciclo de cobrança, o sistema pode calcular o valor proporcional referente ao período restante.

#### Exemplo

O cliente possui um adicional de:

**1 GB — R$ 10,00/mês**

Se o adicional for contratado próximo ao vencimento, o sistema calcula somente o período correspondente até o próximo ciclo.

Isso evita cobrar o mês completo quando o cliente utilizou o adicional apenas durante parte do período.

> 💡 O sistema também considera o **valor mínimo de cobrança proporcional** configurado no cadastro do adicional.

***

## 🔄 Como funciona o processo completo?

O funcionamento pode ser resumido desta forma:

**1. Criar ou editar o plano**

Defina o limite de armazenamento em GB.

⬇️

**2. Criar o adicional**

Acesse **Painel SaaS → Comercial → Adicionais**.

⬇️

**3. Selecionar "Armazenamento (GB)"**

Informe a quantidade e o valor mensal.

⬇️

**4. Definir os planos disponíveis**

Escolha quais planos poderão contratar o adicional.

⬇️

**5. Cliente utiliza o sistema**

O armazenamento é utilizado normalmente.

⬇️

**6. Sistema calcula o armazenamento**

A verificação ocorre automaticamente durante a madrugada e também pode ser feita manualmente com **Atualizar agora** ou **Recalcular armazenamento**.

⬇️

**7. Cliente atinge o limite**

Ao atingir 100%, o status vira **Limite excedido**. Se o bloqueio estiver ativo para a empresa, os arquivos das conversas são ocultados e o card aparece no fim da conversa; nenhum arquivo é apagado.

⬇️

**8. Cliente regulariza**

O administrador ou supervisor pode contratar espaço adicional ou apagar mídias antigas. A regularização libera os arquivos (na hora ao comprar; ao final da exclusão).

⬇️

**9. Renovação**

Na renovação, o sistema verifica se o armazenamento está regularizado.

***

## 📌 Exemplo completo

Imagine que uma empresa esteja no seguinte plano:

**Plano Premium**

* Armazenamento incluído: **10 GB**

A empresa já utilizou:

**10,8 GB**

Ela está utilizando **0,8 GB acima do limite**.

O administrador criou o seguinte adicional:

**Armazenamento (GB)**

* Quantidade: **1 GB**
* Valor mensal: **R$ 1,00**
* Plano disponível: **Premium**
* Status: **Ativo**

O cliente poderá contratar o adicional.

Depois da contratação:

**10 GB do plano + 1 GB adicional = 11 GB**

Como a empresa utiliza **10,8 GB**, ela passa a ficar dentro do limite.

***

## 💡 Recomendações para o administrador do SaaS

Para facilitar a utilização pelos clientes:

* Crie adicionais de armazenamento com quantidades fáceis de entender, como **1 GB, 5 GB e 10 GB**.
* Utilize nomes claros.
* Explique na descrição o que está sendo vendido.
* Selecione corretamente os planos disponíveis.
* Verifique o valor mínimo aceito pelo gateway de pagamento.
* Utilize **"Exigir pagamento antes de liberar"** quando desejar garantir a confirmação do pagamento antes da liberação.
* Mantenha os adicionais que não estão mais sendo vendidos como **inativos**, em vez de removê-los, quando isso for necessário para preservar o histórico.

***

### ❓ Perguntas frequentes

#### O que acontece quando o cliente ultrapassa o limite?

Ao atingir 100% ou mais, o status vira **Limite excedido**. Se o bloqueio estiver ativo para a empresa, os arquivos das conversas são substituídos pelo selo **Arquivo indisponível: sem espaço** e o card **Arquivos bloqueados por falta de espaço** aparece no fim da conversa. O administrador ou supervisor pode comprar espaço adicional ou apagar mídias antigas. Se o bloqueio estiver desligado, os arquivos continuam visíveis e o sistema apenas informa que o armazenamento precisa ser regularizado.

#### O bloqueio apaga arquivos?

Não. O bloqueio é apenas de exibição na tela de atendimento. Nenhum arquivo é apagado automaticamente; a exclusão só acontece quando o administrador ou supervisor usa **Apagar mídias antigas**.

#### Quem pode comprar espaço adicional ou apagar mídias antigas?

Os perfis **admin** e **supervisor** veem os botões **Comprar espaço adicional** e **Apagar mídias antigas** no card do atendimento. Os demais usuários veem o aviso para pedir ao administrador.

#### Como desligar o bloqueio?

No painel SaaS, acesse **Integrações → Storage / Backblaze / S3**, localize o card **Bloqueio de arquivos por falta de espaço** e desligue **Ativar para todas as empresas**. Para desligar somente em uma empresa, use **Central de ações → Ver espaço usado** e escolha **Desativado** em **Bloquear arquivos quando faltar espaço**.

#### O sistema apaga arquivos automaticamente?

Não. O cliente deve liberar espaço manualmente ou contratar armazenamento adicional.

#### Posso vender armazenamento sem alterar o plano?

Sim. O armazenamento adicional funciona como um **adicional separado** do plano.

#### Posso disponibilizar um adicional somente para alguns planos?

Sim. No cadastro do adicional é possível selecionar os **Planos disponíveis**.

#### O administrador pode adicionar armazenamento manualmente?

Sim. O dono do SaaS pode adicionar o serviço diretamente na empresa pelo:

**Painel SaaS → Empresas → Empresas**

#### O cálculo do armazenamento é realizado o tempo todo?

Não. O cálculo principal é realizado automaticamente durante a madrugada para reduzir o impacto no desempenho do sistema. Também existe atualização manual: **Atualizar agora** no painel SaaS (sem limite de frequência para o administrador) e **Recalcular armazenamento** do lado da empresa (uma vez a cada 6 horas). Exclusões de mídia ajustam o uso na hora.

#### O cliente consegue renovar se estiver acima do limite?

Não. Na renovação, se o armazenamento estiver irregular, o cliente deverá primeiro contratar espaço adicional ou apagar arquivos para regularizar a situação.

#### O adicional contratado é cobrado integralmente se for contratado no meio do mês?

O sistema realiza o cálculo proporcional conforme o período de utilização, considerando também o **valor mínimo de cobrança proporcional** configurado no adicional.
