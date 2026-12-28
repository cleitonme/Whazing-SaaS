# Monitor Whazing — guia de instalação para iniciantes

Este guia ensina, passo a passo, como instalar o Monitor Whazing em uma VPS.
Ele foi escrito para quem nunca usou Linux, terminal ou API.

Se você só quer entender como o Monitor funciona e como usar o painel depois de
instalado, veja [MONITORAMENTO.md](./monitoramento.md).

---

## O que é o Monitor Whazing

O Monitor Whazing é um programa separado do Whazing. Ele fica de olho nas suas
instalações do Whazing e guarda um histórico do que aconteceu.

A cada intervalo configurado (10 minutos por padrão), o Monitor faz uma pergunta
para cada instalação. Essa pergunta é uma requisição ao endereço
`GET /monitor/status` do backend da instalação. A instalação responde com
números sobre o próprio servidor.

Com isso, você vê em uma tela só:

- se cada instalação está no ar;
- quanto de memória, disco e processador (CPU) ela está usando;
- quantos atendentes estão online e quantos canais estão conectados;
- se o banco de dados e o Redis estão respondendo;
- como estão as filas e as integrações (WuzAPI, WaCalls e servidor Plus);
- o histórico e os gráficos para saber em que horário o consumo sobe;
- e recebe e-mail quando algo passa de um limite que você escolher.

O Monitor **não** altera o Whazing. Ele só pergunta e anota. Também não acessa
o banco de dados nem lê mensagens dos seus clientes.

> **Onde instalar:** o ideal é usar uma VPS **separada** da VPS do Whazing. Se o
> Monitor ficar na mesma máquina do Whazing e essa máquina cair, você perde o
> Whazing e o aviso ao mesmo tempo. Instalar na mesma VPS funciona e o
> instalador até configura o token do Whazing para você, mas use isso para testes
> ou quando não houver outra máquina disponível.

---

## O que você precisa antes de começar

| Item | Detalhe |
|---|---|
| Uma VPS | Qualquer plano simples serve: 1 CPU, 1 GB de memória e 20 GB de disco |
| Sistema operacional | Ubuntu 20.04 ou mais novo, ou Debian 11 ou mais novo |
| Tipo de processador | Intel/AMD (`x86_64`) ou ARM (`arm64`). Os dois funcionam |
| Acesso à VPS | Usuário `root` com senha ou chave SSH, ou um usuário com permissão para usar `sudo` |
| Um domínio *(opcional)* | Ex.: `monitor.suaempresa.com.br`. Sem domínio, você acessa pelo número de IP |
| Portas liberadas | Portas 80 e 443 se você usar domínio. A porta do painel (3010 por padrão) se usar só o IP |

### Explicando os termos desta tabela

- **VPS:** um computador alugado na internet que fica ligado o tempo todo.
- **SSH:** um jeito de entrar na VPS pelo terminal do seu computador, com
  usuário e senha (ou uma chave).
- **Terminal:** a janela preta onde você digita comandos. No Windows, use o
  **PowerShell**. No Mac ou Linux, use o **Terminal**.
- **`root`:** o usuário administrador da VPS, que pode fazer qualquer coisa.
- **`sudo`:** um comando que dá permissão de administrador a outro comando.
- **Domínio:** um endereço como `monitor.suaempresa.com.br`. Com domínio, o
  instalador configura o HTTPS (o cadeado do navegador) sozinho.
- **Firewall:** uma proteção da VPS que pode bloquear portas. Se o painel não
  abrir, verifique no painel da sua hospedagem se as portas necessárias estão
  liberadas.

> **Sobre o domínio:** sem domínio, o painel abre em `http://` (sem cadeado) e a
> senha do painel viaja sem criptografia. Use domínio se o painel for ficar
> acessível pela internet. Se usar só o IP, restrinja a porta do painel no
> firewall ou acesse por uma rede confiável.

### Se você vai usar um domínio

Antes de instalar, aponte o domínio para o IP da sua VPS. No painel de quem
vende o domínio (Registro.br, GoDaddy, Cloudflare etc.), crie um registro:

| Campo | Valor |
|---|---|
| Tipo | `A` |
| Nome | `monitor` (ou o que você escolher) |
| Valor | o IP da sua VPS |
| Proxy (Cloudflare) | **Desligado** (nuvem cinza) na primeira instalação |

Espere alguns minutos antes de continuar. O domínio precisa já apontar para o
IP da VPS quando o instalador pedir o domínio.

---

## Onde os comandos são executados

Todos os comandos deste guia são digitados **dentro do terminal da VPS**, depois
de entrar nela pelo SSH. Não digite os comandos no seu computador sem antes
entrar na VPS.

Para entrar na VPS, você usa o terminal do seu computador uma vez. Depois disso,
tudo acontece dentro da VPS.

---

## Passo 1 — Entrar na VPS

No Windows, abra o **PowerShell**. No Mac ou Linux, abra o **Terminal**. Digite
o comando abaixo e aperte Enter:

```bash
ssh root@SEU-IP-AQUI
```

Troque `SEU-IP-AQUI` pelo IP da sua VPS. Exemplo: `ssh root@203.0.113.10`.

O que vai acontecer:

1. Na primeira vez, o terminal pergunta se você confia na máquina. Digite
   `yes` e aperte Enter.
2. O terminal pede a senha. Digite a senha da VPS e aperte Enter.
   A senha **não aparece na tela** enquanto você digita. Isso é normal.
3. Deu certo? O terminal muda para algo parecido com
   `root@nome-da-vps:~#`.

Se você recebeu um usuário diferente de `root` (por exemplo, `ubuntu` ou
`deploy`), entre com `ssh seu-usuario@SEU-IP-AQUI`. Nesse caso, use `sudo`
antes dos comandos que precisam de administrador, como está indicado no guia.

> **Dica:** para colar um comando no terminal, use o botão direito do mouse ou
> `Ctrl+Shift+V` (no PowerShell, `Ctrl+V`). Confira se o comando foi colado
> inteiro antes de apertar Enter.

---

## Passo 2 — Executar o instalador automático

O projeto tem um instalador automático. Ele faz as verificações, instala o que
falta e sobe o Monitor.

### Opção A — Comando direto (mais rápido)

Cole o comando abaixo no terminal da VPS e aperte Enter:

```bash
curl -fsSL https://raw.githubusercontent.com/cleitonme/Whazing-SaaS.instalador/refs/heads/main/monitor/install-monitor.sh | sudo bash
```

Entenda cada parte antes de usar:

| Parte | O que faz |
|---|---|
| `curl` | Programa que baixa um arquivo da internet |
| `-fsSL` | Opções do `curl`: falha em caso de erro, mostra pouco progresso e segue redirecionamentos. Juntas, evitam baixar uma página de erro como se fosse o instalador |
| `https://raw.githubusercontent.com/.../install-monitor.sh` | O endereço do instalador, publicado no GitHub |
| `\|` | O sinal de "tubo". Envia o que o `curl` baixou para o próximo comando |
| `sudo` | Pede permissão de administrador, necessária para instalar programas e criar arquivos do sistema |
| `bash` | Programa que lê e executa o instalador |

O comando acima **não** precisa de `sudo` no `curl`, porque a permissão de
administrador é dada apenas ao `bash`. Se você já estiver logado como `root`,
o `sudo` também funciona.

### Opção B — Baixar primeiro e revisar (mais seguro para quem quer entender)

Se preferir ver o arquivo antes de executar, rode estes dois comandos, um de
cada vez:

```bash
curl -fsSL https://raw.githubusercontent.com/cleitonme/Whazing-SaaS.instalador/refs/heads/main/monitor/install-monitor.sh -o install-monitor.sh
```

Isso baixa o instalador para a pasta atual da VPS, com o nome
`install-monitor.sh`. A opção `-o` diz o nome do arquivo.

Depois, execute:

```bash
sudo bash install-monitor.sh
```

Se quiser conferir o conteúdo antes, use:

```bash
less install-monitor.sh
```

Para sair da leitura, aperte a tecla `q`.

> **Importante:** o instalador precisa de permissão de administrador. Se você
> rodar sem `sudo` e sem ser `root`, ele para e mostra:
> `Rode como root: sudo bash ...`.

### Opções avançadas do instalador

O instalador aceita algumas variáveis de ambiente, confirmadas no código:

| Variável | Para que serve |
|---|---|
| `MONITOR_PORT` | Muda a porta inicial onde o instalador procura uma porta livre (padrão: 3010) |
| `WHAZING_BACKEND_DIR` | Informa outro caminho para o backend do Whazing, se ele não estiver em `/home/deploy/whazing/backend` |
| `MONITOR_TAG` | Escolhe a etiqueta da imagem Docker (padrão: `latest`) |

Na opção B, use assim:

```bash
MONITOR_PORT=3020 sudo -E bash install-monitor.sh
```

No caso de um caminho diferente do Whazing:

```bash
WHAZING_BACKEND_DIR=/outro/caminho/backend sudo -E bash install-monitor.sh
```

> Não é preciso usar essas variáveis na maioria dos casos. Só use se souber que
> a sua VPS precisa de uma porta ou caminho diferente.

---

## Passo 3 — Acompanhar a instalação e reconhecer o final

Durante a execução, o instalador limpa a tela e mostra o que está fazendo. As
etapas são:

1. **Verifica se você é administrador.** Sem permissão, ele para.
2. **Verifica o sistema operacional.** Só aceita Ubuntu 20.04+ ou Debian 11+.
3. **Verifica o processador.** Só aceita `x86_64`/`amd64` ou `aarch64`/`arm64`.
4. **Mostra o uso do disco.** Com 95% ou mais, a instalação é cancelada. Entre
   85% e 94%, aparece um aviso, mas a instalação continua.
5. **Instala o Docker**, se ele ainda não existir. Docker é o programa que roda o
   Monitor em um "container", que é um ambiente isolado.
6. **Detecta o que a VPS já tem.** Se encontrar o Whazing em
   `/home/deploy/whazing/backend/.env`, ele avisa. Se encontrar o Caddy
   (servidor web que dá HTTPS) rodando na VPS, ele avisa que vai reaproveitar.
7. **Pergunta o domínio** (veja o Passo 4).
8. **Escolhe a porta do painel.** Começa na 3010. Se estiver ocupada, testa
   3011, 3012 e assim por diante, até encontrar uma livre. Se pular de porta,
   o instalador avisa qual porta será usada.
9. **Cria a pasta `/opt/whazing-monitor`** com o arquivo de configuração
   `.env` e o arquivo `docker-compose.yml`.
10. **Baixa a imagem `whazing/whazing-monitor:latest` e sobe o container**
    `whazing-monitor`.
11. **Configura o HTTPS**, quando você informou um domínio:
    - se a VPS **não** tem Caddy instalado, o instalador sobe um container
      Caddy nas portas 80 e 443;
    - se a VPS **já tem** Caddy no sistema (caso comum em VPS que já tem
      Whazing), ele acrescenta o site do Monitor ao arquivo
      `/etc/caddy/Caddyfile`, entre as linhas `# whazing-monitor inicio` e
      `# whazing-monitor fim`.
12. **Mostra o resumo final.**

### Como saber que a instalação terminou corretamente

Quando a instalação termina, aparece uma tela parecida com esta:

```text
========================================
✅ INSTALAÇÃO CONCLUÍDA
========================================

🌐 Painel: https://monitor.suaempresa.com.br
🔑 Token de primeiro acesso: 7f3a9c2e8b1d4a6f0c5e9b3a7d2f8c41
📁 Pasta: /opt/whazing-monitor
💾 Volume do banco: whazing-monitor_monitor_data
```

Guarde estas informações antes de fechar o terminal:

- **Endereço do Painel** (linha `🌐 Painel`): é o endereço que você vai abrir no
  navegador.
- **Token de primeiro acesso** (linha `🔑`): você precisa dele no Passo 5.
- **Pasta** (`/opt/whazing-monitor`): onde ficam os arquivos do Monitor.
- **Volume do banco** (`whazing-monitor_monitor_data`): onde fica o banco de
  dados SQLite com o histórico.

> ### ⚠️ Guarde a chave de criptografia
>
> O instalador avisa para guardar a chave de criptografia. Ela fica no arquivo
> `/opt/whazing-monitor/.env`, na linha `MONITOR_ENCRYPTION_KEY`.
>
> Para vê-la, rode:
>
> ```bash
> grep MONITOR_ENCRYPTION_KEY /opt/whazing-monitor/.env
> ```
>
> Copie o valor e guarde **fora da VPS** (gerenciador de senhas, cofre da
> empresa). Sem essa chave, um backup restaurado não consegue ler os tokens das
> instalações nem a senha do e-mail. O backup sozinho não basta.
>
> **Nunca** envie essa chave, o token de primeiro acesso ou senhas para ninguém
> por chat, e-mail ou documentação pública.

Se você rodar o instalador de novo em uma VPS que já tem o Monitor, ele entra
em modo de **atualização**. Nesse caso, aparece `🔄 ATUALIZAÇÃO` e, no final,
`✔ Atualização concluída`. O banco de dados e o arquivo `.env` são preservados.
Veja mais em [Atualizar o Monitor](#atualizar-o-monitor).

---

## Passo 4 — Responder a pergunta do domínio

Na primeira instalação, o instalador faz **uma única pergunta**:

```text
Domínio (deixe vazio para usar só o IP):
```

- **Tem domínio e ele já aponta para o IP da VPS?** Digite o domínio, por
  exemplo `monitor.suaempresa.com.br`, e aperte Enter.
- **Não tem domínio?** Apenas aperte Enter, sem digitar nada.

O que esperar depois da resposta:

- **Com domínio:** o instalador configura o HTTPS. Na primeira abertura, o
  certificado pode levar alguns segundos para ser emitido. O painel fica em
  `https://seu-dominio`.
- **Sem domínio:** o painel fica em `http://IP-DA-VPS:PORTA`. O instalador
  mostra um aviso de que a conexão não é criptografada.

> **Já instalou sem domínio e mudou de ideia?** Rode o instalador de novo. Ele
> percebe que o painel está só no IP, pergunta o domínio e configura o HTTPS,
> preservando o banco, o histórico e as instalações já cadastradas. Se o painel
> já está publicado por domínio, a atualização não pergunta nada.

> **A VPS já tem Whazing?** No final da instalação aparece mais uma pergunta
> sobre o token de monitoramento. Veja o Passo 6.

---

## Passo 5 — Criar seu acesso ao painel

Abra no navegador o endereço que apareceu na linha `🌐 Painel`.

Na primeira vez, a tela se chama **Primeiro acesso** e pede três campos:

| Campo | O que colocar |
|---|---|
| Usuário | O nome que você vai usar para entrar. Mínimo de 3 caracteres |
| Senha | Mínimo de 10 caracteres. Use uma senha forte e que você não use em outros lugares |
| Token de configuração (`MONITOR_SETUP_TOKEN`) | O "Token de primeiro acesso" que o instalador mostrou |

Clique em **Criar acesso**. Se deu certo, o painel principal aparece.

Se aparecer uma mensagem de erro:

| Mensagem | O que fazer |
|---|---|
| `Token de configuração inválido.` | O token está diferente do que está no `.env`. Veja o comando `grep MONITOR_SETUP_TOKEN /opt/whazing-monitor/.env` na seção de problemas comuns |
| `Informe um usuário com ao menos 3 caracteres.` | Use um nome de usuário maior |
| `A senha precisa de ao menos 10 caracteres.` | Escolha uma senha com 10 caracteres ou mais |
| `O painel já tem usuário cadastrado.` | Alguém já criou o primeiro usuário. Volte à tela de login e entre com ele |

> Enquanto esse usuário não for criado, nenhuma outra tela do painel abre. Isso
> é proposital: o painel nunca fica aberto sem senha.

---

## Passo 6 — Preparar cada instalação do Whazing

O Monitor só consegue perguntar o status de uma instalação se ela tiver um token
próprio para isso. Esse token fica na variável `MONITOR_STATUS_TOKEN`, no
arquivo `.env` do backend de cada instalação do Whazing.

**Faça esta parte em cada VPS do Whazing**, não na VPS do Monitor.

### Caso 1 — O Monitor foi instalado na mesma VPS do Whazing

O instalador detecta a instalação do Whazing em
`/home/deploy/whazing/backend/.env` e, no final, pergunta:

```text
Posso configurar o token de monitoramento no .env do Whazing e reiniciar o backend?
Configurar agora? [s/N]:
```

O que fazer:

1. Digite `s` e aperte Enter.
2. O instalador gera o token, grava a linha `MONITOR_STATUS_TOKEN` no `.env` do
   Whazing e reinicia o container `whazing-backend`.
3. O Whazing fica fora do ar por alguns segundos durante o reinício. O
   atendimento não funciona nesse intervalo. Faça isso em um horário tranquilo.
4. No final, o instalador mostra os dados prontos para o cadastro: Nome, URL e
   Token.

Se você responder qualquer coisa diferente de `s`, `S`, `y` ou `Y`, nada é
alterado no Whazing.

Se o token já existia no arquivo, o instalador mantém o token atual e **não**
reinicia o backend. É seguro rodar o instalador de novo.

> O caminho padrão é `/home/deploy/whazing/backend`. Se a sua instalação estiver
> em outro lugar, rode o instalador com
> `WHAZING_BACKEND_DIR=/outro/caminho/backend sudo -E bash install-monitor.sh`.

### Caso 2 — O Whazing está em outra VPS (caminho manual)

Siga estes passos **na VPS do Whazing**.

**1. Entre na VPS do Whazing:**

```bash
ssh root@IP-DO-WHAZING
```

**2. Gere um token aleatório:**

```bash
openssl rand -hex 32
```

Vai aparecer uma sequência longa de letras e números. Copie essa sequência.
O token precisa ter pelo menos 24 caracteres. O comando acima gera 64.

**3. Abra o arquivo de configuração do backend:**

```bash
nano /home/deploy/whazing/backend/.env
```

> `nano` é um editor de texto simples dentro do terminal. O caminho pode ser
> diferente na sua instalação. Se o arquivo não existir nesse caminho, confirme
> com quem cuida do seu servidor onde fica o `.env` do backend.

**4. Vá até o fim do arquivo** (use a seta para baixo) e acrescente a linha,
colando o token que você copiou:

```text
MONITOR_STATUS_TOKEN=cole-aqui-o-token-gerado
```

Não use aspas e não coloque espaços antes ou depois do sinal `=`.

**5. Salve e saia do nano:**

- Aperte `Ctrl+O` para salvar.
- Aperte Enter para confirmar o nome do arquivo.
- Aperte `Ctrl+X` para sair.

**6. Reinicie o backend do Whazing:**

```bash
docker restart whazing-backend
```

O backend fica fora do ar por alguns segundos. Se o nome do container for
diferente na sua instalação, use o nome correto no lugar de `whazing-backend`.

**7. Teste o endpoint:**

```bash
curl -H "X-Monitor-Token: cole-aqui-o-token-gerado" https://api.seucliente.com.br/monitor/status
```

Troque `https://api.seucliente.com.br` pelo endereço do **backend** da sua
instalação (normalmente o endereço que começa com `api`).

O que esperar: um texto grande em JSON começando com `{"collectedAt":`. Se
aparecer isso, o endpoint está funcionando.

Se aparecer erro, veja a seção
[Problemas de coleta e do endpoint](./monitoramento.md#problemas-de-coleta-e-do-endpoint).

> **Regras do token:**
> - Use um token **diferente para cada instalação**. Se um vazar, as outras
>   continuam protegidas.
> - O token nunca aparece na resposta, no log nem em nenhuma tela.
> - A variável `MONITOR_STATUS_TOKEN` não aparece no arquivo
>   `backend/.env.example` do repositório. Confirme no seu ambiente que a linha
>   foi adicionada ao `.env` correto antes de testar.

### Opcional — Mudar o intervalo mínimo da instalação

Cada instalação só refaz a medição de tempos em tempos. Dentro desse intervalo,
ela devolve a resposta anterior. O padrão é medir a cada 300 segundos (5
minutos), ajustável no `.env` do backend:

```text
MONITOR_STATUS_MIN_INTERVAL_SECONDS=300
```

O menor valor aceito é 60 segundos. Na maioria dos casos, não mexa nisso. Para
entender o efeito, veja [Intervalo de coleta](./monitoramento.md#intervalo-de-coleta).

---

## Passo 7 — Cadastrar a instalação no Monitor

Volte ao painel do Monitor, aberto no navegador, e clique na aba
**Instalações**.

Preencha o formulário **Nova instalação**:

| Campo | O que colocar |
|---|---|
| Nome | Como você quer chamar essa instalação. Ex.: `Cliente ABC` |
| URL da API | O endereço do **backend** dessa instalação. Ex.: `https://api.cliente.com.br` |
| Token do `/monitor/status` | O token que você configurou no Passo 6 |
| Intervalo (minutos) | Deixe `10` para começar |

Clique em **Cadastrar**.

### A URL é o erro mais comum

A URL é o endereço do **backend**, não o do painel que o cliente usa para
atender.

| Certo | Errado |
|---|---|
| `https://api.cliente.com.br` | `https://app.cliente.com.br` |
| | `https://api.cliente.com.br/monitor/status` |
| | `api.cliente.com.br` (falta o `https://`) |

Regras confirmadas no código:

- A URL precisa começar com `http://` ou `https://`.
- Não coloque `/monitor/status` no fim. O Monitor acrescenta esse caminho
  sozinho.
- Não coloque barra `/` no final.
- O token precisa ter pelo menos 24 caracteres.

Depois de cadastrar, a instalação aparece na tabela **Cadastradas**. Ali você
pode:

- alterar Nome, URL, Token, Intervalo e se está **Ativa**;
- clicar em **Salvar** para aplicar as mudanças;
- clicar em **Apagar** para remover a instalação e todo o histórico dela.

> **Sobre o token na tabela:** o token fica guardado criptografado (AES-256-GCM)
> e nunca volta pela tela. Para trocar, digite o novo. Para manter o atual,
> deixe o campo vazio.

> **Sobre o intervalo:** o mínimo aceito é definido por
> `MONITOR_MIN_INTERVAL_MINUTES` (padrão 10 minutos). Se a instalação declarar
> um mínimo maior, o Monitor agenda pelo maior valor e mostra `vale X min` ao
> lado do campo. Não é erro.

A primeira coleta acontece no próximo ciclo do agendador, que roda a cada 30
segundos por padrão. Para conferir na hora, use o Passo 8.

Mais detalhes sobre o significado de cada campo e indicador estão em
[MONITORAMENTO.md](./monitoramento.md).

---

## Passo 8 — Abrir o Monitor e testar se está funcionando

### 1. Teste o serviço pelo endereço de saúde

O Monitor tem um endereço público de saúde, que não mostra dados das instalações:

```text
SEU-ENDERECO-DO-PAINEL/healthz
```

Exemplos:

```bash
curl -fsS https://monitor.suaempresa.com.br/healthz
curl -fsS http://SEU-IP-AQUI:3010/healthz
```

O que esperar:

```json
{"status":"ok","at":"2026-12-28T14:03:11.482Z"}
```

Se isso aparecer, o serviço está no ar.

> **Sem domínio:** se o instalador trocou a porta porque a 3010 estava ocupada,
> use a porta que apareceu na linha `🌐 Painel`. Se o painel está publicado por
> domínio com o Caddy no sistema, o endereço local pode estar fechado de
> propósito; use o endereço `https://seu-dominio/healthz`.

### 2. Teste a coleta pelo painel

1. Entre no painel com o usuário e a senha que você criou.
2. Abra a aba **Painel**.
3. Na linha da instalação, clique em **Coletar agora**.

O que pode acontecer:

| Mensagem | Significado |
|---|---|
| `Coleta concluída com sucesso.` | A instalação respondeu e os dados foram gravados |
| `A instalação respondeu com a medição anterior: ela só refaz a medição a cada X minutos. Nada novo foi gravado.` | A instalação estava dentro da janela de cache. É normal. Espere o tempo indicado ou clique de novo depois |
| `Coleta falhou: ...` | Algo impediu a coleta. A mensagem diz o motivo. Veja [Problemas de coleta e do endpoint](./monitoramento.md#problemas-de-coleta-e-do-endpoint) |

Se a coleta deu certo, a instalação aparece com `✓` (no ar) na coluna
**Estado**, e os valores de memória, disco, CPU, banco e Redis aparecem na
tabela.

### 3. Configure o envio de e-mail (opcional, mas recomendado)

1. Abra a aba **Configuração**.
2. Na seção **Envio de e-mail (SMTP)**, preencha:

| Campo | O que colocar |
|---|---|
| Servidor | O endereço do servidor de e-mail. Ex.: `smtp.gmail.com` |
| Porta | `587` normalmente. `465` se usar TLS direto |
| Conexão TLS direta (porta 465) | Marque **só** se a porta for 465 |
| Usuário | Seu e-mail completo |
| Senha | A senha do e-mail (ou senha de aplicativo) |
| Remetente | O e-mail que aparece como remetente |
| Destinatários | Quem recebe os avisos, separados por vírgula |

3. Clique em **Salvar**.
4. Clique em **Testar envio**.

Se der certo, o Monitor manda um e-mail de teste. Se falhar, a tela mostra a
mensagem que o servidor de e-mail devolveu.

> **Gmail e Outlook** não aceitam a senha normal da conta. É preciso criar uma
> "senha de aplicativo" nas configurações de segurança da conta e usar ela aqui.

### 4. Crie seus avisos

1. Abra a aba **Alertas**.
2. Escolha a instalação (ou **Todas**), a condição, o limite (quando a condição
   pede), quantas **coletas seguidas** antes de avisar e o **intervalo entre
   avisos** em minutos.
3. Clique em **Criar regra**.

O Monitor só envia e-mail quando a condição se repete pelo número de coletas
configurado. Quando tudo volta ao normal, ele envia um e-mail de normalização.
Para a lista de condições e o funcionamento completo, veja
[MONITORAMENTO.md](./monitoramento.md#4-regras-de-alerta).

---

## Demonstração do Monitor

Para conhecer o painel sem instalar nada, use a demonstração pública:

| Campo | Valor |
|---|---|
| URL | https://monitor.whazing.com.br/ |
| Usuário | `admin` |
| Senha | `1234567890` |

> ### ⚠️ Apenas para demonstração
>
> - Essas credenciais são **públicas e somente para demonstração**. Qualquer
>   pessoa pode acessá-las.
> - **Não reutilize** esse usuário ou essa senha em uma instalação própria.
> - **Não são credenciais seguras para produção.** Não trate essa senha como
>   exemplo de senha forte.
> - Nunca insira credenciais reais, tokens ou chaves em documentação pública,
>   prints ou mensagens compartilhadas.
>
> Na sua instalação, crie um usuário e uma senha próprios, com 10 caracteres ou
> mais.

---

## Problemas comuns na instalação e no acesso

### O instalador para antes de começar

| Mensagem na tela | Causa e o que fazer |
|---|---|
| `Rode como root: sudo bash ...` | Você não está como administrador. Use `sudo bash install-monitor.sh` ou entre como `root` |
| `Sistema não suportado: ...` | A VPS não é Ubuntu 20.04+ nem Debian 11+. Use uma VPS com um desses sistemas |
| `Arquitetura não suportada: ...` | O processador não é x86_64/amd64 nem arm64. Use uma VPS compatível |
| `DISCO CRÍTICO - operação cancelada` | O disco está com 95% ou mais de uso. Libere espaço e rode de novo |
| `A porta 80 (ou 443) já está em uso — o Caddy do monitor não conseguiria subir.` | Outro programa usa a porta. Se já existe um servidor web na VPS, aponte-o para o Monitor, use um domínio com Caddy do sistema, ou instale sem domínio |
| `Nenhuma porta livre entre ... nesta máquina.` | As portas a partir de 3010 estão todas ocupadas. Use `MONITOR_PORT=...` para começar em outro número |

### O painel não abre no navegador

Rode estes comandos dentro da VPS, um por vez:

```bash
cd /opt/whazing-monitor
docker compose ps
```

O que olhar:

- A coluna de estado do container `whazing-monitor` deve mostrar que ele está
  rodando (`Up`). Se aparecer `Exited` ou `Restarting`, o serviço caiu.
- Se você usou domínio sem Caddy do sistema, o container
  `whazing-monitor-caddy` também deve estar rodando.

Para ver as últimas linhas do registro (log) do Monitor:

```bash
cd /opt/whazing-monitor
docker compose logs --tail 100 monitor
```

Se o container estiver parado, o log diz o motivo. Erros comuns: chave de
criptografia ausente ou curta demais, porta ocupada ou problema com o banco.

Outras verificações:

- **Usando domínio e o cadeado não aparece?** Confira se o DNS aponta para o IP
  correto e se as portas 80 e 443 estão liberadas no firewall da VPS. O
  certificado pode levar alguns segundos para ser emitido no primeiro acesso.
- **O painel abriu, mas o login volta para a tela de entrar?** O painel está
  configurado com cookie seguro (`MONITOR_COOKIE_SECURE=true`), que só funciona
  com HTTPS. Acesse pelo endereço `https://`, não pelo IP em `http://`.
- **O painel parou de abrir depois de mexer no Whazing?** Não é erro seu. Se a
  VPS usa o Caddy do sistema, o passo de Caddy do instalador do Whazing
  reescreve o `/etc/caddy/Caddyfile` inteiro e apaga o bloco do Monitor,
  delimitado por `# whazing-monitor inicio` e `# whazing-monitor fim`. Rode o
  instalador do Monitor de novo para recolocar o bloco. Há uma cópia do arquivo
  anterior em `/etc/caddy/Caddyfile.bak-...`.

### Esqueci a senha do painel

Rode dentro da VPS:

```bash
cd /opt/whazing-monitor
docker compose exec monitor node dist/scripts/admin-user.js SEU-USUARIO 'nova-senha-aqui'
```

Troque `SEU-USUARIO` pelo usuário e `nova-senha-aqui` por uma senha de 10
caracteres ou mais.

- Se o usuário já existe, a senha é trocada.
- Se o usuário não existe, ele é criado.
- A senha vai como argumento do comando, então ela pode aparecer no histórico
  do terminal. Depois de entrar, você pode trocá-la pelo painel, em
  **Configuração → Minha senha**.

### Perdi o token de primeiro acesso

Rode dentro da VPS:

```bash
grep MONITOR_SETUP_TOKEN /opt/whazing-monitor/.env
```

O valor que aparecer é o token pedido na tela de primeiro acesso. Se o usuário
administrador já foi criado, esse token não é mais necessário para entrar.

### Como pedir ajuda

Antes de pedir ajuda, junte estas informações:

1. O sistema operacional da VPS (Ubuntu ou Debian e versão) e o tipo de
   processador.
2. Se instalou com domínio ou só com IP.
3. A mensagem de erro exata que apareceu, com data e horário.
4. A saída de:

   ```bash
   cd /opt/whazing-monitor
   docker compose ps
   ```

5. As últimas linhas do log:

   ```bash
   cd /opt/whazing-monitor
   docker compose logs --tail 100 monitor
   ```

6. O que você mudou antes do problema, se mudou algo.

> **Nunca envie:** o conteúdo completo do arquivo `.env`, o valor de
> `MONITOR_ENCRYPTION_KEY`, tokens de instalações, `MONITOR_SETUP_TOKEN`,
> senhas do painel ou do SMTP. Esses dados são secretos. O código não registra
> o token nos logs, mas leia o trecho antes de compartilhar por segurança.

---

## Atualizar o Monitor

O jeito mais simples é rodar o instalador de novo, com o mesmo comando:

```bash
curl -fsSL https://raw.githubusercontent.com/cleitonme/Whazing-SaaS.instalador/refs/heads/main/monitor/install-monitor.sh | sudo bash
```

O que esperar:

- Ele detecta a instalação em `/opt/whazing-monitor` e entra em
  **atualização**. O banco e o `.env` são preservados.
- Se o painel ainda estiver sem domínio, ele pergunta se você quer configurar
  um. Pode apenas apertar Enter para continuar sem domínio.
- Se o painel já tem domínio, ele não faz perguntas.
- Baixa a imagem nova e recria o container.
- No fim mostra `✔ Atualização concluída`.

O que o código faz com o banco na atualização:

- Tabelas que faltam são criadas no inicio do serviço.
- Colunas novas são acrescentadas com `ALTER TABLE ... ADD COLUMN`, preservando
  o histórico.
- Mudança de tipo de coluna existente e coluna obrigatória sem valor padrão
  **não** são aplicadas automaticamente. Nesse caso, o instalador mostra um
  aviso. Antes de continuar, faça backup e leia a seção "Atualização" em
  `monitor/README.md`.

Também é possível atualizar à mão, dentro da VPS:

```bash
cd /opt/whazing-monitor
docker compose pull
docker compose up -d
```

> **Faça backup antes de atualizar** se quiser garantir o histórico. Veja
> [Backup e restauração](#backup-e-restauração).

---

## Reiniciar o Monitor

O instalador não tem um comando próprio de reinício. O `monitor/README.md` usa
os comandos do Docker Compose para parar e iniciar o serviço. Rode dentro da
VPS:

```bash
cd /opt/whazing-monitor
docker compose stop monitor
docker compose start monitor
```

O painel fica fora do ar enquanto o serviço está parado. Para aplicar mudanças
feitas no `.env`, use:

```bash
cd /opt/whazing-monitor
docker compose up -d
```

> Alterar o intervalo de uma instalação pelo painel **não** precisa de reinício.
> As variáveis do arquivo `.env` precisam que o container seja recriado com
> `docker compose up -d`.

---

## Remover o Monitor

**O instalador não tem opção de remoção, e o código não documenta um
procedimento oficial de desinstalação.** Não existe um comando `uninstall` no
`install-monitor.sh`.

Por isso, este guia não oferece um passo a passo de remoção. Remover o Monitor
envolve apagar o container, o volume com o banco de dados, a pasta
`/opt/whazing-monitor`, o registro no Caddy e, se aplicável, a linha
`MONITOR_STATUS_TOKEN` do Whazing. Esses dados são permanentes. Se precisar
remover, peça ajuda a quem cuida do seu servidor e faça backup antes.

> **Apagar uma instalação do painel** é diferente: na aba **Instalações**, o
> botão **Apagar** remove apenas o cadastro e o histórico daquela instalação.
> O Monitor continua funcionando. Esse botão é confirmado no código e na tela.

---

## Backup e restauração

O histórico fica em um banco SQLite dentro do volume `monitor_data`. No
instalador, o caminho é `/opt/whazing-monitor` e o volume costuma se chamar
`whazing-monitor_monitor_data`.

### Fazer o backup (sem parar o serviço)

Rode dentro da VPS:

```bash
cd /opt/whazing-monitor
docker compose exec monitor node -e "
const {Sequelize}=require('sequelize');
const s=new Sequelize({dialect:'sqlite',storage:'/data/monitor.sqlite',logging:false});
s.query(\"VACUUM INTO '/data/backup.sqlite'\").then(()=>process.exit(0));
"
docker compose cp monitor:/data/backup.sqlite ./monitor-$(date +%F).sqlite
docker compose exec monitor rm /data/backup.sqlite
```

Depois baixe o arquivo `monitor-AAAA-MM-DD.sqlite` para fora da VPS.

> **Guarde a chave junto.** Copie também o valor de `MONITOR_ENCRYPTION_KEY`,
> do arquivo `/opt/whazing-monitor/.env`. Sem ela, o backup não serve para
> recuperar os tokens nem a senha do e-mail. Guarde a chave em outro lugar,
> separada do backup.

### Restaurar

Rode dentro da VPS:

```bash
cd /opt/whazing-monitor
docker compose stop monitor
docker compose cp ./monitor-2026-12-28.sqlite monitor:/data/monitor.sqlite
docker compose exec monitor sh -c "rm -f /data/monitor.sqlite-wal /data/monitor.sqlite-shm"
docker compose start monitor
```

Troque o nome do arquivo pelo backup que você quer restaurar. O serviço fica
fora do ar durante a restauração.

---

## Referência técnica

- Uso do painel, indicadores, alertas e endpoint independente:
  [MONITORAMENTO.md](./monitoramento.md)
- Operação do serviço, variáveis e limitações: `monitor/README.md`
- Código do monitor: pasta `monitor/`
- O mesmo resumo do endpoint aparece no painel do Whazing, em
  **Empresas → API → Status para monitoramento**, conforme o código do
  `frontendv3` do repositório.
- A demonstração pública, só para teste, fica em
  https://monitor.whazing.com.br/ (usuário `admin`, senha `1234567890`). Não
  reutilize essas credenciais em produção.
