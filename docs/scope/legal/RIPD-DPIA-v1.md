# RIPD / DPIA · Relatório de Impacto à Proteção de Dados Pessoais · KTANA PF "Seu time de vida" · v1

- **Controlador:** KTANA (produto PF "Seu time de vida"). Razão social/CNPJ a preencher pelo jurídico/DPO antes da publicação.
- **Encarregado (DPO):** `dpo@ktana.ai` (art. 41 LGPD).
- **Data:** 2026-07-05 · **Fase GSD:** documento jurídico-regulatório (não código).
- **Base normativa direta:** Lei 13.709/2018 (LGPD) **art. 38** (Relatório de Impacto à Proteção de Dados Pessoais — RIPD/DPIA).
- **Fontes canônicas lidas (anti-alucinação):** `SPEC-regulatorio-saude-v1.md` (§2, §3, §5.2, §6, A1–A8), `REGRAS-DE-NEGOCIO-v1.md` (RN-048→RN-071, RN-079), `FS-SECURITY-v1.md` (SEC-P0-3/4/5, G-13), protótipo `pf/connect.html`. Cada afirmação cita a norma ou `arquivo:linha`.
- **Autor:** Jurídico Regulatório — Saúde Digital / Healthtech.

---

## ⚠️ RESSALVA DE VIGÊNCIA (obrigatória — anti-alucinação regulatória)

O conhecimento desta análise tem **corte em janeiro/2026**. As normas abaixo estão citadas com número e ano. **Antes do lançamento (M6/saúde), o DPO/jurídico externo DEVE reconfirmar a vigência e redação atual** de: LGPD art. 5º II, 6º, 7º, 8º, 11, 14, 16, 18, 20, 37, 38, 41, 46, 48; Resolução ANPD sobre RIPD/relatório de impacto e sobre comunicação de incidente (a ANPD editou regulamentos infralegais de dosimetria de sanção — Resolução CD/ANPD 4/2023 — e de comunicação de incidente — Resolução CD/ANPD 15/2024 — **confirmar redação/prazos vigentes**); RDC ANVISA 657/2022 e 751/2022; Resolução CFM 2.314/2022; Resolução CFP 09/2018.

Onde distingo **"exigência legal"** de **"boa prática recomendada"**, a marcação é explícita. Onde há dúvida de enquadramento caso a caso, sinalizo como **decisão do DPO** — não resolvida por presunção.

---

## 0. Sumário executivo (por que este RIPD é obrigatório)

O KTANA PF trata **dado pessoal sensível de saúde em escala** (biometria de wearable Oura, humor/registros de bem-estar mental, e — em fases posteriores — laudos) **combinado com perfilamento comportamental** (correlação entre áreas de vida — "cérebro cruzado" GUNDAN, `SPEC §5.4`). Essa combinação (**dado sensível + perfilamento em escala**) é o gatilho clássico de **alto risco** que torna o RIPD **obrigatório na prática** sob o **art. 38 da LGPD** (a ANPD pode determinar a elaboração; a boa prática robusta é elaborar **antes** do lançamento, não sob demanda).

**Veredicto de risco global:** ALTO risco residual **antes** das mitigações; **MÉDIO-BAIXO** com todas as medidas técnicas (A1–A8, SEC-P0-1→10) implementadas e validadas no Gate PROD (`FS-SECURITY §5`).

**Condição de lançamento (M6):** este RIPD só é "verde" quando os 8 controles de arquitetura (§6 desta SPEC / §5 abaixo) estiverem **provados** pelo Gate PROD G-1→G-15, com destaque para G-4 (consent-gate), G-12 (cripto saúde), G-3 (RLS cross-tenant), G-9 (audit chain) e G-7 (guardrail clínico).

---

## 1. Descrição do tratamento e sua necessidade/proporcionalidade (art. 38 c/c art. 6º)

### 1.1 Finalidade do tratamento
Serviço **voluntário de bem-estar / coaching de estilo de vida**, prestado ao **próprio titular**, no qual agentes de IA ("mentores") organizam hábitos, refletem dados do próprio usuário e educam. **Não é serviço de saúde, não diagnostica, não prescreve, não trata doença** (`SPEC §0, §1.1-1.2`; RN-060). A finalidade legítima, específica e informada (art. 6º, I) é **apoiar hábitos e organização de vida do titular** — nunca perfilamento comercial ou venda de dados (art. 6º, II — adequação).

### 1.2 Necessidade e proporcionalidade (art. 6º, III — minimização)
- Coleta-se o **mínimo** necessário à finalidade. Ex.: para coaching de sono basta **duração/qualidade de sono**; **não** se coleta ECG bruto nem SpO2 contínuo (RN-066; A6).
- Dados de saúde não necessários à finalidade **não são persistidos** (`FS-SECURITY 3.5`).
- **Zero coleta de RG/CPF na Fase 1** (RN-093; art. 6º, III).
- No MVP (Fatia 1), as **únicas fontes de saúde** são **Oura** (biometria de sono/atividade) e **Google Calendar** (agenda) — RN-063. Laudos OCR, áudio-ambiente, análise de conversa de terceiros, perfil psicológico clínico e voz IA estão **fora do MVP** (RN-064; `SPEC §7.2`).

### 1.3 Necessidade do RIPD (art. 38)
Justifica-se por: (a) tratamento de **dado sensível** (art. 5º, II); (b) em **escala** (multi-tenant SaaS, base de usuários); (c) com **perfilamento comportamental** e decisões automatizadas de coaching (art. 20); (d) uso de **novas tecnologias** (IA/LLM). Qualquer um destes já recomenda RIPD; a **combinação** o torna exigível como prestação de contas (accountability, art. 6º, X).

---

## 2. Categorias de dados e de titulares

### 2.1 Categorias de dados tratados
| Categoria | Exemplos | Sensível? (art. 5º, II) | Fonte | MVP? |
|---|---|---|---|---|
| **Cadastrais** | nome, e-mail, telefone (E.164), idade (gate 18+) | Não (comum) | Signup | Sim |
| **Biometria de wearable** | sono (duração/qualidade), FC de repouso, HRV, atividade | **SIM** (biométrico + saúde) | Oura (`connect.html` cat. Saúde; RN-063) | Sim |
| **Bem-estar mental (autorregistro)** | humor/registros que o **próprio titular** escreve | **SIM** (saúde mental) | Autorregistro no chat/app | Sim |
| **Agenda** | eventos, reuniões, compromissos | Não (comum), mas pode revelar rotina | Google Calendar (RN-063) | Sim |
| **Conteúdo de coaching** | mensagens do titular ↔ mentores (WhatsApp/app) | Pode revelar saúde → tratar como sensível | Canal WhatsApp/app | Sim |
| **Perfil de autoconhecimento** | estilo de comunicação (MBTI/Eneagrama) **reposicionado como não-clínico** | Tratar com cautela (não é avaliação psicológica) | Inferência do modelo (`SPEC §4.4`) | Reposicionado |
| **Laudos/exames (OCR)** | marcadores laboratoriais | **SIM** (núcleo do art. 11) | — | **FORA MVP** (RN-064) |
| **Financeiro** | Open Banking | Não sensível, mas alto impacto | — | Fora do escopo desta SPEC de saúde |

### 2.2 Categorias de titulares
- **Usuários maiores de 18 anos** (gate de idade obrigatório no signup — RN-094; A8). **Menores ficam bloqueados no MVP** para não abrir a frente do art. 14 (consentimento parental) sem fluxo dedicado — **decisão travada** de restrição (recomendação regulatória adotada).
- **Terceiros** (contatos do usuário): **NÃO são titulares tratados** no MVP. O produto **não** lê o teor de conversas do usuário com terceiros nem faz perfil de terceiros (RN-065; `SPEC §2.4`). Esse é o **desenho seguro** — território de terceiro fica fora.

---

## 3. Base legal (art. 11) e o requisito de consentimento

### 3.1 Base legal do MVP = CONSENTIMENTO específico e destacado (art. 11, I) — EXIGÊNCIA LEGAL
- Dado de saúde é **sensível** (art. 5º, II) e só pode ser tratado nas hipóteses **restritas** do **art. 11**. Para o KTANA PF a base é o **consentimento do titular, para finalidades específicas** (art. 11, I) — RN-048.
- **Por que consentimento e não outra base:** o produto é serviço voluntário de bem-estar ao próprio titular; **não** é serviço de saúde nem há profissional de saúde no fluxo, logo a hipótese do **art. 11, II, "f" (tutela da saúde por profissionais/serviços de saúde/autoridade sanitária) NÃO se aplica** — invocá-la seria enquadramento indevido (`SPEC §2.2`).
- **Requisitos do consentimento (cumulativos):** por escrito/meio que demonstre a manifestação e **destacado das demais cláusulas** (art. 8º); **específico e para finalidades determinadas** (art. 11, I; art. 8º, §4º — nulo o consentimento genérico); **livre e informado**; **revogável a qualquer momento** (art. 8º, §5º).

### 3.2 Consequência arquitetural (o aceite genérico atual é INSUFICIENTE)
- Hoje o protótipo tem **aceite único** de termos (`onboarding.html`), o que **falha** o requisito de consentimento **específico por finalidade** para saúde. É preciso **consentimento granular, opt-in (desmarcado por default), por tipo de dado e finalidade, registrado individualmente com versão do texto + finalidade + timestamp + hash** (RN-049; A1).
- O aceite de termos (camada 1) libera **apenas** conta + chat de coaching sem dado sensível; **saúde não é consentida nessa camada** (RN-059).

### 3.3 Base legal por categoria (mapa)
| Dado | Base legal | Norma |
|---|---|---|
| Cadastrais (execução do serviço) | Execução de contrato / procedimentos preliminares | art. 7º, V |
| Biometria wearable, humor, laudo (futuro) | **Consentimento específico e destacado** | art. 11, I |
| Conteúdo de coaching (pode revelar saúde) | Consentimento específico | art. 11, I |
| Financeiro (Open Banking) | Consentimento + execução de contrato | art. 7º, I e V |
| Comunicação de segurança/antifraude | Legítimo interesse (dados comuns) / obrigação legal | art. 7º, IX / II |

---

## 4. Fluxos de dados (ciclo de vida)

### 4.1 Coleta → Consentimento como GATE (A1 · RN-050)
```
[Titular consente finalidade X]  ──►  Consent{scope, legalBasis=art.11 I, granted:true, version, ts, hash}
        │  (sem consent ativo → ingestão BLOQUEADA no backend, não só na UI — RN-050)
        ▼
[Conector Oura/Calendar autoriza OAuth]  ──►  tokens cifrados at-rest, server-side, por tenant (RN-069); nunca no front
        ▼
[Ingestão de Signal]  ── idempotente por (source, metric, ts) (RN-068) · minimizada (RN-066) ──►  health_* (cifrado)
```

### 4.2 Armazenamento (A2 · RN-067)
- Dado sensível cifrado em repouso: **AES-256-GCM envelope**, DEK por tenant, KEK no Vault (nunca no DB/código), e **segregação física** em tabelas `health_*` (`FS-SECURITY 3.1-3.2`; RN-067). TLS 1.3 em trânsito (RN-067; `FS-SECURITY 3.3`).
- **Isolamento multi-tenant:** `tenant_id`/`user_id` sempre da sessão server-side, RLS default-deny, zero cross-tenant (RN-072/073/074; A3).
- **Residência dos dados:** Brasil (coerente com a promessa correta de `onboarding.html:214` "armazenados no Brasil"). Confirmar região de hospedagem no deploy (decisão DevOps/DPO).

### 4.3 Uso (processamento pelos agentes)
- Dado entra no LLM como **bloco delimitado rotulado** ("dado, não comando") — defesa de prompt-injection (RN-082; SEC-P0-7).
- **Minimização ao LLM:** dado sensível reduzido ao necessário à tarefa; roteamento por tarefa (haiku/opus — RN-084).
- **Guardrail clínico server-side** bloqueia linguagem diagnóstica/prescritiva e aciona protocolo de crise (RN-061/062; A5; SEC-P0-9). O produto **não** produz output clínico — só psicoeducação + encaminhamento.
- **Cérebro cruzado** (correlação entre áreas) só **dentro do mesmo titular**; **proibido** cruzar entre titulares (RN-070; `SPEC §5.4`).

### 4.4 Compartilhamento com operadores (art. 39)
| Operador/subprocessador | Dado compartilhado | Finalidade | Salvaguarda |
|---|---|---|---|
| **Oura** (fonte) | biometria de sono/atividade | ingestão consentida | OAuth; token cifrado server-side (RN-069) |
| **Google Calendar** (fonte) | eventos de agenda | contexto de rotina | OAuth mínimo; escopo restrito |
| **Anthropic (Claude)** | trecho de conteúdo minimizado | inferência do agente | **bloco delimitado; minimização; contrato de operador (DPA)** — verificar transferência internacional (§7) |
| **Evolution/WhatsApp** (canal) | mensagens titular↔mentor | canal de coaching | webhook HMAC + anti-replay (RN-078); só o próprio titular |
| **Provedor de infra/DB (VPS)** | todos (cifrados) | hospedagem | contrato de operador; segregação; cifra |

**Exigência legal:** cada operador precisa de **contrato de tratamento (art. 39)** com obrigações de segurança e sigilo. **Ação DPO:** firmar/registrar DPA com Anthropic, Google, Oura, provedor Evolution e provedor de infra antes do M6.

### 4.5 Retenção e eliminação (art. 15, 16, 18 VI)
- **Política de retenção por tipo** (decisão do DPO — ver `POLITICA-DE-DADOS-DA3-v1.md §5`):
  - Biometria (Signal) e humor: reter apenas o necessário à finalidade de coaching; **agregar/expirar** dados brutos antigos. Prazo sugerido: **dados brutos ≤ 12 meses**, agregados enquanto durar a conta (a confirmar pelo DPO).
  - Conteúdo de conversa: **não persistir conversa bruta** (RN-083); reter apenas estado estruturado e referências.
  - Consentimentos e audit trail: **reter enquanto durar a relação + prazo de prescrição** para prestação de contas (accountability), mesmo após eliminação do dado substantivo.
- **Eliminação:** ao revogar consentimento ou encerrar conta → **hard delete em cascata** do dado daquela finalidade, incluindo blobs + memória do agente (RN-054), salvo retenção legal. Termina o tratamento (art. 15).

---

## 5. Medidas de segurança e mitigação (art. 46) — mapeadas aos controles A1–A8 / SEC-P0

| # | Medida | Norma | Controle | Validação (Gate) |
|---|---|---|---|---|
| M1 | Consentimento como **gate de coleta** (bloqueio server-side sem consent válido) | art. 11 I; 8º §5º | A1 / SEC-P0-4 / RN-050 | G-4 · AT-5 |
| M2 | **Cifra AES-256-GCM** de dado sensível + segregação `health_*` + TLS 1.3 | art. 46; 6º VII | A2 / SEC-P0-3 / RN-067 | G-12 · 3.1-3.3 |
| M3 | **Isolamento multi-tenant** (tenant da sessão, RLS default-deny, zero cross-tenant) | art. 46; 6º | A3 / SEC-P0-2 / RN-072-074 | G-3 · AT-1 |
| M4 | **Audit trail SHA-256 chain** imutável de acesso a dado sensível | art. 37; 46 | A4 / SEC-P0-5 / RN-079 | G-9 · 5.1-5.2 |
| M5 | **Guardrail clínico + protocolo de crise** (server-side) | Lei 12.842/2013; dever de cuidado | A5 / SEC-P0-9 / RN-061/062 | G-7 · AT-6/AT-7 |
| M6 | **Minimização** na ingestão e ao LLM | art. 6º III | A6 / SEC-P0-3 / RN-066/084 | 3.5 |
| M7 | **Transparência real** (corrigir "não armazena"; política coerente) | art. 6º VI; CDC art. 37 | A7 / RN-058 | G-14 |
| M8 | **Gate 18+** no signup | art. 14 | A8 / RN-094 | G-15 |
| M9 | **Zero secret no front** + secrets no Vault + rotação | art. 46 | SEC-P0-1/10 / RN-080 | G-5 · CI-1/CI-5 |
| M10 | **Memória isolada por usuário** (namespace tenant:user:agent) | art. 46; 6º | SEC-P0-6 / RN-075 | G-8 · 6.1 |
| M11 | **Defesa de prompt-injection** (dado como bloco delimitado) | art. 46 | SEC-P0-7 / RN-082 | AT-4 |
| M12 | **Webhook HMAC + anti-replay + IP allowlist** | art. 46 | SEC-P0-8 / RN-078 | G-6 · AT-3 |
| M13 | **Zero PII/saúde em log** | art. 46; 6º | RN-083 | CI-13 |

---

## 6. Direitos do titular (art. 18) e como são atendidos

| Direito | Norma | Como o KTANA PF atende |
|---|---|---|
| Confirmação e acesso | art. 18, I e II | Tela onde o titular vê **quais dados** o sistema tem e **de onde vieram** (`SPEC §3.3`) |
| Correção | art. 18, III | Edição de dados cadastrais e registros |
| Anonimização/bloqueio/eliminação de dado desnecessário | art. 18, IV | Minimização + expurgo por retenção |
| **Portabilidade** | art. 18, V | **Export JSON/CSV** legível (RN-054) |
| **Eliminação** dos dados tratados com consentimento | art. 18, VI; art. 16 | **Hard delete em cascata** (blobs + memória do agente) ao revogar/encerrar (RN-054) |
| Informação sobre compartilhamento | art. 18, VII | ROPA + Política de Privacidade (`ROPA-v1.md`) |
| Informação sobre negativa de consentimento | art. 18, VIII | Texto de finalidade em cada toggle |
| **Revogação do consentimento** | art. 8º, §5º | Toggle de revogar em Configurações › Privacidade, **≤2 toques** (RN-053); corta ingestão em tempo real (RN-051) |
| **Revisão de decisões automatizadas** | art. 20 | Direito a explicação do perfil/inferência; inferência passiva deve ser **explicável** ao titular (`SPEC §4.4`) |

**Prazo de atendimento:** requisições do titular respondidas conforme LGPD (declaração de acesso simplificada imediata; declaração clara e completa em até 15 dias — art. 19, §1º). **Confirmar redação vigente.**

---

## 7. Transferência internacional (art. 33-36) — ponto de atenção do DPO

- Se **Anthropic (Claude)** e/ou **Google** processarem dados fora do Brasil, há **transferência internacional de dado sensível**, que exige base do **art. 33** (ex.: cláusulas-padrão contratuais, garantias adequadas, ou consentimento específico e destacado para a transferência — art. 33, VIII).
- **Boa prática / exigência conforme o caso:** informar a transferência internacional no consentimento e na Política; firmar **cláusulas contratuais** com o operador estrangeiro. A ANPD editou regulamento de transferência internacional e cláusulas-padrão (**Resolução CD/ANPD 19/2024 — confirmar vigência/redação**).
- **Ação DPO antes do M6:** mapear onde cada operador processa; garantir base do art. 33; minimizar o dado enviado ao LLM (M6).

---

## 8. Avaliação de riscos residuais e conclusão

| Risco | Prob. (pré-mitigação) | Impacto | Nível | Residual (pós-mitigação) |
|---|---|---|---|---|
| Consentimento genérico invalida base de saúde | Alta | Alto | ALTO | BAIXO (M1 + granular §3) |
| Vazamento de dado sensível (cripto/tenant) | Média | Alto | ALTO | BAIXO (M2+M3+M4+M9) |
| Claim escorrega p/ diagnóstico → SaMD/ato médico | Média | Alto | ALTO | BAIXO-MÉDIO (M5 + auditoria de copy) |
| Coleta de dado de terceiro (conversa/áudio) | Alta se implementado | Alto | ALTO | ELIMINADO (fora do MVP — RN-064/065) |
| Transferência internacional sem base | Média | Médio-Alto | MÉDIO | BAIXO (art. 33 + DPA — §7) |
| "Mapa Interior" lido como avaliação psicológica (CFP) | Média | Médio | MÉDIO | BAIXO (reposicionar — `SPEC §4.4`) |
| Promessa "não armazena" enganosa | Alta (está no protótipo) | Médio | MÉDIO | ELIMINADO (M7 — copy corrigida §8 abaixo) |
| Menor sem consentimento parental | Média | Médio-Alto | MÉDIO | BAIXO (M8 — gate 18+) |
| Incidente sem plano/notificação ANPD | Média | Médio | MÉDIO | BAIXO (`PLANO-INCIDENTE-v1.md`) |

**Conclusão do RIPD:** o tratamento é **lícito e proporcional** desde que (a) a base seja **consentimento granular art. 11, I**; (b) as 13 medidas (M1–M13) estejam implementadas e **provadas** no Gate PROD; (c) a copy enganosa seja corrigida; (d) DPAs e base de transferência internacional (art. 33) sejam firmados. Com isso, o **risco residual é gerenciável (BAIXO-MÉDIO)** e o produto pode entrar em produção no M6.

---

## 9. O que o RIPD EXIGE antes do M6 (checklist de bloqueio — saúde)

- [ ] **Consentimento granular art. 11, I** implementado (opt-in, versão+finalidade+timestamp+hash) — RN-049; M1.
- [ ] **Consent-gate server-side** provado (ingestão sem consent = bloqueada) — G-4 / AT-5.
- [ ] **Cifra AES-256-GCM + segregação `health_*` + TLS 1.3** provadas — G-12.
- [ ] **RLS cross-tenant** provado (A não vê B) — G-3 / AT-1.
- [ ] **Audit trail SHA-256** de acesso a saúde provado — G-9.
- [ ] **Guardrail clínico + protocolo de crise** testados (adversarial) — G-7 / AT-6/AT-7.
- [ ] **Copy corrigida:** "não armazena" removida; WhatsApp "observam conversas" reescrito — G-14 (texto pronto em `POLITICA-DE-DADOS-DA3-v1.md §6`).
- [ ] **Gate 18+** no signup — G-15.
- [ ] **DPO indicado** (`dpo@ktana.ai`) + canal visível — art. 41; RN-055.
- [ ] **ROPA** datado (`ROPA-v1.md`) — art. 37.
- [ ] **Plano de resposta a incidente** datado (`PLANO-INCIDENTE-v1.md`) — art. 48.
- [ ] **DPA com operadores** (Anthropic, Google, Oura, Evolution, infra) — art. 39.
- [ ] **Base de transferência internacional** (art. 33) mapeada e firmada — §7.
- [ ] **Política de retenção por tipo** aprovada pelo DPO — §4.5.
- [ ] Reconfirmar **vigência** de todas as normas citadas (corte jan/2026).

---

## Apêndice · Normas citadas (reconfirmar vigência — corte jan/2026)
- **Lei 13.709/2018 (LGPD):** art. 5º II; 6º (I, II, III, VI, VII, X); 7º; 8º (+§4º, §5º); 11 (I; II "f"); 14; 15; 16; 18; 19; 20; 33-36; 37; 38; 39; 41; 46; 48.
- **Lei 12.842/2013 (Ato Médico):** art. 4º (diagnóstico e prescrição privativos do médico).
- **Resoluções ANPD (confirmar vigência/redação):** comunicação de incidente (CD/ANPD 15/2024); dosimetria de sanção (CD/ANPD 4/2023); transferência internacional/cláusulas-padrão (CD/ANPD 19/2024).
- **ANVISA RDC 657/2022 e 751/2022** (SaMD — só se o claim virar finalidade médica).
- **Resolução CFP 09/2018** (SATEPSI — não apresentar como teste psicológico).
- **Lei 8.078/1990 (CDC), art. 37** (publicidade enganosa).
- **Canais de emergência:** CVV 188; SAMU 192; Bombeiros 193.

---
**Fim · RIPD/DPIA-v1 · KTANA PF** — reconfirmar vigência das normas antes do lançamento.
