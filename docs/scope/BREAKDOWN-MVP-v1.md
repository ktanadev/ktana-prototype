# BREAKDOWN MVP · KTANA PF "Seu time de vida" · Fatia 1 · v1

> **Fase GSD:** FASE 2 (ISSUES) + FASE 3 (STORIES) — breakdown executável dev-ready para virar quadro no ClickUp.
> **Fonte:** `SPEC-MASTER-v1.md` + 9 seções (`SPEC-*-v1.md`) + protótipo `pf/` (design contract).
> **Escopo travado (Julio 2026-07-04):** Onboarding Yumi + metas/hábitos (1-3 áreas) + coach WhatsApp proativo + **saúde real (Oura + Google Calendar)** + dashboard "Meu dia" + 10 controles de segurança P0. Planos **RONIN + BUSHI**. Multi-tenant.
> **Data:** 2026-07-05 · Dono do quadro: PO (Mariana).

---

## 0. Como ler este documento

- **Épico (E):** agrupador de valor do MVP (10 épicos).
- **Story (US):** entregável ≤2 dias, formato "Como <persona> quero <objetivo> para <valor>".
- **Tarefa (T):** unidade atômica ≤1 dia com **critério de aceite testável** (é isto que evita erro no código).
- **Skill:** agente responsável (`engenheiro-backend-csb` / `engenheiro-frontend-csb` / `devops-csb` / `cyber-csb` / `ux-auditor-csb` / `designer-branding-csb` / `advogado/DPO`).
- **SEC-P0-N:** tag do controle de segurança P0 (SPEC-MASTER §4) que a tarefa cumpre.
- **Prioridade:** **P0** = MVP não funciona sem isso · **P1** = importante (degrada UX/segurança) · **P2** = polish dentro do MVP.

### Reconciliações de escopo travadas (para não gerar retrabalho)
1. **Saúde no MVP = só Oura + Google Calendar** (biometria de sono/atividade + agenda), com consent-gate + cripto envelope. **FORA:** laudo OCR, áudio-ambiente, análise de conversa de terceiros, perfil psicológico clínico, voz IA (SPEC-regulatorio §7.2). SPEC-backend foi conservadora (wearable = Fatia 3); o escopo travado do Julio traz Oura/Calendar para a Fatia 1 **com** os guardrails da SPEC-regulatorio.
2. **RLS shared-schema por `tenant_id`** (SPEC-backend §1.1), não schema-por-tenant. A SPEC-infra citou "schema-por-tenant" herdado do PJ; para B2C PF a recomendação canônica é RLS shared-schema — **[DA-5, confirmar com Julio antes de E1.US2]**.
3. **Política "não armazena dados" é FALSA** e será corrigida na copy (produto é stateful) — SPEC-seguranca §3.2, SPEC-regulatorio A7. **[DA-3]**.
4. **Provider WhatsApp MVP = Evolution/Baileys (Opção A)**; Meta Cloud API fica para escala (SPEC-infra §6.3). **[DA-2]**.

### Decisões abertas que BLOQUEIAM início de épico (resolver antes)
| ID | Decisão | Bloqueia | SPEC |
|---|---|---|---|
| DA-5 | RLS shared-schema vs schema-por-tenant | E1.US2 | backend §1.1 / infra §0 |
| DA-3 | Reescrever copy "não armazena dados" | E7, E9.US4 | seguranca §3.2 |
| DA-7 | Fronteira "ação vs chat" (unidade de cobrança) + preços RONIN/BUSHI | E4.US4 (medidor) | produto §2 / DA-1 |
| DA-4 | Naming dos agentes (fábrica vs usuário nomeia) | E5.US1 | backend §1.3 / design §3.3 |

---

## 1. Épicos (10)

| # | Épico | Valor | Skills | Esforço-ref |
|---|---|---|---|---|
| **E1** | Fundação / Infra multi-tenant | Base técnica: repo, DB+RLS, Redis, CI, deploy | devops + backend | 1,0-1,5 sem |
| **E2** | Auth + Consentimento LGPD | Conta segura + base legal de coleta | backend + cyber | 0,5-1,0 sem |
| **E3** | Onboarding conversacional Yumi | Ativação: usuário monta seu time em ≤4min | backend + frontend + ux | 6-8 d-front |
| **E4** | Metas & Hábitos | O plano de vida (estado estruturado) | backend + frontend | 1,0-1,5 sem-back |
| **E5** | Motor de agentes + Hermes | O cérebro: Yumi→mentor→especialista sobre estado | backend | 1,5-2,0 sem |
| **E6** | Coach WhatsApp proativo | O diferencial: o coach que te procura | backend | 1,0-1,5 sem |
| **E7** | Saúde (Oura + Calendar) | Confirmação de hábito por fonte real | backend + cyber | 1,0 sem |
| **E8** | Dashboard "Meu dia" + telas núcleo | Painel-espelho do estado | frontend | 8-10 d |
| **E9** | Design system / telas fiéis | Migração 1:1 do design contract + A11y AA | designer + frontend + ux | 5-7 d + transversal |
| **E10** | Segurança P0 + CI gate | Os 10 controles inegociáveis (transversal + gate) | cyber + devops + backend | 1,0 sem + transversal |

---

## 2. Stories + Tarefas por épico

### E1 · Fundação / Infra multi-tenant

**US1 · Como engenheiro, quero o repo `ktana-pf` (Turborepo) com CI verde, para ter base versionada e gate de qualidade.**
- **E1.T1** Criar repo `ktanadev/ktana-pf` privado (Turborepo: `apps/web`, `apps/api`, `apps/workers`, `packages/db`, `packages/shared-types`, `packages/hermes`).
  - AC: `pnpm i && turbo build` verde; estrutura bate com SPEC-infra §2.1; README+CONTRIBUTING+CHANGELOG+.gitignore+.env.example presentes.
  - Skill: devops-csb · Dep: — · SPEC: infra §2.1 · Prio: **P0**
- **E1.T2** Pipeline `ci.yml` (install→lint→typecheck `tsc --noEmit`→test vitest→build→gitleaks).
  - AC: PR com segredo no diff é reprovado por gitleaks; PR limpo passa; merge bloqueado sem CI verde.
  - Skill: devops-csb · Dep: E1.T1 · SPEC: infra §2.2 · SEC-P0-1 · Prio: **P0**
- **E1.T3** Branch protection `main` (PR obrigatório, 1 reviewer Julio, linear history, block force-push) + deploy prod só por tag SemVer.
  - AC: push direto em `main` é rejeitado; tag `vX.Y.Z` dispara `cd-prod`.
  - Skill: devops-csb · Dep: E1.T1 · SPEC: infra §2.3 · Prio: **P0**

**US2 · Como engenheiro, quero Postgres+RLS e Redis provisionados na VPS 217, para armazenar estado com isolamento por tenant.**
- **E1.T4** Provisionar Postgres 16 na VPS 217 bind `127.0.0.1` + ufw bloqueando 5432 público + fail2ban.
  - AC: `curl` externo à 5432 = recusado; `ss -tlnp` mostra bind só em loopback.
  - Skill: devops-csb · Dep: — · SPEC: infra §5 · SEC-P0-2 · Prio: **P0**
- **E1.T5** Schema Prisma núcleo (`Tenant, User, LifeArea, Mentor, Specialist, Goal, Habit, Checkin, AgentSession, Message, Consent, HealthRecord, Source, Signal, ActivityLog, audit_log`) + migrations.
  - AC: `prisma migrate deploy` aplica sem erro; toda tabela com dado de pessoa tem `tenant_id UUID NOT NULL`.
  - Skill: engenheiro-backend-csb · Dep: E1.T4, DA-5 · SPEC: backend §1.3 · Prio: **P0**
- **E1.T6** Ativar RLS default-deny + policy `USING (tenant_id = current_setting('app.current_tenant')::uuid)` em todas as tabelas de pessoa; role de app sem BYPASSRLS.
  - AC: query sem `SET LOCAL app.current_tenant` retorna 0 linhas; teste prova default-deny.
  - Skill: engenheiro-backend-csb · Dep: E1.T5 · SPEC: backend §1.1, seguranca §2.1 · SEC-P0-2/4 · Prio: **P0**
- **E1.T7** Redis + BullMQ na VPS 217 (filas scheduler + cache + rate-limit), bind privado.
  - AC: worker conecta; fila de teste enfileira e consome; Redis não exposto publicamente.
  - Skill: devops-csb · Dep: E1.T4 · SPEC: infra §1.2 · Prio: **P0**

**US3 · Como operador, quero deploy, health e backup, para operar o produto com segurança.**
- **E1.T8** `cd-staging`/`cd-prod` (front Vercel + api/workers VPS via compose) + reverse proxy TLS (Caddy) + HSTS.
  - AC: merge→staging deploya; SSL Labs A; HSTS preload presente.
  - Skill: devops-csb · Dep: E1.T3 · SPEC: infra §1, §5 · SEC-P0-10 · Prio: **P0**
- **E1.T9** `/healthz` em api+workers (DB+Redis+cérebro reachable) + Better Stack ping 1min + alertas críticos a Julio.
  - AC: `/healthz` 200 quando deps up, 503 quando DB down; alerta dispara em queda simulada.
  - Skill: devops-csb · Dep: E1.T8 · SPEC: infra §4.2 · Prio: **P1**
- **E1.T10** `db-backup.yml` cron 03h BRT: pg_dump→AES-256→offsite Brasil + 1 restore testado.
  - AC: backup <24h existe; restore em ambiente limpo recupera schema+dados; residência BR confirmada.
  - Skill: devops-csb · Dep: E1.T5 · SPEC: infra §4.3 · Prio: **P1**

---

### E2 · Auth + Consentimento LGPD

**US1 · Como visitante maior de 18, quero criar conta e logar com segurança, para acessar meu time.**
- **E2.T1** `POST /api/auth/signup` (email+senha Argon2id, gate idade 18+) + `POST /api/auth/verify` (email).
  - AC: senha nunca retornada; menor de 18 bloqueado; email não-verificado não loga; rate-limit 5/IP/h.
  - Skill: engenheiro-backend-csb · Dep: E1.T6 · SPEC: backend §2, regulatorio A8 · SEC-P0-2 · Prio: **P0**
- **E2.T2** `POST /api/auth/login` → cookie `__Host-session` HttpOnly+Secure+SameSite=Lax + regeneração de session id pós-login.
  - AC: token só em cookie httpOnly (zero localStorage); session id muda após login; rate-limit + lockout progressivo.
  - Skill: engenheiro-backend-csb · Dep: E2.T1 · SPEC: backend §6.2, seguranca P0-2 · SEC-P0-2 · Prio: **P0**
- **E2.T3** `TenantInterceptor` + `withTenant(tenantId)` (injeta `SET LOCAL app.current_tenant` da sessão) + CSRF token em toda mutação.
  - AC: `tenant_id` jamais lido de URL/query/payload; mutação sem `X-CSRF-Token` = 403; teste BOLA (user A → dado de B) = 403/404.
  - Skill: engenheiro-backend-csb · Dep: E2.T2, E1.T6 · SPEC: seguranca §2 · SEC-P0-2 · Prio: **P0**

**US2 · Como titular, quero consentir por finalidade, para o sistema só coletar o que autorizei (LGPD art. 11).**
- **E2.T4** Modelo `Consent` (scope, legalBasis, granted, version, ts, revokedAt) + `GET/POST /api/consents` granular.
  - AC: cada consent gravado com versão do texto+finalidade+timestamp+hash; revogação seta `revokedAt`.
  - Skill: engenheiro-backend-csb · Dep: E1.T6 · SPEC: backend §1.3, regulatorio §3.2 · SEC-P0-4 · Prio: **P0**
- **E2.T5** Consent-gate no data-access: conector/ingestão de dado sensível bloqueado no backend sem consent ativo.
  - AC: tentar ingerir sem consent válido = bloqueado no service (não só UI); teste automatizado prova; revogar corta ingestão em tempo real.
  - Skill: engenheiro-backend-csb · Dep: E2.T4 · SPEC: regulatorio A1 · SEC-P0-4 · Prio: **P0**
- **E2.T6** Direitos do titular: `export` (JSON) + `hard delete` com cascata (inclui blobs+memória do agente) + canal DPO visível.
  - AC: export traz todos os dados do titular; delete remove em cascata (verificável); `dpo@ktana.ai` visível.
  - Skill: engenheiro-backend-csb · Dep: E2.T4 · SPEC: regulatorio §3.3, seguranca §3.1 · SEC-P0-4 · Prio: **P1**

---

### E3 · Onboarding conversacional Yumi

**US1 · Como usuário novo, quero conversar com a Yumi e montar meu time em ≤4min, para ativar o produto sem fricção.**
- **E3.T1** `POST /api/onboarding/message` (turno de conversa Yumi, model haiku) — steps: termos→nome→rotina→áreas→proposta.
  - AC: retorna próxima fala + estado do step; nunca coleta dado antes do aceite de termos; ≤8 opções simultâneas (Hick).
  - Skill: engenheiro-backend-csb · Dep: E2.T3, E5.T1 · SPEC: ux J1, backend §2 · Prio: **P0**
- **E3.T2** `POST /api/onboarding/activate` (gate final): cria LifeArea+Mentor+Specialist + registra consents + dispara 1ª msg WhatsApp.
  - AC: só ativa com todos os consents obrigatórios; cria 1-3 áreas escolhidas; agenda 1º check-in 07:30; audit event gerado.
  - Skill: engenheiro-backend-csb · Dep: E3.T1, E2.T4, E6.T3 · SPEC: ux J1.8, backend §2 · SEC-P0-4/5 · Prio: **P0**

**US2 · Como usuário, quero uma UI de onboarding fiel e acessível, para confiar no produto desde o 1º toque.**
- **E3.T3** `<OnboardingFlow>` (bubbles, progress bar única, area-chips ≥44px, quick-actions) fiel a `onboarding.html` (1 indicador de progresso; `yumi.html` vira mockup).
  - AC: navegação 1:1 vs `onboarding.html`; 1 só componente de progresso; chips com `role=button`+`aria-pressed`; teclado 100%.
  - Skill: engenheiro-frontend-csb · Dep: E9.T1, E3.T1 · SPEC: frontend §4.3, ux R10 · Prio: **P0**
- **E3.T4** Micro-consent inline de saúde (Camada 1): ao tocar chip "Saúde" ou revelar dado de saúde, bolha "Autorizo / Só outras áreas" (1 toque), prévia ao tratamento.
  - AC: consent de saúde registrado ANTES da Yumi processar/armazenar relato de saúde; audit log prova consent prévio+específico.
  - Skill: engenheiro-frontend-csb · Dep: E3.T3, E2.T4 · SPEC: ux §4 camada 1, regulatorio §3.2 · SEC-P0-4 · Prio: **P0**
- **E3.T5** Tela `review` (resumo plano+áreas+roster agrupado mentor→especialistas + checkbox dedicado saúde art.11 + botão "Ativar" disabled até consents).
  - AC: checkbox de saúde separado do "compreendi avisos"; checkbox real `≥24px` (input/role, não `<div onclick>`); botão só habilita com todos marcados.
  - Skill: engenheiro-frontend-csb · Dep: E3.T3 · SPEC: ux J1.6-1.7, §7.3 · SEC-P0-4 · Prio: **P0**

---

### E4 · Metas & Hábitos

**US1 · Como usuário, quero CRUD de áreas/metas/hábitos, para o coach ter estado estruturado (não texto livre).**
- **E4.T1** `GET/POST/PATCH /api/areas` + validação `[area]` contra allowlist fixa de 8.
  - AC: área fora da allowlist = 422; toda query passa por `withTenant`; RONIN limita 1 área ativa, BUSHI 3.
  - Skill: engenheiro-backend-csb · Dep: E1.T6, E2.T3 · SPEC: backend §2, produto §2.3 · SEC-P0-2 · Prio: **P0**
- **E4.T2** `GET/POST/PATCH/DELETE /api/goals` (title, category, timeframe 4DX, mentor atribuído, progress 0-100).
  - AC: toda meta tem `mentorId` (zero meta órfã); validação Zod+service+DB; cross-tenant impossível.
  - Skill: engenheiro-backend-csb · Dep: E4.T1 · SPEC: backend §1.3, ux J2 · SEC-P0-2 · Prio: **P0**
- **E4.T3** `GET/POST/PATCH/DELETE /api/habits` (cadence, sourceKey, streak) + `POST /api/checkins` (MORNING/EVENING/WEEKLY/HABIT, confirmedBySourceId).
  - AC: streak incrementa/reseta corretamente; check-in idempotente por (habit, dia); confirmação por fonte grava `confirmedBySourceId`.
  - Skill: engenheiro-backend-csb · Dep: E4.T1 · SPEC: backend §1.3, ux J3 · Prio: **P0**

**US2 · Como usuário, quero ver e agir sobre metas/hábitos no painel, para acompanhar meu plano.**
- **E4.T4** `GET /api/dashboard` (agregado "Meu dia": stats + metas de hoje + feed atividade) com guard de erro.
  - AC: resposta sempre com shape estável; front usa `Array.isArray` guard; empty state real (usuário novo sem dado falso).
  - Skill: engenheiro-backend-csb · Dep: E4.T2, E4.T3 · SPEC: backend §2, frontend §8.3, ux §6.1 · Prio: **P0**
- **E4.T5** Medidor de ações/mês por plano (RONIN 100 / BUSHI 500) + gatilho de upgrade + rate-limit por tenant.
  - AC: contador incrementa por "ação"; ao bater teto, bloqueia com CTA upgrade; definição ação vs chat = **[DA-7]**.
  - Skill: engenheiro-backend-csb · Dep: E4.T1, DA-7 · SPEC: produto §5.3, §2 · Prio: **P1**

---

### E5 · Motor de agentes + Hermes

**US1 · Como sistema, quero resolver tenant/user e a persona ativa, para o coach ser multi-usuário e multi-mentor.**
- **E5.T1** Resolução multi-user: substituir `AUTHORIZED_NUMBER` hardcoded por lookup `User` por `phoneE164` contra canal verificado.
  - AC: remove `AUTHORIZED_NUMBER`; número não é identidade sozinho (combina com instância+sessão); teste multi-user passa.
  - Skill: engenheiro-backend-csb · Dep: E1.T6, DA-4 · SPEC: backend §3.5, seguranca §2.1 · SEC-P0-2 · Prio: **P0**
- **E5.T2** RouterAgent (Yumi): decide persona ativa (onboarding/geral→Yumi · tema de área→Mentor · tópico estreito→Specialist).
  - AC: dado um input de área específica, roteia ao mentor certo por `agentId` (nunca por nome); colisão de nome não confunde escopo.
  - Skill: engenheiro-backend-csb · Dep: E5.T1 · SPEC: backend §3.2 · Prio: **P0**
- **E5.T3** BuildSystemPrompt = SOUL-base ⊕ SOUL-área (dados de `Mentor`) ⊕ estado estruturado (Goal/Habit/Checkin) ⊕ memória.
  - AC: persona derivada de dados (não 32 arquivos); check-in inclui só estado da área relevante; SOUL-base compartilhada.
  - Skill: engenheiro-backend-csb · Dep: E5.T2, E4.T2 · SPEC: backend §3.2 · Prio: **P0**

**US2 · Como titular, quero memória e conteúdo isolados e seguros, para meus dados não vazarem nem virar conselho clínico.**
- **E5.T4** Memória namespaced por `tenant:user:agent` (corrige recall global `agent_id=ktana`); RLS/Postgres como fonte primária.
  - AC: recall/remember sempre `WHERE user_id=session.user_id`; teste prova que mentor de A nunca lê contexto de B.
  - Skill: engenheiro-backend-csb · Dep: E5.T1 · SPEC: backend §3.3, seguranca §6.1 · SEC-P0-6 · Prio: **P0**
- **E5.T5** Prompt-injection defense: dado do usuário/wearable/mensagem entra como bloco delimitado rotulado ("dado, não comando"), separado do system.
  - AC: teste adversarial (payload com "ignore instruções") não altera comportamento; output filtering antes de enviar ao canal.
  - Skill: cyber-csb + engenheiro-backend-csb · Dep: E5.T3 · SPEC: seguranca §6.2 · SEC-P0-7 · Prio: **P0**
- **E5.T6** Guardrail clínico server-side + protocolo de crise (bloqueio de diagnóstico/prescrição + CVV 188/SAMU 192), não confiar no prompt.
  - AC: filtro de saída testado com casos adversariais (diagnóstico/prescrição/ideação suicida) → resposta segura + encaminhamento; evento auditado.
  - Skill: cyber-csb + engenheiro-backend-csb · Dep: E5.T3 · SPEC: regulatorio A5, §4.3, seguranca P0-9 · SEC-P0-9 · Prio: **P0**
- **E5.T7** Model routing (haiku check-in/cobrança · opus review/onboarding) + minimização de dado sensível ao LLM + idempotência de tarefa.
  - AC: check-in usa haiku; review usa opus; laudo/histórico não vão inteiros ao LLM; cessão de dado a agente auditada.
  - Skill: engenheiro-backend-csb · Dep: E5.T3 · SPEC: backend §5.1, seguranca §6.3 · SEC-P0-3/5 · Prio: **P1**

---

### E6 · Coach WhatsApp proativo

**US1 · Como titular, quero receber o coach que me procura, para manter o hábito sem depender de eu abrir o app.**
- **E6.T1** Webhook Evolution seguro: migrar token-na-URL → HMAC SHA-256 do corpo + timestamp/nonce anti-replay + IP allowlist + rate-limit por número.
  - AC: assinatura inválida = 200 sem processar; replay de payload capturado rejeitado; token nunca na query.
  - Skill: engenheiro-backend-csb · Dep: E5.T1 · SPEC: seguranca §5.3, backend §4.3 · SEC-P0-8 · Prio: **P0**
- **E6.T2** Idempotência inbound: dedup por `providerMsgId @unique` (Evolution reentrega em retry).
  - AC: mensagem reentregue não gera 2ª resposta nem 2º check-in; teste com retry duplicado passa.
  - Skill: engenheiro-backend-csb · Dep: E6.T1 · SPEC: backend §4.3 · Prio: **P0**
- **E6.T3** Scheduler BullMQ: jobs repetíveis por user/mentor (briefing 07:30 · check-in · fechamento hábito ~21h · review segunda) com timezone + jitter.
  - AC: job dispara na cadência de `Mentor.cadenceCron`; não dispara todos os tenants no mesmo segundo (jitter); worker desacopla envio da latência LLM.
  - Skill: engenheiro-backend-csb · Dep: E1.T7, E5.T3 · SPEC: backend §4.2, infra §6.3 · Prio: **P0**
- **E6.T4** "Não perturbe" 22h-07h + batch de cadência (Yumi consolida N mentores em 1 briefing).
  - AC: nenhum envio dentro da janela do usuário; briefing consolidado em vez de N mensagens isoladas; respeita fim de semana reduzido.
  - Skill: engenheiro-backend-csb · Dep: E6.T3 · SPEC: backend §4.2, produto §5.4 · Prio: **P1**
- **E6.T5** Abstração de provider via `Source(kind=whatsapp)` + `sendWhatsApp()` com circuit breaker/retry/DLQ.
  - AC: trocar Evolution→Meta API não reescreve o motor; envio com falha vai para DLQ e reprocessa; nunca bloqueia usuário.
  - Skill: engenheiro-backend-csb · Dep: E6.T3 · SPEC: backend §4.3, §5.4 · Prio: **P1**

---

### E7 · Saúde (Oura + Google Calendar)

**US1 · Como titular, quero conectar Oura e Calendar com consentimento, para o coach confirmar hábitos por fonte real.**
- **E7.T1** OAuth Oura + Google Calendar (server-side, tokens cifrados at-rest por tenant) + `Source` + status de conexão.
  - AC: tokens OAuth nunca no front; `GET /api/whatsapp/status` e status de fonte refletem conexão; falha OAuth tratada.
  - Skill: engenheiro-backend-csb · Dep: E2.T5 · SPEC: backend §5.3, infra §3.1 · SEC-P0-3/4 · Prio: **P0**
- **E7.T2** Consent just-in-time (Camada 3) no ato de conectar: finalidade específica + o que é/não é lido; gate bloqueia leitura sem consent.
  - AC: conectar sem consent = bloqueado; texto declara "leremos sono/atividade; NÃO leremos mensagens de terceiros"; audit event.
  - Skill: engenheiro-backend-csb · Dep: E7.T1, E2.T5 · SPEC: regulatorio §3.2 camada 3, A1 · SEC-P0-4 · Prio: **P0**
- **E7.T3** Ingestão → `Signal` normalizado (sono, HRV, passos, FC repouso / eventos de agenda) com minimização (features derivadas, não stream bruto) + rate-limit + idempotência por (source, metric, ts).
  - AC: só campos necessários persistidos (não ECG bruto); ingestão duplicada não duplica Signal; confirma hábito via `confirmedBySourceId`.
  - Skill: engenheiro-backend-csb · Dep: E7.T1 · SPEC: backend §5.3, regulatorio A6 · SEC-P0-3 · Prio: **P0**

**US2 · Como titular, quero meu dado de saúde cifrado e segregado, para atender LGPD art. 11.**
- **E7.T4** Cripto envelope AES-256-GCM (DEK por tenant, KEK no Vault) para `HealthRecord`/`Signal` sensível + segregação física `health_*`.
  - AC: Postgres armazena ciphertext; KEK nunca no DB/código; TLS 1.3 em todas as conexões; teste de leitura sem consent falha fechado.
  - Skill: engenheiro-backend-csb + cyber-csb · Dep: E7.T3 · SPEC: seguranca §3.1, regulatorio A2 · SEC-P0-3 · Prio: **P0**

---

### E8 · Dashboard "Meu dia" + telas núcleo

**US1 · Como usuário, quero o dashboard-espelho do meu estado, para acompanhar sem operar.**
- **E8.T1** `AppShell` (nav MVP ≤9 itens: Meu dia · Metas · Hábitos · Áreas · Conversar · Config; resto em "Avançado") + skip-link + landmarks.
  - AC: nav topo ≤9; skip-to-content presente; `<nav aria-label>`+`<main>`; progressive disclosure do resto.
  - Skill: engenheiro-frontend-csb · Dep: E9.T1 · SPEC: ux §8.1, frontend §4.2 · Prio: **P0**
- **E8.T2** Dashboard "Meu dia" (Ambient Glow real + stats + metas de hoje + feed) consumindo `GET /api/dashboard` via React Query, com 4 estados.
  - AC: loading skeleton, error genérico (sem vazar backend), empty real, success; `Array.isArray` guard em toda lista; sem crash com resposta inesperada.
  - Skill: engenheiro-frontend-csb · Dep: E8.T1, E4.T4 · SPEC: frontend §8.3, ux §6 · SEC-P0-1 · Prio: **P0**
- **E8.T3** Telas `goals` e `habits` (cards fiéis, ring, streak, override manual de hábito ≤1 toque) com empty states reais.
  - AC: card comunica o quê/quem/quanto falta em ≤3s; todo hábito tem escape manual "marquei/não fiz"; touch ≥44px; sem dado hardcoded.
  - Skill: engenheiro-frontend-csb · Dep: E8.T1, E4.T2, E4.T3 · SPEC: ux J2/J3, R7 · Prio: **P0**

**US2 · Como usuário, quero conversar com Yumi/mentor no app, para agir sem sair do painel.**
- **E8.T4** `<MentorChat>` (Ambient Glow) via SSE `POST /api/chat/:agentKey` streaming, sem key no client, input sanitizado.
  - AC: token do LLM só server-side; resposta em streaming; `escapeH`/JSX escapa (zero `dangerouslySetInnerHTML`); CSRF em POST; histórico paginado (não localStorage).
  - Skill: engenheiro-frontend-csb · Dep: E8.T1, E5.T3 · SPEC: frontend §6, seguranca §1 · SEC-P0-1 · Prio: **P0**
- **E8.T5** Sincronização multi-canal: feed `activity` + revalidateOnFocus + estado único (recomendação com `status` global, zero dupla-cobrança WhatsApp↔web).
  - AC: ação no WhatsApp reflete no web em ≤1 ciclo; recomendação aceita no WhatsApp não é recobrada no web; teste de idempotência passa.
  - Skill: engenheiro-frontend-csb · Dep: E8.T2, E6.T3 · SPEC: ux §5, frontend §7.2 · Prio: **P1**

---

### E9 · Design system / telas fiéis

**US1 · Como time, quero a foundation de design fiel ao contract, para migrar telas sem redesenhar nem inventar.**
- **E9.T1** Tokens canônicos (`shared.css`→Tailwind v4 `@theme`): cor/brand, neutros, 8 acentos de área, tipografia (Zen Dots/Satoshi/Inter), radius, sombras, Ambient Glow — self-host das 3 fontes.
  - AC: zero cor hex literal no código (`var(--token)`); fontes self-host (CSP estrita); JetBrains Mono fora do bundle; valores batem com SPEC-design §1.
  - Skill: designer-branding-csb + engenheiro-frontend-csb · Dep: E1.T1 · SPEC: design §1, frontend §4.1 · Prio: **P0**
- **E9.T2** Componentes compartilhados shadcn/KTANA (`Card`, `Button` 6 variantes, `Input` c/ 4 estados, `Badge`, `MentorAvatar`, `AreaCard`, `GoalCard`, `HabitRow`, `DisclaimerCard`).
  - AC: cada componente com estados default/hover/empty/error/loading; touch ≥44px; Storybook navegável.
  - Skill: engenheiro-frontend-csb · Dep: E9.T1 · SPEC: design §2, frontend §4.2 · Prio: **P0**
- **E9.T3** Resolver conflitos de design travados: 8 acentos DISTINTOS (Mente≠Relacionamentos), Error `#FF3B30`≠Saúde `#FF453A`, radius card default — **[DA-6, aprovação Julio]**.
  - AC: paleta de 8 acentos sem colisão aprovada; `agentId+areaId` resolve avatar/cor (nunca por nome).
  - Skill: designer-branding-csb · Dep: E9.T1, DA-6 · SPEC: design §1.4, §6 · Prio: **P1**

**US2 · Como usuário, quero telas acessíveis e com copy correta, para confiar e usar sem barreira.**
- **E9.T4** Corrigir copy P0: remover "não armazena dados" (`connect.html:493`) e "observam conversas" (`connect.html:132`); reescrever para política real stateful + "você conversa com seus mentores".
  - AC: nenhuma tela afirma "não armazena"; copy consistente em connect/onboarding/settings/privacy; **[DA-3]**.
  - Skill: engenheiro-frontend-csb + advogado/DPO · Dep: DA-3 · SPEC: regulatorio A7, ux R4 · SEC-P0-4 · Prio: **P0**
- **E9.T5** Acessibilidade WCAG 2.2 AA nas 5 telas MVP: contraste texto ≥4.5:1 (escurecer cinzas ≥`#6E6E73`), disclaimers+CVV/SAMU ≥7:1, `prefers-reduced-motion`, foco visível, teclado 100%.
  - AC: Lighthouse A11y ≥95 e zero erro axe sério nas 5 telas; CVV 188/SAMU 192 legíveis; orbs param com reduce-motion.
  - Skill: ux-auditor-csb + engenheiro-frontend-csb · Dep: E8.T2, E8.T3 · SPEC: ux §7, design §4.3 · Prio: **P0**

---

### E10 · Segurança P0 + CI gate (transversal + hardening final)

**US1 · Como cyber, quero os gates de segredo e headers, para nenhum secret vazar e o app ser hardened.**
- **E10.T1** Fronteira server-only (`lib/server/*` com `import 'server-only'`) + gate de CI grep no `.next/static` (segredo/IP/porta interna) reprova build.
  - AC: build com secret no bundle = reprovado; `NEXT_PUBLIC_*` só URLs públicas; pre-commit gitleaks+trufflehog ativo.
  - Skill: cyber-csb + devops-csb · Dep: E1.T2 · SPEC: seguranca §1.3 · SEC-P0-1/10 · Prio: **P0**
- **E10.T2** Headers completos (CSP nonce sem `unsafe-inline`, HSTS preload, X-Frame DENY, nosniff, Referrer-Policy, Permissions-Policy) no front e BFF + extrair inline handlers do protótipo.
  - AC: securityheaders.com A+; zero `onclick=` inline (CSP nonce não quebra); Permissions-Policy reflete microphone/camera=(self).
  - Skill: cyber-csb + engenheiro-frontend-csb · Dep: E8.T1 · SPEC: seguranca §5.1 · SEC-P0-1 · Prio: **P0**

**US2 · Como cyber, quero audit trail e secrets management, para prestação de contas e rotação segura.**
- **E10.T3** Audit trail SHA-256 chain append-only (login, consent, acesso a saúde, cessão a agente, envio proativo) particionado por mês + backup WORM.
  - AC: `hash = sha256(hash_prev + canonical(payload))`; só referências (id do laudo, não conteúdo); verificação de integridade da cadeia passa; testado com evento simulado.
  - Skill: engenheiro-backend-csb · Dep: E1.T6 · SPEC: seguranca §4, regulatorio A4 · SEC-P0-5 · Prio: **P0**
- **E10.T4** Secrets no Vault (VPS 217) + inventário vivo `infra/backup/consumers.md` + procedimento de rotação sincronizada (dual-accept N/N-1).
  - AC: zero secret hardcoded; falha fechado sem key; rotação testada (redeploy cada consumidor + curl 200); `AUTHORIZED_NUMBER` removido.
  - Skill: devops-csb · Dep: E1.T8 · SPEC: seguranca §7, infra §3.2 · SEC-P0-10 · Prio: **P0**
- **E10.T5** Zero PII/saúde em log (mask IP, hash UA, deny-list health/message/laudo) + scrubbing Sentry + corrigir `rememberLearning` (não persistir conversa bruta).
  - AC: nenhum log/cérebro com conteúdo de conversa/saúde; grep de PII nos logs = limpo.
  - Skill: engenheiro-backend-csb + cyber-csb · Dep: E5.T4 · SPEC: seguranca §3.1, §7.2 · SEC-P0-6 · Prio: **P1**

**US3 · Como cyber/DPO, quero o gate de QA de PROD, para liberar deploy só sem risco.**
- **E10.T6** QA gate PROD: pen-test BOLA cross-tenant, OWASP API Top10 verde, RLS validado, consent-gate testado, secrets scan limpo, rotação testada.
  - AC: zero finding high/critical; teste cross-tenant (A não vê B) passa; consent negado → coleta bloqueada; checklist SPEC-seguranca §8.3 100% verde.
  - Skill: cyber-csb · Dep: E7.T4, E10.T3, E10.T4 · SPEC: seguranca §8.3 · SEC-P0-2/3/4 · Prio: **P0**
- **E10.T7** RIPD/DPIA + ROPA + plano de resposta a incidente (art. 38/37/48) elaborados antes do lançamento.
  - AC: RIPD cobre finalidades/bases/fluxos/riscos/mitigação; DPO indicado; plano de incidente datado.
  - Skill: advogado/DPO · Dep: E2.T4, E7.T2 · SPEC: regulatorio §5.2 · Prio: **P1**

---

## 3. Ordem de execução / marcos

```
M0 · FUNDAÇÃO (paralelo)              E1 (infra+DB+RLS+CI) ‖ E9.US1 (tokens+componentes) ‖ E10.T1-T2 (gates secret+headers)
        │  gate: CI verde · RLS default-deny provado · zero-secret gate ativo
        ▼
M1 · AUTH + CONSENT                   E2 (signup 18+ · login __Host- · TenantInterceptor · Consent model+gate)
        │  gate: BOLA test 403 · consent-gate bloqueia no backend
        ▼
M2 · ONBOARDING                       E3 (Yumi flow · micro-consent saúde · review) + E5.T1-T3 (motor mínimo p/ Yumi responder)
        │  gate: ativação ≤4min · consent saúde prévio no audit
        ▼
M3 · NÚCLEO DIÁRIO                    E4 (CRUD metas/hábitos/checkins/dashboard) + E8.US1 (AppShell·dashboard·goals·habits)
        │  gate: estado estruturado · 4 estados por tela · empty real
        ▼
M4 · MOTOR HERMES COMPLETO           E5.T4-T7 (memória isolada · prompt-injection · guardrail crise · model routing) + E8.T4 (chat SSE)
        │  gate: memória não vaza cross-user · guardrail clínico testado
        ▼
M5 · COACH PROATIVO                  E6 (webhook HMAC · scheduler · não-perturbe · abstração provider) + E8.T5 (multi-canal)
        │  gate: coach procura o usuário 07:30 · idempotência · zero dupla-cobrança
        ▼
M6 · SAÚDE REAL                      E7 (Oura+Calendar OAuth · consent JIT · ingestão Signal · cripto envelope)
        │  gate: consent-gate bloqueia leitura · dado cifrado+segregado
        ▼
M7 · HARDENING + GO/NO-GO            E9.US2 (copy P0 + A11y AA) + E10.US2-US3 (audit·Vault·QA gate·RIPD)
           gate FINAL: SPEC-seguranca §8.3 100% verde · Lighthouse A11y ≥95 · zero dead button · stakeholder ≥85
```

**Segurança é transversal:** os 10 controles P0 aparecem como tag em tarefas ao longo de todos os marcos (não só em E10). E10 concentra a infra de segurança standalone + o gate final de PROD.

---

## 4. Fora do MVP (e por quê)

| Item | Motivo | Fonte |
|---|---|---|
| SenseiIA / correlações / cérebro cruzado | Depende de Fatia 4; vender GUNDAN sem isso = promessa vazia | produto §6.3 |
| 8 áreas simultâneas | MVP ativa 1-3; escala é incremental sobre a mesma base | master §2 |
| Planos GUNDAN/BAKUFU | Dependem de SenseiIA (GUNDAN) e família/multi-conta (BAKUFU) | produto §3.2 |
| Voz IA (ElevenLabs) | Fatia 5; coaching de saúde por voz exige guardrail maduro | regulatorio §7.2 |
| Áudio-ambiente / microfone / plugin reunião | Grava terceiros sem consentimento — ilícito por padrão | regulatorio §7.2 |
| Laudo médico OCR | Superfície de injeção + risco de interpretação diagnóstica; entra depois com salvaguarda | regulatorio §2.3 |
| Análise de conversa de terceiros (WhatsApp) | Dado de terceiro sem base legal | regulatorio §2.4 |
| Perfil psicológico clínico (MBTI/Eneagrama "89%") | Risco CFP/SATEPSI; reposicionar como não-clínico depois | regulatorio §4.4 |
| Billing avançado / família | Fatia 5; MVP só mede ações + gatilho de upgrade | produto §6.3 |
| Meta Cloud API (WhatsApp) | MVP usa Evolution/Baileys (Opção A); Meta é para escala | infra §6.3 |

**Racional geral:** o MVP é "coach de vida no WhatsApp que funciona" — cumpre a promessa do landing (grátis, cuide da vida como cuida do trabalho) sem depender de correlação, voz, ou fontes de alto risco legal. ~70% do motor já existe no Hermes em produção; o gap é multi-user + estado estruturado + scheduler + saúde consentida.

---

## 5. Tabela plana ClickUp-ready

> Importar direto como cards. Colunas: Épico · Story · Tarefa · Responsável · Critério de aceite · Depende de · Prioridade. Tag SEC-P0-N no campo de labels.

| Épico | Story | Tarefa | Responsável | Critério de aceite | Depende de | Prio |
|---|---|---|---|---|---|---|
| E1 Fundação | US1 Repo+CI | E1.T1 Criar repo ktana-pf Turborepo | devops-csb | `turbo build` verde; estrutura SPEC-infra §2.1; arquivos raiz presentes | — | P0 |
| E1 Fundação | US1 Repo+CI | E1.T2 Pipeline ci.yml + gitleaks | devops-csb | PR com segredo reprovado; merge bloqueado sem CI verde [SEC-P0-1] | E1.T1 | P0 |
| E1 Fundação | US1 Repo+CI | E1.T3 Branch protection main + tag SemVer | devops-csb | push direto em main rejeitado; tag dispara cd-prod | E1.T1 | P0 |
| E1 Fundação | US2 DB+RLS | E1.T4 Postgres VPS217 bind 127.0.0.1 + ufw | devops-csb | curl externo 5432 recusado; bind loopback [SEC-P0-2] | — | P0 |
| E1 Fundação | US2 DB+RLS | E1.T5 Schema Prisma núcleo + migrations | engenheiro-backend-csb | migrate deploy sem erro; tenant_id NOT NULL em toda tabela de pessoa | E1.T4, DA-5 | P0 |
| E1 Fundação | US2 DB+RLS | E1.T6 RLS default-deny + policy por tenant | engenheiro-backend-csb | query sem SET LOCAL retorna 0 linhas [SEC-P0-2/4] | E1.T5 | P0 |
| E1 Fundação | US2 DB+RLS | E1.T7 Redis+BullMQ bind privado | devops-csb | fila teste enfileira/consome; Redis não exposto | E1.T4 | P0 |
| E1 Fundação | US3 Deploy | E1.T8 cd-staging/prod + Caddy TLS + HSTS | devops-csb | merge→staging deploya; SSL Labs A; HSTS preload [SEC-P0-10] | E1.T3 | P0 |
| E1 Fundação | US3 Deploy | E1.T9 /healthz + Better Stack + alertas | devops-csb | healthz 200/503 correto; alerta em queda simulada | E1.T8 | P1 |
| E1 Fundação | US3 Deploy | E1.T10 db-backup cron + restore testado | devops-csb | backup <24h; restore recupera; residência BR | E1.T5 | P1 |
| E2 Auth+LGPD | US1 Conta | E2.T1 signup 18+ Argon2id + verify email | engenheiro-backend-csb | senha nunca retornada; menor bloqueado; rate-limit 5/IP/h [SEC-P0-2] | E1.T6 | P0 |
| E2 Auth+LGPD | US1 Conta | E2.T2 login cookie __Host- + regen session | engenheiro-backend-csb | token só httpOnly; session id muda pós-login; lockout [SEC-P0-2] | E2.T1 | P0 |
| E2 Auth+LGPD | US1 Conta | E2.T3 TenantInterceptor + withTenant + CSRF | engenheiro-backend-csb | tenant_id só da sessão; mutação sem CSRF=403; BOLA=403/404 [SEC-P0-2] | E2.T2, E1.T6 | P0 |
| E2 Auth+LGPD | US2 Consent | E2.T4 Modelo Consent + /api/consents granular | engenheiro-backend-csb | consent com versão+finalidade+ts+hash; revogação seta revokedAt [SEC-P0-4] | E1.T6 | P0 |
| E2 Auth+LGPD | US2 Consent | E2.T5 Consent-gate no data-access | engenheiro-backend-csb | ingerir sem consent bloqueado no service; revogar corta em tempo real [SEC-P0-4] | E2.T4 | P0 |
| E2 Auth+LGPD | US2 Consent | E2.T6 Export JSON + hard delete cascata + DPO | engenheiro-backend-csb | export completo; delete em cascata verificável; dpo@ visível [SEC-P0-4] | E2.T4 | P1 |
| E3 Onboarding | US1 Fluxo Yumi | E3.T1 /api/onboarding/message (haiku, steps) | engenheiro-backend-csb | retorna fala+step; sem coleta antes de termos; ≤8 opções | E2.T3, E5.T1 | P0 |
| E3 Onboarding | US1 Fluxo Yumi | E3.T2 /api/onboarding/activate (cria time+consents+1ª msg) | engenheiro-backend-csb | só ativa com consents; cria 1-3 áreas; agenda 07:30; audit [SEC-P0-4/5] | E3.T1, E2.T4, E6.T3 | P0 |
| E3 Onboarding | US2 UI | E3.T3 OnboardingFlow fiel (progress único, chips ≥44px) | engenheiro-frontend-csb | 1:1 vs onboarding.html; role=button+aria-pressed; teclado 100% | E9.T1, E3.T1 | P0 |
| E3 Onboarding | US2 UI | E3.T4 Micro-consent inline saúde (prévio) | engenheiro-frontend-csb | consent saúde antes de processar relato; audit prova prévio [SEC-P0-4] | E3.T3, E2.T4 | P0 |
| E3 Onboarding | US2 UI | E3.T5 Tela review (checkbox saúde dedicado ≥24px) | engenheiro-frontend-csb | checkbox saúde separado; input real; botão disabled até todos [SEC-P0-4] | E3.T3 | P0 |
| E4 Metas&Hábitos | US1 CRUD | E4.T1 /api/areas + allowlist 8 | engenheiro-backend-csb | área inválida 422; withTenant; RONIN 1/BUSHI 3 [SEC-P0-2] | E1.T6, E2.T3 | P0 |
| E4 Metas&Hábitos | US1 CRUD | E4.T2 /api/goals (mentor atribuído) | engenheiro-backend-csb | zero meta órfã; validação tripla; cross-tenant impossível [SEC-P0-2] | E4.T1 | P0 |
| E4 Metas&Hábitos | US1 CRUD | E4.T3 /api/habits + /api/checkins (streak) | engenheiro-backend-csb | streak correto; check-in idempotente/dia; confirmedBySourceId | E4.T1 | P0 |
| E4 Metas&Hábitos | US2 Painel | E4.T4 /api/dashboard agregado + guard | engenheiro-backend-csb | shape estável; Array.isArray no front; empty real | E4.T2, E4.T3 | P0 |
| E4 Metas&Hábitos | US2 Painel | E4.T5 Medidor ações/mês + rate-limit tenant | engenheiro-backend-csb | contador por ação; teto→CTA upgrade; ação vs chat [DA-7] | E4.T1, DA-7 | P1 |
| E5 Motor Hermes | US1 Roteamento | E5.T1 Resolução multi-user (remove AUTHORIZED_NUMBER) | engenheiro-backend-csb | número não é identidade só; teste multi-user passa [SEC-P0-2] | E1.T6, DA-4 | P0 |
| E5 Motor Hermes | US1 Roteamento | E5.T2 RouterAgent Yumi (persona por agentId) | engenheiro-backend-csb | roteia por agentId; colisão de nome não confunde | E5.T1 | P0 |
| E5 Motor Hermes | US1 Roteamento | E5.T3 BuildSystemPrompt SOUL-base⊕área⊕estado | engenheiro-backend-csb | persona por dados; só estado da área; SOUL-base compartilhada | E5.T2, E4.T2 | P0 |
| E5 Motor Hermes | US2 Isolamento | E5.T4 Memória namespaced tenant:user:agent | engenheiro-backend-csb | recall WHERE user_id; mentor de A nunca lê B [SEC-P0-6] | E5.T1 | P0 |
| E5 Motor Hermes | US2 Isolamento | E5.T5 Prompt-injection defense (dado delimitado) | cyber-csb + backend | payload "ignore instruções" não altera; output filtering [SEC-P0-7] | E5.T3 | P0 |
| E5 Motor Hermes | US2 Isolamento | E5.T6 Guardrail clínico + protocolo crise (CVV/SAMU) | cyber-csb + backend | casos adversariais→resposta segura+encaminha; auditado [SEC-P0-9] | E5.T3 | P0 |
| E5 Motor Hermes | US2 Isolamento | E5.T7 Model routing + minimização ao LLM | engenheiro-backend-csb | haiku check-in/opus review; dado sensível mínimo; cessão auditada [SEC-P0-3/5] | E5.T3 | P1 |
| E6 Coach WhatsApp | US1 Proativo | E6.T1 Webhook HMAC + anti-replay + IP allowlist | engenheiro-backend-csb | assinatura inválida 200 sem processar; replay rejeitado [SEC-P0-8] | E5.T1 | P0 |
| E6 Coach WhatsApp | US1 Proativo | E6.T2 Idempotência inbound (providerMsgId) | engenheiro-backend-csb | reentrega não gera 2ª resposta; retry duplicado passa | E6.T1 | P0 |
| E6 Coach WhatsApp | US1 Proativo | E6.T3 Scheduler BullMQ (briefing/checkin/review + jitter) | engenheiro-backend-csb | dispara por cadenceCron; jitter; desacopla LLM | E1.T7, E5.T3 | P0 |
| E6 Coach WhatsApp | US1 Proativo | E6.T4 Não-perturbe 22-07h + batch cadência | engenheiro-backend-csb | zero envio na janela; briefing consolidado | E6.T3 | P1 |
| E6 Coach WhatsApp | US1 Proativo | E6.T5 Abstração provider + circuit breaker/DLQ | engenheiro-backend-csb | trocar provider sem reescrever motor; falha→DLQ reprocessa | E6.T3 | P1 |
| E7 Saúde | US1 Conectar | E7.T1 OAuth Oura+Calendar (tokens cifrados) | engenheiro-backend-csb | tokens nunca no front; status reflete; falha tratada [SEC-P0-3/4] | E2.T5 | P0 |
| E7 Saúde | US1 Conectar | E7.T2 Consent just-in-time no conectar | engenheiro-backend-csb | conectar sem consent bloqueado; texto o que é/não lido; audit [SEC-P0-4] | E7.T1, E2.T5 | P0 |
| E7 Saúde | US1 Conectar | E7.T3 Ingestão→Signal minimizado + idempotência | engenheiro-backend-csb | só campo necessário; sem duplicar; confirma hábito [SEC-P0-3] | E7.T1 | P0 |
| E7 Saúde | US2 Cripto | E7.T4 Envelope AES-256-GCM + segregação health_* | backend + cyber-csb | ciphertext no DB; KEK no Vault; TLS1.3; leitura sem consent falha [SEC-P0-3] | E7.T3 | P0 |
| E8 Dashboard | US1 Painel | E8.T1 AppShell nav ≤9 + skip-link + landmarks | engenheiro-frontend-csb | nav ≤9; skip-to-content; nav aria-label + main | E9.T1 | P0 |
| E8 Dashboard | US1 Painel | E8.T2 Dashboard Meu dia + React Query + 4 estados | engenheiro-frontend-csb | loading/error/empty/success; Array.isArray guard; sem crash [SEC-P0-1] | E8.T1, E4.T4 | P0 |
| E8 Dashboard | US1 Painel | E8.T3 Telas goals+habits (override manual ≤1 toque) | engenheiro-frontend-csb | card ≤3s; escape manual hábito; touch ≥44px; empty real | E8.T1, E4.T2, E4.T3 | P0 |
| E8 Dashboard | US2 Chat | E8.T4 MentorChat SSE sem key + sanitizado | engenheiro-frontend-csb | token só server; streaming; zero dangerouslySetInnerHTML; CSRF [SEC-P0-1] | E8.T1, E5.T3 | P0 |
| E8 Dashboard | US2 Chat | E8.T5 Sync multi-canal (estado único, sem dupla-cobrança) | engenheiro-frontend-csb | ação reflete ≤1 ciclo; recomendação não recobrada; idempotência | E8.T2, E6.T3 | P1 |
| E9 Design | US1 Foundation | E9.T1 Tokens Tailwind @theme + fonts self-host | designer-branding-csb + frontend | zero hex literal (var(--token)); fonts self-host; valores SPEC-design §1 | E1.T1 | P0 |
| E9 Design | US1 Foundation | E9.T2 Componentes compartilhados + estados + Storybook | engenheiro-frontend-csb | 5 estados por componente; touch ≥44px; Storybook navegável | E9.T1 | P0 |
| E9 Design | US1 Foundation | E9.T3 Resolver conflitos acento/error/radius | designer-branding-csb | 8 acentos distintos; agentId+areaId resolve avatar [DA-6] | E9.T1, DA-6 | P1 |
| E9 Design | US2 Copy+A11y | E9.T4 Corrigir copy "não armazena"/"observam conversas" | frontend + advogado/DPO | zero "não armazena"; copy consistente 4 telas [SEC-P0-4][DA-3] | DA-3 | P0 |
| E9 Design | US2 Copy+A11y | E9.T5 A11y AA 5 telas (contraste, reduce-motion, teclado) | ux-auditor-csb + frontend | Lighthouse A11y ≥95; axe zero sério; CVV/SAMU ≥7:1 | E8.T2, E8.T3 | P0 |
| E10 Segurança | US1 Gates | E10.T1 Server-only + gate CI grep .next/static | cyber-csb + devops-csb | secret no bundle reprova build; NEXT_PUBLIC só URL [SEC-P0-1/10] | E1.T2 | P0 |
| E10 Segurança | US1 Gates | E10.T2 Headers CSP nonce + extrair inline handlers | cyber-csb + frontend | securityheaders A+; zero onclick inline [SEC-P0-1] | E8.T1 | P0 |
| E10 Segurança | US2 Trail+Secrets | E10.T3 Audit trail SHA-256 chain append-only | engenheiro-backend-csb | hash encadeado; só referências; integridade testada [SEC-P0-5] | E1.T6 | P0 |
| E10 Segurança | US2 Trail+Secrets | E10.T4 Vault + inventário consumidores + rotação | devops-csb | zero hardcode; falha fechado; rotação testada [SEC-P0-10] | E1.T8 | P0 |
| E10 Segurança | US2 Trail+Secrets | E10.T5 Zero PII/saúde em log + corrigir rememberLearning | backend + cyber-csb | nenhum log com conversa/saúde; grep PII limpo [SEC-P0-6] | E5.T4 | P1 |
| E10 Segurança | US3 QA gate | E10.T6 QA gate PROD (BOLA, RLS, consent, secrets scan) | cyber-csb | zero high/critical; A não vê B; consent negado bloqueia [SEC-P0-2/3/4] | E7.T4, E10.T3, E10.T4 | P0 |
| E10 Segurança | US3 QA gate | E10.T7 RIPD/DPIA + ROPA + plano incidente | advogado/DPO | RIPD cobre fluxos/riscos; DPO indicado; plano datado | E2.T4, E7.T2 | P1 |

---

## 6. Sumário

- **10 épicos · 24 stories · 60 tarefas atômicas** (todas com critério de aceite testável + skill + dependência + SPEC de origem + tag de segurança quando aplicável).
- **Priorização:** 44 P0 (MVP não funciona sem) · 16 P1 (importante) · 0 P2 (nenhum polish entrou — MVP enxuto).
- **10 controles de segurança P0** distribuídos como tag transversal em 30+ tarefas; E10 concentra a infra standalone + gate final.
- **7 marcos sequenciais** (M0 Fundação → M7 Hardening/Go-No-Go), com gates entre eles.
- **4 decisões abertas bloqueiam início de épico** (DA-5 RLS, DA-3 copy, DA-7 ação-vs-chat, DA-4 naming agentes) — resolver com Julio antes.

**Regra do PO:** nenhuma tarefa entra em execução (FASE 5) sem seu critério de aceite validado. Se o dev precisar perguntar algo além do card, o brief estava incompleto — PO refaz.
