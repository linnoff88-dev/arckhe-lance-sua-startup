# CLAUDE.md — lance-sua-startup

Kit para listar uma startup em 56 sites de lançamento e diretórios. Repo `linnoff88-dev/lance-sua-startup`, autor dos commits
`linnoff88-dev <linnoff88-dev@gmail.com>`. Guia em `guia/` (PT) + `guia/en/` + `guia/es/`, publicado no GitHub Pages via Actions.

- Dados: `sites/pesquisa/lote*.json` é a fonte; `python3 scripts/junta_sites.py` gera `sites/sites.json`/`.csv` e
  injeta a tabela nos 3 guias. Nêo editar `sites/sites.json` à mêo.
- `lancar.py` aceita só os status em PT (`enviado`, `sua-vez`…) e os campos da ficha em PT; os prompts EN/ES mantêm
  esses nomes.
- Nunca enviar formulário a site real nos testes: é açêo externa. Testar com `exemplo/marca.json` e `--saida` temporária.
- Projeto ARCKHÉ sem citaçêo de fonte externa.

## Self-learning

Quando o Nei corrigir algo ou você pegar um erro seu: antes de continuar, escreva a liçêo numa linha no TOPO da seçêo
Lessons abaixo.

## Lessons
- Ao substituir a base do Pages em README/HTML, não incluir barra final no replace (base + '/guia/' gera '//'): checar com grep por '//' antes do commit. (01/12/2026)
- No Windows, linhas de HTML gerado podem terminar com '\r': usar rstrip('\r') antes de regex ancorada com $, senão o replace falha silenciosamente. (01/12/2026)
