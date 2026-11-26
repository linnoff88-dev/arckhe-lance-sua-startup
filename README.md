ï»¿# Lance sua Startup ê¢â¬â seu produto em 59 sites de lanêÂ§amento

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Lance sua Startup](guia/assets/banner.jpg)](https://inematds.github.io/lance-sua-startup/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Lance sua Startup êÂ© um kit gratuito para quem criou um app, site ou SaaS e quer que ele apareêÂ§a na internet. Ele reêÂºne
59 sites de lanêÂ§amento e diretêÂ³rios (como Product Hunt, G2 e diretêÂ³rios de IA), que dêÂ£o visitas e links de volta
para o seu site, os chamados *backlinks*, que ajudam no Google. Um script monta o plano na ordem certa e guarda o
andamento, e um prompt pronto faz o seu agente de IA preencher os formulêÂ¡rios por vocêÂª. Para usar: Python 3, o Claude
Code com a extensêÂ£o do Chrome e um e-mail sêÂ³ para os cadastros.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo + tabela com filtros): **https://inematds.github.io/lance-sua-startup/guia/**

## O que tem no kit

| Arquivo | O que faz |
|---|---|
| `sites/sites.json` êÂ· `sites/sites.csv` | os 59 sites: link de envio, forêÂ§a estimada, custo, selo, se precisa de vocêÂª, dicas |
| `lancar.py` | `lista` (filtros), `checa` (ficha), `plano` (4 grupos + rastreador), `marca`, `status`, `confere` |
| `agente/PROMPT-LANCAMENTO.md` | o prompt para colar no agente: entrevista ê¢â â ficha ê¢â â plano ê¢â â envio, com 2 portêÂµes de aprovaêÂ§êÂ£o |
| `marca/marca.modelo.json` | modelo da ficha da marca (textos, logo, nêÂºmeros com fonte, orêÂ§amento, aceita selo) |
| `exemplo/` | ficha pronta de um projeto real do INEMA, para testar o plano antes de preencher a sua |
| `scripts/junta_sites.py` | junta a pesquisa em `sites/` e atualiza a tabela dos guias |

**ForêÂ§a** êÂ© uma estimativa (alta, mêÂ©dia, baixa) pelo tamanho e reputaêÂ§êÂ£o do site, nêÂ£o um nêÂºmero oficial de autoridade.
PreêÂ§os e regras dos sites mudam: o campo `conferido_em` diz quando cada um foi aberto, e o agente confere na hora do envio.

## Os 4 grupos do plano

Com orêÂ§amento 0 e sem selo (a ficha de exemplo), o plano hoje fica: **A = 22 êÂ· B = 0 êÂ· C = 23 êÂ· D = 14**.

| Grupo | O que entra | Quem faz |
|---|---|---|
| **A** | grêÂ¡tis, sem selo, sem precisar de vocêÂª | o agente, do mais forte ao mais fraco |
| **B** | pede selo no seu site, ou êÂ© pago dentro do orêÂ§amento | o agente, depois do seu `sim <id>` |
| **C** | lanêÂ§amento com dia marcado, comunidade, verificaêÂ§êÂ£o (Product Hunt, Hacker Newsê¢â¬Â¦) | vocêÂª |
| **D** | sêÂ³ pago e orêÂ§amento 0, ou pede selo e vocêÂª disse nêÂ£o | ninguêÂ©m |

## O processo, do inêÂ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/inematds/lance-sua-startup && cd lance-sua-startup` | ê°Å¸Â§Â  vocêÂª |
| 2 | Ver os sites e filtros | `python3 lancar.py lista --agente --gratis` | ê¢Å¡â¢ê¯Â¸Â script |
| 3 | Testar com o exemplo | `python3 lancar.py plano --marca exemplo/marca.json --saida exemplo/trabalho` | ê¢Å¡â¢ê¯Â¸Â script |
| 4 | Preparar e-mail de cadastro, logo e capturas em `marca/` (ex.: `marca/logo-512.png`, `marca/captura-1.png`) | ê¢â¬â | ê°Å¸Â§Â  vocêÂª |
| 4b | Instalar o Claude Code (plano pago do Claude) e a extensêÂ£o Claude in Chrome; conectar com `/chrome` | `curl -fsSL https://claude.ai/install.sh \| bash` | ê°Å¸Â§Â  vocêÂª |
| 5 | Colar o prompt no agente (na pasta do kit) | conteêÂºdo de `agente/PROMPT-LANCAMENTO.md` | ê°Å¸Â¤â agente |
| 6 | Entrevista e ficha da marca atêÂ© `ficha OK` | `python3 lancar.py checa` | ê°Å¸Â¤â agente + ê°Å¸Â§Â  vocêÂª |
| 7 | PortêÂ£o 1 | vocêÂª escreve `ficha aprovada` | ê°Å¸Â§Â  vocêÂª |
| 8 | Plano em 4 grupos + rastreador; procura se jêÂ¡ estêÂ¡ listado | `python3 lancar.py plano` êÂ· `marca <id> ja-listado` | ê°Å¸Â¤â agente |
| 9 | PortêÂ£o 2 | vocêÂª escreve `plano aprovado` | ê°Å¸Â§Â  vocêÂª |
| 10 | Envio site por site (grupo A), com comprovante | `python3 lancar.py marca <id> enviado --comprovante "..."` | ê°Å¸Â¤â agente |
| 11 | Grupo B: custo ou selo, um por um | vocêÂª escreve `sim <id>` ou `nêÂ£o <id>` | ê°Å¸Â§Â  vocêÂª |
| 12 | Grupo C: o agente deixa o texto em `trabalho/rascunhos/<id>.md`, vocêÂª publica | `python3 lancar.py status` | ê°Å¸Â¤â agente + ê°Å¸Â§Â  vocêÂª |
| 13 | Em 1 a 2 semanas: quais listagens estêÂ£o no ar | `python3 lancar.py confere` | ê¢Å¡â¢ê¯Â¸Â script |

## Regras do agente

Nunca paga nada (nem US$ 1) e nunca pêÂµe selo no seu site sem o seu sim para aquele site. SêÂ³ usa textos e nêÂºmeros da
ficha; nêÂºmero sem fonte êÂ© recusado pelo `checa`. Captcha, telefone, documento ou pergunta que a ficha nêÂ£o responde:
ele marca o site como `sua-vez` e segue. NêÂ£o posta em comunidade com a sua conta pessoal e nêÂ£o envia duas vezes.

## Atualizar a lista

Edite um lote em `sites/pesquisa/` (ou crie `lote6.json` com os mesmos campos) e rode:

```bash
python3 scripts/junta_sites.py
```

## LicenêÂ§a

MIT. Feito pelo [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>