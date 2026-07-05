# CATÁLOGO DE REGRAS DE NEGÓCIO · KTANA PF "Seu time de vida" · MVP (Fatia 1) · v1

> **Fase GSD:** artefato de engenharia de requisitos que consolida as regras de negócio (RN) atômicas, objetivas e testáveis extraídas das SPECs da FASE 1 e do breakdown da FASE 2/3.
> **Dono:** PO (Mariana). **Data:** 2026-07-05. **Branch:** `docs/pf-spec-ensemble`.
> **Fontes canônicas (lidas na íntegra):** `SPEC-MASTER-v1.md`, `SPEC-produto-negocio-v1.md`, `SPEC-regulatorio-saude-v1.md`, `SPEC-ux-jornada-v1.md`, `SPEC-backend-viabilidade-v1.md`, `BREAKDOWN-MVP-v1.md`, `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md`, protótipo `pf/`.
> **Regra anti-alucinação:** cada RN cita a origem (`arquivo §seção` ou `tela.html:linha`). Nenhuma regra inventada; nenhuma regra fora do MVP (Fatia 1). Regras cuja **venda/ativação** é fora do MVP estão marcadas como tal e são, elas próprias, regras de trava.

---

## 0. Como ler este catálogo

Cada regra tem 5 campos:

- **ID** — `RN-NNN`, sequencial, agrupado por domínio.
- **Enunciado** — afirmação objetiva e **testável** (uma frase verificável, não um parágrafo).
- **Origem** — SPEC/tela de onde a regra deriva (rastreabilidade).
- **Tipo** — natureza da regra:
  - **restrição** — limita valores/estados permitidos.
  - **cálculo** — deriva um número a partir de outros.
  - **derivação** — deriva um estado/decisão a partir de dados.
  - **processo** — sequência obrigatória de passos/efeitos.
  - **autorização** — quem/o quê pode ou não pode agir.
- **Impacto** — tarefa/épico do backlog (`E?.T?`) que a implementa e valida.

**Decisões abertas referenciadas:** DA-4 (naming agentes), DA-5 (RLS shared-schema), DA-7 (fronteira "ação vs chat"). Onde uma RN depende de DA, está sinalizado — o valor final é do Julio, mas a **estrutura da regra** já está travada.

---

## Domínio 1 · Planos & Cobrança (13 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-001 | Existem exatamente 4 planos: RONIN (grátis), BUSHI (R$97/mês), GUNDAN (R$297/mês), BAKUFU (R$997/mês). | produto §2.3; `settings.html:296-329` | restrição | E4.T5 |
| RN-002 | RONIN (grátis) permite no máximo **1 mentor ativo** e **1 área de vida**. | produto §2.3; `settings.html:297-304` | restrição | E4.T1 |
| RN-003 | BUSHI permite no máximo **3 mentores** e **3 áreas**. | produto §2.3; `settings.html:311-314` | restrição | E4.T1 |
| RN-004 | GUNDAN e BAKUFU permitem **8 mentores** e **8 áreas** (todas). | produto §2.3; `settings.html:318-328` | restrição | E4.T1 |
| RN-005 | A unidade de consumo cobrável é "ações/mês": RONIN=100, BUSHI=500, GUNDAN/BAKUFU=ilimitado. | produto §2.3, §5.3; `settings.html:301,312,319` | restrição | E4.T5 |
| RN-006 | "Chat" (mensagem conversacional) é ilimitado em todos os tiers e NÃO consome cota; "ação" = tarefa proativa/execução do mentor. Fronteira exata pendente de **DA-7**. | produto §2.3, DA-1/DA-7; `settings.html:303` | derivação | E4.T5 |
| RN-007 | Ao atingir o teto de ações/mês, o sistema **bloqueia** novas ações e exibe CTA de upgrade (não degrada silenciosamente). | breakdown E4.T5 (AC); produto §2.4 | processo | E4.T5 |
| RN-008 | O medidor de ações exibe consumo/cota do **mês corrente** (ex.: 67/100). | produto §4.3; `settings.html:334` | derivação | E4.T5 |
| RN-009 | Signup não exige cartão de crédito (RONIN é grátis "pra sempre"). | produto §1.1; `landing.html:32,54` | restrição | E2.T1 |
| RN-010 | Voz (ElevenLabs) é recurso a partir do BUSHI, desligado por default — **FORA do MVP** (não ativável na Fatia 1). | produto §2.3, §3.1; `settings.html:242,313` | autorização | — (fora MVP) |
| RN-011 | GUNDAN e BAKUFU **não podem ser vendidos nem ativados no MVP** (trava de sequência: dependem de SenseiIA e de família/multi-conta). | produto §3.2, §6.3, R3 | restrição | — (fora MVP) |
| RN-012 | O upgrade de plano é acionado por 3 gatilhos: (a) querer 2ª/3ª área, (b) atingir o teto de ações, (c) querer voz. | produto §2.4 | derivação | E4.T5 |
| RN-013 | A tela de plano/ativação reflete **dinamicamente o tier real** do usuário (corrige o rótulo fixo "RONIN R$97" de `review.html:104`, que é bug). | produto §2.2, R7; `review.html:104` | restrição | E9.T4 |

---

## Domínio 2 · Áreas de vida & Roda da Vida (5 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-014 | A Roda da Vida tem **exatamente 8 áreas fixas**: Saúde, Mente, Carreira, Finanças, Propósito, Produtividade, Relacionamentos, Casa. | produto §1.2; `landing.html:42-49`; discovery §2.3 | restrição | E4.T1 |
| RN-015 | Uma área fora da allowlist de 8 é **rejeitada com HTTP 422**. | breakdown E4.T1 (AC) | restrição | E4.T1 |
| RN-016 | Cada área ativa tem **exatamente 1 mentor** (relação 1:1). | discovery §0, §4.1; produto §1.2 | restrição | E5.T3 |
| RN-017 | O MVP ativa entre **1 e 3 áreas** por usuário (não as 8 simultâneas). | master §2; breakdown E3.T2 | restrição | E3.T2 |
| RN-018 | `LifeArea` é única por `(userId, key)` — não há duas instâncias da mesma área para o mesmo usuário. | backend §1.3 (`@@unique([userId, key])`) | restrição | E1.T5 |

---

## Domínio 3 · Agentes (8 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-019 | O time é composto por **Yumi** (anfitriã/orquestradora única) + **1 mentor por área** + **até 3 especialistas por mentor**. | discovery §0, §4.2; produto §1.2 | restrição | E5.T2 |
| RN-020 | Yumi é o roteador: onboarding/comando geral → Yumi; tema de área → Mentor da área; tópico estreito → Specialist. | backend §3.2; breakdown E5.T2 | processo | E5.T2 |
| RN-021 | Roteamento e identidade de agente usam `agent_id`/`agentKey` (UUID/slug estável), **NUNCA** o nome de exibição (há colisões de nome). | backend §3.2; master §3; breakdown E5.T2 (AC) | restrição | E5.T2 |
| RN-022 | Cada especialista reporta a **exatamente 1 mentor** (reporting line explícita). | discovery §4.2; backend §1.3 (`Specialist.mentorId`) | restrição | E5.T3 |
| RN-023 | A persona de um agente é **composição de dados** (SOUL-base ⊕ SOUL-área derivada de `Mentor` ⊕ estado ⊕ memória), não um arquivo por agente. | backend §3.2; breakdown E5.T3 | derivação | E5.T3 |
| RN-024 | O check-in de um mentor inclui **apenas o estado estruturado da sua área** (não das outras áreas). | backend §3.2; breakdown E5.T3 (AC) | restrição | E5.T3 |
| RN-025 | A SOUL-base (constituição/postura/frameworks/regras invioláveis) é **compartilhada** por todos os agentes. | backend §3.2; `SOUL.md:44-50` | restrição | E5.T3 |
| RN-026 | Todo agente tem nome de exibição; a **fonte** do nome (fábrica vs usuário nomeia via Yumi) é **DA-4** e **não** afeta o `agent_id` (que é sempre estável). | produto DA-5; discovery §10.8; breakdown DA-4 | derivação | E5.T1 |

---

## Domínio 4 · Metas & Hábitos (11 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-027 | Metas e hábitos são **co-criados por conversa** com o mentor/Yumi (4DX WIG + Hábitos Atômicos), não por formulário. | produto §6.1; ux J2.2; discovery §5.2 | processo | E4.T2 |
| RN-028 | Toda meta tem **exatamente 1 mentor atribuído** (zero meta órfã). | ux J2 (AC); backend §1.3; breakdown E4.T2 (AC) | restrição | E4.T2 |
| RN-029 | O progresso da meta é um inteiro entre **0 e 100**. | backend §1.3 (`Goal.progress 0-100`) | restrição | E4.T2 |
| RN-030 | Cada meta comporta **no máximo 3 hábitos-lead** (Miller). | ux J2 (AC); `goals.html:309-326` | restrição | E8.T3 |
| RN-031 | O check-in é **idempotente por (hábito, dia)**: a mesma confirmação no mesmo dia não gera 2º check-in. | breakdown E4.T3 (AC); ux §5 | restrição | E4.T3 |
| RN-032 | `Checkin.kind` ∈ {MORNING, EVENING, WEEKLY, HABIT}. | backend §1.3 (`CheckinKind`); breakdown E4.T3 | restrição | E4.T3 |
| RN-033 | Confirmação de hábito por fonte real grava o `confirmedBySourceId` (o `Signal` que confirmou). | backend §1.3; ux J3.2; breakdown E4.T3 (AC) | derivação | E4.T3 |
| RN-034 | O `streak` incrementa a cada dia de cumprimento consecutivo e **reseta** ao quebrar. | backend E4.T3 (AC); `habits.html:195` | cálculo | E4.T3 |
| RN-035 | Confirmação automática por fonte é o caminho padrão (sem checkbox), **mas** todo hábito tem override manual "marquei/não fiz" em **≤1 toque**. | ux J3.2, J3.4, R7; breakdown E8.T3 (AC) | autorização | E8.T3 |
| RN-036 | Se a fonte não reporta, o hábito fica "pending/sem dado" (**não** vira "missed" automaticamente) e oferece confirmação manual. | ux §6.3, J3.4 | processo | E8.T3 |
| RN-037 | O estado nunca exibe dado falso/hardcoded; usuário novo vê **empty state real** (streak 0, sem metas, sem ring falso). | ux §6.1; breakdown E4.T4, E8.T2 (AC) | restrição | E8.T2 |

---

## Domínio 5 · Coach WhatsApp (10 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-038 | WhatsApp é o **canal principal** do coach; a web é painel-espelho (read-mostly) do estado. | ux §5; master §2 | derivação | E6.T3 |
| RN-039 | A cadência proativa é: briefing Yumi **07:30** · check-in por mentor · fechamento de hábitos **~21:00** · review semanal **segunda**. | backend §4.2; discovery §6.2; breakdown E6.T3 | processo | E6.T3 |
| RN-040 | A cadência de cada mentor vem de `Mentor.cadenceCron` (horários distintos por área). | backend §4.2; discovery §4.3; breakdown E6.T3 | derivação | E6.T3 |
| RN-041 | "Não perturbe" **22h–07h**: nenhum envio proativo dentro dessa janela (timezone do usuário). | backend §4.2; discovery §6.2; ux J5.4; breakdown E6.T4 | restrição | E6.T4 |
| RN-042 | Yumi **consolida** N mentores em 1 briefing (batch de cadência), em vez de N mensagens isoladas. | backend §4.2; breakdown E6.T4 | processo | E6.T4 |
| RN-043 | Fim de semana tem cadência **reduzida**. | produto R4; `settings.html:257`; breakdown E6.T4 | restrição | E6.T4 |
| RN-044 | Mensagem inbound do WhatsApp é **idempotente por `providerMsgId`** (dedup em retry — não gera 2ª resposta/check-in). | backend §4.3; breakdown E6.T2 | restrição | E6.T2 |
| RN-045 | Uma recomendação tem **status global único** (não por canal); aceitá-la num canal reflete no outro em **≤1 ciclo**, sem dupla-cobrança WhatsApp↔web. | ux §5; breakdown E8.T5 | processo | E8.T5 |
| RN-046 | **100%** dos eventos proativos do WhatsApp têm entrada correspondente no feed web (`activity`). | ux §5 (AC) | restrição | E8.T5 |
| RN-047 | `Recommendation.status` ∈ {PENDING, ACCEPTED, IGNORED}. | backend §1.3 (`RecStatus`) | restrição | E8.T5 |

---

## Domínio 6 · Consentimento & LGPD (12 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-048 | A base legal para dado de saúde é **consentimento específico e destacado** (LGPD art. 11, I); o aceite genérico de termos é **insuficiente**. | regulatorio §2.2, §3.1 | restrição | E2.T4 |
| RN-049 | O consentimento é **granular por finalidade/tipo de dado, opt-in** (desmarcado por default), registrado individualmente com **versão do texto + finalidade + timestamp + hash**. | regulatorio §3.2; backend §1.3 (`Consent`); breakdown E2.T4 (AC) | restrição | E2.T4 |
| RN-050 | O consentimento é **GATE de coleta**: sem consent ativo, a ingestão de dado sensível é **bloqueada no backend** (não só na UI). | regulatorio A1, §6; breakdown E2.T5 (AC) | autorização | E2.T5 |
| RN-051 | Revogar consentimento seta `revokedAt` e **corta a ingestão daquela finalidade em tempo real**. | regulatorio §3.3, A1; breakdown E2.T4, E2.T5 | processo | E2.T5 |
| RN-052 | O consentimento de saúde é **prévio ao tratamento**: registrado ANTES da Yumi processar/armazenar qualquer relato de saúde. | ux §4 (camada 1); regulatorio §3.2; breakdown E3.T4 (AC) | processo | E3.T4 |
| RN-053 | O consentimento é **revogável a ≤2 toques** de qualquer tela (Configurações › Privacidade). | ux §4 | autorização | E2.T6 |
| RN-054 | O titular tem direito a **export** (portabilidade JSON) e **hard delete em cascata** (inclui blobs + memória do agente). | regulatorio §3.3; breakdown E2.T6 (AC) | processo | E2.T6 |
| RN-055 | O canal do DPO (`dpo@ktana.ai`) é **visível** (Configurações › Privacidade, rodapé, Política). | regulatorio §5.1; breakdown E2.T6 | restrição | E2.T6 |
| RN-056 | Camada 3 (**just-in-time**): no ato de conectar cada fonte, reapresentar a finalidade específica declarando **o que é e o que NÃO é lido**. | regulatorio §3.2 (camada 3); breakdown E7.T2 (AC) | processo | E7.T2 |
| RN-057 | A tela `review` exige **checkbox de saúde dedicado** (art. 11), separado do "compreendi avisos"; o botão "Ativar" fica **disabled** até todos os consentimentos obrigatórios marcados. | ux J1.6-1.7; breakdown E3.T5 (AC) | restrição | E3.T5 |
| RN-058 | Nenhuma tela pode afirmar "**não armazena dados**" (o produto é stateful); a política real declara armazenamento **consentido, cifrado, no Brasil**. | regulatorio A7; ux R4; breakdown E9.T4; `connect.html:493` | restrição | E9.T4 |
| RN-059 | O aceite de termos (camada 1) libera **apenas** uso básico (conta + chat de coaching sem dado sensível); saúde **não** é consentida nessa camada. | regulatorio §3.2 (camada 1) | autorização | E3.T4 |

---

## Domínio 7 · Saúde (12 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-060 | O produto **NÃO é dispositivo médico (SaMD) nem ato médico**: não diagnostica, não prescreve, não detecta doença — organiza, sinaliza e educa. | regulatorio §0, §1.1-1.2 | restrição | E5.T6 |
| RN-061 | Guardrail **server-side** bloqueia linguagem diagnóstica/prescritiva (não confiar no system prompt). | regulatorio A5, §4.2; breakdown E5.T6 (AC) | autorização | E5.T6 |
| RN-062 | Protocolo de crise: detecção de ideação suicida/emergência → resposta padrão **CVV 188** (emocional) / **SAMU 192 / Bombeiros 193** (médica) + encaminhamento; evento **auditado**. | regulatorio §4.3, A5; breakdown E5.T6 | processo | E5.T6 |
| RN-063 | No MVP, as **únicas fontes de saúde** permitidas são **Oura + Google Calendar** (biometria de sono/atividade + agenda). | breakdown §0.1 (reconciliação); master §2 | restrição | E7.T1 |
| RN-064 | **FORA do MVP** (fontes/tratamentos vedados na Fatia 1): laudo médico OCR, áudio-ambiente/microfone, análise de conversa de terceiros, perfil psicológico clínico, voz IA. | regulatorio §7.2; breakdown §0.1 | restrição | — (fora MVP) |
| RN-065 | Só se trata o **autorregistro consentido do próprio titular**; jamais coleta do teor de mensagens de **terceiros**. | regulatorio §2.4; breakdown reconciliação | restrição | E7.T2 |
| RN-066 | A ingestão de saúde é **minimizada**: só campos/features necessários à finalidade (ex.: duração de sono, **não** ECG bruto); não persistir stream bruto. | regulatorio A6; backend §1.2; breakdown E7.T3 (AC) | restrição | E7.T3 |
| RN-067 | Dado sensível de saúde é **cifrado** (AES-256-GCM envelope, DEK por tenant, KEK no Vault) e **fisicamente segregado** (`health_*`); TLS 1.3. | regulatorio A2; seguranca §3.1; breakdown E7.T4 (AC) | restrição | E7.T4 |
| RN-068 | A ingestão de `Signal` é **idempotente por (source, metric, ts)**. | backend §5.3; breakdown E7.T3 (AC) | restrição | E7.T3 |
| RN-069 | Tokens OAuth das fontes de saúde **nunca vão ao front**; ficam cifrados at-rest, por tenant, server-side. | breakdown E7.T1 (AC); seguranca §1 | restrição | E7.T1 |
| RN-070 | O cruzamento de dados ("cérebro cruzado") é permitido **dentro do mesmo titular**; **proibido** cruzar dados entre titulares diferentes. | regulatorio §5.4 | autorização | E5.T4 |
| RN-071 | O disclaimer nuclear ("IA não substitui profissional; não diagnostica, não prescreve") está presente em **toda tela sensível**, com CVV 188/SAMU 192 legíveis (contraste ≥7:1). | regulatorio §4, §8; `area-saude.html:616`; ux §7; breakdown E9.T5 | restrição | E9.T5 |

---

## Domínio 8 · Multi-tenant & Segurança (14 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-072 | `tenant_id`/`user_id` vêm **SEMPRE da sessão server-side** — nunca de URL, query ou payload do front. | seguranca §2; backend §1.1; regulatorio A3; breakdown E2.T3 (AC) | restrição | E2.T3 |
| RN-073 | Toda tabela com dado de pessoa tem `tenant_id NOT NULL` + **RLS default-deny**; query sem `SET LOCAL app.current_tenant` retorna **0 linhas**. | backend §1.1; breakdown E1.T5, E1.T6 (AC) | restrição | E1.T6 |
| RN-074 | Nenhum endpoint retorna dados **cross-tenant** (teste BOLA usuário A → dado de B = 403/404). | seguranca §2; regulatorio A3; breakdown E2.T3, E10.T6 | restrição | E2.T3 |
| RN-075 | A memória do agente é **namespaced por `tenant:user:agent`**; recall sempre `WHERE user_id = session.user_id` (corrige o recall global `agent_id=ktana`). | backend §3.3; seguranca P0-6; breakdown E5.T4 (AC) | restrição | E5.T4 |
| RN-076 | No MVP, `tenant` é **1:1 com `user`**, modelado desde o dia 1 para habilitar família/white-label sem migração destrutiva. | backend §1.1 | derivação | E1.T5 |
| RN-077 | A resolução de usuário do WhatsApp é por `phoneE164` contra canal verificado — o número **sozinho não é identidade** (remove `AUTHORIZED_NUMBER`). | backend §3.5; breakdown E5.T1 (AC) | restrição | E5.T1 |
| RN-078 | O webhook Evolution autentica por **HMAC SHA-256 do corpo + anti-replay** (timestamp/nonce) + IP allowlist; assinatura inválida = **200 sem processar**; token **nunca** na URL. | seguranca §5.3; backend §4.3; breakdown E6.T1 (AC) | restrição | E6.T1 |
| RN-079 | Todo evento sensível (login, consent, acesso a saúde, cessão a agente, envio proativo) gera **audit trail SHA-256 chain append-only**: `hash = sha256(hash_prev + canonical(payload))`, armazenando **só referências**, não conteúdo. | seguranca §4; regulatorio A4; breakdown E10.T3 (AC) | processo | E10.T3 |
| RN-080 | **Zero secret no bundle do front**; todo secret no Vault server-side; gate de CI **reprova build** com segredo/IP/porta interna no `.next/static`. | seguranca §1; master §4; breakdown E10.T1 (AC) | restrição | E10.T1 |
| RN-081 | Toda mutação (POST/PUT/PATCH/DELETE) exige **CSRF token**; sessão em cookie `__Host-` HttpOnly+Secure+SameSite=Lax; **zero token em localStorage**. | seguranca §9; backend §6.2; breakdown E2.T2, E2.T3 | restrição | E2.T3 |
| RN-082 | Dado do usuário/wearable/mensagem entra no LLM como **bloco delimitado rotulado** ("dado, não comando") — defesa de prompt-injection. | seguranca §6.2; breakdown E5.T5 (AC) | restrição | E5.T5 |
| RN-083 | **Zero PII/saúde em log** (mask IP, hash UA, deny-list health/message/laudo); não persistir conversa bruta. | seguranca §3.1, §7.2; breakdown E10.T5 (AC) | restrição | E10.T5 |
| RN-084 | Roteamento de modelo por tarefa: **haiku** para check-in/cobrança, **opus** para review/onboarding; dado sensível **minimizado** ao LLM. | backend §5.1; breakdown E5.T7 (AC) | derivação | E5.T7 |
| RN-085 | Rate-limit obrigatório: signup/verify **5/IP/h**; endpoints caros limitados por tenant; **lockout progressivo** por tentativas. | seguranca §4; backend §6.2; breakdown E2.T1 (AC) | restrição | E2.T1 |

---

## Domínio 9 · Onboarding (10 regras)

| ID | Enunciado | Origem | Tipo | Impacto |
|---|---|---|---|---|
| RN-086 | O onboarding conversacional (Yumi) conclui em **≤4 minutos** (5 passos: termos → nome → rotina → áreas → proposta/ativar). | ux J1 (AC); master §2 | restrição | E3.T1 |
| RN-087 | Os termos são a **primeira mensagem obrigatória**; o input fica **disabled** até o aceite; **nenhum dado é coletado antes** do aceite dos termos. | ux J1.1-1.2; breakdown E3.T1, E3.T3 (AC) | processo | E3.T1 |
| RN-088 | O aceite dos termos gera **registro persistido** (`user_id`, versão dos termos, timestamp). | ux J1.2 (AC) | processo | E3.T2 |
| RN-089 | O micro-consent de saúde é **inline e prévio**: ao tocar o chip "Saúde" ou revelar dado de saúde, consent específico de **1 toque** antes do processamento. | ux §4 (camada 1); breakdown E3.T4 (AC) | processo | E3.T4 |
| RN-090 | Nunca mais de **8 opções simultâneas** na tela (Hick); os chips de área são exatamente 8. | ux J1 (AC), §8.1 | restrição | E3.T3 |
| RN-091 | O botão "Confirmar áreas" **só age com ≥1 área** selecionada. | ux J1.4 | restrição | E3.T3 |
| RN-092 | O gate `activate` só ativa com **todos os consentimentos obrigatórios**; cria 1-3 áreas + mentor + especialistas; registra consents; agenda 1º check-in **07:30**; gera audit event. | breakdown E3.T2 (AC); ux J1.8 | processo | E3.T2 |
| RN-093 | **Zero campo** coleta RG/CPF na Fase 1 (minimização, LGPD art. 6º III). | ux J1 (AC); regulatorio §2.3 | restrição | E3.T1 |
| RN-094 | O signup exige **idade ≥18** (gate); menor de 18 é **bloqueado**. | regulatorio A8; breakdown E2.T1 (AC) | autorização | E2.T1 |
| RN-095 | **Ativação** (métrica-chave) só conta quando o usuário **recebe E responde** o 1º check-in WhatsApp das 07:30 — não basta ativar o time. | produto §4.2; `review.html:276` | derivação | E3.T2 |

---

## Sumário de cobertura

| # | Domínio | Regras | Faixa de IDs |
|---|---|---|---|
| 1 | Planos & Cobrança | 13 | RN-001 → RN-013 |
| 2 | Áreas de vida & Roda da Vida | 5 | RN-014 → RN-018 |
| 3 | Agentes | 8 | RN-019 → RN-026 |
| 4 | Metas & Hábitos | 11 | RN-027 → RN-037 |
| 5 | Coach WhatsApp | 10 | RN-038 → RN-047 |
| 6 | Consentimento & LGPD | 12 | RN-048 → RN-059 |
| 7 | Saúde | 12 | RN-060 → RN-071 |
| 8 | Multi-tenant & Segurança | 14 | RN-072 → RN-085 |
| 9 | Onboarding | 10 | RN-086 → RN-095 |
| **—** | **TOTAL** | **95** | **RN-001 → RN-095** |

**Distribuição por tipo:** restrição (dominante · limites de valor/estado), processo (fluxos obrigatórios), derivação (decisões/estados derivados), autorização (quem/o quê pode agir), cálculo (streak, cotas).

**Regras de trava fora-do-MVP (são regras, não omissões):** RN-010 (voz), RN-011 (GUNDAN/BAKUFU sem venda), RN-064 (fontes/tratamentos de saúde vedados na Fatia 1).

**Dependências de decisão aberta (estrutura travada, valor pendente do Julio):** RN-006 (DA-7 · ação vs chat), RN-026 (DA-4 · naming), RN-073/RN-076 (DA-5 · RLS shared-schema).

---

## Rastreabilidade (regra → validação)

Cada RN aponta para a tarefa (`E?.T?`) que a implementa **e** cujo critério de aceite a valida — em `BREAKDOWN-MVP-v1.md §2/§5`. Nenhuma RN sem impacto mapeado. Regra do PO: uma RN sem tarefa de implementação é regra órfã (erro de escopo); uma tarefa sem RN de origem é feature inventada (erro de invenção). Este catálogo é o elo de conformidade entre os dois.

**Fim do catálogo — v1.**
