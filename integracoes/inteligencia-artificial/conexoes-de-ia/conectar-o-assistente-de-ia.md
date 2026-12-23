# Conectar o assistente de IA

Esta página explica como ligar o programa de IA que você usa no computador à sua conexão de **Conexões de IA**.

**Onde acessar:**

**Automação e Integrações → Conexões de IA**

***

## 🔗 Endereço e chave

A tela **Guias de conexão** monta o endereço a partir da sua instalação e mostra:

* **Endereço do servidor MCP:** `https://<endereço da sua instalação>/v1/mcp`
* **Cabeçalho de autenticação:** `Authorization: Bearer SUA_CHAVE`

Regras importantes:

* A chave vai **somente no cabeçalho `Authorization`**. Nunca coloque a chave no endereço.
* A chave começa com `wzmcp_`.
* A chave aparece **uma única vez**: quando você cria a conexão ou quando usa **Gerar chave nova**.
* No guia aberto **fora** desse momento, o trecho vem com o marcador `COLE_SUA_CHAVE_AQUI`. Troque pelo valor real da sua chave.
* No guia aberto logo depois de criar a chave ou de gerar chave nova, o trecho já vem com a chave preenchida: *"Este trecho já vem com a sua chave. Cole direto no programa e não compartilhe com ninguém."*
* O guia tem os botões **Copiar configuração** e **Copiar só o endereço**.

> ⚠️ Guarde a chave num gerenciador de senhas ou em outro lugar seguro. Nunca cole a chave numa conversa com a IA nem a envie por mensagem.

***

## 📖 Como abrir o guia

1. Clique em **Guias de conexão** no topo da tela, ou em **Ver guia de conexão** no card de uma conexão.
2. No campo **Assistente de IA**, escolha o programa que você usa:
   * **Claude Code (linha de comando)**
   * **opencode (terminal)**
   * **Cursor**
   * **Visual Studio Code com Copilot**
   * **Claude para computador**
3. Veja o **Trecho de configuração** e use **Copiar configuração** (ou **Copiar só o endereço**).
4. Siga os passos mostrados em **Como configurar** e **Como testar se funcionou**.

> 💡 O próprio guia avisa: *"O nome exato dos menus pode mudar conforme a versão do programa. Se algo estiver com outro nome, procure a opção equivalente."*

O guia traz ainda três seções recolhidas:

* **Antes de começar**
* **Erros comuns**
* **Como mudar as permissões ou desconectar**

***

## ✅ Antes de começar

O checklist do guia recomenda:

1. Tenha uma **conexão de IA criada** na tela, com as ferramentas que você quer liberar já ligadas.
2. Tenha a **chave de conexão em mãos**. Ela aparece uma única vez, quando você cria a conexão ou gera uma chave nova.
3. Guarde a chave num lugar seguro. Nunca cole a chave numa conversa com a IA nem a envie por mensagem.
4. Confira se o canal está conectado, usando o botão **Testar conexão** na tela de Conexões de IA.

***

## 🧭 Configuração por assistente de IA

### 🤖 Claude Code (linha de comando)

O trecho é um comando. Modelo:

```bash
claude mcp add --transport http atendimento https://<endereço da sua instalação>/v1/mcp --header "Authorization: Bearer SUA_CHAVE"
```

Passos mostrados pelo guia:

1. Abra o terminal na pasta do seu projeto.
2. Copie o comando e troque `COLE_SUA_CHAVE_AQUI` pela sua chave.
3. Cole o comando no terminal e pressione Enter.
4. O programa confirma que o servidor foi adicionado.

Como testar:

1. Rode o comando `claude mcp list`.
2. O servidor **atendimento** deve aparecer na lista como conectado.
3. Peça ao assistente para listar as etiquetas da empresa. Se vier a lista, está funcionando.
4. Peça algo que você não liberou. Ele deve dizer que não tem essa ferramenta disponível.

### 💻 opencode (terminal)

O trecho é um arquivo de configuração com o servidor remoto e `oauth: false`. Modelo:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "atendimento": {
        "type": "remote",
        "url": "https://<endereço da sua instalação>/v1/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer SUA_CHAVE"
        }
      }
    }
  }
}
```

Passos mostrados pelo guia:

1. Abra o terminal na pasta do seu projeto.
2. Copie a configuração e cole no arquivo `opencode.jsonc` do projeto (ou no da sua conta). Se o arquivo já tiver outros servidores, acrescente o seu dentro do bloco que já existe.
3. O campo `oauth` precisa ficar como `false`: é isso que faz o programa usar a chave em vez de pedir login.
4. Salve o arquivo e abra o opencode de novo.

Como testar:

1. Rode o comando `opencode mcp list`.
2. O servidor **atendimento** deve aparecer como conectado.
3. Peça ao assistente para listar as etiquetas da empresa. Se vier a lista, está funcionando.
4. Peça algo que você não liberou. Ele deve dizer que não tem essa ferramenta disponível.

### 🖱️ Cursor

O trecho é um arquivo `mcp.json` no formato `mcpServers`. Modelo:

```json
{
  "mcpServers": {
    "atendimento": {
      "url": "https://<endereço da sua instalação>/v1/mcp",
      "headers": {
        "Authorization": "Bearer SUA_CHAVE"
      }
    }
  }
}
```

Passos mostrados pelo guia:

1. Abra as configurações do programa e procure a seção de servidores MCP.
2. Escolha a opção de editar o arquivo de configuração (costuma se chamar `mcp.json`).
3. Cole o trecho no arquivo, trocando `COLE_SUA_CHAVE_AQUI` pela sua chave. Se o arquivo já tiver outros servidores, acrescente o seu dentro do bloco que já existe.
4. Salve o arquivo e reinicie o programa.

Como testar:

1. Abra uma conversa nova no programa e confira se o servidor aparece como conectado na lista de ferramentas.
2. Peça ao assistente para listar as etiquetas da empresa. Se vier a lista, está funcionando.
3. Peça algo que você não liberou. Ele deve dizer que não tem essa ferramenta disponível.
4. Se alguma coisa falhar, volte à tela de Conexões de IA e use o botão **Testar conexão** para ver o diagnóstico.

### 🧑‍💻 Visual Studio Code com Copilot

O trecho também é um `mcpServers` no formato JSON, igual ao do Cursor.

Passos mostrados pelo guia:

1. Abra a paleta de comandos e procure pelo comando de adicionar servidor MCP.
2. Escolha a opção de servidor por endereço na internet (HTTP).
3. Informe o endereço do servidor mostrado acima.
4. Quando pedir cabeçalhos, informe `Authorization` com o valor `Bearer`, seguido de um espaço e a sua chave.
5. Se preferir editar o arquivo direto, cole o trecho no `mcp.json` e salve.
6. Reinicie o programa.

Como testar: os mesmos passos do teste comum (conversa nova, listar etiquetas, pedir algo não liberado e usar **Testar conexão** se falhar).

### 🖥️ Claude para computador

No Claude para computador, o guia usa uma **ponte** (`mcp-remote`). O trecho configura o comando `npx` com o endereço e o cabeçalho de autorização:

```json
{
  "mcpServers": {
    "atendimento": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://<endereço da sua instalação>/v1/mcp",
        "--header",
        "Authorization: Bearer SUA_CHAVE"
      ]
    }
  }
}
```

Passos mostrados pelo guia:

1. Instale o **Node.js** no computador, se ainda não tiver. Baixe no site oficial `nodejs.org` e siga o instalador.
2. Abra as configurações do programa e procure a opção de editar a configuração de desenvolvedor, que abre o arquivo `claude_desktop_config.json`.
3. Cole o trecho no arquivo, trocando `COLE_SUA_CHAVE_AQUI` pela sua chave. Se o arquivo já tiver outros servidores, acrescente o seu dentro do bloco que já existe.
4. Salve o arquivo e feche o programa por completo.
5. Abra o programa de novo. Na primeira vez a ponte é baixada automaticamente e isso pode levar alguns instantes.

Como testar: os mesmos passos do teste comum.

> 💡 O guia nomeia o servidor como **atendimento** em todos os trechos.

***

## 🧪 Como testar se funcionou

Além do botão **Testar conexão** da tela, teste pelo próprio assistente:

1. Abra uma conversa nova no programa e confira se o servidor aparece como conectado na lista de ferramentas.
2. Peça ao assistente para listar as etiquetas da empresa. Se vier a lista, está funcionando.
3. Peça algo que você **não liberou**. Ele deve dizer que não tem essa ferramenta disponível.
4. Se você liberou uma ferramenta de alto impacto com confirmação, o assistente deve mostrar um resumo e esperar sua aprovação antes de executar.

***

## 🛠️ Erros comuns

| Sintoma | O que fazer |
| --- | --- |
| Programa diz que a chave é inválida ou que o acesso foi recusado | Confira se colou a chave inteira, sem espaço sobrando no começo ou no fim, e se o valor está no formato `Bearer` + espaço + chave. Se gerou uma chave nova depois de configurar, a anterior parou de funcionar: atualize a configuração. Se a conexão foi desligada ou removida na tela, nenhuma chave funciona |
| Conecta, mas o assistente não encontra nenhuma ferramenta | Provavelmente nenhuma ferramenta está ligada nesta conexão. Volte à tela, edite as permissões e ligue pelo menos as consultas que o assistente precisa |
| O assistente diz que a conexão está em modo somente leitura | A ferramenta pedida altera dados, e o nível de acesso está em **Somente leitura**. Edite a conexão, mude para **Leitura e alterações autorizadas** e ligue a ferramenta específica |
| O assistente mostra um resumo e não executa a operação | Isso é o esperado em operações de alto impacto: a confirmação está ligada. Leia o resumo e, se estiver certo, peça para ele confirmar. Se preferir que não peça, desligue a confirmação na conexão — ciente de que ele passará a executar direto |
| Mensagem não sai ou aparece erro de envio | O canal pode estar desconectado. Use o botão **Testar conexão** na tela: ele diz se o canal está conectado e pronto para enviar |
| Aparece aviso de excesso de chamadas | Há um limite de chamadas por minuto em cada conexão, para proteger o sistema. Aguarde um minuto e tente de novo. Se acontecer sempre, o assistente pode estar repetindo a mesma consulta em laço |

***

## 🔐 Como mudar as permissões ou desconectar

O guia mostra quatro formas de controle:

* **Mudar o que a IA pode fazer:** volte às conexões, clique em **Editar permissões** e ligue ou desligue as ferramentas. Vale na chamada seguinte, sem precisar reconfigurar o programa.
* **Suspender o acesso por um tempo:** desligue o botão **Permitir acesso do assistente**. A chave para de funcionar na hora e a configuração fica guardada.
* **Trocar a chave sem perder a configuração:** use **Gerar chave nova**. A chave anterior para de valer imediatamente.
* **Encerrar de vez:** use **Remover conexão**. A conexão e a chave são apagadas e não há como desfazer.

> 💡 Depois de desligar ou remover, apague também a chave do arquivo de configuração do programa, para não deixar credencial antiga por lá.

***

## ❓ Dúvidas rápidas

**Onde pego a chave?**
Ela aparece na janela **Sua chave de conexão**, logo depois de criar a conexão ou de usar **Gerar chave nova**. Depois disso não é mostrada de novo.

**Posso usar a mesma conexão em mais de um programa de IA?**
A conexão tem uma chave e um conjunto de permissões. Se você configurar a mesma chave em mais de um programa, todos usam as mesmas permissões e o mesmo alcance.

**Troquei o canal na configuração do programa, posso usar outro?**
A conexão pertence ao canal escolhido na criação. Para usar outro canal, crie uma conexão nova e use a chave dela.

**Preciso instalar algo?**
Depende do programa. O guia do **Claude para computador** pede para instalar o Node.js e baixa a ponte `mcp-remote` na primeira vez. Os outros usam o endereço HTTP diretamente.
