# REVISÃO CTO ADVERSARIAL · 3 FEATURE SPECS · KTANA PF "Seu time de vida" · MVP Fatia 1 · v1

> **Fase GSD:** gate FASE 1.5 → FASE 5 (revisão técnica adversarial das FS antes de virar código de app).
> **Autor:** CTO Fintech Crédito+Investimento (aplicado como gate técnico multi-tenant/dado-sensível/custo — viés fintech do nome ignorado, rigor mantido).
> **Data:** 2026-07-05 · **Branch:** `docs/pf-spec-ensemble`
> **Objetivo:** garantir que um engenheiro constrói SEM alucinar e SEM erro de contrato. Gate técnico = eu.
> **Documentos revisados na íntegra:** `FS-BACKEND-v1.md` (24 endpoints + 16 entidades Prisma + BDD), `FS-FRONTEND-v1.md` (9 telas + 26 componentes), `FS-SECURITY-v1.md` (41 checks P0 + 14 CI + 15 Go/No-Go).
> **Cruzado com:** `REGRAS-DE-NEGOCIO-v1.md` (95 RN), `BREAKDOWN-MVP-v1.md` (10 épicos/24 stories/60 tarefas), `REVISAO-CTO-SPRINTS-v1.md` (G1–G10 + ADRs), `REVISAO-PO-SPRINTS-v1.md`, existência das 10 SPECs + protótipos `pf/*.html` confirmada por `ls`.
> **Método adversarial:** procurei o que QUEBRA — divergência de contrato front↔back campo a campo, integridade de schema, controle SEC ausente onde deveria estar, decisão inventada, e completude dev-ready ("dá pra codar só com a FS?").

---

## 0. TL;DR — GO/NO-GO

**NO-GO para iniciar código de aplicação (E3–E8) como está. GO para código de FUNDAÇÃO (E1/E2/E9.US1/E10 gates).**

As FS de Backend e de Security são de alta qualidade e internamente coerentes. **O problema sistêmico está na fronteira front↔back:** o **mapa de rotas `/api/*` do FS-FRONTEND (§1.6) foi escrito sem reconciliar com a lista real de endpoints do FS-BACKEND** — há **~9 endpoints que o front consome e o back não especifica** (`/api/auth/forgot`, `/api/auth/verify/resend`, `/api/onboarding/state`, `/api/onboarding/summary`, `/api/onboarding/consent`, `/api/connectors*`, `/api/approvals/:id`, `/api/chat/history`, `/api/activity`, `/api/auth/logout`). Além disso, **o shape de resposta do `/api/dashboard` não bate** com o que o front renderiza (faltam `recommendations[]` e `areas[]`), e **os GET de goals/habits/areas não têm shape definido** — o engenheiro de front vai alucinar o JSON.

Isto é corrigível em **1 rodada de reconciliação de contrato de API (1–2 dias)** entre os dois autores + este gate. Fundação (M0/M1) pode arrancar em paralelo pois não depende dessas rotas.

**Padrão "zero alucinação": PARCIAL.** Cada doc isolado é rastreável e cita fonte. O que falha é a **coerência entre docs** — clássico de specs escritas em paralelo sem passo de reconciliação. Zero alucinação DENTRO de cada FS; alucinação latente NA JUNÇÃO (o front presume endpoints que o back nunca prometeu).

---

## 1. TABELA DE FINDINGS

Severidade: **P0** = bloqueia código do épico · **P1** = corrigir antes de fechar o épico · **P2** = polish/rastreabilidade.

| ID | Sev | FS + seção | Problema | Correção | Corrige |
|---|:--:|---|---|---|---|
| **F-01** | P0 | FRONT §3.4/§3.3/§1.6 vs BACK E2 + BREAKDOWN E2 | Tela `forgot.html` (esqueci senha) e reenvio de código (`POST /api/auth/verify/resend`, cooldown 60s) são especificados no front, **mas não existem no FS-BACKEND nem como tarefa no BREAKDOWN E2** (só signup/verify/login). Fluxo inteiro sem backend nem card. | Adicionar `POST /api/auth/forgot` + `POST /api/auth/reset` + `POST /api/auth/verify/resend` ao FS-BACKEND (E2) e criar tarefa E2.T7 no BREAKDOWN; **ou** cortar a tela do MVP. Anti-enumeração: forgot sempre 200. | back + PO |
| **F-02** | P0 | FRONT §1.6/§3.5/§3.6 vs BACK E3 | Front lê `GET /api/onboarding/state` (rehidratar onboarding no reload) e `GET /api/onboarding/summary` (tela review) — **nenhum existe no back**. Recarregar no meio do onboarding perde estado; a tela `review` não tem fonte de dados. | Adicionar ao FS-BACKEND E3: `GET /api/onboarding/state` (estado do step atual) e `GET /api/onboarding/summary` (plano+áreas+mentores+consents pendentes p/ o gate de ativação). | back |
| **F-03** | P0 | FRONT §3.5/§1.6 vs BACK E2.5 | Front posta aceite de termos (camada 0, RN-088) em `POST /api/onboarding/consent`; back só tem `POST /api/consents`. Path divergente + shape divergente (§F-15). Persistência do aceite de termos (RN-088) fica sem endpoint definido. | Unificar: onboarding usa `POST /api/consents` (scope=`TERMS_BASIC`) OU criar alias `/api/onboarding/consent` que delega. Cravar 1 caminho no contrato. | back + front |
| **F-04** | P0 | FRONT §3.7/§1.6 vs BACK E6.6/E7.1 | Front usa `GET /api/connectors` (agregado) + `POST /api/connectors/:key/connect`. Back expõe `GET /api/whatsapp/status` + `POST /api/whatsapp/connect` **e** `POST /api/sources/:provider/connect` + `/callback` — **namespaces diferentes, sem agregado `/api/connectors`**. Tela `connect` (WhatsApp+Oura+Calendar juntos) não tem 1 endpoint que liste tudo. | Definir `GET /api/connectors` agregando WhatsApp+Oura+Calendar (status por fonte, sem IDs internos — RN-080) e padronizar `POST /api/connectors/:key/connect` roteando p/ o handler por `kind`. Ou alinhar o front ao namespace `sources`/`whatsapp`. Uma verdade só. | back + front |
| **F-05** | P0 | FRONT §2.9/§3.8/§3.11 vs BACK Apêndice C + schema | Front renderiza `RecommendationCard[]` no dashboard e chat, e aceita via `POST /api/approvals/:id`. Back **não tem endpoint `/api/approvals`** e **não tem entidade `Recommendation` nas 16** (Apêndice C: comportamento é Fatia 2 / E8.T5 **P1**). Contradição: front trata reco como núcleo; back diz que não existe no MVP. Protótipo `approvals.html` existe e reforça a expectativa. | Decidir: (a) cortar seção "Recomendações" + `/api/approvals` do MVP (empty/oculto) — coerente com E8.T5=P1; ou (b) adicionar entidade `Recommendation` mínima (status PENDING/ACCEPTED/IGNORED, RN-047) + `GET` (via dashboard) + `POST /api/approvals/:id`. Reconciliar FRONT §3.8 com BACK. | PO decide → back+front |
| **F-06** | P0 | FRONT §3.8 vs BACK E4.4 | Shape do `/api/dashboard` não bate. Back retorna `{stats, goalsToday, habitsToday, feed}`. Front renderiza **`recommendations[]`** (§F-05) **e `areas[]` com status por área** (dot "Em dia/Atenção/Ativo") — **nenhum dos dois no shape do back**. `stats.activeAreas` é só um `int`, não a lista de áreas com status que o grid precisa. | Estender o contrato de `/api/dashboard` p/ incluir `areas: {key,name,accent,status{tone,label}}[]` e (se F-05=b) `recommendations[]`. Manter shape estável, arrays nunca null (RN-037). | back |
| **F-07** | P0 | FRONT §2.3/§3.11/§1.6 vs BACK E5.7 | Chat depende de `GET /api/chat/history` paginado ("não localStorage", RN-081) — **não existe no back** (só `POST /api/chat/:agentKey` SSE). Sem history, a aba "Histórico" (`chat.html:635`) e o rehydrate do chat não têm fonte. | Adicionar `GET /api/chat/history?agentKey=&cursor=&limit=` ao FS-BACKEND E5 (lê `Message` por `AgentSession`, RLS, paginado). | back |
| **F-08** | P1 | FRONT §2.10/§1.6 vs BACK | Rota `(app)/activity` + `ActivityFeed` consomem `GET /api/activity` — **não existe** (feed só embutido no dashboard). Protótipo `activity.html` existe. | Adicionar `GET /api/activity?cursor=&limit=` (lê `ActivityLog`, RLS, paginado) OU declarar a rota `/activity` fora do MVP e remover do mapa §1.6. | back + front |
| **F-09** | P1 | BACK E1.6 (audit) vs BACK E2 | Evento de auditoria `auth.logout` é **obrigatório** (E1.6), mas **não há endpoint `POST /api/auth/logout`** no FS-BACKEND e a UI (AppShell/Config) precisa de logout. | Adicionar `POST /api/auth/logout` (invalida sessão server-side, limpa `__Host-session`, audit `auth.logout`, CSRF). | back |
| **F-10** | P0 | BACK E4.1/E4.2/E4.3 (dev-ready) | FS-BACKEND define request/response só do **POST** de areas/goals/habits. **Não define o shape do GET** (lista). Front (`GoalCard` §2.7, `HabitRow` §2.8) precisa de dados **enriquecidos/joinados**: goal com `mentorName`+`areaAccent`+até 3 habits-lead aninhados; habit com `sourceLabel`+`confirmedBy`. Sem contrato de GET, o engenheiro de front **alucina o JSON**. | Especificar no FS-BACKEND o response de `GET /api/goals` e `GET /api/habits` (com joins: mentor.name, lifeArea.key/accent, habitsLead[], source). Definir `GET /api/areas` response com `mentor{agentKey,name}` + `status`. | back |
| **F-11** | P0 | FRONT §2.13/§2.14/§3.10 vs BACK E4.3 | `StreakCalendar` precisa de **histórico por dia** (grid ~10-30 dias: done/partial/today) e `WeeklyBars` de **agregado semanal**. Back só expõe `Habit.streak` (int) + `lastDoneOn`. **Nenhum endpoint retorna histórico de checkins por dia/semana.** Front não consegue montar o grid. | Adicionar `GET /api/habits/history?from=&to=` (ou incluir `checkinsByDay[]` no GET habits) retornando `Checkin` agregado por dia. Sem isso, `StreakCalendar`/`WeeklyBars` são impossíveis (ou viram dado falso — viola RN-037). | back |
| **F-12** | P1 | BACK E1.1 (schema) | FKs ausentes: `Goal.mentorId` (RN-028 "zero meta órfã") é `String` **sem `@relation`/FK** → nada impede meta apontar mentor inexistente/de outro tenant. Idem `Habit.goalId`, `Checkin.habitId/goalId`, `Mentor.userId`, `Specialist`→`Mentor` (tem relation) mas `Goal`→`Mentor`/`User` não. Integridade referencial + RN-028 **não** garantidas no DB. | Declarar `@relation` (ou FK via raw SQL) para todas as FKs lógicas. RN-028 exige FK real `Goal.mentorId → Mentor.id`. Confirmar `onDelete` (cascade vs restrict) por relação — relevante p/ hard delete (RN-054). | back |
| **F-13** | P1 | BACK E1.1/E4.3 | `Checkin @@unique([habitId, dayKey, kind])`: quando `habitId` é **null** (check-in MORNING/EVENING de meta, sem hábito), Postgres trata NULLs como distintos → **idempotência (RN-031) quebra** para check-ins não-atrelados a hábito. BDD de E4.3 só testa o caso com habitId. | Unique parcial: `@@unique([userId, dayKey, kind]) WHERE habitId IS NULL` + o unique atual `WHERE habitId IS NOT NULL`; ou `COALESCE`. Cobrir o edge no BDD. | back |
| **F-14** | P2 | BACK E1.1/E4.2 | `Goal.progress` diz "CHECK 0-100 no DB (RN-029)" mas o schema Prisma exibido **não tem** o CHECK (Prisma não gera CHECK nativo). Risco de a validação ficar só no service. | Adicionar migration raw `ALTER TABLE goal ADD CONSTRAINT progress_range CHECK (progress BETWEEN 0 AND 100)`. Documentar como passo obrigatório de E1.T5/E4.T2. | back |
| **F-15** | P1 | BACK E2.5 vs E3.2 | Shape de criação de consent inconsistente: `POST /api/consents` exige `legalBasis`; o array `consents` do `activate` (E3.2) é `{scope, version, textHash}` **sem `legalBasis`**. Qual é a verdade ao gravar `Consent` no activate? | Padronizar: derivar `legalBasis` server-side por `scope` (HEALTH_* = CONSENTIMENTO art.11; TERMS_BASIC = EXECUCAO_CONTRATO), ou exigir no payload. Cravar no contrato. | back |
| **F-16** | P1 | BACK E1.1/E1.2 | Texto diz "15 tabelas de pessoa"; a contagem real com `tenantId` é **14** (User, LifeArea, Mentor, Specialist, Goal, Habit, Checkin, AgentSession, Message, Consent, Source, Signal, HealthRecord, ActivityLog). A migration RLS (E1.2) exibe **só `goal`** como exemplo. Risco: uma tabela ir a produção sem RLS. | Enumerar as 14 explicitamente na migration + **teste automatizado** que falha se existir tabela com coluna `tenant_id` **sem** policy RLS default-deny (checa `pg_policies`). Corrigir o número. | back + cyber |
| **F-17** | P1 | BACK E5.7 vs SEC §2 (tabela endpoints) | Contrato do `POST /api/chat/:agentKey` (E5.7) lista SEC-P0-1/11 mas **não** consent-gate (SEC-P0-4) nem guardrail clínico (SEC-P0-9), embora a matriz da FS-SECURITY §2 marque ambos como obrigatórios p/ "Chat/Agente". Guardrail existe como serviço (E5.6) mas não está **amarrado ao endpoint**. | No contrato de `/api/chat/:agentKey`: invocar `assertConsent` quando o turno revela dado de saúde (RN-050/052/089) e passar a saída pelo guardrail server-side (E5.6/RN-061) antes do SSE. Explicitar na FS-BACKEND. | back + cyber |
| **F-18** | P1 | BACK E2.7 vs SEC-P0 | `GET /api/me/export` devolve **todos os dados decifrados** (inclui `signals decifrados`, saúde art.11) com **audit apenas** — sem step-up re-auth nem rate-limit. `DELETE /api/me` exige re-auth mas o export (igualmente sensível) não. Vetor de exfiltração se sessão for roubada. | Exigir **re-autenticação (step-up)** + rate-limit + audit `data.export` no export, espelhando o delete. Considerar entrega assíncrona por link expirável em vez de resposta inline. | back + cyber |
| **F-19** | P1 | BACK E6.1 / SEC-P0-8 | SEC-P0-8 assume que a **Evolution/Baileys assina o webhook com HMAC** (`X-Signature-256`). Evolution API historicamente **não assina** payloads nativamente. Se não assinar, todo o controle SEC-P0-8 (assinatura válida→processa) é **inimplementável como escrito**. | **Verificar antes de S6** se a Evolution emite HMAC do corpo. Se não: proxy/gateway próprio que injeta HMAC, ou mTLS + IP allowlist + secret compartilhado no header. Marcar como `[DECISÃO/verify]` bloqueante de E6.T1. | devops + back |
| **F-20** | P2 | BACK E6.1 vs SEC 8.1 / persona | Nome do header de assinatura diverge: `X-Signature-256` (E6.1) vs "header dedicado" (SEC 8.1). IP allowlist = 1 IP hardcoded `217.196.63.151` (quebra se a VPS Evolution mudar de IP). | Cravar 1 nome de header no contrato; tornar o IP allowlist configurável (env/Vault), não literal na spec de código. | back + devops |
| **F-21** | P1 | FRONT §1.3 vs BACK §0.3 | Front define 4 estados (loading/error/empty/success) mas **não trata os status semânticos** do back: **451 `CONSENT_REQUIRED`**, **422 `QUOTA_EXCEEDED`**, **429 `RATE_LIMITED`**. Cair num `ErrorState` genérico p/ 451/422 é UX errada (precisa de prompt de consent / CTA de upgrade, não "tentar de novo"). | FRONT deve mapear 451→bolha/modal de consent (RN-089), 422 QUOTA→CTA upgrade (RN-007/012), 429→cooldown visível (RN-085). Adicionar ao §1.3 e ao checklist §4. | front |
| **F-22** | P2 | FRONT §5 / SEC §6 (staleness) | Decisões marcadas "abertas" no front **já foram resolvidas** pelo back: `[DECISÃO §7.3]` "não armazena vs histórico paginável" → FS-BACKEND é **stateful** (tabela `Message`), history existe → resolver como "stateful, pagina". `DA-5` (RLS) → **resolvida** por ADR-CTO G1 (shared-schema, `tenant_id`, `app.current_tenant`), mas a ressalva 1 do FS-SECURITY §6 ainda diz "resolver DA-5". Staleness confunde o dev. | Atualizar FRONT §5 e SECURITY §6: DA-5 = RESOLVIDA (shared-schema); §7.3 = RESOLVIDA (stateful). Manter só DA-3/DA-6 como genuinamente abertas. | back (edita as 2 notas) |
| **F-23** | P1 | FRONT §2.3/§3.11 vs BACK E5.7 | Contrato SSE é **só prosa** ("stream SSE (tokens)"). Sem schema de evento (nomes de evento, frame de `done`, frame de `error`, heartbeat, reconexão). Front e back vão improvisar formatos **incompatíveis**. | Definir o contrato SSE: `event: token|stage|done|error`, `data:` JSON por frame, sinal de fim, timeout/heartbeat, comportamento de reconexão. Colocar na FS-BACKEND E5.7 + espelhar no FRONT §2.3. | back + front |
| **F-24** | P1 | Ambos (transversal) | **Nenhum contrato de paginação** definido, apesar de chat/history (F-07), activity (F-08) e messages assumidos paginados. Sem envelope cursor/limit padrão, cada lista vira improviso. | Definir envelope padrão de paginação (ex.: `{data:[], nextCursor}` + `?cursor=&limit=`) nas convenções transversais (§0 do back / §1 do front). | back |
| **F-25** | P2 | FRONT §1.6/§3.8 | Ambiguidade `/api/dashboard` **"ou `/api/day`"** — dois nomes p/ o mesmo recurso. Engenheiro não sabe qual criar. | Cravar `GET /api/dashboard` (bate com E4.4). Remover o "ou /api/day". | front |
| **F-26** | P1 | FRONT §3.6 / RN-013 vs BACK | Rótulo de plano na `review` deve refletir tier real (RONIN grátis, RN-001/013) — corrigir "RONIN R$97" fixo. Fonte de dados = `GET /api/onboarding/summary` (**inexistente**, F-02). Bloqueado por F-02 + `[DECISÃO]` de rótulo. | Resolver via F-02 (summary retorna `plan` real) + Julio confirma rótulo comercial. | back + Julio |
| **F-27** | P1 | BREAKDOWN E2 (gap de escopo) | Fluxo forgot-password (protótipo `forgot.html` + FRONT §3.4 completo) **não tem tarefa no BREAKDOWN** nem endpoint no back (=F-01). Gap de escopo em **ambos** (backlog + backend), não só de contrato. | Decisão de PO: incluir E2.T7 (forgot/reset) no MVP ou remover a tela. Se incluir, entra no marco M1. | PO |

**Contagem:** 27 findings → **P0: 8** (F-01,02,04,05,06,07,10,11) · **P1: 14** · **P2: 5**. Todos os P0 são de **contrato/completude front↔back**, nenhum é bloqueador técnico intransponível. Fundação (E1/E2/E9/E10) tem **zero P0** nesta revisão.

---

## 2. VEREDICTO POR FS

### FS-BACKEND-v1 — **DEV-READY: SIM, COM CONDIÇÕES**
Documento forte, rastreável, com BDD por endpoint, RN mapeada e ADRs herdadas corretas (G1/G2/G4/G9 já travados). Schema coerente com RN. **Condições antes de codar E4–E8:**
- Definir shapes de **GET** de goals/habits/areas com joins (F-10) e histórico de checkins (F-11) — sem isso o front aluciná.
- Adicionar endpoints faltantes: `onboarding/state`, `onboarding/summary` (F-02), `chat/history` (F-07), `auth/logout` (F-09), e resolver connectors/approvals (F-04/F-05).
- Corrigir schema: FKs (F-12), unique de checkin com habitId null (F-13), CHECK progress (F-14), consent legalBasis (F-15), enumerar RLS nas 14 tabelas + teste (F-16).
- Contrato SSE (F-23) e paginação (F-24).
**Fundação (E1/E2/E3.2-split/E5.1-3/E6/E7) está dev-ready.** Os gaps são de **camada de leitura/agregação** para o front, não do núcleo.

### FS-FRONTEND-v1 — **DEV-READY: NÃO (bloqueado pela camada de API)**
Excelente no design contract (tela→protótipo:linha, componentes, A11y, estados, R20 respeitado). **Reprovado como está** porque o **§1.6 (mapa de rotas) presume ~9 endpoints que o back não tem** e **shapes que o back não retorna** (F-01,02,04,05,06,07,08). Um engenheiro que seguir o §1.6 escreve `fetch('/api/connectors')`, `/api/approvals/:id`, `/api/onboarding/summary` etc. — **404 em runtime**. Também precisa tratar 451/422/429 (F-21) e resolver staleness de decisões (F-22). **Após reconciliação de contrato (§1), vira dev-ready** — o resto do doc é sólido.

### FS-SECURITY-v1 — **DEV-READY: SIM (é o mais maduro)**
41 checks executáveis com comando/asserção, 14 CI gates, 15 Go/No-Go, 7 casos adversariais. Este é o padrão que os outros dois deveriam seguir. **Ressalvas:** (a) SEC-P0-8 assume HMAC nativo da Evolution — **verificar** (F-19), senão o check 8.1 é inimplementável; (b) amarrar consent-gate+guardrail ao endpoint de chat (F-17); (c) step-up no export (F-18); (d) atualizar a ressalva DA-5 (já resolvida, F-22); (e) o teste RLS deve cobrir as **14** tabelas, não amostra (F-16). Nenhuma reprova o doc — é aprovado como base de verificação.

---

## 3. LISTA PRIORIZADA — O QUE AJUSTAR ANTES DE CODAR CADA ÉPICO

**Antes de QUALQUER código de app (rodada de reconciliação de contrato — 1–2 dias):**
1. **Sessão de reconciliação de API front↔back** (back+front+este gate): fechar F-01→F-11 num único "contrato de API v2" (OpenAPI 3.1 idealmente). Este é o gate #1 — nada de E3–E8 antes disso.
2. Publicar **contrato SSE** (F-23) e **envelope de paginação** (F-24) nas convenções transversais.
3. PO decide **F-05 (recomendações no MVP?)** e **F-27 (forgot-password no MVP?)** — são cortes de escopo, não de engenharia.

**Antes de E1/E2 (fundação — pode começar já):**
4. Corrigir schema: FKs (F-12), unique checkin null (F-13), CHECK progress (F-14), legalBasis consent (F-15), enumerar+testar RLS nas 14 tabelas (F-16). Estes entram direto em E1.T5/T6.
5. Atualizar notas stale DA-5/§7.3 (F-22) para não confundir dev.

**Antes de E3 (onboarding):** F-02 (state/summary), F-03 (consent path/shape), F-26 (tier real na review).

**Antes de E4/E8 (núcleo+dashboard):** F-06 (dashboard shape), F-10 (GET shapes com join), F-11 (histórico checkins), F-21 (estados 451/422/429), F-25 (dashboard vs day).

**Antes de E5/E8.T4 (chat):** F-07 (history), F-17 (consent-gate+guardrail no endpoint), F-23 (SSE).

**Antes de E6 (whatsapp):** **F-19 (verificar HMAC Evolution) — potencialmente bloqueante**, F-20 (header/IP config).

**Antes de E7 (saúde) / gate PROD:** F-18 (step-up export), F-16 (RLS health_* provada), manter pré-condições G5 do CTO-sprints (RIPD+backup antes de M6).

---

## 4. RESUMO (~15 linhas) — padrão de zero alucinação? o que trava? GO/NO-GO?

As três FS estão **acima da média** de specs pré-código: FS-SECURITY é exemplar (checks executáveis), FS-BACKEND é rastreável e right-sized, FS-FRONTEND é fiel ao design contract com R20 respeitado. **Dentro de cada documento, o padrão de "zero alucinação" se sustenta** — cada afirmação cita fonte (RN, SPEC:§, protótipo:linha), e os protótipos/SPECs citados **existem** (confirmado por `ls`). Nenhum campo/tela/endpoint foi inventado sem lastro DENTRO de um doc.

**O que trava é a JUNÇÃO.** As FS de front e back foram escritas em paralelo **sem um passo de reconciliação de contrato de API**. O resultado é alucinação latente na fronteira: o front consome ~9 endpoints e vários shapes de resposta que o back **nunca prometeu** (`forgot`, `verify/resend`, `onboarding/state|summary|consent`, `connectors*`, `approvals/:id`, `chat/history`, `activity`, `logout`; e `/api/dashboard` sem `areas[]`/`recommendations[]`; GET de goals/habits/areas sem shape). Um engenheiro de front que seguisse o §1.6 literalmente escreveria chamadas que dão 404. Some-se a isso um punhado de gaps de schema (FKs de integridade, unique de checkin com null, RLS enumerada só por amostra) e uma premissa de segurança a verificar (HMAC nativo da Evolution).

**Nenhum finding é bloqueador técnico intransponível** — são contrato, completude e integridade, todos resolvíveis. **VEREDICTO: NO-GO para código de aplicação (E3–E8) até a rodada de reconciliação de API (F-01→F-11, ~1–2 dias); GO imediato para fundação (E1/E2/E9.US1/E10 gates), que não depende dessas rotas.** Depois da reconciliação + correções de schema, as três FS ficam dev-ready e o engenheiro constrói sem alucinar.

---

**Fim · REVISAO-CTO-FEATURESPECS-v1 · KTANA PF "Seu time de vida" · MVP Fatia 1**

RALF_STORY_COMPLETE: revisao-cto-featurespecs
