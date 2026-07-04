# SPEC · KTANA PF "Seu time de vida" — DESIGN SYSTEM & IDENTIDADE VISUAL — v1

- **Data:** 2026-07-04
- **Fase:** GSD FASE 1 · SPEC (seção design system / identidade visual) — documento, NÃO código
- **Autor:** Designer de Branding / Design System (sessão SPEC)
- **Escopo desta SPEC:** consolida os **tokens canônicos reais** extraídos do protótipo (não inventados), especifica os **componentes recorrentes** das 40 telas, define a **identidade visual dos 32 agentes** (Yumi + 8 mentores + 24 especialistas), a **responsividade mobile-first** e as **diretrizes de marca** KTANA. NÃO especifica código/API/banco — apenas o contrato visual que o build (`ktana-pf` Next.js) deve obedecer.
- **Fontes canônicas lidas (anti-alucinação):** protótipo `~/ktana-prototype/pf/` (39 telas + auth) + `~/ktana-prototype/shared.css` (token base) + `~/ktana-prototype/design-system.html` (referência consolidada, 15 seções). Cada token cita `arquivo:linha`. Onde o protótipo diverge, o conflito é **reportado — não resolvido por invenção**.
- **Regra de marca (memória KTANA):** `#000` `#D70030` `Zen Dots`, 100% simbologia japonesa na marca (bushido/kaizen/wabi-sabi, nunca medieval/europeu) — confirmado em `design-system.html:443,452`.

---

## ⚠️ RESSALVA DE FIDELIDADE (anti-alucinação)

O protótipo `pf/` usa **cores literais inline** (não CSS variables — só existe `--ktana-brand: #D70030` em `design-system.html`). Portanto os "tokens" desta SPEC são a **codificação canônica** de valores que hoje estão espalhados literalmente pelas telas. Onde duas telas divergem para o mesmo papel, a SPEC elege a fonte mais autoritativa (`shared.css` > `design-system.html` > tela de maior recorrência) e **marca o conflito**. Nada aqui é inventado: todo valor tem `arquivo:linha` de origem.

---

## 0. TL;DR

KTANA PF é um **app de vida no celular** (mobile-first, `viewport width=device-width` em `landing.html:1`), estética **Apple-ish premium em light mode** (`#F5F5F7`/`#1D1D1F`, `shared.css:39`) com **marca japonesa vermelha** (`Zen Dots` + `#D70030`, `shared.css:32,45`). A exceção deliberada é a **zona de chat "Ambient Glow"**: fundo quase-preto `#0A0A0A` com orbs vermelhos desfocados em movimento (`chat.html:34-58`) — o momento "conversa com a IA" é escuro e vivo; o resto do app é claro e sereno. Três famílias tipográficas com papéis fixos: **Zen Dots** (display/marca), **Satoshi** (body), **Inter** (UI). Container mobile centrado (`max-width: 720px`, o mais recorrente). Sistema de cor por área (8 acentos iOS-like) para a Roda da Vida. Agentes = avatares circulares com gradiente por papel + ícone de linha + nome (Zen Dots/Inter).

---

## 1. TOKENS CANÔNICOS

### 1.1 Cor — Marca (brand)

| Token | Valor | Papel | Origem |
|---|---|---|---|
| `--brand` | `#D70030` | Vermelho KTANA — âncora de toda a identidade, CTA, acento | `shared.css:45`, `design-system.html:499`, `--ktana-brand` |
| `--brand-dark` | `#A60028` | Hover/pressed do brand, fim de gradiente | `design-system.html:500,531` |
| `--brand-deep` | `#73071F` | Gradiente profundo (avatares, botão primário) | `design-system.html:501,467` |
| `--black` | `#0A0A0A` | Fundo dark (chat Ambient Glow, dark mode) | `shared.css:42`, `design-system.html:505` |

### 1.2 Cor — Neutros (Apple-style)

| Token | Valor | Papel | Origem |
|---|---|---|---|
| `--surface` | `#F5F5F7` | Fundo do app (light) | `shared.css:39`, `design-system.html:510` |
| `--white` | `#FFFFFF` | Fundo de card | `shared.css:57`, `design-system.html:511` |
| `--text-1` | `#1D1D1F` | Texto primário | `shared.css:46`, `design-system.html:506` |
| `--text-2` | `#6E6E73` | Texto secundário | `shared.css:47`, `design-system.html:507` |
| `--text-3` | `#86868B` | Texto terciário / descrições | `shared.css:48`, `design-system.html:508` |
| `--text-4` | `#AEAEB2` | Placeholder / meta / disabled | `shared.css:49`, `design-system.html:509` |
| `--border-hairline` | `rgba(0,0,0,0.04)` | Borda de card (1px) | `shared.css:58`, `dashboard.html:171` |
| `--input-border` | `#D2D2D7` | Borda de input | `shared.css:69`, `design-system.html:609` |

**Neutros dark (chat/dark mode):** `--text-w1 #F5F5F7` · `--text-w2 #8E8E93` · `--text-w3 #636366` · `--text-w4 #48484A` (`shared.css:50-53`); card dark `#1C1C1E` borda `rgba(255,255,255,0.04)` (`shared.css:61-65`).

### 1.3 Cor — Semânticas

| Token | Valor | Papel | Origem |
|---|---|---|---|
| `--success` | `#30D158` | Positivo, streak done, correlação + | `design-system.html:515`, `dashboard.html` área Produtividade |
| `--warning` | `#FF9F0A` | Atenção, status "Atenção" | `design-system.html:516`, `dashboard.html:311` |
| `--error` | `#FF3B30` | Erro, input inválido | `design-system.html:517,612` |
| `--info` | `#007AFF` | Informativo | `design-system.html:518` |

> ⚠️ Conflito reportado: Saúde usa `#FF453A` (`dashboard.html:275`) e a semântica Error é `#FF3B30` (`design-system.html:517`) — dois vermelhos-alerta muito próximos. Build deve consolidar: **Error = `#FF3B30`**, **acento de área Saúde = `#FF453A`** (mantidos separados por papel).

### 1.4 Cor — Acentos por Área (Roda da Vida, 8 áreas)

Fonte canônica única: grid de 8 áreas do `dashboard.html:274-341` (todas as áreas num só lugar). Cada acento aparece como `stroke` do ícone + `background` do container a ~6–10% de opacidade.

| Área | Acento | Fundo do ícone | Origem |
|---|---|---|---|
| Saúde | `#FF453A` | `rgba(255,69,58,0.06)` | `dashboard.html:275` |
| Mente | `#BF5AF2` | `rgba(191,90,242,0.06)` | `dashboard.html:284` |
| Carreira | `#D70030` | `rgba(215,0,48,0.04)` | `dashboard.html:293` |
| Finanças | `#BFA730` | `rgba(234,219,98,0.1)` | `dashboard.html:302` |
| Propósito | `#FF9F0A` | `rgba(255,159,10,0.06)` | `dashboard.html:311` |
| Produtividade | `#30D158` | `rgba(48,209,88,0.06)` | `dashboard.html:320` |
| Relacionamentos | `#BF5AF2` | `rgba(191,90,242,0.06)` | `dashboard.html:329` |
| Casa | `#64D2FF` | `rgba(100,210,255,0.08)` | `dashboard.html:338` |

> ⚠️ Conflito reportado (Discovery §4.3 já sinalizou): as telas divergem no acento de área. `dashboard.html` dá **Relacionamentos = `#BF5AF2`** (colide com Mente); `profile.html:235` sugere outro valor. **Decisão para o build:** adotar uma paleta de 8 acentos DISTINTOS (zero colisão) — recomendação de reconciliação: Saúde `#FF453A`, Mente `#BF5AF2`, Carreira `#D70030`, Finanças `#BFA730`, Propósito `#FF9F0A`, Produtividade `#30D158`, Relacionamentos `#FF2D55` (rosa, já presente em `profile.html:284`), Casa `#64D2FF`. **Requer aprovação Julio** — não travar sem confirmação.

### 1.5 Tipografia

3 famílias com papéis fixos (`shared.css:30-36`, `design-system.html:543-562`):

| Família | Papel | Pesos | Origem |
|---|---|---|---|
| **Zen Dots** (`cursive`) | Display, títulos, nome do produto, números grandes (streak/score) | 400 (única) | `shared.css:32`, `habits.html:72`, `landing.html:5` |
| **Satoshi** (self-hosted woff2) | Body, descrições, parágrafos — **default do `<body>`** | 400/500/700 | `shared.css:8-18,25,33`; usado em 39/39 telas |
| **Inter** | UI: botões, inputs, labels, nav, meta, badges | 400/500/600/700 | `shared.css:36,68,78`, Google Fonts `landing.html:1` |

**JetBrains Mono** aparece só em `design-system.html` (valores hex/specs de código) — **não é fonte de produto**, é fonte de documentação técnica. Não incluir no bundle do app.

**Escala tipográfica real (extraída):**

| Uso | Tamanho | Peso/família | Origem |
|---|---|---|---|
| Hero H1 | `clamp(36px, 7vw, 72px)` | Zen Dots 400 | `landing.html:5` |
| Número gigante (streak/score) | `56px` | Zen Dots 400 | `habits.html:72` |
| Título de seção | `20–28px` | Zen Dots 400 | `design-system.html:548-549` |
| Card heading | `16px` | Zen Dots/Satoshi 600 | `design-system.html:550`, `area-saude.html:28` |
| Body / subtítulo hero | `clamp(16px,2vw,20px)` / `15px` | Satoshi 400 | `landing.html:6`, `habits.html:73` |
| Body UI | `14px` | Inter 400 | `shared.css:72`, `design-system.html:554` |
| Label / nav / caption | `11–12px` 500 | Inter | `shared.css:89`, `design-system.html:555` |
| Section label (uppercase) | `10px` 600, `letter-spacing 0.1em` | Inter | `design-system.html:556` |
| Meta mínima | `9–10px` | Inter | `design-system.html:561` — **nunca < 10px** (`shared.css:117-119`) |

### 1.6 Espaçamento (base 8, escala Apple/4px)

Escala oficial `design-system.html:909-916`: `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64` px. Padding de card típico `18px 14px` (`dashboard.html:171`) / `28px` (`habits.html:71`). Header `10px 20px` (`chat.html:13`). Hero `48px 24px` (`landing.html:3`).

### 1.7 Raio de borda (radius)

Frequência real (`grep border-radius`, todas as telas):

| Token | Valor | Uso | Origem |
|---|---|---|---|
| `--radius-pill` | `980px` | Botões pill Apple-style (CTA hero) | `landing.html:7` (45 ocorrências) |
| `--radius-full` | `50%` | Avatares, dots | 143 ocorrências |
| `--radius-card` | `20px` | Card padrão (light) | `shared.css:60` |
| `--radius-card-sm` | `16–18px` | Card dark, area-card, mentor-avatar | `shared.css:64`, `dashboard.html:171`, `area-saude.html:26` |
| `--radius-md` | `14px` | Gradientes/botões (o mais recorrente após 50%) | `design-system.html:531` (133 ocorrências) |
| `--radius-input` | `10–12px` | Inputs, botões | `shared.css:70,79`, `design-system.html:609` |
| `--radius-sm` | `8px` | Botão pequeno, badge | `shared.css:89` |
| `--radius-chip` | `6px` | Badge/chip | `shared.css:95` |
| `--radius-streak` | `2–4px` | Células de calendário/streak | `habits.html:76` |

### 1.8 Sombras (elevation)

| Token | Valor | Uso | Origem |
|---|---|---|---|
| `--shadow-card-hover` | `0 4px 20px rgba(0,0,0,0.04)` | Hover de card claro | `dashboard.html:172` |
| `--shadow-soft` | `0 2px 12px rgba(0,0,0,0.03)` | Elevação sutil | freq. 8× |
| `--shadow-modal` | `0 4px 32px rgba(0,0,0,0.18), 0 0 0 1px rgba(255,255,255,0.04)` | Overlays/modais (dark) | freq. 20× |
| `--focus-ring` | `0 0 0 3px rgba(215,0,48,0.08)` | Foco de input (glow vermelho) | `design-system.html:609` |
| `--glow-brand` | `pulseGlow`: `0 0 8px→20px rgba(215,0,48,0.15→0.35)` | Elementos "vivos" | `shared.css:104` |

### 1.9 Gradientes

| Token | Valor | Uso | Origem |
|---|---|---|---|
| `--grad-brand` | `linear-gradient(135deg, #D70030, #A60028)` | Botões, avatares brand | `design-system.html:531` |
| `--grad-brand-deep` | `linear-gradient(135deg, #D70030, #73071F)` | Avatar Yumi/General | `design-system.html:467,532` |
| `--grad-dark` | `linear-gradient(135deg, #1D1D1F, #3A3A3C)` | Avatar "tech"/neutro | `design-system.html:533,472` |
| `--grad-neon-divider` | `linear-gradient(90deg, transparent, rgba(215,0,48,0.15), transparent)` | Divisor "neon" entre seções | `design-system.html:534`, `shared.css:143` |
| `--grad-header` | `linear-gradient(180deg, #F5F5F7 → transparent)` + hairline vermelho no topo | Cabeçalho "Ive Edition" | `shared.css:123-150` |

### 1.10 Ambient Glow (o token-assinatura do chat)

Bloco escuro imersivo (`chat.html:33-62`, replicado em `area-*.html:155-206`):
- **Fundo:** `#0A0A0A` (`chat.html:34`)
- **3 orbs** `position:absolute`, `filter: blur(80px)`, radial-gradients em movimento:
  - Orb 1: `rgba(215,0,48,0.16)` → `orbDrift1 10s` (`chat.html:45-46`)
  - Orb 2: `rgba(160,15,5,0.13)` → `orbDrift2 14s` (`chat.html:51-52`)
  - Orb 3: `rgba(220,80,25,0.11)` → `orbDrift3 12s` (`chat.html:57-58`)
- **Input glow:** camada `blur(35px)` com 3 radial-gradients (`rgba(215,0,48,0.5)`, `rgba(160,15,5,0.4)`, `rgba(220,80,25,0.3)`), animação `glowMove 8s` (`chat.html:136-151`)
- **Bolha do agente:** `rgba(255,255,255,0.04)` + `backdrop-filter: blur(12px)` + borda `rgba(255,255,255,0.06)`, canto superior-esquerdo `6px` (`chat.html:91`)
- **Respeitar `prefers-reduced-motion`** — orbs param (`shared.css:110-112`)

---

## 2. COMPONENTES

Cada componente lista: anatomia, tokens, estados, origem. São os recorrentes nas 40 telas.

### 2.1 Card
- **Base (`.card`):** `#FFF`, borda `1px rgba(0,0,0,0.04)`, radius `20px` (`shared.css:56-60`).
- **Dark (`.card-dark`):** `#1C1C1E`, borda `rgba(255,255,255,0.04)`, radius `16px` (`shared.css:61-65`).
- **Area-card:** radius `18px`, padding `18px 14px`, `flex-column` centralizado, hover `translateY(-2px)` + `--shadow-card-hover` (`dashboard.html:171-172`).
- **KTANA Box:** card com borda gradiente animada no hover (`design-system.html:584-595`).
- **Estados:** default · hover (elevação + translateY) · pressed (opacity). Empty/loading: usar skeleton com `--surface`.

### 2.2 Botão
Variantes canônicas (`shared.css:77-89`, `design-system.html:570-575`):

| Classe | Fill / cor | Uso |
|---|---|---|
| `.btn-brand` | `#D70030` / `#FFF` | CTA principal |
| `.btn-primary` | `#1D1D1F` / `#FFF` | Ação primária neutra |
| `.btn-secondary` | `#F0F0F0` / `#1D1D1F`, borda hairline | Secundária |
| `.btn-ghost` | transparente / `#6E6E73`, borda `#D2D2D7` | Terciária |
| `.btn-sm` | padding `6px 14px`, `12px`, radius `8px` | Compacto |
| `.hero-btn` | radius `980px` (pill), padding `14px 28px` | CTA de aquisição |

Base: Inter 500, padding `12px 24px`, radius `12px`, `transition: opacity 0.15s`, hover `opacity 0.9` (`shared.css:77-84`). **Touch target mínimo `44×44px`** (`design-system.html:919`, Apple HIG).

### 2.3 Input
`.input` (`shared.css:67-75`): fundo `#F0F0F0`, borda `#D2D2D7`, radius `12px`, padding `12px 16px`, Inter 14px. **Foco:** borda `rgba(215,0,48,0.4)` + `--focus-ring`. **Erro:** borda `#FF3B30` + ring `rgba(255,59,48,0.08)` + mensagem `11px #FF3B30` (`design-system.html:612-614`). **Disabled:** borda `#E8E8ED`, texto `#AEAEB2`, fundo `#F5F5F7`, `cursor:not-allowed` (`design-system.html:618`). Label: Inter `11px` 500 `#86868B` (`design-system.html:608`).

### 2.4 Badge / Chip
`.badge` (`shared.css:91-98`): inline-flex, padding `2px 8px`, radius `6px`, Inter `10px` 500. `.badge-brand` = `rgba(215,0,48,0.1)`/`#D70030`; `.badge-neutral` = `rgba(0,0,0,0.04)`/`#6E6E73`. Uso: status de área ("Atenção"/"Ok"/"Ativo"), tags de conector, tom do mentor.

### 2.5 Chat Widget (Ambient Glow) — componente-assinatura
Estrutura (`chat.html:648-914`, `pf-chat-widget.js`): header claro (sticky, `backdrop-filter blur(20px)`, `chat.html:13`) sobre `.chat-zone` escura (`#0A0A0A`) com `.ambient-glow` (3 orbs). Bolhas: **agente** = glass escuro (`§1.10`); **usuário** = provável fill brand (confirmar no build). Barra de input com `.input-glow` animado. É o único bloco dark do app — reservado à conversa com IA. Estado "digitando": usar `--glow-brand`.

### 2.6 Progress / Ring
- **Streak calendar** (`habits.html:75-79`): grid `repeat(10,1fr)`, célula `aspect-ratio:1` radius `4px`. Estados: `.done`=`#D70030`, `.partial`=`rgba(215,0,48,0.3)`, `.today`=borda `1.5px #D70030` fundo `rgba(215,0,48,0.08)`. Padrão "don't break the chain".
- **Número de streak** (`habits.html:72`): Zen Dots `56px`.
- **Fullness / Plenitude ring** (`sensei-painel.html:119-124`): SVG circle `r`, `.track` cinza + `.fill` `#D70030` via `stroke-dasharray`, número central Zen Dots + label "Plenitude". Score 0–100.
- **Ring de metas** (`goals.html`): mesmo padrão SVG, progresso por meta.

### 2.7 Tabs
`.tab-panel` / `.tab-panel.active` com `display:none→block` + `fadeIn 0.3s` (`settings.html:22-23`). Nav de tabs: segmented pill (`settings` Geral/Conexões/Notificações/Privacidade/Plano). Ativo = fundo brand ou `#1D1D1F`, inativo = `--text-3`.

### 2.8 Chip de Agente / Card de Mentor
`.mentor` (`area-saude.html:25-30`): avatar rounded-square `52px` radius `16px`, borda `1.5px rgba(215,0,48,0.2)`, fundo `rgba(215,0,48,0.03)`, inicial em Zen Dots `16px #D70030`. Nome Satoshi 600 `16px`, role Inter `11px 500 #D70030`, desc Satoshi `13px #86868B`. Card de especialista = versão menor, mesmo padrão, indicando reporting line ao mentor.

### 2.9 Divisor "Neon"
`.ds-neon-line` / `--grad-neon-divider`: linha `90deg transparent→rgba(215,0,48,0.15)→transparent` (`design-system.html:534`, `shared.css:143`). Separa seções sem peso visual.

---

## 3. IDENTIDADE DOS 32 AGENTES

**Problema:** 32 agentes (Yumi + 8 mentores + 24 especialistas) precisam ser distinguíveis sem poluir uma UI que é premium/serena. **Solução canônica** (derivada de `design-system.html:465-486` "Avatares Samurai" + `area-saude.html:25-30` mentor card):

### 3.1 Sistema de avatar (2 formas, 1 gramática)
- **Forma A — circular com gradiente (marca/hero):** avatar `56px` redondo, gradiente por papel, ícone de linha branco 24px centrado, nome Inter 600 `11px` + role Inter `9px #86868B` (`design-system.html:466-470`). Usar para Yumi e headers.
- **Forma B — rounded-square com inicial (in-context):** `52px` radius `16px`, borda `1.5px` no acento da área, inicial Zen Dots no acento (`area-saude.html:26-27`). Usar em cards de área/lista.

### 3.2 Hierarquia visual (3 níveis)
| Nível | Agente | Tratamento visual |
|---|---|---|
| Orquestradora | **Yumi** | Gradiente brand-deep `#D70030→#73071F` (`design-system.html:467`), forma circular, sempre com `--glow-brand` sutil. É a única com "aura". |
| Mentor (8) | Dr. Kenji, Sensei Sora, Hiroshi, Takeshi, Sensei Hiro, Sakura, Mika, etc. (Discovery §4.3) | Avatar no **acento da sua área** (§1.4), inicial Zen Dots, borda no acento. Nome + role da área. |
| Especialista (24) | 3 por mentor (Yui, Ryu, Aiko…) | Avatar menor (`36–40px`), **mesmo acento do mentor** mas dessaturado / borda mais fina, indicando reporting line. Nunca compete com o mentor. |

### 3.3 Regra anti-poluição
- **Cor = área, não agente.** Todos os agentes de uma área compartilham o acento da área (§1.4). Diferenciação intra-área é por **inicial + tamanho + saturação**, não por nova cor. Isso mantém a paleta em 8 acentos, não 32.
- **Ícone de linha** (estilo Feather/Vuesax, `stroke-width 1.5`, `design-system.html:467`) para papel funcional (General/Tech/Analytics/Tasks são exemplos genéricos; mentores usam ícone da área).
- **Máximo 1 agente "vivo"** (com glow/animação) por viewport — normalmente Yumi ou o mentor em foco.
- Estilo de arte dos avatares plenos: **samurai cyberpunk feminina asiática, kasa + katana vermelha, 100% japonês** (`design-system.html:443,452`) — quando houver ilustração; o fallback é o avatar geométrico (gradiente + ícone/inicial).

> ⚠️ Conflito reportado (Discovery §4.3): colisões de nome (Takeshi em Finanças+Produtividade; Mika/Sora/Ren repetidos) e roster divergente `sensei-*` vs `pf-*`. **Impacto no design:** IDs de agente NÃO podem ser por nome. Cada agente precisa de `agentId` + `areaId` para resolver acento/avatar. **Decisão de roster = Julio** (Discovery §10.8).

---

## 4. RESPONSIVIDADE (mobile-first)

**Premissa:** "app de vida no celular" — mobile é o alvo primário (`viewport width=device-width` em todas as telas). Layout é coluna única centrada, não sidebar-desktop.

### 4.1 Breakpoints reais (extraídos)
| Breakpoint | Alvo | Origem (freq.) |
|---|---|---|
| `max-width: 480px` | Mobile pequeno | 4× |
| `max-width: 520–600px` | Mobile | 4× |
| `max-width: 640px` | Mobile grande / phablet | 7× (o mais usado) |
| `max-width: 768px` | Tablet portrait | 5× |
| `max-width: 900px` | Tablet landscape | 1× |

**Recomendação de consolidação:** `sm 480 · md 640 · lg 768 · xl 1024`. Mobile-first: estilos base = mobile, `min-width` acima.

### 4.2 Container e grid
- **Container:** `max-width: 720px` centrado (o mais recorrente, 18×) para telas de conteúdo; `480–640px` para auth/onboarding.
- **Grid de áreas:** `repeat(4,1fr)` no desktop de referência (`design-system.html:465`) → colapsa para `2 col` em mobile (`≤640px`) → `1 col` em `≤480px` conforme necessário.
- **Chat:** full-height (`flex:1`, `chat.html:34`), input fixo no rodapé.
- Padding lateral mobile: `20–24px` (`landing.html:3`, `chat.html:13`).

### 4.3 Touch & acessibilidade
- Touch target mínimo **44×44px** (`design-system.html:919`).
- Fonte nunca < **10px** (`shared.css:117-119`); body 14–15px.
- `prefers-reduced-motion` desliga orbs/reveal (`shared.css:110-112`) — obrigatório.
- Contraste: texto primário `#1D1D1F` sobre `#F5F5F7`/`#FFF` = AA+. Validar acentos claros (`#64D2FF`, `#BFA730`) sobre branco no build (podem falhar AA para texto pequeno → usar só como acento/ícone, não texto de corpo).

---

## 5. DIRETRIZES DE MARCA

### 5.1 Fazer (do)
- **Japonês, sempre.** Zen Dots na marca, nomenclatura samurai/sensei, bushido/kaizen/wabi-sabi (`design-system.html:452`). Nomes de tier em japonês (RONIN/BUSHI/GUNDAN/BAKUFU, Discovery §1.1).
- **Vermelho `#D70030` como âncora única** de todo gradiente/acento de marca (`design-system.html:528`). "Katana como extensão da vontade — nunca decorativa" (`design-system.html:448`).
- **Light premium serene** no app; **dark Ambient Glow** só no momento-conversa.
- **Cor por área** (8 acentos) para navegação/orientação, não decoração.
- **Espaço em branco generoso**, hairlines (`rgba(0,0,0,0.04)`), cantos suaves, animações discretas (`0.15–0.7s`, easing `cubic-bezier(0.25,0.1,0.25,1)`).
- Disclaimers de saúde/emergência sempre presentes em telas sensíveis (`area-mente.html:473-477`) — integrar ao design system como componente `.disclaimer-card`.

### 5.2 Não fazer (don't)
- ❌ Simbologia medieval/europeia; ❌ misturar outra cor de marca fora do vermelho KTANA.
- ❌ Katana decorativa; ❌ mais de 1 agente "vivo" (glow) por viewport.
- ❌ Nova cor por agente (poluição) — cor pertence à **área**, não ao agente.
- ❌ Fundo dark fora da zona de chat (o app é claro).
- ❌ Cor hex literal no código do `ktana-pf` — consumir estes tokens (`var(--token)`); o protótipo usa literais por ser estático, o produto **não deve**.
- ❌ Fonte < 10px; ❌ JetBrains Mono no produto (é fonte de doc técnica).
- ❌ Inventar acento de área — usar §1.4 (e resolver colisão Mente/Relacionamentos com Julio antes do build).

### 5.3 Ativos de marca a produzir (branding)
Favicon/lettering KTANA (Zen Dots + `#D70030`), set de avatares dos 32 agentes (gramática §3), ícones de linha por área (8), ilustração samurai cyberpunk (hero/onboarding), templates de disclaimer. Todos derivados destes tokens — **zero invenção fora da paleta**.

---

## 6. CONFLITOS ABERTOS (resolver antes do build — para Julio)

1. **Acento de área Mente vs Relacionamentos** ambos `#BF5AF2` no `dashboard.html` (colisão) — proposta de reconciliação em §1.4, requer aprovação.
2. **Vermelhos próximos** Error `#FF3B30` vs Saúde `#FF453A` — manter separados por papel (§1.3).
3. **Fonte de dados/código:** `shared.css` usa Satoshi+Inter+Zen Dots; `design-system.html` lista Zen Dots+Inter+JetBrains Mono (sem Satoshi). Canônico = `shared.css` (Satoshi é o body real de 39 telas); JetBrains Mono fica fora do produto (§1.5).
4. **Roster/IDs de agente** (colisões de nome, Discovery §4.3/§10.8) — IDs não podem ser por nome; impacta como avatar/cor resolvem.
5. **Radius canônico do card:** `20px` (`shared.css`) vs `14–18px` (telas) — propor `16px` como default de produto, `20px` para hero cards. Confirmar.

---

## Apêndice · Cobertura de leitura (anti-alucinação)
- **Lidas na íntegra:** `shared.css` (token base), `design-system.html` seções Cores/Gradientes/Tipografia/Botões/Cards/Inputs/Espaçamento/Tokens/Avatares/Personagem, Discovery v1.
- **Extraídas com citação linha:** `landing.html` (hero/pill), `dashboard.html` (grid 8 áreas + acentos), `chat.html` (Ambient Glow completo), `habits.html` (streak/números), `sensei-painel.html` (Fullness ring), `area-saude.html` (mentor card), `settings.html` (tabs), `brain.html` (grafo/cores), `profile.html` (roster áreas).
- **Frequências agregadas via grep** em todas as `pf/*.html`: border-radius, box-shadow, max-width, @media.
- **Conflitos reportados, não inventados:** acento Mente/Relacionamentos; Error vs Saúde; Satoshi vs JetBrains Mono; colisões de nome de agente; radius de card.
