# FS · FRONTEND (Design Contract dev-ready) · KTANA PF "Seu time de vida" · MVP Fatia 1 · v1

- **Fase GSD:** FASE 1.5 · Feature Spec de Frontend. **Documento — NÃO é código.** Objetivo: cada tela do MVP tão detalhada que o engenheiro constrói fiel ao design contract SEM alucinar.
- **Data:** 2026-07-05 · **Autor:** Engenheiro Frontend Sênior · **Branch:** `docs/pf-spec-ensemble`
- **Escopo (MVP Fatia 1):** auth (signup/login/verify/forgot) · onboarding Yumi · review (ativação) · connect (fontes) · dashboard "Meu dia" · goals · habits · chat mentor. Telas fora do MVP (SenseiIA, brain, frameworks, spirit, builders, areas 1:1) seguem o mesmo padrão e ficam para fatias posteriores.
- **Fontes canônicas lidas (cite `tela:linha` + `SPEC` + `RN`):**
  - Protótipo (design contract 1:1): `~/ktana-prototype/pf/*.html` + `pf/auth/*.html` + `pf/pf-chat-widget.js` + `~/ktana-prototype/shared.css` + `~/ktana-prototype/shared-nav.js`
  - `SPEC-design-system-v1.md` (tokens/componentes — **fonte única de tokens; este FS NÃO redefine tokens, referencia**), `SPEC-frontend-viabilidade-v1.md` (rotas/BFF/SSE/estados), `SPEC-ux-jornada-v1.md` (jornadas/estados/A11y), `REGRAS-DE-NEGOCIO-v1.md` (RN-001→RN-095), `BREAKDOWN-MVP-v1.md` (E3/E8/E9).
- **Regra anti-alucinação:** cada tela cita o arquivo do protótipo que é seu contrato 1:1. Onde o protótipo não tem estado (vazio/loading/erro), a definição é **derivada do padrão existente** (R20 — não inventar) e marcada. Decisões que dependem do Julio: `[DECISÃO]`.
- **Premissas P0 herdadas (não reabrir):** ZERO secret no front · só `/api/*` relativo com cookie `__Host-session` httpOnly · `Array.isArray` guard em toda lista · sem `dangerouslySetInnerHTML` · A11y AA (disclaimers/emergência ≥7:1) · `prefers-reduced-motion` · tokens `var(--token)` (zero hex literal no produto).

---

## 0. TL;DR

- **Telas especificadas:** 9 (4 auth + onboarding + review + connect + dashboard + goals + habits + chat) — o núcleo de ativação + diário do MVP.
- **Componentes compartilhados definidos:** 26 (§2) — `AppShell`, `MobileDrawer`, `MentorChat` (Ambient Glow full + compact), `OnboardingFlow`, `MentorAvatar`, `AreaCard`, `GoalCard`, `HabitRow`, `RecommendationCard`, `ActivityFeed`/`ActivityItem`, `GreetingStats`, `ProgressRing`, `StreakCalendar`, `WeeklyBars`, `CorrelationCard`, `ConnectorCard`, `DisclaimerCard`, `ConsentCheckbox`, `AreaChip`, `StatusBadge`, `Card`, `Button`, `Input`, `Badge`, `Skeleton`, `EmptyState`/`ErrorState`, `Toast`.
- **Padrão de estados:** todo `useQuery` = **loading (skeleton fiel) / error (genérico + retry) / empty (real, sem dado falso) / success** (§1.3). `const items = Array.isArray(data) ? data : []` antes de todo `.map()`.
- **Lacunas conhecidas herdadas do protótipo (definidas neste FS, R20):** empty states inexistentes (dashboard/goals/habits mostram dados hardcoded do "Julio") · override manual de hábito ausente · tela de review semanal não existe (derivar de `habits.html`) · consent = `<div onclick>` inacessível (trocar por input real) · copy "não armazena dados" falsa (RN-058).
- **Decisões abertas que afetam o front:** `[DECISÃO DA-3]` copy stateful · `[DECISÃO DA-6]` 8 acentos distintos (Mente≠Relacionamentos) · `[DECISÃO §7.3 SPEC-frontend]` "não armazena" vs histórico paginável · tiers RONIN/BUSHI no review.

---

## 1. Fundações transversais (aplicam a TODAS as telas)

### 1.1 Tokens
Não redefinidos aqui. **Fonte única:** `SPEC-design-system-v1.md §1` (cor, tipografia Zen Dots/Satoshi/Inter, radius, sombras, gradientes, Ambient Glow) → materializados em `E9.T1` como Tailwind v4 `@theme` + CSS vars self-host. **Regra:** todo valor no código do `ktana-pf` é `var(--token)`; o protótipo usa literais por ser estático, o produto **não** (`SPEC-design §5.2`). Acentos de área: `SPEC-design §1.4` (resolver colisão Mente/Relacionamentos `[DECISÃO DA-6]`).

### 1.2 Layout base / container
- **Mobile-first**, coluna única centrada (não sidebar-desktop) — "app de vida no celular" (`SPEC-design §4`).
- Container de conteúdo: `max-width` **720–760px** centrado (`dashboard.html:11` = 760px; `goals.html:11`/`habits.html:11` = 720px). Auth/onboarding: `380–580px` (`login.html:11`=380, `signup.html:11`=400, `review.html:11`=580, `onboarding.html` chat=720).
- Breakpoints consolidados (`SPEC-design §4.1`): `sm 480 · md 640 · lg 768 · xl 1024`. Grid de áreas: `repeat(4,1fr)` → `repeat(2,1fr)` em `≤640px` (`dashboard.html:208-209`, `goals.html:81-82`).
- Padding lateral mobile `20–24px`.

### 1.3 Padrão OBRIGATÓRIO de estados (todo dado de `/api/*`)
Toda tela que lê dados usa React Query (`credentials:'include'`, `refetchOnWindowFocus`) e renderiza **4 estados** (`SPEC-frontend §8.3`, `SPEC-ux §6`, RN-037):

| Estado | O que mostra | Regra |
|---|---|---|
| **loading** | `Skeleton` com a MESMA silhueta do success (cards/rows na altura final) | nunca tela branca; loading **por-card**, não bloqueia a tela inteira (`SPEC-ux §6.2`) |
| **error** | `ErrorState`: mensagem genérica + botão "Tentar de novo" | **NUNCA** vaza erro detalhado do backend; `error.tsx` por segmento como fallback |
| **empty** | `EmptyState`: copy real + CTA (ex.: "Fale com a Yumi") | **zero dado falso/hardcoded**; usuário novo NÃO vê ring 67% nem streak 23 (RN-037; `SPEC-ux §6.1`) |
| **success** | conteúdo | `const items = Array.isArray(data) ? data : []` antes de `.map()` (bug real do admin) |

### 1.4 Segurança/dados no front (P0, toda tela)
- Leitura: `GET /api/*`. Mutação: `POST/PUT/PATCH/DELETE /api/*` via Route Handler **com CSRF token** (RN-081). Zero chamada direta a LLM/Letta/Evolution/cérebro.
- `tenant_id`/`user_id` **sempre da sessão server-side** (RN-072); nenhuma rota expõe `userId`; `[area]` validada contra allowlist de 8 (RN-015).
- Sessão só em cookie `__Host-session` httpOnly+Secure+SameSite=Lax; **zero token em localStorage** (RN-081). Histórico de chat vem paginado de `/api/*`, nunca de storage.
- Render de texto do usuário/mentor via JSX (escapa por padrão) ou `escapeH`/`createTextNode` (`pf-chat-widget.js:164`); **`dangerouslySetInnerHTML` proibido**; markdown do mentor → DOMPurify.
- `onclick=`/`onkeydown=` inline do protótipo **NÃO** vão para o produto (CSP nonce sem `unsafe-inline`, `E10.T2`) — vira handler React.

### 1.5 A11y AA base (toda tela — `SPEC-ux §7`, RN-071)
- HTML semântico (`<nav>`, `<main>`, `<button>` real — nunca `<div onclick>`). `aria-label` em todo controle sem texto (ex.: send do chat). Foco visível (ring brand) em TODOS os interativos.
- Teclado 100%: Tab/Shift+Tab/Enter/Esc. Touch target ≥44px (protótipo já força em area-chip/habit-status/btn-status).
- **Contraste:** escurecer texto informativo para ≥`#6E6E73` (`#86868B`/`#AEAEB2` falham AA); **disclaimers + CVV 188/SAMU 192 ≥7:1** (safety-critical). Não depender só de cor (status = dot + rótulo textual).
- `@media (prefers-reduced-motion: reduce)`: desliga orbs do Ambient Glow, borda cônica, pulsos, cascatas `fadeIn`/`msgSlide`.
- i18n: pt-BR default (`lang="pt-BR"`), scaffolding as-needed sem overhead multi-locale.

### 1.6 Mapa de rotas ↔ `/api/*` (MVP)
Rotas: `SPEC-frontend §5`. BFF Route Handlers proxy para NestJS injetando sessão.

| Tela | Rota app | Lê (`GET`) | Muta (`POST/PATCH`) |
|---|---|---|---|
| Auth | `(auth)/{login,signup,verify,forgot}` | — | `/api/auth/{signup,login,verify,forgot}` |
| Onboarding | `onboarding` | `/api/onboarding/state` | `/api/onboarding/message`, `/api/onboarding/consent` |
| Review | `onboarding/review` | `/api/onboarding/summary` | `/api/onboarding/activate` |
| Connect | `(app)/connect` | `/api/connectors` | `/api/connectors/:key/connect` (+ consent JIT) |
| Meu dia | `(app)/` | `/api/dashboard` (ou `/api/day`) | `/api/approvals/:id` (accept/ignore) |
| Metas | `(app)/goals` | `/api/goals` | `/api/goals` (co-criação via chat) |
| Hábitos | `(app)/habits` | `/api/habits` | `/api/checkins` (override manual) |
| Chat | `(app)/chat` | `/api/chat/history` | `/api/chat/:agentKey` (**SSE streaming**) |
| Feed | `(app)/activity` | `/api/activity` | — |

---

## 2. Componentes compartilhados (`packages`/`components/`)

Cada componente: anatomia, props, estados, origem. São os recorrentes das telas do MVP (§4.2 SPEC-frontend + repetição real observada).

### 2.1 `AppShell` (E8.T1)
- **Origem:** grupos de `shared-nav.js:53-99` (PF). **Nav MVP ≤9** (RN nav, `SPEC-ux §8.1`): **Meu dia · Metas de vida · Hábitos · Recomendações · Áreas · Conversar · Config** (+ Insights/Atividade dentro de "Meu dia"/Config; resto — SenseiIA/Cérebro/Frameworks/Espírito/Soluções — em "Avançado", progressive disclosure).
- **Anatomia:** `<nav aria-label="Navegação principal">` + `<main>` + **skip-to-content** obrigatório. Desktop: sidebar; mobile ≤900px: `MobileDrawer` real (não `display:none`) + bottom-nav dos 5 principais.
- **Regra de ID:** item de mentor/área referenciado por `agentId`/`areaId` estável, nunca por nome (RN-021).
- **NÃO** injeta nav via JS (protótipo usa `shared-nav.js`); nav declarativa server component.

### 2.2 `MobileDrawer`
- Drawer real ≤900px, foco preso (focus-trap), Esc fecha, overlay clicável, `aria-modal`. Abre pelo botão hamburger do topo.

### 2.3 `MentorChat` (Ambient Glow) — componente-assinatura (E8.T4)
- **Origem:** `chat.html:648-934` (full-screen) + `dashboard.html:26-186` / `habits.html:13-188` (compact/hero). `pf-chat-widget.js` (widget contextual por página).
- **Duas variantes, mesma gramática:**
  - **`variant="hero"`** (topo de habits/goals): bloco dark `#0A0A0A`, 3 orbs `blur(60-80px)` animados (`habits.html:16-22`), header (avatar 40px + nome + role + live dot), lista `chat-msgs` (max-height 280px, scroll), input glow com borda cônica (`habits.html:44-61`).
  - **`variant="full"`** (`/chat`): header claro sticky com back + avatar + tabs Chat/Histórico (`chat.html:635-638`) + strip de métricas (`chat.html:642-646`) + `chat-zone` dark + sidebar de contexto desktop (`chat.html:833-897`, toggle `chat.html:657`) + pipeline de stages durante processamento (`chat.html:666-690`, "Analisando→Dados→Resposta→Pronto") + input dark (`chat.html:912-931`).
- **Props:** `mentor` (agentKey, name, role, initial, areaAccent), `variant`, `context` (área), `history`.
- **Transporte real:** **SSE** via `POST /api/chat/:agentKey` (streaming server→client), zero key no client (`SPEC-frontend §6.2`). Key do LLM só server-side no Route Handler.
- **Bolhas:** agente = glass dark (`rgba(255,255,255,0.04)` + `backdrop-filter blur(12px)`, canto sup-esq 4-6px); usuário = `rgba(215,0,48,0.12)` borda brand, canto inf-dir. Menção a outro mentor = `.mentor-mention` (`chat.html:737`).
- **Estados:** typing (dots + "X está analisando…", `chat.html:785-816`) — **ativar de fato** na espera do SSE (protótipo é `setTimeout` mock); error de LLM = bolha amigável "não consegui falar com [mentor], tenta de novo" + retry (nunca stack trace).
- **A11y:** input com `aria-label`; send com `aria-label="Enviar"`; orbs `aria-hidden`; `prefers-reduced-motion` desliga orbs/typing/spin; foco visível no input dark; contraste do texto do agente `#E5E5EA` sobre `#0A0A0A` OK.
- **Sanitização:** `escapeH`/JSX (`pf-chat-widget.js:164`). Sem `dangerouslySetInnerHTML`.

### 2.4 `OnboardingFlow` (E3.T3) — ver tela §3.5.

### 2.5 `MentorAvatar`
- **Forma A (circular gradiente):** 40–56px, gradiente por papel/área, inicial Zen Dots ou ícone de linha (`SPEC-design §3.1`). Yumi = `grad-brand-deep` + glow sutil (única com "aura", máx 1 "vivo" por viewport).
- **Forma B (rounded-square inicial):** 34–52px radius 10–16px, borda 1.5px no acento da área, inicial Zen Dots no acento (`area-saude.html:25-30`, `goals.html:23-24`).
- **Props:** `agentId`, `areaId` (resolve acento/avatar — nunca por nome, RN-021/RN-026), `size`, `form`, `live`.

### 2.6 `AreaCard` (dashboard grid)
- **Origem:** `dashboard.html:171-343`. Card `#FFF` radius 18px, ícone 40px (fundo acento ~6%), nome Satoshi 13px, status = **dot + rótulo** ("Em dia"/"Atenção"/"Ativo"). Hover `translateY(-2px)` + shadow. Click → `areas/[area]`.
- **Props:** `area{key,name,accent}`, `status{tone:'green'|'yellow'|'blue', label}`.

### 2.7 `GoalCard` (E8.T3)
- **Origem:** `goals.html:50-327`. Header: ícone área + `goal-area-name` (accent) + `goal-mentor-name` + `goal-meta-text`. Barra de progresso 0-100 (RN-029) + `goal-pct` (Zen Dots). Até **3 hábitos-lead** (RN-030): `habit-row` (dot + nome + "5/7" + mini-bar). Rodapé: 1 linha de status do mentor (`status-dot` + texto). Click → área.
- **Regra:** todo card tem **mentor visível** (accountability, RN-028; zero meta órfã). Comunica o quê/quem/quanto-falta em ≤3s (`SPEC-ux J2`).

### 2.8 `HabitRow` (E8.T3)
- **Origem:** `habits.html:95-113,242-462`. `habit-status` (28px, min 44×44 touch): `confirmed` (brand + check), `pending` (relógio cinza), `missed` (borda brand + ícone). `habit-name` + `habit-source` (dot área + "X confirmou via Y" + tag valor). `habit-streak` (raio + n).
- **Override manual (LACUNA — RN-035, J3.4):** protótipo **não tem** ("IA detected status, NO checkboxes" `habits.html:94`). **Definir:** toda linha tem escape "marquei / não fiz" acessível em **≤1 toque** (long-press ou botão contextual no `habit-status`), sem quebrar o padrão de confirmação automática. Fonte ausente → `pending`/"sem dado" (NÃO vira `missed` automático, RN-036).

### 2.9 `RecommendationCard` (dashboard)
- **Origem:** `dashboard.html:155-265`. Avatar mentor + `reco-mentor` + `reco-text` + ações **Aceitar** (primário escuro) / **Ignorar|Saber mais**. `status` global (PENDING/ACCEPTED/IGNORED, RN-047) — aceitar reflete cross-canal, some da fila (RN-045). **Feedback real:** não só trocar texto do botão (protótipo `dashboard.html:248`); persistir + otimista com rollback.

### 2.10 `ActivityFeed` / `ActivityItem`
- **Origem:** `dashboard.html:351-377`. Linha: `feed-time` (tabular) + avatar 24px + `feed-desc` (agente em negrito). Espelha eventos do WhatsApp/Hermes (RN-046: 100% dos proativos têm entrada aqui).

### 2.11 `GreetingStats`
- **Origem:** `dashboard.html:14-19,220-228`. H1 Satoshi 28px + linha de stats (`<strong>n</strong> label` separados por dot). Empty: saudação real, sem "12 ações" hardcoded.

### 2.12 `ProgressRing`
- **Origem:** `goals.html:35-41,236-245`. SVG `r=58`, `.bg` cinza + `.fill` brand via `stroke-dasharray/offset`, número central Zen Dots + label. Score 0-100. **Empty:** não renderizar % falso.

### 2.13 `StreakCalendar` / `StreakNumber`
- **Origem:** `habits.html:70-79,193-229`. Número Zen Dots 56px + "dias consecutivos" + maior sequência. Grid `repeat(10,1fr)` (→6 em ≤640px), célula radius 4px: `done` (brand), `partial` (brand 30%), `today` (borda brand). **Empty:** streak **0** + copy encorajadora (RN-037), nunca 23 hardcoded.

### 2.14 `WeeklyBars`
- **Origem:** `habits.html:116-121,470-506`. Grid `repeat(7,1fr)` Seg–Dom, barra vertical (height %) + %. Base da **tela de review semanal** (LACUNA J4 — derivar daqui, não inventar).

### 2.15 `CorrelationCard`
- **Origem:** `habits.html:124-127,510-520`. Card brand-tint + ícone + texto com `<strong>` nos números. "Yumi descobriu".

### 2.16 `ConnectorCard` (connect)
- **Origem:** `connect.html:30-49,126-137`. Ícone 44px (cor por serviço) + nome + desc + `btn-status`: **Conectar** (escuro) / **Conectado** (verde + dot) / **Ativo** (brand + dot). Consent JIT no clique (Camada 3, RN-056).

### 2.17 `DisclaimerCard` (E9.T5, RN-071) — safety-critical
- **Origem:** `review.html:52-57,230-244`, `area-mente.html:473-477`. Bloco por área com aviso "IA não substitui profissional; não diagnostica, não prescreve" + emergência. **CVV 188 / SAMU 192 / Bombeiros 193** em `<strong>`, **contraste ≥7:1** (protótipo usa `#FF9500` ~2.1:1 = FALHA; corrigir). Presente em toda tela sensível.

### 2.18 `ConsentCheckbox` (E3.T5, RN-057)
- **Origem (a CORRIGIR):** `review.html:60-66,251-271` usa `<div class="checkbox" onclick>` — **inacessível**. **Definir:** `<input type="checkbox">` real (ou `role="checkbox"` + `aria-checked` + `tabindex`), alvo **≥24px** (área de toque 44px), foco visível. Label clicável. Opt-in (desmarcado por default, RN-049).

### 2.19 `AreaChip` (onboarding/signup)
- **Origem:** `onboarding.html:37-43,348-357`. Chip `min-height:44px`, ícone linha + nome + check (aparece em `.selected`). `role="button"` + `aria-pressed` (protótipo é `<span onclick>` — corrigir). Toggle no array; máx 8 (Hick, RN-090).

### 2.20 `StatusBadge` / `StatusDot`
- Dot + rótulo textual (nunca só cor). Tons: green/yellow/blue/brand. `SPEC-design §2.4`.

### 2.21 Base shadcn/KTANA (E9.T2)
- `Card` (`.card` `shared.css:56-60`), `Button` (6 variantes `shared.css:85-89`: brand/primary/secondary/ghost/sm/hero-pill), `Input` (4 estados: default/focus/error/disabled `shared.css:67-75` + `SPEC-design §2.3`), `Badge` (`shared.css:91-98`). Cada um com Storybook + 5 estados + touch ≥44px.

### 2.22 `Skeleton` · 2.23 `EmptyState`/`ErrorState` · 2.24 `Toast`
- Skeleton com silhueta do success. EmptyState = ícone + copy + CTA. ErrorState = copy genérica + retry. Toast para sucesso persistido (não só troca de texto local).

### 2.25 `PasswordField`
- **Origem:** `login.html:37-40,127-132`. `type="password"` + toggle olho (`aria-label="Mostrar senha"` `login.html:129`), strength meter (`signup.html:106-107,169-175`).

### 2.26 `CodeInput` (verify)
- **Origem:** `verify.html:18-20,39-46`. 6 inputs 1-dígito, auto-advance (`moveNext` `verify.html:57-61`), paste distribui, `inputmode="numeric"`, `aria-label` por dígito.

---

## 3. Feature spec POR TELA

Cada tela: **(1) Origem** · **(2) Árvore de componentes / layout** · **(3) Estados** · **(4) Interações + `/api/*`** · **(5) A11y AA** · **(6) RN + copy** · **(7) Tokens**.

---

### 3.1 Auth · Signup — `(auth)/signup`

**(1) Origem:** `pf/auth/signup.html` (contrato 1:1). Layout centrado `max-width:400px` (`signup.html:11`).

**(2) Árvore:** `AuthLayout` (sem AppShell) › back-link › logo (Zen Dots brand) › `type-badge` "Conta Pessoal" › 2× `social-btn` (Google/Apple) › divider "ou" › `<form>`: `Input` nome · `Input` email · `Input` tel (WhatsApp) · `PasswordField` + strength meter · `areas-preview` (8× `AreaChip`, `repeat(4,1fr)`, hint "Selecione pelo menos 1") · `Button` primary "Criar conta pessoal" › termos (links Termos/Privacidade) › login-link. **Remover** upload de foto (`signup.html:18-24` — minimização; não pedir foto no MVP) e link PJ (`signup.html:163-165` — produto standalone).

**(3) Estados:** default; validação inline (email inválido, senha <8 → strength vermelho `signup.html:171`); loading no submit (spinner); error (genérico "não foi possível criar conta"); success → redirect `verify`.

**(4) Interações + API:** `POST /api/auth/signup` (email+senha Argon2id server-side, **gate idade ≥18** RN-094, sem cartão RN-009, rate-limit 5/IP/h RN-085). Social → OAuth server-side. Chips toggle (`toggleArea`). Enter submete. → `verify`.

**(5) A11y:** labels reais em todo input; `AreaChip` `role=button`+`aria-pressed`; strength meter com texto ("Fraca/Média/Forte"), não só cor; foco visível; toggle senha `aria-label`.

**(6) RN + copy:** RN-009 (sem cartão), RN-093 (**zero RG/CPF**), RN-094 (18+). Copy termos: links Termos/Privacidade visíveis. **Não** coletar dado sensível aqui.

**(7) Tokens:** `--input`, `--btn-brand/primary`, `--brand`, radius 12–14px, Satoshi/Inter.

---

### 3.2 Auth · Login — `(auth)/login`

**(1) Origem:** `pf/auth/login.html`. `max-width:380px`.

**(2) Árvore:** back-link › logo › `type-badge` › 2× `social-btn` › divider "ou entre com email" › `<form>`: `Input` email (+ `error-msg` "Email não encontrado" `login.html:119-122`) · `PasswordField` (+ `error-msg` "Senha incorreta") · pw-row (Lembrar-me + "Esqueci a senha") · `Button` primary "Entrar" (spinner loading `login.html:76-77`) › signup-link › terms-note. **Remover** link PJ.

**(3) Estados:** default; error por campo (email/senha, `error-msg.show`); loading (spinner "Entrando…"); lockout progressivo após 5 tentativas (RN-085) → mensagem + cooldown.

**(4) Interações + API:** `POST /api/auth/login` → cookie `__Host-session` httpOnly + **regeneração de session id** (RN-081, E2.T2). Erro de foco limpa mensagem (`login.html:200-205`). → `(app)/` dashboard.

**(5) A11y:** `error-msg` associado ao input (`aria-describedby`); toggle senha `aria-label` (já tem `login.html:129`); foco visível; "Lembrar-me" checkbox real.

**(6) RN + copy:** RN-081/RN-085. Erro genérico ao usuário; não revelar se email existe (anti-enumeração — ajustar copy "Email não encontrado" para genérica).

**(7) Tokens:** idem signup; `focus-ring` glow brand (`login.html:32`).

---

### 3.3 Auth · Verify (código email) — `(auth)/verify`

**(1) Origem:** `pf/auth/verify.html`. Centrado `max-width:380px`.

**(2) Árvore:** logo › ícone envelope › H2 "Verifique seu email" › sub com email › `CodeInput` (6 dígitos) › `Button` "Verificar" › resend "Não recebeu? Reenviar".

**(3) Estados:** default (vazio; remover valores `4/7/2` hardcoded do protótipo `verify.html:40-42`); erro código inválido; loading; success → `onboarding`; resend em cooldown **60s** (RN-085) com contador.

**(4) Interações + API:** `POST /api/auth/verify` (código). Auto-advance entre dígitos (`moveNext`); paste distribui; reenvio `POST /api/auth/verify/resend` com cooldown visível. → `onboarding`.

**(5) A11y:** `inputmode="numeric"`, `aria-label` "dígito 1..6", foco no primeiro; anúncio de erro via `aria-live`.

**(6) RN + copy:** cooldown 60s + lockout 24h após 5 reenvios (RN-085). Email não-verificado não loga (E2.T1).

**(7) Tokens:** `--input`, `--brand`, radius 12px.

---

### 3.4 Auth · Forgot — `(auth)/forgot`

**(1) Origem:** `pf/auth/forgot.html`. `max-width:380px`. Two-state (form → success).

**(2) Árvore:** back-link "Voltar" (→login) › logo › estado **form**: ícone cadeado + H2 + `Input` email + `Button` "Enviar link" + "Lembrou? Fazer login"; estado **success**: ícone check verde + "Email enviado" + "link expira em 15 min" + `Button` "Voltar ao login".

**(3) Estados:** form / loading / success (troca de bloco, `forgot.html:78-81`) / error genérico.

**(4) Interações + API:** `POST /api/auth/forgot` → sempre mostra success (anti-enumeração, mesmo se email não existe). TTL link 15 min.

**(5) A11y:** foco move para o success on show (`aria-live`); label real.

**(6) RN + copy:** não revelar existência do email; rate-limit.

**(7) Tokens:** `--success` no ícone, `--input`, `--brand`.

---

### 3.5 Onboarding conversacional (Yumi) — `onboarding`

**(1) Origem:** `pf/onboarding.html` (**canônica funcional** — `yumi.html` vira mockup de referência; resolver R10 = 1 só indicador de progresso, `SPEC-ux §3 J1 riscos`). Layout chat full-height `max-width:720px`.

**(2) Árvore (`OnboardingFlow`):** `header` sticky (logo KTANA + "Configuração pessoal") › **`ProgressBar` única** (fill % + label, `onboarding.html:198-201`) › `chat` (lista de `bubble`: ai=branco canto sup-esq / user=escuro canto inf-dir + `bubble-meta` "Yumi") › blocos in-chat: **termos** (card + `Button` "Aceitar e continuar" + "Ler termos"), **`AreaChip` grid** (8, `onboarding.html:348-357`), **quick-actions** (Revisar/Ativar) › `input-area` sticky (textarea auto-grow + send 48px). Input **`disabled` até aceite dos termos** (`onboarding.html:241`).

**(3) Estados:** step 0 termos (input travado) → 1 nome → 2 rotina → 3 áreas → 4 proposta → ativar. Loading: typing indicator real da Yumi (não `setTimeout`). Error: bolha "não consegui te responder agora, tenta de novo" + retry. Sem timeout de sessão que apague progresso (WCAG 2.2.1, `SPEC-ux §7.5`).

**(4) Interações + API:**
- Termos = **primeira mensagem obrigatória**, input disabled até aceite (RN-087). Aceite → `POST /api/onboarding/consent` (camada 0: ToS+privacidade) **persistido** (user_id, versão, ts — RN-088; protótipo só troca texto `onboarding.html:255-257`).
- Cada turno → `POST /api/onboarding/message` (model haiku, retorna próxima fala + step, RN-086 ≤4min; nunca coleta antes do aceite RN-087).
- **Micro-consent de saúde inline (Camada 1, RN-052/RN-089, E3.T4):** ao tocar chip "Saúde" OU revelar dado de saúde no texto, Yumi insere bolha "Vou tratar dados de saúde… posso? [Autorizo] [Só outras áreas]" — **1 toque, prévio ao processamento**, registrado com finalidade+ts. Sem isso, área Saúde não ativa.
- "Confirmar áreas" só age com **≥1 área** (RN-091). → `review`.

**(5) A11y:** `AreaChip` `role=button`+`aria-pressed`; bolhas com `aria-live="polite"` para leitor anunciar respostas; foco vai ao input após aceite; send `aria-label`; `prefers-reduced-motion` desliga `msgSlide`; contraste da bolha ≥AA.

**(6) RN + copy:** RN-086/087/088/089/090/091/093. Termos exibem "**Não substituo profissionais de saúde, psicologia ou finanças**" (`onboarding.html:213`) + política **stateful correta** (`[DECISÃO DA-3]` — não usar "não armazena"). ≤8 chips (Hick).

**(7) Tokens:** brand no progress/avatar; Ambient Glow **não** aqui (onboarding é claro); Satoshi bubbles, Inter meta.

---

### 3.6 Review / Ativação — `onboarding/review`

**(1) Origem:** `pf/review.html` (gate final). `max-width:580px`.

**(2) Árvore:** back "Voltar" › progress dots (5, último ativo) › H1 "Tudo pronto." › `Card` **Resumo** (plano · áreas ativas · ferramentas · mentores) › `Card` **Suas áreas** (1–3 `area-item` com mentor + 3 especialistas + "Editar") › `Card` **roster** agrupado **mentor→especialistas** (Miller — não lista corrida de 12, `SPEC-ux §8.2`) › `Card` **`DisclaimerCard`** por área (CVV/SAMU ≥7:1) › `Card` **Consentimento** (`ConsentCheckbox` reais) › `Button` "Ativar meus mentores" (`disabled` até todos) › final-note "amanhã 07:30 primeiro check-in".

**(3) Estados:** default; botão disabled até todos os consents (`review.html:280-284`); loading ao ativar; success "Mentores ativados" + toast persistido → dashboard; error genérico.

**(4) Interações + API:** `GET /api/onboarding/summary`. `POST /api/onboarding/activate` (RN-092: só com todos consents obrigatórios; cria 1–3 LifeArea+Mentor+Specialist; registra consents; **agenda 1º check-in 07:30**; audit event). Botão só habilita com todos marcados (`checkAll`).

**(5) A11y:** **`ConsentCheckbox` = input real ≥24px** (corrige `<div onclick>` 20px `review.html:62,252` — R9); label associado; foco visível; roster agrupado com headings; DisclaimerCard como conteúdo acessível (não só visual), CVV `<strong>`.

**(6) RN + copy:** RN-057 (**checkbox de saúde dedicado** separado do "compreendi avisos" — art. 11), RN-013 (tela reflete **tier real**, corrige "RONIN R$97" fixo `review.html:104`; RONIN é grátis RN-001 — `[DECISÃO]` confirmar rótulo). RN-053 (revogável ≤2 toques). RN-055 (canal DPO `dpo@ktana.ai` visível). Copy sem "não armazena".

**(7) Tokens:** `--brand` botão/labels; DisclaimerCard exige contraste reforçado (token de emergência ≥7:1, **não** `#FF9500`).

---

### 3.7 Connect / Fontes — `(app)/connect`

**(1) Origem:** `pf/connect.html`. `max-width:680px`. **MVP restringe fontes a Oura + Google Calendar** (RN-063); as demais categorias ficam visíveis como "em breve"/desabilitadas ou fora do MVP (voz/ElevenLabs = RN-010/RN-064; áudio/redes de terceiros = RN-064/RN-065).

**(2) Árvore:** H1 "Conexões e Fontes" › sub › `stats-bar` (Conectados/Ativo/Disponíveis) › `category` (label + `connectors`): Comunicação (WhatsApp) · Saúde (**Oura**) · Produtividade (**Google Calendar**) — cada item = `ConnectorCard`. `privacy` note no fim.

**(3) Estados:** por card: Conectar / Conectado / Ativo; loading OAuth; error OAuth tratado (`SPEC-frontend E7.T1`); consent JIT modal antes de conectar.

**(4) Interações + API:** `GET /api/connectors` (status por fonte). "Conectar" → **consent just-in-time (Camada 3, RN-056/RN-065)**: modal declara finalidade + "leremos sono/atividade; **NÃO** leremos mensagens de terceiros" → `POST /api/connectors/:key/connect` (OAuth **server-side**, tokens cifrados at-rest, **nunca no front** RN-069). Gate: sem consent → leitura bloqueada no backend (RN-050).

**(5) A11y:** `btn-status` ≥44px (já `connect.html:43`); estado não só cor (dot + rótulo "Conectado"/"Ativo"); modal consent com foco preso + Esc.

**(6) RN + copy:** **RN-058 CRÍTICO** — remover `connect.html:493` "A KTANA não armazena seus dados. Consulta em tempo real." e `connect.html:132` "observam conversas"; reescrever para política **stateful consentida, cifrada, no Brasil** + "você conversa com seus mentores" (`E9.T4`, `[DECISÃO DA-3]`). RN-063/064/065/069.

**(7) Tokens:** cores de ícone por serviço (exceção controlada), `--brand` labels, `--success` "Conectado".

---

### 3.8 Meu dia (Dashboard) — `(app)/` (E8.T2)

**(1) Origem:** `pf/dashboard.html`. `max-width:760px` sob `gradient-header`.

**(2) Árvore:** `AppShell` › `main`: `GreetingStats` (H1 saudação + stats) › **`MentorChat variant="hero"`** (Ambient Glow "comando central", `dashboard.html:26-186` — protótipo tem o CSS mas a instância está omitida; **incluir** como comando Yumi onipresente, `SPEC-ux §8.1`) › section "Recomendações dos mentores" (count + `RecommendationCard[]`) › section "Minhas áreas" (`AreaCard[]` grid 4→2 — **só áreas escolhidas**, não 8 fixas, RN-017) › section "Atividade dos mentores" (`ActivityFeed`) › section "Seus mentores cuidando hoje" (count "1/4" + `goals-card` com `goal-item[]` status done/pending + fonte + mentor).

**(3) Estados (E8.T2, 4 obrigatórios):**
- **loading:** skeletons de greeting/reco/áreas/feed.
- **empty (usuário novo):** trocar "Boa tarde, Julio / 12 ações" por saudação real + card Yumi "Seu time foi ativado. Amanhã 07:30 chega seu 1º check-in. Quer definir sua 1ª meta?" + CTA; grid mostra só áreas escolhidas; **sem** recomendações/feed falsos (RN-037, `SPEC-ux §6.1`).
- **error:** `ErrorState` + retry.
- **success:** dados reais; `const recos = Array.isArray(data.recommendations) ? … : []` etc.

**(4) Interações + API:** `GET /api/dashboard` (agregado: stats + recomendações + áreas + feed + metas de hoje; shape estável, E4.T4). Aceitar reco → `POST /api/approvals/:id` (status ACCEPTED, otimista + rollback; some da fila; RN-045/RN-047). Área click → `areas/[area]`. Chat hero → SSE. Feed reflete WhatsApp (RN-046). `refetchOnWindowFocus` para refletir estado criado pelo Hermes (`SPEC-frontend §7.2`).

**(5) A11y:** sections com `<h2>`/`aria-labelledby`; status de área dot+label; botões Aceitar/Ignorar ≥44px; reduce-motion desliga orbs/fade cascata; skip-link do AppShell.

**(6) RN + copy:** RN-017 (1–3 áreas, não 8), RN-037 (empty real), RN-038 (web = espelho read-mostly), RN-046. Sem dado hardcoded.

**(7) Tokens:** acentos de área (`SPEC-design §1.4`, `[DECISÃO DA-6]`), Ambient Glow tokens, `--surface`/`--white`/hairline.

---

### 3.9 Metas — `(app)/goals` (E8.T3)

**(1) Origem:** `pf/goals.html`. `max-width:720px`.

**(2) Árvore:** `page-header` (H1 "Metas de Vida" + sub) › `mentor-summary` (avatar Yumi + resumo do dia) › `overall-card` (`ProgressRing` + `areas-breakdown` mini-barras por área) › `GoalCard[]` (1 por área ativa, cada com até 3 `HabitRow` + status do mentor) › `chat-cta` "Falar com Yumi sobre ajustar minhas metas" (→chat, co-criação RN-027).

**(3) Estados:**
- **empty (CRÍTICO, LACUNA J2.1):** protótipo mostra 8 metas hardcoded (`goals.html:234-601`). Usuário novo → `EmptyState` central "Você ainda não tem metas. Fale com a Yumi pra criar a primeira" + CTA; **NÃO** mostrar ring 67% falso (RN-037).
- **loading:** skeleton ring + cards. **error:** ErrorState. **success:** metas reais.

**(4) Interações + API:** `GET /api/goals`. Criar/ajustar = **conversa** (`chat-cta` → chat; Yumi co-cria 4DX WIG, RN-027) — não formulário. `PATCH /api/goals` progress 0-100 (RN-029). Card click → área.

**(5) A11y:** `ProgressRing` com texto acessível (não só SVG); mini-barras com % textual; cards focáveis (Enter navega); acentos não como único sinal.

**(6) RN + copy:** RN-028 (mentor visível, zero órfã), RN-029 (0-100), RN-030 (≤3 hábitos-lead), RN-027 (co-criação por conversa), RN-037 (empty real). Card legível ≤3s (o quê/quem/quanto).

**(7) Tokens:** `--brand` ring/pct, acentos por área nas mini-barras, Zen Dots nos números.

---

### 3.10 Hábitos — `(app)/habits` (E8.T3)

**(1) Origem:** `pf/habits.html`. `max-width:720px`. **`MentorChat variant="hero"`** no topo (dark full-width, `habits.html:150-188`).

**(2) Árvore:** `MentorChat hero` (Yumi "Seus hábitos", resumo "5 de 12 confirmados") › `StreakCalendar` (número 56px + grid 10) › `Card` "Hoje — monitorado pelos mentores": blocos **Manhã/Tarde/Noite** (`time-block`) com `HabitRow[]` (confirmed/pending) › `WeeklyBars` (resumo semanal) › `CorrelationCard` ("Yumi descobriu").

**(3) Estados:**
- **empty (LACUNA):** streak **0** + copy encorajadora (não 23 `habits.html:195`); sem hábitos → EmptyState "Seus hábitos aparecem aqui quando o time começar a monitorar"; sem correlação falsa.
- **loading:** skeleton streak + rows ("Dr. Kenji está lendo seu Oura…" honesto). **error:** ErrorState. **fonte offline:** hábito vira "sem dado" + "confirmar manualmente?" (NÃO `missed` automático, RN-036).

**(4) Interações + API:** `GET /api/habits`. **Confirmação automática por fonte** é padrão (selo "X confirmou via Y", RN-033). **Override manual (RN-035, J3.4):** toda `HabitRow` tem escape "marquei / não fiz" ≤1 toque → `POST /api/checkins` (idempotente por (hábito, dia), RN-031; `kind` MORNING/EVENING/WEEKLY/HABIT, RN-032). Streak incrementa/reseta (RN-034). Chat hero → SSE.

**(5) A11y:** `habit-status` 44×44 (já `habits.html:97`); confirmed/pending = ícone + cor (não só cor); override acessível por teclado; reduce-motion desliga orbs/spin/`rotateLine`; contraste do texto de fonte ≥AA (escurecer `#AEAEB2`).

**(6) RN + copy:** RN-031/032/033/034/035/036/037. Streak "don't break the chain" sem punição. Fonte de saúde MVP = Oura/Calendar (RN-063) — ajustar labels "Apple Watch/Headspace" do protótipo para fontes reais do MVP.

**(7) Tokens:** Ambient Glow hero, `--brand` streak/confirmed, acento por área nos dots, Zen Dots streak number.

---

### 3.11 Chat mentor — `(app)/chat` (E8.T4)

**(1) Origem:** `pf/chat.html` (full Ambient Glow). Mentor resolvido por `agentKey` (não nome, RN-021).

**(2) Árvore (`MentorChat variant="full"`):** `header` claro sticky (back + `MentorAvatar` + nome/role/Online + tabs **Chat/Histórico** `chat.html:635-638`) › `metrics` strip (opcional por área) › `chat-zone` dark: orbs + `chat-layout` (`chat-main` = `pipeline-stages` durante processamento + `chat[]` bolhas agente/user + `mentor-mention` + `tool-indicator` "via X" + typing enhanced; `context-sidebar` desktop com métricas/recomendações/mentores conectados, toggle `chat.html:657`) › `input-area`: `suggestions[]` + input dark (textarea auto-grow + anexar + select agente + send).

**(3) Estados:** default (histórico paginado de `/api/chat/history`); **streaming** (pipeline stages + typing "X está analisando…", tokens chegando); error LLM (bolha amigável + retry, nunca stack); empty (primeira conversa: greeting do mentor + suggestions); guardrail de crise (RN-062: resposta CVV 188/SAMU 192, evento auditado).

**(4) Interações + API:** enviar → `POST /api/chat/:agentKey` **SSE streaming**, zero key no client (`SPEC-frontend §6`, E8.T4). CSRF no POST. Histórico via `GET /api/chat/history` (paginado, **não localStorage**). Suggestions preenchem input. Aceitar recomendação in-chat → `POST /api/approvals/:id`. Menção resolve por agentId.

**(5) A11y:** input `aria-label`; send `aria-label="Enviar"`; `chat` com `aria-live="polite"` (anuncia streaming sem spammar); tabs `role=tab`/`aria-selected`; sidebar toggle `aria-expanded`; orbs `aria-hidden`; reduce-motion desliga orbs/spin/pipeline anim; contraste texto agente `#E5E5EA`/`#0A0A0A` OK; foco visível no input dark.

**(6) RN + copy:** RN-021 (agentKey), RN-024 (check-in só estado da área), RN-062 (protocolo de crise CVV/SAMU), RN-060/061 (não diagnostica/prescreve — guardrail server-side; front só exibe). Resposta pode terminar "te mando pelo WhatsApp" (`pf-chat-widget.js:155`) porque a ação real é do Hermes; front reflete.

**(7) Tokens:** Ambient Glow completo (`SPEC-design §1.10`): `#0A0A0A`, 3 orbs, input glow + borda cônica, glass bubble, `--brand` send.

---

## 4. Checklist de aceite frontend (por tela do MVP)

- [ ] Navegada 1:1 vs protótipo (fidelidade visual aprovada; divergência estética = rejeitado).
- [ ] 4 estados (loading/error/empty/success) navegáveis; **empty real** (zero dado hardcoded do "Julio").
- [ ] `Array.isArray` guard antes de todo `.map()`; sem crash com resposta inesperada.
- [ ] Erro do backend nunca vaza detalhado; `error.tsx` por segmento.
- [ ] Zero secret/endpoint interno no bundle; só `/api/*`; sessão só cookie `__Host-`.
- [ ] CSRF em toda mutação; SSE do chat sem key; sem `dangerouslySetInnerHTML`.
- [ ] `ConsentCheckbox` = input real ≥24px; `AreaChip`/consent operáveis por teclado (não `<div onclick>`).
- [ ] Contraste texto ≥4.5:1 (cinzas ≥`#6E6E73`); **DisclaimerCard + CVV 188/SAMU 192 ≥7:1**.
- [ ] `prefers-reduced-motion` desliga orbs/spin/cascatas em todas as telas.
- [ ] Touch ≥44px; foco visível (ring brand) em todos interativos; skip-link + landmarks.
- [ ] Copy sem "não armazena dados" / "observam conversas" (RN-058); política stateful correta.
- [ ] Tokens `var(--token)` (zero hex literal); fontes self-host; JetBrains Mono fora do bundle.
- [ ] Lighthouse A11y ≥95 + axe zero erro sério nas 5 telas núcleo (E9.T5).

---

## 5. Decisões abertas que travam/afetam o front

| ID | Decisão | Impacto no front | Dono |
|---|---|---|---|
| `[DECISÃO DA-3]` | Copy stateful ("não armazena" é falsa) | connect/onboarding/review/settings — reescrever (RN-058, E9.T4) | Julio/DPO |
| `[DECISÃO DA-6]` | 8 acentos distintos (Mente≠Relacionamentos; Error≠Saúde) | `MentorAvatar`/`AreaCard`/mini-barras resolvem cor por `areaId` | Julio (E9.T3) |
| `[DECISÃO §7.3 SPEC-frontend]` | "não armazena" vs histórico paginável | se não persiste, chat/hábitos não paginam histórico | SPEC-backend antes de F3 |
| `[DECISÃO]` | Rótulo de plano no review (RONIN grátis vs "R$97" fixo) | `Summary` reflete tier real (RN-013) | Julio |
| `[DECISÃO DA-4]` | Naming dos agentes (fábrica vs usuário nomeia) | display name; **não** afeta `agentId` (RN-026) | Julio |

---

## Apêndice · Cobertura de leitura (anti-alucinação)

- **Lidos na íntegra (protótipo):** `onboarding.html`, `dashboard.html`, `goals.html`, `habits.html`, `review.html`, `connect.html`, `auth/{signup,login,verify,forgot}.html`, `pf-chat-widget.js`, `shared.css`; `chat.html` (head + `chat.html:620-958` corpo/scripts); `shared-nav.js:53-99` (grupos PF).
- **Lidos na íntegra (SPECs):** `SPEC-design-system-v1.md`, `SPEC-frontend-viabilidade-v1.md`, `SPEC-ux-jornada-v1.md`, `REGRAS-DE-NEGOCIO-v1.md`, `BREAKDOWN-MVP-v1.md`; `SPEC-MASTER-v1.md` (§0-3).
- **Estados derivados (R20, não inventados):** empty/loading/error de dashboard/goals/habits (protótipo só tem estado populado), override manual de hábito, tela de review semanal (base `WeeklyBars`), `ConsentCheckbox`/`AreaChip` acessíveis (protótipo usa `<div onclick>`).
- **Não redefinido aqui:** tokens (fonte = `SPEC-design §1`), contratos de API do backend (SPEC-backend), motor Hermes/roteamento (SPEC-backend).
- **Conflitos reportados (não resolvidos):** acento Mente/Relacionamentos, "não armazena" vs stateful, rótulo de plano no review, colisão de nomes de mentor — todos marcados `[DECISÃO]`.

**Fim — FS-FRONTEND v1.**

RALF_STORY_COMPLETE: fs-frontend
