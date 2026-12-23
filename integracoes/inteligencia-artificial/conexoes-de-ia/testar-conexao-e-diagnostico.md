# Testar a conexão e diagnóstico

O botão **Testar conexão** (ícone de estetoscópio) no card da conexão abre a janela **Diagnóstico da conexão**.

Ele confere a conexão com o que está **salvo** e mostra, em linguagem simples:

* se o canal está conectado e pronto para enviar mensagem;
* quantas ferramentas de consulta, de alteração e de alto impacto estão ligadas;
* o **alcance real** da consulta de atendimentos;
* avisos do que pode impedir o assistente de funcionar.

> 💡 O diagnóstico **não mostra a chave nem token nenhum**. Ele só executa leituras e informa o resultado.

***

## 🔎 O que a janela mostra

### 1. Situação do canal

A primeira frase diz o que foi encontrado:

| Mensagem | O que significa |
| --- | --- |
| *"O canal está conectado e pronto para enviar mensagem."* | O canal respondeu e está conectado |
| *"O canal respondeu, mas não está conectado. Mensagens não vão sair até reconectar."* | O canal existe, mas está desconectado |
| *"A configuração de API desta conexão está desativada ou foi removida. Enquanto isso, nenhuma ferramenta funciona."* | Sem a configuração de API interna, nenhuma ferramenta funciona |
| Mensagem de erro de comunicação | Não foi possível verificar o canal agora |

### 2. Resumo das ferramentas

Mostra a contagem:

> *"X ferramenta(s) de consulta, Y de alteração, sendo Z de alto impacto."*

### 3. Alcance da consulta de atendimentos

Este bloco aparece quando o diagnóstico consegue calcular o alcance e traz:

* **O resumo do alcance**, com os nomes dos canais e filas e as situações autorizadas. Exemplo de formato: *"Canais: ... Filas: ... Situações: ... Atendimentos arquivados ficam de fora."*
* **A contagem atual:** *"Com este alcance, o assistente enxerga N atendimento(s) agora."*
* Se nenhuma ferramenta de consulta de atendimento estiver ligada: *"Nenhuma ferramenta de consulta de atendimento está ligada, então este alcance não é usado por nada."*

O alcance é calculado **naquele momento**, já descontando:

* canais apagados;
* canais privados (nunca entram);
* filas desativadas.

Por isso ele é uma fotografia do que a IA alcança hoje, e não só do que foi marcado quando a conexão foi criada.

### 4. Avisos

Cada aviso aparece em uma faixa amarela. Alguns exemplos do que pode aparecer:

| Aviso | O que fazer |
| --- | --- |
| *"Esta conexão está desligada. O assistente de IA não consegue usá-la."* | Ligue o botão **Permitir acesso do assistente** |
| *"Nenhuma ferramenta está liberada. O assistente vai conectar, mas não vai encontrar nada para fazer."* | Edite a conexão e ligue as ferramentas que o assistente precisa |
| O nível de acesso está em **Somente leitura**, então as ferramentas de alteração marcadas continuam bloqueadas | Mude o nível para **Leitura e alterações autorizadas** |
| Há ferramentas de alto impacto liberadas sem pedir confirmação | Ligue **Pedir confirmação antes de cada alteração de alto impacto** ou revise se essas ferramentas devem continuar ligadas |
| Ferramentas de consulta de atendimento ligadas, mas o alcance não inclui nenhum canal, fila ou situação | Revise o passo **Alcance da consulta**: a IA vai responder que não encontrou nada |
| Alcance definido, mas nenhuma ferramenta de consulta de atendimento ligada | Ligue **Listar atendimentos da empresa**, por exemplo |
| Canal ou fila escolhido no alcance não está mais disponível (removido ou privado / inexistente ou desativado) | Edite a conexão e escolha os canais ou filas de novo |
| Canal desconectado ou configuração de API inativa/removida | Reconecte o canal ou reative a configuração de API |

Se não houver nenhum aviso, aparece em verde: **"Está tudo certo. O assistente consegue usar esta conexão."**

***

## 🧪 Testar pelo assistente de IA

O diagnóstico da tela valida a configuração salva. Para testar a conversa de verdade:

1. Configure o assistente conforme o [Guia de conexão](conectar-o-assistente-de-ia.md).
2. Peça uma consulta simples, como listar as etiquetas da empresa.
3. Peça uma ferramenta que você **não liberou**. O assistente deve responder que não tem essa ferramenta disponível.
4. Se liberou uma ferramenta de alto impacto com confirmação, peça a operação. O assistente deve mostrar um resumo e aguardar sua aprovação antes de executar.

***

## 🧯 Problemas comuns e onde olhar

| Problema | Onde olhar |
| --- | --- |
| Assistente não conecta | Chave copiada inteira, formato `Bearer`, conexão ligada, programa configurado com o endereço certo. Veja [Erros comuns](conectar-o-assistente-de-ia.md#erros-comuns) |
| Conecta, mas não acha ferramenta | Nenhuma ferramenta ligada na conexão |
| Consulta de atendimento não retorna nada | Alcance vazio, canais/filas removidos ou ferramenta de atendimento não ligada. Use o diagnóstico |
| Alteração recusada | Nível de acesso em **Somente leitura** ou ferramenta não ligada |
| Mensagem não é enviada | Canal desconectado ou configuração de API inativa/removida. Use o diagnóstico |
| Excesso de chamadas | Limite por minuto da conexão. Aguarde um minuto e tente de novo |

***

## ❓ Dúvidas rápidas

**O diagnóstico altera alguma coisa?**
Não. Ele só consulta e mostra o resultado.

**Por que o diagnóstico mostra menos canais do que eu marquei?**
Porque ele usa o que existe hoje: canal apagado, canal privado e fila desativada ficam de fora automaticamente.

**O diagnóstico mostra a chave?**
Não. Ele nunca devolve a chave, o token da configuração de API nem conteúdo de conversa.

**Preciso testar de novo depois de mudar permissões?**
É recomendado. A mudança já vale na chamada seguinte, mas o diagnóstico ajuda a confirmar que ficou coerente (por exemplo, sem ferramenta de alto impacto desprotegida).
