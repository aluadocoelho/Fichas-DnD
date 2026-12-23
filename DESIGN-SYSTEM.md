# Design System: Ficha D&D 5e (`Astrolábio` v2.0)

> Nota: `design-system.html` e `variantes.html` ainda exibem o visual antigo (`Runa Fosca` v1.2); a referência viva do `Astrolábio` v2.0 é o próprio `index.html`.

Especificação única de parâmetros visuais fixos usados em `index.html` (commits `91dfe77` e `b3cc554`). A organização de abas, a arrumação dos blocos e os ícones SVG continuam os mesmos da base anterior.

Biblioteca de ícones: [`icones.html`](icones.html) · Prévias antigas: [`design-system.html`](design-system.html) e [`variantes.html`](variantes.html)

---

## 1. Espaçamento (grade base de 4 px)

A camada base define estes tokens; na camada `Astrolábio` v2.0 alguns vãos maiores de layout usam valores próprios (detalhados na seção 8).

| Token | Valor | Uso |
|---|---|---|
| `--sp-1` | `4px` | micro-gaps (ícone e texto, label e valor) |
| `--sp-2` | `8px` | gaps compactos entre controles na mesma linha |
| `--sp-3` | `12px` | padding de controles/linhas, gap interno de bloco |
| `--sp-4` | `16px` | padding interno base, gap padrão de seção |
| `--sp-5` | `20px` | padding lateral/superior base do `body` |
| `--sp-6` | `24px` | gap entre seções na `.card` |
| `--sp-8` | `32px` | referência de respiro amplo da camada base |

---

## 2. Tipografia (3 famílias)

- **Arcana / Números e títulos de destaque (`--font-arcana`):** `"Grenze Gotisch", "Palatino Linotype", "Book Antiqua", Georgia, serif`
  - Carregada via Google Fonts apenas no peso `600`.
  - Nos números (modificadores, CA, PV, medalhão e conjuração), usa `font-variant-numeric: lining-nums`.
- **Display / Herança D&D (`--font-serif`):** `"Palatino Linotype", "Book Antiqua", Georgia, serif`
  - Usada em abas (`.tab-btn`), `strong` da faixa `.ref-info` e elementos da camada base que não foram trocados para `--font-arcana`.
- **Interface e leitura (`--font-sans`):** `"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif`
  - Carregada via Google Fonts (`400;500;600;700`) com fallback local, sempre com `font-variant-numeric: tabular-nums` em valores numéricos.

### Escala de pesos fixos (`400 / 500 / 600 / 700`)
- `--fw-regular: 400`: corpo de texto, perícias, inputs, descrições e dicas.
- `--fw-medium: 500`: abas inativas, rótulos, nomes de cartão e botões secundários/compactos.
- `--fw-semi: 600`: `--font-arcana`, aba ativa, totais, badges e botões principais.
- `--fw-bold: 700`: destaques pontuais da camada base (ex.: `.dk-val`, contadores).

### Usos e tamanhos reais de `--font-arcana` (todos em peso `600`)

| Elemento | Tamanho | Detalhe |
|---|---|---|
| Nome do personagem (`.id-name:not(.empty)`) | `clamp(42px, 7cqi, 62px)` | `line-height: 0.95` |
| Classe de armadura (`.stat-ac input`) | `58px` | `46px` em `<= 480px`, `lining-nums` |
| Pontos de vida (`.hp-field input`) | `46px` | altura `50px`, `lining-nums` (separador `.hp-sep`: `30px`) |
| Modificador de atributo (`.dnd-attrs .mod-btn`) | `clamp(27px, 8.6cqi, 38px)` | `line-height: 1`, `lining-nums` |
| Atributos de conjuração (`.spell-head .stat-box :is(.stat-val, .stat-roll)`) | `34px` | `lining-nums` |
| Leitura de carga (`.load-readout`) | `32px` | `line-height: 40px` |
| Título de janela (`.modal-box h3`) | `25px` | sem uppercase nem letter-spacing |
| Títulos de bloco (`.card h2`) | `23px` | `line-height: 1.1`, cor `--text`, sem uppercase |
| Título da janelinha da mochila (`.store-pop .sp-head h4`) | `23px` | `line-height: 1.1` |
| Valor de PV no medalhão (`.dock-btn .hud-val`) | `23px` | `lining-nums` |
| Nível de espaço de magia (`.slot-lv`) | `20px` | cor `--rune` |
| Inicial no centro do astrolábio (`.astro-foto`) | `13cqi` | `line-height: 1`, cor `--rune` |

### Tokens de tamanho da camada base

| Token | Tamanho | Altura de linha | Peso | Uso |
|---|---|---|---|---|
| `--fs-display` | `28px` | `1.15` | `700` | referência base (no nome, substituído por `--font-arcana`) |
| `--fs-stat` | `24px` | `1.1` | `600` | referência base (em CA/PV/atributos, substituído por `--font-arcana`) |
| `--fs-lg` | `16px` | `1.25` | `600` | totais de rolagem e números médios (ex.: `.slot-total`) |
| `--fs-md` | `14px` | `1.45` | `400/500` | corpo, perícias, inputs, linhas do `#dockMenu` |
| `--fs-sm` | `13px` | `1.35` | `500/600` | botões, rótulos secundários (`.coll-badge`), texto de apoio |
| `--fs-xs` | `11px` | `1.25` | `500/600` | rótulos pequenos, badges, `.stat-ac label` em `<= 480px` |

---

## 3. Regra do Ornamento e Formas

> **Regra do ornamento:** o arabesco aparece apenas no anel da roda de atributos (`drawAstro`). A moldura da folha é linha fina com os quatro cantos côncavos e a estrela de quatro pontas (`--canto`). Todo o restante se organiza por espaço, linha fina (`--linha` e `--linha-fraca`) e tamanho do número, sem caixas. Todo enfeite precisa ter função ou ficar nesses dois lugares. Os ícones são sempre os já existentes, sem símbolos novos. O menu de abas e os blocos que arrastam e recolhem permanecem como estão.

| Elemento | Forma / Raio | Uso |
|---|---|---|
| Folha principal (`.card`) | `border-radius: 0` | Moldura com linha fina interna (`--in: 14px`, `7px` em `<= 720px`) interrompida pelos 4 `.canto` (`44px × 44px`) |
| Menu de abas (`.tabs`, `.tab-btn`) | `border-radius: 0` | Barra plana com `border-bottom: 1px solid var(--linha)`; aba ativa marcada por losango `9px × 9px` girado em `45°` |
| Botões principais e `.cat-item` | `border-radius: 0` com máscara côncava (`--c: 7px`) | `.s-btn`, `.q-btn`, `.primary-btn`, `.secondary-btn`, `.add-btn` dentro de `.card` e `.cat-item` usam quatro recortes circulares nos cantos |
| Campos de escrita e listas | `border-radius: 0`, sem caixa | `border-bottom: 1px solid var(--linha)` em campos; `border-bottom: 1px solid var(--linha-fraca)` em `.coll-card`, `.prof-row`, `.slot-row`, `.sp-card` e `.ref-strip` |
| Modais e janelinhas | `border-radius: 0` | `.modal-box` com `border: 1px solid var(--linha)`; `#dockMenu` e `.store-pop` com `border: 1px solid var(--linha)` e `outline: 1px solid var(--linha-fraca)` em `-5px` |
| Moedas e medalhões | `border-radius: 50%` | `.coin` (borda dupla metálica), `.attr-box` na roda, `.astro-foto` e `.dock-btn` |
| Tokens base (`--r-sm` / `--r-md` / `--r-lg` / `--r-pill`) | `8px / 12px / 20px / 999px` | Mantidos como base para controles menores (ex.: `.bloco-grip`, `badge`, dots, `.dice-panel` no celular) |

---

## 4. Alturas Fixas de Controles

| Token / Classe | Valor | Uso |
|---|---|---|
| `--h-xs` | `24px` | `pr-extra`, `.bloco-grip`, `.coll-badge` |
| `--h-sm` | `32px` | `.stat-roll`, `.s-btn`, `.q-btn`, botões de filtro |
| `--h-md` | `40px` | `input[type="text|number"]`, `select`, botões padrão |
| `--h-lg` | `48px` | referência base para campos hero |
| `.dock-btn` | `58px × 58px` | medalhão do menu retrátil (anel de PV interno com `48px`) |
| `.stat-ac input` | `58px` (`46px` em `<= 480px`) | número da CA dentro do escudo |
| `.hp-field input` | `50px` (largura `72px`) | PV atual, máximo e temporários |
| `.tab-btn` | `46px` (`50px` em `<= 720px`) | abas do menu fixo |
| `.dnd-stats .stat-box` | `min-height: 42px` | linhas da lista de combate ao lado do escudo |
| `.coll-header` | `min-height: 46px` | cabeçalho de itens recolhíveis nas listas |
| `.dock-row` | `min-height: 48px` (`58px` em `.dock.dropping .store-fab`) | linhas de atalho do `#dockMenu` |

- **iOS Safari (evita zoom automático no foco):** em `@media (pointer: coarse)`, `input, select, textarea { font-size: 16px; }`.
- Os antigos tiles de `min-height: 112px` saíram de Atributos (agora roda circular) e de Combate (agora escudo + lista).
- **Sem spinners nativos** (`input[type="number"]`): apenas números limpos e centralizados.

---

## 5. Ícones e Indicadores

| Token | Valor | Uso |
|---|---|---|
| `--ico-sm` | `16px` | botões, badges, linhas (`h2 .ico .ic` usa `18px` no `Astrolábio` v2.0) |
| `--ico-md` | `20px` | abas no celular (`<= 720px`), `.theme-btn`, navegação |
| `--ico-lg` | `24px` | catálogo, cabeçalhos de modal |

- Espessura fixa de traço SVG: **`1.75px`**, `viewBox="0 0 24 24"`, `stroke-linecap="round"`, `stroke-linejoin="round"` (em `.dock-row > .ic`, `21px` com `stroke-width: 1.6`).
- Indicadores de proficiência (`.prof-dot`): **`16px`** visual (`::before` com área de toque de cerca de `40px` em `@media (pointer: coarse)`).
- Indicadores de morte (`.ds-dot`): **`20px`** visual (área de toque de cerca de `40px` em `@media (pointer: coarse)`).

---

## 6. Cores e Superfícies (WCAG AA `>= 4.5:1`)

| Token | Escuro (`Astrolábio`) | Claro (`Astrolábio` papel) | Uso |
|---|---|---|---|
| `--bg` | `#0b0d14` | `#e4ded2` | Fundo da página |
| `--frame` | `#11141e` | `#f5f1e8` | Folha principal e `.tabs` (opaco, sem blur) |
| `--frame-solid` | `#11141e` | `#f5f1e8` | Modais, `#dock`, `#dockMenu`, `.store-pop`, `.undo-bar`, `.cat-tier` |
| `--linha` | `rgba(223, 180, 111, 0.24)` | `rgba(123, 83, 22, 0.30)` | Moldura da folha, linhas de títulos `h2`, campos de escrita e bordas de janelas |
| `--linha-fraca` | `rgba(255, 255, 255, 0.085)` | `rgba(42, 38, 32, 0.13)` | Divisórias internas entre linhas de lista, combate e menu retrátil |
| `--canto` | SVG `#dfb46f` | SVG `#7b5316` | Quatro cantos côncavos (`44px × 44px`) com estrela de 4 pontas |
| `--surface` | `rgba(255, 255, 255, 0.055)` | `rgba(42, 38, 32, 0.05)` | Fundo suave (ex.: `.astro-foto`, `.add-btn`) |
| `--surface-2` | `rgba(255, 255, 255, 0.10)` | `rgba(42, 38, 32, 0.09)` | Hover/destaque suave da camada base |
| `--border` | `rgba(255, 255, 255, 0.09)` | `rgba(42, 38, 32, 0.11)` | Divisórias legadas da camada base |
| `--track` | `rgba(255, 255, 255, 0.12)` | `rgba(42, 38, 32, 0.13)` | Trilhos de barra e do anel de PV |
| `--text` | `#f2f1f7` | `#24211e` | Texto principal e títulos `h2` |
| `--text-2` | `#c6c8db` | `#4a453e` | Texto secundário |
| `--muted` | `#9096b2` | `#655f56` | Rótulos e notas |
| `--accent` | `#8fa4ff` | `#3b4db8` | Interação, links e foco secundário |
| `--rune` | `#dfb46f` | `#7b5316` | Hexágono/filigrana, escudo da CA, aba ativa, foco principal, medalhão |
| `--rune-soft` | `rgba(223, 180, 111, 0.14)` | `rgba(123, 83, 22, 0.11)` | Hover/foco de linhas, campos e drop de mochila |
| `--ok` | `#61c986` | `#22733e` | Cura, salvo, vida cheia |
| `--danger` | `#e97474` | `#ae2e2e` | Dano, morte, excesso de carga |
| `--sp` | `#b38cff` | `#643cb8` | Magia / espaços |

- **Cores de apoio do Astrolábio e das moedas:**
  - PV intermediário na roda (`.vida.warn`): `#d9a530`; PV temporários (`.temp` e `.dk-val em`): `#4dd0e1` (escuro) e `#127a88` (claro no menu).
  - Moedas (`.coin` com `--metal`): cobre `#c27a46`, prata `#a9b3c1` (claro `#6f7988`), electro `#6fb3a6` (claro `#3c7f73`), ouro `#d9ab2c` (claro `#9a7400`), platina `#b9c7e6` (claro `#66779f`).

### Flutuantes e `backdrop-filter`
1. **Botões flutuantes unificados no `.dock`:** `.trash-fab`, `.vitals-hud`, `.dice-fab` e o `.store-fab` solto não existem mais como botões flutuantes separados. Tudo fica em um único medalhão `<nav class="dock" id="dock">` (`z-index: 8600`, `58px × 58px`) com o menu `#dockMenu` (`244px`).
   - Posição salva em `localStorage` na chave **`dndDockPos`** (`{ side: 'l' | 'r', y }`), com ímã nas laterais.
   - O losango indicador no medalhão fica em `--danger` quando alguma mochila passa do peso (`.dock.heavy`).
   - Ao abrir qualquer modal, o `.dock` fica oculto (`body:has(.modal:not([hidden])) .dock`).
   - No celular (`<= 768px`), encolhe na lateral ao rolar para baixo (`body.hide-floaters`).
   - Arrastar um cartão do Inventário abre `#dockMenu` apenas com as mochilas de carga (`.dock.dropping`).
   - Fundo sólido `--frame-solid` em `.dock-btn`, `.dock-menu`, `.store-pop`, `.modal-box`, `.undo-bar`, `#toastBox`, `.cat-tier` e no anel de `.prof-dot[data-state="2"]`.
2. **Onde ainda há `backdrop-filter`:** na camada `Astrolábio` v2.0, o blur foi removido de `.card`, `.tabs`, `.modal-box` e `.store-pop` (`backdrop-filter: none`). Ainda mantêm blur na camada base: `.modal` (`blur(8px)` no fundo escurecido), `.dice-panel` (`blur(22px) saturate(140%)`, com fundo `rgba(20, 24, 38, 0.80)` escuro / `rgba(242, 238, 230, 0.88)` claro), `.theme-btn` (`blur(16px)`, fundo `--frame`) e `#installBanner` (`blur(10px)`). O fallback opaco com `@supports not (backdrop-filter: blur(1px))` e `@media (prefers-reduced-transparency: reduce)` continua ativo para esses elementos.

---

## 7. Camadas (`z-index`)

| Valor | Elemento |
|---|---|
| `0` | Fundo (a antiga marca d'água `body::before` foi desativada em `Astrolábio` v2.0: `background-image: none`) |
| `1` | `.chars-wrap` e `.card` |
| `40` | Menu de abas fixo (`.tabs`) |
| `8000` | Banner de instalação (`#installBanner`) |
| `8600` | Menu retrátil unificado (`.dock` e `#dockMenu`, que reúne `#vitalsHud`, `#diceFab`, `#diaryFab`, `#storeFabs` e `#trashBtn`) |
| `8700` | Mesa de dados (`#dicePanel`) |
| `8800` | Janelinha da mochila (`#storePop`, acima da mesa de dados) |
| `9400` | Fantasma de arraste de bloco (`.bloco-ghost`) |
| `9500` / `9600` / `9998` / `9999` | Efeitos de morte e flash (`#deathVignette`, `#deathClose`, `#vitalFlash`, `#deathOverlay`) |
| `10001` | Modais (`.modal`) |
| `10002` | Toasts (`#toastBox`) |
| `10003` | Janela de confirmação (`#confirmModal`) e fantasma de item (`.cat-ghost`) |
| `10004` | Barra de Desfazer (`.undo-bar`, acima dos modais) |

Em `<= 999px` ou com `body.dice-open`, `.undo-bar` e `#toastBox` sobem para `bottom: 88px` para não cobrir o medalhão `.dock`.

---

## 8. Regras de Layout

- **Folha principal (`.card`) e barra de personagens (`.chars-wrap`):**
  - `max-width: 1060px`; em `@media (min-width: 720px)`, `max-width: min(1060px, calc(100vw - 152px))` para reservar a faixa do medalhão `.dock`.
  - Padding interno da `.card`: `44px 48px 48px` no computador (`26px 22px 34px` em `<= 720px`).
  - Em `<= 480px`, `body` usa `padding-inline: 6px`.
- **Colunas de blocos:** em `@container sheet (min-width: 720px)`, 2 colunas (`minmax(0, 1fr)` cada) com `gap: 52px` entre colunas e `34px` entre blocos (`gap: 30px` em `<= 720px`).
- **Identidade (`.id-banner`):** sem caixas e sem `.id-photo` (a foto ou inicial passa para o centro da roda de atributos, em `.astro-foto`).
- **Atributos em roda (`drawAstro`):**
  - `.dnd-attrs` com `max-width: 460px; aspect-ratio: 1; margin: 4px auto 0;` (`width: calc(100% + 16px); margin-inline: -8px;` em `<= 480px`).
  - SVG `viewBox="0 0 400 400"` com hexágono (`R = 148`), 2 fios concêntricos (`R ± 15`), anel de arabesco com 44 módulos (`N = 44`) que gira `720 / N` graus ao clicar em `.mod-btn`, 6 medalhões circulares (`r = 48` e anel interno `r = 44.5`), trilho e barra circular de PV (`r = 82`, `stroke-width: 5`) e anel externo de PV temporários (`r = 89`, `stroke-width: 2.4`).
  - Os 6 `.attr-box` são circulares (`width: 24%`), posicionados nos vértices do hexágono. Com `prefers-reduced-motion: reduce`, as transições de `.astro .fili`, `.astro .vida` e `.astro .temp` são desligadas.
- **Combate (`.dnd-stats`):** grade de 2 colunas `minmax(118px, 36%) minmax(0, 1fr)` com `gap: 0 28px` (em `<= 480px`: `31% minmax(0, 1fr)` e `gap: 0 18px`). O escudo `.stat-ac` ocupa `grid-row: 1 / span 5` com `aspect-ratio: 15/18` e SVG de contorno duplo; os outros 5 atributos ficam ao lado como lista com divisória `--linha-fraca`.
- **Moedas (`.coins`):** `5` colunas (`3` em `<= 420px`), cada `.coin` redonda (`aspect-ratio: 1; border-radius: 50%;`) com borda dupla metálica.
- **Menu fixo (`.tabs`):** `position: sticky; top: 0; padding: 6px 0 0; border-bottom: 1px solid var(--linha);` com fundo sólido `--frame` e `html { scroll-padding-top: 72px; }`. No celular (`<= 720px`), as 5 abas ficam todas visíveis em 1 linha, sem rolagem lateral (`overflow: visible; flex: 1 1 auto; flex-direction: column; font-size: 11.5px; min-height: 50px;`, ícones `20px`).

## Mesa de dados
- Qualquer botão com `data-roll` rola na mesa do RollDDie. A ficha manda a fórmula e o motivo e recebe o registro (contrato em rollddie.com.br/embed-codigo); o jogador não anota mais o resultado à mão.
- A rolagem entra no registro com o tipo `dado` e um quarto item com os campos separados (`total`, `formula`, `dados`, `dificuldade`, `aproveitamento`...).
- A CD ou CA só acompanha rolagem de d20, menos iniciativa. O teste contra a morte usa sempre 10.
- Crítico só existe em ataque; nos outros testes o texto diz "20 natural" ou "1 natural".
- Rolagem que termina depois de trocar de personagem é descartada, para não cair no registro errado.
