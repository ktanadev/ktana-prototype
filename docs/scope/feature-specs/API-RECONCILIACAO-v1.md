# RECONCILIAÇÃO DE CONTRATO DE API front↔back · KTANA PF MVP Fatia 1 · v1

> **Fase GSD:** gate FASE 1.5 → FASE 5 (contrato único antes do código de app).
> **Data:** 2026-07-05 · **Branch:** `docs/pf-spec-ensemble` · **Autor:** Engenheiro Backend Sênior.
> **Entregável:** `API-CONTRACT-openapi-v1.yaml` (OpenAPI 3.1, dev-ready). Este doc é o resumo executivo + rastreabilidade das decisões.
> **Fontes reconciliadas:** `FS-BACKEND-v1.md`, `FS-FRONTEND-v1.md §1.6`, `REVISAO-CTO-FEATURESPECS-v1.md` (8 P0), `REGRAS-DE-NEGOCIO-v1.md` (RN-001..095), `FS-SECURITY-v1.md`.
> **Validação técnica:** YAML parseia (openapi 3.1.0); **45 operações · 38 paths · 59 schemas**; **76 `$ref` únicos, zero quebrado**.

---

## 1. O QUE MUDOU — de 2 mapas divergentes para 1 contrato

O CTO diagnosticou que FS-FRONTEND (§1.6) e FS-BACKEND foram escritos em paralelo **sem passo de reconciliação**: o front consome ~9 endpoints e vários shapes que o back nunca prometeu → 404/alucinação em runtime. Este contrato é o **superset reconciliado**: tudo que o front chama existe, com shape completo.

- **Do FS-BACKEND (mantidos):** ~31 operações (auth, me, consents, onboarding message/activate, areas, goals, habits, checkins, dashboard, usage, chat, webhook, whatsapp status/connect, sources connect/callback, healthz).
- **Adicionados (o que faltava — 12 operações):** `auth/forgot`, `auth/reset`, `auth/verify/resend`, `auth/logout`, `onboarding/state`, `onboarding/summary`, `onboarding/consent` (alias), `connectors` (GET), `connectors/:key/connect`, `approvals/:id`, `chat/history`, `activity`, e **`habits/history`** (fonte de StreakCalendar/WeeklyBars).
- **Total no OpenAPI:** **45 operações** cobrindo os 5 grupos de rota do front (auth · onboarding · app · chat · connect).

---

## 2. OS 8 P0 DO CTO — como cada um foi resolvido

| P0 | Problema | Resolução no contrato |
|---|---|---|
| **F-01** | `forgot`/`verify/resend` no front, sem back nem card | Adicionados `POST /api/auth/forgot` (sempre 200, anti-enumeração, TTL link 15min), `POST /api/auth/reset` (token single-use), `POST /api/auth/verify/resend` (cooldown 60s, lockout 24h/5). RN-085. **Corte vs incluir = decisão de PO (F-27)** — contrato assume INCLUIR (protótipo `forgot.html` existe). |
| **F-02** | `onboarding/state` + `onboarding/summary` inexistentes | Adicionados. `state` rehidrata o step atual (reload não perde progresso, WCAG 2.2.1). `summary` é a fonte da tela review: **plano real** (RN-013), áreas+mentores+especialistas, `pendingConsents[]` para o gate. Resolve também **F-26** (tier real na review). |
| **F-04** | Front usa `/api/connectors` agregado; back só tem `whatsapp/*` e `sources/*` | Criado `GET /api/connectors` (agrega WhatsApp+Oura+Calendar num shape, sem IDs internos — RN-080) + `POST /api/connectors/:key/connect` roteando por `kind` (whatsapp→pairing; oura/calendar→OAuth authUrl). `whatsapp/status` e `sources/:provider/connect` **permanecem** como handlers internos; `/api/connectors` é a fachada que o front consome. Uma verdade só. |
| **F-05** | Front trata recomendação como núcleo; back diz "Fatia 2" | **[DECISÃO: opção (b) do CTO]** — `Recommendation` **mínima NO MVP** (status PENDING/ACCEPTED/IGNORED, RN-047) + `POST /api/approvals/:id` (ACCEPT/IGNORE) + exposição via `dashboard.recommendations[]`. Racional: schema já tem `RecStatus`; cortar deixaria a seção vazia. Sequenciamento E8.T5=**P1** (pode entrar por último; front degrada com `[]`). **Requer confirmação do PO (Mariana)** — ver §4. |
| **F-06** | Shape do `/api/dashboard` não bate | Estendido: além de `{stats, goalsToday, habitsToday, feed}`, agora inclui `areas[]` (grid com `status{tone,label}` §3.8) e `recommendations[]` (§2.9). Arrays **nunca null** (RN-037). Resolve também **F-25** (cravado `/api/dashboard`, removido "ou /api/day"). |
| **F-07** | `chat/history` inexistente | Adicionado `GET /api/chat/history?agentKey=&cursor=&limit=` (lê `Message` por `AgentSession`, RLS, paginado — nunca localStorage, RN-081). Resolve também **F-22** (produto é stateful; DA §7.3 = RESOLVIDA "stateful, pagina"). |
| **F-10** | GET de areas/goals/habits sem shape (joins) | Especificados os **GET enriquecidos**: `AreaView` (mentor+accent+status), `GoalView` (lifeArea{key,name,accent} + mentor + até 3 `habitsLead[]` + `mentorStatusLine`), `HabitView` (source{label,confirmedBy} + `todayStatus` + `timeBlock` + streak). O front não precisa mais alucinar JSON. |
| **F-11** | StreakCalendar/WeeklyBars sem fonte de dado | Adicionado `GET /api/habits/history?from=&to=&habitId=` → `HabitHistory` com `byDay[]` (grid done/partial/today, §2.13) + `byWeekday[]` (Seg-Dom %, §2.14) + `streak`/`maxStreak`. Sem isso o grid seria dado falso (viola RN-037). |

**Os 8 P0 estão fechados no OpenAPI.** Nenhum era bloqueador técnico — todos eram contrato/completude, como o CTO previu.

---

## 3. P1 ENDEREÇADOS NESTE CONTRATO (além dos P0)

- **F-09** `auth/logout` — adicionado (invalida sessão, audit `auth.logout` exigido por E1.6).
- **F-15** consent `legalBasis` — tornado **opcional** no `ConsentCreateRequest`; derivado server-side por scope (HEALTH_*/WHATSAPP → CONSENTIMENTO; TERMS_BASIC/CALENDAR_GOOGLE → EXECUCAO_CONTRATO).
- **F-17** consent-gate + guardrail no chat — o contrato de `POST /api/chat/:agentKey` declara: `assertConsent` quando o turno revela saúde (→451) e guardrail clínico server-side (RN-061) antes do SSE.
- **F-18** step-up no export — `GET /api/me/export` agora exige `X-Step-Up-Token` + entrega **link expirável assíncrono** (não inline), espelhando o delete. Rate-limit + audit `data.export`.
- **F-19** HMAC webhook — ver §4 (decisão do gateway de assinatura).
- **F-20** header/IP configurável — nome de header cravado (`X-Signature-256`); IP allowlist marcada como env-configurável, não literal.
- **F-21** estados 451/422/429 — `RateLimited` inclui `Retry-After`; `ConsentRequired` (451) e `Unprocessable` (422/QUOTA_EXCEEDED) documentados para o front mapear consent-prompt / CTA-upgrade / cooldown (não `ErrorState` genérico).
- **F-23** contrato SSE — schema `SseFrame` com `event: stage|token|done|error`, sequência típica, heartbeat 15s, timeout 120s, reconexão por `Last-Event-ID`.
- **F-24** paginação — envelope padrão `{ data:[], nextCursor }` + `?cursor=&limit=` (parâmetros reutilizáveis `CursorQuery`/`LimitQuery`), aplicado a `activity` e `chat/history`.

---

## 4. DECISÕES TOMADAS (marcadas `[DECISÃO]` no YAML)

### 4.1 Recommendation no MVP (F-05) — **[DECISÃO: incluir mínimo]**
Optei pela **opção (b)** do CTO: entidade `Recommendation` mínima + `/api/approvals/:id` + `dashboard.recommendations[]`. Justificativa: (1) o schema já modela `RecStatus`; (2) front trata como núcleo em 3 telas; (3) cortar deixaria seção vazia sem ganho. Custo baixo (1 tabela status + 1 endpoint). **Sequenciamento E8.T5 = P1** — pode ser o último a entrar; o front degrada com `recommendations: []` (empty state). **⚠ Pendente: PO (Mariana) ratificar manter no MVP** ou rebaixar para "oculto até Fatia 2" (nesse caso o back retorna sempre `[]` e o endpoint `/api/approvals` fica 404-desativado). O contrato suporta ambos sem quebrar o front.

### 4.2 HMAC do webhook WhatsApp (F-19 / SEC-P0-8) — **[DECISÃO: gateway de assinatura próprio]**
**Confirmação:** a Evolution API / Baileys **NÃO assina o payload nativamente com HMAC** (histórico confirmado na revisão do CTO; `FS-SECURITY §8.1` assume assinatura mas não há emissor nativo). Como SEC-P0-8/RN-078 exigem HMAC + anti-replay + IP allowlist, a decisão é:

> **Inbound passa por um gateway de assinatura próprio** — um thin proxy no mesmo VPS da Evolution (`217.196.63.151`) que: recebe o payload cru da Evolution → calcula `HMAC-SHA256(corpo, WHATSAPP_WEBHOOK_SECRET)` com secret no Vault → injeta `X-Signature-256` + `X-Webhook-Timestamp` + `X-Webhook-Nonce` → repassa ao BFF. O **IP allowlist passa a apontar para o gateway** (env-configurável, resolve F-20; não IP literal na spec de código).

Isso torna SEC-P0-8 **implementável como escrito** sem mudar o motor. **⚠ Bloqueia E6.T1** até o gateway existir — alinhar com **devops** (owner do proxy) e cravar no `FS-SECURITY §8` que a fonte da assinatura é o gateway, não a Evolution. Alternativa equivalente (se o gateway não for viável): mTLS + IP allowlist + secret compartilhado em header — igualmente aceitável, decisão de devops.

### 4.3 Path de consent no onboarding (F-03) — **[DECISÃO: alias fino]**
`POST /api/onboarding/consent` existe para bater com o §1.6 do front, mas **delega** a `POST /api/consents` com `scope=TERMS_BASIC` (mesma tabela `Consent`). Zero duplicação de lógica; o front pode usar qualquer um dos dois. Corrige a divergência de path sem criar segunda verdade.

### 4.4 Nome do recurso do dia (F-25) — cravado `/api/dashboard` (removido "ou /api/day").

---

## 5. CORREÇÕES DE SCHEMA PRISMA (P1 do CTO — para o engenheiro aplicar em E1)

> Estas correções são de **schema**, não de contrato de API — ficam aqui como diretriz dev-ready para E1.T5/T6. O OpenAPI reflete os shapes resultantes.

### 5.1 FK `Goal.mentorId` (F-12 · RN-028 zero meta órfã)
`Goal.mentorId` hoje é `String` sem `@relation`. **Corrigir:**
```prisma
model Goal {
  // ...
  mentorId String
  mentor   Mentor @relation(fields: [mentorId], references: [id], onDelete: Restrict)
  // idem revisar Habit.goalId → Goal, Checkin.habitId → Habit, Checkin.goalId → Goal,
  // Mentor.userId → User, Specialist.mentorId (já tem relation).
}
model Mentor { /* ... */ goals Goal[] }
```
`onDelete: Restrict` em `Goal→Mentor` (não cascatear silenciosamente). Cascade explícito só onde o hard delete (RN-054) exigir.

### 5.2 Unique parcial do `Checkin` com `habitId` null (F-13 · RN-031 idempotência)
O `@@unique([habitId, dayKey, kind])` atual **não garante idempotência** quando `habitId` é null (Postgres trata NULLs como distintos → check-in MORNING/EVENING de meta duplica). **Corrigir com dois índices únicos parciais via migration raw:**
```sql
-- check-in atrelado a hábito
CREATE UNIQUE INDEX checkin_habit_uniq
  ON checkin (habit_id, day_key, kind) WHERE habit_id IS NOT NULL;
-- check-in de meta (sem hábito): idempotente por (user, dia, tipo)
CREATE UNIQUE INDEX checkin_user_uniq
  ON checkin (user_id, day_key, kind) WHERE habit_id IS NULL;
```
Cobrir o edge `habitId=null` no BDD de E4.3.

### 5.3 CHECK de `Goal.progress` (F-14 · RN-029)
Prisma não gera CHECK nativo. Migration raw obrigatória em E1.T5/E4.T2:
```sql
ALTER TABLE goal ADD CONSTRAINT progress_range CHECK (progress BETWEEN 0 AND 100);
```

### 5.4 RLS nas **14** tabelas (F-16 · RN-073) — enumerar, não amostra
A migration E1.2 mostra só `goal`. **Aplicar RLS default-deny + FORCE em TODAS as 14** tabelas com `tenant_id`:
`user, life_area, mentor, specialist, goal, habit, checkin, agent_session, message, consent, source, signal, health_record, activity_log`.
`audit_log` tem policy própria (INSERT+SELECT do tenant; UPDATE/DELETE negados — append-only). **Teste automatizado obrigatório** que falha se existir tabela com coluna `tenant_id` **sem** policy RLS (consulta `pg_policies` vs `information_schema.columns`). Corrigir o texto "15 tabelas" → **14** de pessoa + `audit_log`.

---

## 6. CONVENÇÕES TRANSVERSAIS CRAVADAS (para não reabrir)

- **Erro:** envelope único `{ error: { code, message, traceId } }`; `code` no enum de 9; `message` genérica (nunca stack/SQL/secret — RN-080).
- **Auth:** cookie `__Host-session`; `tenant_id`/`user_id` sempre da sessão (RN-072); mutações exigem `X-CSRF-Token` (RN-081).
- **Paginação:** `{ data, nextCursor }` + `?cursor=&limit=` (default 20, máx 100).
- **SSE:** `text/event-stream`, frames `stage|token|done|error`.
- **Webhook:** exceção — HMAC (não sessão), sempre 200, idempotência por `providerMsgId`.
- **BOLA:** cross-tenant → 404 (não vaza existência).
- **Status semânticos:** 451 CONSENT_REQUIRED · 422 QUOTA_EXCEEDED/VALIDATION · 429 RATE_LIMITED (com `Retry-After`).

---

## 7. PENDÊNCIAS QUE NÃO SÃO DE ENGENHARIA (escalar)

| # | Item | Dono | Bloqueia |
|---|---|---|---|
| 1 | Ratificar `Recommendation` no MVP (§4.1) ou rebaixar p/ Fatia 2 | **PO Mariana** | E8.T5 (P1) |
| 2 | Incluir forgot/reset no MVP (F-27) ou cortar a tela | **PO Mariana** | E2.T7 (novo) |
| 3 | Construir gateway de assinatura HMAC do webhook (§4.2) | **devops** | E6.T1 |
| 4 | Rótulo comercial do plano na review (RONIN grátis, F-26) | **Julio** | copy E9.T4 |
| 5 | Copy stateful "não armazena" (DA-3, RN-058) | **Julio/DPO** | E9.T4 (copy, não contrato) |

---

## 8. GATE — pode arrancar código?

- **Fundação (E1/E2/E9.US1/E10):** **GO** — não dependia dessas rotas; aplicar as correções de schema §5 em E1.
- **Aplicação (E3–E8):** **GO após este contrato** — os 8 P0 estão fechados. Ressalvas não-bloqueantes de engenharia: confirmar §7.1 (PO) e §7.3 (devops, bloqueia só E6).

---

**Entregáveis:**
- `docs/scope/feature-specs/API-CONTRACT-openapi-v1.yaml` — 45 operações, 59 schemas, 76 refs íntegros.
- `docs/scope/feature-specs/API-RECONCILIACAO-v1.md` — este resumo.

**Fim · API-RECONCILIACAO-v1.**
