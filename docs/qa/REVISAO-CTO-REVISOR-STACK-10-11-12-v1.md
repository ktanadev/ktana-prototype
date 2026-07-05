# REVISÃO CTO-REVISOR INDEPENDENTE · PRs #10 / #11 / #12 · 2026-07-05

> Revisor neutro (não autor). `git show` + provas empíricas em scratchpad. Fonte: docs/scope/feature-specs + legal/RIPD-DPIA.

## Veredictos
| PR | Escopo | Veredicto | Nota |
|---|---|---|---|
| #10 telas web | Front E8 + design + scan | **GO** | 92 |
| #11 gateway HMAC | assinatura/anti-replay | **AJUSTAR** | 80 |
| #12 webhook+scheduler | inbound+proativo | **AJUSTAR** | 84 |

Núcleo de segurança (HMAC 7/7, anti-replay, fail-closed, multi-user sem AUTHORIZED_NUMBER, zero-secret-front) PROVADO. Ajustes = integração cross-PR (fail-closed, sem brecha) + CI que não roda testes.

## Findings (todos endereçados por fix dispatchado)
- **P1 #11** secret env diverge (gateway `WEBHOOK_HMAC_SECRET` × BFF `WHATSAPP_WEBHOOK_SECRET`) → quebraria 100% webhooks. → fix devops (rename canônico).
- **P1 #11+#12** CI não roda `turbo test` → e2e não são gate. → fix devops (job test + Postgres service).
- **P2 #12** double-send: compensação deleta claim mesmo com envio já feito → reenvio. → fix backend (guard flag sent).
- **P2 #11** path webhook singular nos docs (correto plural). → fix devops.
- **P2 #12** rejeições de segurança não entram na cadeia audit SHA-256. → fix backend.
- **P2 #12** sem cron de limpeza de webhook_nonce. → fix backend.
- **P2 #12** lint de apps/workers é placeholder. → fix backend.
- **P2 #10** scan não pega hostname de service interno (baixo: front força path relativo). → endurecimento opcional.

## Confirmações positivas (prova)
HMAC #11↔#12 byte-a-byte (7/7); gateway e2e 6/6; fail-closed real (exit 1 sem secret); log sem PII; nonce single-use pós-assinatura; multi-user sem AUTHORIZED_NUMBER (phone+verified+instance); always-200 não engole erro de segurança; scheduler idempotente (planner 10/10, dedupe @@unique); #10 front zero-secret (path relativo forçado, SSE sem key, Array.isArray, scan com dentes + self-test no CI).

RALF_STORY_COMPLETE: revisao-10-11-12
