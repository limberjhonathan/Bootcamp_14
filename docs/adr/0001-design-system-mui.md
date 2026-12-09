# ADR-0001: Design system com MUI (Material UI) + Emotion

- **Status:** proposta *(aguarda revisão do Tech Lead)*
- **Data:** 2026-12-09

## Contexto

O front do Fundamenta ([sistema-fundamenta-front](https://github.com/limberjhonathan/sistema-fundamenta-front)) já existe como protótipo navegável, com 14 telas. Ele é a base do teste com usuários do checkpoint 03 e será a base do MVP. O AGENTS.md proíbe inventar estilos e exige um design system definido em ADR, mas até agora a escolha não tinha sido oficializada.

O que o código mostra hoje (leitura do repositório em 2026-12-09, commit `281cbc8`):

| Item | Situação |
|---|---|
| Biblioteca | `@mui/material` 9.4, `@mui/icons-material`, `@mui/x-charts` e `@mui/material-nextjs` (integração com o App Router do Next 16), sobre `@emotion/react` e `@emotion/styled` |
| Tema | `src/providers/theme/theme.ts`: paleta, tipografia, `shape` e ajustes em 8 componentes (Button, Paper, Card, OutlinedInput, Chip, Tab, TableCell, LinearProgress) |
| Tokens de cor | `src/styles/colors.ts`: 4 cores da marca (Figma "FUNDAMENTA", node 288:390) e escalas `primary`, `accent` e `gray` |
| Tipografia | Space Grotesk nos títulos (h1–h6) e Inter no texto e na interface |
| Como os estilos são escritos | Só pela prop `sx` (cerca de 1.180 usos), tipada por `src/styles/sx.ts`. Nenhum `styled()`, Tailwind ou CSS Module |
| CSS global | `src/app/globals.css` só zera margens e suaviza fontes |

O projeto precisa de componentes acessíveis prontos (formulários, tabelas, diálogos), de gráficos para a análise de trabalho manual (US-06) e de uma integração estável com o Next 16. Tudo isso dentro do prazo do bootcamp e com um agente gerando boa parte do código.

## Opções consideradas

1. **MUI + Emotion** (o que o protótipo já usa)
   - A favor: biblioteca completa e acessível, gráficos (`x-charts`) do mesmo fornecedor, integração oficial com o App Router, tema central já construído e muito conhecido pelos agentes de código.
   - Contra: bundle maior, CSS-in-JS em tempo de execução (os componentes com estilo são *client components*) e o visual tende ao "Material" se o tema não for ajustado.
2. **Tailwind + shadcn/ui**
   - A favor: bundle menor, sem custo de estilo em tempo de execução, componentes copiados para o repositório e fáceis de customizar.
   - Contra: exige reescrever as 14 telas do protótipo, não traz gráficos nem *data grid* prontos e contraria a regra do front "sem Tailwind".
3. **Chakra UI**
   - A favor: API de estilos parecida com `sx` e boa acessibilidade.
   - Contra: também exige reescrita, tem um ecossistema menor para gráficos e tabelas e não oferece nenhum ganho que justifique a troca.

## Decisão

Adotar **MUI + Emotion** como design system oficial do Fundamenta.

Regras para quem escreve código, pessoa ou agente:

1. **Fonte única de tokens.** Cores vêm de `theme.palette` ou de `COLORS`/`BRAND` (`src/styles/colors.ts`). Fontes, raios e espaçamentos vêm do tema. Não escreva hexadecimal, `px` de fonte nem família de fonte direto no componente.
2. **Estilo por `sx`.** Estilos locais usam a prop `sx`, com objetos tipados como `Sx` quando forem reaproveitados. Não use `styled()`, CSS Modules, CSS global novo nem Tailwind.
3. **Tema antes de componente.** Se um componente do MUI precisa de outro visual em todo o app, ajuste `components` em `theme.ts` em vez de criar um componente novo.
4. **Componentes do MUI primeiro.** Só crie um componente próprio em `src/components/ui` ou `src/components/shared` quando o MUI não tiver equivalente. Gráficos usam `@mui/x-charts`.
5. **Ícones** vêm de `@mui/icons-material`. SVGs próprios ficam em `src/components/Svg`.
6. **Nova cor ou nova variante de tipografia** entra primeiro em `colors.ts` e `theme.ts`, no mesmo PR que a usa, com justificativa.

## Consequências

- **Mais fácil:** construir as telas do MVP sem reescrever o protótipo, manter o visual consistente pelo tema e dar ao agente uma regra simples e verificável ("sem hexadecimal fora de `colors.ts`").
- **Mais difícil:** trocar de biblioteca no futuro (o projeto fica preso ao MUI) e otimizar o bundle. Os componentes com estilo continuam sendo *client components*.
- **Dívida registrada:** o protótipo tem **22 cores escritas direto no código, em cerca de 45 lugares, fora de `colors.ts`**. Elas aparecem, por exemplo, em `pages/modelagem/style.ts`, `status/usuario.ts`, `PainelPropriedades/SugestoesIa`, `assistente/ChatMessages` e `portal/PortalCtaIa`. **Correção em andamento:** a branch `fix/tokens-de-cor-e-anexo` do front cria esses tokens em `colors.ts`, com os mesmos valores, e zera os hexadecimais fora de `src/styles/`. Falta revisão e merge.
- **Pendente:** decidir se o tema terá modo escuro. Hoje `palette.mode` é fixo em `light`, e o MVP não exige o modo escuro.
- **Verificação:** a revisão do PR confere as regras 1 e 2. Se a dívida voltar a crescer, vale criar uma regra de lint que proíba hexadecimal fora de `src/styles/`.
