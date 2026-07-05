# DOSSIÊ DE INTEGRAÇÃO · KTANA PF MVP · 2026-07-05

> Código E1→E7 + UI completo. 15 PRs. 3 rodadas de revisão independente + pentest. Aguardando aprovação humana (Julio) para integrar em `main`. Auto-merge VETADO (regra P0).

## 1. PRs (15) · status
| PR | Épico | Revisão | Estado |
|---|---|---|---|
| #1 | Fundação/scaffold/CI | CI verde | pronto |
| #2 | Schema 16 ent + RLS | GO 90 (backend) confirmado | pronto |
| #3 | Design system + tokens | CI verde | pronto |
| #4 | Deploy Caddy+CD | headers A provados | pronto |
| #5 | Auth+LGPD | GO 88 + SESSION_SECRET/timing fixados | pronto |
| #6 | Motor Hermes | GO 90 (injection real corrigida) | pronto |
| #7 | Metas/Hábitos/Dashboard | GO 88/91 | pronto |
| #8 | CI trigger stacked | checks verdes | pronto |
| #9 | Onboarding Yumi | P1 crise fixado | pronto |
| #10 | Telas web | GO 92 | pronto |
| #11 | Gateway HMAC | AJUSTAR→secret/path fixados | pronto |
| #12 | WhatsApp proativo | AJUSTAR→4 P2 fixados | pronto |
| #13 | CI job test (Postgres) | testes rodam no CI | pronto |
| #14 | Saúde cifrada | AJUSTAR 82→biometria bucket + guard | pronto |
| #15 | Wiring APP_DATABASE_URL | RLS runtime real | pronto |

## 2. Ordem de merge recomendada (topológica)
```
#8 + #13 (CI) → #1 → #2 → #5 → {#6 → #9 → #12 → #14} + #7 → #3 → #10 → #4 → #15
```
Cuidados na integração (mapeados):
- **Conflito mecânico #6+#7 em app.module.ts** (ambos registram módulos) → resolver por UNIÃO (manter todos).
- **Ordem de migrations**: timestamps 120100(RLS)→130000(auth)→140000(whatsapp)→150000(dispatch_status)→160000(health). Validar sequência linear no merge (houve renumeração p/ evitar colisão).
- **consumers.md** existe em 2 branches (#15 e #5-fix) → manter a versão mais completa.
- **Guard RLS-runtime** (checkRlsRole) veio de commit não-autorizado 4f36dba, JÁ reconciliado/wired pelo revisor no #14 — legítimo.

## 3. Segurança · pentest final 88/100 CONDITIONAL GO → pós-fix
- 2 P1 que bloqueavam PROD: biometria em claro (FIXADO #14) + SESSION_SECRET fail-open (FIXADO #5).
- P2: timing login (FIXADO), consumers.md (FIXADO), user.name delimit (pendência menor).
- 10 controles P0 SÓLIDOS (zero-secret-front, RLS FORCE, consent no service, audit SHA-256, injection defense, HMAC, guardrail crise).

## 4. Fica pra DEPOIS da integração (não bloqueia merge)
- **Gate UX**: usuário-final-simulado + versões neurodivergentes navegam a jornada (precisa deploy navegável).
- **Deploy-time**: GitHub Secrets (APP_DATABASE_URL, KEK, webhook secret), SSL Labs A+, CSP nonce quando UI real subir, smoke-rls-runtime na VPS.
- **Compliance**: datar RIPD/ROPA/DPO.

## 5. Decisões de fundador pendentes
- DA-6 (8 acentos de área) · DA-9 (transferência internacional art.33 — bloqueia só flip PROD)
- Destino do agente em quarentena `aprovador-dono-proxy-csb` (recomendo apagar)
