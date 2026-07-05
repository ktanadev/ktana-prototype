# SPEC MESTRE · KTANA PF "Seu time de vida" · FASE 1 · v1

> **Consolidação das 9 seções produzidas pelo ensemble especializado** (contexto isolado por agente).
> Fonte canônica: protótipo `pf/` (40 telas) + Discovery v1. Cada seção detalhada em `docs/scope/specs/SPEC-*-v1.md`.
> **Status:** aguardando validação de gate do Julio para descer à FASE 2 (ISSUES).
> **Data:** 2026-07-04 · Branch: `docs/pf-spec-ensemble`

---

## 0. Veredito executivo

**O produto é VIÁVEL.** É um **SaaS multi-tenant de mentoria de vida por IA** — um "time" de agentes (Yumi anfitriã + 1 mentor por área da Roda da Vida + até 3 especialistas por mentor) que **cria** o plano de vida do usuário (metas + hábitos por área) e o **monitora via WhatsApp** (canal principal). O motor é a evolução do **Hermes** (coach que já roda em produção).

**Enquadramento regulatório-chave:** NÃO é dispositivo médico (SaMD). É **bem-estar / coaching com decisão-suporte** → permite incluir dado de saúde no MVP **desde que** respeitados os guardrails (consentimento granular, sem diagnóstico, protocolo de crise).

---

## 1. Escopo travado (decisões Julio 2026-07-04)

1. **Multi-tenant SaaS** desde o início (white-label, planos RONIN/BUSHI/GUNDAN/BAKUFU).
2. **Armazenar estado** com consentimento LGPD (coach precisa de memória/histórico/correlação).
3. **Saúde no MVP** (wearables + laudos por OCR) — com blindagem regulatória.
4. **KTANA ME do admin** permanece como back-office; `ktana-pf` = produto standalone do usuário.

---

## 2. MVP convergente (o que as 9 seções concordam)

**Fatia 1 (MVP):**
- Onboarding conversacional com **Yumi** (≤4 min, define áreas)
- **Metas + hábitos** em 1-3 áreas (co-criação por conversa)
- **Coach WhatsApp proativo** (briefing 07:30 · check-in por mentor · cobrança de hábito · review semanal)
- **Saúde real** (Oura/Apple HealthKit + Calendar) com consentimento granular
- **Dashboard "Meu dia"** (read-mostly, espelha o estado que o coach cria)
- **10 controles de segurança P0** (abaixo)
- Planos: **RONIN (grátis) + BUSHI (R$97)**

**FORA do MVP:** SenseiIA completo, 8 áreas simultâneas, GUNDAN/BAKUFU, voz IA, billing avançado, **áudio-ambiente/microfone** (veto regulatório), plugin de reunião, família.

**Esforço estimado:** ~6-8,5 semanas-eng backend + ~19-25 dias-eng frontend.

---

## 3. Arquitetura (com a fronteira de segurança — premissa P0 do Julio)

```
FRONT (Next.js 16 / Vercel)  ·  40 telas 1:1  ·  ZERO secret no bundle
  └─ só chama /api/* com cookie __Host-session httpOnly
        ══════════ FRONTEIRA DE SEGREDO ══════════
BFF (NestJS · VPS 217)  ·  TODOS os secrets no Vault  ·  TenantInterceptor
  ├─ Motor de agentes (orquestração custom): Yumi(haiku)→mentor(sonnet)→especialista(tool)
  │    persona = SOUL_base ⊕ SOUL_role ⊕ config ⊕ state ⊕ memory · agent_id UUID
  ├─ Postgres 16 (RLS shared-schema por tenant_id · health_* cifrado envelope Vault)
  ├─ Redis + BullMQ (scheduler proativo por user/mentor/cadência)
  ├─ Anthropic (model routing haiku/sonnet/opus por tarefa = controle de custo)
  ├─ Evolution WhatsApp (MVP) → Meta Cloud API (escala)
  └─ cérebro memory.ktana.ai (memória longo prazo namespaced tenant:user:agent)
```

**Os "32 agentes" = composições de dados sobre 1 constituição** (não 32 serviços). Yumi roteia. `agent_id` UUID resolve as colisões de nome do protótipo.

**Evolução do Hermes sem big-bang:** herda anti-spoof, "sempre 200", zero-secret do `webhook/route.ts` atual; remove o `AUTHORIZED_NUMBER` (Julio-only) → multi-user; substitui memória global (`agent_id=ktana`, hoje com **risco de vazamento cross-tenant**) por memória namespaced por tenant.

---

## 4. Os 10 controles de segurança P0 (inegociáveis)

1. **Zero-secret-no-front** com **gate de CI** (grep de segredo/IP no `.next/static` + gitleaks; build reprova se achar)
2. **Tenant isolation** — `user_id` sempre da sessão server-side, RLS default-deny, zero endpoint cross-tenant
3. **Cripto do dado de saúde** — AES-256-GCM envelope (DEK/tenant no Vault), TLS 1.3, segregação `health_*`
4. **Consentimento como gate de coleta** — sem consent no backend, o conector não lê a fonte
5. **Audit trail SHA-256 chain** — acesso a saúde, consentimento, cessão a agente, login
6. **Memória de agente isolada por usuário** — corrige o recall global de hoje
7. **Prompt-injection defense** — dado/laudo/OCR entra como dado delimitado, nunca instrução
8. **Webhook WhatsApp por HMAC** (não token na URL) + rate-limit por tenant
9. **Guardrail de conteúdo clínico** + protocolo de crise (CVV 188 / SAMU 192) server-side
10. **Secrets management** — Vault, rotação sincronizada (rule `key-rotation-sync-consumers.md`), zero hardcode

---

## 5. Matriz de risco consolidada

| # | Risco | Sev | Mitigação | Dono |
|---|---|---|---|---|
| R1 | Vazamento cross-tenant na memória do agente (existe hoje no Hermes) | 🔴 P0 | Namespacing tenant:user:agent | backend |
| R2 | Contraste ilegível em disclaimer de saúde + emergência CVV/SAMU | 🔴 P0 | Disclaimers ≥7:1, Lighthouse A11y ≥95 | ux/design |
| R3 | Consentimento LGPD tardio/diluído (dado sensível art. 11) | 🔴 P0 | Consent granular 4 camadas, micro-consent inline | regulatório/ux |
| R4 | Promessa falsa "não armazena dados" (copy do protótipo) | 🔴 P0 | Reescrever copy (produto é stateful) | produto/jurídico |
| R5 | Margem: tiers "ilimitados" × custo LLM (8 mentores proativos) | 🟠 P1 | Fair-use + model routing + batching | produto/cto |
| R6 | Secret no bundle (aconteceu no admin hoje, 26/100) | 🟠 P1 | Gate de CI + fronteira server-only | cyber/devops |
| R7 | Colisão de nomes de agentes no protótipo | 🟡 P2 | agent_id UUID (técnico) + naming por usuário (produto) | arquitetura |

---

## 6. Decisões abertas para o Julio (viram issues rastreáveis)

- **DA-1** · Confirmar criação do repo `ktana-pf` (Turborepo) — **[decidido: SIM]**
- **DA-2** · Provider WhatsApp em escala: Evolution/QR (MVP) → Meta Cloud API (escala) — confirmar abordagem
- **DA-3** · Reescrever a copy "não armazena dados" (incompatível com stateful + LGPD)
- **DA-4** · Naming dos agentes: nomes de fábrica vs usuário nomeia via Yumi
- **DA-5** · RLS shared-schema (diverge do schema-per-tenant do PJ) — validar
- **DA-6** · Conflitos de design (2 áreas mesma cor, radius) — resolver na ui-phase
- **DA-7** · Preços finais definitivos dos 4 tiers + fronteira "ação vs chat" (unidade de cobrança)

---

## 7. As 9 seções detalhadas (fonte)

| Seção | Arquivo | Veredito |
|---|---|---|
| Regulatório saúde | `SPEC-regulatorio-saude-v1.md` | Não é SaMD · viável com guardrails |
| Segurança | `SPEC-seguranca-v1.md` | APROVADO COM RESSALVA (4 condições) |
| Arquitetura técnica | `SPEC-arquitetura-tecnica-v1.md` | Viável · orquestração custom |
| Backend | `SPEC-backend-viabilidade-v1.md` | Viável · ~6-8,5 sem-eng |
| Frontend | `SPEC-frontend-viabilidade-v1.md` | Viável · ~19-25 dias-eng |
| Infra/DevOps | `SPEC-infra-devops-v1.md` | Turborepo ktana-pf · VPS 217 + Vercel |
| Produto/Negócio | `SPEC-produto-negocio-v1.md` | Planos reconciliados · MVP RONIN+BUSHI |
| Design system | `SPEC-design-system-v1.md` | Tokens reais · cor=área |
| UX/Jornada | `SPEC-ux-jornada-v1.md` | 5 jornadas · A11y ≥95 |

---

**Gate FASE 1 → FASE 2:** aguardando validação do Julio. Após aprovação: criar issues atômicas (por especialista) → stories → plan → build tela a tela (designer→eng→ux→cyber→stakeholder), sempre com subagentes especializados, zero API no front.
