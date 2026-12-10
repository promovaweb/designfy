# Padrão Promovaweb

Direção visual padrão do Designfy, consolidada a partir do SetupVibe web e do
painel do Specsfy v2. Os dois sistemas compartilham a mesma estrutura,
tipografia, densidade, bordas, estados e movimento; diferem apenas na paleta
(`default` em Marinho e variante `[data-theme="teal"]` em verde-água). Quando
um projeto não traz tema próprio nem direção explícita, esta referência define
o ponto de partida.

## Linguagem visual SaaS

A interface é informativa, reconhecível e operacional. A identidade nasce da
combinação entre tipografia, contraste, ritmo, linguagem do domínio, hierarquia
dos dados e tratamento dos estados, sem depender de decoração.

- Mostre primeiro a pergunta ou tarefa que a tela responde, depois o resumo, os
  dados e as ações.
- Use densidade adequada ao trabalho recorrente, com respiro entre grupos e
  leitura confortável em celular e desktop.
- Prefira nomes reais do domínio a rótulos genéricos como "Item", "Dados" ou
  "Ação".
- Exiba unidade, período, origem, atualização e consequência sempre que o dado
  precisar desse contexto.
- Preserve posição, filtros, aba ativa e valores preenchidos depois de erro ou
  retorno de detalhe.
- Diferencie ação primária, secundária e destrutiva por posição, hierarquia e
  papel semântico. Uma única ação primária preenchida por tela ou diálogo.
- Um destaque de cor por região: estado em ordem usa indicação discreta; pílula
  colorida fica reservada ao que pede atenção.

## Shell e layout fluido

Telas de sistema ocupam toda a largura útil entre a barra lateral e a borda da
janela, de 1366 a 2560 px.

- **Sem container de largura máxima nas telas de sistema.** Use `df-fluid` ou
  largura total com respiro lateral (`--spacing-gutter`, 20 px). A medida de
  leitura (`df-measure`, 68 ch) mora dentro do cartão, no texto corrido e em
  formulários curtos, nunca cercando a página inteira.
- **Grade de 12 colunas a partir de `xl`**, ganhando colunas em `xl` (1280 px),
  `2xl` (1536 px) e `3xl` (1920 px). Cartões da mesma linha mantêm a mesma
  altura (`h-full`) e o mesmo intervalo (`--spacing-gutter`, 20 px). Entre
  blocos da página, use `--spacing-section` (24 px).
- **Sem lateral direita em telas de trabalho de coluna única.** Reserve a
  coluna lateral auxiliar apenas para telas de detalhe ou quando houver
  conteúdo complementar real; não adicione painéis laterais vazios ou
  decorativos.
- **Barra lateral escura nos dois modos** (`--sidebar`, largura expandida de
  272 px em `--sidebar-width` e recolhida de 64 px em
  `--sidebar-width-collapsed`). Agrupa módulos por área com rótulo, ícone,
  marcador ativo em cápsula preenchida (`sidebar-primary` com
  `sidebar-primary-foreground`), contador de pendências quando aplicável e
  rodapé com versão ou estado. No celular, abre como gaveta.
- **Barra superior** (`--header-height`, 56 px) com breadcrumb completo
  (incluindo equipe ou projeto ativo e tela atual com `aria-current="page"`),
  indicador de conexão ao vivo (`df-live-dot` com palavra, nunca só ponto),
  seletor de tema e conta.
- **Cabeçalho de página (`PageHeader`)** com ícone semântico ao lado do `h1`,
  título orientado à tarefa, descrição curta e ações à direita. Todo botão de
  ação leva ícone `lucide-react` e texto; no celular, ações secundárias ficam
  em menu ou recolhem o texto mantendo nome acessível.
- **Um foco por visão:** no máximo uma faixa de resumo compacta e um conteúdo
  principal visíveis na primeira dobra de 1366 por 768 px. Sub-visões de um
  módulo moram no submenu da barra lateral (com abas no topo apenas quando a
  barra está recolhida ou no celular), evitando abas duplicadas.

## Superfícies, bordas e raios

Três degraus claros de superfície e duas intensidades de borda:

| Papel | Uso |
| --- | --- |
| `background` | Fundo da página (`paper`). |
| `card` | Cartões e painéis (`raised`), com borda de 1 px em `border`, raio `rounded-lg` (12 px) e sem sombra (`--shadow-card: none`). |
| `muted` | Cabeçalho de tabela, trilho de medidor, faixas secundárias e hover (`well`). |
| `border` | Separação discreta entre superfícies e linhas. |
| `border-strong` / `input` | Contorno de campo, select, toggle, grupo segmentado e botão de contorno, com contraste mínimo de 3:1 contra o fundo. |
| `shadow-overlay` | Sombra reservada a camadas flutuantes: diálogos, menus, popovers e barras fixas de lote. |

- **Sem cartão dentro de cartão.** Agrupe conteúdo interno com espaço, título e
  divisória fina, nunca empilhando bordas redundantes.
- **Sem borda lateral colorida como marcador de estado.** Não use `border-l-2`
  nem `border-l-4` colorida em eventos ou linhas de lista. Use pílula ou cartão
  com superfície suave `*-soft`, borda uniforme de 1 px `*-line`, símbolo e
  palavra do estado.
- **Raios por nível** (derivados de `--radius: 0.75rem`): `rounded-sm` (6 px)
  para selos, chips e teclas `kbd`; `rounded-md` (8 px) para botões, campos e
  itens de menu; `rounded-lg` (12 px) para cartões e painéis; `rounded-xl`
  (16 px) para folhas e diálogos amplos.

## Tipografia e densidade

Três famílias servidas localmente pelo projeto, sem CDN externo:

- **Títulos e marca (`font-heading`):** Space Grotesk, tracking `-0.02em`
  (`-0.025em` em `h1`), peso 700 em títulos principais e 600 em subtítulos.
- **Corpo e controles (`font-sans`):** Inter, peso 400 no texto corrido e 500 a
  600 em rótulos e botões.
- **Código, IDs, versões, teclas e números comparáveis (`font-mono`):**
  JetBrains Mono, sempre com `tabular-nums` (`df-figure`) em tabelas, contadores
  e faixas de resumo.

Regras de escala e altura de controles:

- Piso de leitura em `text-xs` (13 px); nada menor que isso em rótulos ou
  metadados.
- Números de faixas de resumo usam `text-figure` (21 px, altura de linha 1.25)
  em `font-mono` com algarismos tabulares. Código inline usa `text-code`
  (`0.9375em`).
- Controles mantêm altura confortável de 36 a 40 px no desktop e alvo mínimo de
  44 por 44 px (`min-h-11`) em toque.

## Tabelas e seleção

- A tabela mora dentro do cartão, ocupando toda a largura disponível, com
  filtros no cabeçalho do cartão ou em barra dedicada acima dela.
- **Switch no lugar de checkbox.** Toda escolha binária usa `Switch`
  (`role="switch"`), inclusive na seleção de linhas e no "selecionar todos" do
  cabeçalho da tabela. Evite `type="checkbox"` e `role="checkbox"` na web.
- Até seis colunas de dado mais a coluna de ações; detalhes adicionais ficam em
  painel lateral ou linha expansível.
- Números e datas usam `tabular-nums` e `whitespace-nowrap`; texto longo corta
  com reticências e expõe o valor completo em `title` ou detalhe.
- No celular, a tabela vira lista de cartões ou rola apenas dentro do próprio
  bloco, sem rolagem horizontal na página.
- Estado de filtro, busca, ordenação, página e aba permanece na URL.

## Formulários e configurações

- Seções separadas com coluna de contexto à esquerda (título e explicação) e
  painel de campos à direita, em duas colunas nos breakpoints largos e uma
  coluna no celular.
- Labels sempre visíveis, nunca substituídos por placeholder. Ajuda curta junto
  ao campo.
- Validação destaca o campo com `destructive`, exibe a mensagem abaixo ligada
  por `aria-describedby` e leva o foco ao primeiro erro após envio, preservando
  todos os valores preenchidos. Com vários erros, inclua resumo clicável no
  topo.
- Botão de envio informa ocupado (`aria-busy` com spinner), sucesso e falha sem
  duplicar requisições. Alterações não salvas protegem a saída.
- Ajustes imediatos de configuração usam uma linha por opção: título e
  explicação à esquerda, `Switch` à direita, com retorno de gravação próximo ao
  controle.

## Gráficos, vazios, erros e estados

- **Estados completos em toda região:** carregando (esqueleto na forma do
  conteúdo com `df-skeleton-wait` para evitar flash em respostas rápidas),
  vazio, erro, sucesso, parcial e sem permissão.
- **Estado vazio:** caixa tracejada (ou integrada ao cartão quando já
  enquadrada) com ícone discreto, o que falta, o motivo em linguagem do domínio
  e a ação que resolve.
- **Estado de erro:** o que falhou, ação de recuperação imediata ("Tentar
  novamente") e código de suporte quando existir.
- **Estado nunca só por cor:** combine símbolo ou ícone, cor semântica
  (`success`, `warning`, `destructive`, `info` com `*-soft` e `*-line`) e
  palavra clara.
- **Gráficos:** usam apenas `chart-1` a `chart-5`, `chart-ref` e `chart-grid`,
  com contraste mínimo de 3:1 sobre `card`, alternativa textual ou tabular e
  valores reais vindos dos dados do projeto.

## Movimento

Toda tela traz movimento com função: entrada das seções, resposta ao toque,
troca de estado ou atualização de dado vivo.

- Durações e curvas vêm dos tokens de `designfy-theme.css`:
  `--duration-instant` (120 ms), `--duration-fast` (150 ms), `--duration-base`
  (220 ms), `--duration-slow` (360 ms), `--duration-draw` (400 ms),
  `--duration-wait` (150 ms) e `--stagger` (45 ms). Nenhuma interação de sistema
  ultrapassa 400 ms.
- Anime apenas `transform`, `opacity`, `clip-path`, `mask` e
  `background-position`.
- Laços ficam restritos ao ponto "Ao vivo" (`df-live-dot`) e a indicadores de
  progresso.
- Todo movimento tem versão parada em `prefers-reduced-motion: reduce`, tanto
  no CSS (`designfy-motion.css`) quanto em componentes React
  (`useReducedMotion()`).

## Revisão visual

Toda tela passa por revisão visual em celular (390 px) e desktop (1366 e
1920 px), nos temas claro e escuro, com conteúdo curto e longo, conferindo:

1. Bordas, espaçamentos (`--spacing-gutter` e `--spacing-section`), alinhamento
   e mesma altura entre cartões da mesma linha.
2. Tipografia (família, peso, escala, algarismos tabulares e quebra de texto).
3. Contraste AA verificado por `designfy theme check`, foco visível por teclado
   e alvos de 44 px no celular.
4. Ausência de rolagem horizontal, estados completos (carregando, vazio, erro)
   e versão parada em movimento reduzido.
