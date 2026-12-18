---
description: >-
  Como ver os bloqueios temporários por excesso de tentativas e liberar o
  acesso na hora pelo Painel SaaS, com as abas Ativos e Histórico.
---

# 🔓 Painel para Liberar Acesso de Bloqueados no SaaS

> 🆕 **Recurso novo:** esta tela passou a existir nesta versão.

> **Em palavras simples:** quando alguém erra a senha (ou o código de duas etapas, o código de cadastro etc.) várias vezes em pouco tempo, o sistema **bloqueia novas tentativas por um tempo**. Esta tela mostra **quem está bloqueado agora** e permite **liberar o acesso na hora**, sem esperar esse tempo acabar. Ela também mostra o histórico de bloqueios e de liberações.

> 👤 **Quem usa esta tela:** o **administrador do SaaS**. O cliente final não vê esta tela.

Na tela, o recurso aparece com o nome **Bloqueios Temporários**.

***

## 📍 Onde fica

```text
Painel SaaS → Segurança → Bloqueios Temporários
```

No Painel SaaS, abra a categoria **Segurança** e clique no cartão **Bloqueios Temporários**. Ele aparece com a descrição *"Veja e libere manualmente os bloqueios temporários de autenticação causados por tentativas inválidas."*

A tela tem duas abas:

| Aba | Para que serve |
| --- | --- |
| **Ativos** | Mostra os bloqueios que estão valendo agora e traz o botão **Liberar** |
| **Histórico** | Mostra os eventos de bloqueio e de liberação já registrados (somente leitura) |

> 💡 Ao abrir a tela, a aba **Ativos** já é carregada.

***

## 🧠 Como o bloqueio funciona

Não é preciso entender de tecnologia para usar a tela. O resumo é este:

* O sistema conta as tentativas que falharam, separadas por **motivo** (login, redefinição de senha, duas etapas etc.).
* A contagem vale para dois lados: para o **identificador** que errou (em geral o e-mail, ou um usuário/token/API) e para o **endereço de internet (IP)** de onde a tentativa veio.
* Ao atingir o limite, as próximas tentativas daquele motivo ficam bloqueadas até o tempo da contagem acabar. O tempo **começa na primeira falha** e não é renovado a cada nova falha.
* Quando esse tempo acaba, a contagem zera sozinha e o bloqueio termina. O bloqueio também pode terminar antes, se você **liberar** na tela.
* Se a pessoa acertar a senha no login, a contagem do e-mail dela é zerada. A contagem do IP **não** é zerada por isso.

> ℹ️ O identificador pode ser um e-mail, um número de usuário, um token, um ID de API ou um IP, conforme o motivo do bloqueio. A linha pequena abaixo do identificador, na tabela, mostra o tipo e a categoria.

### Motivos, limites e tempos

Os limites abaixo são os que o sistema usa hoje. **Não há campo nesta tela para alterá-los.**

| Motivo (como aparece na tela) | Limite por identificador | Limite por IP | Duração da contagem |
| --- | --- | --- | --- |
| **Excesso de tentativas inválidas de login** | 5 falhas (e-mail) | 15 falhas | 15 minutos |
| **Excesso de tentativas inválidas de redefinição de senha** | 5 falhas (e-mail) | 10 falhas | 1 hora |
| **Excesso de códigos inválidos de verificação em duas etapas** | 5 falhas (e-mail) | 20 falhas | 15 minutos |
| **Excesso de reenvios de código de duas etapas** | 3 envios (e-mail) | 15 envios | 10 minutos |
| **Excesso de tentativas incorretas da senha atual** | 5 falhas (usuário) | 20 falhas | 15 minutos |
| **Excesso de códigos inválidos de verificação de cadastro** | 10 falhas (e-mail) | 30 falhas | 15 minutos |
| **Excesso de tokens inválidos na API externa** | 20 falhas (token) | 30 falhas | 15 minutos |
| **Excesso de credenciais inválidas na API administrativa** | 10 falhas (API) | 20 falhas | 15 minutos |

**Exemplo:** depois de 5 tentativas erradas com o mesmo e-mail, a próxima tentativa de login fica bloqueada. O mesmo pode acontecer antes disso se 15 tentativas falharem a partir do mesmo IP, mesmo com e-mails diferentes. Por isso uma única pessoa pode aparecer duas vezes na lista: uma linha com o e-mail dela e outra com o IP.

> 💡 A lista de motivos do filtro vem do servidor do sistema. Se a sua instalação tiver motivos diferentes dos listados acima, eles aparecerão no filtro.

***

## 👥 Aba Ativos

No topo da aba aparece a explicação: *"Bloqueios temporários ativos agora no Redis. Liberar remove o contador e permite novas tentativas imediatas."* O **Redis** é o serviço onde o sistema guarda a contagem de tentativas.

### Filtro e botão Atualizar

| Item | O que faz |
| --- | --- |
| **Categoria** | Filtra a lista por motivo. Começa em **Todas as categorias**; ao trocar, a lista recarrega da primeira página |
| **Atualizar** | Recarrega a lista de bloqueios ativos |
| **"N bloqueio(s) ativo(s)"** | Mostra o total de bloqueios ativos (considerando o filtro escolhido) |

### Aviso laranja

Se aparecer o aviso:

> **"A varredura do Redis atingiu o limite da tela; alguns bloqueios podem não aparecer na lista."**

significa que existem tantos registros que a consulta parou no limite (a tela lê no máximo **10.000** registros por consulta). Nesse caso, **alguns bloqueios podem não aparecer**. Clique em **Atualizar** ou use o filtro de **Categoria** para tentar ver o restante. Se o aviso continuar, pode haver bloqueios que não são exibidos nesta tela.

### Colunas da tabela

| Coluna | Conteúdo |
| --- | --- |
| **Identificador** | Quem está bloqueado (e-mail, IP, usuário, token ou API). A linha pequena abaixo mostra o tipo e a categoria |
| **Motivo** | O motivo do bloqueio, igual aos nomes da tabela de motivos acima |
| **Empresa** | Nome da empresa vinculada ao identificador, com o número dela (`#123`). Quando não há empresa, aparece **—** |
| **Falhas** | Selo vermelho com as falhas contadas e o limite. Exemplo: `5 / 5` |
| **Iniciado em** | Início da contagem (veja a observação abaixo) |
| **Expira em** | Data e hora em que o bloqueio termina sozinho, com o tempo restante abaixo |
| **Ação** | Botão **Liberar** |

**Tempo restante:** aparece como **"Expira em menos de 1 min"**, **"Expira em ~15 min"**, **"Expira em ~1h 20min"** ou **"Expirado"**.

> ℹ️ **Sobre o "Iniciado em":** o sistema calcula esse horário voltando o tempo da contagem a partir da expiração. O instante exato em que o limite foi atingido não fica gravado.

> ℹ️ A lista é ordenada pelo bloqueio que **expira primeiro** e mostra **10, 20, 50 ou 100** linhas por página. Sem bloqueios, aparece **"Nenhum bloqueio temporário ativo"**.

> ℹ️ O tempo restante é calculado no momento em que a lista é carregada. Clique em **Atualizar** para ver o valor novo.

***

## 🔓 Como liberar um bloqueio (passo a passo)

1. Abra **Painel SaaS → Segurança → Bloqueios Temporários** (aba **Ativos**).
2. Se quiser, escolha a **Categoria** ou clique em **Atualizar** para ver o estado mais recente.
3. Localize o bloqueio pela coluna **Identificador** e confira **Empresa** e **Motivo**.
4. Clique em **Liberar** na linha do bloqueio.
5. Confira os dados na janela **Liberar bloqueio temporário**. Ela mostra **Identificador**, **Motivo** e, se houver, **Empresa**, com os avisos:
   * "Confirma a liberação manual do bloqueio abaixo?";
   * "A liberação permite novas tentativas de autenticação imediatamente. Novas falhas voltam a contar para o limite."
6. Clique em **Liberar bloqueio**. Para fechar sem mudar nada, clique em **Cancelar**.
7. ✅ Deu certo quando aparece a mensagem **"Bloqueio de (identificador) liberado com sucesso."**

### O que acontece depois de liberar

* A contagem daquele bloqueio é apagada e as novas tentativas passam a valer na hora;
* novas falhas voltam a contar **do zero** para aquele limite;
* a lista de **Ativos** é recarregada;
* se o **Histórico** já estava carregado, ele também é recarregado e ganha um novo evento: **"Bloqueio temporário liberado pelo administrador"**;
* a liberação também fica registrada nos [Logs de tentativas de acesso](logs-de-tentativas.md).

> ⚠️ **Atenção ao liberar uma linha com IP:** a liberação vale para aquele IP e aquele motivo, ou seja, atinge todos os identificadores que estejam usando o mesmo IP no mesmo motivo.

> ⚠️ **A liberação vale só para a linha escolhida.** Se a pessoa estiver bloqueada também por outro motivo ou pelo IP dela, libere as outras linhas necessárias. Se ela errar de novo, volta a ser bloqueada ao atingir o limite.

***

## 🕓 Aba Histórico

No topo da aba aparece a explicação: *"Eventos de bloqueio e liberação registrados na auditoria. A expiração natural de um bloqueio não gera evento de liberação."*

Em outras palavras: aqui ficam os registros de bloqueio e de liberação manual. Quando um bloqueio termina sozinho, só porque o tempo acabou, **nada é registrado** nesta aba.

### Filtros

| Campo | O que faz |
| --- | --- |
| **Data inicial** | Início do período consultado. Ao abrir a tela, vem com **os últimos 3 dias** |
| **Data final** | Fim do período consultado. Ao abrir a tela, vem com o **fim do dia de hoje** |
| **Filtrar** | Carrega os eventos do período escolhido |

> 💡 O histórico é carregado na primeira vez que você abre a aba. Depois disso, ele só muda quando você clica em **Filtrar** ou quando libera um bloqueio.

### Eventos que aparecem

| Evento | Cor do selo | O que significa |
| --- | --- | --- |
| **Login bloqueado** | Vermelho | Tentativa de login recusada por excesso de falhas |
| **Reset bloqueado** | Vermelho | Tentativa de redefinir a senha recusada |
| **Duas etapas bloqueada por tentativas** | Vermelho | Código de duas etapas errado vezes demais |
| **Bloqueio temporário liberado pelo administrador** | Verde | Um administrador do SaaS liberou manualmente um bloqueio |

> ℹ️ Esta aba mostra **somente esses quatro eventos**. Bloqueios de outros motivos (cadastro, senha atual, APIs etc.) não aparecem no histórico desta tela.

### Colunas da tabela

| Coluna | Conteúdo |
| --- | --- |
| **Data/Hora** | Data e hora do evento, no formato `dd/mm/aaaa hh:mm:ss` |
| **Evento** | Selo colorido, conforme a tabela acima |
| **Identificador** | Identificador envolvido (ou o e-mail, quando não houver identificador no registro). Abaixo, o motivo do bloqueio, quando registrado |
| **Empresa** | Empresa relacionada ao evento. Sem empresa, aparece **—** |
| **Operador** | Número do administrador que fez a liberação, no formato `#123`. Quando não há, aparece **—** |
| **IP** | Endereço de internet relacionado ao evento. Sem IP, aparece **—** |
| **Navegador/Dispositivo** | Navegador de origem. Texto longo aparece cortado; passe o mouse para ver completo. Sem dado, aparece **—** |

> ℹ️ Na linha de uma **liberação**, o **Operador**, o **IP** e o **Navegador/Dispositivo** são os do administrador que clicou em liberar.

A tabela permite **ordenar** por **Data/Hora** e por **Evento**, e mostrar **15, 30, 50 ou todos** os registros por página. Sem registros, aparece **"Nenhum evento de bloqueio encontrado no período"**.

***

## 🆘 Problemas comuns e mensagens de erro

| Mensagem | O que significa | O que fazer |
| --- | --- | --- |
| **Não foi possível consultar os bloqueios temporários.** | A lista de ativos não foi carregada (o serviço de contagem pode estar indisponível) | Clique em **Atualizar** de novo em instantes. Se continuar, peça ao responsável pelo servidor para verificar o serviço (Redis) |
| **Este bloqueio não está mais ativo.** | Ao confirmar, o bloqueio já não existia (outra pessoa pode ter liberado) | A janela fecha e a lista é atualizada. Confira a lista de novo |
| **Este bloqueio expirou antes da liberação.** | O tempo do bloqueio acabou entre abrir a janela e confirmar | A janela fecha e a lista é atualizada. Não é preciso fazer nada |
| **Identificador de bloqueio inválido.** | O código interno da linha não foi aceito pelo servidor | Atualize a lista e tente de novo |
| **Não foi possível liberar o bloqueio temporário.** | Falha ao gravar a liberação no serviço de contagem | Tente de novo. Se continuar, fale com o responsável pelo servidor |
| **Ocorreu um erro ao processar a solicitação.** | Erro geral ao carregar o histórico | Clique em **Filtrar** novamente |

### A lista de Ativos está vazia

* Confira se o filtro **Categoria** não está escondendo o bloqueio (use **Todas as categorias**);
* clique em **Atualizar** — o bloqueio pode ter expirado e saído da lista;
* se aparecer **"Nenhum bloqueio temporário ativo"**, não há bloqueios valendo naquele momento.

### Liberei o bloqueio, mas a pessoa continua sem entrar

* Veja se existe **outra linha ativa** para a mesma pessoa: por exemplo, o bloqueio do **e-mail** e o bloqueio do **IP** são linhas separadas;
* confira o **Motivo**: a pessoa pode estar bloqueada por outro motivo (duas etapas, redefinição de senha etc.);
* se ela tentar de novo e errar várias vezes, volta a ser bloqueada.

### O aviso laranja aparece

É o aviso de que a consulta atingiu o limite de leitura (10.000 registros). A lista pode estar incompleta. Clique em **Atualizar** ou filtre por **Categoria**. Se o aviso continuar, pode haver bloqueios que não aparecem na tela.

***

## ❓ Perguntas frequentes

#### Preciso esperar o tempo acabar para a pessoa voltar a tentar?

Não. Você pode liberar na hora, clicando em **Liberar**. Se não liberar, o bloqueio termina sozinho quando o tempo mostrado em **Expira em** acabar.

#### Liberar apaga o histórico?

Não. A liberação cria um novo registro (**"Bloqueio temporário liberado pelo administrador"**). Os eventos antigos continuam lá.

#### Posso mudar os limites de falhas ou o tempo de bloqueio por esta tela?

Não. Os limites e tempos são fixos no sistema (veja a tabela de motivos). A tela não tem campo para editar esses valores.

#### Posso apagar um registro do histórico?

Não. As duas abas são de consulta; a única ação da tela é **Liberar** um bloqueio ativo.

#### Liberar um bloqueio de IP desbloqueia mais gente?

Pode. A liberação vale para **aquele IP e aquele motivo**, então atinge todos os identificadores que estejam usando o mesmo IP nesse motivo.

#### Quem pode abrir esta tela?

O **administrador do SaaS** (Painel SaaS). O cliente final não tem acesso.

#### O que é o "Redis" que aparece na descrição da aba Ativos?

É o serviço interno onde o sistema guarda a contagem de tentativas e o tempo restante de cada bloqueio. Você não precisa mexer nele; a tela faz a consulta e a liberação para você.

***

## ❔ O que não é possível confirmar

* O **tempo de guarda** dos eventos do histórico e dos logs — não há indicação na tela;
* se existe **exportação** do histórico para CSV/Excel (não há botão na tela);
* se uma instalação pode ter **motivos diferentes** dos listados acima — a lista do filtro vem do servidor, então confira no filtro **Categoria** da sua instalação.

***

## 📚 Veja também

* [🔐 Segurança](README.md)
* [Logs de tentativas de acesso](logs-de-tentativas.md)
* [Alertas de segurança](alertas-de-seguranca.md)
* [Verificação em duas etapas](verificacao-em-duas-etapas.md)
* [Ativar Cloudflare Turnstile](../ativar-cloudflare-turnstile-protecao-anti-bot.md)
