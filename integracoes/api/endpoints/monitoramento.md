---
icon: activity
---

# API de Monitoramento — `GET /monitor/status`

O Whazing tem um endpoint de leitura que devolve números de saúde da instalação:
memória, disco, CPU, banco, Redis, filas, canais e integrações.

Use este endpoint para criar o seu próprio sistema de monitoramento, painel,
alerta ou coleta de histórico. Ele não altera nada na instalação e não precisa
de nenhum programa extra no servidor.

---

## Onde fica e como habilitar

No backend do Whazing, adicione a variável abaixo ao arquivo `.env`:

```text
MONITOR_STATUS_TOKEN=cole-aqui-o-token-gerado
```

Gere o valor com:

```bash
openssl rand -hex 32
```

Depois, reinicie o backend para a variável valer. Regras confirmadas no
código:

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

Isso define de quanto em quanto tempo a instalação **refaz** a medição. O
padrão é 300 segundos (5 minutos). O piso aceito é 60 segundos. Veja a seção
**Limitações e requisitos de uso** abaixo.

No painel do Whazing, a seção **Empresas → API → Status para monitoramento**
mostra o endereço do endpoint, os comandos para criar o token e um exemplo de
teste.

---

## Método e caminho completo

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

---

## Autenticação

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

---

## Exemplos de requisição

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

---

## Exemplo de resposta (200)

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

---

## Significado dos blocos e estados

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

---

## Respostas de erro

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

---

## Limitações e requisitos de uso

- **Cache de resposta:** a medição é refeita no máximo a cada
  `collection.minIntervalSeconds` (padrão 300 segundos). Dentro dessa janela,
  o endpoint devolve a resposta anterior com `collection.cached: true` e o mesmo
  `collectedAt`. Leia `minIntervalSeconds` da resposta; ele pode ser diferente
  por instalação.
- **`nextCollectionAt`:** é sempre `collectedAt + minIntervalSeconds`. Com
  `cached: true`, o `collectedAt` é o da medição original.
- **CPU:** `system.cpu.usedPercent` é a média da janela entre duas medições. A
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
- **Sem limite de taxa próprio no código:** não há limitador de requisições
  específico para `/monitor/status` no código do backend. Se a sua instalação
  usa proxy reverso, verifique se há limite configurado nele.
- **Token por instalação:** use um token diferente em cada instalação e nunca o
  reaproveite de outro serviço.
- **HTTPS:** use um certificado TLS válido e envie o token somente por HTTPS
  para não expor o segredo na rede.
