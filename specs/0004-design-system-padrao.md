# Design system padrão do Designfy

Status: done

## Goal

Adotar o design system compartilhado pelo SetupVibe web e pelo painel do Specsfy v2 como o design system padrão do Designfy. O tema `default` traz a paleta Marinho do SetupVibe (claro e escuro), a variante `[data-theme="teal"]` traz a paleta verde-água do Specsfy, e os componentes do registro herdam cores, tipografia, raios, densidade, bordas, foco e movimento apenas dos tokens, adaptando-se automaticamente ao tema do projeto.

## Context

O SetupVibe web e o painel do Specsfy v2 compartilham a mesma arquitetura visual: linguagem SaaS operacional, três níveis de superfície (`paper`/`background`, `raised`/`card`, `well`/`muted`), duas intensidades de borda (`border` e `border-strong`/`input` a 3:1), barra lateral escura nos dois modos, tipografia Space Grotesk + Inter + JetBrains Mono, escala de raios 6/8/12/16 px, ritmo de 20 px entre cartões e 24 px entre seções, layout fluido sem container de largura máxima em telas de sistema, `Switch` no lugar de checkbox (inclusive na seleção de tabelas), telas sem lateral direita quando o trabalho é em coluna única, e movimento contido com versão parada em `prefers-reduced-motion`.

Os dois sistemas diferem apenas na paleta de cor: Marinho (`#0B1424` / `#C5F23A`) no SetupVibe e verde-água (`#021C26` / `#37E1D0` e `#15626A`) no Specsfy. Ao consolidar essa base no Designfy, qualquer projeto novo herda essa direção sem esforço, e projetos com tema próprio continuam lendo o tema da casa com `designfy theme show` e mapeando papéis antes de compor componentes.

## Behavior

- `registry/shared/styles/designfy-theme.css` (e seu espelho `skills/designfy-design-system/assets/tema-inicial.css`) define o tema `default` (Marinho claro em `:root` e escuro em `.dark`) e a variante `teal` em `[data-theme="teal"]` (claro e escuro).
- Todos os papéis shadcn/Designfy existentes permanecem intactos (`background`, `foreground`, `card`, `popover`, `muted`, `primary`, `secondary`, `accent`, `destructive`, `success`, `warning`, `info`, `border`, `input`, `ring`, `chart-1` a `chart-5`, `sidebar*`), acrescidos de `primary-fill`/`primary-fill-foreground`, `border-strong`, variantes `*-soft` e `*-line` para os quatro estados, `chart-ref`, `chart-grid`, sombras (`--shadow-card`, `--shadow-overlay`), densidade (`--spacing-gutter`, `--spacing-section`, `--sidebar-width`, `--sidebar-width-collapsed`) e utilidades `df-fluid` e `df-figure`.
- `registry/shared/styles/designfy-motion.css` inclui utilidades de movimento de telas de sistema (`df-live-dot`, `df-skeleton-wait`, `df-ring-arc`, `df-rows-enter`, `df-tab-ink`), todas paradas em `prefers-reduced-motion: reduce`.
- Os componentes do registro React e Astro usam exclusivamente papéis e tokens do tema, sem cores literais, sem `max-w-*` limitando o shell de sistema e usando `Switch` em vez de `Checkbox` na seleção da `DataTable`.
- As skills `designfy`, `designfy-design-system`, `designfy-components` e `designfy-webapps` documentam o padrão Promovaweb como default e orientam a leitura e adaptação a temas existentes via `designfy theme show` e `designfy theme check`.

## Design

- Cores escritas em `oklch()` com comentário do hex original do SetupVibe/Specsfy, com contraste WCAG 2.2 AA (>= 4,5:1 para texto normal, >= 3:1 para controles e gráficos) nos modos claro e escuro de `default` e `teal`.
- Tipografia padrão: `--df-font-heading` em Space Grotesk, `--df-font-sans` em Inter, `--df-font-mono` em JetBrains Mono, com `--text-figure` (1.3125rem) e `--text-code` (0.9375em).
- Raios derivados de `--radius: 0.75rem` (12 px): `sm` 6 px, `md` 8 px, `lg` 12 px, `xl` 16 px, `2xl` 20 px.
- Movimento limitado a 400 ms em interações de sistema (`--duration-instant: 120ms`, `--duration-fast: 150ms`, `--duration-base: 220ms`, `--duration-slow: 360ms`, `--duration-draw: 400ms`, `--duration-wait: 150ms`, `--stagger: 45ms`).
- Referência normativa completa em `skills/designfy-design-system/references/padrao-promovaweb.md`, ligada à leitura prévia de `skills/designfy-design-system/SKILL.md`.
- Sem alterações em `src/`, `package.json`, `dist/` ou `npm/`.

## Acceptance

- `designfy-theme.css` mantém 100% dos papéis anteriores, define `default` (Marinho) e `[data-theme="teal"]` (Specsfy), e passa todos os pares de contraste em claro e escuro no `designfy theme check`.
- `skills/designfy-design-system/assets/tema-inicial.css` permanece sincronizado com `registry/shared/styles/designfy-theme.css` (`skills:sync:check`).
- `DataTable` usa `Switch` no lugar de `Checkbox` na seleção de linhas e página, e `AppShell` usa layout fluido sem `max-w-*` no conteúdo principal.
- Nenhum componente do registro possui cor literal, paleta fixa do Tailwind ou `font-family` literal.
- `bun run registry:embed`, `bun run registry:check`, `bun run validate` e `designfy theme check` concluem sem falhas.

## Tasks

- [x] Criar `specs/0004-design-system-padrao.md` com contexto, escopo, aceite e checklist.
- [x] Atualizar `registry/shared/styles/designfy-theme.css` com tokens do padrão (`default` Marinho e `[data-theme="teal"]` Specsfy).
- [x] Atualizar `registry/shared/styles/designfy-motion.css` com utilidades de movimento de telas de sistema.
- [x] Sincronizar `skills/designfy-design-system/assets/tema-inicial.css` e atualizar `skills/designfy-design-system/assets/paletas.md`.
- [x] Criar `skills/designfy-design-system/references/padrao-promovaweb.md` com a direção visual completa.
- [x] Atualizar `skills/designfy-design-system/SKILL.md`, `references/tokens.md` e `references/tema-existente.md`.
- [x] Atualizar `skills/designfy/SKILL.md`, `skills/designfy-components/SKILL.md` e `skills/designfy-webapps/SKILL.md` com a regra de adaptação ao tema.
- [x] Auditar e ajustar componentes do registro (`app-shell`, `data-table` e itens com raio/densidade fora do padrão).
- [x] Atualizar `CHANGELOG.md` na seção `Unreleased`.

## Tests

- [x] Rodar `bun run registry:embed` e `bun run registry:check`.
- [x] Rodar `bun run skills:sync` e `bun run validate`.
- [x] Rodar `bun run src/main.ts theme check --file registry/shared/styles/designfy-theme.css --json` e confirmar 100% de aprovação nos pares de contraste.

## Notes

- 2026-12-09: brief `specs/briefs/0004-agy.md` recebido para consolidar o design system do SetupVibe web e do Specsfy v2 no Designfy.
