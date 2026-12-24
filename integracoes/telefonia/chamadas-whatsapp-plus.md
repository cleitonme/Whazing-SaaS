---
icon: phone-dial
description: >-
  Como fazer e receber chamadas de voz e vídeo pelo WhatsApp usando a API Plus,
  direto na tela de atendimento e sem instalar o WaCalls.
---

# Chamadas de Voz e Vídeo pelo WhatsApp Plus (API Plus)

> **Em palavras simples:** esta opção faz **chamadas de voz e de vídeo** com o cliente diretamente pela tela de atendimento, usando a conexão do próprio canal **WhatsApp Plus (API Plus)**. Você não precisa instalar nem manter o WaCalls na sua VPS.
>
> **Serve para:** empresas que usam canal **WhatsApp Plus** e querem ligar, receber chamadas e fazer chamadas de vídeo pelo próprio canal.
>
> **Precisa de:** um canal **WhatsApp Plus** conectado, o módulo liberado pelo dono do SaaS, a opção de chamadas ligada no canal e a permissão do usuário. Para gravar vídeo e transmitir a tela, o navegador também precisa oferecer suporte (veja abaixo).
>
> **Não faz:** **transferência de chamadas**. Esta é uma limitação conhecida do recurso.

> 🧭 **Comparativo das opções:** [Telefonia](./). · **Quer instalar um servidor próprio de chamadas?** Veja [WaCalls](wacalls.md).

***

## 📌 O que o recurso faz

* 📤 **Fazer chamadas de voz** para o contato, direto do atendimento ou pelo discador.
* 📥 **Receber chamadas** de voz do WhatsApp no computador.
* 🎥 **Fazer e receber chamadas de vídeo**, quando o provedor do canal oferecer suporte a vídeo.
* 🔇 **Silenciar o microfone** e usar o teclado numérico na tela.
* 🎛️ **Escolher o microfone e a saída de áudio** no computador.
* 🎧 **Gravar as ligações de áudio e de vídeo** (cada modalidade tem uma opção própria no canal, quando ativada).
* 🖥️ **Transmitir a tela** durante uma chamada de vídeo, no lugar da imagem da câmera.
* 📊 **Registrar as ligações no mesmo relatório** usado pelo WaCalls.

As chamadas usam a **mesma conexão do canal** (o mesmo QR Code do WhatsApp Plus). Não existe uma sessão separada de chamadas como acontece no WaCalls.

> 💡 **Chamadas pela API Plus são independentes do WaCalls.** Um mesmo canal pode usar um, o outro ou os dois. As permissões são separadas.

***

## ⚙️ Antes de começar: o que precisa estar ligado

As chamadas pela API Plus passam por **três liberações**. Se uma delas estiver desligada, o discador não aparece ou não abre.

### 1. Módulo liberado pelo dono do SaaS

No **Painel SaaS**, acesse **Integrações → WhatsApp Plus** e localize o card **Configuração Admin Uazapi**. Ligue a chave:

> **"Chamadas pelo canal Whatsapp Plus"**

O texto da tela explica: _"Libera o discador de voz e vídeo nos canais Whatsapp Plus das empresas. Com esta opção desligada, nenhuma empresa vê o discador, mesmo que o canal dela esteja com chamadas ativadas."_

Essa chave libera o discador de **voz e vídeo** de uma vez. No WhatsApp Plus não existe uma chave separada só para vídeo: o botão de vídeo depende do suporte informado pelo provedor do canal.

### 2. Chamadas ligadas no canal (empresa)

1. No sistema da empresa, acesse **Cadastros → Canais**.
2. Edite o canal **WhatsApp Plus** desejado.
3. Abra **Configurações Avançadas** e localize o card **Chamadas de Voz**.
4. Confira a chave **"Permitir chamadas de voz e vídeo neste canal"**.

Essa chave **nasce ligada**. Ao desligar, o discador e as configurações de chamada somem do atendimento deste canal, e o servidor também passa a recusar qualquer tentativa de ligação por ele.

Com essa chave ligada, aparecem também as opções de gravação do canal:

* **Gravar chamadas de áudio** — nasce ativada. Quando ligada, as chamadas de voz deste canal são gravadas e o arquivo fica no relatório de ligações e na conversa do contato.
* **Gravar chamadas de vídeo** — nasce ativada. Quando ligada, as chamadas com câmera deste canal são gravadas com imagem e som. O áudio também é guardado em separado, porque é ele que a transcrição lê.
* Um aviso laranja na tela informa: _"O sistema não avisa o contato de que a ligação está sendo gravada. Informe o contato e guarde a autorização conforme a lei do seu país."_

> ⚠️ O card só aparece quando o módulo está ligado no Painel SaaS, e as opções de gravação só aparecem com **Permitir chamadas de voz e vídeo neste canal** ligado — sem chamadas não há o que gravar.

### 3. Permissão do usuário

Cada usuário precisa estar liberado nos canais em que pode fazer e receber chamadas. A liberação fica em **Usuários**:

1. Acesse a lista de usuários e clique no usuário desejado.
2. Escolha a ação **Chamadas de Voz (Whatsapp Plus)**.
3. Marque os canais em que esse usuário pode fazer e receber chamadas de voz e vídeo.
4. Clique em **Salvar**.

Detalhes importantes:

* **Administradores e supervisores** já vêm marcados por padrão (aparece o selo **"automático"**). Desmarcar **bloqueia** o canal para eles.
* Uma mesma marcação vale para **fazer e receber** chamadas naquele canal.
* Canais inativos aparecem desabilitados, com a indicação **"inativo"**.
* A liberação de chamadas Plus é **independente** das permissões do WaCalls.
* A mesma janela aparece no **Centro de Atendimento** do usuário, no item **Chamadas de Voz (Whatsapp Plus)**.

> 💡 Se o usuário tentar ligar sem permissão, o sistema abre o aviso **"Chamadas bloqueadas neste canal"**. Administradores e supervisores veem o caminho para liberar e o botão **"Abrir as permissões agora"**; os demais veem o aviso para pedir a liberação a um administrador ou supervisor.

***

## 📞 Como fazer uma chamada

### Pelo atendimento

1. Abra um **atendimento aberto** de um contato individual (não vale para grupos) de um canal **WhatsApp Plus**.
2. Clique no ícone de telefone no cabeçalho do atendimento.
3. Escolha **"Chamada de voz"** no menu.
4. O discador abre com o número do contato já preenchido.
5. Clique em **Chamar**.

> ⚠️ O botão de chamar só fica ativo quando o número tem **10 dígitos ou mais** e o discador está conectado.

### Pelo discador

* Digite o número com **DDD** no campo do discador e clique em **Chamar**.
* Se o provedor oferecer suporte a vídeo, aparece também o botão **Chamar com vídeo**.
* Se o usuário tiver permissão em mais de um canal, aparece um seletor **Canal** no discador. Ele fica bloqueado enquanto há uma chamada em andamento.

***

## 📥 Como receber uma chamada

Quando chega uma ligação:

* O discador abre na tela com os botões **Rejeitar** e **Aceitar**.
* Se a chamada for de **vídeo**, aparece também **Atender com vídeo** (quando o suporte a vídeo está disponível).
* A chamada é direcionada pelo sistema para **um atendente elegível**. As outras páginas conectadas ficam em silêncio até o aviso de quem deve atender.
* Se outro atendente atender antes, a tela para de tocar e fecha, com o aviso **"A chamada foi atendida por outro usuário."**

> 💡 A rota de quem deve tocar é decidida pelo servidor do sistema. As regras exatas de escolha do atendente (fila, responsável, etc.) não aparecem na tela e não foram confirmadas nesta documentação.

***

## 🎥 Chamadas de vídeo: o que confirmar na tela

* O botão de vídeo só aparece quando o próprio sistema informa que o **vídeo é suportado**.
* Para iniciar com vídeo, use **Chamar com vídeo**.
* Ao receber uma ligação de vídeo, use **Atender com vídeo** (ou **Aceitar** / **Atender só com áudio**, que atende sem ligar a sua câmera).
* **Na chamada só de voz não dá para ligar a câmera por conta própria.** O botão fica desabilitado com o aviso: _"Esta chamada é só de voz. O vídeo precisa começar junto com a chamada, ou ser pedido pelo contato."_
* Se o **contato** pedir para passar a chamada para vídeo, aparece a janela **"Passar para vídeo?"**. Ao aceitar, a sua câmera é ligada.
* Durante a chamada, use o botão de câmera para **ligar/desligar o vídeo** quando a chamada permite vídeo.

### 🖥️ Transmitir a tela

A transmissão de tela fica disponível **durante uma chamada de vídeo, com a câmera ligada** e quando o navegador permite compartilhar tela.

1. Na barra de controles do discador, clique em **Compartilhar a tela** (ícone de tela).
2. O navegador abre a escolha de tela ou janela. Escolha o que deseja mostrar.
3. A sua tela aparece no lugar da imagem da câmera, com a etiqueta **Sua tela**; o contato vê a tela.
4. Para encerrar, clique em **Parar de compartilhar e voltar à câmera**. A imagem volta para a câmera. Você também pode parar pelo controle do próprio navegador.

Detalhes e limites:

* O botão fica desabilitado com a dica **"Ligue a câmera para compartilhar a tela."** se a câmera estiver desligada; se o navegador não permitir compartilhar tela, a dica é **"Este navegador não permite compartilhar a tela."**
* Enquanto a tela está sendo compartilhada, a troca de câmera fica bloqueada com a dica **"Pare de compartilhar a tela para trocar de câmera."**
* Desligar a câmera ou encerrar a chamada também para a transmissão da tela.
* Funciona no **computador** em navegador com suporte a captura de tela (recurso `getDisplayMedia`, disponível em conexão segura/HTTPS). Navegadores de celular não oferecem esse recurso.
* Erros aparecem como **"Não foi possível compartilhar a tela: ..."**. Cancelar a janela de escolha do navegador não é tratado como erro.

> ⚠️ **Observação técnica:** no Plus, a transmissão de tela usa o mesmo elemento de vídeo da câmera, trocando a imagem enviada pela tela. O código indica que isso foi verificado em chamada real, mas não é uma função documentada do provedor; uma atualização futura do SDK do provedor pode exigir ajuste.

***

## 🎛️ Durante a chamada

Na tela do discador você encontra:

* **Cronômetro** da chamada.
* **Mutar / Desmutar** o microfone.
* **Teclado** numérico.
* **Microfone e áudio** (computador): escolher o microfone e a saída de áudio. Na primeira vez, o navegador pede permissão para usar o microfone.
* **Câmera** (quando a chamada tem vídeo).
* **Compartilhar a tela** (quando a chamada é de vídeo, a câmera está ligada e o navegador permite).
* **Desligar** a chamada.

Detalhes do teclado:

> ⚠️ **Durante uma chamada, as teclas do discador não são enviadas para o outro lado.** Elas servem apenas para o discador local, com um som de confirmação. Use o teclado apenas antes de chamar, para digitar o número.

Ao desligar, o discador mostra **"Chamada finalizada"** com o contato e a duração por alguns segundos e depois fecha sozinho (ou você pode clicar em **Fechar**).

***

## 🎧 Gravação e relatório das ligações

### Gravação

No WhatsApp Plus, a gravação é definida **por canal**, nas opções **Gravar chamadas de áudio** e **Gravar chamadas de vídeo** do card **Chamadas de Voz** (veja acima). As duas nascem ligadas quando as chamadas do canal estão permitidas. Elas não dependem da opção global **Gravar novas chamadas** do WaCalls.

* **Chamadas de áudio:** quando **Gravar chamadas de áudio** está ligado, toda chamada de voz atendida é gravada e o arquivo fica no relatório de ligações e na conversa do contato.
* **Chamadas de vídeo:** quando **Gravar chamadas de vídeo** está ligado, as chamadas com câmera são gravadas com imagem e som — inclusive quando uma chamada de voz é passada para vídeo a pedido do contato. Com **Gravar chamadas de áudio** também ligado, o áudio é guardado em um arquivo separado, que é o arquivo lido pela transcrição. Sem a opção de áudio, pode existir apenas o arquivo de vídeo (com som), sem transcrição.
* **Quem grava é a aba do navegador.** O provedor não guarda a mídia da chamada. Fechar a aba durante a ligação **perde a gravação**.
* O arquivo sobe para o sistema ao final da ligação e fica disponível no relatório de ligações, como no WaCalls.
* O sistema **não avisa o contato** que está gravando, nem por voz nem por som: _"O sistema não avisa o contato de que a ligação está sendo gravada. Informe o contato e guarde a autorização conforme a lei do seu país."_
* **Gravações grandes:** quando o arquivo passa de 95 MB, o envio ao servidor não é feito e o navegador baixa a gravação no computador, com o aviso **"A gravação ficou grande demais para o servidor e foi baixada neste computador."** Se ocorrer falha, aparece **"Não foi possível guardar a gravação."**
* **Retenção:** quando o administrador do sistema configura um período de retenção para as gravações de chamadas, os arquivos de áudio e de vídeo são apagados ao fim desse prazo.

### Relatório

As ligações feitas e recebidas pela API Plus entram no **mesmo relatório de ligações do WaCalls** (menu **Relatórios → Ligações**), com contato, canal, usuário, duração, gravação e vínculo com o atendimento.

Na coluna **Gravação**:

* Aparece a modalidade da chamada (**Áudio** ou **Vídeo**) e o estado da gravação: **Gravação concluída**, **Gravação não concluída**, **Falha ao salvar**, **Gravação desativada** ou **Sem gravação**.
* Quando existe arquivo de áudio, aparece o **player de áudio**; quando existe arquivo de vídeo, aparece o **player de vídeo** logo abaixo. Os dois podem existir na mesma ligação.
* O botão **Transcrever áudio / Ver transcrição** só aparece quando há gravação de áudio salva em separado. Uma ligação gravada apenas em vídeo não tem botão de transcrição.
* O botão de **excluir gravação** apaga as duas gravações da mesma ligação (áudio e vídeo, quando existirem), com confirmação: **"Excluir a gravação desta chamada? Esta ação não pode ser desfeita."**

> 💡 A descrição de cada opção na tela e o funcionamento acima foram conferidos no código do discador e do relatório. A gravação em vídeo usa o módulo de gravação do SDK do provedor; se o navegador não oferecer esse recurso, o vídeo não é gravado.

***

## ⚠️ Limitações e avisos importantes

* **Não há transferência de chamadas.** Este é o limite principal do recurso.
* A tela do discador não tem botões de **espera**, **consulta** ou **conferência**.
* Na chamada de voz, o vídeo não pode ser ligado pelo atendente; só pelo início com vídeo ou por pedido do contato.
* As teclas do teclado **não enviam DTMF** durante a chamada.
* A gravação acontece no navegador; **fechar a aba durante a chamada perde a gravação** (áudio e vídeo).
* A gravação de vídeo depende do suporte do navegador e do SDK do provedor. Sem esse suporte, a chamada acontece normalmente, mas o vídeo não é gravado.
* **Gravações maiores que 95 MB** não sobem para o servidor: o navegador baixa o arquivo no computador. Falhas de envio mostram **"Não foi possível guardar a gravação."**
* A transcrição só fica disponível com gravação de **áudio** separada (opção **Gravar chamadas de áudio** ligada) e um serviço de transcrição configurado. Vídeo sozinho não é transcrito.
* O sistema **não avisa o contato** de que a ligação está sendo gravada; informe o contato e guarde a autorização conforme a lei do seu país.
* A transmissão de tela exige chamada de vídeo com a câmera ligada e navegador de computador com suporte a captura de tela (HTTPS); não funciona em navegador de celular. Enquanto compartilha a tela, não é possível trocar de câmera.
* O canal precisa estar **conectado**. Se o WhatsApp cair, aparece o aviso **"O Whatsapp está desconectado"**.
* Se as chamadas já estiverem abertas em outra aba do mesmo navegador, aparece **"As chamadas estão abertas em outra aba deste navegador."**
* Se o limite de aparelhos do canal for atingido, a conexão cai com o aviso correspondente; feche outra sessão e tente de novo.
* Microfone bloqueado no navegador impede a chamada; libere o microfone para o site nas permissões do navegador.
* A câmera só funciona se o navegador e o computador tiverem uma câmera disponível e permitida.

***

## ✅ Vantagens confirmadas da API Plus para chamadas

Somente o que a tela e a documentação atual confirmam:

| Vantagem | Por quê |
| --- | --- |
| **Não precisa do WaCalls** | As chamadas saem pela própria API Plus, sem instalar, atualizar ou manter o WaCalls na VPS. |
| **Tem chamadas de vídeo** | O discador da API Plus oferece chamada de vídeo quando o provedor suporta. O WaCalls também tem vídeo quando ativado no Painel SaaS e no servidor atualizado. |
| **Grava vídeo e transmite a tela** | Quando o canal permite, grava chamadas de vídeo com imagem e som e permite compartilhar a tela na chamada. |
| **Usa a conexão do próprio canal** | As chamadas aproveitam o QR Code já conectado do WhatsApp Plus; não há uma sessão de chamadas separada. |
| **Configuração central no canal** | Basta ligar a chave de chamadas no canal e liberar os usuários; não há servidor extra para configurar na empresa. |
| **Mesmo relatório do WaCalls** | As ligações entram em Relatórios → Ligações, com gravação de áudio e vídeo e vínculo com o atendimento. |
| **Controles no navegador** | Mudo, teclado, escolha de microfone/saída de áudio, câmera e compartilhamento de tela, sem instalar programa. |

> ❌ **Não prometemos** preço, limites de chamadas simultâneas, estabilidade ou compatibilidade com servidores próprios diferentes dos servidores Whazing. Esses pontos não estão confirmados no frontend nem na documentação atual.

***

## ❓ Dúvidas rápidas

**O botão de chamada não aparece no atendimento. Por quê?**
Confira se o módulo está ligado no Painel SaaS, se o canal é WhatsApp Plus, se a opção "Permitir chamadas de voz e vídeo neste canal" está ligada, se o atendimento está aberto (não fechado/pendente), se o contato é individual e se o canal está com a opção liberada.

**Aparece "Chamadas bloqueadas neste canal". E agora?**
Falta permissão do usuário naquele canal. Um administrador ou supervisor deve abrir **Usuários → Chamadas de Voz (Whatsapp Plus)** e marcar o canal.

**O discador abre, mas não fica "Conectado".**
Confira se o canal WhatsApp Plus está conectado e se o servidor do canal está respondendo. Mensagens como "Reconectando o discador..." indicam tentativa de reconexão.

**Atendo a chamada e não há áudio?**
Verifique o microfone e a saída de áudio no botão **Microfone e áudio**, e se o navegador tem permissão para usar o microfone.

**Posso transferir a chamada para outro atendente?**
Não. As chamadas pela API Plus **não suportam transferência**. Para transferência, use [WaCalls](wacalls.md), [Wavoip](configurar_wavoip.md) ou o [Discador SIP](discador-sip.md), conforme o seu caso.

**Preciso do WaCalls para usar este recurso?**
Não. As chamadas pela API Plus funcionam sem o WaCalls. Os dois são independentes e podem coexistir no mesmo canal, com permissões separadas.

**Como faço para gravar chamadas de vídeo?**
Confira se o módulo está liberado no Painel SaaS, se a opção **Permitir chamadas de voz e vídeo neste canal** está ligada e se **Gravar chamadas de vídeo** está ligado no card **Chamadas de Voz** do canal. A gravação acontece no navegador e vai para o relatório ao final. Se o navegador não tiver suporte ou a aba for fechada durante a chamada, o vídeo não é gravado.

**Como transmito a tela durante a chamada?**
Durante uma chamada de vídeo, com a câmera ligada, clique em **Compartilhar a tela** e escolha a tela ou janela. Para voltar à câmera, clique em **Parar de compartilhar e voltar à câmera**. Requer navegador de computador com suporte e conexão HTTPS.

**Por que não aparece o botão de transcrever?**
A transcrição lê o arquivo de **áudio** separado. Confira se **Gravar chamadas de áudio** está ligado e se a ligação tem gravação de áudio salva; uma ligação só com vídeo não mostra o botão. Também é preciso haver um serviço de transcrição configurado.

**Posso desligar só a gravação de vídeo e continuar gravando áudio?**
Sim. As opções **Gravar chamadas de áudio** e **Gravar chamadas de vídeo** são independentes.

***

## 📚 Veja também

* [Telefonia — comparativo das opções](./)
* [WaCalls — instalação e configuração](wacalls.md)
* [Chamadas de Voz (WaCalls) — uso no dia a dia](../../funcionalidades/wacalls-uso.md)
* [WhatsApp API PLUS](../../canais-disponiveis/whatsapp-api-nao-oficial/whatsapp_api_plus/README.md)
* [Gerenciador API Plus](../../canais-disponiveis/whatsapp-api-nao-oficial/whatsapp_api_plus/gerenciador-api-plus.md)
* [Tela de Canais e Configurações Avançadas](../../canais-disponiveis/tela-de-canais-e-configuracoes.md)
* [Relatório de Ligações](../../funcionalidades/relatorios/ligacoes.md)
