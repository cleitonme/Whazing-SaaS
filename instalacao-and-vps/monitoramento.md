# Monitoramento do Whazing — uso do Monitor e endpoint `GET /monitor/status`

Esta página explica como o Monitor Whazing funciona, como usar o painel e como
integrar outro sistema diretamente ao endpoint de monitoramento, sem instalar o
Monitor.

Para instalar o Monitor em uma VPS, passo a passo e em linguagem para
iniciantes, veja [MONITOR_INSTALACAO.md](./monitor-instalacao.md).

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
> - **Não são credenciais seguras para produção.** Não use essa senha como
>   exemplo de senha forte.
> - Nunca insira credenciais reais, tokens ou chaves em documentação pública,
>   prints ou mensagens compartilhadas.
>
> Na sua instalação, crie um usuário e uma senha próprios, com 10 caracteres ou
> mais.

---

## Visão geral: como o Monitor funciona

O Monitor é um serviço separado do Whazing. Ele roda em um container Docker
próprio, com banco SQLite em um volume. Não precisa de Postgres, de Redis nem
de acesso ao banco das instalações monitoradas.

```text
┌────────────────┐   GET /monitor/status    ┌──────────────────────┐
│ monitor        │ ───────────────────────► │ instalação Whazing 1 │
│ (este serviço) │   X-Monitor-Token        └──────────────────────┘
│                │ ───────────────────────► │ instalação Whazing 2 │
│  SQLite        │                          └──────────────────────┘
│  painel web    │ ───────────────────────► │ ...                  │
└────────────────┘                          └──────────────────────┘
```

O Monitor faz uma requisição para cada instalação cadastrada, em intervalos
diferentes. A cada coleta:

1. O agendador procura as instalações cujo horário venceu. Ele acorda a cada
   `MONITOR_SCHEDULER_TICK_SECONDS` (padrão 30 segundos).
2. Para cada instalação vencida, o Monitor chama
   `GET {URL-da-API}/monitor/status` com o cabeçalho `X-Monitor-Token`.
3. Se a resposta for válida, o Monitor grava uma amostra com os números.
4. Se a chamada falhar, o Monitor grava uma falha com uma mensagem curta. O
   token nunca é gravado no log nem na falha.
5. Depois da coleta, as regras de alerta são avaliadas e, se for o caso, um
   e-mail é enviado.
6. O histórico é podado uma vez por dia, respeitando `MONITOR_RETENTION_DAYS`
   (padrão 90 dias).

O Monitor nunca altera a instalação monitorada.

---

## O que o Monitor acompanha

O Monitor guarda o que o endpoint `/monitor/status` devolve. Os dados são
agrupados assim:

| Área | O que é acompanhado |
|---|---|
| Servidor | Memória total, livre e em uso; disco total, livre e em uso; CPU em uso; carga do sistema (load 1, 5 e 15 minutos); tempo ligado (uptime); quantidade de CPUs; event loop |
| Processo do backend | Memória do processo (RSS), heap usado e reservado, memória externa, handles abertos, uptime do processo, tempo de resposta do event loop |
| Atendimento | Usuários online (atendentes com sessão aberta), canais cadastrados e conectados, conexões do painel, conexões do webchat, sessões do Telegram |
| Banco e Redis | Estado, latência, versão do Redis, uptime do Redis, clientes conectados, pool do banco (tamanho, livres, em uso, esperando) |
| Filas | Jobs com falha, na fila, em execução e agendados; quantidade de filas; principais filas com falha |
| Ocorrências | Logins recusados nas últimas 24 horas, uploads e exclusões de mídia pendentes, quantidade de avisos na coleta |
| WuzAPI | Estado, latência, versão, uptime, usuários cadastrados, conectados e pareados, conexões ativas, goroutines, memória, entregas pendentes, idade da entrega mais antiga, fila de entrega e fila morta |
| WaCalls | Estado, latência, versão, uptime, sessões registradas, pareadas e por estado |
| Servidor Plus | Estado, latência, versão, servidor, datacenter, nó, instâncias por estado (total, conectadas, desconectadas, reconectando, conectando, na fila de reconexão, hibernadas, outro estado), uso da API |
| Coleta | Tempo da coleta, tempo de resposta e janela da medição de CPU |
| Avisos da instalação | Lista de avisos gerados pela própria instalação naquela coleta (disco, memória, banco, Redis, filas, canais, integrações) |

Além disso, o Monitor acompanha a versão do Whazing e avisa quando ela está
desatualizada.

**O que o Monitor não faz:**

- não lê mensagens, nomes de clientes, telefones nem conteúdo de conversa;
- não acessa o banco de dados da instalação monitorada;
- não altera configuração do Whazing;
- não mostra o tamanho do banco nem o conteúdo de logs;
- não mostra dados separados por empresa.

---

## Como configurar a integração com o Whazing

São três partes: preparar a instalação monitorada, cadastrar a instalação no
Monitor e configurar e-mail e alertas.

### 1. Na instalação monitorada (backend do Whazing)

No arquivo `.env` do backend, adicione:

```text
MONITOR_STATUS_TOKEN=cole-aqui-o-token-gerado
```

Gere o valor com:

```bash
openssl rand -hex 32
```

Depois, reinicie o backend para a variável valer. Regras confirmadas no código:

- O token precisa ter **pelo menos 24 caracteres**. Um token menor é recusado e
  o endpoint continua desligado (`503`), com aviso no log.
- Sem a variável, o endpoint fica desligado (`503`). Ele nunca fica aberto.
- O token nunca aparece na resposta, no log nem em nenhuma tela.
- Use um token **diferente para cada instalação**. Um token vazado dá acesso a
  métricas de infraestrutura daquele servidor.

Opcionalmente, o backend aceita:

```text
MONITOR_STATUS_MIN_INTERVAL_SECONDS=300
```

Isso define de quanto em quanto tempo a instalação **refaz** a medição. O padrão
é 300 segundos (5 minutos). O piso aceito é 60 segundos. Veja
[Intervalo de coleta](#intervalo-de-coleta).

> **A confirmar no repositório:** a variável `MONITOR_STATUS_TOKEN` não aparece
> no arquivo `backend/.env.example`. Se ela existe no `.env` real, confirme no
> seu ambiente. Este guia não muda o código do backend.

O passo a passo manual (incluindo editar o arquivo com `nano` e testar com
`curl`) está em
[MONITOR_INSTALACAO.md, Passo 6](./monitor-instalacao.md#passo-6--preparar-cada-instalação-do-whazing).

### 2. No Monitor — cadastrar a instalação

No painel do Monitor, aba **Instalações**, formulário **Nova instalação**:

| Campo | O que significa |
|---|---|
| Nome | Um nome para reconhecer a instalação, como `Cliente ABC` |
| URL da API | Endereço do **backend** da instalação. Ex.: `https://api.cliente.com.br`. Não pode ter `/monitor/status` no fim nem barra no final |
| Token do `/monitor/status` | O valor de `MONITOR_STATUS_TOKEN` daquela instalação. Mínimo de 24 caracteres |
| Intervalo (minutos) | De quanto em quanto tempo coletar. Mínimo definido por `MONITOR_MIN_INTERVAL_MINUTES` (padrão 10) |

Regras confirmadas no código:

- A URL precisa começar com `http://` ou `https://`.
- O token é guardado criptografado com AES-256-GCM e nunca volta pela API. Na
  tela, ele aparece como "configurado".
- Para trocar o token, digite o novo. Para manter o atual, deixe o campo vazio.
- A instalação pode ser marcada como **Ativa** ou pausada. Instalação inativa
  não é coletada.
- **Apagar** remove a instalação e todo o histórico de coletas e falhas dela.

### 3. Envio de e-mail (SMTP)

Na aba **Configuração**, seção **Envio de e-mail (SMTP)**:

| Campo | O que colocar |
|---|---|
| Servidor | O endereço do servidor de e-mail. Ex.: `smtp.gmail.com` |
| Porta | `587` normalmente. `465` se usar TLS direto |
| Conexão TLS direta (porta 465) | Marque **só** se a porta for 465 |
| Usuário | Seu usuário de e-mail |
| Senha | A senha do e-mail ou uma senha de aplicativo |
| Remetente | O e-mail que aparece como remetente |
| Destinatários | Quem recebe os avisos, separados por vírgula (o sistema também aceita ponto e vírgula ou espaço) |

Clique em **Salvar** e depois em **Testar envio**.

- A senha nunca é devolvida pela API. A tela só mostra se existe uma senha
  configurada. Para manter a atual, salve com o campo vazio.
- O teste envia uma mensagem e mostra o erro real do servidor de e-mail quando
  falha.
- Sem servidor, remetente e pelo menos um destinatário, o envio não é feito.
- O histórico de envios fica na aba **Alertas**, seção **Envios**.

### 4. Regras de alerta

Na aba **Alertas**, cada regra tem:

| Campo | O que significa |
|---|---|
| Instalação | A instalação vigiada. Deixe **Todas** para valer para todas as instalações |
| Condição | O que será vigiado (veja a lista abaixo) |
| Limite | A partir de que número o aviso sai. Só existe nas condições que pedem limite |
| Coletas seguidas | Quantas medições seguidas precisam bater a condição antes de enviar o e-mail. Mínimo 1 |
| Intervalo entre avisos (min) | Tempo mínimo entre dois avisos da mesma regra. Mínimo 1 minuto |

Condições confirmadas no código:

| Condição | Precisa de limite? |
|---|---|
| Instalação sem resposta | Não |
| Uso de disco acima de | Sim, em porcentagem |
| Uso de memória acima de | Sim, em porcentagem |
| Uso de CPU acima de | Sim, em porcentagem |
| Banco de dados indisponível | Não |
| Redis indisponível | Não |
| Versão desatualizada | Não |
| Jobs com falha nas filas acima de | Sim, em número de jobs |

Como o envio funciona:

- O contador de "coletas seguidas" só sobe quando a condição está presente.
- O e-mail sai na virada de estado, quando o contador atinge o número
  configurado e o intervalo entre avisos já passou.
- Depois de avisar, a regra fica marcada como **disparada** e não reenvia
  dentro do intervalo.
- Quando a condição normaliza, o Monitor **sempre envia um e-mail de
  normalização**, mesmo dentro do intervalo.
- Se a instalação não informou a métrica, a regra não avança nem zera o
  contador. O Monitor não adivinha.
- Desligar uma regra zera o estado dela. Ao religar, ela não dispara pelo
  histórico antigo.
- Uma medição repetida (resposta em cache da instalação) não avalia regras de
  alerta.

Na tabela **Regras**, o estado aparece como:

| Estado | Significado |
|---|---|
| `normal` | A condição não está presente ou a regra ainda não disparou |
| `disparada` | A condição foi confirmada e o e-mail foi enviado |
| `desligada` | A regra está desativada |

### 5. Variáveis do serviço do Monitor

Estas variáveis ficam no `.env` do Monitor (em `/opt/whazing-monitor/.env`,
quando instalado pelo instalador). Alterar o `.env` exige recriar o container
com `docker compose up -d`. O intervalo de cada instalação é alterado pelo
painel, sem reiniciar.

| Variável | Padrão | O que faz |
|---|---|---|
| `MONITOR_ENCRYPTION_KEY` | Obrigatória | Chave que criptografa os tokens das instalações e a senha do SMTP. Aceita 64 caracteres hexadecimais ou texto com 32+ caracteres. Trocar a chave torna ilegíveis os tokens já cadastrados |
| `MONITOR_SETUP_TOKEN` | Vazio | Token exigido para criar o primeiro usuário do painel. Vazio = o usuário só pode ser criado pela linha de comando |
| `MONITOR_SESSION_SECRET` | Derivado | Segredo de assinatura do cookie de sessão. Com menos de 32 caracteres, é derivado de `MONITOR_ENCRYPTION_KEY` |
| `MONITOR_SESSION_HOURS` | 12 | Horas de validade da sessão do painel |
| `MONITOR_COOKIE_SECURE` | `false` | Marca o cookie como seguro. Só funciona com HTTPS. Em HTTP, o login entra em laço |
| `PORT` | 3010 | Porta em que o serviço escuta dentro do container |
| `HOST` | `0.0.0.0` | Endereço de escuta dentro do container |
| `MONITOR_PORT` | 3010 | Porta publicada no host pelo Docker Compose |
| `MONITOR_DEFAULT_INTERVAL_MINUTES` | 10 | Intervalo padrão de novas instalações |
| `MONITOR_MIN_INTERVAL_MINUTES` | 10 | Piso do intervalo: a tela e a API recusam valor menor |
| `MONITOR_SCHEDULER_TICK_SECONDS` | 30 | De quanto em quanto tempo o agendador procura instalações vencidas |
| `MONITOR_MAX_CONCURRENCY` | 4 | Quantas instalações são coletadas ao mesmo tempo |
| `MONITOR_COLLECT_TIMEOUT_MS` | 10000 | Tempo limite de cada coleta. Acima disso, a tentativa vira falha `timeout` |
| `MONITOR_RETENTION_DAYS` | 90 | Dias de retenção das amostras, falhas e envios |
| `MONITOR_DB_PATH` | `/data/monitor.sqlite` | Caminho do banco SQLite dentro do container |
| `LOG_LEVEL` | `info` | Nível de log: `trace`, `debug`, `info`, `warn` ou `error` |
| `TZ` | `America/Sao_Paulo` | Fuso usado no agrupamento por hora dos gráficos |

Na aba **Configuração**, a seção **Coleta** mostra os valores em uso para
intervalo padrão, ciclo do agendador, coletas simultâneas, tempo limite por
coleta e retenção. O botão **Podar histórico agora** roda a limpeza manual.

---

## Como verificar que os dados estão sendo recebidos

### 1. Testar o endpoint da instalação diretamente

Na VPS da instalação monitorada, ou em qualquer computador com terminal:

```bash
curl -H "X-Monitor-Token: SEU-TOKEN" https://api.seucliente.com.br/monitor/status
```

Troque o endereço pelo backend da instalação e o token pelo valor de
`MONITOR_STATUS_TOKEN`.

O que esperar:

- Um JSON começando com `{"collectedAt":` e status HTTP 200. Deu certo.
- Status 401: token ausente ou errado.
- Status 503: a variável `MONITOR_STATUS_TOKEN` não está configurada no backend
  ou tem menos de 24 caracteres. Reinicie o backend depois de mudar o `.env`.

### 2. Testar a coleta pelo painel do Monitor

1. Abra a aba **Painel**.
2. Na linha da instalação, clique em **Coletar agora**.
3. Leia a mensagem que aparece no topo:

| Mensagem | O que significa |
|---|---|
| `Coleta concluída com sucesso.` | A instalação respondeu e a amostra foi gravada. Os dados aparecem na tabela |
| `A instalação respondeu com a medição anterior: ela só refaz a medição a cada X minutos. Nada novo foi gravado.` | A instalação devolveu o cache dela porque o intervalo mínimo ainda não passou. É normal. Nada foi duplicado |
| `Coleta falhou: ...` | A coleta não aconteceu. A mensagem mostra o motivo. Veja [Problemas de coleta e do endpoint](#problemas-de-coleta-e-do-endpoint) |

### 3. Conferir no painel

- Na tabela **Instalações**, a coluna **Estado** mostra:
  - `✓`: a última coleta deu certo (no ar);
  - `✕ falha`: a última coleta falhou. O número ao lado do ícone mostra quantas
    falhas seguidas;
  - `pausada`: a instalação está marcada como inativa;
  - `sem coleta`: ainda não houve coleta.
- A coluna **Última coleta** mostra data e hora, e abaixo o intervalo
  configurado (`a cada X min`).
- Clique no nome da instalação para abrir **todos os valores da última coleta**,
  agrupados por área, mais a disponibilidade de cada bloco e os avisos daquela
  coleta.
- Na seção **Falhas recentes**, aparecem as falhas do período com data, hora,
  instalação, tipo, código HTTP e mensagem.
- Na aba **Gráficos**, escolha a instalação, o período (Últimas 24 horas,
  Últimos 7 dias ou Últimos 30 dias) e clique em **Aplicar**. Os gráficos usam
  as amostras gravadas. Se a linha não aparecer, ainda não há coleta no
  período.
- Na aba **Instalações**, a coluna **Próxima coleta** mostra quando será a
  próxima tentativa.

### 4. Conferir pelos logs do Monitor

Na VPS do Monitor:

```bash
cd /opt/whazing-monitor
docker compose logs --tail 100 monitor
```

O log mostra início do agendador, coletas concluídas, falhas de coleta e avisos.
Ele não mostra tokens.

---

## Significado de cada indicador do painel

### Abas do painel

O painel tem cinco abas:

| Aba | Para que serve |
|---|---|
| **Painel** | Resumo geral, tabela de instalações e falhas recentes |
| **Gráficos** | Tendências por período, todas as métricas e picos por horário |
| **Instalações** | Cadastrar, editar e apagar instalações monitoradas |
| **Alertas** | Criar regras de alerta e ver o histórico de envios |
| **Configuração** | Configurar SMTP, ver valores de coleta, podar histórico e trocar a senha |

### Cartões do resumo

| Cartão | O que significa |
|---|---|
| Instalações cadastradas | Quantidade de instalações cadastradas no Monitor |
| Ativas | Instalações marcadas como ativas |
| Falhando na última coleta | Instalações cuja última coleta falhou |
| Sem nenhuma coleta | Instalações cadastradas que ainda não tiveram coleta |
| Janela do resumo | Período usado para calcular o resumo, em horas (padrão 24 horas) |

### Colunas da tabela de instalações

| Coluna | O que significa |
|---|---|
| Instalação | Nome e URL da API cadastrados. Clique para expandir o detalhe da última coleta |
| Estado | Resultado da última coleta: `✓`, `✕ falha`, `pausada` ou `sem coleta` |
| Última coleta | Data e hora da última coleta e o intervalo configurado |
| Versão | Versão atual do Whazing. Se houver versão mais nova, aparece `desatualizada` |
| Memória em uso | Percentual de memória RAM em uso no servidor |
| Disco em uso | Percentual de disco em uso no servidor |
| CPU em uso | Média de uso de CPU na janela entre as duas últimas coletas |
| Usuários online | Atendentes com sessão aberta no momento da coleta. Não é o total de usuários cadastrados |
| Canais no ar | Canais conectados sobre o total cadastrado, no formato `12/15` |
| Banco | Estado do banco de dados (`available` = disponível, `unavailable` = indisponível) |
| Redis | Estado do Redis |
| Uptime | Há quanto tempo o servidor está ligado |
| Coletas OK | Percentual de coletas bem-sucedidas na janela. É o que o Monitor observou de fora, não o uptime real do serviço |
| Coletar agora | Faz uma coleta imediata para conferir o cadastro sem esperar o próximo ciclo |

Quando a instalação devolve `duplicate: true`, nenhuma amostra nova é gravada.

### Cores e limites

Os valores e gráficos mudam de cor conforme o limite:

| Cor | Significa |
|---|---|
| Verde | Normal |
| Amarelo | Atenção |
| Vermelho | Crítico |
| Cinza itálico `sem dado` | A instalação não informou esse valor. Nunca é tratado como zero |

Passe o mouse sobre um número para ver o limite usado.

> **A cor não envia e-mail.** Quem notifica são as regras da aba **Alertas**.
> Quando existe uma regra ativa para a mesma métrica, o limite dela vira o
> "crítico" da cor. O "atenção" padrão só é mantido enquanto continuar abaixo
> desse valor. A regra da instalação vence a global, que vence o padrão.

Limites padrão confirmados em `monitor/src/services/metricThresholds.ts`:

| Métrica | Atenção | Crítico |
|---|---|---|
| Memória em uso | 80% | 90% |
| Disco em uso | 80% | 90% |
| CPU em uso | 75% | 90% |
| Event loop p99 | 200 ms | 500 ms |
| Event loop médio | 50 ms | 200 ms |
| Jobs com falha | 1 | 50 |
| Jobs na fila | 500 | 2000 |
| Latência do banco | 100 ms | 500 ms |
| Latência do Redis | 50 ms | 250 ms |
| Pool do banco — esperando | 1 conexão | 5 conexões |
| Handles abertos | 5000 | 10000 |
| Latência da WuzAPI | 1000 ms | 2000 ms |
| Latência do WaCalls | 1000 ms | 2000 ms |
| Latência do Plus | 1000 ms | 2000 ms |
| Instâncias desconectadas no Plus | 1 | 10 |
| Instâncias reconectando no Plus | 1 | 10 |
| Instâncias na fila de reconexão no Plus | 1 | 10 |
| Idade da entrega mais antiga (WuzAPI) | 300 s | 1800 s |
| Entregas pendentes (WuzAPI) | 100 | 1000 |
| Eventos na fila morta (WuzAPI) | 1 | 100 |
| Eventos derramados (WuzAPI) | 1 | 100 |
| Goroutines (WuzAPI) | 2000 | 10000 |
| Tempo de resposta | 3000 ms | 8000 ms |
| Tempo de coleta | 3000 ms | 8000 ms |

Sem limite, de propósito:

- **Load 1 min:** depende do número de CPUs, que não é guardado por amostra;
- **Usuários online** e **Canais cadastrados:** não existe valor alto ou baixo
  demais;
- **Canais no ar:** a cor vem da comparação entre conectados e cadastrados
  (verde quando todos estão conectados, amarelo quando alguns estão fora,
  vermelho quando nenhum está conectado). Não usa limite fixo;
- **Métricas sem entrada na tabela de limites:** ficam sem cor, porque o ruim
  seria valor baixo ou não existe limite conhecido.

### Aba Gráficos

- **Instalação:** escolha **Todas** ou uma instalação.
- **Período:** Últimas 24 horas, Últimos 7 dias ou Últimos 30 dias.
- **Mostrar todas as métricas:** a grade mostra 20 métricas principais. Marque
  esta caixa para ver todas as 77 métricas guardadas. O número vem do catálogo
  `monitor/src/services/metricCatalog.ts`.
- Cada instalação é uma linha de cor própria. Pontos de instalações diferentes
  não são ligados entre si.
- A borda e o número de cada gráfico seguem a última medição. O tracejado
  amarelo marca o limite de atenção e o vermelho, o crítico.
- Clique em um gráfico para abrir o detalhe e a seção **Picos por horário**.
- **Janela aproximada:** o histograma do event loop é zerado pelo monitor
  interno do Whazing a cada 60 segundos. A anotação aparece na própria resposta.
- **Picos por horário:** usam a hora local do monitor, definida pela variável
  `TZ` (padrão `America/Sao_Paulo`).

Métricas guardadas por área, conforme `metricCatalog.ts`:

- **Servidor:** memória em uso, total e livre; disco em uso, total e livre; CPU
  em uso; quantidade de CPUs; load 1, 5 e 15 minutos; uptime do servidor.
- **Processo:** memória do processo (RSS), heap usado e reservado, memória
  externa, handles abertos, uptime do processo, event loop p99 e médio.
- **Atendimento:** usuários online, canais conectados e cadastrados, conexões do
  painel, conexões do webchat, sessões do Telegram.
- **Banco e Redis:** latência do banco, pool do banco (tamanho, livres, em uso,
  esperando), latência do Redis, clientes no Redis, uptime do Redis.
- **Filas:** jobs com falha, na fila, em execução e agendados; quantidade de
  filas.
- **Ocorrências:** logins recusados nas últimas 24 horas, uploads e exclusões
  de mídia pendentes, avisos na coleta.
- **WuzAPI:** latência, uptime, usuários cadastrados, conectados e pareados,
  conexões ativas, goroutines, memória alocada e do sistema, coletas de lixo
  (GC), entregas em andamento, entregas pendentes, idade da entrega mais
  antiga, webhooks entregues e com falha, eventos na fila morta e eventos
  derramados.
- **WaCalls:** latência, uptime, sessões registradas e sessões pareadas.
- **Servidor Plus:** latência; instâncias totais, conectadas, fora do ar,
  reconectando, conectando, na fila de reconexão, hibernadas e em outro estado.
- **Coleta:** tempo de resposta, tempo de coleta e janela da medição de CPU.

### Aba Configuração

| Item | O que mostra ou faz |
|---|---|
| Servidor, Porta, TLS direta, Usuário, Senha, Remetente, Destinatários | Dados do envio de e-mail. A senha nunca volta para a tela |
| Salvar | Salva o SMTP. Senha vazia mantém a atual |
| Testar envio | Envia uma mensagem de teste e mostra o erro real do SMTP, se houver |
| Cartões de Coleta | Valores atuais de intervalo padrão, ciclo do agendador, coletas simultâneas, tempo limite e retenção. Vêm do `.env` e exigem reinício do container para mudar |
| Podar histórico agora | Apaga amostras, falhas e envios mais antigos que `MONITOR_RETENTION_DAYS` |
| Minha senha | Troca a senha do usuário logado. A senha atual é conferida; a nova precisa de 10 caracteres ou mais |

---

## Intervalo de coleta

Existem dois limites independentes. Para medir mais de perto, os dois precisam
ser baixados.

| Variável | Onde fica | Padrão | O que faz |
|---|---|---|---|
| `MONITOR_STATUS_MIN_INTERVAL_SECONDS` | `.env` do backend | 300 s (5 min) | De quanto em quanto tempo a instalação **refaz** a medição. Piso de 60 s |
| `MONITOR_MIN_INTERVAL_MINUTES` | `.env` do monitor | 10 min | O menor intervalo que o monitor **aceita** configurar na tela e na API |

Como o Monitor decide o intervalo efetivo:

1. Cada instalação devolve `collection.minIntervalSeconds` na resposta.
2. O Monitor guarda esse valor em `installations.serverMinIntervalSeconds`.
3. O agendador usa o **maior** entre três valores: o piso do monitor
   (`MONITOR_MIN_INTERVAL_MINUTES`), o intervalo escolhido na tela e o mínimo
   declarado pela instalação.
4. O valor escolhido pelo usuário **não** é sobrescrito. A tela mostra
   `vale X min` ao lado do campo quando outro valor está valendo.
5. Antes de gravar, o Monitor procura uma amostra com o mesmo `collectedAt`.
   Se ela já existe, nada é gravado e a coleta volta com `duplicate: true`.
6. Medição repetida não avalia regras de alerta.

Sugestão de uso:

| Intervalo | Quando usar |
|---|---|
| 10 minutos (padrão e piso) | Rotina |
| 5 minutos | Instalação em observação depois de um incidente. Exige baixar `MONITOR_MIN_INTERVAL_MINUTES` para 5 |
| 1 minuto | Só por período curto. Exige baixar também `MONITOR_STATUS_MIN_INTERVAL_SECONDS` no backend |
| 30 minutos ou mais | Instalação pouco crítica, para o banco do monitor crescer menos |

---

## Endpoint de monitoramento sem o Monitor

Você pode usar o endpoint `GET /monitor/status` diretamente, sem instalar o
Monitor Whazing. Assim, você mesmo pode chamar o endpoint do seu sistema,
guardar os dados ou mostrar o status onde quiser.

O contrato é o mesmo que o Monitor usa. As regras abaixo foram confirmadas no
código do backend.

### Método e caminho completo

| Item | Valor |
|---|---|
| Método HTTP | `GET` |
| Caminho | `/monitor/status` |
| URL completa | `https://SEU-BACKEND/monitor/status` |
| Onde fica | Na raiz do **backend** da instalação Whazing (normalmente `api.seudominio.com.br`). Não é o painel do cliente |
| Parâmetros de consulta | Não há parâmetros documentados no código |
| Corpo da requisição | Não é necessário nem lido pelo endpoint |
| Cabeçalho obrigatório | Um dos cabeçalhos de autenticação abaixo |

> **Não confundir com `GET /status`.** Aquele é o endpoint da tela **Utilização
> VPS** do painel SaaS, protegido por sessão (`isAuth + isSuper`), com outro
> contrato e consultas mais caras (incluindo abertura de conexões Redis novas).
> Ele continua existindo e não foi alterado.

### Autenticação

O endpoint usa um token próprio, definido no `.env` do backend em
`MONITOR_STATUS_TOKEN`. Ele não usa sessão, cookie nem o Bearer Token comum da
API do Whazing.

Envie o token por **um** destes cabeçalhos:

```text
X-Monitor-Token: SEU_TOKEN
```

ou:

```text
Authorization: Bearer SEU_TOKEN
```

Também é aceito o token cru em `Authorization: SEU_TOKEN`, sem o prefixo
`Bearer`, para clientes que não usam esse prefixo.

Regras confirmadas no código:

- Se `X-Monitor-Token` for enviado, ele tem prioridade sobre `Authorization`.
- O token é comparado com o valor de `MONITOR_STATUS_TOKEN` depois de remover
  espaços nas pontas.
- O token configurado precisa ter **pelo menos 24 caracteres**. Se a variável
  não existir ou for menor que isso, o endpoint responde `503`.
- Token ausente e token errado devolvem exatamente a mesma resposta. Nada
  revela se existe credencial válida na instalação.
- A comparação é em tempo constante (SHA-256 e `timingSafeEqual`).
- O token nunca aparece na resposta, no log nem em mensagem de erro.
- O cabeçalho `Accept: application/json` é opcional e recomendado.

### Exemplo de requisição

```bash
curl -i \
  -H "X-Monitor-Token: SEU_TOKEN" \
  -H "Accept: application/json" \
  "https://api.suaempresa.com.br/monitor/status"
```

Com `Authorization`:

```bash
curl -s \
  -H "Authorization: Bearer SEU_TOKEN" \
  "https://api.suaempresa.com.br/monitor/status"
```

### Exemplo de resposta (200)

Os valores abaixo são ilustrativos. O endpoint não devolve nome de cliente,
contato, conteúdo de mensagem nem token.

```json
{
  "collectedAt": "2026-12-28T14:03:11.482Z",
  "collectionMs": 38,
  "collection": {
    "minIntervalSeconds": 300,
    "cached": false,
    "cacheAgeSeconds": 0,
    "nextCollectionAt": "2026-12-28T14:08:11.482Z"
  },
  "app": {
    "version": {
      "state": "available",
      "current": "3.2.4",
      "latest": "3.2.5",
      "outdated": true
    }
  },
  "system": {
    "hostname": "vps-cliente-01",
    "platform": "linux",
    "cpuCount": 4,
    "uptimeSeconds": 1842390,
    "processUptimeSeconds": 73122,
    "memory": { "state": "available", "totalMb": 16384, "freeMb": 3920, "usedPercent": 76.07 },
    "process": {
      "state": "available",
      "rssMb": 912.4,
      "heapUsedMb": 488.1,
      "heapTotalMb": 611,
      "externalMb": 31.2,
      "activeHandles": 120
    },
    "disk": { "state": "available", "totalGb": 200, "freeGb": 41.3, "usedPercent": 79.35 },
    "loadAverage": { "state": "available", "1m": 1.42, "5m": 1.31, "15m": 1.18 },
    "cpu": {
      "state": "available",
      "method": "delta de os.cpus() entre coletas (não bloqueante)",
      "sampleWindowSeconds": 601,
      "usedPercent": 23.8
    },
    "eventLoop": {
      "state": "available",
      "p99Ms": 41.2,
      "meanMs": 2.1,
      "windowSeconds": 60,
      "note": "janela aproximada: o histograma é zerado pelo monitor interno a cada 60s"
    }
  },
  "usage": {
    "state": "available",
    "usersOnline": 37,
    "channelsTotal": 15,
    "channelsConnected": 12,
    "socketClients": 64,
    "webchatClients": 3,
    "telegramSessions": 0
  },
  "database": {
    "state": "available",
    "latencyMs": 2,
    "pool": { "size": 20, "available": 18, "using": 2, "waiting": 0 }
  },
  "redis": {
    "state": "available",
    "latencyMs": 1,
    "version": "7.2.4",
    "uptimeSeconds": 1840022,
    "connectedClients": 41,
    "usedMemoryHuman": "148.22M"
  },
  "queues": {
    "state": "available",
    "cacheAgeSeconds": 42,
    "queues": 31,
    "totals": { "waiting": 3, "active": 1, "failed": 17, "delayed": 120 },
    "topFailed": [{ "name": "SendMessageAPI", "failed": 14 }]
  },
  "counters": {
    "state": "available",
    "failedLogins24h": 6,
    "pendingMediaUploads": 0,
    "pendingMediaDeletions": 2
  },
  "integrations": {
    "wuzapi": {
      "state": "available",
      "latencyMs": 88,
      "health": "ok",
      "version": "1.0.35",
      "latest": "1.0.36",
      "outdated": true,
      "uptime": "94h8m45.195880542s",
      "uptimeSeconds": 338925,
      "totalUsers": 10,
      "connectedUsers": 9,
      "loggedInUsers": 7,
      "activeConnections": 2,
      "goroutines": 19,
      "memoryAllocMb": 3,
      "memorySysMb": 22,
      "memoryTotalAllocMb": 36,
      "gcCount": 2826,
      "rabbitEnabled": true,
      "inflightDeliveries": 1,
      "outboxPending": 140,
      "outboxOldestAgeSeconds": 2400,
      "delivery": { "webhook_sent": 900, "webhook_failed": 3, "dlq_disk": 2, "dlq_rabbit": 0, "event_queue_spilled": 5 }
    },
    "wacalls": {
      "state": "available",
      "latencyMs": 55,
      "health": "ok",
      "version": "1.2.0",
      "uptime": "12h0m0s",
      "uptimeSeconds": 43200,
      "health_counters": {},
      "sessions": { "total": 6, "paired": 4, "byState": { "connected": 4, "disconnected": 2 } }
    },
    "plus": {
      "state": "available",
      "latencyMs": 310,
      "version": "2.9.0",
      "buildRevision": "abc123",
      "buildDate": "2026-11-02",
      "info": "Server health check completed",
      "serverStatus": "running",
      "databaseStatus": null,
      "databaseError": null,
      "dc": "sa-east",
      "node": "node-7",
      "sharedServer": false,
      "observedAt": "2026-12-28T14:02:00Z",
      "lastCheck": "2026-12-28T14:02:00Z",
      "instances": {
        "total": 40,
        "connected": 30,
        "disconnected": 2,
        "reconnecting": 5,
        "connecting": 1,
        "queuedReconnect": 2,
        "hibernated": 0,
        "other": 0
      },
      "reconnectingOldest": "2026-12-28T13:00:00Z",
      "checkedInstance": {
        "id": "exemplo-de-id",
        "isHealthy": true,
        "connectionStatus": "connected",
        "message": "Instance is healthy"
      },
      "apiUsage": {
        "since": "2026-12-27T19:00:00Z",
        "instancesV1": 12,
        "instancesV2": 28,
        "webhooksV1": 9,
        "webhooksV2": 31
      }
    }
  },
  "alerts": [
    { "severity": "warning", "category": "disk", "message": "Uso de disco em 79.35%" }
  ]
}
```

Cabeçalhos da resposta: `Content-Type: application/json` e
`Cache-Control: no-store`. O `no-store` impede que um proxy guarde a resposta e
falseie o histórico do coletor.

### Significado dos blocos e estados

Os blocos opcionais trazem `state` com um destes valores:

| `state` | Significado |
|---|---|
| `available` | Dado coletado com sucesso |
| `unavailable` | Estava habilitado ou configurado, mas a coleta falhou ou estourou o tempo |
| `not_configured` | Falta configuração (URL, token etc.) |
| `disabled` | Recurso desligado nesta instalação. Nenhuma chamada é feita |
| `shared` | Usado só no bloco `plus`: servidor compartilhado, contagem de instâncias omitida |

Quando `state` não é `available`, os valores daquele bloco vêm `null` e pode
aparecer uma `reason` curta, sem segredo.

| Bloco | O que contém |
|---|---|
| `collectedAt` | Data e hora ISO 8601 do início da medição original |
| `collectionMs` | Quanto tempo a coleta levou, em milissegundos |
| `collection` | Cadência: intervalo mínimo entre medições, se a resposta veio do cache, idade do cache e quando a próxima medição será feita |
| `app.version` | Versão atual do Whazing, versão mais recente conhecida e se está desatualizada |
| `system` | Dados do servidor e do processo do backend (memória, disco, CPU, load, uptime, event loop) |
| `usage` | Usuários online, canais, conexões do painel e do webchat, sessões do Telegram |
| `database` | Estado e latência do banco e dados do pool de conexões |
| `redis` | Estado, latência, versão, uptime, clientes e memória do Redis |
| `queues` | Estado, idade do cache das filas, quantidade de filas, totais por estado e principais filas com falha |
| `counters` | Logins recusados nas últimas 24 horas, uploads e exclusões de mídia pendentes |
| `integrations` | Blocos `wuzapi`, `wacalls` e `plus` |
| `alerts` | Lista de avisos da própria instalação, cada um com `severity`, `category` e `message` |

Severidades possíveis em `alerts`: `warning`, `critical` e `high`.

### Respostas de erro

O formato de erro do backend é `{"error": "mensagem", "code": "CÓDIGO"}`.

| Situação | HTTP | Corpo |
|---|---|---|
| `MONITOR_STATUS_TOKEN` ausente ou com menos de 24 caracteres | 503 | `{"error":"Endpoint de monitoramento desabilitado nesta instalação.","code":"ERR_MONITOR_STATUS_DISABLED"}` |
| Token ausente ou incorreto | 401 | `{"error":"Não autorizado.","code":"ERR_MONITOR_STATUS_UNAUTHORIZED"}` |
| Erro interno não tratado | 500 | `{"error":"Internal server error"}` |

O que cada erro significa:

- **503:** o recurso não está habilitado nesta instalação. Não adianta tentar
  outro token. Configure `MONITOR_STATUS_TOKEN` com 24 caracteres ou mais e
  reinicie o backend.
- **401:** falta token ou o token não bate com o `MONITOR_STATUS_TOKEN` do
  backend. Confira se copiou o token inteiro e se está usando a instalação
  certa.
- **500:** erro inesperado no backend. Verifique os logs da instalação.

> **A confirmar:** em uma instalação com versão antiga do Whazing, que ainda
> não tem a rota `/monitor/status`, o projeto não define um corpo de erro
> próprio. O Express costuma responder 404 com uma página padrão. Trate
> qualquer resposta que não seja 200 como falha e confira a versão do Whazing.

### Limitações e requisitos de uso

- **Cache de resposta:** a medição é refeita no máximo a cada
  `collection.minIntervalSeconds` (padrão 300 segundos). Dentro dessa janela,
  o endpoint devolve a resposta anterior com `collection.cached: true` e o mesmo
  `collectedAt`. Leia `minIntervalSeconds` da resposta; ele pode ser diferente
  por instalação.
- **`nextCollectionAt`:** é sempre `collectedAt + minIntervalSeconds`. Com
  `cached: true`, o `collectedAt` é o da medição original.
- **CPU:** `system.cpu.usedPercent` é a média da janela entre duas coletas. A
  primeira coleta depois de reiniciar o backend devolve `state: "unavailable"`
  com o motivo `primeira coleta — sem janela anterior para comparar`.
- **Filas:** o resultado das filas é reaproveitado por até 120 segundos. O
  campo `cacheAgeSeconds` mostra a idade desse dado.
- **Escopo dos dados:** só números agregados do servidor. Não traz nome de
  cliente, contato, conteúdo de mensagem, dado pessoal, tamanho do banco nem
  leitura de arquivos de log. Não há recorte por empresa.
- **Tempos limites internos:** 2 segundos nos testes de integração, 2,5
  segundos no servidor Plus, 2,5 segundos nos blocos locais e 3 segundos na
  consulta de versão. Um bloco que falha vira `state: "unavailable"` e não
  derruba a resposta.
- **Orçamento de 3 segundos:** acima disso o backend registra um aviso no log
  com `collectionMs`.
- **Servidor Plus compartilhado:** quando o servidor Plus é compartilhado entre
  várias empresas, o bloco `plus` vem reduzido: em vez de `instances`, traz
  `state: "shared"` e o campo `channels`, contado no banco local desta
  instalação.
- **CORS:** o backend usa CORS restrito à origem do frontend configurado. Para
  chamar o endpoint de um sistema externo, prefira uma chamada de servidor para
  servidor. Chamada feita diretamente pelo navegador de outro site pode ser
  bloqueada pelo CORS. A configuração exata depende da variável de origem do
  backend; confirme no seu ambiente.
- **Sem limite de taxa próprio no código:** não encontrei limitador de
  requisições específico para `/monitor/status` no código do backend. Se a sua
  instalação usa proxy reverso, verifique se há limite configurado nele.
- **Token por instalação:** use um token diferente em cada instalação e nunca o
  reaproveite de outro serviço.
- **HTTPS:** use um certificado TLS válido. O Monitor recusa certificado
  autoassinado. O endpoint em si não exige HTTPS no código, mas envie o token
  somente por HTTPS para não expor o segredo na rede.

### Pontos a confirmar no projeto

- `MONITOR_STATUS_TOKEN` não aparece no `backend/.env.example`. Confirme se
  isso é intencional ou se o exemplo precisa ser atualizado.
- O corpo de erro para instalações antigas sem a rota (404) não é definido pelo
  código do projeto.
- Limites de taxa e cabeçalhos adicionais podem existir no proxy reverso de
  cada instalação; eles não estão no código do backend.

---

## Problemas de coleta e do endpoint

As mensagens abaixo aparecem em **Falhas recentes**, no painel do Monitor, ou
como resposta de erro do endpoint.

| Mensagem ou situação | O que significa | O que fazer |
|---|---|---|
| `O endereço "..." não foi encontrado no DNS. Confira a URL cadastrada.` | O domínio da URL não existe ou está errado | Confira a URL cadastrada no Monitor |
| `Conexão recusada por "...". Confira a porta e se a API está no ar.` | O endereço existe, mas nada responde naquela porta | Veja se o backend do Whazing está no ar e se a porta está correta |
| `A conexão com "..." caiu no meio da resposta.` | A conexão foi interrompida | Tente de novo. Se repetir, verifique a rede e o servidor |
| `Certificado TLS de "..." recusado (...)` ou `certificado TLS autoassinado, que não é aceito` | O certificado HTTPS da instalação não é válido | Use um certificado TLS válido na instalação |
| `Token recusado pela instalação.` | Resposta HTTP 401 ou 403. O token cadastrado não é igual ao `MONITOR_STATUS_TOKEN` do backend | Confira o token nos dois lados. Se precisar, gere um novo e atualize os dois |
| `Endpoint de monitoramento desabilitado na instalação (sem MONITOR_STATUS_TOKEN).` | Resposta HTTP 503. Falta o `MONITOR_STATUS_TOKEN` no backend, ele tem menos de 24 caracteres, ou o backend não foi reiniciado | Configure a variável e reinicie o backend |
| `Endpoint /monitor/status não existe nesta instalação (versão antiga?).` | Resposta HTTP 404 | Atualize o Whazing dessa instalação |
| `A instalação não respondeu a tempo.` | A coleta passou de `MONITOR_COLLECT_TIMEOUT_MS` (padrão 10 segundos) | O servidor pode estar sobrecarregado ou a rede lenta. Se repetir sempre, investigue o servidor |
| `A instalação respondeu HTTP <número>.` | Outro código HTTP de erro | Verifique o log do backend da instalação e o proxy reverso |
| `Falha de rede com "..." (CÓDIGO).` | Outro erro de rede | Pesquise o código ou peça ajuda com a mensagem completa |
| `Resposta sem o formato esperado de /monitor/status.` | A resposta veio 200, mas não é JSON do endpoint (falta `collectedAt`) | A URL provavelmente aponta para o painel em vez do backend, ou para outro sistema |
| `Coleta falhou: ...` com uma medição repetida | Não é falha: a instalação devolveu o cache | Espere o intervalo indicado (`minIntervalSeconds`) ou colete depois |
| `Sessão expirada ou inexistente.` | Sua sessão no painel venceu | Entre de novo |
| `Usuário ou senha inválidos.` | Login errado | Confira usuário e senha. Se necessário, redefina pela linha de comando, como mostra o guia de instalação |

### O e-mail de alerta não chega

1. Abra a aba **Configuração** e confira servidor, porta, TLS, usuário,
   remetente e destinatários.
2. Clique em **Testar envio**. Se falhar, a tela mostra a mensagem real do
   servidor SMTP.
3. Veja a aba **Alertas**, seção **Envios**. Envios com falha aparecem com o
   motivo.
4. Confira se a regra está ligada, se o número de **coletas seguidas** já foi
   atingido e se o **intervalo entre avisos** já passou.
5. Gmail e Outlook exigem senha de aplicativo. A senha normal da conta não
   funciona.

### Os dados não atualizam

1. Confira o intervalo configurado na aba **Instalações** e o campo `vale X
   min`. O Monitor pode estar respeitando um intervalo maior.
2. Clique em **Coletar agora**. Se aparecer a mensagem de medição repetida, a
   instalação ainda está no cache dela. Espere `nextCollectionAt` e tente de
   novo.
3. Teste o endpoint diretamente com `curl`, como mostrado em
   [Como verificar que os dados estão sendo recebidos](#como-verificar-que-os-dados-estão-sendo-recebidos).
4. Veja os logs do Monitor e as **Falhas recentes**.

---

## Perguntas frequentes

**O Monitor deixa meus servidores mais lentos?**
Não. Ele faz uma pergunta a cada 10 minutos por padrão. A própria instalação
também guarda a resposta por um tempo mínimo (padrão 5 minutos) e a medição é
feita com consultas rápidas. Os blocos têm tempos limite e um bloco que falha
não derruba a resposta.

**Ele consegue ver mensagens dos meus clientes?**
Não. A resposta traz apenas números do servidor: memória, disco, quantidade de
usuários online, quantidade de canais, estados de integrações. Nenhum nome,
telefone, e-mail ou conteúdo de mensagem.

**Quanto espaço o histórico ocupa?**
Pouco. Uma instalação coletada a cada 10 minutos gera cerca de 4.300 registros
por mês. O Monitor apaga sozinho o que passar de 90 dias.

**O que acontece se eu pedir a coleta duas vezes seguidas?**
A segunda devolve a mesma medição da instalação, e o Monitor avisa isso na
tela. Nada novo é gravado. É esperado: a instalação não refaz a medição a cada
pedido.

**Por que o Monitor não mostra a quantidade de instâncias do servidor Plus?**
Porque esse servidor costuma ser compartilhado entre várias empresas. O número
total de instâncias é a soma de todos os clientes, não dos seus canais. Nesse
caso o Monitor mostra a versão e a situação do servidor, e no lugar das
instâncias mostra os canais cadastrados nesta instalação. Se você usa servidor
Plus próprio, com URL e token de administrador preenchidos por você, aparecem
as instâncias por estado, nó e datacenter.

**Posso monitorar quantas instalações?**
Não há limite fixo no código. O Monitor coleta 4 por vez por padrão
(`MONITOR_MAX_CONCURRENCY`).

**O "Coletas OK" é o uptime do meu servidor?**
Não. É o percentual de perguntas que receberam resposta na janela. Se o
servidor caiu e voltou entre duas coletas, isso não aparece.

**Preciso do Monitor para usar o endpoint?**
Não. O endpoint `GET /monitor/status` existe na instalação do Whazing e pode ser
chamado por qualquer sistema com o token correto. O Monitor é um cliente pronto
desse endpoint.

**Posso usar a demonstração para testes reais?**
Não. A demonstração é pública e só serve para conhecer o painel. Não coloque
dados reais nela nem reutilize o usuário e a senha em uma instalação própria.

---

## Referência técnica

- Guia de instalação e operação: [MONITOR_INSTALACAO.md](./monitor-instalacao.md)
- Código do monitor e operação do serviço: `monitor/README.md`
- Código do endpoint no backend:
  `backend/src/routes/monitorStatusRoutes.ts`,
  `backend/src/middleware/monitorTokenAuth.ts`,
  `backend/src/controllers/MonitorStatusController.ts` e
  `backend/src/services/MonitorServices/CollectMonitorStatusService.ts`
- Testes automatizados do endpoint no repositório:
  `backend/src/__tests__/unit/MonitorStatus/`
- O mesmo resumo do endpoint aparece no painel do Whazing, em
  **Empresas → API → Status para monitoramento**, conforme o código do
  `frontendv3` do repositório.
