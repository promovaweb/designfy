# Changelog

Formato baseado em Keep a Changelog. Versões seguem SemVer.

## [Unreleased]

## [0.4.1] - 2026-12-31

### Alterado

- O README ganha a seção "Apoio", com as empresas que apoiam a Promovaweb:
  StayCloud e Orkesio.

## [0.4.0] - 2026-12-09

### Adicionado

- Design system padrão do Designfy baseado no SetupVibe web e no painel do Specsfy v2 (`specs/0004-design-system-padrao.md`): tema `default` Marinho (claro e escuro) e variante `[data-theme="teal"]` verde-água em `registry/shared/styles/designfy-theme.css` e `skills/designfy-design-system/assets/tema-inicial.css`, com tipografia Space Grotesk + Inter + JetBrains Mono, raios 6/8/12/16 px, ritmo 20/24 px, bordas `border-strong`, superfícies `*-soft`/`*-line` de estado, sombras de sobreposição e utilidades `df-fluid` e `df-figure`.
- Utilidades de movimento para telas de sistema em `registry/shared/styles/designfy-motion.css` (`df-live-dot`, `df-skeleton-wait`, `df-ring-arc`, `df-tab-ink`, `df-rows-enter`), todas com versão parada em `prefers-reduced-motion: reduce`.
- Referência `skills/designfy-design-system/references/padrao-promovaweb.md` com a direção visual completa (linguagem SaaS, shell fluido, superfícies, bordas, tabelas com Switch, formulários, gráficos, estados, movimento e revisão visual).

### Alterado

- Skills `designfy`, `designfy-design-system`, `designfy-components` e `designfy-webapps` (mais `assets/paletas.md`, `references/tokens.md` e `references/tema-existente.md`) passam a adotar o padrão Promovaweb como default e exigem leitura do tema com `designfy theme show`, mapeamento de papéis e conferência com `designfy theme check` antes de compor telas.
- Componentes do registro ajustados ao padrão: `app-shell` com layout fluido sem largura máxima fixa e tokens de largura da barra lateral, `data-table` com `Switch` no lugar de `Checkbox` na seleção, e raios/densidade alinhados em `card`, `stat-card`, `chart-card`, `settings-section`, `form-layout`, `filter-bar` e `empty-state`.

## [0.3.1] - 2026-12-05

### Corrigido

- O setup MCP do Antigravity resolve o caminho absoluto do comando pelo `PATH` do processo atual, e o teste deixa de depender do Designfy instalado na máquina. A 0.3.0 ficou sem binários porque o workflow de release reprovou esse teste.

## [0.3.0] - 2026-12-05

### Adicionado

- Compatibilidade das skills com Claude Code, Codex e Antigravity CLI, com links locais e instalação explícita nos quatro agentes.
- Cliente `antigravity` no setup MCP e na TUI: grava o plugin de projeto em `.agents/plugins/designfy/` com o caminho absoluto de cada comando.

## [0.2.5] - 2026-11-25

### Corrigido

- `doctor` no Windows: a verificação da pasta `~/.designfy/` exigia o modo POSIX 0700, que o Windows não tem, e o comando terminava com código 3 em toda instalação. No Windows, ela confere só se a pasta existe e é um diretório. A falha apareceu no primeiro teste do pacote do npm nas cinco plataformas, que passou no Linux e no macOS.

## [0.2.4] - 2026-11-25

### Adicionado

- Primeiro estudo de tela de sistema na skill `designfy-webapps`: as configurações de equipe do Larafy, com regiões, estados por permissão, confirmação proporcional à ação, o que copiar e o que não copiar (botão de ícone sem nome acessível, cores fixas na zona de exclusão, troca de papel sem retorno) e as peças do registro que cobrem a tela.
- Workflow `npm-smoke.yml`: depois de cada release, instala o pacote do npm no Linux (x64 e arm64), no macOS (Intel e Apple Silicon) e no Windows, confere a versão e roda `doctor`, `components list` e `palette generate`. O CONTRIBUTING explica como repetir o teste de uma tag.

## [0.2.3] - 2026-11-25

### Alterado

- Guia do usuário auditado parágrafo por parágrafo (286 parágrafos lidos, 98 corrigidos): cada saída de comando ganhou a interpretação que faltava, a prosa ficou mais direta e três exemplos foram acertados contra o código (a prop `className` dos componentes Astro, a numeração do escalonamento de movimento e um exemplo JSX com reticências). O ebook acompanha.
- Skill `designfy-websites`: a referência `texto-da-pagina.md` ganha a seção "Casos no lugar de cenas", com as lições das revisões de copy do portal do Designfy.

## [0.2.2] - 2026-11-25

### Alterado

- Guia do usuário reescrito pelas regras editoriais da Promovaweb: cada capítulo parte de um caso real do projeto (a instalação no site da Promovaweb, a revisão da landing do Plano Founders, a captura que saía em branco antes da rolagem, o tema escolhido pela ordem nova), explica o mecanismo e o limite de cada comando e troca listas comprimidas por prosa. Comandos, opções e exemplos continuam os mesmos. O ebook acompanha.

## [0.2.1] - 2026-11-25

### Alterado

- README e página do npm com a apresentação nova: o Designfy como memória de design para o agente de código, com o viewspec guardando as escolhas de interface do projeto.
- Guia do usuário revisado pelas regras editoriais da Promovaweb, sem mudança de comandos, opções ou exemplos; o ebook acompanha.

## [0.2.0] - 2026-11-25

### Adicionado

- Repositório público, sob a licença AGPL-3.0.
- Pacote npm `@promovaweb/designfy` (`npm i -g @promovaweb/designfy`): baixa o binário da plataforma na GitHub Release da mesma versão, confere o SHA-256 e guarda em cache.
- Marca completa: ícone (quadro de interface com o componente âmbar e o rastro de movimento), variantes clara e escura, ícone de aplicativo, favicons de 16 a 512 px e prévia social do GitHub.
- `bun run release <versão>`: confere a árvore, a tag e o changelog, atualiza as versões, regenera os arquivos e só faz commit e tag depois de `bun run validate` passar.
- Skill `designfy-design-system`: referência `tema-existente.md` para escalas próprias, Tailwind 3, pares em `theme.pairs` e tokens do Astrofy.

### Alterado

- O valor de superfície `system` passa a se chamar `webapp`, no catálogo, no registro, nos filtros, na TUI e no viewspec. `system` continua aceito, com aviso na validação.
- Guia do usuário, ebook, README e CONTRIBUTING atualizados para tudo o que entrou de 0.1.3 a 0.1.6, sem caminhos pessoais.
- Skill `designfy-components`: a referência do registro lista os onze itens novos e as variantes.
- Skills `designfy-review`, `designfy-responsive` e `designfy-design-system`: capturas com `--theme light,dark`, `--hide` e `--scroll-budget`, e leitura do manifesto novo.

### Corrigido

- `doctor` deixa de avisar sobre credenciais, que o Designfy não usa.

## [0.1.6] - 2026-11-25

### Corrigido

- Três textos do catálogo de interface com palavras vetadas pelas regras de escrita das skills, que chegavam à referência gerada `catalogo-de-interface.md`.
- `skills:lint` passa a conferir também as referências geradas; o erro aponta a fonte a corrigir.

## [0.1.5] - 2026-11-25

### Adicionado

- Estudo da landing Founders, a primeira página real lida por inteiro: ordem das 21 seções com a pergunta que cada uma responde, anatomia, movimento, celular, o que copiar e o que não copiar (`skills/designfy-websites/references/estudos/`). Os estudos de telas de sistema ganham pasta própria em `skills/designfy-webapps/references/estudos/`, com o mesmo formato.
- Onze itens novos no registro, em Astro e React, extraídos da landing: `pixel-stage` (mosaico de pixels em canvas, com pausa por teclado e versão parada), `hero-pixel`, `feature-rows`, `milestone-timeline`, `profile-split`, `offer-card` (prazo com contagem regressiva e vagas), `audience-fit`, `numbered-checklist`, `outcome-grid`, `detail-card` e `statement-stats`. Variantes novas em `faq` (`stickyIntro`), `cta-band` (segunda ação), `testimonial` (carrossel responsivo), `pricing-table` (`single`) e `marquee` (`accent`). O catálogo de interface passa a 91 padrões.
- Integração com o Astrofy e o Specsfy: `status`, `doctor` e `project_status` reconhecem os dois; o viewspec de tela ganha o campo `trackedBy`, validado, para ligar a sitespec do Astrofy ou a spec do Specsfy; a skill `designfy` ganha as referências `integracao-astrofy.md` e `integracao-specsfy.md`; o Specsfy entra no catálogo de skills.
- Escolha do arquivo de tema por `paths.theme`, pelo `tokensFile` do guia ou pela busca que prefere as entradas convencionais; `init --theme-path`.
- `theme check` em modo `custom` para projetos com escalas próprias: mede os pares de `theme.pairs` no `designfy.json` ou os pares semânticos comuns, sem exigir os papéis do shadcn.
- Captura que vê a página inteira: rola antes do print para disparar revelações e imagens preguiçosas, esconde as barras de desenvolvimento (Astro, Vite, Next.js), aceita `--hide`, `--scroll-budget`, `--no-scroll` e vários temas em `--theme light,dark`; o manifesto registra passos, imagens incompletas e orçamento.

### Alterado

- A skill `designfy-systems` passa a se chamar `designfy-webapps`.

## [0.1.4] - 2026-11-24

### Corrigido

- `docs/opencli.json` regenerado com a versão nova. A tag 0.1.3 falhou no CI por esse arquivo e saiu sem binários; a 0.1.4 traz o mesmo conteúdo, com os binários.

## [0.1.3] - 2026-11-24

### Adicionado

- Leitura de tema em projetos Tailwind 3: CSS com `@tailwind base`, imports locais e `tailwind.config.*` (cores aninhadas, fontes, raios, sombras, telas, curvas e keyframes), com valores `rgb(var(--x) / <alpha-value>)` e `hsl(var(--x))` resolvidos. `theme show`, `status` e `doctor` informam a versão do Tailwind e os arquivos lidos.
- Opção global `--project <dir>` (`-C`) e variável `DESIGNFY_PROJECT`, para operar um projeto a partir de outra pasta; no servidor MCP, argumento `project` por chamada.
- Referência `projeto-existente.md` na skill `designfy`: num projeto com telas, tema ou regras de design, o primeiro passo é ler e documentar o que existe, com a fonte de cada regra, sem mudar tema nem dependências.

### Alterado

- `components add` recusa projeto em Tailwind 3 com o código 10 e explica a migração; `--allow-tailwind3` copia mesmo assim.
- Os modelos de viewspec trazem a liberação de linha longa do markdownlint, porque o contrato lê uma regra por linha.

## [0.1.2] - 2026-11-24

### Adicionado

- Vinte presets de fundo vindos do catálogo do GradientDeck, convertidos para
  os papéis do tema como os demais. O total passa a 334 presets, com 257
  desenhos distintos. A origem está em
  `skills/designfy-design-system/references/backgrounds/NOTICE.md` e em
  `THIRD-PARTY-NOTICES.md`: a fonte não publica licença, e a inclusão foi
  escolha da Promovaweb em 24/11/2026.
- Campo `source` (`reactbd` ou `gradientdeck`) em cada entrada de
  `registry/shared/backgrounds/presets.json`.

### Alterado

- Catálogo de fundos, galeria de `examples/backgrounds/` e o guia do usuário
  com as contagens novas.

## [0.1.1] - 2026-11-24

### Adicionado

- Componentes de site no registro, em React e Astro: `site-header` (com o
  menu do celular), `site-footer`, `announcement-bar`, `hero-centered`,
  `hero-media`, `feature-grid`, `bento-grid`, `feature-split`, `steps`,
  `stats-band`, `counter`, `logo-marquee`, `marquee`, `testimonial`,
  `pricing-table`, `comparison-table`, `faq`, `cta-band`,
  `newsletter-form`, `card` e `theme-toggle`.
- Componentes de conteúdo, em React e Astro: `prose` (com
  `designfy-prose`), `article-header`, `table-of-contents`,
  `reading-progress`, `post-card`, `post-list`, `author-box`, `callout`,
  `code-block`, `figure` e `video-embed` com fachada.
- Componentes de sistema em React: `app-shell`, `page-header`,
  `stat-card`, `chart-card`, `data-table`, `filter-bar`,
  `description-list`, `activity-feed`, `form-layout`, `stepper`,
  `file-upload`, `empty-state`, `error-state`, `settings-layout`,
  `settings-section` e `auth-card`.
- Apps de exemplo que instalam os componentes pelo CLI: `examples/astro-site`
  (home, landing page e preços), `examples/astro-blog` (listagem, categorias
  e artigo), `examples/react-site` e `examples/react-system` (dashboard,
  pedidos, formulário, detalhe, configurações e entrada).
- Teste das tools do MCP por stdio (`tests/mcp-designfy.test.ts`).

### Alterado

- Guia do usuário e ebook atualizados para a TUI em menu de cartões, as onze
  skills e os itens do registro.
- README, CONTRIBUTING, AGENTS, RELEASING e avisos de terceiros escritos para
  o Designfy.
- `readOnlyHint` declarado em todas as tools de leitura herdadas do kit.

### Corrigido

- Testes da TUI com tempo de espera maior, para máquinas lentas de CI. A
  release 0.1.0 saiu sem binários por essa falha.

## [0.1.0] - 2026-11-24

Primeira versão do Designfy, o framework visual da Promovaweb para sites em
Astro e sistemas em React, criado a partir do Termfy Starter Kit 0.13.4.

### Adicionado

- Onze skills: `designfy` (orquestradora, chamada com o pedido de
  interface), `designfy-viewspec`, `designfy-design-system`,
  `designfy-components`, `designfy-motion`, `designfy-websites`,
  `designfy-content`, `designfy-systems`, `designfy-responsive`,
  `designfy-accessibility` e `designfy-review`, cada uma com referências,
  modelos e checklists.
- Viewspec, a especificação de interface: o guia `VIEWSPEC.md` na raiz do
  projeto (preferências, diretrizes, padrões e aprendizados) e um
  `viewspec/<id>-<slug>/VIEWSPEC.md` por página ou tela. Contrato em
  `docs/viewspec.md` e commands `viewspec guide`, `list`, `show`,
  `progress` e `validate`.
- Catálogo de interface com 80 componentes comuns de sites e de sistemas
  (`catalog list`, `show` e `search`), lido pelas skills para escolher os
  fragmentos de cada tela.
- Registro de componentes para React e Astro no formato do shadcn, embutido
  no binário, com `components list`, `show` e `add`. Todo item usa só os
  papéis do tema do Tailwind; `registry:check` recusa cor e fonte literais.
- Base do registro: `designfy-theme` (tokens em OKLCH no formato do shadcn),
  `designfy-motion` (animações, revelações e utilidades de movimento, com
  versão parada), `reveal`, `section`, `hero-split` e `background`.
- 314 presets de fundo (241 distintos) convertidos para os papéis do tema,
  a partir do catálogo MIT do ReactBD BG e do Pattern Craft, com galeria em
  `examples/backgrounds/`.
- Tema e paleta: `theme show` e `theme check` leem o tema do Tailwind do
  projeto e medem o contraste; `palette generate`, `wheel` e `contrast`
  geram escalas pela roda de cores, com WCAG 2.2 e APCA.
- Capturas com o Playwright em celular, tablet e desktop: `capture run` e
  `capture list`, com manifesto que aponta estouro horizontal e erros de
  console.
- Projeto: `init`, `status`, `skills list|install|update|remove` (internas
  e externas, entre elas Hallmark e shadcn), `deps list|check|install` (45
  bibliotecas em 18 grupos, com versões conferidas no npm) e
  `mcp servers|setup` para Claude Code, Codex, OpenCode, Cursor e Gemini
  CLI.
- TUI no padrão de design do Hub: Home em grade de cartões numerados com
  resumo vivo de cada módulo, faixa de próximo passo, módulos de tema,
  catálogo, componentes, skills, dependências, MCP, viewspecs e capturas,
  temas `terminal`, `night` e `day`, e quadros de referência versionados.
- Servidor MCP com 30 tools e o modo `--read-only`.
- Guia do usuário em `docs/user/` e ebook em PDF e EPUB.
- Marca em `brand/`: logo, paleta, tokens e guia de estilo.
- Scripts `skills:sync`, `skills:lint`, `registry:embed`,
  `registry:check` e `backgrounds:build`.

### Alterado

- Licença passa a GNU AGPL 3.0. Avisos de terceiros em
  `THIRD-PARTY-NOTICES.md`.
- Novo exit code 10 (`CHECK_FAILED`) para conferência reprovada.
