# Protótipo

Telas HTML do protótipo do Fundamenta (entrega do checkpoint 03, slides 70 e 72 da Aula 01).

| O quê | Onde |
|---|---|
| **Telas HTML** (16 páginas estáticas) | [`html/`](html/) |
| Código-fonte | [sistema-fundamenta-front](https://github.com/limberjhonathan/sistema-fundamenta-front), commit `281cbc8` (Next.js 16, MUI e bpmn-js) |
| Capturas | [docs/assets/prototipo/](../docs/assets/prototipo/) |
| Teste com usuários | [docs/produto/teste-prototipo.md](../docs/produto/teste-prototipo.md) |

É um beta visual com dados de exemplo e **sem IA integrada**: a geração de BPMN é simulada. Os dados ficam só no navegador (`localStorage`).

## Como abrir

As páginas usam caminhos absolutos (`/_next/...`), então precisam de um servidor estático. Abrir o `index.html` direto do disco não funciona:

```bash
cd prototype/html
python -m http.server 4173
# abra http://localhost:4173/novo-com-ia/
```

Telas do fluxo principal do MVP: `/novo-com-ia/` → `/modelagem/`. As demais telas mostram a visão completa do produto e ficam fora do MVP (ver [MoSCoW](../docs/produto/moscow.md)).

## Como foi gerado

Exportação estática do Next.js (`output: "export"`, `trailingSlash: true`, `images.unoptimized`), feita com `next build --webpack` numa cópia do front. O repositório do front não foi alterado. Para atualizar, repita o build a partir de um commit novo do front, substitua a pasta `html/` e atualize o commit citado acima.
