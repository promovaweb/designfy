# Relatório · Brief 0004 (Design system padrão do Designfy)

## Arquivos criados ou alterados

- `specs/0004-design-system-padrao.md` (criado, status `in-progress`)
- `registry/shared/styles/designfy-theme.css` (atualizado com tema `default` Marinho e variante `[data-theme="teal"]` Specsfy v2)
- `registry/shared/styles/designfy-motion.css` (atualizado com utilidades de movimento de telas de sistema)
- `skills/designfy-design-system/assets/tema-inicial.css` (sincronizado via `bun run skills:sync`)
- `skills/designfy-design-system/assets/paletas.md` (atualizado com paletas oficiais `default` Marinho e `teal` Specsfy)
- `skills/designfy-design-system/references/padrao-promovaweb.md` (criado com a direção visual completa)
- `skills/designfy-design-system/SKILL.md` (atualizado para apontar o padrão Promovaweb como default e o fluxo de adaptação a temas existentes)
- `skills/designfy-design-system/references/tokens.md` (atualizado com os novos tokens, variante `teal`, fontes e ritmo)
- `skills/designfy-design-system/references/tema-existente.md` (atualizado com o fluxo `theme show` → mapeamento → variantes → `theme check`)
- `skills/designfy/SKILL.md`, `skills/designfy-components/SKILL.md`, `skills/designfy-webapps/SKILL.md` (atualizados com a regra de adaptação ao tema do projeto e layout fluido + `Switch`)
- `registry/react/app-shell/app-shell.tsx` (layout fluido sem `max-w-*`, tokens de largura da barra lateral, cápsula ativa `sidebar-primary` e rótulo de grupo legível na barra escura)
- `registry/react/data-table/data-table.tsx` e `registry/react/items/30-system.json` (`Switch` no lugar de `Checkbox` na seleção de linhas e página; `rounded-lg`)
- `registry/react/stat-card/stat-card.tsx` (`rounded-lg`, `rounded-sm` no selo de variação, `df-figure` no valor)
- `registry/react/chart-card/chart-card.tsx` (`rounded-lg` no cartão, `rounded-md` e `border-input` no botão de alternância)
- `registry/react/settings-section/settings-section.tsx` (`rounded-lg`)
- `registry/react/form-layout/form-layout.tsx` (`rounded-lg`)
- `registry/react/filter-bar/filter-bar.tsx` (`rounded-md` no select e `rounded-sm` nos chips)
- `registry/react/card/card.tsx` e `registry/astro/card/Card.astro` (`rounded-lg` e `after:rounded-lg`)
- `registry/react/empty-state/empty-state.tsx` e `registry/astro/empty-state/EmptyState.astro` (caixa tracejada `rounded-lg border border-dashed border-input/60`)
- `CHANGELOG.md` (seção `Unreleased`)
- Saídas geradas por `bun run registry:embed` e `bun run validate`: `registry/react/registry.json`, `registry/astro/registry.json`, `src/generated/registry.ts`, `dist/designfy` (não editados manualmente).

## O que veio de cada fonte

### SetupVibe (`../setupvibe`)

- **Paleta padrão (`default`)**: Marinho claro (`#F4F6FA` / `#FFFFFF` / `#4D7C0F` / `#C5F23A`) e Marinho escuro (`#0B1424` / `#111C2F` / `#C5F23A`), com barra lateral escura nos dois modos (`#0B1424` / `#070E1A`), separação entre `--primary` (texto/foco/links AA no claro) e `--primary-fill` (`#C5F23A` com `--primary-fill-foreground` `#0B1424`).
- **Superfícies, bordas e sombras**: três degraus (`paper`/`background`, `raised`/`card`, `well`/`muted`), duas bordas (`border` quieta e `border-strong`/`input` a 3:1), cartões sem sombra (`--shadow-card: none`) e `--shadow-overlay` apenas para sobreposições.
- **Tipografia, raios e ritmo**: Space Grotesk (`--df-font-heading`), Inter (`--df-font-sans`), JetBrains Mono (`--df-font-mono`), `--text-figure` (`1.3125rem`) e `--text-code` (`0.9375em`); raios 6/8/12/16 px derivados de `--radius: 0.75rem`; ritmo `--spacing-gutter: 1.25rem` (20 px) e `--spacing-section: 1.5rem` (24 px); barra lateral `--sidebar-width: 17rem` (272 px) e `--sidebar-width-collapsed: 4rem` (64 px); `--header-height: 3.5rem` (56 px).
- **Regras de interface**: layout fluido sem container de largura máxima (`df-fluid`), `Switch` no lugar de `Checkbox` (inclusive na seleção de tabelas), telas sem lateral direita em coluna única, marcador ativo `icon-badge` na barra lateral, `EmptyState` em caixa tracejada, estados com símbolo + cor + palavra e `*-soft`/`*-line`.
- **Movimento**: teto de 400 ms em interações de sistema (`--duration-instant: 120ms`, `--duration-base: 220ms`, `--duration-slow: 360ms`, `--duration-draw: 400ms`, `--duration-wait: 150ms`, `--stagger: 45ms`) e utilidades `df-live-dot`, `df-skeleton-wait`, `df-ring-arc`, `df-tab-ink` e `df-rows-enter`, todas paradas em `prefers-reduced-motion: reduce`.

### Specsfy v2 (`../specsfy-cli`)

- **Variante `[data-theme="teal"]`**: paleta verde-água clara (`#F6F8F9` / `#FFFFFF` / `#15626A`, barra lateral `#021C26` com sinal `#37E1D0`) e escura (`#05090B` / `#0B1216` / `#37E1D0`, barra lateral `#021016`).
- **Estado `info` e séries extras**: tokens `--info`, `--info-soft`, `--info-line` (`#1D4ED8` / `#93C5FD`) e séries `--chart-3` a `--chart-5` em `teal`.
- **Regras de interface consolidadas**: proibição de borda lateral colorida (`border-l-2`/`border-l-4`) como marcador de estado em listas e calendários, piso tipográfico em `text-xs` (13 px), visões no submenu da barra lateral sem abas duplicadas, e compatibilidade entre os papéis SetupVibe e os nomes shadcn/Tailwind.

## Mapeamento de tokens (SetupVibe e Specsfy → Designfy)

| SetupVibe / Specsfy | Designfy (`designfy-theme.css`) | Marinho claro (`:root`) | Marinho escuro (`.dark`) | Teal claro (`[data-theme="teal"]`) | Teal escuro (`.dark[data-theme="teal"]`) |
| --- | --- | --- | --- | --- | --- |
| `--color-paper` | `--background` | `#F4F6FA` | `#0B1424` | `#F6F8F9` | `#05090B` |
| `--color-raised` | `--card`, `--popover` | `#FFFFFF` | `#111C2F` | `#FFFFFF` | `#0B1216` |
| `--color-well` | `--muted` | `#E7ECF4` | `#162136` | `#EEF4F6` | `#101A20` |
| `--color-ink` | `--foreground`, `--card-foreground` | `#0B1424` | `#EAF0F7` | `#001117` | `#EEF3F5` |
| `--color-muted` | `--muted-foreground` | `#4E5868` | `#8D97A6` | `#476370` | `#8B9EA7` |
| `--color-accent` | `--primary`, `--ring`, `--chart-1` | `#4D7C0F` | `#C5F23A` | `#15626A` | `#37E1D0` |
| `--color-accent-fill` | `--primary-fill` | `#C5F23A` | `#C5F23A` | `#15626A` | `#37E1D0` |
| `--color-accent-ink` | `--primary-fill-foreground` | `#0B1424` | `#0B1424` | `#FFFFFF` | `#001A1D` |
| `--color-accent-soft` | `--accent` | `#EDF4E1` | `#253327` | `#E3F7F4` | `#092D2E` |
| `--color-rule` | `--border`, `--chart-grid` | `#D7DDE6` | `#243149` | `#D5E1E5` | `#1D2C34` |
| `--color-rule-strong` | `--border-strong`, `--input` | `#5B6573` | `#5F6976` | `#627983` | `#566B75` |
| `--color-ok` (+ `-soft`, `-line`) | `--success` (+ `-soft`, `-line`) | `#0B7A57` | `#3DD6A3` | `#047857` | `#5BE5B6` |
| `--color-warn` (+ `-soft`, `-line`) | `--warning` (+ `-soft`, `-line`) | `#A2620B` | `#F5B84A` | `#92400E` | `#F8C958` |
| `--color-error` (+ `-soft`, `-line`) | `--destructive` (+ `-soft`, `-line`) | `#C2312F` | `#FF7A7A` | `#B91C1C` | `#FF8585` |
| `--info` (+ `-soft`, `-line`) | `--info` (+ `-soft`, `-line`) | `#1D4ED8` | `#93C5FD` | `#1D4ED8` | `#93C5FD` |
| `--color-side` / `side-ink` / `side-signal` | `--sidebar` / `--sidebar-foreground` / `--sidebar-primary` | `#0B1424` / `#EAF0F7` / `#C5F23A` | `#070E1A` / `#EAF0F7` / `#C5F23A` | `#021C26` / `#E8F0F2` / `#37E1D0` | `#021016` / `#E4EEEF` / `#37E1D0` |
| `--font-display` / `--font-body` / `--font-mono` | `--df-font-heading` / `--df-font-sans` / `--df-font-mono` | Space Grotesk / Inter / JetBrains Mono | Space Grotesk / Inter / JetBrains Mono | Space Grotesk / Inter / JetBrains Mono | Space Grotesk / Inter / JetBrains Mono |
| `--radius-sm` / `md` / `lg` / `xl` | derivados de `--radius: 0.75rem` | 6 / 8 / 12 / 16 px | 6 / 8 / 12 / 16 px | 6 / 8 / 12 / 16 px | 6 / 8 / 12 / 16 px |

*Nota:* Todos os valores em `designfy-theme.css` estão gravados em `oklch()` com o hex original documentado em comentário ao lado.

## Componentes ajustados

Auditoria em `registry/react/` e `registry/astro/`: nenhuma cor literal, paleta fixa ou `font-family` literal encontrada. Ajustes feitos para alinhar layout, seleção, raios e densidade ao padrão:

- `registry/react/app-shell/app-shell.tsx`: removido `mx-auto max-w-[100rem]`, adotado `data-layout="fluid"` em largura total com `--spacing-gutter` e `--spacing-section`, largura da barra lateral via `--sidebar-width` / `--sidebar-width-collapsed`, altura do topo via `--header-height`, cápsula ativa `bg-sidebar-primary text-sidebar-primary-foreground` e rótulo de grupo em `text-sidebar-foreground/70`.
- `registry/react/data-table/data-table.tsx` (+ `registry/react/items/30-system.json`): `Checkbox` substituído por `Switch` (`shadcn:switch`) na seleção de página e linhas (desktop e celular); contêiner em `rounded-lg`.
- `registry/react/stat-card/stat-card.tsx`: contêiner `rounded-lg`, figura com `df-figure`, selo de variação `rounded-sm`.
- `registry/react/chart-card/chart-card.tsx`: contêiner `rounded-lg`, botão de alternância `rounded-md border-input`.
- `registry/react/settings-section/settings-section.tsx` e `registry/react/form-layout/form-layout.tsx`: cartões em `rounded-lg`.
- `registry/react/filter-bar/filter-bar.tsx`: select `rounded-md` e chips `rounded-sm`.
- `registry/react/card/card.tsx` e `registry/astro/card/Card.astro`: contêiner `rounded-lg` e link estendido `after:rounded-lg`.
- `registry/react/empty-state/empty-state.tsx` e `registry/astro/empty-state/EmptyState.astro`: caixa tracejada `rounded-lg border border-dashed border-input/60`.

## Saída das verificações

### `bun run registry:embed && bun run registry:check && bun run skills:lint`

```text
$ bun scripts/embed-registry.ts
$ bun scripts/embed-registry.ts --check
$ bun scripts/check-designfy-skills.ts
ok: skills are consistent.
```

### `bun run validate`

```text
$ bun run typecheck && bun test && bun run skills:check && bun run skills:sync:check && bun run skills:lint && bun run registry:check && bun run backgrounds:check && bun run opencli:check && bun run docs:check && bun run build
$ bunx tsc --noEmit
bun test v1.4.5 (a7733435c)
 430 pass
 3 skip
 0 fail
 15472 expect() calls
Ran 433 tests across 40 files. [18.45s]
$ bun run scripts/check-skills.ts
✓ 18 Termfy skills installed (promovaweb/termfy)
$ bun scripts/sync-skill-assets.ts --check
ok: 4 skill assets match their sources
$ bun scripts/check-designfy-skills.ts
ok: skills are consistent.
$ bun scripts/embed-registry.ts --check
$ bun scripts/build-backgrounds.ts --check
$ bun run scripts/check-opencli.ts
✓ docs/opencli.json matches the command registry
$ bun run scripts/check-docs.ts
✓ docs/ covers every command, screen, tool, resource, prompt, setting and exit code
$ bun run scripts/build.ts
  [69ms]  minify  -16.58 MB (estimate)
  [48ms]  bundle  368 modules
 [419ms] compile  dist/designfy
✓ dist/designfy
```

### `bun run src/main.ts theme check --file registry/shared/styles/designfy-theme.css --json`

Todos os **14 pares de contraste** (7 no modo claro + 7 no modo escuro) passaram em WCAG 2.2 AA (`passed: 14, failed: 0, missing: 0, unresolved: 0`):
- Light: `foreground/background` 17.03, `primary-foreground/primary` 4.99, `muted-foreground/muted` 6.06, `muted-foreground/background` 6.65, `card-foreground/card` 18.42, `accent-foreground/accent` 6.67, `destructive-foreground/destructive` 5.56.
- Dark: `foreground/background` 16.06, `primary-foreground/primary` 14.16, `muted-foreground/muted` 5.45, `muted-foreground/background` 6.24, `card-foreground/card` 14.87, `accent-foreground/accent` 11.23, `destructive-foreground/destructive` 7.30.
- Observação: quando rodado isoladamente apenas sobre `designfy-theme.css` (sem um CSS de entrada que importe `designfy-motion.css`), o CLI aponta apenas os dois tokens de animação que moram em `designfy-motion.css` (`animate-df-marquee` e `animate-df-shimmer`), comportamento idêntico ao baseline. Rodado na raiz do repositório sem `--file`, retorna exit code 6 (`No Tailwind stylesheet found`) porque o próprio repositório não é uma aplicação web.

## Pendências

- Nenhuma pendência de implementação dentro do escopo do brief 0004.
- Revisão, `git add`/commit, atualização da spec 0004 para `done` (e índice em `CLISPEC.md`) e atualização do ClickUp ficam a cargo do orquestrador.
