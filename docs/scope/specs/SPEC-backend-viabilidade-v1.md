# SPEC · KTANA PF "Seu time de vida" — VIABILIDADE BACKEND — v1

- **Data:** 2026-07-04
- **Autor:** Engenheiro Backend Sênior (sessão FASE 1 · SPEC — seção viabilidade backend)
- **Tipo:** Documento de VIABILIDADE técnica de servidor. **NÃO é build.** Nenhuma linha de produto é escrita aqui — este doc responde "é construível, com qual arquitetura, qual esforço, quais riscos?".
- **Gate anterior:** `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md` (Discovery FASE 0, aprovado como base).
- **Fontes canônicas lidas (anti-alucinação, cada afirmação cita `arquivo:linha`):**
  - Modelo de dados inferido: Discovery §4 (`2026-07-04-ktana-pf-hermes-discovery-v1.md:150-207`).
  - Motor coach em produção: `~/ktana-claude/app/api/whatsapp/webhook/route.ts` (webhook reativo) + `~/ktana-claude/app/api/whatsapp/route.ts` (gestor de instância Evolution) + `~/ktana-claude/app/api/whatsapp/coach/soul.ts` (loader) + `~/ktana-claude/app/api/whatsapp/coach/SOUL.md` (persona).
- **Decisões Julio incorporadas (premissas de entrada):** multi-tenant; armazenar estado com consentimento LGPD; dado sensível de saúde já no MVP; ZERO secret no front (tudo no BFF); tenant isolation forte.
- **Regra de honestidade:** onde o protótipo/discovery é inconsistente, o conflito é **reportado**, não resolvido por invenção (marcado `⚠️ DECISÃO ABERTA`).

---

## 0. Sumário executivo de viabilidade

| Eixo | Veredicto | Nota |
|---|---|---|
| Modelo de dados multi-tenant (Postgres + RLS) | ✅ Viável | Padrão conhecido; RLS shared-schema por `tenant_id`. Saúde segregada + cifrada em coluna. |
| APIs BFF (`/api/*`, zero secret no front) | ✅ Viável | Next Route Handlers (padrão atual do coach) ou NestJS dedicado. Baixo risco. |
| Motor dos 32 agentes (Yumi → mentores → especialistas) | ✅ Viável, ⚠️ complexo | Evolução direta do Hermes de hoje. Orquestração custom sobre Postgres+cérebro recomendada; Letta **opcional**. |
| Loop WhatsApp proativo (scheduler BullMQ) | ✅ Viável | Peça central FALTANTE hoje (webhook é 100% reativo). BullMQ + Redis resolve. |
| Integrações (wearables, cérebro, Anthropic) | 🟡 Viável faseado | Cérebro+Anthropic já rodam. Wearables (OAuth Apple/Oura) = Fatia 3, fora do MVP. |
| Audit trail SHA-256 + segurança server-side | ✅ Viável | Padrão consolidado (cadeia hash append-only). Dado sensível de saúde eleva a barra LGPD art.11. |

**Veredicto global:** **VIÁVEL para MVP (Fatia 1)** — o backend é uma evolução incremental do motor Hermes já em produção, não um green-field. Os três gaps críticos são: (1) remover o `Julio-only` hardcoded e introduzir tenant/user isolation; (2) trocar memória de texto-livre por **estado estruturado**; (3) adicionar **scheduler proativo**. Nenhum é bloqueador técnico.

**Esforço MVP (Fatia 1) estimado:** ~6–8 semanas-engenheiro backend (detalhe §6.4).

---

## 1. Modelo de dados multi-tenant (Prisma / PostgreSQL)

### 1.1 Estratégia de isolamento — RLS shared-schema por `tenant_id`

**Recomendação:** **schema único compartilhado + Row-Level Security (RLS) por `tenant_id`**, e NÃO schema-por-tenant.

Justificativa:
- O produto é **B2C de muitos usuários** — o Discovery confirma `auth/signup`, planos/quotas e "membro desde" (`...discovery-v1.md:321`). Schema-por-tenant não escala para milhares/milhões de contas de consumidor (limite prático de schemas/conexões no Postgres, migrations N×).
- ⚠️ **DECISÃO ABERTA:** o Discovery registra que a decisão de 26/04 para o **KTANA Assistant (PJ)** foi *"SCHEMA SEPARADO POR TENANT"* (`...discovery-v1.md:323`). Para PF B2C isso é inadequado. Recomendo **RLS shared-schema para PF**; confirmar com Julio que PF diverge do padrão PJ. (Um "tenant" PJ pesado ≠ um "tenant" PF leve.)

**Definição de `tenant` no PF:** fronteira de conta. No MVP, `tenant` 1:1 com `user`. Modelar `tenant_id` desde o dia 1 habilita, sem migração destrutiva: (a) plano **família/BAKUFU** (vários membros sob um tenant — `settings.html` BAKUFU "+família", `...discovery-v1.md:35`); (b) white-label futuro.

**Enforcement (padrão CSB reaproveitado):**
- Toda tabela com dado de usuário tem `tenant_id UUID NOT NULL` + `ENABLE ROW LEVEL SECURITY` + policy `USING (tenant_id = current_setting('app.current_tenant')::uuid)`.
- Middleware BFF injeta `SET LOCAL app.current_tenant = $sessionTenantId` por transação. `tenant_id` **nunca** vem de URL/query/payload do front — sempre da sessão server-side.
- Pgbouncer (transaction pooling) + `SET LOCAL` dentro da mesma transação para não vazar contexto entre conexões do pool.

### 1.2 Segregação e criptografia de dado sensível de saúde

Dado sensível (LGPD art. 11: saúde, biometria, e — no PF — inferências psicológicas, sentimento de mensagens, laudos) recebe tratamento reforçado:

- **Segregação física:** tabelas de saúde/biometria/psicologia num conjunto separado (`health_*`), com policy RLS própria e coluna de payload **cifrada em nível de aplicação** (envelope encryption: DEK por tenant, KEK no Vault/KMS server-side). O Postgres armazena ciphertext; a chave nunca vai ao front.
- **Minimização:** laudos médicos (OCR — `connect.html`, `...discovery-v1.md:197`) e áudio ambiente (`...discovery-v1.md:203`) — armazenar **features derivadas** (ex.: "cortisol elevado", "tom tenso"), não o bruto sempre que possível. Áudio ambiente e laudo = **opt-in explícito e granular**.
- **Reconciliação da promessa "não armazena / consulta em tempo real"** (`connect.html:L493`, reportada em `...discovery-v1.md:206,381`): backend-position — a promessa aplica-se a **streams brutos de sensor** (consulta live, guarda só agregado/derivado). O estado do coach (metas, hábitos, check-ins, correlações históricas) **é armazenado obrigatoriamente** — sem ele não há produto stateful. ⚠️ **DECISÃO ABERTA #5 do Discovery** precisa ser fechada antes do build (evita retrabalho de arquitetura).

### 1.3 Esboço de schema (Prisma) — entidades núcleo

> Esboço ilustrativo de viabilidade (não é o schema final de build). Deriva de Discovery §4.1 (`...discovery-v1.md:152-173`).

```prisma
// ── Tenancy & identidade ──────────────────────────────────────────
model Tenant {
  id          String   @id @default(uuid())
  plan        Plan     @default(RONIN)       // §monetização (⚠️ tiers a reconciliar)
  createdAt   DateTime @default(now())
  users       User[]
}

model User {
  id            String   @id @default(uuid())
  tenantId      String                        // RLS key
  email         String   @unique
  phoneE164     String?  @unique              // resolução WhatsApp (substitui AUTHORIZED_NUMBER)
  passwordHash  String                        // Argon2id — nunca retornado em API
  emailVerified Boolean  @default(false)
  createdAt     DateTime @default(now())
  @@index([tenantId])
  @@index([phoneE164])
}

// ── Roda da Vida: área → mentor → especialistas ───────────────────
model LifeArea {
  id        String  @id @default(uuid())
  tenantId  String
  userId    String
  key       String                            // saude|mente|carreira|financas|...
  active    Boolean @default(false)           // MVP ativa 1-3, não 8
  mentor    Mentor?
  goals     Goal[]
  habits    Habit[]
  @@unique([userId, key])
  @@index([tenantId])
}

model Mentor {
  id          String   @id @default(uuid())
  tenantId    String
  lifeAreaId  String   @unique
  name        String                          // ex.: "Dr. Kenji" (⚠️ colisões de nome §4.3 discovery)
  role        String
  tone        String[]                         // Motivacional|Analítico|Gentil|Direto...
  brainRefs   String[]                         // "cérebro" = referências reais (Attia, Huberman...)
  cadenceCron String                           // ex.: "30 7 * * *" (07:30 diário)
  specialists Specialist[]
  @@index([tenantId])
}

model Specialist {
  id           String @id @default(uuid())
  tenantId     String
  mentorId     String
  name         String
  topic        String
  scopeTags    String[]
  tone         String[]
  frequency    String
  @@index([tenantId])
  @@index([mentorId])
}

// ── Plano de vida ─────────────────────────────────────────────────
model Goal {
  id         String   @id @default(uuid())
  tenantId   String
  userId     String
  lifeAreaId String
  mentorId   String?
  title      String
  category   String
  timeframe  String                           // 4DX WIG
  targetDate DateTime?
  progress   Int      @default(0)             // 0-100
  status     GoalStatus @default(ACTIVE)
  createdAt  DateTime @default(now())
  @@index([tenantId, userId])
}

model Habit {
  id         String   @id @default(uuid())
  tenantId   String
  userId     String
  lifeAreaId String
  mentorId   String?
  name       String
  sourceKey  String?                          // fonte de confirmação (apple_watch|checkin|calendar)
  cadence    String                            // Atômicos: gatilho/hora
  streak     Int      @default(0)
  createdAt  DateTime @default(now())
  @@index([tenantId, userId])
}

model Checkin {
  id         String   @id @default(uuid())
  tenantId   String
  userId     String
  habitId    String?
  goalId     String?
  kind       CheckinKind                      // MORNING|EVENING|WEEKLY|HABIT
  done       Boolean  @default(false)
  confirmedBySourceId String?                 // Signal que confirmou (ex.: "Apple Watch 22min")
  note       String?
  ts         DateTime @default(now())
  @@index([tenantId, userId, ts])
}

// ── Agentes: sessão + memória isolada ─────────────────────────────
model AgentSession {
  id         String   @id @default(uuid())
  tenantId   String
  userId     String
  agentKey   String                           // "yumi" | "mentor:kenji" | "specialist:yui"
  channel    Channel                          // WHATSAPP|WEB
  messages   Message[]
  createdAt  DateTime @default(now())
  @@index([tenantId, userId, agentKey])
}

model Message {
  id            String   @id @default(uuid())
  tenantId      String
  sessionId     String
  role          MsgRole                        // USER|AGENT|SYSTEM
  agentKey      String?
  content       String                          // (avaliar cifra se contiver PII sensível)
  channel       Channel
  providerMsgId String?  @unique                // idempotência WhatsApp
  ts            DateTime @default(now())
  @@index([tenantId, sessionId, ts])
}

// ── Sistema sensorial (Fatia 3+, modelado desde já) ───────────────
model Source {          // wearable, social, banco, calendar, laudo, LLM
  id        String @id @default(uuid())
  tenantId  String
  userId    String
  kind      String
  provider  String
  status    String
  lastSync  DateTime?
  @@index([tenantId, userId])
}

model Signal {          // leitura normalizada (BPM, sono, HRV, sentiment...)
  id        String   @id @default(uuid())
  tenantId  String
  userId    String
  sourceId  String
  metric    String
  value     Float?
  valueText String?
  ts        DateTime
  @@index([tenantId, userId, metric, ts])
}

model Correlation {     // SenseiIA
  id           String @id @default(uuid())
  tenantId     String
  userId       String
  pairA        String
  pairB        String
  coefficient  Float                            // −1..+1
  occurrences  Int
  confidence   Float
  mentorId     String?
  @@index([tenantId, userId])
}

model Insight {
  id        String   @id @default(uuid())
  tenantId  String
  userId    String
  mentorId  String?
  lifeAreaId String?
  severity  String                              // crit|warn|ok
  narrative String
  action    String?
  ts        DateTime @default(now())
  @@index([tenantId, userId, ts])
}

model Recommendation {
  id        String   @id @default(uuid())
  tenantId  String
  userId    String
  mentorId  String?
  text      String
  action    String?
  status    RecStatus @default(PENDING)         // PENDING|ACCEPTED|IGNORED
  ts        DateTime  @default(now())
  @@index([tenantId, userId, status])
}

model ActivityLog {     // transparência (activity.html)
  id        String   @id @default(uuid())
  tenantId  String
  userId    String
  agentKey  String
  lifeAreaId String?
  description String
  ts        DateTime @default(now())
  @@index([tenantId, userId, ts])
}

// ── Consentimento LGPD (art. 7/8/11) ──────────────────────────────
model Consent {
  id          String   @id @default(uuid())
  tenantId    String
  userId      String
  scope       String                            // health|audio_ambiente|laudo|social|financeiro|whatsapp
  legalBasis  String                            // consentimento|execucao_contrato
  granted     Boolean
  version     String                            // versão do texto aceito
  ts          DateTime @default(now())
  revokedAt   DateTime?
  @@index([tenantId, userId, scope])
}

// ── Dado sensível de saúde SEGREGADO + cifrado ────────────────────
model HealthRecord {
  id           String   @id @default(uuid())
  tenantId     String
  userId       String
  kind         String                            // exame|condicao|medicacao|sono|dieta
  cipherText   Bytes                             // envelope-encrypted (DEK/tenant)
  keyRef       String                            // referência da DEK no Vault/KMS
  ts           DateTime @default(now())
  @@index([tenantId, userId])
}
```

**Notas de modelagem (todas rastreáveis ao Discovery):**
- Colisões de nome de mentor (`Takeshi`/`Mika`/`Sora` repetem entre áreas — `...discovery-v1.md:193`) → chave é `Mentor.id` UUID, **nunca** o nome. `agentKey` usa slug estável, não display name.
- `PsychologyProfile`, `Functioning`, `Person`, `Session`, `Framework` (Discovery §4.1) modelam-se em Fatia 4 (SenseiIA) — fora do MVP, mas o `tenant_id`/RLS pattern é idêntico.
- `Plan/Subscription` (tiers RONIN/BUSHI/GUNDAN/BAKUFU) tem ⚠️ conflito de nomenclatura/preço não resolvido (`...discovery-v1.md:34-38,380`) — modelar `Plan` como enum + tabela de quotas, valores definidos na decisão comercial.

---

## 2. APIs (BFF) — contratos que o front consome

**Princípio (premissa Julio):** todo secret (Anthropic, Evolution key, Memory API key, DEK) vive **server-side**. O front chama apenas caminhos relativos `/api/*`; nenhuma chave no bundle. Isto já é o padrão do coach atual (`webhook/route.ts:4` comentário "tudo server-side; nenhum secret vai ao client"; `route.ts:6` `EVOLUTION_KEY` server-only).

**Runtime recomendado:** manter **Next.js Route Handlers** como BFF (continuidade com `ktana-claude`) OU NestJS dedicado se o produto for `ktana-pf` standalone (recomendação do Discovery §8, `...discovery-v1.md:329`). Ambos viáveis; NestJS favorece módulos por domínio + guards + interceptors de tenant/audit. **Decisão de repo é do Julio (§10 Discovery #2).**

**Superfície mínima do MVP (Fatia 1):**

| Método | Rota | Função | Auth | Sensível |
|---|---|---|---|---|
| POST | `/api/auth/signup` | Cria conta (email/senha Argon2id) | pública + rate-limit | — |
| POST | `/api/auth/login` | Login → cookie HttpOnly Secure SameSite=Lax | pública + rate-limit | — |
| POST | `/api/auth/verify` | Verifica email | pública | — |
| GET | `/api/me` | Perfil do usuário (read-only, sem hash/secret) | sessão | — |
| POST | `/api/onboarding/message` | Turno de conversa com Yumi (onboarding) | sessão | — |
| POST | `/api/onboarding/activate` | Gate final: cria áreas/mentores + dispara 1ª msg WhatsApp | sessão | consent obrigatório |
| GET/POST/PATCH | `/api/areas` `/api/areas/:key` | CRUD de áreas ativas | sessão (tenant) | — |
| GET/POST/PATCH/DELETE | `/api/goals` `/api/goals/:id` | CRUD de metas | sessão (tenant) | — |
| GET/POST/PATCH/DELETE | `/api/habits` `/api/habits/:id` | CRUD de hábitos + streak | sessão (tenant) | — |
| POST | `/api/checkins` | Registrar check-in (manhã/tarde/hábito) | sessão (tenant) | — |
| GET | `/api/dashboard` | Agregado "Meu dia" (stats + metas do dia + feed) | sessão (tenant) | — |
| POST | `/api/chat/:agentKey` | Chat 1:1 in-app com mentor | sessão (tenant) | — |
| GET/POST | `/api/consents` | Ler/gravar consentimentos LGPD granulares | sessão (tenant) | dado sensível |
| GET | `/api/whatsapp/status` | Status da conexão Evolution do usuário | sessão (tenant) | — |
| POST | `/api/whatsapp/connect` | Gera QR/pairing p/ instância do tenant | sessão (tenant) | — |

**Contratos transversais (todas as rotas):**
- **Validação dupla:** Zod no handler + regras de negócio no service + constraints no DB.
- **Mutações (POST/PUT/PATCH/DELETE):** exigem CSRF token (header `X-CSRF-Token`) + cookie `__Host-` HttpOnly Secure SameSite=Lax. Nunca token em localStorage.
- **Respostas de erro genéricas** ao front; detalhe fica no log estruturado (Pino) server-side.
- **Nunca** retornar `passwordHash`, DEK/keyRef, chaves de webhook, IDs de instância Evolution internos.
- **Webhook Evolution** (entrada WhatsApp) é rota **separada** (§4), não faz parte do BFF do front, e exige token anti-spoof (já implementado — `webhook/route.ts:20,131-139`).

---

## 3. Motor dos 32 agentes (Yumi → mentores → especialistas)

### 3.1 O que existe hoje (baseline honesto)

O coach de produção é **1 persona única, reativa, mono-usuário, sem estado estruturado**:
- Persona única "HERMES" carregada de `SOUL.md` (`soul.ts:17-27`); constituição e postura em `SOUL.md:9-50`.
- **Julio-only hardcoded:** `AUTHORIZED_NUMBER = "5511951854654"` (`webhook/route.ts:14`), filtro em `webhook/route.ts:164`.
- **100% reativo:** o webhook só responde inbound; **não há scheduler** (a cadência está descrita na SOUL — `SOUL.md:38-42` — mas não implementada).
- **Memória não-estruturada:** recall via `POST /api/v1/memory/search` (`webhook/route.ts:43-63`) e escrita como `episode` de texto livre via `/agent/remember` (`webhook/route.ts:66-77`). Não há tabela de goals/habits.
- **Sem histórico de conversa:** cada request é stateless, `claude-haiku-4-5` (`webhook/route.ts:92`).
- ⚠️ **Correção anti-alucinação ao Discovery:** o Discovery afirma que o motor Hermes usa "Letta self-hosted VPS 217" (`...discovery-v1.md:308,316`). **O webhook em produção NÃO chama Letta** — ele faz chamada direta à Anthropic (`webhook/route.ts:80-107`) + cérebro `memory.ktana.ai` (`webhook/route.ts:9`). Letta pode existir na VPS 217, mas **não está no caminho de código do coach**. Registrar como fato para não planejar sobre premissa falsa.

### 3.2 Como o backend orquestra Yumi → mentores → especialistas

**Arquitetura de orquestração (custom, sobre Postgres + cérebro):**

```
inbound (WhatsApp/web) ─► ResolveTenant/User (por phoneE164)  [substitui AUTHORIZED_NUMBER]
                        ─► SessionLoad (AgentSession + últimas N Message)
                        ─► RouterAgent (Yumi)  ── decide persona ativa:
                              • onboarding / comando geral / dashboard  → Yumi
                              • tema de área específica                 → Mentor da área
                              • tópico estreito sob um mentor           → Specialist
                        ─► BuildSystemPrompt = SOUL-base (constituição/postura)
                              + SOUL-área (derivada de Mentor: name/role/tone/brainRefs)
                              + estado estruturado (Goal/Habit/Checkin da área)
                              + memória de longo prazo (cérebro, namespaced por tenant)
                              + perfil psicológico (Fatia 4) → adapta TOM
                        ─► LLM (roteamento de modelo: haiku p/ check-in, opus p/ review)
                        ─► persiste Message + atualiza estado + ActivityLog
                        ─► responde no canal
```

- **SOUL-base + SOUL-área:** a `SOUL.md` atual vira a **constituição compartilhada** (identidade IA, postura de coach, frameworks 4DX/Atômicos, regras invioláveis — `SOUL.md:44-50`). Cada mentor tem uma **SOUL-área derivada** de `Mentor` (`name`, `role`, `tone`, `brainRefs`, `cadenceCron`) — os "32 agentes" são **composições de dados sobre 1 constituição**, não 32 arquivos. Isto é a mudança-chave de `SOUL.md:17` ("uma área por vez") para o modelo multi-área do protótipo.
- **Yumi = camada orquestradora/roteadora** (Discovery §4.2, `...discovery-v1.md:176`): decide qual persona responde, conduz onboarding, emite briefing. Não é um 33º dado — é o roteador + persona anfitriã.

### 3.3 Memória isolada por usuário

- **Isolamento forte:** memória de longo prazo no cérebro `memory.ktana.ai` precisa ser **namespaced por `tenant_id`/`user_id`** (hoje o coach usa `agent_id=ktana` global — `SOUL.md:53`; isso vaza contexto entre usuários e viola a constituição `SOUL.md:50` "nunca compartilhar dados entre contextos"). No multi-user, cada recall/remember carrega o namespace do tenant. Se o cérebro não suportar namespace nativo, prefixar chaves ou usar tabela `Message`/estado no Postgres (RLS) como fonte primária e cérebro só como memória semântica opcional.
- **Estado curto:** `AgentSession` + `Message` no Postgres (RLS) = histórico de conversa por (tenant, user, agentKey).

### 3.4 Letta vs próprio — recomendação

⚠️ **DECISÃO ABERTA (recomendação backend):** usar **orquestração custom** (Postgres + cérebro namespaced) como padrão do MVP; manter **Letta opcional** para memória de longo prazo/self-editing depois.
- **Contra Letta como núcleo agora:** acoplar cada usuário a uma instância de agente Letta numa única VPS (217) é risco de escala e de operação; o coach atual **já não usa Letta** (§3.1), então adotá-lo é *aumentar* escopo, não continuar.
- **A favor de custom:** reusa exatamente o que já roda (Anthropic direto + cérebro + SOUL), com o mínimo delta: (1) resolução multi-user, (2) seleção de persona, (3) estado estruturado. Menor risco de MVP.

### 3.5 Como evoluir o Hermes atual (delta mínimo p/ MVP)

| Mudança | De (hoje) | Para (MVP) | Arquivo base |
|---|---|---|---|
| Multi-usuário | `AUTHORIZED_NUMBER` fixo | resolução `User` por `phoneE164` + RLS | `webhook/route.ts:14,164` |
| Estado | `episode` texto livre | tabelas Goal/Habit/Checkin + tools de leitura/escrita | `webhook/route.ts:66-77` |
| Personas | 1 SOUL | SOUL-base + SOUL-área (dados de `Mentor`) | `soul.ts:17`, `SOUL.md` |
| Proatividade | só reativo | + scheduler (§4) | `webhook/route.ts` (só POST inbound) |
| Memória | `agent_id=ktana` global | namespaced por tenant/user | `webhook/route.ts:43-77` |
| Modelo | haiku fixo | roteamento (haiku check-in / opus review) | `webhook/route.ts:92` |

---

## 4. Loop WhatsApp proativo (filas / scheduler)

### 4.1 Gap central

Hoje **não existe cadência proativa** — o webhook só responde ao que chega (`webhook/route.ts` tem apenas `POST` inbound + `GET` healthcheck). A cadência está só descrita em texto (`SOUL.md:38-42`). Esta é a peça FALTANTE mais importante do produto (o valor é o coach que **te procura**, não que espera).

### 4.2 Arquitetura de scheduler (BullMQ + Redis)

```
┌── Scheduler (repeatable jobs por tenant/mentor, timezone do usuário) ──┐
│  respeita "Não perturbe" 22h–07h (settings.html horários)              │
│   ├─ 07:30  job: yumi.briefing        → resumo dos mentores            │
│   ├─ manhã  job: mentor.checkin(area) → "1-3 movimentos de hoje?"      │
│   ├─ ~21:00 job: habits.closing       → "marcou o X?"                  │
│   └─ segunda job: weekly.review       → placar + correlações           │
├── Event-driven (Fatia 3): Signal acima do limiar → mentor.recommend    │
└── Worker: monta persona+estado → LLM → sendWhatsApp() → persiste       │
```

- **BullMQ + Redis** para: filas de envio, jobs repetíveis (cron por usuário), retry com backoff, dead-letter queue. Padrão de fila desacopla o envio da latência do LLM/Evolution (nunca bloquear).
- **Timezone-aware + "Não perturbe":** cada job checa janela do usuário (`settings.html` horários matinal 07:30 / noturno 21:00, `...discovery-v1.md:278`) antes de enviar.
- **Cadência por mentor** vem de `Mentor.cadenceCron` (Discovery §4.3 tem horários distintos por área — Dr.Kenji 07:30 diário, Takeshi finanças seg 08:00, etc. — `...discovery-v1.md:182-190`).
- **Reuso:** o envio usa o `sendWhatsApp()` já existente (`webhook/route.ts:110-122`) e o gestor de instância (`route.ts:82-127`).

### 4.3 Webhook Evolution seguro (entrada) — já parcialmente resolvido

- **Anti-spoof por token obrigatório** já implementado (`webhook/route.ts:20,131-139`): rota pública exige `?token=`/`x-webhook-token` que só a Evolution configurada conhece; sem token → 200 sem processar (evita retry storm). **Manter e endurecer** (token por instância/tenant, não global).
- **Nunca confiar no número do payload como defesa** (`webhook/route.ts:19` comentário) — resolução de tenant é server-side.
- **Idempotência:** deduplicar por `key.id`/`providerMsgId` do WhatsApp (`Message.providerMsgId @unique`) — Evolution reentrega em retry.
- **Multi-tenant WhatsApp** ⚠️ **DECISÃO ABERTA #7 Discovery** (`...discovery-v1.md:383`): 1 instância Evolution por usuário (Baileys/QR) vs Meta Business API oficial compartilhada. Baileys por usuário é mais barato para MVP mas frágil/operacionalmente pesado em escala; Meta oficial escala melhor porém custo/aprovação. Backend deve abstrair via `Source(kind=whatsapp)` para trocar provedor sem reescrever o motor.

---

## 5. Integrações

### 5.1 Anthropic (custo por tarefa)

- Já integrado (`webhook/route.ts:80-107`), padrão `x-api-key` + `anthropic-version` server-side.
- **Custo do proativo é o risco financeiro central** (Discovery §10, `...discovery-v1.md:393`): N mentores × N check-ins/dia × N usuários. **Mitigação:** roteamento de modelo (haiku para check-in/cobrança de hábito; opus só para review semanal e onboarding), agregação de cadência (1 briefing consolidado > N mensagens), quota por plano (RONIN 100 ações/mês — `settings.html`), e "Não perturbe". Medir custo/usuário/dia como KPI de viabilidade econômica.
- **Idempotência de tarefa:** cada job proativo tem chave idempotente (tenant+mentor+data+tipo) para não duplicar chamada cara em retry.

### 5.2 Cérebro `memory.ktana.ai`

- Já integrado (`webhook/route.ts:9,43-77`). Evolução necessária: **namespace por tenant/user** (§3.3) — bloqueador de isolamento. Timeouts curtos já aplicados (5s search / 4s remember — `webhook/route.ts:49,72`) e best-effort (não bloqueia resposta) — bom padrão, manter.

### 5.3 Wearables (Apple HealthKit / Oura / Google Calendar) — Fatia 3, FORA do MVP

- OAuth por provedor + normalização em `Signal`. Apple Health e Google Calendar são os mais acessíveis (Discovery §10, `...discovery-v1.md:394`); Oura/Whoop/Garmin depois.
- **Rate-limit por tenant** nas ingestões + backoff. **Idempotência** por (source, metric, ts).
- **Áudio ambiente e laudo OCR = alto risco legal** (consentimento de terceiros, dado sensível) — provavelmente **fora do MVP** (`...discovery-v1.md:395`). Flag jurídico obrigatório.

### 5.4 Resiliência transversal

Circuit breaker + retry com backoff exponencial + dead-letter para toda integração externa (Evolution, Anthropic, cérebro, wearables). Nunca deixar o usuário esperando integração lenta — filas + resposta assíncrona.

---

## 6. Audit trail, segurança server-side, riscos e esforço

### 6.1 Audit trail SHA-256 chain

Todo evento sensível (login/logout, aceite de consentimento, ativação de mentores, criação/edição de meta/hábito, envio proativo, conexão de fonte de saúde, acesso a `HealthRecord`) gera evento **append-only** com `hash = sha256(hash_prev + canonical(payload))`. Tabela `audit_log` particionada por mês, `tenant_id` + RLS, backup periódico para storage com retenção (WORM/Object Lock se disponível). Padrão idêntico ao consolidado em CSB; baixo risco de implementação.

### 6.2 Segurança server-side (checklist P0)

- Zero secret no front; tudo no BFF/Vault (Anthropic, Evolution, Memory, DEK) — já é o padrão (`webhook/route.ts:4`).
- Cookies `__Host-` HttpOnly Secure SameSite=Lax; CSRF em mutações; sem token em localStorage.
- RLS efetivo por `tenant_id` (§1.1); `tenant_id` sempre da sessão.
- Rate-limit por tenant/IP em auth e endpoints caros; bloqueio progressivo.
- Argon2id para senha; nunca logar PII/credencial (o coach já evita logar número/payload — `webhook/route.ts:134,184`).
- Webhook HMAC/token verificado (`webhook/route.ts:131-139`).
- LGPD: consentimento granular (art. 7/8/11), base legal declarada, minimização, canal DPO, retenção/expurgo. Dado de saúde cifrado e segregado (§1.2).

### 6.3 Riscos backend + mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| Vazamento cross-tenant (memória global `agent_id=ktana`) | **Alto** | Namespace por tenant no cérebro + RLS Postgres como fonte primária (§3.3) |
| Premissa "não armazena" vs produto stateful | Alto | Fechar DECISÃO #5 antes do build (§1.2) |
| Custo LLM do loop proativo | Médio-Alto | Roteamento de modelo + quota + cadência agregada (§5.1) |
| LGPD dado sensível de saúde massivo | Alto | Segregação + cifra envelope + opt-in granular + audit (§1.2/6.1) |
| WhatsApp Baileys frágil em escala | Médio | Abstrair provedor; avaliar Meta oficial (DECISÃO #7) |
| Escala Hermes 1→N×N personas×usuários | Médio | Fatiar: MVP multi-área/multi-user com orquestração custom leve (§3.4) |
| Letta como premissa falsa no planejamento | Médio | Corrigido em §3.1 — coach não usa Letta hoje |

### 6.4 Esforço (MVP Fatia 1 — "coach de vida no WhatsApp que funciona")

| Bloco | Esforço (sem-eng) |
|---|---|
| Schema Prisma + RLS + migrations + cifra saúde | 1,0–1,5 |
| Auth (Argon2id, cookies, CSRF, rate-limit) | 0,5–1,0 |
| BFF CRUD (áreas/metas/hábitos/check-ins/dashboard/consent) | 1,0–1,5 |
| Motor Hermes multi-user + persona + estado (evolução do webhook) | 1,5–2,0 |
| Scheduler proativo (BullMQ/Redis, cadência, "Não perturbe") | 1,0–1,5 |
| Audit trail SHA-256 + hardening + testes | 1,0 |
| **Total MVP backend** | **~6,0–8,5 sem-eng** |

Fatias 2–5 (Roda da Vida completa, sistema sensorial/wearables, SenseiIA, monetização/voz) são incrementais sobre a mesma base — o `tenant_id`/RLS/audit já cobre todas.

---

## 7. Veredicto

**Backend VIÁVEL para MVP.** É evolução incremental do motor Hermes em produção — não green-field. Três gaps críticos (multi-user, estado estruturado, scheduler proativo) são resolúveis com padrões conhecidos e sem bloqueador técnico. Pré-condição não-técnica: **fechar as decisões abertas #2 (repo), #5 (política de dados "não armazena"), #7 (WhatsApp provider) e a nomenclatura de planos** antes de iniciar o build, para evitar retrabalho de arquitetura.

---

## Apêndice · Cobertura de leitura (anti-alucinação)

- **Lidos na íntegra:** `discovery-v1.md` (404 linhas), `webhook/route.ts` (202 linhas), `route.ts` (133 linhas), `soul.ts` (27 linhas), `SOUL.md` (59 linhas).
- **Correções ao Discovery reportadas (não inventadas):** (1) o coach em produção NÃO usa Letta — chama Anthropic direto + cérebro (§3.1 vs `...discovery-v1.md:308`); (2) memória hoje é global `agent_id=ktana`, risco de vazamento cross-tenant (§3.3).
- **Decisões abertas herdadas do Discovery §10:** #2 repo, #5 política "não armazena", #7 WhatsApp provider, planos/preços — todas com impacto backend, listadas onde relevante.
