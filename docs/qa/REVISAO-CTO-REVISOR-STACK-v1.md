# REVISÃO CTO-REVISOR INDEPENDENTE · stack ktana-pf (#5/#6/#7/#9) · 2026-07-05

> Revisor: cto-revisor-codigo-ktana (neutro, não autor). Verificação empírica via `git show` + provas em scratchpad.
> Laudos do engenheiro-backend (#5 GO 90 · #6 GO 90 · #7 GO 91) confirmados no essencial, com 3 pontos que o viés de autor deixou passar.

## Veredicto por PR

| PR | Escopo | Laudo backend | Veredicto independente | Nota |
|----|--------|---------------|------------------------|------|
| #5 auth | E2 auth+consent | GO 90 | **CONFIRMO GO** + 2 P2 (enumeração app-level) | 88 |
| #6 motor | E5 Hermes | GO 90 | **CONFIRMO GO** (crise NÃO é fail-open) | 90 |
| #7 metas | E4/E8 | GO 91 | **CONFIRMO** (sem blocker no cross-cut) | 88 |
| #9 onboarding | E3 | (autor) | **AJUSTAR** — sólido, gap de segurança de entrada | 84 |
| — integração | #6+#7+#9 | — | **AJUSTAR** — conflito mecânico a resolver | — |

**Veredicto global: AJUSTAR** (nenhum BLOQUEAR; 1 P1 de segurança em #9 antes de prod).

## Findings

### P1 · segurança · #9 · `onboarding.service.ts:1-11, 166-189`
**Guardrail de CRISE não é reutilizado no onboarding.** Passos de texto livre NAME e ROUTINE (`applyStep` 137-144, `useLlm:true`) enviam texto ao LLM reutilizando `detectInjection` + `screenClinicalOutput`, mas **nunca chamam `detectCrisis`**. `grep`: `detectCrisis` só em `orchestrator.service.ts:78`. Prova: `detectCrisis` detecta ("penso que quero morrer"/"pensando em me matar"/"nao aguento mais viver") = true,true,true; `screenClinicalOutput` NÃO cobre crise. A pergunta "como é um dia comum na sua rotina?" convida a desabafo; ideação disclosed no ROUTINE não dispara CVV 188/SAMU 192. O motor (#6) curto-circuita corretamente (`orchestrator.service.ts:155-159`); o onboarding não.
**Fix:** chamar `detectCrisis(text)` em `message()` antes de `yumiReply`; se true → `CRISIS_RESPONSE` sem LLM + audit `crisis.protocol`.

### P2 · contrato+privacidade · #9 · `onboarding.service.ts:126-163` ↔ OpenAPI `/api/onboarding/message` 451
Contrato declara 451 no message (relato de saúde sem consent, RN-089). Onboarding não detecta relato de saúde no ROUTINE → 451 do message é inalcançável (dead-path). Consent de saúde só é gate no activate (funciona). **Fix:** reusar `requiresHealthConsent` no message OU documentar a divergência na API-RECONCILIACAO.

### P2 · segurança · #5 · `auth.service.ts:119-138`
**Enumeração por timing no login:** email inexistente → 401 imediato sem `verifyPassword`; existente+senha errada → Argon2 lento. Timing distingue. Mitigação atual: rate-limit 5/IP/h. **Fix:** `verifyPassword` dummy no ramo `!cred`.

### P2 · segurança · #5 · `auth.service.ts:44-46`
**Signup 409 vs 201 revela conta existente.** Mitigado por rate-limit. **Fix opcional:** 202 genérico + email.

### P2 · integração · `app.module.ts` + `package.json`
**Merge #6+#7 CONFLITA** (`git merge-tree` 3-way base #5): ambos inserem imports na mesma região (#6 ChatModule; #7 Areas/Goals/Habits/Dashboard). Mecânico, resolução = união. A stack sequencial PARA no merge — resolver por união ao mergear #7 após #6.

## Confirmações positivas (com prova)
- #9 shapes 1:1 com OpenAPI (`additionalProperties:false`); DTO areas string→422 semântico é deliberado e correto.
- #9 activate idempotente PROVADO (e2e 243-268: contagens idênticas na 2ª chamada, sob role ktanapf_app). Teste não é teatro.
- #9 injeção reusada PROVADA (delimitado, SOUL intacto, audit flag).
- #9 consent-gate 422/451 PROVADO no activate.
- #6 crise NÃO fail-open: curto-circuita LLM; saída sempre triada; erro → frame de erro.
- CSRF double-submit NÃO bypassável (constant-time + binding server-side à sessão; ordem de guards correta).
- "Auth tables fora da RLS" justificada (bootstrap email→tenant pré-sessão); nenhum endpoint as expõe; enumeração real é app-level (timing/409), independente da RLS.

## Riscos aceitos / pendências
- `scan-client-bundle.sh` não pega segredo ofuscado (base64/minificado) — limite inerente documentado; controle primário é arquitetural (BFF + zero secret no client). Aceito como 2ª camada.
- `auth_email_token` 6 dígitos com rate-limit IP: risco baixo aceito para verificação de email (reset token é 256-bit).
- Build de integração não reproduzido (worktree ocupado por sessão concorrente); conflito reportado via `merge-tree` (empírico).

RALF_STORY_COMPLETE: revisao-stack-independente
