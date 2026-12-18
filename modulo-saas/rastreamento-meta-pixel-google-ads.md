---
description: >-
  Como configurar Meta Pixel, Google Tag Manager e Google Ads nas páginas
  públicas de Login e Cadastro pelo painel SaaS.
---

# 📈 Configurações de Rastreamento (Meta Pixel, Google Tag Manager e Google Ads)

> **Em palavras simples:** você pode colocar os códigos de rastreamento das suas contas de anúncio (Meta/Facebook, Google Tag Manager e Google Ads) nas suas **páginas públicas** de **Login** e **Cadastro**. Assim, as plataformas de anúncio conseguem medir visitas e conversões.

> 👤 **Quem usa esta tela:** o **administrador do SaaS**.

***

## 📍 Onde fica

```text
Painel SaaS → Comunicação → Marketing → Configurações de Rastreamento
```

A tela **Marketing** tem dois blocos que abrem ao clicar:

1. **Configurações de Rastreamento** — descrito nesta página;
2. **Indique e Ganhe** — o programa de afiliados. Veja [Programa de Afiliados (Indique e Ganhe)](programa-de-afiliados-indique-e-ganhe.md).

> ℹ️ **As alterações são gravadas na hora.** Não existe botão "Salvar": ao mudar um campo, o sistema grava e mostra o aviso **"Configuração alterada!"**. Se a gravação falhar, aparece **"Ocorreu um erro!"** e o interruptor volta ao estado anterior.

***

## ℹ️ Informações Importantes (mostradas na tela)

* Os scripts serão injetados apenas nas páginas públicas (**Login** e **Cadastro**);
* Eventos de conversão são disparados automaticamente após login/cadastro;
* Deixe os campos com valor `disabled` para desabilitar o rastreamento;
* As alterações entram em vigor imediatamente.

***

## 🧩 Campos

### Meta Pixel (Facebook Pixel)

| Campo | O que colocar | Onde encontrar |
| --- | --- | --- |
| **Meta Pixel ID** | O número de identificação do seu Pixel | A tela indica: **Meta Business Suite > Gerenciador de Eventos > Pixels** |

### Google Tag Manager

| Campo | O que colocar | Onde encontrar |
| --- | --- | --- |
| **GTM Container ID** | O código do contêiner, no formato `GTM-XXXXXXX` | A tela indica: **Google Tag Manager > Admin > Container** |

### Google Ads

| Campo | O que colocar | Onde encontrar |
| --- | --- | --- |
| **Google Ads ID** | A identificação da conta, no formato `AW-123456789` | A tela indica: **Google Ads > Ferramentas > Conversões > Tag de Conversão** |
| **Label de Conversão (opcional)** | O rótulo da conversão, no formato `AbC-D_efG-h12_34-567` | O mesmo caminho acima, na tag de conversão |

***

## 🪜 Passo a passo

1. Abra **Painel SaaS → Comunicação → Marketing**.
2. Clique em **Configurações de Rastreamento** para expandir o bloco.
3. Cole o **Meta Pixel ID**, o **GTM Container ID**, o **Google Ads ID** e, se tiver, o **Label de Conversão**.
4. Aguarde o aviso **"Configuração alterada!"** em cada campo.
5. Abra a página pública de **Login** ou **Cadastro** em outra aba e confira na ferramenta de anúncio (por exemplo, no **Meta Pixel Helper** ou no modo de visualização do **Tag Manager**) se o código apareceu.

> ✅ Deu certo quando a ferramenta de anúncio reconhece o código na página de Login ou de Cadastro.

***

## 💾 O que acontece ao mudar

* As mudanças **entram em vigor na hora**, sem precisar salvar;
* Os códigos valem só para as páginas públicas (**Login** e **Cadastro**), não para o painel interno;
* Para **desligar** um rastreamento, a tela orienta a deixar o campo com o valor `disabled`.

***

## 🆘 Problemas comuns

### O código não aparece na página

1. Confirme que o campo foi preenchido com o **formato certo** (`GTM-...`, `AW-...`);
2. veja se o campo não ficou com o valor `disabled`;
3. confira se o aviso **"Configuração alterada!"** apareceu (se apareceu "Ocorreu um erro!", a gravação falhou);
4. abra a página pública em outra aba ou recarregue a página.

### Não sei onde encontrar o meu ID

Siga o caminho que a própria tela mostra abaixo de cada campo (indicado na tabela acima) ou pergunte a quem cuida dos seus anúncios.

***

## ❔ O que não é possível confirmar

* Quais **eventos de conversão** são disparados exatamente e em quais momentos — a tela só informa que são disparados "automaticamente após login/cadastro";
* Se o valor `disabled` precisa estar em **maiúsculas ou minúsculas** — a tela escreve `disabled` em minúsculas;
* Se o rastreamento funciona nas páginas públicas de **cadastro de afiliado** — a tela cita apenas "Login e Cadastro".

***

## 📚 Veja também

* [Programa de Afiliados (Indique e Ganhe)](programa-de-afiliados-indique-e-ganhe.md)
* [🌐 Rastreamento de Site (por contato/cliente)](../funcionalidades/site-tracking.md)
* [Módulo SaaS](README.md)
