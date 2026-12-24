# WaCalls

> **Em palavras simples:** o WaCalls é um programa que roda **na sua VPS** e faz as ligações do WhatsApp **não oficial** (conectado por QR Code) dentro do Whazing.
>
> **Serve para:** ligar e receber no WhatsApp não oficial, com chamadas de voz e, quando ativado, de vídeo, além de gravação e transcrição.
>
> **Precisa de:** Docker, domínio e portas liberadas na VPS — e **manutenção sua** (instalar e atualizar). Para chamadas de vídeo, o servidor precisa estar atualizado, a opção de vídeo precisa estar ligada no Painel SaaS e o navegador precisa ser compatível (veja abaixo).
>
> **Custa:** nada de mensalidade; o custo é a sua VPS.
>
> **Atenção:** é um recurso **novo e experimental**; com muitas ligações, o ideal é uma **VPS só para o WaCalls**, para não atrapalhar o desempenho do Whazing.
>
> **Quando não usar:** se você não quer mexer em servidor, use [Wavoip](configurar_wavoip.md); se já tem central telefônica, use o [Discador SIP](discador-sip.md).

> 🧭 **Comparativo das opções:** [Telefonia](./).
>
> 💡 **Usa WhatsApp Plus e quer chamadas de voz e vídeo sem instalar o WaCalls?** Veja [Chamadas de Voz e Vídeo pelo WhatsApp Plus (API Plus)](chamadas-whatsapp-plus.md). Esse recurso é independente do WaCalls e **não oferece transferência de chamadas**.

### O que é o WaCalls?

O WaCalls é um serviço responsável pelas chamadas de voz e de vídeo do WhatsApp integrado ao Whazing. As chamadas de vídeo dependem de o servidor estar atualizado, de a opção de vídeo estar ligada no Painel SaaS e de o navegador oferecer suporte.

Com ele você poderá:

* Receber chamadas de voz e, quando disponível, de vídeo do WhatsApp.
* Realizar chamadas diretamente pela tela de atendimento.
* Direcionar o atendimento automaticamente para quem atendeu a ligação.
* Gravar e transcrever ligações (em chamadas de vídeo, o vídeo também pode ser gravado).
* Compartilhar a tela durante uma chamada de vídeo, quando o navegador permitir.
* Utilizar múltiplas conexões (SID) para aumentar a disponibilidade das chamadas.

> 💡 **Esta página trata da instalação do servidor** (parte técnica, na VPS). Para o **uso no dia a dia** — conectar o canal, organização automática do atendimento, gravação, transcrição e o relatório de ligações — veja a página [Chamadas de Voz (WaCalls)](../../funcionalidades/wacalls-uso.md).

***

## ⚠️ Avisos Importantes

> **Este é um recurso novo e experimental.**

Antes de utilizar em produção, leia atentamente as informações abaixo.

* O consumo de CPU, memória e rede pode variar conforme a quantidade de chamadas simultâneas.
* Ainda não é possível garantir estabilidade em todos os ambientes.
* A Meta pode alterar o funcionamento das chamadas do WhatsApp a qualquer momento.
* Dependendo da quantidade de chamadas simultâneas, pode ser recomendado utilizar uma VPS dedicada exclusivamente ao WaCalls.

### Utilizamos uma versão modificada

Neste tutorial utilizaremos uma **versão modificada do WaCalls**.

A versão original disponível no GitHub **não possui autenticação na API**, o que torna sua instalação insegura quando publicada em uma VPS com acesso à internet.

Nossa versão adiciona autenticação por API Key, protegendo o acesso ao serviço.

***

## Pré-requisitos

Antes de iniciar, sua VPS deve possuir:

* Docker instalado.
* Proxy reverso (Caddy ou Nginx).
* Domínio público apontando para a VPS.
* Portas TCP e UDP liberadas.

> **Se você já possui o Whazing instalado, normalmente já possui Docker, Caddy e HTTPS configurados.**

***

## Não quer fazer a instalação?

Caso não tenha experiência com Linux, Docker ou configuração de servidores, nossa equipe pode realizar toda a instalação para você.

O serviço inclui:

* Instalação completa do WaCalls.
* Configuração do Docker.
* Configuração do Caddy.
* Configuração do HTTPS.
* Liberação das portas necessárias.
* Testes de funcionamento.
* Integração com o Whazing.

**Contratar serviço de instalação:**

[https://gestor.whazing.com.br/products/client/detail/14](https://gestor.whazing.com.br/products/client/detail/14)

***

## Configurando o domínio

Crie um subdomínio apontando para sua VPS.

Exemplo:

```
call.seudominio.com.br
```

Após criar o registro DNS, aguarde a propagação.

Você pode verificar utilizando:

[https://dnschecker.org](https://dnschecker.org)

> **Importante:** somente continue quando o domínio estiver propagado corretamente.

<figure><img src="../../.gitbook/assets/dnschecker.png" alt=""><figcaption></figcaption></figure>

***

## Instalando o WaCalls

Execute o comando abaixo:

```bash
docker run -d \
--name wacalls \
-p 8082:8080/tcp \
-p 5000:5000/tcp \
-p 5000:5000/udp \
-e WACALLS_PUBLIC_IP=auto \
-e WACALLS_UDP_PORT=5000 \
-e WACALLS_MAX_CALLS=1 \
-e WACALLS_API_KEY=troque-esta-chave \
-v wacalls-data:/data \
--restart unless-stopped \
whazing/wacalls:latest
```

Após criar o container, conecte-o também na rede **bridge**:

```bash
docker network connect bridge wacalls || true
```

***

## Configurando as variáveis

### WACALLS\_PUBLIC\_IP

```
auto
```

O WaCalls tentará detectar automaticamente o IP público da VPS.

Caso a detecção automática não funcione, informe manualmente o IP público.

Exemplo:

```
WACALLS_PUBLIC_IP=123.123.123.123
```

***

### WACALLS\_UDP\_PORT

Porta utilizada para transmissão do áudio.

Neste tutorial utilizaremos:

```
5000
```

Essa porta **deve estar aberta tanto em TCP quanto em UDP**.

Caso contrário, a chamada poderá conectar normalmente, porém ficará **sem áudio**.

Caso utilize UFW, execute:

```bash
sudo ufw allow 5000/tcp
sudo ufw allow 5000/udp
sudo ufw reload
```

***

### WACALLS\_MAX\_CALLS

Quantidade máxima de chamadas simultâneas permitidas por QR Code.

Recomendamos manter:

```
1
```

Esse é o comportamento mais próximo ao funcionamento original do WhatsApp.

Caso necessite mais chamadas simultâneas, recomendamos conectar o mesmo número mais de uma vez, gerando múltiplos QR Codes e múltiplos SIDs.

***

### WACALLS\_API\_KEY

Token utilizado para proteger sua instalação.

Escolha uma chave segura.

Exemplo:

```
9ecf26d4db9d7d8e86c44ef8e...
```

Nunca utilize uma senha simples.

***

## Configurando o Caddy

Edite o arquivo:

```bash
sudo nano /etc/caddy/Caddyfile
```

Adicione:

```caddy
call.seudominio.com.br {

    reverse_proxy 127.0.0.1:8082

    request_body {
        max_size 200MB
    }

}
```

Salve o arquivo.

Depois reinicie o Caddy:

```bash
sudo systemctl reload caddy
```

***

## Primeiro acesso

Acesse pelo navegador:

```
https://call.seudominio.com.br
```

Informe a API Key configurada anteriormente.

Depois:

* Crie uma conta.
* Faça a leitura do QR Code.
* Aguarde a conexão.

<figure><img src="../../.gitbook/assets/telacall.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/logadowalcall.png" alt=""><figcaption></figcaption></figure>

***

## Testando o áudio

Após conectar o WhatsApp, realize uma chamada de teste.

Se a ligação conectar mas ficar sem áudio, normalmente significa que existe bloqueio na porta utilizada pelo RTP.

Verifique:

* Porta 5000 TCP aberta.
* Porta 5000 UDP aberta.
* Firewall.
* NAT da VPS.
* Valor correto em WACALLS\_PUBLIC\_IP.

Na maioria dos casos o problema está relacionado à porta 5000 bloqueada.

***

## Configurando o WaCalls no Whazing

No Painel SaaS acesse:

**Painel SaaS → Integrações → WaCalls**

Preencha:

**URL do Servidor WaCalls**

```
https://call.seusite.com.br
```

**X-API-Key WaCalls**

Utilize exatamente a mesma API Key configurada na instalação.

Ative a chave **Integração ativa**. Quando ela fica em **Integração desativada**, nenhum cliente tenta conectar ao WaCalls, mesmo com URL e chave preenchidas.

Depois clique em:

**Gerenciar Contas**

Você poderá:

* Criar novas contas.
* Visualizar QR Codes.
* Copiar o SID de cada conexão.

Também é possível criar contas diretamente pelo painel do próprio WaCalls.

Na mesma tela ficam:

* **Retenção padrão de gravações de chamadas (dias)** — vazio ou `0` significa sem limite (as gravações nunca expiram automaticamente). Cada empresa pode ter esse valor sobrescrito individualmente.
* **Telemetria** — mostra em tempo real como o servidor WaCalls está funcionando (memória, processador, ligações).

<figure><img src="../../.gitbook/assets/walcall.png" alt=""><figcaption></figcaption></figure>

### Chamadas de vídeo no Painel SaaS

Na mesma tela existe a chave **Chamadas de vídeo ativadas / Chamadas de vídeo desativadas**.

* Ela **nasce ativada**.
* Quando está ligada, os discadores das empresas podem mostrar as opções de vídeo — desde que o servidor WaCalls também suporte e confirme o vídeo.
* Ao desativar, **nenhuma empresa vê opções de vídeo**; as ligações continuam funcionando em áudio. A mudança também é enviada ao servidor WaCalls.

A própria tela explica:

> "Permite que as empresas liguem a câmera durante as chamadas do WaCalls. Ao desativar, nenhuma empresa vê opções de vídeo. A mudança também é enviada ao servidor WaCalls."

Se o servidor WaCalls não confirmar a mudança, o sistema salva a configuração e mostra o aviso:

> "A configuração foi salva, mas o servidor WaCalls não confirmou a mudança. Confira a URL e a chave de API."

Para o vídeo aparecer nas empresas, é preciso que o servidor WaCalls esteja atualizado e tenha suporte a vídeo habilitado. Servidor de versão antiga não informa esse suporte, e o Whazing deixa de oferecer vídeo mesmo com a chave acima ligada.

***

***

## Gestão WaCalls

Após configurar o canal, acesse:

**Gestão WaCalls**

Assim como no WaVoIP, você poderá definir quais usuários terão permissão para utilizar aquele canal de chamadas.

<figure><img src="../../.gitbook/assets/gestaowacall.png" alt=""><figcaption></figcaption></figure>

***

## Como funcionam as chamadas

Quando uma ligação é recebida:

* Se existir um ticket aberto para aquele contato e o responsável estiver online, somente ele receberá a chamada.
* Caso contrário, a chamada tocará para todos os usuários autorizados naquele canal.

Durante um atendimento também será exibido um botão de chamada para ligar diretamente ao cliente.

> 💡 **Organização automática:** com a opção **"Organizar automaticamente o atendimento ao atender uma ligação"** ativada (padrão), ao atender, o atendimento do contato é direcionado automaticamente para o atendente que recebeu a chamada e, quando necessário, para uma fila da qual ele participa. Se o atendimento já tiver outro responsável, nada é alterado. A opção fica na tela [Chamadas de Voz (WaCalls)](../../funcionalidades/wacalls-uso.md#-atendimento-de-ligações-organização-automática).

> 💡 **Gravação e transcrição:** as ligações atendidas podem ser gravadas (com período de retenção definido pelo administrador) e transcritas em texto pelo Relatório das Ligações — detalhes em [Chamadas de Voz (WaCalls)](../../funcionalidades/wacalls-uso.md).

### Chamadas de vídeo

As opções de vídeo só aparecem quando **todas** estas condições valem:

* A chave **Chamadas de vídeo ativadas** está ligada no Painel SaaS;
* O servidor WaCalls está atualizado e confirma que suporta vídeo;
* O navegador tem os recursos de vídeo do WaCalls (WebCodecs e Insertable Streams — na prática, **Chrome ou Edge no computador**);
* A chamada usa o transporte WebRTC. Se o áudio cair no transporte alternativo por WebSocket, a ligação continua só em áudio e a tela mostra: _"O cliente ligou a câmera, mas esta ligação está só em áudio."_

**Fazer uma chamada com vídeo:** no discador, clique no botão **Ligar com vídeo**. A dica da tela diz: _"A chamada começa com a sua câmera ligada. O cliente vê a sua imagem e pode ligar a câmera dele também."_ O computador precisa ter câmera e permissão para usá-la.

**Receber uma chamada de vídeo:** o discador mostra **Chamada de vídeo** e oferece:

* **Atender sem ligar a minha câmera** — atende em áudio;
* **Atender com vídeo** — atende já ligando a sua câmera (só aparece quando o vídeo está disponível).

**Durante a chamada:**

* Use o botão de câmera (**Ligar a câmera** / **Desligar a câmera**) para ligar ou desligar a sua imagem.
* Numa chamada que começou só em áudio, não é possível ligar a câmera por conta própria. Quem pode pedir o vídeo é o contato; nesse caso aparece **"O cliente quer ativar o vídeo."** com os botões **Aceitar** e **Recusar**. Ao pedir para o contato, a tela mostra **"Aguardando o cliente aceitar o vídeo..."**.
* Se o contato estiver com a câmera desligada, aparece **"O contato está sem câmera"**.
* Se a câmera estiver bloqueada ou indisponível, a ligação continua em áudio e a tela avisa.

**Compartilhar a tela:** durante uma chamada de vídeo atendida, clique no botão **Compartilhar a tela**. O navegador pede para escolher uma tela ou janela; a tela escolhida entra no lugar da imagem da câmera e o contato vê a sua tela. Para voltar à câmera, clique em **Parar de compartilhar e voltar à câmera** (ou pare pelo próprio controle do navegador). Se a câmera ainda não estiver ligada, o compartilhamento liga o vídeo e envia o pedido ao contato.

> ⚠️ **Requisitos e limites do vídeo no WaCalls:** funciona em **Chrome ou Edge no computador**; Firefox e Safari continuam apenas com chamadas de áudio. O navegador precisa permitir câmera e compartilhamento de tela. Compartilhar a tela depende do recurso `getDisplayMedia` do navegador (normalmente disponível no computador com HTTPS e indisponível em navegadores de celular). O vídeo não funciona no transporte alternativo por WebSocket.

> 💡 **Gravação em chamadas de vídeo:** com a opção **Gravar novas chamadas** ligada, o sistema também grava o vídeo da ligação na aba do navegador, quando há imagem e o navegador permite gravar. A gravação é enviada ao final e fica no Relatório das Ligações junto com o áudio, quando houver. Fechar a aba durante a chamada perde a gravação em vídeo. Detalhes em [Chamadas de Voz (WaCalls)](../../funcionalidades/wacalls-uso.md).

***

## Atualizando o WaCalls

Para atualizar para uma nova versão:

Baixe a imagem mais recente:

```bash
docker pull whazing/wacalls:latest
```

> 💡 **Vídeo:** para usar chamadas de vídeo, o servidor precisa estar atualizado com uma versão que ofereça suporte a vídeo. Um servidor de versão antiga continua atendendo chamadas de voz, mas o Whazing não mostra as opções de vídeo.

Remova o container:

```bash
docker rm -f wacalls
```

Crie novamente utilizando o mesmo comando de instalação.

Como os dados ficam armazenados no volume `wacalls-data`, suas configurações e contas serão preservadas.

***

## Reiniciando o serviço

```bash
docker restart wacalls
```

***

## Parando o serviço

```bash
docker stop wacalls
```

***

## Iniciando novamente

```bash
docker start wacalls
```

***

## Consultando os logs

Visualizar logs em tempo real:

```bash
docker logs -f wacalls
```

Últimas 100 linhas:

```bash
docker logs --tail=100 wacalls
```

***

## Removendo completamente

Caso deseje remover totalmente o WaCalls:

```bash
docker rm -f wacalls
docker volume rm wacalls-data
docker rmi whazing/wacalls:latest
```

***

## Dicas finais

* Utilize sempre HTTPS.
* Nunca exponha sua API Key.
* Certifique-se de que a porta **5000 TCP e UDP** esteja liberada.
* Sempre confirme a propagação do DNS antes da instalação.
* Para maior disponibilidade, utilize múltiplos SIDs em vez de aumentar o valor de **WACALLS\_MAX\_CALLS**.
* Caso tenha muitos usuários realizando chamadas simultâneas, considere utilizar uma VPS dedicada ao WaCalls para obter melhor desempenho.
