# REVISÃO DE PRODUTO + SPRINTS · KTANA PF "Seu time de vida" · MVP (Fatia 1) · v1

> **Fase GSD:** revisão de escopo pela lente de produto (PO) ANTES de montar o board — gate entre FASE 3 (STORIES) e FASE 4 (PLAN).
> **Dono:** PO (Mariana Tavares). **Data:** 2026-07-05. **Branch:** `docs/pf-spec-ensemble`.
> **Fontes lidas na íntegra:** `SPEC-MASTER-v1.md` (0-7), `BREAKDOWN-MVP-v1.md` (0-6), `REGRAS-DE-NEGOCIO-v1.md` (95 RN), `SPEC-produto-negocio-v1.md` (1-7), `discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md` (0-10).
> **Regra do PO:** não invento. Traduzo, cruzo e priorizo. Cada achado cita a fonte (`arquivo §seção` ou `E?.T?`/`RN-NNN`). Onde falta valor ou falta regra, aponto — não preencho com suposição.

---

## 1. Reavaliação de escopo / produto

### 1.1 Veredito: o MVP está CERTO — enxuto no que importa, disciplinado no que corta

O recorte `MVP = "coach de vida no WhatsApp que funciona"` (produto §6.1, master §2) é a fatia correta. Três provas objetivas:

1. **Cumpre a promessa literal do landing sem depender do caro/arriscado.** "Primeiro assistente grátis, pra sempre" (`landing.html:32`) + "cuide da vida como cuida do trabalho" (`landing.html:53`) se entregam com onboarding + metas/hábitos + coach WhatsApp. Não precisa de SenseiIA, voz, nem correlação (produto §6.2).
2. **O corte do "fora do MVP" é bem justificado, item a item** (BREAKDOWN §4): SenseiIA/GUNDAN (promessa vazia sem correlação), áudio-ambiente/laudo OCR (risco legal/injeção), família/BAKUFU, voz. Nenhum corte é arbitrário — cada um tem fonte regulatória ou de sequência. **Isto é maturidade de escopo, não é rasura.**
3. **Reusa ~70% do motor** (Hermes em produção já é coach WhatsApp com 4DX + Hábitos Atômicos + Roda da Vida — discovery §5.1). O MVP é *gap-filling* (multi-user + estado estruturado + scheduler + saúde consentida), não green-field.

**Não está raso:** a profundidade de segurança (10 controles P0, RLS, audit chain SHA-256, envelope crypto de saúde) é pesada, **mas correta** — decorre da decisão do Julio de trazer saúde (dado sensível art. 11 LGPD) para o MVP (master §1.3). Sem saúde, seria over-engineering; com saúde, é o mínimo defensável.

**Não está inchado:** 0 tarefas P2 (BREAKDOWN §5 sumário) — nenhum polish entrou. Bom sinal.

### 1.2 A tensão real de escopo: o MVP valida ATIVAÇÃO e RETENÇÃO, mas NÃO valida RECEITA

Esta é a observação de produto mais importante desta revisão.

- O MVP declara "RONIN grátis + BUSHI R$97" (master §2, produto §6.1) e lista como objetivo "valida a hipótese de receita cedo" (produto §6.2).
- Mas **não existe nenhuma tarefa de pagamento/checkout** nas 59 tarefas. `E4.T5` (medidor de ações) apenas "bloqueia e exibe CTA de upgrade" (RN-007) — não processa pagamento. E "Billing avançado" está explicitamente **fora do MVP** (BREAKDOWN §4).
- **Consequência:** BUSHI não pode ser *vendido* no MVP. O que o MVP mede é **intenção** (cliques no CTA de upgrade), não **conversão paga** (KPI 4.5 / risco R2 do produto §7.1). O funil free→paid fica não-validado.
- **Efeito colateral pior — dead-end de RONIN:** o usuário grátis que bate 100 ações/mês (RN-005/007) recebe "bloqueia + CTA upgrade" e **não tem para onde ir** (sem checkout). É fricção no exato momento de maior intenção de compra.

**Recomendação (decisão do Julio, não do PO):** escolher entre —
- **(A) Aceitar MVP "intent-only":** medidor vira **soft-cap com degradação graciosa** (produto §5.4 já prevê isso) + captura de intenção ("quero BUSHI", waitlist) em vez de bloqueio duro. Valida ativação+retenção; receita fica para fast-follow. **Recomendado** — mantém o MVP enxuto e evita o dead-end.
- **(B) Adicionar fatia fina de pagamento** (checkout BUSHI) para medir conversão real desde o dia 1. Aumenta escopo, mas fecha o KPI de receita.

Ver ajuste de backlog §5.3.

### 1.3 Onde há VALOR sem STORY (gaps de cobertura)

| Lacuna | Evidência | Severidade |
|---|---|---|
| **Reset de senha ausente** | `auth/forgot.html` existe no protótipo (discovery §2.1), mas E2 só tem signup/login/verify (E2.T1-T3). Usuário que esquece a senha fica travado fora. | **Alta** (bloqueia acesso) |
| **Pagamento/checkout BUSHI ausente** | §1.2 acima. Sem caminho para converter. | **Alta** (bloqueia receita) — deliberado, mas cria dead-end |
| **Captura de intenção de upgrade** | RN-007 bloqueia mas não captura quem quis pagar. | Média (perde sinal de demanda) |

### 1.4 Onde há STORY sem valor de produto claro

Varrido o backlog: **nenhuma tarefa é "enfeite"**. Duas merecem nota, mas ambas se justificam:
- `E6.T5` (abstração de provider WhatsApp, P1) — valor não é do usuário, é de *rework futuro* (trocar Evolution→Meta sem reescrever motor). Defensável como P1; poderia ser P2 sem prejuízo do MVP.
- `E9.T3` (resolver conflitos de design, P1) — valor real: evitar 2 áreas com a mesma cor (Mente≠Relacionamentos). Mantém.

---

## 2. Sprint goals (lente de produto) + Definition of Done demonstrável

Mapeio os 7 marcos do BREAKDOWN §3 (M0-M7) em **8 sprints** com objetivo de **produto** (o que o usuário passa a poder fazer), não objetivo técnico. Amarração explícita ao funil: **Ativação (onboarding) → Hábito (retenção) → Saúde (diferencial)**.

> **Honestidade de PO:** Sprint 0 entrega ZERO valor ao usuário — é o imposto de fundação. Digo isso explicitamente para o board não confundir "sprint entregue" com "valor entregue".

### Sprint 0 · Fundação segura (marco M0)
- **Objetivo de produto:** nenhum (enabler). Plataforma multi-tenant de pé, com trilhos de segurança que tornam TUDO o resto possível.
- **Funil:** pré-ativação (habilita o funil inteiro).
- **Escopo:** E1 (infra+DB+RLS+CI) ‖ E9.US1 (tokens+componentes) ‖ E10.T1-T2 (gate secret+headers).
- **DoD demonstrável:** CI verde reprova PR com segredo (gitleaks); teste prova **RLS default-deny** (query sem tenant = 0 linhas, RN-073); `securityheaders.com` A+; Storybook navegável com os componentes-núcleo.

### Sprint 1 · Conta + Consentimento (marco M1)
- **Objetivo de produto:** *"crio uma conta 18+ segura e escolho, por finalidade, o que o sistema pode coletar."*
- **Funil:** pré-ativação (porta de entrada + base legal LGPD).
- **Escopo:** E2 (signup 18+ · login `__Host-` · TenantInterceptor+CSRF · Consent model+gate+direitos).
- **DoD demonstrável (navegado):** novo usuário cria conta, verifica email, loga; menor de 18 bloqueado (RN-094); teste **BOLA** usuário A→dado de B = 403/404 (RN-074); consent granular gravado com versão+hash (RN-049) e **revogação corta ingestão no backend** (RN-050/051).

### Sprint 2 · ATIVAÇÃO — Onboarding Yumi (marco M2) ⭐
- **Objetivo de produto:** *"converso com a Yumi e monto meu time (1-3 áreas) em ≤4min — e o coach me procura pela primeira vez."*
- **Funil:** **ATIVAÇÃO** — o evento-chave. North-star: *recebeu E respondeu o 1º check-in WhatsApp das 07:30* (RN-095, produto §4.2).
- **Escopo:** E3 (fluxo Yumi + micro-consent saúde prévio + review) + E5.T1-T3 (motor mínimo para Yumi responder) + **fatia fina de outbound** (ver §2.1 alerta).
- **DoD demonstrável (navegado ponta a ponta):** ativação ≤4min (RN-086); consent de saúde registrado **ANTES** de processar relato (RN-052, provado no audit); cria 1-3 áreas + mentor + especialistas (RN-017/019); **1ª mensagem WhatsApp efetivamente enviada** e 1º check-in 07:30 agendado (RN-092).

### Sprint 3 · Plano de vida / Núcleo diário (marco M3)
- **Objetivo de produto:** *"vejo e ajo sobre minhas metas e hábitos num painel-espelho, sem operar planilha."*
- **Funil:** início de **hábito/retenção** (o painel dá o loop de acompanhamento).
- **Escopo:** E4 (CRUD áreas/metas/hábitos/checkins/dashboard) + E8.US1 (AppShell · dashboard · goals · habits).
- **DoD demonstrável:** estado estruturado real (não texto livre); toda meta tem mentor (RN-028, zero órfã); streak incrementa/reseta (RN-034); check-in idempotente por (hábito,dia) (RN-031); **empty state real** para usuário novo, zero dado hardcoded (RN-037); 4 estados por tela (loading/error/empty/success).

### Sprint 4 · Motor Hermes completo + chat in-app (marco M4)
- **Objetivo de produto:** *"meu time responde com memória isolada e segura, dentro do app, sem virar conselho clínico."*
- **Funil:** hábito + primeira camada do **diferencial de segurança** (guardrail clínico).
- **Escopo:** E5.T4-T7 (memória isolada · prompt-injection · guardrail crise · model routing) + E8.T4 (chat SSE).
- **DoD demonstrável:** teste prova que **mentor de A nunca lê contexto de B** (RN-075); guardrail clínico + protocolo de crise CVV 188/SAMU 192 testado com casos adversariais (RN-061/062); chat streaming **sem key no client** (SEC-P0-1), input sanitizado.

### Sprint 5 · COACH PROATIVO WhatsApp (marco M5) ⭐ — checkpoint de soft-launch
- **Objetivo de produto:** *"o coach me PROCURA — briefing 07:30, cobra hábito à noite, revisa na segunda — sem virar spam."*
- **Funil:** **HÁBITO / RETENÇÃO** — o loop diário que segura o usuário (risco R4). É o diferencial vs apps passivos (produto §1.4).
- **Escopo:** E6 (webhook HMAC · scheduler · **não-perturbe/batch** · abstração provider) + E8.T5 (sync multi-canal).
- **DoD demonstrável:** coach dispara na cadência `Mentor.cadenceCron` (RN-039/040); **zero envio 22h-07h** (RN-041); Yumi consolida N mentores em 1 briefing (RN-042); inbound idempotente (RN-044); **zero dupla-cobrança WhatsApp↔web** (RN-045).
- **Nota de PO:** ao fim do Sprint 5 existe **produto shippável e valioso** — coach que funciona com confirmação manual de hábito (RN-035/036). Recomendo tratá-lo como **gate de beta-launch** (com o hardening do Sprint 7 aplicado ao escopo M1-M5) para validar ativação+retenção com usuários reais **antes** do lift regulatório/cripto da saúde.

### Sprint 6 · SAÚDE real (marco M6) ⭐ — o diferencial/moat
- **Objetivo de produto:** *"conecto Oura + Calendar e meu hábito é confirmado por fonte real ('Apple Watch confirmou 22min')."*
- **Funil:** **SAÚDE / DIFERENCIAL** — a prova que nenhum concorrente de hábito passivo tem (produto §1.4, discovery §5.3).
- **Escopo:** E7 (OAuth Oura+Calendar · consent JIT · ingestão Signal minimizada · cripto envelope).
- **DoD demonstrável:** conectar **sem** consent = bloqueado no backend (RN-056); dado de saúde cifrado AES-256-GCM + segregado `health_*` (RN-067); tokens OAuth nunca no front (RN-069); hábito confirmado grava `confirmedBySourceId` (RN-033).

### Sprint 7 · Hardening + GO/NO-GO (marco M7)
- **Objetivo de produto:** *"produto lançável — seguro, acessível e conforme; nada afirma o que não cumpre."*
- **Funil:** gate de lançamento (protege ativação, retenção e confiança).
- **Escopo:** E9.US2 (copy P0 + A11y AA) + E10.US2-US3 (audit · Vault · QA gate · RIPD).
- **DoD demonstrável (gate final):** SPEC-seguranca §8.3 100% verde; Lighthouse A11y ≥95 (RN-071 disclaimers+CVV/SAMU ≥7:1); **nenhuma tela afirma "não armazena dados"** (RN-058); zero dead button; stakeholder ≥85; RIPD/DPIA datado.

### 2.1 ⚠️ Achado crítico de sequência: a métrica de ativação depende do scheduler (M5)

`E3.T2` (ativação/onboarding, marco M2) tem **`Depende de: E3.T1, E2.T4, E6.T3`** (BREAKDOWN §5). Mas `E6.T3` (scheduler BullMQ) está no **marco M5**. Ou seja: **o north-star de ativação — "recebeu e respondeu o 1º check-in 07:30" (RN-095) — não é mensurável até 3 marcos depois de a ativação existir.** Inversão de dependência.

**Recomendação:** puxar uma **fatia fina de outbound para o Sprint 2** — um único job agendado (subconjunto de `E6.T3`) + capacidade de "enviar 1ª mensagem" (subconjunto de `E6.T1`/`E6.T5`) — para que o onboarding realmente dispare o 1º check-in e **feche a ativação cedo**. Ativação é A métrica de aprendizado; medi-la só no M5 desperdiça 3 sprints de sinal. Alternativa: dividir `E3.T2` em "cria time+consents" (M2) e "agenda 07:30 + dispara 1ª msg" (gated no M5) — pior, porque atrasa o fechamento do funil.

---

## 3. Rastreabilidade (RN ↔ tarefa ↔ valor)

Cruzei os 95 RN contra as 59 tarefas do BREAKDOWN. Método: toda RN deve ter tarefa que a implementa **e** valida; toda tarefa product-facing deve ter RN de origem.

### 3.1 RN → tarefa: cobertura COMPLETA (nenhuma RN órfã)

Os 95 RN estão mapeados a tarefas válidas (REGRAS-DE-NEGOCIO §"Rastreabilidade"). Confirmei que os 3 RN de trava fora-do-MVP (RN-010 voz, RN-011 GUNDAN/BAKUFU, RN-064 fontes vedadas) apontam corretamente para "— (fora MVP)" — são regras de trava, não omissões. **Zero RN aponta para tarefa inexistente.** ✅

### 3.2 Tarefa → RN: 2 tarefas product-facing SEM RN de origem (órfãs de regra)

| Tarefa | O que faz | Por que é órfã | Ação |
|---|---|---|---|
| `E8.T1` | AppShell nav **≤9 itens** (Hick) | O critério "≤9" está no AC mas **não tem RN** que o consagre (RN-090 cobre ≤8 chips no *onboarding*, não a nav do app) | Criar RN "nav MVP ≤9 itens" |
| `E8.T4` | Chat in-app com Yumi/mentor (SSE) | Capacidade central de interação **sem RN de produto** (RN-006 "chat ilimitado" é regra de *cobrança*, mapeada a E4.T5, não governa a capacidade do chat) | Criar RN "chat in-app é stateful, paginado server-side, ilimitado" |

> As demais tarefas sem RN (`E1.T1-4/7-10`, `E6.T5`, `E9.T1-T3`, `E10.T2/T4/T6/T7`) são **infra/design-foundation/compliance/gate** — legitimamente não mapeiam a regra de negócio 1:1; seu valor é *habilitar*. Não são órfãs no sentido de erro.

### 3.3 RN críticas presas em tarefas P1 (risco de cair abaixo da linha)

| RN | Regra | Tarefa | Prio atual | Problema |
|---|---|---|---|---|
| RN-053/054/055 | Direitos do titular: export + **hard-delete em cascata** (inclui memória do agente) + DPO visível | `E2.T6` | **P1** | Para produto com **dado de saúde**, direito de eliminação (LGPD art. 18) deveria ser **P0 antes do GO**, não P1 |
| RN-041/042/043 | **Não-perturbe** 22-07h + batch + fim de semana reduzido | `E6.T4` | **P1** | É o **principal antídoto ao churn por spam** (risco R4). Coach proativo sem isso = risco de churn imediato no M5 |
| RN-005/006/007/008/012 | Medidor de ações + gatilho de upgrade | `E4.T5` | **P1** | Único elo do funil free→paid; ver §1.2 (sem checkout, valida intenção só) |

### 3.4 Erro de contagem na documentação

BREAKDOWN §0 e §6 afirmam **"60 tarefas"**; a contagem real (E1=10, E2=6, E3=5, E4=5, E5=7, E6=5, E7=4, E8=5, E9=5, E10=7) = **59 tarefas**. Corrigir o sumário (não muda escopo, mas rastreabilidade exige número correto).

---

## 4. Priorização final — ordem que maximiza progresso sem esbarrar nas DAs

As 4 decisões abertas (DA-3/4/5/7) travam tarefas. Objetivo: começar **já** tudo que não depende de decisão, e resolver as DAs na ordem que desbloqueia mais com menor custo de deliberação.

### 4.1 Classificação das DAs por custo-de-decisão × poder-de-bloqueio

| DA | Trava | Bloqueia | Custo de decisão | Ação recomendada |
|---|---|---|---|---|
| **DA-5** (RLS shared-schema) | `E1.T5`→`E1.T6`→ **toda a espinha DB** | 🔴 Máximo (fundação) | **Baixo** — BREAKDOWN §0.1.2 já recomenda RLS shared-schema como canônico para B2C PF | **RATIFICAR o default no dia 1.** É confirmação, não deliberação |
| **DA-4** (naming agentes) | `E5.T1` | 🟡 Baixo — `agent_id` é estável **independente** da fonte do nome (RN-021/026) | **Baixo** | **Default = nomes de fábrica agora**; "usuário nomeia via Yumi" vira melhoria da Fatia 2. Não esperar |
| **DA-3** (copy "não armazena") | `E7`, `E9.T4` | 🟠 Médio (saúde + copy) | **Médio** — precisa de TEXTO de política real (advogado/DPO) | **Kick-off paralelo em Sprint 0-2**; não bloqueia fundação. Deve aterrissar antes do Sprint 6 (saúde) e Sprint 7 (copy) |
| **DA-7** (ação vs chat + preços) | `E4.T5` (medidor P1) | 🟢 Mínimo no caminho crítico | **Médio** — precisa de definição de unidade + preço | **Resolver antes do Sprint 3**; menor urgência |

### 4.2 O que dá para começar JÁ (zero dependência de DA)

Três trilhos paralelos, sem worktree-overlap:

- **Trilho A (devops):** `E1.T1` repo · `E1.T2` CI+gitleaks · `E1.T3` branch protection · `E1.T4` Postgres bind · `E1.T7` Redis · `E1.T8` deploy/TLS.
- **Trilho B (designer+front):** `E9.T1` tokens · `E9.T2` componentes+Storybook · `E10.T2` headers.
- **Trilho C (cyber):** `E10.T1` gate CI secret (após `E1.T2`).

Assim que **DA-5 for ratificada (dia 1):** destrava `E1.T5`→`E1.T6` (espinha) → todo o **E2** (auth+consent) → `E10.T3` (audit trail). Nenhum time fica ocioso esperando o Julio.

### 4.3 Sequência recomendada (resumo)

```
DIA 1:  Julio ratifica DA-5 (default recomendado) + DA-4 (nomes de fábrica)   ← 2 confirmações, 5 min
         │  em paralelo: DPO inicia DA-3 (texto de política real)
         ▼
Sprint 0: Trilhos A+B+C (fundação, zero DA)  →  DA-5 ratificada destrava E1.T5/T6
Sprint 1: E2 completo (auth+consent)         →  resolver DA-7 antes do fim
Sprint 2: E3+E5.T1-3 + fatia outbound (ativação fecha cedo — §2.1)
Sprint 3: E4+E8.US1 (núcleo)                 →  DA-7 já resolvida habilita E4.T5
Sprint 4: E5.T4-7 + chat
Sprint 5: E6 (coach proativo) — GATE BETA-LAUNCH
Sprint 6: E7 (saúde) — precisa DA-3 aterrissada
Sprint 7: hardening + GO/NO-GO
```

---

## 5. Riscos de produto + ajustes recomendados no backlog

### 5.1 Riscos de produto (lente PO — complementam as matrizes de risco técnico/regulatório das SPECs)

| # | Risco de produto | Evidência | Mitigação recomendada |
|---|---|---|---|
| RP1 | **Ativação não-mensurável até M5** (inversão de dependência E3.T2→E6.T3) | §2.1 | Puxar fatia fina de outbound+1-job para Sprint 2 |
| RP2 | **Free→paid não-validado** — sem checkout, MVP mede intenção, não receita | §1.2; produto §4.5/R2 | Decidir A (intent-only, soft-cap) vs B (checkout fino). Recomendo A |
| RP3 | **Dead-end de RONIN** — usuário bate 100 ações sem caminho de upgrade | RN-005/007; sem tarefa de checkout | Soft-cap gracioso (produto §5.4) + captura "quero BUSHI" |
| RP4 | **Lockout por senha esquecida** — sem reset | `auth/forgot.html` órfão | Adicionar tarefa de reset de senha ao E2 |
| RP5 | **Churn por spam no coach proativo** | risco R4; E6.T4 é P1 | Elevar E6.T4 (não-perturbe/batch) a P0 dentro do M5 |
| RP6 | **Direitos LGPD (hard-delete/RIPD) como P1** num produto de saúde | E2.T6, E10.T7 P1 | Elevar a P0-antes-do-GO (bloqueadores do Sprint 7) |
| RP7 | **Lift mais pesado (saúde cripto/OAuth) é o diferencial mas não é core-loop** | E7 = maior superfície de risco | Tratar Sprint 5 como soft-launch; saúde (Sprint 6) como fast-follow validado |

### 5.2 O que recomendo ajustar no backlog (concreto)

**ADICIONAR:**
- `E2.T7` **Reset de senha** (forgot → token por email → reset), skill `engenheiro-backend-csb` + `frontend`. Prio **P0** (bloqueia acesso). Fonte: `auth/forgot.html`.
- `E4.T6` (ou estender `E4.T5`) **Soft-cap gracioso + captura de intenção de upgrade** (waitlist BUSHI) — para o momento free→paid não ser dead-end mesmo sem checkout. Prio **P1**.

**NOVA DECISÃO ABERTA a levar ao Julio:**
- **DA-8 · Pagamento no MVP?** O MVP processa pagamento de BUSHI (mede conversão real) ou fica "intent-only" (mede só intenção)? Impacta escopo do E4 e o KPI de receita. Recomendação PO: intent-only + soft-cap; receita como fast-follow pós-beta.

**ELEVAR prioridade:**
- `E6.T4` (não-perturbe/batch) → **P0 dentro do M5** (proteção de retenção, RP5).
- `E2.T6` (direitos do titular/hard-delete) e `E10.T7` (RIPD) → **P0 antes do GO** (M7 gate, RP6) — obrigatório para produto com dado de saúde.

**CRIAR RN (regras órfãs — §3.2):**
- RN para nav MVP ≤9 itens (respalda `E8.T1`).
- RN para chat in-app stateful/paginado/ilimitado (respalda `E8.T4`).

**CORRIGIR:**
- Contagem "60 tarefas" → **59** no BREAKDOWN §0/§6 (§3.4).

---

## 6. Resumo executivo (para o board)

- **Veredito de escopo:** MVP **APROVADO** — enxuto no que importa (reusa 70% do Hermes), disciplinado no corte (0 tarefas P2, "fora do MVP" justificado item a item). A profundidade de segurança é correta *porque* saúde entra no MVP, não é over-engineering.
- **Tensão nº 1:** o MVP valida **ativação + retenção** mas **não valida receita** — não há checkout; medidor só captura intenção. Decidir DA-8 (intent-only recomendado).
- **Achado crítico de sequência:** o north-star de ativação (respondeu 1º check-in 07:30, RN-095) depende do scheduler que só chega no M5 — puxar fatia fina de outbound para o Sprint 2.
- **Sprint goals:** 8 sprints com objetivo de produto + DoD demonstrável, amarrados ao funil — Sprint 2 = **ATIVAÇÃO** ⭐, Sprint 5 = **RETENÇÃO/coach proativo** ⭐ (gate de beta-launch), Sprint 6 = **SAÚDE/diferencial** ⭐. Sprint 0 entrega zero valor ao usuário (dito com honestidade).
- **Órfãos achados:** 2 tarefas product-facing sem RN (E8.T1 nav ≤9, E8.T4 chat in-app); 2 telas/capacidades sem story (reset de senha `auth/forgot.html`, checkout BUSHI); 0 RN órfã (95/95 mapeadas); erro de contagem 60→59.
- **Ordem recomendada:** ratificar DA-5 (default RLS) e DA-4 (nomes de fábrica) no dia 1 — são confirmações, não deliberações; DA-3 (política de dados) roda em paralelo com DPO; DA-7 antes do Sprint 3. Três trilhos (devops/design/cyber) começam **já**, sem esperar nenhuma DA.
- **Ajustes de backlog:** +reset de senha (P0), +soft-cap/captura de intenção (P1), elevar E6.T4/E2.T6/E10.T7, criar 2 RN, corrigir contagem, abrir DA-8.

---

**Regra do PO:** nenhuma tarefa entra em execução (FASE 5) sem critério de aceite validado. Se o dev/designer precisar perguntar algo além do card, o brief estava incompleto — refaço. Este documento é o gate de produto entre a FASE 3 (stories prontas) e a FASE 4 (plan com Maestri) — recomendo resolver DA-5/DA-4 e os ajustes §5.2 **antes** de montar o board.

**Fim da revisão — v1.**
