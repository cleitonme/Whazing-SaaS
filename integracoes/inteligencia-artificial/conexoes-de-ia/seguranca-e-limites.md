# Segurança, limites e auditoria

O módulo **Conexões de IA** foi feito para dar acesso controlado ao assistente de IA. Esta página reúne as proteções, os limites e os detalhes técnicos confirmados no código.

***

## 🛡️ Camadas de proteção

### 1. Só o administrador gerencia conexões

* A tela **Conexões de IA** é exclusiva do perfil **Admin**.
* O sistema também exige perfil administrador no servidor para listar, criar, editar, testar, gerar chave nova e remover conexões.

### 2. A conexão nasce fechada

Toda conexão nova começa:

* em **Somente leitura**;
* com **nenhuma ferramenta ligada**;
* com o **alcance mais restritivo**: só o canal da conexão, situações **Aguardando** e **Em atendimento**, sem arquivados.

Nada funciona até o administrador liberar.

### 3. Nível de acesso

No modo **Somente leitura**, qualquer ferramenta de alteração é bloqueada — mesmo que esteja marcada na lista. O assistente recebe uma recusa explicando que a conexão está em modo somente leitura.

### 4. Só o que está ligado existe para a IA

A lista de ferramentas que o assistente recebe contém **somente** as ferramentas ligadas e permitidas pelo nível de acesso. Ferramenta desligada não é descrita nem executável.

### 5. Alto impacto pede autorização

Para ligar uma ferramenta de alto impacto, o administrador precisa ler o que a operação afeta e marcar o aceite. O atalho **Ligar tudo** também exige um aceite próprio.

### 6. Confirmação por operação

Com **Pedir confirmação antes de cada alteração de alto impacto** ligado (padrão), a IA:

1. chama a ferramenta e recebe um **resumo da confirmação**: operação, o que vai acontecer, o que isso afeta, dados informados e como confirmar;
2. mostra esse resumo para a pessoa;
3. só depois da aprovação chama a ferramenta de novo com a confirmação `confirmar: true`.

Se a confirmação estiver desligada, a operação é executada direto. A tela avisa em vermelho quando isso acontece com ferramentas de alto impacto ligadas.

### 7. Alcance da consulta não vaza

O alcance da consulta de atendimentos foi montado para **negar por padrão**:

* valor estranho ou inválido cai no modo mais restritivo, nunca em "todos";
* **canais privados ficam de fora sempre**, inclusive o canal da própria conexão;
* canal apagado e fila desativada saem do alcance automaticamente na chamada seguinte;
* a IA pode **estreitar** o pedido (filtrar menos canais, filas ou situações), mas nunca ampliar além do que o administrador autorizou; o que estiver fora é descartado;
* **atendimentos arquivados** só entram se o administrador ligar a opção — a IA não consegue incluí-los;
* o resumo de diagnóstico mostra o alcance real, com nomes de canais e filas, sem conteúdo de conversa.

### 8. Escrita só pelo canal da conexão

Enviar mensagem e transferir atendimento acontecem **apenas pelo canal escolhido na criação da conexão**. O canal não pode ser trocado na edição: para usar outro canal, é necessário criar outra conexão.

### 9. Chave protegida

* A chave é um código opaco que começa com `wzmcp_`. Ela não carrega dados dentro de si: serve apenas para localizar a conexão.
* O sistema grava apenas um **hash** da chave. Uma cópia do banco não devolve a chave de ninguém.
* A chave completa aparece **uma única vez**: na criação da conexão e ao gerar chave nova.
* A lista mostra só o **prefixo** (`wzmcp_` + alguns caracteres), para você reconhecer qual é qual.
* A chave vai **apenas no cabeçalho `Authorization: Bearer`**, nunca no endereço.
* **Gerar chave nova** invalida a chave anterior na requisição seguinte.
* Desligar **Permitir acesso do assistente** ou **remover a conexão** invalida a chave na hora.
* Tentativas com chave inválida ou revogada são registradas como evento de segurança (sem gravar a chave em si).

### 10. Configuração de API por trás da conexão

A conexão usa uma configuração de API do canal. O sistema reaproveita a configuração ativa do mesmo canal ou cria uma com o nome **Conexões de IA — nome do canal**. Se essa configuração for desativada ou removida, nenhuma ferramenta funciona e o card mostra o aviso.

### 11. Configurações da empresa com lista permitida

As ferramentas de configuração trabalham por **lista positiva**:

* só configurações declaradas no catálogo podem ser lidas ou alteradas;
* chave de API, token e senha **nunca saem** por essas ferramentas;
* a consulta de um canal não traz token, sessão, proxy, credencial de e-mail nem configuração da Meta;
* só configurações marcadas como alteráveis podem ser mudadas, e só com os valores aceitos;
* alterações ficam registradas na **Auditoria**, no nome do administrador que criou a conexão.

📖 Detalhes em [Configurações da empresa pela IA](configuracoes-da-empresa-pela-ia.md).

***

## 📏 Limites de uso

### Chamadas por minuto

* **Por conexão:** até **60 chamadas por minuto**. Acima disso, a resposta pede para tentar de novo em instantes.
* **Por IP:** até **240 chamadas por minuto** no endereço `/v1/mcp`, antes mesmo da autenticação.

### Chaves inválidas

Tentativas repetidas com chave inválida podem gerar **bloqueio temporário**:

* 20 falhas em 15 minutos para a mesma chave (identificada pelo hash), ou
* 30 falhas em 15 minutos pelo mesmo IP.

### Listagens

As ferramentas de listagem trazem **25 itens por padrão** e **no máximo 50**. A IA pode pedir menos, nunca mais.

### Tempo de resposta

Cada operação na API interna tem limite de **20 segundos**. Se passar disso, a operação é interrompida com aviso de tempo esgotado.

### Sem sessão

O servidor MCP é **sem estado**: não guarda sessão entre uma chamada e outra. Por isso, mudanças de permissão, de alcance ou de chave valem já na chamada seguinte — e o programa de IA só percebe a mudança quando faz a próxima chamada.

***

## 🔍 Detalhes técnicos

Para quem cuida da instalação ou precisa diagnosticar a integração:

| Item | Valor |
| --- | --- |
| **Endereço** | `https://<endereço da sua instalação>/v1/mcp` (um endereço único para todas as empresas) |
| **Tipo de servidor** | MCP sobre **Streamable HTTP**, sem sessão (stateless) |
| **Formato** | JSON-RPC 2.0; a resposta é `application/json` |
| **Autenticação** | Cabeçalho `Authorization: Bearer <chave>` |
| **Métodos atendidos** | `initialize`, `ping`, `tools/list`, `tools/call` |
| **Versões de protocolo aceitas** | `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26` |
| **Cabeçalho Accept** | Precisa aceitar `application/json` ou `*/*` (o padrão `application/json` atende) |
| **Encerrar sessão (DELETE)** | Respondido com 405, porque o servidor não usa sessão |
| **Origem (Origin)** | Clientes do próprio painel (endereço configurado do frontend/backend) são aceitos; navegador de outro endereço é recusado. Programas de linha de comando não enviam Origin e são aceitos |
| **Identificação da empresa** | Sai da chave de conexão, nunca do caminho da URL |
| **Validação de argumentos** | Antes de executar, o servidor confere campo obrigatório, tipo, faixa numérica e tamanho. Argumento não declarado é descartado |
| **Resposta** | Só os campos declarados pela ferramenta chegam à IA; erro de ferramenta volta dentro do resultado, com explicação |

> 💡 As operações das ferramentas chamam a API interna do Whazing com o token da configuração de API da conexão. Erros internos detalhados não são repassados à IA: ela recebe uma orientação em linguagem simples.

***

## 🧾 Auditoria

* As alterações feitas por **Alterar uma configuração da empresa** ficam registradas na **Auditoria**, vinculadas ao administrador que criou a conexão de IA e ligou a ferramenta.
* A resposta da alteração confirma que a mudança já vale para todos os atendentes e informa o nome da configuração, onde ela fica e de qual valor para qual valor mudou.
* Tentativas de chave inválida ou revogada no servidor MCP entram na trilha de eventos de segurança.

***

## ❓ Dúvidas rápidas

**Perdi a chave. Alguém consegue recuperar?**
Não. A chave completa não é gravada nem devolvida pela API. Gere uma chave nova.

**Se eu desligar o acesso, a chave continua valendo?**
Não. Ela para de funcionar na hora. A configuração fica guardada para você ligar de novo depois.

**A IA pode mudar o alcance para ver mais atendimentos?**
Não. O alcance é definido pelo administrador. Quando muito, a IA consegue filtrar para ver menos.

**Posso usar Conexões de IA em um navegador de outro site?**
Não. O servidor recusa uma origem de navegador que não seja o endereço do próprio painel. Os programas de IA de linha de comando e aplicativos de desktop não enviam essa informação e conectam normalmente.

**Onde acompanho o uso da chave?**
Cada card mostra o **Último uso** (ou **Nunca usada**) e a tela de **Testar conexão** mostra o alcance atual.
