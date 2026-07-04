# SPEC · Infra & DevOps · KTANA PF "Seu time de vida" — v1

- **Data:** 2026-07-04
- **Fase:** FASE 1 · SPEC (seção Infra/DevOps) do GSD — **documento, NÃO provisiona nada**
- **Autor:** DevOps sênior (sessão SPEC)
- **Discovery-pai:** `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md`
- **Escopo desta SPEC:** topologia de deploy, repo/CI, secrets, observabilidade/backup, segurança de infra, escala. NÃO cobre modelo de dados aplicacional (§4 do Discovery), regras de negócio, nem UX.
- **Regras aplicadas:** `~/.claude/rules/key-rotation-sync-consumers.md` (rotação sincronizada — incidente 2026-06-30 e reincidência hoje), `~/.claude/rules/security-dev-best-practices.md` (zero secret no front, headers, LGPD), `~/.claude/rules/zero-arquivo-local-tudo-no-git.md`.
- **Anti-alucinação:** infra existente citada de fonte (`arquivo:linha` do Discovery / CLAUDE.md). Onde a decisão está aberta, é marcada como **[DECISÃO ABERTA]** e não inventada.

---

## 0. Premissas herdadas do Discovery (não reabrir aqui)

| Premissa | Fonte |
|---|---|
| Front KTANA hospedado na **Vercel** (padrão KTANA/EI) | Discovery `L314` ("Frontend: Next.js… Zero secret no front (BFF)"), `L337` |
| Motor Hermes + **Letta self-hosted na VPS `217.196.63.151`** | Discovery `L308-311`, `L316`, `L337` |
| **Evolution API (WhatsApp)** já roda na VPS 217; instância `ktana` hoje | Discovery `L220`, `L308-311`, `L317`, `L337` |
| Cérebro **`memory.ktana.ai`** (VPS 960192) = memória longo prazo | Discovery `L7`, `L316`, `L337`; `CLAUDE.md` (Infraestrutura) |
| GitHub org **`ktanadev`** (NUNCA misturar com `CSBFINTECHS`) | Discovery `L6`; `CLAUDE.md` |
| **Multi-tenant SaaS** (auth/signup, planos/quotas, perfil por usuário) | Discovery `L321`, `L378-379` |
| **Schema separado por tenant** (não RLS shared) — decisão KTANA Assistant 26/04 | Discovery `L302`, `L323` |
| **Dado sensível de saúde** (art. 11 LGPD): wearable, laudos OCR, sentimento de mensagens, áudio ambiente | Discovery `L389-390`, `L195-204` |
| **Residência de dado no Brasil / SP** ("criptografados e armazenados no Brasil") | Discovery `L30` |
| Repo novo recomendado **`ktana-pf`** (produto standalone) | Discovery `L329-336` |

**[DECISÃO ABERTA que impacta infra — herdada §10 do Discovery]:**
- #5 promessa "não armazena dados / consulta em tempo real" (`connect.html:L493`) vs estado stateful (metas/hábitos/correlações) → **esta SPEC assume produto STATEFUL** com minimização; a promessa de marketing precisa ser reconciliada pelo jurídico (Discovery `L381`, `L392`).
- #7 WhatsApp multi-tenant: 1 instância Evolution/usuário (Baileys/QR) **vs** Meta Business API oficial compartilhada (Discovery `L317`, `L383`) → §6 abaixo especifica ambas com faseamento.

---

## 1. Topologia de deploy

### 1.1 Diagrama alvo (produto standalone)

```
                          Internet (usuários PF + WhatsApp)
                                     │
                    ┌────────────────┴───────────────────┐
                    │                                     │
         ┌──────────▼───────────┐              ┌──────────▼───────────┐
         │  FRONTEND (Vercel)   │              │  Meta / Evolution     │
         │  ktana-pf web app    │              │  (canal WhatsApp)     │
         │  Next.js · SSR/BFF   │              │  inbound webhooks     │
         │  ZERO secret client  │              └──────────┬───────────┘
         └──────────┬───────────┘                         │
                    │ HTTPS (cookies httpOnly)             │ HTTPS + token anti-spoof
                    │  chamadas server→server              │
         ┌──────────▼─────────────────────────────────────▼───────────┐
         │            BACKEND / API (VPS 217.196.63.151)               │
         │   NestJS (ou Next API isolado) · reverse proxy TLS (Caddy/  │
         │   nginx) · auth · BFF · REST · scheduler (jobs proativos)   │
         └───┬────────────┬──────────────┬───────────────┬────────────┘
             │            │              │               │
   ┌─────────▼──┐  ┌──────▼──────┐ ┌─────▼───────┐ ┌─────▼──────────────┐
   │ PostgreSQL │  │   Redis     │ │ MOTOR HERMES│ │ INGESTÃO / SENSEI  │
   │ schema/    │  │ filas       │ │ Letta       │ │ (Fatias 3-4)       │
   │ tenant     │  │ (BullMQ)+   │ │ (VPS 217)   │ │ workers → Signal   │
   │ (VPS 217   │  │ cache +     │ │ SOUL-base + │ │ correlação (batch) │
   │  privado)  │  │ rate-limit  │ │ SOUL-área   │ │                    │
   └──────┬─────┘  └─────────────┘ └──────┬──────┘ └────────────────────┘
          │  backup cifrado                │ recall/remember (HTTPS)
          ▼                                ▼
   ┌──────────────┐                ┌──────────────────────┐
   │ Backup off-  │                │ Cérebro memory.ktana │
   │ site (Brasil)│                │ .ai (VPS 960192)     │
   └──────────────┘                └──────────────────────┘
```

### 1.2 Decisões de topologia por componente

| Componente | Decisão MVP | Racional | Fonte/Regra |
|---|---|---|---|
| **Front** | Vercel (projeto `ktana-pf`) | Padrão KTANA/EI; SSR + BFF garante zero secret no client | Discovery `L314`; `security-dev-best-practices.md` R1 |
| **Backend/BFF** | **VPS 217** (mesma do Hermes/Letta/Evolution), NÃO Vercel Functions | (a) precisa de **jobs agendados/proativos** (scheduler) que Vercel serverless não sustenta bem; (b) co-localizar com Letta+Evolution reduz latência e evita expor DB pela internet; (c) processo long-running p/ webhooks WhatsApp | Discovery `L269-278` (scheduler), `L308-317` |
| **Postgres** | Self-hosted **VPS 217**, bind `127.0.0.1` (nunca porta pública) | Residência BR; dado sensível saúde não deve trafegar p/ SaaS gerenciado fora do Brasil sem DPA; DB **NUNCA exposto** (incidente de hoje) | Discovery `L30`, `L302`; §5 abaixo |
| **Redis** | Self-hosted VPS 217 (BullMQ p/ filas do scheduler + cache + rate-limit) | Filas proativas (check-in manhã/tarde, review semanal, ingestão) | Discovery `L302-303`, `L269-278` |
| **Motor Hermes** | **Letta na VPS 217** + cérebro `memory.ktana.ai` | Já é o stack do coach hoje; evoluir 1 SOUL → SOUL-base + SOUL-área | Discovery `L316`, `L246` |
| **WhatsApp** | Evolution API na VPS 217 (§6 faseamento instância/tenant vs Meta API) | Já existe instância `ktana` | Discovery `L220`, `L317`, `L383` |

> **Alternativa avaliada e rejeitada p/ MVP:** backend inteiro em Vercel Functions. Rejeitada porque o produto é **proativo por design** (scheduler cron por usuário/mentor, Discovery `L269-278`) e serverless efêmero não hospeda bem cron persistente + conexão viva com Evolution. Reavaliar em Fatia 5 se houver necessidade de autoscaling horizontal do BFF (§6).

---

## 2. Repo / CI

### 2.1 Estrutura `ktana-pf` (repo novo, org `ktanadev`)

**[DECISÃO ABERTA]:** monorepo vs multi-repo. **Recomendação:** **monorepo** (Turborepo) — front + backend + workers compartilham tipos do modelo de dados (§4 Discovery) e contratos de API.

```
ktana-pf/                         (github.com/ktanadev/ktana-pf — PRIVADO)
├── apps/
│   ├── web/                      Next.js (Vercel) — 40 telas do protótipo migradas
│   ├── api/                      NestJS BFF + REST + auth (VPS 217)
│   └── workers/                  scheduler + ingestão + correlação (VPS 217)
├── packages/
│   ├── db/                       Prisma schema + migrations (schema-por-tenant)
│   ├── shared-types/             entidades §4 Discovery (contratos front↔back)
│   └── hermes/                   SOUL-base + templates SOUL-área + orquestração
├── infra/
│   ├── compose/                  docker-compose (api, workers, postgres, redis, evolution, letta)
│   ├── caddy/ | nginx/           reverse proxy TLS
│   └── backup/                   scripts pg_dump cifrado + retenção
├── docs/                         (specs, ADRs, runbooks)
├── .github/workflows/            CI/CD (§2.2)
├── .env.example                  template SEM valores
└── README · CONTRIBUTING · CHANGELOG · .gitignore · .gitattributes
```

> `ktana-prototype/pf/` (40 telas) permanece **imutável** como design contract; **não** é base de produto (Discovery `L335`).

### 2.2 GitHub Actions (workflows)

| Workflow | Trigger | Steps | Gate |
|---|---|---|---|
| `ci.yml` | PR + push feature/* | install → lint (ESLint/Prettier) → typecheck (`tsc --noEmit`) → test (vitest) → build → **gitleaks scan** | tudo verde obrigatório p/ merge |
| `cd-preview.yml` | push em `feature/*`,`fix/*` | deploy Vercel preview (front) por branch | URL preview única/branch |
| `cd-staging.yml` | merge em `main` | deploy front Vercel staging + deploy backend/workers VPS 217 (staging schema) via SSH/compose | health `/healthz` 200 |
| `cd-prod.yml` | tag SemVer `vX.Y.Z` | deploy front prod + backend prod (VPS) + `prisma migrate deploy` | tag protegida; smoke test |
| `db-backup.yml` | cron 06h UTC (03h BRT) | pg_dump por tenant → AES-256 → offsite Brasil | último backup < 24h |

**Secret scanning:** `gitleaks` no `ci.yml` **bloqueia** merge se detectar `API_KEY=`, `PASSWORD=`, token, chave privada no diff — camada extra além do pre-commit hook (`security-dev-best-practices.md` R10; reforço pós-incidente de hoje).

### 2.3 Branch protection + ambientes

- **`main`** protegida: PR obrigatório + CI verde + 1+ reviewer (Julio) + linear history + block force-push (`orquestrador-governance.md` FASE 5.8).
- **Ambientes:** `dev` (local docker-compose) · `staging` (main → schema `staging`) · `prod` (tag → schema por tenant real). **Isolamento total de banco entre staging e prod** (dado sensível saúde nunca em staging com dados reais — usar seed sintético).
- **Deploy prod só por tag SemVer** (`vX.Y.Z`), tag protegida (admin only).

---

## 3. Secrets management

### 3.1 Onde cada segredo vive

| Segredo | Ambiente | Store | NUNCA |
|---|---|---|---|
| `MEMORY_API_KEY` (cérebro) | backend/workers | env server-side VPS 217 (`.env` root-only 0600) OU Vault | no front, no bundle, no git |
| `ANTHROPIC_API_KEY` (LLM mentores — Claude principal) | backend/workers | idem | idem — Discovery `L204` |
| `EVOLUTION_API_KEY` / token webhook | backend | idem | idem |
| `DATABASE_URL` (Postgres) | backend/workers | idem | idem |
| `REDIS_URL` | backend/workers | idem | idem |
| OAuth tokens de usuário (Apple Health, Oura, Google, Open Finance) | backend (cifrados **at rest** por tenant) | Postgres coluna cifrada (KMS/pgcrypto), chave em Vault | nunca no front |
| `NEXT_PUBLIC_*` | front | somente **URLs públicas** | nunca segredo (`security-dev-best-practices.md` R1) |

**MVP:** `.env` server-side (root-only, fora do git, `.env.example` versionado sem valores).
**Alvo (Fatia 2+):** **HashiCorp Vault self-hosted** na VPS 217 (ou Doppler) com leases + audit de acesso — recomendado dado o volume de OAuth tokens de saúde por tenant.

### 3.2 Procedimento de ROTAÇÃO sincronizada (obrigatório — 2 incidentes)

> Aplicar `~/.claude/rules/key-rotation-sync-consumers.md` **integralmente**. Incidente 2026-06-30 (401 no ktana.ai/admin, key do Memory API 92 dias dessincronizada, `.map` quebrou tela) + reincidência/vazamento hoje 2026-07-04.

Sequência OBRIGATÓRIA ao rotacionar QUALQUER credencial (Memory API, Evolution, Anthropic, DB, OAuth):

```
1. Atualizar fact `api_key_current` no cérebro (memory.ktana.ai)
2. LISTAR todos os consumidores (apps Vercel · VPS 217 services · .env de repos)
3. Atualizar env em CADA consumidor
4. REDEPLOY cada app (env Vercel só vale após novo deploy — NUNCA esquecer)
5. Validar curl HTTP 200 em cada consumidor
```

**Consumidores conhecidos a manter em inventário vivo** (`infra/backup/consumers.md` no repo):
- `ktana-pf/web` (Vercel) · `ktana-pf/api` + `workers` (VPS 217) · Evolution (VPS 217) · Letta (VPS 217) · cérebro `memory.ktana.ai:8000`.
- Referência ao inventário legado: `ktana-claude` (Vercel, envs `MEMORY_API_KEY`,`BRAIN`) — `key-rotation-sync-consumers.md:16-18`.

**Defesa no código (herdada da regra):** todo `.map()` sobre dado de API DEVE ser guardado `Array.isArray(x) ? x.map() : []` — um 401 nunca derruba a tela (white-screen) — `key-rotation-sync-consumers.md:20-21`.

**Política de rotação programada:** OAuth de saúde e chaves de LLM a cada 90 dias; rotação **imediata** em qualquer suspeita de vazamento (procedimento acima executado no mesmo dia — foi a falha de hoje).

### 3.3 Zero hardcode / zero no front (enforcement)

- Pre-commit `gitleaks` local + `gitleaks` no CI (§2.2).
- `AUTHORIZED_NUMBER` hardcoded do Hermes atual (`webhook/route.ts:L14` — Discovery `L220`) **DEVE ser removido** na migração multi-user; número do usuário resolvido por lookup de tenant, nunca hardcoded.

---

## 4. Observabilidade + backup

### 4.1 Logs (SEM PII / SEM dado de saúde)

| Camada | Ferramenta | Retenção | Regra de PII |
|---|---|---|---|
| App logs (api/workers) | stdout → agregador (Better Stack ou Loki self-hosted VPS) | 90 dias | **Nunca** logar conteúdo de mensagem WhatsApp, laudo, métrica de saúde, sentimento. Logar `tenant_id`, `event`, `latency`, `status` — IP mascarado, UA como hash (`security-dev-best-practices.md` R7) |
| Erros | Sentry | 90 dias | scrubbing de PII ativo (deny-list de campos: cpf, health, message, laudo) |
| Audit trail (eventos sensíveis: login, consent, conexão de fonte de saúde, export de dado) | tabela append-only + hash chain SHA-256 | 5 anos (dado sensível) | `security-dev-best-practices.md` R7 |

### 4.2 Métricas + alertas

- **Métricas:** latência API, taxa de erro, profundidade de fila BullMQ (backlog de check-ins proativos), custo LLM/dia por tenant, taxa de entrega WhatsApp, uptime Evolution/Letta.
- **Uptime:** Better Stack pingando `/healthz` (api), `/healthz` (workers), Evolution e Letta a cada 1 min.
- **Health check obrigatório:** `/healthz` em api + workers retornando 200 (DB reachable, Redis reachable, cérebro reachable).
- **Alertas críticos → Julio (WhatsApp/email):** DB down, fila > N backlog, custo LLM > teto diário, 401 do cérebro (early-warning do incidente de rotação), Evolution desconectado.

### 4.3 Backup + DR do dado sensível

- **pg_dump por tenant**, diário 03h BRT, **AES-256**, upload **offsite dentro do Brasil** (residência de dado — Discovery `L30`). NÃO usar bucket US sem DPA.
- Retenção: 30 dias incremental + 12 meses mensal.
- **Teste de restauração** trimestral obrigatório (backup sem restore testado = inválido).
- **DR:** RTO 4h / RPO 24h. Runbook em `infra/backup/runbook-dr.md`. Failover documentado E **testado** trimestralmente (não só documentado).
- **Cérebro** (`memory.ktana.ai`, VPS 960192) tem backup próprio — dependência externa; documentar como parte do DR do PF.

---

## 5. Segurança de infra

| Controle | Requisito | Fonte/Regra |
|---|---|---|
| **TLS** | HTTPS obrigatório front↔back↔webhooks; HSTS `max-age=63072000; includeSubDomains; preload`; TLS terminado no reverse proxy (Caddy auto-cert / Let's Encrypt) | `security-dev-best-practices.md` R3 |
| **Headers** | CSP, X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy, Permissions-Policy — no front (Vercel) e no BFF | `security-dev-best-practices.md` R3 |
| **Postgres NUNCA exposto** | bind `127.0.0.1` na VPS 217; acesso só via SSH tunnel/rede interna; **firewall (ufw) bloqueia 5432 público** | **Incidente de hoje**; `CSB devops anti-pattern "Postgres exposto na internet"` |
| **Firewall** | ufw default-deny inbound; abrir só 443 (proxy), 22 (SSH restrito por key + fail2ban). Evolution/Letta/Redis/Postgres NÃO expostos | — |
| **Isolamento tenant** | schema separado por tenant (Discovery `L302`,`L323`); `tenant_id` sempre da sessão server-side, nunca do payload/URL | `security-dev-best-practices.md` R8 |
| **Cookies** | `HttpOnly; Secure; SameSite=Lax; __Host-` | `security-dev-best-practices.md` R9 |
| **Webhook WhatsApp** | token anti-spoof + validação de origem Evolution/Meta | Discovery `L261` |
| **LGPD dado sensível (art. 11)** | consentimento granular por fonte (aba Privacidade existe); base legal declarada; minimização; áudio ambiente/laudos = opt-in explícito; residência BR; canal DPO; cifra at-rest de OAuth/saúde por tenant | Discovery `L389-390`, `L30`; `security-dev-best-practices.md` R6 |
| **Cifra at-rest** | dados de saúde, laudos OCR, tokens OAuth cifrados no Postgres (pgcrypto/KMS) por tenant | Discovery `L30` |

---

## 6. Escala: N usuários × 32 agentes

### 6.1 O problema de escala (do Discovery)

O produto é **proativo**: por usuário há até **32 agentes** (1 Yumi + 8 mentores + 24 especialistas — Discovery `L14`, `L175-178`), com cadência de check-in manhã/tarde + review semanal + eventos de ingestão (Discovery `L269-278`). Custo e carga crescem em **N usuários × mentores × check-ins/dia**.

### 6.2 Controles de custo LLM (crítico)

| Controle | Mecanismo | Fonte |
|---|---|---|
| **Model routing** | `claude-haiku` p/ check-in curto e classificação; `opus` só p/ review semanal / raciocínio profundo | Discovery `L393`; Hermes hoje usa `claude-haiku-4-5` (`L222`) |
| **Batch de cadência** | agrupar check-ins de um usuário num único briefing (Yumi consolida) em vez de 32 chamadas isoladas | Discovery `L116`, `L393` |
| **"Não perturbe"** | scheduler respeita janela 22h-07h (settings) → sem chamadas noturnas | Discovery `L271` |
| **Teto de custo/tenant** | quota por plano (RONIN 100 ações/mês … — Discovery `L35`); rate-limit hard por tenant; alerta ao estourar | Discovery `L35`, `L172` |
| **Cache de contexto** | Redis cacheia perfil psicológico/estado do usuário p/ evitar recall repetido do cérebro | §1.2 |

### 6.3 Autoscaling + rate-limit

- **Workers (scheduler/ingestão):** BullMQ com concorrência ajustável; escalar horizontalmente adicionando worker processes na VPS 217 (ou VPS adicional em Fatia 5). Cadência distribuída no tempo (não disparar 07:30 de todos os tenants no mesmo segundo — jitter/janela).
- **Rate-limit:** por tenant (quota de ações do plano) e por IP no BFF (anti-abuso). `security-dev-best-practices.md` R4.
- **WhatsApp multi-tenant [DECISÃO ABERTA #7]:**
  - **Opção A — 1 instância Evolution/usuário (Baileys/QR):** simples no MVP, mas **não escala** (cada instância = 1 processo + risco de ban WhatsApp). Aceitável só p/ MVP com poucos usuários.
  - **Opção B — Meta Business API oficial compartilhada:** escala real, template messages, mas custo por conversa + aprovação Meta. **Recomendado p/ produção**.
  - Faseamento: MVP = Opção A (baixo N); Fatia 5 (monetização/escala) = migrar p/ Opção B. Discovery `L317`, `L383`.

### 6.4 Faseamento da infra por Fatia de build (Discovery §9.1)

| Fatia | Infra necessária (incremental) |
|---|---|
| **MVP (Fatia 1)** — coach WhatsApp funcional | Vercel front · VPS 217: api+workers+Postgres(schema/tenant)+Redis+Letta+Evolution(Opção A) · scheduler proativo · `.env` server-side · backup diário · health checks · CI/CD básico |
| **Fatia 2** — Roda da Vida 8 áreas | + Vault (OAuth volume) · SOUL-área por mentor · mais workers |
| **Fatia 3** — sensorial (wearables/fontes) | + conectores OAuth (Apple Health/Oura/Google/Open Finance) · cifra at-rest reforçada · ingestão → Signal |
| **Fatia 4** — SenseiIA | + workers de correlação batch/stream · possível VPS/GPU dedicada p/ carga analítica |
| **Fatia 5** — monetização/escala | + billing · Meta Business API (Opção B) · autoscaling horizontal (VPS adicional ou migrar BFF stateless p/ plataforma gerenciada) · ElevenLabs (voz) |

### 6.5 Riscos de infra + mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| **Custo LLM explode** (N × 32 agentes × check-ins) | Alto | Model routing + batch + quotas + teto/tenant (§6.2) |
| **Postgres exposto** (incidente de hoje classe) | Crítico | bind 127.0.0.1 + ufw + fail2ban (§5) |
| **Secret vazado / rotação dessincronizada** (2 incidentes) | Alto | Procedimento §3.2 + gitleaks CI + defesa `.map` |
| **VPS 217 single point of failure** (api+DB+Letta+Evolution juntos) | Alto | Backup diário + DR runbook + considerar separar DB em VPS própria em Fatia 4-5 |
| **Ban do WhatsApp** (Opção A Baileys em escala) | Alto | Migrar p/ Meta Business API (Opção B) antes de escalar (§6.3) |
| **Dado sensível fora do Brasil** (backup/SaaS gerenciado) | Alto (LGPD) | Residência BR obrigatória em backup e DB (§4.3, §5) |

---

## 7. Critérios de aceite (mensuráveis) desta seção da SPEC

- [ ] Topologia aprovada com DB em VPS 217 bind privado (não Vercel/gerenciado externo).
- [ ] `ktana-pf` criado na org `ktanadev`, privado, com CI (lint+typecheck+test+build+gitleaks) verde em PR.
- [ ] Deploy preview por branch funcionando; prod só por tag SemVer.
- [ ] `/healthz` 200 em api + workers; Better Stack 1 min.
- [ ] Procedimento de rotação (§3.2) documentado em `infra/backup/consumers.md` + inventário vivo de consumidores.
- [ ] Backup diário cifrado offsite-BR + 1 restore testado.
- [ ] Postgres não responde em porta pública (curl externo → recusado); ufw ativo.
- [ ] Headers CSP+HSTS presentes (front e BFF).
- [ ] Zero secret no bundle front (grep `NEXT_PUBLIC_` só URLs); gitleaks limpo.
- [ ] DR runbook datado; RTO 4h / RPO 24h definidos.

---

## 8. Decisões abertas que esta SPEC ESCALA para o Julio

1. **Monorepo `ktana-pf` (Turborepo)** vs multi-repo — recomendado monorepo.
2. **Backend na VPS 217** vs plataforma gerenciada — recomendado VPS 217 no MVP (scheduler proativo).
3. **Vault self-hosted** a partir de Fatia 2 — aprovar stack (Vault vs Doppler).
4. **WhatsApp:** MVP Opção A (Evolution/QR) → produção Opção B (Meta Business API) — confirmar faseamento (Discovery #7).
5. **Reconciliar promessa "não armazena dados"** (Discovery #5) — impacta arquitetura de estado e LGPD; requer jurídico ANTES de build.
6. Separar Postgres em VPS dedicada (Fatia 4-5) — quando N justificar.

---

*Referências cruzadas: Discovery `2026-07-04-ktana-pf-hermes-discovery-v1.md` (§5 integração Hermes, §7 arquitetura, §10 decisões). SPECs irmãs em `docs/pf-spec-arquitetura` e `docs/pf-spec-seguranca` (branches paralelas — consolidar na FASE 4 PLAN).*
