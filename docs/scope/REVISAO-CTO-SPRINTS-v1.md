# REVISÃO CTO + PLANO DE SPRINTS · KTANA PF "Seu time de vida" · v1

> **Autor:** CTO (arquitetura · escala · segurança · orquestração de agentes). Aplicada senioridade fintech ao produto KTANA PF (SaaS multi-tenant de mentoria de vida por IA — viés fintech do nome ignorado, rigor de multi-tenant/dado-sensível/custo mantido).
> **Data:** 2026-07-05
> **Fase GSD:** gate FASE 3→4 (revisão técnica do breakdown antes de montar board de execução).
> **Fontes lidas na íntegra (anti-alucinação · `arquivo:§`):** Discovery v1, SPEC-MASTER v1 + 9 seções (`SPEC-{arquitetura,backend,infra,frontend,produto,regulatorio-saude,seguranca,ux-jornada,design-system}-v1.md`), BREAKDOWN-MVP v1 (10 épicos/60 tarefas), REGRAS-DE-NEGOCIO v1 (95 RN), e o estado real do repo `github.com/ktanadev/ktana-pf` (`git log`: 1 commit scaffold).
> **Regra:** cada finding cita a fonte. Onde há conflito entre SPECs, é reportado — não resolvido por invenção.

---

## 0. VEREDICTO EXECUTIVO

**GO CONDICIONAL.** O projeto é **viável, coerente e — no recorte MVP — corretamente right-sized**. O motor já existe (~70% do coach Hermes roda em produção; o MVP é evolução incremental, não green-field — `SPEC-backend §0`). O escopo do MVP foi disciplinado com acerto (SenseiIA, voz, áudio-ambiente, laudo-OCR, GUNDAN/BAKUFU corretamente FORA — `SPEC-MASTER §2`). A rastreabilidade RN↔tarefa é sólida (95 RN → 60 tarefas, cada uma com AC testável).

**Mas o GO exige 6 pré-condições** (§4) — nenhuma delas técnica-bloqueante, todas de decisão/sequência. As mais graves: (1) a decisão **DA-5 (RLS shared vs schema-per-tenant) está genuinamente contraditória entre as SPECs**, não apenas "aberta", e toca ~10 tarefas de fundação/segurança; (2) o **scaffold do repo diverge da estrutura que as SPECs exigem**; (3) há uma **dependência para-trás E3.T2→E6.T3 (M2 depende de M5)** que quebra a ordem dos marcos; (4) **RIPD/DPIA e backup+restore estão sequenciados DEPOIS do processamento de dado de saúde** — inversão de risco legal.

**Número de sprints:** **8 sprints de 2 semanas ≈ 16 semanas (~4 meses)** com o time assumido (1-2 back + 1 front + apoio devops/cyber/DPO). Os esforços-ref das SPECs (~6-8,5 sem-eng back + ~19-25 dias-eng front) **cobrem só o build de aplicação** — não incluem hardening transversal (E10), foundation de design (E9), OAuth de saúde (E7), RIPD/DPIA e o gate de QA de PROD. Somados, dão os 8 sprints.

---

## 1. REAVALIAÇÃO TÉCNICA CRÍTICA

### 1.1 O que está SÓLIDO (não mexer)

- **Fatia MVP bem escolhida** — "coach de vida no WhatsApp que funciona" entrega a promessa do landing sem depender de wearable-complexo/correlação/voz (`SPEC-produto §6.2`). Loop de retenção correto (hábito diário WhatsApp).
- **Evolução incremental do Hermes** — os 3 gaps (multi-user, estado estruturado, scheduler proativo) são conhecidos e sem bloqueador técnico (`SPEC-backend §0, §3.5`). Herança dos 3 acertos do webhook atual (anti-spoof, "sempre 200", zero-secret) é correta (`SPEC-arq §2.5`).
- **Orquestração custom > Letta como núcleo** — decisão certa: roteamento/persona/custo/RLS-nas-tools ficam no nosso código; Letta opcional só como memory backend depois (`SPEC-backend §3.4`, `SPEC-arq §2.4`).
- **`agent_id` UUID resolve colisões de nome** (Takeshi/Mika/Sora repetem entre áreas) — chave estável, nome é label (`RN-021`, `SPEC-arq §2.3`).
- **10 controles de segurança P0** distribuídos como tag transversal, não concentrados no fim (`SPEC-MASTER §4`, `BREAKDOWN §3` nota "segurança é transversal") — maduro.
- **Enquadramento regulatório** — "não é SaMD/ato médico se o claim for disciplinado" com guardrail server-side enforced (não confiar no prompt) é o desenho correto (`SPEC-regulatorio §0, A5`).

### 1.2 INCOERÊNCIAS / GAPS entre Discovery ↔ SPEC ↔ Breakdown ↔ RN

| # | Incoerência | Evidência | Severidade | Ação |
|---|---|---|---|---|
| **G1** | **DA-5 não é "aberta" — é contraditória entre SPECs.** SPEC-backend §1.1, SPEC-arq §4.4 e o Breakdown assumem **RLS shared-schema por `tenant_id`** (E1.T5/T6, E2.T3, E5.T4, E10.T6 são escritas para RLS). SPEC-infra §0/§5 e SPEC-regulatorio §5.3 dizem **"schema separado por tenant"** (herdado do PJ). Os diagramas da SPEC-infra mostram "schema/tenant". | `SPEC-backend §1.1` vs `SPEC-infra §0,§5` vs `SPEC-regulatorio §5.3` | 🔴 Alta | Decidir **antes de E1.T5**. Recomendação técnica firme: **RLS shared-schema** (B2C alto volume; schema-per-tenant não escala p/ milhares de contas). Breakdown diz que DA-5 bloqueia só E1.US2 — **subestimado: bloqueia ~10 tarefas** (toda a cadeia RLS). |
| **G2** | **3 convenções divergentes de isolamento no código.** GUC `app.current_tenant` (backend/breakdown E1.T6) vs `app.tenant_id` (SPEC-arq §4.2) vs `app.user_id` com policy `USING(user_id=…)` (SPEC-seguranca §2.1). E a **chave** oscila entre `tenant_id` e `user_id`. | `E1.T6` vs `SPEC-arq §4.2` vs `SPEC-seguranca §2.1` | 🟠 Média | 1 ADR fixando **`tenant_id` como chave + `app.current_tenant` como GUC** (tenant=user 1:1 no MVP, `RN-076`) antes de E1.T6, senão os testes RLS divergem. |
| **G3** | **Scaffold do repo diverge da estrutura das SPECs.** `ktana-pf` tem `apps/{web,api}` + `packages/{config,shared-types,ui}`. Faltam **`apps/workers`** (scheduler BullMQ — peça central do produto proativo), **`packages/db`** (Prisma) e **`packages/hermes`** (SOUL). AC de E1.T1 diz "estrutura bate com SPEC-infra §2.1" → **hoje FALHA**. | `git log ktana-pf` (1 commit); `SPEC-infra §2.1`; `SPEC-arq §8` | 🟠 Média | Adicionar os 3 no Sprint 1. Sem `apps/workers` não há scheduler (E6). |
| **G4** | **Dependência para-trás E3.T2 → E6.T3 (M2 depende de M5).** E3.T2 (activate, M2) tem AC "agenda 1º check-in 07:30" e "dispara 1ª msg WhatsApp" — mas o scheduler (E6.T3) e o webhook/sender (E6.T1) só existem em **M5**. | `BREAKDOWN E3.T2 Dep: …E6.T3`; marcos M2 vs M5 | 🔴 Alta | **Split E3.T2:** em M2 cria time+consents+audit+**agenda persistida (pending)**; a *disparo real* do 1º check-in wire quando E6 chega (M5). RN-092/RN-095 (ativação = recebeu E respondeu) só são **testáveis em M5** — assumir isso. |
| **G5** | **RIPD/DPIA (E10.T7) e backup+restore (E1.T10) sequenciados DEPOIS do dado de saúde (M6/M7).** Legalmente, RIPD de dado sensível em larga escala deve existir **antes** do tratamento (`SPEC-regulatorio §5.2`, art. 38). Backup+restore testado deve existir antes de persistir saúde real (M6). | `BREAKDOWN §3` (E10.T7 em M7, E7 em M6); `SPEC-regulatorio §5.2` | 🔴 Alta | Mover **início do RIPD/DPIA para Sprint 2** (rascunho) e **fechá-lo antes de M6**. Elevar E1.T10 (backup+restore) a **P0 antes de M6**. |
| **G6** | **`rememberLearning` (persiste conversa bruta no cérebro) é vazamento ativo herdado — mas o fix (E10.T5) é P1 no fim.** Em multi-user, persistir "Julio disse…" sem escopo é dado sensível vazado + recall global cross-tenant. | `SPEC-seguranca §7.2`; `SPEC-backend §3.1`; `E10.T5 Prio: P1` | 🟠 Média | Elevar E10.T5 a **P0 antes de M4** (quando o motor vira multi-user). Anda junto de E5.T4 (memória namespaced). |
| **G7** | **Instrumentação de custo LLM é critério de aceite sem tarefa.** SPEC-arq §7 e §10 exigem "custo por (tenant,agent,model) instrumentado" e alerta por teto — **não existe tarefa** no breakdown. Idem **prompt-caching do SOUL** (maior alavanca de custo, `SPEC-arq §7`) só implícito em E5.T7. | `SPEC-arq §7,§10` vs `BREAKDOWN` (sem tarefa) | 🟠 Média | Adicionar **tarefa de instrumentação de custo + budget alert** (E5 ou E10) e explicitar **prompt-caching** em E5.T7. Custo é o risco de negócio nº1 (`SPEC-produto §5.4`). |
| **G8** | **Sem tarefa de teste de capacidade/carga.** Produto é proativo: N tenants × cadência → pico às 07:30. E6.T3 tem jitter, mas não há tarefa que **prove** que o scheduler não estoura Evolution/Anthropic no pico nem que a fila drena. | `SPEC-arq §5.4, §7`; `SPEC-infra §6` | 🟡 Baixa (MVP N baixo) | Adicionar teste de capacidade leve no gate de M5 (simular 100-500 tenants no slot 07:30). |
| **G9** | **Topologia da SPEC-infra ainda mostra Letta como "motor Hermes" central** — contradiz a correção de SPEC-backend §3.1 (o coach NÃO usa Letta hoje). Risco de devops provisionar Letta à toa no MVP. | `SPEC-infra §1.1 diagrama` vs `SPEC-backend §3.1` | 🟡 Baixa | ADR: **não provisionar Letta no MVP**; economiza recurso da VPS 217. |
| **G10** | **Copy "Apple Watch confirmou 22min" (protótipo) vs fonte real do MVP = Oura + Calendar.** Apple Health não tem API cloud (exige app iOS companion — `SPEC-arq §3.2`, Fatia 3). O MVP confirma hábito por **Oura**, não Apple Watch. | `dashboard.html:392` vs `RN-063`, `SPEC-arq §3.2` | 🟡 Baixa | Copy do dashboard deve refletir a fonte real conectada (não hardcodar "Apple Watch"). Entra em E9.T4 (copy). |

### 1.3 Riscos técnicos subestimados + ajustes

| Risco | Onde subestimado | Ajuste recomendado |
|---|---|---|
| **Custo LLM proativo** (N × mentores × check-ins) | Tratado como P1/critério de aceite (G7) | Instrumentar custo/tenant desde o dia 1 (tarefa nova); model routing (haiku check-in / opus review) + **prompt-caching do SOUL** (SOUL_base/role são o maior bloco de tokens e são constantes) + batch de cadência + "não perturbe". É o **risco de negócio nº1** (`SPEC-produto §5.4`). |
| **VPS 217 single point of failure** (api+DB+Redis+Evolution juntos) | SPEC-infra §6.5 reconhece mas não aciona | RTO 4h/RPO 24h com backup diário cifrado BR **+ 1 restore testado antes de M6** (elevar E1.T10 a P0). Separar Postgres em VPS dedicada fica p/ Fatia 4-5. |
| **WhatsApp Baileys/Evolution frágil em escala** (bans, QR) | Aceito p/ MVP (Opção A) | OK p/ MVP N baixo; **abstração de provider (E6.T5) deve entrar no MVP mesmo sendo P1** para trocar p/ Meta Cloud API sem reescrever o motor. Não subir aquisição paga antes da migração. |
| **Prompt-injection via OCR/laudo** | Laudo está FORA do MVP (bom), mas E5.T5 (defesa) é P0 e correto | Manter E5.T5 P0; no MVP a superfície é a mensagem do usuário/Oura — ainda assim rotular dado como bloco delimitado. |
| **Guardrail clínico + protocolo de crise** (CVV/SAMU) | Bem especificado (E5.T6 P0) | Manter P0. Exigir teste adversarial real no gate (diagnóstico/prescrição/ideação suicida → resposta segura) — é condição de PROD, não nice-to-have. |

### 1.4 Over / Under-engineered para o MVP

**Over-engineered (cuidar para não inflar):**
- **Narrativa "32 agentes"** — no MVP só 1-3 áreas ativas (`RN-017`), logo ~4-12 agentes reais e especialistas quase não usados. Não construir os 24 especialistas nem config de especialista rica no MVP; modelar `Specialist` no schema (barato) e deixar o comportamento p/ Fatia 2.
- **Schema completo SenseiIA** (`Correlation/Insight/Person/Session/psychology_profile`) — **modelar** (mesma RLS, barato) mas **não construir** motor no MVP. O breakdown já faz isso corretamente; só garantir que ninguém "adiante" a Fatia 4.
- **Audit chain com WORM/Object-Lock 5 anos** — SHA-256 chain append-only é P0 e suficiente p/ MVP; WORM físico pode ser Fatia 2 (não bloquear PROD por falta de object-lock).

**Under-engineered (falta reforçar):**
- **RIPD/DPIA e backup+restore no fim** (G5) — inverter: são pré-condição de tratar saúde.
- **Instrumentação de custo LLM** ausente como tarefa (G7).
- **`apps/workers` ausente do scaffold** (G3) — o produto É proativo; sem worker não há produto.
- **Fix do `rememberLearning`/recall global** como P1 (G6) — é vazamento ativo, deve preceder multi-user.

---

## 2. PLANO DE SPRINTS (8 sprints × 2 semanas)

**Capacidade assumida:** 1-2 eng backend (chamo B1/B2) · 1 eng frontend (F1) · apoio devops (D) · apoio cyber (C) · DPO/jurídico (J) part-time. Front pode iniciar foundation (E9.US1) em paralelo desde o Sprint 1 (não depende de API).

**Regra dos marcos:** fundação/segurança primeiro (M0) → auth (M1) → onboarding (M2) → núcleo (M3) → motor (M4) → whatsapp (M5) → saúde (M6) → hardening (M7). Tarefas bloqueadas por decisão aberta **não entram** até a decisão cair.

### 2.1 Tabela de sprints

| Sprint | Marco | Objetivo (1 frase) | Épicos/Tarefas | Dependências resolvidas | Entregável demonstrável | Riscos |
|---|---|---|---|---|---|---|
| **S1** | M0 | Fundação técnica e gates de segurança de pé, com estrutura de repo correta. | E1.T1(corrigir scaffold: +`apps/workers`,`packages/db`,`packages/hermes`), E1.T2 (CI+gitleaks), E1.T3 (branch protection), E1.T4 (Postgres bind privado+ufw), E1.T7 (Redis+BullMQ), E1.T8 (deploy+Caddy+HSTS); **E9.T1** (tokens) + **E9.T2** (componentes) em paralelo (F1); **E10.T1** (server-only+gate .next/static) + **E10.T2** (headers CSP). **ADR G1+G2+G9.** | **DA-5 (RLS)** resolvida no início do sprint; scaffold divergente corrigido | CI verde com gate de secret reprovando build; Postgres inacessível externamente; front foundation navegável (Storybook); headers A+ | Se DA-5 não cair no dia 1, E1.T5/T6 escorregam p/ S2 |
| **S2** | M0→M1 | DB multi-tenant com RLS provada + conta segura + consentimento como gate. | E1.T5 (schema Prisma), E1.T6 (RLS default-deny), E2.T1 (signup 18+ Argon2id), E2.T2 (login `__Host-`), E2.T3 (TenantInterceptor+CSRF+BOLA), E2.T4 (Consent model), E2.T5 (consent-gate backend); **iniciar RIPD/DPIA rascunho (J)** [antecipa G5]; F1: telas auth (F1 front). | DA-5, G1, G2 | Teste BOLA (A não vê B) = 403/404; query sem `SET LOCAL` → 0 linhas; revogar consent corta ingestão | RLS mal-configurada = base de todo o resto; exigir teste automatizado no gate |
| **S3** | M2 | Usuário monta seu time conversando com a Yumi em ≤4min. | E5.T1 (multi-user, remove AUTHORIZED_NUMBER), E5.T2 (RouterAgent), E5.T3 (BuildSystemPrompt); E3.T1 (onboarding message), **E3.T2-split** (cria time+consents+audit+agenda *pending*), E3.T3 (OnboardingFlow UI), E3.T4 (micro-consent saúde), E3.T5 (review). **DA-4 default "fábrica"** (de-escalada). | G4 (via split E3.T2); DA-4 defaultada | Onboarding ≤4min cria 1-3 áreas + mentores + consents; audit prova consent de saúde prévio | E3.T2 NÃO dispara WhatsApp ainda (chega em S6); demo termina em "time criado + agendado" |
| **S4** | M3 | Plano de vida como estado estruturado + painel-espelho "Meu dia". | E4.T1 (areas+allowlist), E4.T2 (goals+mentorId), E4.T3 (habits+checkins), E4.T4 (dashboard API); E8.T1 (AppShell), E8.T2 (dashboard 4 estados), E8.T3 (goals+habits UI). | E2.T3, E3.T2 | CRUD com empty-state real (sem dado falso); dashboard consome API real; card comunica o quê/quem em ≤3s | Guard `Array.isArray` obrigatório (bug do admin); zero dado hardcoded |
| **S5** | M4 | Motor Hermes seguro: memória isolada, guardrail clínico, chat in-app. | E5.T4 (memória namespaced), **E10.T5→P0** (zero PII/saúde em log + fix rememberLearning) [G6], E5.T5 (prompt-injection C+B), E5.T6 (guardrail crise CVV/SAMU C+B), E5.T7 (model routing + **prompt-caching SOUL** + **instrumentação de custo** [G7]), E8.T4 (MentorChat SSE). | G6, G7 | Mentor de A nunca lê contexto de B (teste); guardrail bloqueia diagnóstico/prescrição/ideação em teste adversarial; custo/tenant instrumentado | Cyber-heavy; guardrail é condição de PROD, não polish |
| **S6** | M5 | O coach que te procura: proativo por WhatsApp com idempotência. | E6.T1 (webhook HMAC+anti-replay), E6.T2 (idempotência inbound), E6.T3 (scheduler BullMQ + **wire do 1º check-in de E3.T2**), E6.T4 (não-perturbe+batch), E6.T5 (**abstração provider** — subir mesmo sendo P1), E8.T5 (sync multi-canal); **teste de capacidade leve** [G8]. | G4 (fecha o split), G8 | Coach envia briefing 07:30 real; replay rejeitado; ação no WhatsApp reflete no web sem dupla-cobrança; ativação (RN-095) enfim testável | Pico 07:30 (jitter); ban Baileys se N subir — não escalar aquisição |
| **S7** | M6 | Saúde real conectada e cifrada, confirmando hábito por fonte. | E7.T1 (OAuth Oura+Calendar), E7.T2 (consent JIT), E7.T3 (ingestão→Signal minimizado), E7.T4 (envelope AES-256-GCM+segregação `health_*`); **fechar RIPD/DPIA (J)** [G5]; **E1.T10 backup+restore testado→P0** [G5]. | G5 (RIPD+backup antes de saúde) | Conectar sem consent = bloqueado; dado de saúde ciphertext no DB, KEK no Vault; hábito confirmado por Signal Oura | Copy "Apple Watch" → refletir Oura real [G10]; art.11 exige tudo cifrado+segregado |
| **S8** | M7 | Hardening final + gate Go/No-Go de produção. | E9.T4 (copy P0: remover "não armazena"/"observam conversas" [DA-3]), E9.T5 (A11y AA Lighthouse≥95 CVV/SAMU≥7:1), E10.T3 (audit SHA-256 chain), E10.T4 (Vault+rotação+inventário consumidores), E10.T6 (QA gate PROD: BOLA/OWASP/RLS/consent/secrets), E1.T9 (healthz+alertas); E4.T5 (medidor ações — se DA-7 caiu). | DA-3, DA-7 (opcional) | `SPEC-seguranca §8.3` 100% verde; zero high/critical; zero dead button; stakeholder ≥85 | Gate duro: sem RIPD+audit+A11y+cross-tenant limpo NÃO libera PROD |

### 2.2 Tarefas BLOQUEADAS por decisão aberta (não entram em sprint até resolver)

| Decisão | Tarefas bloqueadas | Recomendação p/ desbloquear rápido |
|---|---|---|
| **DA-5** · RLS shared vs schema-per-tenant | E1.T5, E1.T6 (e por herança E2.T3, E4.*, E5.T4, E10.T6) | **Resolver antes de S1 encerrar.** Técnica: RLS shared-schema. É a decisão mais cara se atrasar — trava toda a fundação (G1). |
| **DA-3** · Copy "não armazena dados" | E7 (health), E9.T4 (copy) | **Trivial** — decidir a política real de dados com DPO (armazena, consentido, cifrado, BR). Resolver em S2 (junto do RIPD). |
| **DA-4** · Naming agentes (fábrica vs usuário) | E5.T1/T2/T3 (persona), E3 (Yumi propõe), E9.T3 (avatar) | **De-escalar:** default "nomes de fábrica", usuário renomeia pós-MVP. Não afeta `agent_id` (`RN-026`). Não deve gatilhar sprint. |
| **DA-7** · "ação vs chat" (unidade de cobrança) | E4.T5 (medidor, P1) | **De-escalar:** MVP com **soft-cap + observação** (medir consumo real antes de cravar fronteira). Bloqueia só 1 tarefa P1. |

**Leitura:** só **DA-5 é bloqueador de caminho crítico**. DA-3 é resolução de 1 tarde. DA-4 e DA-7 devem ser **de-escaladas de "bloqueador" para "default + decidir depois"** — hoje o breakdown as trata como bloqueadoras de épico, o que é excessivo.

---

## 3. AJUSTES RECOMENDADOS AO BOARD (objetivo, sem inventar)

**Adicionar (tarefas ausentes rastreáveis a critério de aceite de SPEC):**
1. **`apps/workers` + `packages/db` + `packages/hermes`** no scaffold (fecha AC de E1.T1 — `SPEC-infra §2.1`). [G3]
2. **Tarefa: instrumentação de custo LLM por (tenant,agent,model) + budget alert** (E5 ou E10) — hoje é só critério de aceite sem tarefa (`SPEC-arq §7,§10`). [G7]
3. **Tarefa/AC explícita: prompt-caching de SOUL_base/SOUL_role** em E5.T7 (maior alavanca de custo). [G7]
4. **Tarefa: teste de capacidade do scheduler** no gate de M5 (pico 07:30, drenagem de fila, rate-limit Evolution). [G8]
5. **ADR único** reconciliando GUC/chave RLS (`app.current_tenant` + `tenant_id`) + não-provisionar-Letta-no-MVP. [G2, G9]

**Reordenar/re-priorizar:**
6. **E10.T7 (RIPD/DPIA):** rascunho em S2, fechar antes de M6 — não deixar em M7 (art. 38, `SPEC-regulatorio §5.2`). [G5]
7. **E1.T10 (backup+restore testado): P1→P0** antes de M6 (dado de saúde). [G5]
8. **E10.T5 (zero PII/saúde em log + fix rememberLearning): P1→P0** antes de M4 (multi-user). [G6]
9. **E6.T5 (abstração de provider WhatsApp): manter no MVP** apesar de P1 (troca Evolution→Meta sem reescrever motor).
10. **Split E3.T2** em "cria time+consents+audit+agenda pending" (M2) e "dispara 1º check-in" (M5). [G4]

**Remover/conter (evitar inflar o MVP):**
11. Não construir os 24 especialistas nem config rica de especialista (só modelar). [§1.4]
12. Não antecipar SenseiIA (schema modelado, motor Fatia 4).
13. WORM/Object-Lock do audit pode ser Fatia 2 (não bloquear PROD).

**De-escalar de bloqueador:** DA-4 (default fábrica) e DA-7 (soft-cap) — §2.2.

---

## 4. GO / NO-GO TÉCNICO + PRÉ-CONDIÇÕES

**Veredicto: GO CONDICIONAL para iniciar o desenvolvimento (Sprint 1).**

O produto é tecnicamente construível, o motor existe, o escopo é disciplinado e a rastreabilidade é sólida. Não há bloqueador técnico intransponível. As condições abaixo são de **decisão e sequência**, resolvíveis antes/durante o Sprint 1:

**Pré-condições para o Sprint 1 arrancar:**
1. ✅ **Resolver DA-5** (RLS shared-schema recomendado) — sem isso a fundação (E1.T5/T6) não começa. [G1]
2. ✅ **ADR de reconciliação** RLS GUC/chave + Letta-fora-do-MVP publicado. [G2, G9]
3. ✅ **Corrigir scaffold** do `ktana-pf` (+workers/db/hermes) — AC de E1.T1. [G3]

**Pré-condições para não travar sprints seguintes:**
4. ✅ **DA-3 resolvida em S2** (política de dados real + copy) junto do rascunho RIPD. [G5]
5. ✅ **DA-4 e DA-7 de-escaladas** para default (fábrica / soft-cap) — não gatilham sprint. [§2.2]
6. ✅ **RIPD/DPIA e backup+restore fechados ANTES de M6** (dado de saúde); guardrail clínico + teste de crise como gate de PROD (M7). [G5, §1.3]

**NO-GO se:** DA-5 permanecer indefinida (fundação não parte); ou processar dado de saúde real (M6) sem RIPD + backup testado + consent-gate provado + cripto envelope + guardrail clínico testado — nesse caso o produto assume risco LGPD art. 11 e regulatório de saúde inaceitável.

**Confiança na estimativa:** média-alta. Os 8 sprints têm folga para os gates de segurança/A11y/QA que historicamente estouram prazo em produto com dado sensível. Se o time for 1 backend só (não 2), somar +1-2 sprints (motor Hermes E5 + saúde E7 são os blocos mais pesados e sequenciais).

---

## Apêndice · Rastreabilidade da revisão

- **Repo real inspecionado:** `github.com/ktanadev/ktana-pf` — 1 commit (`4ad4b63 chore(scaffold)`), `diskUsage:0`; local `~/ktana-pf` = scaffold Turborepo (web+api+config/shared-types/ui), CI `ci.yml`+`gitleaks.toml`, **sem** workers/db/hermes/prisma. Grounding do G3 e da linha M0.
- **Fontes:** Discovery v1 (404 l), SPEC-MASTER (§0-7), SPEC-arquitetura (§2-10), SPEC-backend (§0-7), SPEC-infra (§0-8), SPEC-frontend (§4-11), SPEC-produto (§1-7), SPEC-regulatorio-saude (§0-8), SPEC-seguranca (§0-9), SPEC-ux (§1-3), BREAKDOWN (10 épicos/24 stories/60 tarefas/§3 marcos), REGRAS-DE-NEGOCIO (95 RN).
- **Não inventado:** números de custo LLM/token, conversão, churn — marcados `[CTO]` nas SPECs, não estimados aqui. Vigência de normas ANVISA/CFM/CFP/LGPD sujeita à reconfirmação do DPO (`SPEC-regulatorio` ressalva de vigência).

RALF_STORY_COMPLETE: revisao-cto-sprints
