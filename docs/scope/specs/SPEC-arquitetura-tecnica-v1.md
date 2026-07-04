# SPEC · KTANA PF "Seu time de vida" — Arquitetura Técnica · v1

- **Data:** 2026-07-04
- **Autor:** CTO (arquitetura técnica · multi-tenant · orquestração de agentes · segurança · escala)
- **Fase:** GSD FASE 1 · SPEC (seção arquitetura). NÃO é build — é o contrato técnico ANTES de codar.
- **Fonte canônica (lida, não inventada):**
  - Discovery: `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md`
  - Protótipo (design contract · 40 telas): `pf/*.html` + `pf/pf-chat-widget.js`
  - Motor existente HERMES: `~/ktana-claude/app/api/whatsapp/webhook/route.ts` + `~/ktana-claude/app/api/whatsapp/coach/SOUL.md`
- **Decisões TRAVADAS (Julio · inegociáveis):**
  1. Produto = **multi-tenant SaaS** (muitos usuários).
  2. **Armazenar estado com consentimento** (LGPD) — encerra a promessa "não armazena / consulta em tempo real" de `pf/connect.html:493` como marketing, não como arquitetura.
  3. **Saúde/wearables no MVP**.
  4. Repo novo **`ktana-pf`**; KTANA ME do admin (`~/ktana-claude/app/components/MeView.tsx`) vira back-office.
- **Premissas OBRIGATÓRIAS (Julio · P0):**
  - **ZERO API/secret no front.** Todo segredo server-side (BFF). Front só chama `/api/*` com cookie httpOnly. (houve vazamento no admin hoje — este produto nasce blindado).
  - **Orquestração de agentes é o produto** (Yumi → mentores → especialistas). O motor precisa ser definido, não improvisado.
  - **Multi-tenant com isolamento forte** — dado sensível de saúde por tenant.
- **Anti-alucinação:** cada afirmação estrutural cita `arquivo:linha` ou aponta origem. Onde o protótipo conflita, o conflito é herdado do Discovery §10, não resolvido por invenção.

---

## 1. Contexto

O produto entrega, a cada usuário, um **time de 32 agentes IA**: **Yumi** (anfitriã/orquestradora única) + **1 mentor por área de vida** (8 áreas) + **até 3 especialistas por mentor** (24 especialistas). Fonte: Discovery §0, §4.2; `pf/yumi.html`; `pf/pf-chat-widget.js:13-38` (mapa de mentores por área). O canal principal de operação é o **WhatsApp** (`pf/settings.html:168` "Canal principal"; `pf/pf-chat-widget.js:155` "te mando a atualização pelo WhatsApp"), com o web app (40 telas) como espelho visual do estado.

O motor **HERMES** já existe em produção mas é **mono-usuário (Julio hardcoded — `webhook/route.ts:14,164`), mono-área ("uma área por vez" — `SOUL.md:17,20`), reativo (sem scheduler — `webhook/route.ts` só responde inbound) e sem estado estruturado (grava `episode` de texto livre no cérebro — `webhook/route.ts:66-77,186`)**. Esta SPEC define como o HERMES vira **orquestrador multi-mentor, multi-usuário, proativo, com estado estruturado e isolamento por tenant**, sem reescrever do zero o que já funciona.

**Problema técnico central:** transformar um coach 1-persona/1-usuário num SaaS N-usuários × 32-agentes, com dado de saúde sensível isolado por tenant, custo de LLM controlado, e zero secret no front.

---

## 2. Escopo

### IN scope (esta SPEC)
- Stack + topologia (front · BFF · motor de agentes · DB · WhatsApp · wearables · memória).
- Motor de orquestração dos 32 agentes (roteamento Yumi → mentor → especialista; persona = SOUL + estado + memória isolada por usuário).
- Modelo de dados multi-tenant (entidades + RLS + segregação de dado sensível).
- Loop WhatsApp proativo (scheduler de cadência + ingestão de sinais → insight).
- Segurança by-design (zero-API-front · tenant isolation · cripto dado sensível · audit trail · consentimento como gate).
- Escala + custo (roteamento de modelo · cache · rate-limit · filas).
- Estrutura do repo `ktana-pf`.
- Riscos técnicos + faseamento MVP (fatia técnica mínima).

### OUT of scope (esta SPEC)
- Wireframes de tela / UX detalhada (as 40 telas do protótipo já são o design contract — SPEC de UI é outro documento).
- Copy / naming final dos tiers de plano (decisão aberta Discovery §10.4).
- Especificação jurídica de saúde/LGPD (ensemble `juridico-regulatorio-saude` + DPO — esta SPEC entrega os *hooks* técnicos: consent gate, cripto, minimização, audit).
- Modelo financeiro / billing detalhado (Fatia 5).
- Áudio ambiente / plugin de videoconferência — **fora do MVP** por risco legal de consentimento de terceiros (Discovery §10, risco "Alto legal").

---

## 3. Stack + Topologia

### 3.1 Diagrama de camadas

```
┌──────────────────────── FRONTEND · Next.js 16 (App Router · RSC) ────────────────────────┐
│ Web app PF · reusa design das 40 telas do protótipo (Zen Dots · #D70030 · Satoshi)        │
│ landing · auth · onboarding(Yumi) · dashboard · 8 áreas · sensei · config                 │
│ Host: Vercel · ZERO SECRET (só chama /api/* com cookie httpOnly · session-based)          │
└───────────────────────────────────┬───────────────────────────────────────────────────────┘
                                     │  HTTPS · cookie __Host-session (httpOnly·Secure·SameSite=Lax)
┌────────────────────────────────────▼──────────────── BFF / API · NestJS (VPS 217) ────────┐
│ AuthN/Z (session) · resolve tenant_id SERVER-SIDE · OpenAPI 3.1 + Zod runtime             │
│ Domain services (hexagonal · bounded contexts):                                            │
│  · identity   · life-areas   · goals-habits   · agents(roster)   · signals-ingestion      │
│  · orchestrator(Yumi)   · insights(SenseiIA)   · consent   · billing   · audit             │
│ TODOS os secrets aqui (Vault) · nenhum chega ao front                                       │
└──────┬───────────────┬──────────────────┬─────────────────┬──────────────────┬────────────┘
       │               │                  │                 │                  │
┌──────▼─────┐  ┌───────▼──────┐  ┌────────▼───────┐  ┌──────▼──────┐  ┌────────▼─────────┐
│ POSTGRES 16│  │ MOTOR AGENTES│  │ CANAL WhatsApp │  │ INGESTÃO    │  │ MOTOR SENSEI     │
│ RLS/tenant │  │ orquestração │  │ Evolution API  │  │ SINAIS      │  │ correlação +     │
│ +pgcrypto  │  │ própria +    │  │ (VPS 217) +    │  │ wearables/  │  │ perfil psi       │
│ sensível   │  │ Letta(memória│  │ scheduler      │  │ cal/social  │  │ (batch·BullMQ)   │
│ segregado  │  │ por agente)  │  │ (BullMQ cron)  │  │ →Signal     │  │                  │
└────────────┘  └──────┬───────┘  └────────────────┘  └─────────────┘  └──────────────────┘
                       │
                 ┌─────▼──────┐  ┌──────────────┐  ┌───────────────────────────┐
                 │ REDIS      │  │ ANTHROPIC    │  │ CÉREBRO memory.ktana.ai    │
                 │ BullMQ +   │  │ (haiku/sonnet│  │ (memória longo prazo       │
                 │ cache LLM  │  │ /opus router)│  │ compartilhada · namespaced │
                 │ TTL curto  │  │              │  │ por tenant·user·agente)    │
                 └────────────┘  └──────────────┘  └───────────────────────────┘
```

### 3.2 Decisões de stack (com racional)

| Camada | Escolha | Racional |
|---|---|---|
| **Front** | Next.js 16 (App Router/RSC) · **Vercel** | Padrão KTANA/EI. Reusa design maduro do protótipo (`pf/*.html` migra de estático para componentes). **Zero secret**: só chama `/api/*`. RSC permite render server-side sem expor token. |
| **BFF/API** | **NestJS** na VPS 217 (`217.196.63.151`) | Hexagonal · bounded contexts (Discovery §7). É onde vivem TODOS os segredos (Vault). O HERMES atual já roda como Next API route em `ktana-claude`; para produto multi-tenant, NestJS dá isolamento de domínio + guards + interceptors (tenant, audit) de forma disciplinada. Convive com Evolution + Letta já hospedados na 217. |
| **DB** | **PostgreSQL 16** com **RLS por tenant** + `pgcrypto`/Vault Transit para dado sensível | Ver §4. A decisão registrada no cérebro para KTANA Assistant era "schema separado por tenant" (Discovery §7.1); **esta SPEC recomenda RLS shared-schema** para PF (§4.4 justifica: milhares de usuários PF, schema-per-tenant não escala operacionalmente como schema-per-cliente-PJ). |
| **Motor de agentes** | **Orquestração própria (NestJS)** + **Letta self-hosted (VPS 217)** como *memória por agente*, não como roteador | Ver §2 abaixo. Julio já tem Letta na 217. Mas orquestração Yumi→mentor→especialista é lógica de produto crítica (custo, roteamento, persona) que fica **no nosso código**, não numa caixa-preta. Letta serve como *long-term memory store por agente*; o roteamento/persona/tools é nosso. |
| **Canal WhatsApp** | **Evolution API** (VPS 217) — **1 instância compartilhada + roteamento por número no MVP**; migração para **Meta Business API (Cloud API) oficial** ao escalar | Ver §4 (loop) e §5 abaixo. Recomendação firme: **NÃO** 1 instância Evolution por usuário (não escala: QR/Baileys por usuário = pesadelo operacional, bans, desconexões). MVP usa a instância `ktana` existente com `to`/`from` roteando tenant; produção migra para Meta Cloud API (números oficiais, templates HSM, webhooks assinados). |
| **Wearables** | **Apple HealthKit** (via app companion futuro / import) + **Oura API (OAuth2)** + **Google Calendar** no MVP | Discovery §10 risco: começar pelos mais acessíveis. Apple Health não tem API cloud pública (exige app iOS); MVP prático = **Oura API (OAuth2 REST)** + **Google Fit/Calendar (OAuth2)** primeiro; Apple via app companion na Fatia 3. Wearable é **fonte opt-in** com consent gate (§5). |
| **Memória** | **Cérebro `memory.ktana.ai`** (longo prazo, namespaced) + **Postgres** (estado estruturado) + **Redis** (cache/sessão de conversa) | Encerra o "texto livre no cérebro" do HERMES atual: estado vira tabelas (§4); cérebro guarda memória semântica de longo prazo **namespaced por `tenant_id:user_id:agent_id`** (§2.4). |
| **Filas/Jobs** | **BullMQ + Redis** | Scheduler proativo (cron por usuário/mentor), ingestão de sinais, batch de correlação SenseiIA, DLQ. |
| **Secrets** | **Vault HashiCorp** (ou Vault na 217) · AppRole por serviço | Zero secret no front (P0). Zero secret no git (gitleaks pre-commit). |

### 3.3 Fronteira de segredo (o P0 do Julio, explícito)

```
Browser  ──(cookie __Host-session httpOnly)──►  BFF NestJS  ──(Vault)──►  Anthropic / Evolution / Oura / cérebro
   ▲                                                  │
   └── NUNCA vê: ANTHROPIC_API_KEY, EVOLUTION_API_KEY, MEMORY_API_KEY, OURA_TOKEN, WHATSAPP_WEBHOOK_TOKEN
```

- Front `NEXT_PUBLIC_*` = **apenas URLs públicas** (ex.: `NEXT_PUBLIC_APP_URL`). Nunca token/key. (regra `security-dev-best-practices.md` REGRA #1).
- O HERMES atual já acerta parte disso: `webhook/route.ts:4` comenta "tudo server-side; nenhum secret vai ao client" e lê tudo de `process.env`. Herdar esse padrão e endurecer com Vault.

---

## 4. Modelo de dados multi-tenant

### 4.1 Entidades (derivadas do Discovery §4.1 e das telas)

Núcleo (todas carregam `tenant_id` + `user_id`, exceto catálogos globais):

| Entidade | Campos-chave | Origem no protótipo |
|---|---|---|
| `tenant` | id, plan_tier, quotas, created_at | `pf/settings.html:297-325` (planos); `pf/auth/signup.html` |
| `user` | id, tenant_id, email, phone_e164, name, status, consent_version | `pf/auth/*`, `pf/profile.html:90` |
| `life_area` | id, user_id, key(8 fixas), status, score | `pf/dashboard.html` grid 8 áreas; `pf/area-*.html` |
| `mentor` | id, user_id, area_id, name, role, tone[], references[], cadence | `pf/mentor-config.html:134-218`; roster Discovery §4.3 |
| `specialist` | id, mentor_id, name, topic, scope[], reporting_line, tone, frequency | `pf/specialist-config.html` |
| `goal` | id, user_id, area_id, mentor_id, title, category, timeframe, target_date, progress, status | `pf/goals.html` |
| `habit` | id, user_id, area_id, mentor_id, name, source, streak, cadence | `pf/habits.html` |
| `checkin` | id, user_id, habit_id/goal_id, ts, result, source, confirmed_by | `pf/dashboard.html:384-428` ("Apple Watch confirmou 22min") |
| `source_connector` | id, user_id, kind, status, oauth_ref(Vault), last_sync | `pf/connect.html`, `pf/wearables.html`, `pf/sensei-fontes.html` |
| `signal` **(sensível)** | id, user_id, connector_id, kind, value, unit, ts, raw_ref | leitura bruta wearable/calendar/sentiment (Discovery §4.4, §6.3) |
| `correlation` | id, user_id, node_a, node_b, coefficient, occurrences, confidence, mentor_id | `pf/brain.html`, `pf/sensei-correlacoes.html` |
| `insight` | id, user_id, area_id, mentor_id, severity, narrative, metrics, action, ts | `pf/insights.html`, `pf/sensei-insights.html` |
| `recommendation` | id, user_id, mentor_id, text, action, status(pending/accepted/ignored) | `pf/approvals.html`, `pf/dashboard.html` |
| `activity_log` | id, user_id, agent_id, description, area_id, ts | `pf/activity.html` |
| `message` | id, user_id, agent_id, channel(wa/inapp), direction, text_ref, ts | `pf/chat.html`, WhatsApp |
| `psychology_profile` **(sensível)** | id, user_id, mbti, enneagram, vak, meta_programs, confidence | `pf/psychology.html` |
| `health_profile` **(sensível · art.11 LGPD)** | id, user_id, blood_type, conditions, meds, sleep, diet | `MeView` MeHealth; `pf/area-saude.html` |
| `person` **(sensível · dado de terceiro)** | id, user_id, relation, scores, patterns, best_approach | `pf/sensei-pessoas.html` |
| `session_analysis` **(sensível)** | id, user_id, mode, scores, recommendation | `pf/sensei-sessoes.html` |
| `consent` | id, user_id, purpose, legal_basis, granted, version, ts, revoked_at | `pf/onboarding.html:211-217`, `pf/settings.html:265` |
| `subscription` | id, tenant_id, tier, quotas_json, usage_json, period | `pf/settings.html:297-325` |
| `agent_state` | id, user_id, agent_id, memory_ref(Letta), last_run, cursor | §2 (estado por agente) |

Catálogos **globais** (sem tenant_id): `reference_catalog` (Peter Attia, Naval, James Clear… `pf/mentor-config.html:134,171`), `connector_catalog`, `framework_catalog` (`pf/frameworks.html`), `area_template` (8 áreas fixas).

### 4.2 Isolamento — RLS por tenant (obrigatório em toda tabela com tenant_id)

```sql
ALTER TABLE goals ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON goals
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
-- app.tenant_id vem SEMPRE da session server-side (NestJS TenantInterceptor),
-- NUNCA do payload/URL/query (regra security REGRA #8; herdando webhook/route.ts:16-19
-- que já ensina "nunca confiamos no número vindo do payload como defesa").
SET LOCAL app.tenant_id = '<da session>';
```

- **Toda** tabela user-scoped tem `tenant_id` + policy. Zero endpoint retorna cross-tenant.
- `TenantInterceptor` no NestJS injeta `SET LOCAL app.tenant_id` por request, dentro da transação, a partir da sessão (nunca do input).
- No PF, **tenant = usuário** (produto B2C): cada usuário é seu próprio tenant lógico. Isso simplifica billing e maximiza isolamento (dado de saúde de um jamais toca o de outro).

### 4.3 Dado sensível segregado + criptografado

Dado de saúde/biometria/psicológico/terceiros (art. 11 LGPD — dado sensível) recebe tratamento reforçado:

- **Colunas sensíveis criptografadas em repouso** via **Vault Transit** (envelope encryption) ou `pgcrypto` com chave em Vault — `signal`, `health_profile`, `psychology_profile`, `person`, `session_analysis`. A chave **nunca** no DB; rotação mensal.
- **Segregação física opcional**: tabelas sensíveis em tablespace/schema `sensitive` com auditoria de acesso reforçada.
- **Tokenização de busca**: quando precisar buscar por dado sensível (raro no PF), token determinístico, nunca plaintext indexado.
- **Minimização (LGPD art. 6º III)**: `signal.raw_ref` aponta para blob com TTL; agregados (média sono 7d) ficam; brutos expiram após janela de correlação. Encerra a promessa de marketing "não armazena" (`pf/connect.html:493`) com uma política real: *armazena o necessário, com consent, criptografado, no Brasil* (`pf/onboarding.html:214` "armazenados no Brasil").

### 4.4 RLS shared-schema vs schema-per-tenant (decisão técnica)

Discovery §7.1 registra decisão anterior (KTANA Assistant) de **schema-per-tenant**. **Recomendação para PF: RLS shared-schema.**

| Critério | Schema-per-tenant | **RLS shared (recomendado PF)** |
|---|---|---|
| Nº de tenants | dezenas (clientes PJ) | milhares (usuários B2C) |
| Migrations | N schemas = dor operacional | 1 schema · 1 migration |
| Isolamento | forte (físico) | forte (RLS + cripto sensível) — suficiente com defesa em profundidade |
| Custo op | alto | baixo |

Racional: PF é B2C de alto volume; schema-per-tenant não escala operacionalmente para milhares de usuários. RLS + criptografia de dado sensível + `TenantInterceptor` dá isolamento forte o suficiente. **Reabrir com Julio se ele quiser paridade com a decisão PJ** (Discovery §10.3 já é decisão aberta).

---

## 2 (motor). Motor de orquestração dos 32 agentes

> Numerado fora de ordem propositalmente: é o coração. O produto **é** orquestração.

### 2.1 Modelo mental: 3 camadas de agente

```
                         ┌──────────────────────┐
   usuário  ◄──────────► │  YUMI (orquestradora) │  ← 1 por usuário · roteia · resume · onboarding
                         └───────────┬───────────┘
                    ┌────────────────┼────────────────┐
              ┌─────▼─────┐   ┌──────▼─────┐    ┌──────▼─────┐
              │ MENTOR    │   │ MENTOR     │ …  │ MENTOR     │  ← 8 (1/área) · persona nomeada
              │ Dr. Kenji │   │ Takeshi    │    │ Sakura     │
              └─────┬─────┘   └────────────┘    └────────────┘
           ┌────────┼────────┐
      ┌────▼───┐┌───▼───┐┌───▼────┐
      │Yui     ││Ryu    ││Aiko    │  ← ≤3 especialistas/mentor · tópico estreito
      │(dieta) ││(ativ.)││(sono)  │
      └────────┘└───────┘└────────┘
```

Fonte roster: Discovery §4.3; `pf/pf-chat-widget.js:13-38`; `pf/area-*.html`.

### 2.2 Persona = SOUL + estado + memória isolada (por usuário)

Cada agente é a composição de 3 coisas, resolvidas em runtime:

```
persona(agent) = SOUL_base  (constituição/postura — 1 arquivo, imutável)
              ⊕  SOUL_role  (template da área/tópico — versionado)
              ⊕  config     (mentor.name, mentor.tone[], mentor.references[], cadence — do DB, por usuário)
              ⊕  state       (goals/habits/checkins/signals relevantes — do Postgres, RLS)
              ⊕  memory      (long-term — cérebro namespaced tenant:user:agent)
```

- **SOUL_base**: evolui do `SOUL.md` atual (`~/ktana-claude/app/api/whatsapp/coach/SOUL.md`) — **mantém integralmente a Constituição** (`SOUL.md:44-50`: nunca humano, não inventar, escalar decisões, não compartilhar entre contextos) e a **postura de coach** (`SOUL.md:9-14`). Remove o que é específico do Julio/Founder.
- **SOUL_role**: 8 templates de mentor (Saúde/Mente/Carreira/Finanças/Propósito/Produtividade/Relacionamentos/Casa) + templates de especialista. Cada um traz frameworks da área (`pf/frameworks.html`: 4DX, Hábitos Atômicos, Ikigai, GTD…) — o `SOUL.md:22-24` atual já carrega 4DX + Atômicos, que viram o SOUL_role de Produtividade/Founder.
- **config por usuário**: `mentor-config.html:134-218` define que o usuário escolhe **referências reais** (o "cérebro" do mentor — ex. Peter Attia, Huberman) + **tom** (chips multi-select `mentor-config.html:198`) + **agenda/check-in** (`mentor-config.html:211-218`). Isso injeta no system prompt em runtime.
- **state**: lido do Postgres com RLS (goals/habits do usuário).
- **memory**: cérebro `memory.ktana.ai` **namespaced** `tenant_id:user_id:agent_id` — encerra o problema do HERMES atual que grava tudo num pote só (`webhook/route.ts:66-77`). Cada agente tem memória própria e isolada.

### 2.3 Roteamento (como Yumi decide quem responde)

```
inbound (WhatsApp/in-app) → orchestrator.route(user, text, context):
  1. resolve tenant/user (pelo número E.164 · server-side · nunca do payload)
  2. Yumi classifica intenção → área(s) alvo  (LLM barato: haiku · classificador)
  3. seleciona agente:
       - config/perfil/geral        → Yumi responde
       - tema de 1 área             → mentor daquela área
       - tópico estreito específico → mentor delega ao especialista (tool call)
  4. monta persona(agente) = SOUL_base ⊕ SOUL_role ⊕ config ⊕ state ⊕ memory
  5. LLM (modelo por tarefa · §6) gera resposta + tool calls (ler/escrever goal, marcar checkin…)
  6. persiste estado (Postgres) + memória (cérebro namespaced) + activity_log
  7. responde no canal
```

- **Yumi como roteador** = padrão orchestrator-worker. Classificação de intenção com **haiku** (barato); execução do mentor com **sonnet**; review semanal profundo com **opus** (§6).
- **Tools dos agentes** (function calling): `read_goals`, `upsert_goal`, `mark_checkin`, `read_signals`, `create_recommendation`, `escalate_to_human`, `recall_memory`, `write_memory`. Cada tool respeita RLS (recebe `user_id` da sessão, nunca do LLM).
- **Colisão de nomes de agente** (Discovery §4.3†: Takeshi em 2 áreas, Mika/Sora repetem) → **IDs por UUID, nunca por nome**. Nome é label de exibição; `agent_id` é a chave. Resolve o risco apontado.

### 2.4 Letta vs orquestração própria (recomendação)

| Papel | Solução | Racional |
|---|---|---|
| **Roteamento / persona / tools / custo** | **Próprio (NestJS)** | Lógica de produto crítica (custo LLM, seleção de modelo, RLS nas tools). Não pode ser caixa-preta. |
| **Memória de longo prazo por agente** | **Letta self-hosted (VPS 217)** OU cérebro namespaced | Julio já tem Letta na 217. Letta é bom como *memory store* com auto-summarização por agente. **Recomendação: começar com cérebro `memory.ktana.ai` namespaced** (já integrado no HERMES — `webhook/route.ts:43-77`) e avaliar Letta como upgrade de memória por agente na Fatia 2, sem acoplar o roteamento a ele. |

**Veredicto:** orquestração própria + memória no cérebro namespaced no MVP; Letta opcional como memory backend por agente depois. **Não** deixar Letta ser o cérebro do roteamento.

### 2.5 Como o HERMES atual evolui (caminho, não big-bang)

| Hoje (`webhook`/`SOUL`) | Vira | Como |
|---|---|---|
| 1 persona única | orquestrador N-personas | SOUL_base extraído do `SOUL.md` atual; SOUL_role por área |
| `AUTHORIZED_NUMBER` hardcoded (`route.ts:14,164`) | resolução multi-user por número | tabela `user.phone_e164` + lookup server-side |
| `recallBrain`/`rememberLearning` texto livre (`route.ts:43-77`) | memória namespaced + estado estruturado | namespace `tenant:user:agent` no cérebro + tools que escrevem Postgres |
| só reativo (webhook) | reativo + proativo | + scheduler BullMQ (§5) |
| `loadCoachSoul()` estático | composição runtime de persona | `buildPersona(agent, user)` |
| Next API route no admin | NestJS no `ktana-pf` | migra o webhook; mantém padrão anti-spoof (`route.ts:16-20,131-139`) |

O webhook atual já traz **3 acertos a preservar**: anti-spoof por token (`route.ts:16-20`), "sempre 200 anti-retry storm" (`route.ts:126-127`), e zero-secret-no-client (`route.ts:4`). Herdar.

---

## 5. Loop WhatsApp proativo + ingestão de sinais

### 5.1 Fluxo reativo (inbound — evolui do que existe)

```
Usuário (WhatsApp) → Evolution API (VPS 217) → webhook NestJS (?token= anti-spoof · route.ts:131-139)
  → resolve tenant/user por E.164 (server-side)
  → orchestrator.route() (§2.3) → persona → LLM → resposta
  → persiste estado + memória + activity_log
```

### 5.2 Fluxo proativo (outbound — a construir · o gap central)

**Scheduler = BullMQ repeatable jobs por usuário/mentor**, respeitando "Não perturbe" (`pf/settings.html:147` matinal 07:30, `:154` noturno 21:00, `:247-248` toggles check-in):

```
BullMQ cron (por usuário · timezone do usuário · janela Não-Perturbe 22h-07h):
  ├─ 07:30  Yumi: briefing matinal (agrega estado dos mentores)      [pf/dashboard.html feed 08:00]
  ├─ manhã  cada mentor: check-in da sua área ("1-3 movimentos?")    [SOUL.md:39]
  ├─ evento wearable/calendar → recomendação do mentor da área       [§5.3]
  ├─ ~21:00 fechamento: "marcou o X dos hábitos?"                    [SOUL.md:40; settings:154]
  └─ segunda: review semanal (placar + correlações SenseiIA)         [SOUL.md:41]
```

- **Cadência por mentor** vem da config (`mentor-config.html:211-218` agenda) e do roster (Discovery §4.3: Kenji 07:30 diário, Takeshi-Finanças seg 08:00, Sakura qua 19:00…). Cada `(user, mentor, cadence)` = um repeatable job.
- **Idempotência**: cada job tem `job_id = hash(user, mentor, date, slot)` — TTL 24h. Não dispara duplicado se o worker reprocessar (padrão idempotency-key).
- **DLQ**: mensagem que falha 6× → Dead Letter Queue + alerta. Não perde check-in silenciosamente.
- **"Não perturbe"** é gate duro no worker: fora da janela permitida, o job é adiado (não descartado).

### 5.3 Ingestão de sinais → insight (o sistema sensorial)

```
Connector (Oura/Google Fit/Calendar/WhatsApp-sentiment/Laudo-OCR)
  → poller/webhook (OAuth2 · token em Vault) → normaliza em `signal` (sensível · cripto)
  → BullMQ: motor SenseiIA correlaciona (coeficiente · ocorrências · confiança)  [pf/brain.html, sensei-correlacoes.html]
  → se limiar → cria `insight`/`recommendation` atribuído ao mentor da área      [pf/insights.html, approvals.html]
  → mentor decide: notificar agora (WhatsApp) OU guardar p/ review semanal
  → confirmação de meta por fonte real ("Apple Watch confirmou 22min" pf/dashboard.html:392) → checkin.confirmed_by
```

- **Ingestão = pull (poller BullMQ) + push (webhook do provedor)** conforme o connector. Oura/Google = OAuth2 + poll periódico; WhatsApp sentiment = derivado das mensagens já recebidas.
- **Consent como gate**: nenhum connector ingere sem `consent` ativo para aquela finalidade (§6). Laudo médico/OCR e áudio ambiente = opt-in explícito reforçado (áudio ambiente **fora do MVP**).

### 5.4 Como escala multi-usuário

- **1 instância Evolution compartilhada** roteando por número no MVP; **Meta Cloud API** oficial ao escalar (templates HSM para proativo fora da janela de 24h — requisito da Meta para mensagem iniciada pelo negócio). **Recomendação firme: não 1 instância por usuário.**
- **Scheduler distribuído**: BullMQ com workers horizontais; jobs particionados por `user_id` (hash) → sem hot-spot.
- **Backpressure**: rate-limit de envio por instância (limite Evolution/Meta) + fila; se a fila cresce, workers escalam (HPA por queue depth).

---

## 6. Segurança by-design

Integra com `security-dev-best-practices.md` (10 regras P0) + ensemble `cyber` + `juridico-saude`/DPO.

| # | Controle | Implementação | Fonte/regra |
|---|---|---|---|
| 1 | **Zero API/secret no front** | Front só `/api/*` + cookie `__Host-session` httpOnly·Secure·SameSite=Lax. Secrets em Vault (BFF). `NEXT_PUBLIC_*` só URLs. | P0 Julio; REGRA #1/#9; `route.ts:4` |
| 2 | **Tenant isolation** | RLS por tenant (§4.2) + `TenantInterceptor` (tenant da sessão, nunca do payload). | REGRA #8; `route.ts:16-19` |
| 3 | **Cripto dado sensível** | Vault Transit / pgcrypto para signal/health/psychology/person/session (§4.3). TLS 1.3 em trânsito. | LGPD art.11; REGRA #6 |
| 4 | **Consentimento como GATE** | `consent` com base legal + finalidade + versão. Onboarding exige aceite (`onboarding.html:211-217`). Nenhum processamento/ingestão sem consent ativo. Revogação corta o connector. | LGPD art.7/8/11; `settings.html:265` |
| 5 | **Audit trail SHA-256 chain** | Todo evento sensível (login, consent, ingestão, cessão de dado, escalonamento) gera registro `{tenant,user,ts,ip_masked,ua_hash,event,hash_prev,hash}`. | REGRA #7 |
| 6 | **Anti-spoof webhook** | `?token=`/`x-webhook-token` timing-safe; Meta Cloud API = assinatura HMAC-SHA256 `X-Hub-Signature-256`; replay window 5min. | `route.ts:16-20,131-139` |
| 7 | **CSRF + rate-limit** | CSRF em todo mutante; rate-limit por user (login, envio WA, OAuth connect). | REGRA #4 |
| 8 | **Inputs/uploads** | Laudo médico (OCR) = validar MIME server-side + ClamAV + parser sem XXE; `escapeHtml` no render (o widget já faz — `pf-chat-widget.js:164`). | REGRA #5 |
| 9 | **Guardrails do agente** | Constituição SOUL (`SOUL.md:44-50`): nunca humano, não inventar, **escalar** decisões, **não compartilhar entre contextos** (= isolamento por usuário reforçado no prompt). Disclaimers baked-in (IA≠profissional; CVV 188/SAMU — `pf/area-mente.html`, `pf/onboarding.html:213`). | Constituição; Discovery §1 |
| 10 | **Minimização + retenção** | Brutos (`signal.raw_ref`) com TTL; agregados persistem; direito de eliminação (LGPD art.18) = job de purge por user. | LGPD art.6/18 |

**Nota jurídica (flag para ensemble):** mentores dão conselho de saúde/mental/financeiro — risco regulatório Alto (Discovery §10). Técnica entrega os hooks (disclaimer obrigatório por área no prompt + no UI, escalonamento a humano/CVV, não-diagnóstico); a política é do `juridico-regulatorio-saude` + DPO.

---

## 7. Escala + custo

**Equação do custo:** `N_usuários × 32_agentes × LLM_calls/dia`. O proativo (check-ins) multiplica calls — precisa de disciplina.

| Estratégia | Detalhe |
|---|---|
| **Roteamento de modelo por tarefa** | Classificação de intenção + check-in curto → **haiku** (barato; é o que o HERMES já usa — `route.ts:92`). Conversa de mentor → **sonnet**. Review semanal / correlação profunda → **opus**. |
| **Cache LLM** | Respostas de briefing/estrutura repetitiva com cache Redis (TTL curto 30s-5min) + **prompt caching da Anthropic** (SOUL_base + SOUL_role são estáveis → cacheados, paga só o delta do usuário). Grande economia: SOUL é o maior bloco de tokens e é constante. |
| **Batch de check-in** | Não 1 LLM call por hábito — 1 call agrega os hábitos do dia do usuário. |
| **Cadência inteligente** | "Não perturbe" + frequência da config reduz calls. Caixa/temas pesados = semanal, não diário (`SOUL.md:42` já ensina "diária gera pânico improdutivo"). |
| **Rate-limit + quotas por plano** | `subscription.quotas` (RONIN 100 ações/mês, BUSHI 500… — `settings.html:297-325`) = teto natural de custo por tier. Enforce server-side. |
| **Filas + HPA** | BullMQ + workers escalam por queue depth. Ingestão/correlação em batch, off-peak. |
| **Correlação incremental** | SenseiIA não recomputa tudo: janela deslizante, só correlações com sinais novos. |

**Instrumentação:** custo por `(tenant, agent, model)` logado → dashboard de custo (o `diretor-financeiro` transforma em KPI). Alerta se custo/usuário > teto do tier.

---

## 8. Estrutura do repo `ktana-pf`

**Monorepo (Turborepo)** — front + BFF + workers compartilham tipos/contratos.

```
ktana-pf/
├── apps/
│   ├── web/                    # Next.js 16 · Vercel · reusa design das 40 telas · ZERO secret
│   │   └── app/(landing|auth|onboarding|dashboard|areas|sensei|config)
│   ├── api/                    # NestJS · BFF · VPS 217 · TODOS os secrets (Vault)
│   │   └── src/modules/
│   │       ├── identity/  auth/  consent/
│   │       ├── life-areas/  goals-habits/
│   │       ├── agents/         # roster · mentor/specialist config · SOUL loader
│   │       ├── orchestrator/   # Yumi router · persona builder · tools
│   │       ├── channel-whatsapp/   # Evolution/Meta adapter · webhook · sender
│   │       ├── signals/        # connectors (oura/google/calendar) · normalização
│   │       ├── sensei/         # correlação · insight · psychology
│   │       ├── billing/  audit/
│   │       └── common/         # TenantInterceptor · AuditInterceptor · guards
│   └── workers/                # BullMQ · scheduler proativo · ingestão · correlação · DLQ
├── packages/
│   ├── contracts/              # OpenAPI 3.1 + Zod schemas (fonte única front↔api)
│   ├── souls/                  # SOUL_base + SOUL_role (8 áreas + especialistas) versionados
│   ├── db/                     # Prisma/Drizzle schema · migrations · RLS policies · seeds catálogos
│   └── ui/                     # design system extraído do protótipo (Zen Dots · #D70030 · Satoshi)
├── docs/                       # specs · discovery · ADRs
├── infra/                      # docker-compose (VPS 217) · Vault policies · Evolution config
├── .github/workflows/          # CI: lint · tsc · test · gitleaks · build · zero-noop
├── README.md · CHANGELOG.md · CONTRIBUTING.md · .gitignore · .gitattributes · turbo.json
```

- `packages/souls/` versionado = SOUL vira código auditável (evolui do `SOUL.md` único).
- `packages/contracts/` = OpenAPI+Zod = zero confiança no client, validação runtime nas duas pontas.
- `ktana-prototype/pf/` permanece **imutável** como design contract (Discovery §8.4).

---

## 9. Riscos técnicos + faseamento MVP

### 9.1 Riscos técnicos (probabilidade · severidade · mitigação)

| Risco | Prob | Sev | Mitigação |
|---|---|---|---|
| HERMES 1→N (multi-mentor × multi-user) subestimado | M | A | Fatiar: MVP multi-área/1 mentor-por-área com estado estruturado; roteamento próprio simples antes de sofisticar. Herdar 3 acertos do webhook. |
| Custo LLM proativo explode | M | A | Roteamento de modelo + prompt caching do SOUL + batch + quotas por tier (§7). Instrumentar custo/usuário desde o dia 1. |
| WhatsApp proativo fora da janela 24h (Meta) | M | M | MVP: Evolution (sem restrição de template). Produção: Meta Cloud API + templates HSM aprovados para proativo. Decidir migração antes de escalar. |
| Dado sensível vaza (saúde/ps!) | B | A | RLS + cripto Vault Transit + consent gate + audit chain + minimização. Defesa em profundidade (§6). |
| OAuth wearables (Apple sem API cloud) | M | M | MVP: Oura + Google Calendar/Fit (OAuth2 REST). Apple via app companion na Fatia 3. |
| Promessa marketing "não armazena" vs stateful | B | M | Já resolvido por decisão travada Julio #2 (armazena com consent). Alinhar copy do `connect.html:493`. |
| Colisão de nomes de agente | B | B | UUID como chave, nome como label (§2.3). |
| Áudio ambiente / gravação de reunião (consent de terceiro) | — | A(legal) | **Fora do MVP.** Flag jurídico. |

### 9.2 Fatia técnica mínima (MVP · "coach de vida no WhatsApp que funciona, multi-usuário, com saúde")

Objetivo: um usuário faz onboarding conversacional (Yumi), define metas+hábitos de 1-3 áreas (**incluindo Saúde**), conecta **1 wearable (Oura) + Google Calendar**, e recebe coaching **proativo** por WhatsApp (check-in manhã/tarde + review semanal) com **estado estruturado** e **isolamento por tenant**.

**Inclui (fatia vertical):**
1. **Auth + onboarding Yumi** (`onboarding.html` funcional) → cria `user` (tenant=user), `consent` (gate), designa mentores.
2. **Modelo estruturado**: `goal`/`habit`/`checkin` + RLS (§4).
3. **Orquestrador mínimo**: Yumi roteia → mentor da área; persona = SOUL_base ⊕ SOUL_role ⊕ config ⊕ state (§2). Multi-user (remove Julio-only `route.ts:14,164`).
4. **WhatsApp reativo** (evolui `webhook/route.ts`) **+ scheduler proativo** (BullMQ: 07:30 briefing · manhã check-in · 21:00 fechamento · segunda review).
5. **Saúde no MVP**: connector **Oura (OAuth2)** + Google Calendar → `signal` (cripto) → confirmação de meta por fonte + 1 recomendação simples do mentor de Saúde.
6. **Dashboard "Meu dia"** (`dashboard.html`) = leitura read-only do estado.
7. **Segurança P0**: zero-secret-front · RLS · cookie httpOnly · consent gate · audit chain · cripto sensível.

**Fica FORA do MVP** (fatias 2-5, Discovery §9.1): 8 áreas completas configuráveis, SenseiIA (correlação/psychology/brain/pessoas/sessões), demais connectors, billing/voz/família, áudio ambiente.

---

## 10. Critérios de aceite técnicos (mensuráveis)

- [ ] Front não contém nenhum secret: `grep -rE "API_KEY|_TOKEN|sk-" apps/web/` = 0 (só `NEXT_PUBLIC_*` = URLs).
- [ ] Toda tabela user-scoped tem `tenant_id` + policy RLS ativa; teste automatizado prova zero cross-tenant read.
- [ ] Cookie de sessão `__Host-`, httpOnly, Secure, SameSite=Lax.
- [ ] Nenhum processamento/ingestão ocorre sem `consent` ativo (teste: revogar consent corta connector).
- [ ] Dado sensível (signal/health/psychology/person/session) criptografado em repouso (chave em Vault).
- [ ] Webhook WhatsApp rejeita token inválido sem processar (herdando `route.ts:131-139`).
- [ ] Scheduler proativo dispara nos slots com idempotência (não duplica) e respeita "Não perturbe".
- [ ] Orquestrador roteia por `agent_id` UUID (nunca por nome); memória namespaced `tenant:user:agent`.
- [ ] Audit chain SHA-256 verificável para eventos sensíveis.
- [ ] Custo por `(tenant,agent,model)` instrumentado; quota por tier enforçada server-side.

---

## Apêndice · Rastreabilidade (anti-alucinação)

- **Fontes de código lidas:** `~/ktana-claude/app/api/whatsapp/webhook/route.ts` (íntegra), `~/ktana-claude/app/api/whatsapp/coach/SOUL.md` (íntegra), `pf/pf-chat-widget.js` (íntegra).
- **Fontes de tela citadas (grep/discovery):** `pf/onboarding.html:211-217`, `pf/settings.html:147,154,168,247-248,265,297-325,344`, `pf/mentor-config.html:134,171,195-218`, `pf/dashboard.html`, `pf/area-*.html`, `pf/connect.html:493`, `pf/brain.html`, `pf/sensei-*.html`, `pf/insights.html`, `pf/approvals.html`.
- **Discovery:** `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md` (§0,§1,§4,§5,§6,§7,§8,§9,§10).
- **Decisões abertas herdadas (NÃO resolvidas aqui — Julio):** ordem PF vs PJ; nomenclatura/preço dos tiers; roster/nomes de agente de fábrica vs usuário nomeia; paridade RLS-shared (PF) vs schema-per-tenant (PJ). Ver Discovery §10.
- **Regras aplicadas:** `security-dev-best-practices.md` (10 P0), `orquestrador-governance.md` (FASE 1 SPEC), `zero-arquivo-local-tudo-no-git.md` (doc no repo).

---

**Status:** SPEC v1 (seção arquitetura técnica). Próximo gate: FASE 4 PLAN (ensemble Maestri: arquiteto + PM + eng + UX + jurídico-saúde/LGPD + cyber) antes de FASE 5 EXEC.
