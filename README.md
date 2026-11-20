# Lance sua Startup â€” seu produto em 59 sites de lanÃ§amento

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Lance sua Startup](guia/assets/banner.jpg)](https://inematds.github.io/lance-sua-startup/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Lance sua Startup Ã© um kit gratuito para quem criou um app, site ou SaaS e quer que ele apareÃ§a na internet. Ele reÃºne
59 sites de lanÃ§amento e diretÃ³rios (como Product Hunt, G2 e diretÃ³rios de IA), que dÃ£o visitas e links de volta
para o seu site, os chamados *backlinks*, que ajudam no Google. Um script monta o plano na ordem certa e guarda o
andamento, e um prompt pronto faz o seu agente de IA preencher os formulÃ¡rios por vocÃª. Para usar: Python 3, o Claude
Code com a extensÃ£o do Chrome e um e-mail sÃ³ para os cadastros.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo + tabela com filtros): **https://inematds.github.io/lance-sua-startup/guia/**

## O que tem no kit

| Arquivo | O que faz |
|---|---|
| `sites/sites.json` Â· `sites/sites.csv` | os 59 sites: link de envio, forÃ§a estimada, custo, selo, se precisa de vocÃª, dicas |
| `lancar.py` | `lista` (filtros), `checa` (ficha), `plano` (4 grupos + rastreador), `marca`, `status`, `confere` |
| `agente/PROMPT-LANCAMENTO.md` | o prompt para colar no agente: entrevista â†’ ficha â†’ plano â†’ envio, com 2 portÃµes de aprovaÃ§Ã£o |
| `marca/marca.modelo.json` | modelo da ficha da marca (textos, logo, nÃºmeros com fonte, orÃ§amento, aceita selo) |
| `exemplo/` | ficha pronta de um projeto real do INEMA, para testar o plano antes de preencher a sua |
| `scripts/junta_sites.py` | junta a pesquisa em `sites/` e atualiza a tabela dos guias |

**ForÃ§a** Ã© uma estimativa (alta, mÃ©dia, baixa) pelo tamanho e reputaÃ§Ã£o do site, nÃ£o um nÃºmero oficial de autoridade.
PreÃ§os e regras dos sites mudam: o campo `conferido_em` diz quando cada um foi aberto, e o agente confere na hora do envio.

## Os 4 grupos do plano

Com orÃ§amento 0 e sem selo (a ficha de exemplo), o plano hoje fica: **A = 22 Â· B = 0 Â· C = 23 Â· D = 14**.

| Grupo | O que entra | Quem faz |
|---|---|---|
| **A** | grÃ¡tis, sem selo, sem precisar de vocÃª | o agente, do mais forte ao mais fraco |
| **B** | pede selo no seu site, ou Ã© pago dentro do orÃ§amento | o agente, depois do seu `sim <id>` |
| **C** | lanÃ§amento com dia marcado, comunidade, verificaÃ§Ã£o (Product Hunt, Hacker Newsâ€¦) | vocÃª |
| **D** | sÃ³ pago e orÃ§amento 0, ou pede selo e vocÃª disse nÃ£o | ninguÃ©m |

## O processo, do inÃ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/inematds/lance-sua-startup && cd lance-sua-startup` | ðŸ§  vocÃª |
| 2 | Ver os sites e filtros | `python3 lancar.py lista --agente --gratis` | âš™ï¸ script |
| 3 | Testar com o exemplo | `python3 lancar.py plano --marca exemplo/marca.json --saida exemplo/trabalho` | âš™ï¸ script |
| 4 | Preparar e-mail de cadastro, logo e capturas em `marca/` (ex.: `marca/logo-512.png`, `marca/captura-1.png`) | â€” | ðŸ§  vocÃª |
| 4b | Instalar o Claude Code (plano pago do Claude) e a extensÃ£o Claude in Chrome; conectar com `/chrome` | `curl -fsSL https://claude.ai/install.sh \| bash` | ðŸ§  vocÃª |
| 5 | Colar o prompt no agente (na pasta do kit) | conteÃºdo de `agente/PROMPT-LANCAMENTO.md` | ðŸ¤– agente |
| 6 | Entrevista e ficha da marca atÃ© `ficha OK` | `python3 lancar.py checa` | ðŸ¤– agente + ðŸ§  vocÃª |
| 7 | PortÃ£o 1 | vocÃª escreve `ficha aprovada` | ðŸ§  vocÃª |
| 8 | Plano em 4 grupos + rastreador; procura se jÃ¡ estÃ¡ listado | `python3 lancar.py plano` Â· `marca <id> ja-listado` | ðŸ¤– agente |
| 9 | PortÃ£o 2 | vocÃª escreve `plano aprovado` | ðŸ§  vocÃª |
| 10 | Envio site por site (grupo A), com comprovante | `python3 lancar.py marca <id> enviado --comprovante "..."` | ðŸ¤– agente |
| 11 | Grupo B: custo ou selo, um por um | vocÃª escreve `sim <id>` ou `nÃ£o <id>` | ðŸ§  vocÃª |
| 12 | Grupo C: o agente deixa o texto em `trabalho/rascunhos/<id>.md`, vocÃª publica | `python3 lancar.py status` | ðŸ¤– agente + ðŸ§  vocÃª |
| 13 | Em 1 a 2 semanas: quais listagens estÃ£o no ar | `python3 lancar.py confere` | âš™ï¸ script |

## Regras do agente

Nunca paga nada (nem US$ 1) e nunca pÃµe selo no seu site sem o seu sim para aquele site. SÃ³ usa textos e nÃºmeros da
ficha; nÃºmero sem fonte Ã© recusado pelo `checa`. Captcha, telefone, documento ou pergunta que a ficha nÃ£o responde:
ele marca o site como `sua-vez` e segue. NÃ£o posta em comunidade com a sua conta pessoal e nÃ£o envia duas vezes.

## Atualizar a lista

Edite um lote em `sites/pesquisa/` (ou crie `lote6.json` com os mesmos campos) e rode:

```bash
python3 scripts/junta_sites.py
```

## LicenÃ§a

MIT. Feito pelo [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>