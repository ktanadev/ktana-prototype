# PLANO DE RESPOSTA A INCIDENTE DE SEGURANÇA COM DADOS PESSOAIS · KTANA PF · v1

- **Base normativa:** LGPD (Lei 13.709/2018) **art. 48** (comunicação à ANPD e ao titular de incidente de segurança que possa acarretar risco ou dano relevante), c/c art. 46 (segurança) e art. 50 (boas práticas/governança).
- **Regulamento infralegal:** **Resolução CD/ANPD nº 15/2024** dispõe sobre a comunicação de incidente de segurança (procedimento e **prazo**). **⚠️ Confirmar redação/prazo vigentes** (o corte é jan/2026; a Resolução fixou prazo de comunicação — historicamente referenciado como **3 dias úteis** a contar do conhecimento do incidente que possa acarretar risco/dano relevante; **reconfirmar com o DPO**).
- **Encarregado (DPO):** `dpo@ktana.ai` (art. 41) — ponto focal do plano.
- **Data:** 2026-07-05 · **Fontes:** `SPEC-regulatorio-saude-v1.md §5.2`, `FS-SECURITY-v1.md` (SEC-P0-5 audit chain, Gate PROD), `RIPD-DPIA-v1.md`.

> **⚠️ Ressalva de vigência (corte jan/2026):** o prazo e o formato de comunicação à ANPD são definidos por Resolução da ANPD sujeita a alteração. **O DPO deve confirmar o prazo vigente antes de qualquer incidente** e ajustar este plano.

---

## 1. Objetivo e escopo
Garantir detecção, contenção, avaliação, comunicação e remediação de **incidentes de segurança com dados pessoais** (especialmente **dado sensível de saúde**), cumprindo o art. 48 da LGPD. Aplica-se a todo dado tratado pelo KTANA PF (biometria Oura, humor, conteúdo de coaching, cadastro, tokens OAuth).

---

## 2. Definição de incidente
Evento de segurança que **comprometa** confidencialidade, integridade ou disponibilidade de dado pessoal. Exemplos no contexto KTANA PF:
- Vazamento de dado sensível de saúde (acesso não autorizado a `health_*`).
- Falha de isolamento multi-tenant (BOLA — usuário A acessa dado de B).
- Exposição de secret/token no bundle do front ou em log (incidente de referência: auditoria `ktana-claude` 26/100, cofre no `.next/static` — `FS-SECURITY §0`).
- Comprometimento de token OAuth de fonte de saúde (Oura/Google).
- Ransomware/indisponibilidade do banco; perda de dados sem backup.
- Acesso indevido por operador (Anthropic/Evolution/infra) fora do contrato.

---

## 3. Classificação de severidade (para decidir notificação)
| Nível | Critério | Notifica ANPD/titular? |
|---|---|---|
| **CRÍTICO** | Vazamento/acesso não autorizado a **dado sensível de saúde** ou credenciais que permitam acesso em escala | **SIM** (risco/dano relevante — art. 48) |
| **ALTO** | Vazamento de dado pessoal comum em escala; falha cross-tenant confirmada | **SIM, em regra** (avaliação do DPO) |
| **MÉDIO** | Exposição limitada, sem dado sensível, mitigada rapidamente | Avaliação do DPO (documentar decisão) |
| **BAIXO** | Tentativa bloqueada, sem comprometimento efetivo | Não (registrar internamente) |

> **Regra de ouro:** na dúvida sobre "risco ou dano relevante", **o DPO decide e documenta a fundamentação** — a omissão de notificar é decisão que precisa de registro (accountability, art. 6º, X).

---

## 4. Fluxo de resposta (6 fases)

### Fase 1 · DETECÇÃO (T0)
Fontes de detecção: alertas de segurança, monitoramento, **audit trail SHA-256** (RN-079 — verificação de integridade da cadeia; corromper 1 registro faz a verificação falhar, `FS-SECURITY 5.1`), gate de CI (secret scan), report externo (bug bounty/usuário), aviso de operador.
→ Registrar T0 (data/hora do **conhecimento** do incidente — inicia a contagem do prazo).

### Fase 2 · CONTENÇÃO (imediata)
- Isolar o sistema/credencial afetada; **rotacionar secrets** comprometidos (dual-accept N/N-1 — `FS-SECURITY 10.3`); revogar tokens OAuth afetados.
- Bloquear acesso indevido; se cross-tenant, desativar o endpoint vulnerável.
- Preservar evidências (logs, dumps de audit) para forense — **sem** expor PII adicional.

### Fase 3 · AVALIAÇÃO (DPO lidera)
Determinar: (a) natureza e categoria dos dados afetados (sensível? saúde?); (b) nº de titulares; (c) causa; (d) risco/dano provável ao titular; (e) medidas de mitigação. Classificar severidade (§3).

### Fase 4 · COMUNICAÇÃO (se CRÍTICO/ALTO — art. 48)
**À ANPD e aos titulares afetados**, em **prazo razoável definido pela Resolução ANPD vigente** (reconfirmar — referência histórica: 3 dias úteis do conhecimento). Conteúdo mínimo (art. 48, §1º):
1. Descrição da natureza dos dados afetados.
2. Titulares envolvidos (nº e categorias).
3. Medidas técnicas/de segurança utilizadas (cifra, pseudonimização).
4. Riscos relacionados ao incidente.
5. Motivos de eventual demora, se houver.
6. Medidas adotadas/em adoção para reverter/mitigar.

Canais: petição à ANPD (canal oficial vigente) + comunicação direta ao titular (e-mail/app) em linguagem clara. **Ação DPO:** manter template de comunicação pronto.

### Fase 5 · REMEDIAÇÃO
Corrigir a causa-raiz; validar via Gate PROD (`FS-SECURITY §5`) que o vetor foi fechado (ex.: re-rodar AT-1 BOLA, CI-1 secret scan). Oferecer aos titulares medidas de proteção quando cabível.

### Fase 6 · PÓS-INCIDENTE (aprendizado)
- Relatório de incidente datado e versionado (accountability).
- Atualizar RIPD (`RIPD-DPIA-v1.md`), controles e este plano.
- Lição catalogada; se for falha recorrente, vira regra.

---

## 5. Papéis e responsabilidades
| Papel | Responsabilidade |
|---|---|
| **DPO (`dpo@ktana.ai`)** | Ponto focal; avalia severidade; decide e executa notificação ANPD/titular; documenta |
| **Responsável técnico/Cyber** | Contenção, rotação de secrets, forense, remediação |
| **Controlador (KTANA)** | Decisão executiva; recursos; contato com operadores |
| **Operadores (Anthropic/Google/Oura/Evolution/infra)** | Comunicar ao controlador incidente em seu escopo **sem demora** (obrigação contratual — art. 39) |

---

## 6. Prevenção (controles que reduzem a probabilidade — já especificados)
Cifra AES-256 + segregação `health_*` (RN-067), RLS/isolamento tenant (RN-072-074), audit chain (RN-079), zero secret no front (RN-080), Vault + rotação (SEC-P0-10), webhook HMAC (RN-078), memória isolada (RN-075), zero PII em log (RN-083). Todos validados no Gate PROD G-1→G-15 antes do lançamento.

---

## 7. Contatos e canais
- **Encarregado (DPO):** `dpo@ktana.ai` — visível no rodapé, em Configurações › Privacidade e na Política (art. 41, §1º; RN-055).
- **ANPD:** canal oficial de comunicação de incidente vigente (confirmar URL/procedimento no momento do incidente).
- **Titular:** comunicação via e-mail cadastrado e aviso no app.

---

## 8. Checklist de prontidão (antes do M6)
- [ ] DPO indicado e canal `dpo@ktana.ai` publicado.
- [ ] Template de comunicação ANPD + titular pronto.
- [ ] Audit trail SHA-256 funcional (detecção) — G-9.
- [ ] Runbook de rotação de secrets testado — `FS-SECURITY 10.3`.
- [ ] Cláusula de comunicação de incidente nos DPAs com operadores (art. 39).
- [ ] Prazo vigente da Resolução ANPD confirmado pelo DPO.
- [ ] Backup WORM/object-lock do audit e do dado (recuperação).

---
**Fim · PLANO-INCIDENTE-v1 · KTANA PF** — art. 48 LGPD. Reconfirmar prazo da Resolução CD/ANPD 15/2024 (ou norma vigente) antes de operar.
