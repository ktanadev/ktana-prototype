# SPEC · FRONTEND VIABILIDADE · KTANA "Seu time de vida" (PF) — v1

- **Data:** 2026-07-04
- **Fase:** GSD FASE 1 · SPEC (seção viabilidade frontend). **NÃO é build** — é documento de viabilidade técnica de front.
- **Autor:** Engenheiro Frontend Sênior (sessão SPEC)
- **Papel deste doc:** responder *"é viável migrar as 40 telas do protótipo para um app Next.js real, multi-tenant, com zero secret no front?"* — com estratégia, estrutura, riscos e esforço.
- **Fonte canônica lida (cite `arquivo:linha`):**
  - Discovery: `~/ktana-prototype/docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md` (referenciado como `discovery.md:N`)
  - Protótipo: `~/ktana-prototype/pf/` (39 telas + `pf/auth/` 4 telas) + `pf/pf-chat-widget.js` + `shared.css` + `shared-nav.js`
- **Regra anti-alucinação:** cada afirmação cita `arquivo:linha` ou marca `[decisão aberta]` / `[inferido]`. Onde o protótipo é inconsistente, o conflito é reportado — não resolvido por invenção.
- **Premissa OBRIGATÓRIA (Julio):** **ZERO API/secret no front.** O front só chama `/api/*` relativo, autenticado por cookie httpOnly; nenhuma key no bundle. (Hoje um vazamento de key foi achado no admin — ver §5.1 e §6.)

---

## 1. Contexto

O protótipo `pf/` é **HTML estático** (GitHub Pages) — CSS maduro embutido por página, JS de demo (respostas mockadas via `setTimeout`), navegação injetada client-side (`shared-nav.js:54-93`) e chat de mentor injetado por página (`pf-chat-widget.js:40-113`). É um **design contract visual pronto**, não um produto: não há auth real, estado, backend ou multi-tenant.

O produto real precisa de: Next.js 16 App Router + Tailwind v4 + shadcn/ui, autenticação por sessão httpOnly, BFF (`/api/*`) que fala com o backend/Letta/Evolution **sem expor segredo**, e telas que **refletem o estado que o Hermes cria e monitora** (`discovery.md:210-238`). Esta SPEC cobre **apenas a camada de front** — o backend, o motor Hermes e a ingestão de sinais são especificados em SPECs próprias.

**Valor de negócio da migração:** preservar 100% do investimento de design (40 telas, tom KTANA, Ambient Glow) e transformá-lo em app seguro, acessível e stateful, sem reabrir decisões de UI.

---

## 2. Escopo

### IN scope (viabilidade front)
1. Estratégia de migração das 40 telas estáticas → app Next.js real, reuso do design contract 1:1 (§4).
2. Estrutura de rotas/telas multi-tenant (rota por usuário logado) (§5).
3. Chat widget "Ambient Glow" conversando com Yumi/mentores via BFF com streaming, sem key (§6).
4. Integração com backend/WhatsApp: como o front **reflete** (lê) o estado que o Hermes cria/monitora, consumindo só `/api/*` (§7).
5. Padrões obrigatórios: zero secret, sanitização, estados de erro (guard `Array.isArray`), acessibilidade semântica, i18n as-needed (§8).
6. Riscos front + esforço estimado por bloco (§9, §10).

### OUT of scope (outras SPECs)
- Modelo de dados / contratos de API do backend (`discovery.md:299-303`).
- Motor Hermes (SOUL multi-mentor, scheduler proativo) (`discovery.md:305-317`).
- Ingestão de wearables/sinais e motor SenseiIA (`discovery.md:363-368`).
- Billing/planos (reconciliar tiers) (`discovery.md:380`).
- Decisão de repo/host e ordem PF×PJ (`discovery.md:377-378`).

---

## 3. Comportamentos-chave (BDD)

- **Onboarding conversacional (Yumi):** *Given* usuário novo autenticado, *When* completa a conversa (aceite de termos → nome → rotina → seleção de áreas → proposta de time), *Then* o front persiste o plano via `POST /api/onboarding/*` e redireciona a `/app` (hoje o protótipo faz `location.href='dashboard.html'` com estado só em memória — `onboarding.html:299-303`).
- **Dashboard reflete estado real:** *Given* usuário com plano ativo, *When* abre `/app`, *Then* stats, recomendações, grid de 8 áreas e "metas de hoje" vêm de `GET /api/day` (protótipo tem tudo hardcoded — `dashboard.html:219-430`).
- **Chat com mentor via BFF streaming:** *Given* usuário em qualquer tela, *When* envia mensagem no widget, *Then* a resposta chega em streaming de `/api/chat` (SSE), sem key no client (protótipo responde com `setTimeout` + array de frases mockadas — `pf-chat-widget.js:143-162`).
- **Zero secret no bundle:** *Given* build de produção, *When* inspeciona `.next/static/**`, *Then* nenhuma API key, token ou endpoint interno aparece (§8.1).
- **Guard de erro:** *Given* `/api/*` retorna erro/objeto inesperado, *When* a tela renderiza uma lista, *Then* usa `Array.isArray(x) ? x : []` e mostra estado de erro/empty — nunca quebra (§8.3).

---

## 4. Estratégia de migração das 40 telas → app Next.js

### 4.1 Princípio: design contract 1:1, comportamento novo

O CSS do protótipo é a **fonte de verdade visual**. A migração **não redesenha** — extrai tokens, converte HTML em componentes e troca dados mockados por `/api/*`.

**Tokens (de `shared.css`) → Tailwind v4 `@theme` + CSS variables:**
- Cores: `--brand:#D70030` (`shared.css` `.text-brand`), superfícies `#F5F5F7`/`#FFF`/`#0A0A0A` (light/card/dark ambient), texto `#1D1D1F`/`#6E6E73`/`#86868B`/`#AEAEB2` (`.text-1..4`), accents por área (Saúde `#D70030`, Mente `#5E6AD2`, Carreira `#FF9F0A`, Finanças `#30D158`, Propósito `#BF5AF2`, Relacionamentos `#FF375F`, Casa `#64D2FF` — de `pf-chat-widget.js:14-21`).
- Tipografia: **Zen Dots** (display/brand), **Satoshi** self-hosted woff2 (body, `shared.css` `@font-face`), **Inter** (UI/labels/botões). Regra: `.font-display`/`.font-body`/`.font-ui` viram utilitários Tailwind. Satoshi já é self-hosted (`fonts/Satoshi-*.woff2`) — manter self-host (perf + zero request a fonts.googleapis para Satoshi; Inter/Zen Dots hoje vêm do Google — **avaliar self-host para CSP estrita**, §8.1).
- Raio: cards `20px` (`.card`), inputs/botões `12px`, chat bubbles `14–24px`, avatares `50%`.

**Mapa de conversão:**
| Artefato protótipo | Vira no app |
|---|---|
| `shared.css` (tokens+componentes globais) | `app/globals.css` (`@theme`) + shadcn base |
| `.card` / `.input` / `.btn` (`shared.css`) | shadcn `Card` / `Input` / `Button` com variantes KTANA |
| `shared-nav.js` (nav injetada, grupos `:54-93`) | `<AppShell>` server component (nav declarativa, sem JS de injeção) |
| `pf-chat-widget.js` (chat por página) | `<MentorChat>` client component (§6) |
| `onboarding.html` script (steps Yumi `:270-303`) | `<OnboardingFlow>` client + Server Actions |
| CSS embutido por página (`<style>` em cada `.html`) | classes Tailwind + `@layer components` compartilhado |
| Avatares SVG samurai por mentor (`pf-chat-widget.js:51-58`) | `<MentorAvatar mentor=... />` |

### 4.2 O que vira componente compartilhado (`components/`)

Derivado da repetição real entre telas:
- **`AppShell`** — layout com nav (grupos de `shared-nav.js:54-93`: Meu dia/Metas/Hábitos/Recomendações/Insights/Atividade · 8 áreas · Config mentores/especialistas · SenseiIA · Cérebro/Frameworks/Espírito · Automações). Sidebar desktop + bottom-nav/drawer mobile.
- **`AreaPage`** — template único das 8 áreas (`discovery.md:65-67`): back link, header, card do mentor, card de especialistas (3), bloco de gráficos (único que varia por área), metas semanais, atividade recente, disclaimer obrigatório, botão "Falar com [mentor]". As 8 áreas = 1 componente + config por área (mentor, accent, referências, sensores).
- **`MentorChat`** (Ambient Glow, §6) — usado no dashboard (`dashboard.html:27-65`) e injetado por página no protótipo (`pf-chat-widget.js`).
- **`MentorAvatar`**, **`AreaCard`**, **`GoalCard`**, **`HabitRow`**, **`RecommendationItem`**, **`ActivityLogItem`**, **`InsightCard`**, **`ConnectorCard`**, **`StatPill`**, **`DisclaimerCard`** (bloco CVV/SAMU obrigatório em telas sensíveis — `area-mente.html:473-477`, `landing.html:60`).
- **`OnboardingFlow`** — motor conversacional (progress bar, bubbles, area-chips, quick-actions — `onboarding.html:16-58`).

### 4.3 Ordem de migração (fatias verticais, alinhada ao Discovery §9.1)
1. **Design foundation:** tokens + fonts self-host + shadcn base + `AppShell` + `AreaPage` template. (Sem dados; só o casco visual fiel.)
2. **Auth + Onboarding** (`pf/auth/*` + `yumi.html`/`onboarding.html`/`review.html`) → primeiras rotas com sessão real.
3. **Núcleo diário** (`dashboard`, `goals`, `habits`, `approvals`, `activity`, `chat`) → consumo de `/api/day`, `/api/goals`, `/api/habits`.
4. **8 áreas** via `AreaPage` + config.
5. **SenseiIA + Conexões + Config** (telas restantes) conforme fatias 3–5 do Discovery.

**Regra de fidelidade:** cada tela migrada é navegada e comparada 1:1 ao protótipo (mesma hierarquia, spacing, cor, tipografia). Divergência estética = rejeitado (pré-flight de design).

---

## 5. Estrutura de rotas/telas (multi-tenant)

App Router, tudo sob sessão. `tenant_id`/`user_id` **sempre da sessão server-side**, nunca da URL/query/payload (§8.2). Rota "por usuário logado" = sem `:userId` na URL pública; o BFF resolve o dono pela sessão.

```
app/
├── (marketing)/
│   └── landing/page.tsx           ← público (landing.html) · único fora do gate
├── (auth)/
│   ├── login/ signup/ verify/ forgot/   ← pf/auth/* · sem sessão
│   └── layout.tsx                 ← layout minimal, sem AppShell
├── onboarding/
│   ├── page.tsx                   ← OnboardingFlow (Yumi) · yumi.html+onboarding.html
│   └── review/page.tsx            ← gate final (review.html) → ativar
├── (app)/                          ← GATE: middleware exige sessão httpOnly válida
│   ├── layout.tsx                 ← AppShell (nav + MentorChat)
│   ├── page.tsx                   ← "Meu dia" (dashboard.html)
│   ├── goals/ habits/ approvals/ activity/ chat/
│   ├── areas/[area]/page.tsx      ← AreaPage · [area]∈{saude,mente,...} VALIDADO contra allowlist
│   ├── sensei/{painel,correlacoes,insights,sessoes,pessoas,fontes}/
│   ├── brain/ psychology/ frameworks/ spirit/ evolution/ insights/
│   ├── connect/ wearables/
│   ├── mentor-config/ specialist-config/ profile/
│   ├── settings/                  ← inclui aba Plano (tiers [decisão aberta])
│   └── automations/{solutions,builder,builder-workflows}/
└── api/                            ← BFF Route Handlers (proxy p/ backend/Letta, injeta sessão)
    ├── auth/[...]/route.ts
    ├── chat/route.ts              ← SSE streaming (§6)
    ├── day/ goals/ habits/ approvals/ activity/ areas/[area]/route.ts
    ├── onboarding/route.ts
    └── connectors/ sensei/ insights/route.ts
```

**Notas:**
- `[area]` é dinâmica mas **validada contra allowlist fixa de 8 áreas** (`shared-nav.js:62-69`) — jamais renderiza área arbitrária (evita path/enum injection).
- **Multi-tenant:** o `middleware.ts` protege `(app)/*`, valida sessão e redireciona não-autenticado para `/login`. Nenhuma rota expõe `userId`. Cross-tenant é impossível pelo front pois todo dado vem de `/api/*` que injeta o dono da sessão.
- **Colisões de nomes de mentor** (`discovery.md:193`: Takeshi/Mika/Sora repetem) — o front referencia mentor por **ID estável do backend**, nunca por nome, para roteamento/chat.

---

## 6. Chat widget "Ambient Glow" (Yumi/mentores via BFF)

### 6.1 O que existe (protótipo)
- **Ambient Glow** = zona de chat dark (`#0A0A0A`) com 3 orbs animados (`dashboard.html:27-65`, `@keyframes orbDriftC1..3`). Estética premium, é o "comando central" do dashboard.
- **Chat por página:** `pf-chat-widget.js` injeta um chat contextual com o mentor da página (`mentors` map `:13-38`), avatar SVG por mentor (`:51-58`), e **já sanitiza input** via `escapeH()` com `createTextNode` (`:164`) — padrão correto a preservar. Respostas hoje são mock (`setTimeout` + array `:152-162`).

### 6.2 Implementação real (streaming via BFF, zero key)
- Componente **`<MentorChat mentor=... context=...>`** client, visual = Ambient Glow (orbs como CSS puro, `prefers-reduced-motion` desliga animação — §8.4).
- **Transporte: SSE** (Server-Sent Events) via `GET/POST /api/chat` (Route Handler). Justificativa vs WebSocket: streaming de tokens LLM é unidirecional (server→client), SSE é mais simples, funciona sobre HTTP/2, reconecta nativo, e não exige servidor stateful de socket. WebSocket só se houver necessidade futura de full-duplex (voz).
- **Fluxo sem secret:**
  ```
  <MentorChat> --fetch('/api/chat', {credentials:'include'})--> Route Handler (server)
     Route Handler: lê sessão httpOnly → resolve tenant/user/mentor
        → chama backend/Letta COM a key server-side (nunca no client)
        → repassa stream de tokens como SSE ao client
  ```
  A key do LLM/Letta vive só no server do Route Handler (env server-side). O client nunca vê endpoint interno nem token (`security-dev-best-practices.md` R1/R2).
- **Sanitização:** manter `escapeH`/`createTextNode` (`pf-chat-widget.js:164`); no React, renderizar como texto (JSX escapa por padrão). Se algum dia renderizar markdown do mentor, usar sanitizer (DOMPurify) — **`dangerouslySetInnerHTML` proibido**.
- **CSRF:** o `POST /api/chat` (e toda mutação) valida CSRF token server-side, não confia só em SameSite.
- **Estado:** histórico de conversa vem de `/api/chat/history` (paginado); o client não persiste em localStorage (regra: zero token/sessão em storage).
- **Reflexo do WhatsApp:** o widget e o WhatsApp compartilham o **mesmo backend conversacional** (Hermes) — a resposta pode terminar com "te mando pelo WhatsApp" (`pf-chat-widget.js:155`) porque a ação real é executada pelo Hermes; o front só exibe.

---

## 7. Integração com backend / WhatsApp (o front reflete, não comanda)

**Tese do Discovery:** as telas são o **espelho visual** do estado que o Hermes cria/monitora (`discovery.md:16, 210-238`). O WhatsApp é o **canal principal** dos mentores (`discovery.md:257`), não uma tela — o front não envia WhatsApp, ele **mostra** o que aconteceu lá.

### 7.1 Padrão de consumo (só `/api/*`)
- **Leitura:** React Query (TanStack) com `credentials:'include'`, cache + retry + revalidação. Ex.: `useDay()` → `GET /api/day` alimenta dashboard; `useArea('saude')` → `GET /api/areas/saude`.
- **Escrita:** Server Actions ou `POST /api/*` via Route Handler com CSRF. Ex.: aceitar/ignorar recomendação (`approvals`), marcar hábito (`habits`), aceitar termos (`onboarding`).
- **Nunca** o front chama Evolution/Letta/cérebro direto — tudo passa pelo BFF que injeta sessão e segredo.

### 7.2 Sincronização de estado criado pelo Hermes (metas/hábitos/check-ins)
O Hermes escreve estado (via WhatsApp e scheduler) que o front precisa refletir **quase em tempo real**:
| Evento Hermes (backend) | Como o front sincroniza |
|---|---|
| Briefing matinal enviado (`dashboard.html:352`) | Feed de atividade via `GET /api/activity` (polling leve + revalidate on focus) |
| Meta confirmada por fonte ("Apple Watch confirmou 22min" `dashboard.html:392`) | `GET /api/day` invalida ao voltar o foco; opcional SSE `/api/events` para push |
| Nova recomendação do mentor | Badge na nav + `GET /api/approvals`; push opcional via SSE |
| Hábito marcado / streak | `GET /api/habits` revalida |
- **Estratégia recomendada:** React Query com `refetchOnWindowFocus` + polling curto nas telas ativas; **canal SSE `/api/events`** (opcional, fatia 2) para push de recomendações/confirmações sem polling. WebSocket só se necessidade full-duplex surgir.
- **Consistência:** o front é **read-mostly** sobre o estado do Hermes; ações do usuário (aceitar/marcar) são otimistas com rollback no erro.

### 7.3 Conflito de arquitetura a resolver antes de codar
Promessa "KTANA não armazena, consulta em tempo real" (`connect.html:493`, `discovery.md:206,381`) **conflita** com estado histórico (metas/hábitos/correlações que o front precisa listar). **[Decisão aberta §10]** — impacta diretamente o cache do front: se não há estado persistido, o front não pode paginar histórico. Precisa ser resolvida na SPEC de backend antes da fatia 3.

---

## 8. Padrões obrigatórios (P0)

### 8.1 Zero secret no front
- Só `NEXT_PUBLIC_*` com **URL pública** (nunca key). Todo segredo (LLM/Letta/Evolution/cérebro) vive server-side no Route Handler.
- **BFF pattern:** endpoints internos nunca hardcoded no client; o client chama `/api/*` relativo; o Route Handler mantém a URL real opaca (`security-dev-best-practices.md` R2).
- **CSP** via `next.config.js`: `default-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'; script-src 'self' 'nonce-…'`. Para CSP estrita, **self-host de Inter/Zen Dots** (hoje via `fonts.googleapis.com` em `onboarding.html:7`) evita `style-src`/`font-src` a terceiro. Satoshi já é self-host.
- **Gate de CI:** grep no bundle `.next/static/**` por `API_KEY|Bearer|sk-|token=` → falha o build se achar. (Previne o vazamento visto no admin.)
- Sessão em **cookie httpOnly + Secure + SameSite=Lax + prefixo `__Host-`** — nunca `localStorage`/`sessionStorage` (`security-dev-best-practices.md` R9, vedação).

### 8.2 tenant/user isolation
- `tenant_id`/`user_id` **sempre da sessão server-side**; jamais de URL/query/payload. `middleware.ts` valida sessão em `(app)/*`. Rota de área valida `[area]` contra allowlist de 8.

### 8.3 Estados de erro + guard `Array.isArray` (bug real do admin)
- **Bug de referência:** hoje o admin quebra ao renderizar lista quando `/api/*` retorna objeto/erro em vez de array. **Regra:** toda renderização de lista usa `const items = Array.isArray(data) ? data : []` antes de `.map()`. Zero `data.map()` cru.
- Todo `useQuery` tem 3 estados de UI explícitos: **loading** (Skeleton fiel ao layout), **error** (mensagem genérica + retry, **sem** vazar erro detalhado do backend), **empty** (EmptyState com CTA). Nunca tela branca/crash.
- Error boundary por segmento (`error.tsx` do App Router) para falha inesperada.

### 8.4 Acessibilidade semântica
- HTML semântico (`<nav>`, `<main>`, `<button>` real — não `<div onclick>`), `aria-label` em todo controle sem texto (ex.: botão send do chat `pf-chat-widget.js:75`), foco visível (ring), navegação por teclado (Tab/Enter/Esc), `prefers-reduced-motion` desliga orbs do Ambient Glow e animações de bubble (`onboarding.html` `@keyframes msgSlide`). Touch targets ≥44px (o protótipo já respeita: `.area-chip{min-height:44px}` `onboarding.html:39`). Contraste AA — validar accents claros (ex.: `#64D2FF` Casa) sobre branco em texto pequeno.
- Disclaimers/CVV como conteúdo acessível (não só visual) em telas sensíveis.

### 8.5 i18n as-needed
- pt-BR default (protótipo é pt-BR, `lang="pt-BR"`). Estrutura preparada para i18n (strings fora do JSX em telas novas), mas **sem** overhead de multi-locale enquanto só pt-BR — `as-needed` conforme padrão KTANA/CLAUDE.md.

---

## 9. Riscos front + mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| **Vazamento de secret no bundle** (já ocorreu no admin) | Crítico | BFF pattern + gate de CI grep no `.next/static` + revisão cyber antes de deploy |
| **CSS embutido por página** (cada `.html` tem `<style>` próprio) dificulta reuso e gera divergência | Médio | Extrair para `@theme`/`@layer components` compartilhado na fatia 1 antes de migrar telas de dados |
| **Ambient Glow (orbs animados) custo de render/mobile** | Médio | CSS puro (não canvas), `will-change` contido, `prefers-reduced-motion` off, pausar fora da viewport |
| **Estado quebra render** (`Array.isArray`, admin bug) | Alto | Guard obrigatório + 3 estados de query + error boundary (§8.3) |
| **Promessa "não armazena" vs histórico stateful** | Alto | Bloquear fatia 3 até decisão §10.3; front não assume paginação de histórico antes disso |
| **Colisão de nomes de mentor** (Takeshi/Mika/Sora — `discovery.md:193`) | Médio | Roteamento/chat por ID estável, nunca por nome |
| **Streaming SSE atrás de proxy/Vercel** (timeouts, buffering) | Médio | Route Handler `runtime='edge'` ou streaming node com headers anti-buffer; testar com Evolution/Letta reais |
| **Fonts de terceiro vs CSP estrita** (Inter/Zen Dots via Google) | Baixo | Self-host as 3 fontes (Satoshi já é) |
| **Divergência estética na migração** | Médio | Navegação 1:1 vs protótipo, pré-flight de design, gate de fidelidade |
| **Multi-tenant vazando cross-user** | Crítico | tenant/user só da sessão; middleware; nenhuma rota com `userId` público (§8.2) |

---

## 10. Esforço estimado por bloco (front only)

Estimativas em dias-engenheiro, **só front** (backend/Hermes em SPECs próprias). Ordem de grandeza para planejamento, não compromisso.

| Bloco | Escopo | Esforço |
|---|---|---|
| **F0 · Foundation** | Setup Next.js 16 + Tailwind v4 + shadcn + tokens de `shared.css` + self-host fonts + `AppShell` + `AreaPage` template + CSP/middleware/BFF scaffolding + gate de CI anti-secret | 5–7 d |
| **F1 · Auth + Onboarding** | 4 telas auth + `OnboardingFlow` (Yumi, steps `onboarding.html:270-303`) + `review` gate + sessão httpOnly + Server Actions | 6–8 d |
| **F2 · Núcleo diário** | dashboard (Ambient Glow real), goals, habits, approvals, activity, chat + React Query + estados de erro + `MentorChat` SSE | 8–10 d |
| **F3 · 8 áreas** | `AreaPage` × 8 config (mentor/accent/gráficos/disclaimer) | 4–5 d |
| **F4 · SenseiIA + Conexões + Config** | sensei-* (6), brain, psychology, frameworks, spirit, evolution, insights, connect, wearables, mentor/specialist-config, profile, settings, automations | 12–16 d |
| **Transversal** | Acessibilidade AA + i18n scaffolding + Storybook dos compartilhados + QA navegação | ao longo, ~20% |

**Caminho crítico de MVP front** (F0+F1+F2) ≈ **19–25 dias-eng**, entregando "coach de vida no WhatsApp com dashboard real" (Discovery §9.1 Fatia 1).

**Bloqueadores externos ao front:** contratos de `/api/*` (backend), decisão "não armazena" (§7.3), decisão de repo/host (`discovery.md:378`), tiers de plano (`discovery.md:380`). O front pode começar F0 (foundation, sem dados) em paralelo à SPEC de backend.

---

## 11. Critérios de aceite (mensuráveis)

- [ ] Build de produção sem nenhum secret/endpoint interno no `.next/static/**` (gate de CI verde).
- [ ] Toda tela migrada navegada 1:1 vs protótipo (fidelidade visual aprovada).
- [ ] Toda lista usa `Array.isArray` guard; nenhum crash com resposta inesperada de `/api/*`.
- [ ] Todo `useQuery` tem loading/error/empty; erro do backend nunca vaza detalhado.
- [ ] Sessão só em cookie httpOnly `__Host-`; zero token em localStorage/sessionStorage.
- [ ] `tenant_id`/`user_id` só da sessão; nenhuma rota com `userId` público; `[area]` validada por allowlist.
- [ ] Chat via SSE `/api/chat` sem key no client; input sanitizado; `dangerouslySetInnerHTML` ausente.
- [ ] CSP configurada em `next.config.js` (frame-ancestors none); fonts self-host.
- [ ] Acessibilidade AA: semântica, foco visível, teclado, `prefers-reduced-motion`, touch ≥44px.
- [ ] pt-BR com scaffolding i18n as-needed.

---

## Apêndice · Fontes lidas (anti-alucinação)
- **Lidas:** `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md` (íntegra), `pf/pf-chat-widget.js` (íntegra, L1-165), `shared.css` (tokens/componentes L1-80+), `pf/onboarding.html` (estilos L1-60 + script L250-320), `pf/dashboard.html` (head + Ambient Glow L27-65 + grep nav), `shared-nav.js` (grupos de nav L54-93), `pf/area-saude.html` (estrutura body/header).
- **Confirmadas por listagem:** `pf/` 39 telas + `pf/auth/` 4 telas; `fonts/Satoshi-*.woff2`; `assets/{brand,character,characters}`.
- **Conflitos herdados do Discovery (não resolvidos aqui):** planos RONIN grátis vs R$97 (`discovery.md:35-38`); "não armazena" vs stateful (`discovery.md:206,381`); colisão de nomes de mentor (`discovery.md:193`); ordem PF×PJ e repo/host (`discovery.md:377-378`).
