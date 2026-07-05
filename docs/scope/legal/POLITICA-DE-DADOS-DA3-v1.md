# POLÍTICA DE DADOS · KTANA PF "Seu time de vida" · v1 — resolve a DA-3

- **Data:** 2026-07-05 · **Fase GSD:** decisão regulatória que fecha a **DA-3** (corrigir a copy "não armazena") + entrega a **copy final** para o front (E9.T4 / RN-058).
- **Base normativa:** LGPD (Lei 13.709/2018) art. 6º (I, III, VI, VII), 8º, 11 (I), 16, 18; CDC (Lei 8.078/1990) art. 37 (publicidade enganosa).
- **Fontes canônicas lidas:** `SPEC-regulatorio-saude-v1.md` (A7, §2.4, §3), `REGRAS-DE-NEGOCIO-v1.md` (RN-058, RN-065, RN-049→RN-054, RN-067), `FS-SECURITY-v1.md` (G-14, SEC-P0-3), `pf/connect.html:132, :493`.
- **Encarregado (DPO):** `dpo@ktana.ai`.

> **⚠️ Ressalva de vigência (corte jan/2026):** normas citadas devem ter vigência/redação reconfirmadas pelo DPO antes de publicar. Distingo exigência legal de boa prática ao longo do texto.

---

## 1. A DECISÃO DA-3 (resolvida)

**Problema (DA-3):** o protótipo afirma **"A KTANA não armazena seus dados. Consulta em tempo real."** (`connect.html:493`) e **"Seus mentores observam conversas"** (WhatsApp, `connect.html:132`). Ambas **conflitam com a realidade do produto** e com a LGPD.

**DECISÃO TRAVADA — o produto ARMAZENA dados, e isso é declarado com honestidade.** A frase "não armazena" é **falsa** frente à decisão de arquitetura (produto stateful, multi-tenant, com biometria e histórico) e configura **informação enganosa ao titular** — viola o dever de **transparência** (art. 6º, VI) e pode caracterizar **publicidade enganosa** (CDC art. 37). **Exigência legal:** remover/corrigir (A7; RN-058).

A política oficial passa a declarar, de forma verdadeira e verificável, que o KTANA PF **ARMAZENA** dados **com 5 salvaguardas**:

| # | Salvaguarda | Como se cumpre | Norma / Regra |
|---|---|---|---|
| **(a)** | **Consentimento específico e granular** | Cada tipo de dado sensível (wearable, humor, laudo futuro) tem um consentimento **próprio, opt-in (desmarcado por default)**, com finalidade declarada, registrado com versão+timestamp+hash. Aceitar termos ≠ consentir saúde. | art. 11, I; art. 8º · RN-048/049/059 |
| **(b)** | **Cifrado (AES-256)** | Dado sensível cifrado em repouso (**AES-256-GCM envelope**, chave por tenant no Vault) e em trânsito (**TLS 1.3**); segregado em tabelas `health_*`. | art. 46 · RN-067 · SEC-P0-3 |
| **(c)** | **Residência no Brasil** | Dados armazenados no Brasil (coerente com `onboarding.html:214`). Confirmar região no deploy. | art. 6º · boa prática de soberania |
| **(d)** | **Minimização** | Coleta-se só o necessário à finalidade (ex.: duração de sono, não ECG bruto); zero RG/CPF na Fase 1; conversa bruta não é persistida. | art. 6º, III · RN-066/083/093 |
| **(e)** | **Revogação e eliminação** | O titular revoga qualquer consentimento a ≤2 toques (corta a coleta em tempo real) e pode **exportar** (JSON/CSV) e **eliminar** (hard delete em cascata) seus dados. | art. 8º §5º; art. 18 V/VI; art. 16 · RN-051/053/054 |

---

## 2. O que o produto REALMENTE faz com conversas (corrige `connect.html:132`)

- O WhatsApp é o **canal de coaching**: o **próprio titular** conversa com seus mentores. Isso é legítimo (é o titular falando com o serviço).
- O que o produto **NÃO faz** e **nunca fará no MVP**: ler, analisar ou perfilar o **teor das conversas do usuário com terceiros**. Terceiros não consentiram e são titulares próprios — território vedado por padrão (RN-065; `SPEC §2.4`).
- **Exigência legal:** a copy "mentores observam conversas" deve ser reescrita para refletir que o usuário conversa **com** os mentores — não que os mentores vigiam conversas alheias.

---

## 3. Estrutura de consentimento (o que o front precisa implementar)

**Camada 1 — Termos + Política (art. 8º):** aceite de base que libera **só** conta + chat de coaching **sem** dado sensível (RN-059). Disclaimer nuclear ("IA, não substitui profissional").

**Camada 2 — Consentimento específico por finalidade (art. 11, I):** toggles independentes, **opt-in**, cada um com texto de finalidade próprio (ver §6 abaixo — textos prontos).

**Camada 3 — Just-in-time (RN-056):** no ato de conectar cada fonte (`connect.html`), reapresentar a finalidade e declarar **o que é e o que NÃO é lido**.

**Revogação (`settings.html` › Privacidade):** ≤2 toques, corta ingestão em tempo real, oferece eliminação (RN-051/053).

---

## 4. Direitos do titular (resumo para a Política pública)
Confirmação/acesso, correção, portabilidade (export JSON/CSV), eliminação (hard delete), revogação do consentimento, informação sobre compartilhamento, revisão de decisão automatizada (art. 18; art. 20). Canal: **`dpo@ktana.ai`** (art. 41; RN-055).

---

## 5. Política de retenção por tipo (decisão do DPO — valores a confirmar)
| Dado | Retenção sugerida | Eliminação |
|---|---|---|
| Biometria bruta (Signal) | ≤ 12 meses (agregar depois) | Ao revogar/encerrar |
| Humor/autorregistro | Enquanto durar a conta | Ao revogar/encerrar |
| Conteúdo de conversa | **Não persistir bruto**; só estado estruturado | Contínua |
| Consentimentos | Enquanto durar a relação + prazo prescricional (prova) | Preservado p/ accountability |
| Audit trail | Enquanto durar a relação + prazo legal | Append-only, não eliminável |
| Dado cadastral | Enquanto durar a conta + obrigações legais | Ao encerrar (salvo retenção legal) |

> Prazos são **decisão do DPO** — aqui está a estrutura; o número final precisa de validação jurídica antes do M6.

---

## 6. COPY CORRIGIDA — texto final pronto para o front (E9.T4 · RN-058/065)

> **Instrução ao dev:** substituir os textos abaixo **exatamente**. São texto final, não rascunho. Manter a **função** de revogação já existente ("revogar qualquer conexão a qualquer momento") — só corrigir a afirmação falsa de "não armazena".

### 6.1 Bloco de privacidade (substitui `connect.html:493`)
**REMOVER:**
> "A KTANA nao armazena seus dados. Consulta em tempo real. Voce pode revogar qualquer conexao a qualquer momento."

**USAR (texto final):**
> "Seus dados são armazenados no Brasil, com criptografia AES-256, e usados só para as finalidades que você autoriza. Coletamos o mínimo necessário. Você pode revogar cada conexão e apagar seus dados a qualquer momento, em Configurações › Privacidade."

**Versão curta (se o espaço exigir):**
> "Armazenamos no Brasil, cifrado, só com o seu consentimento — e você revoga e apaga quando quiser."

### 6.2 Descrição do WhatsApp (substitui `connect.html:132`)
**REMOVER:**
> "Seus mentores observam conversas e entendem contexto"

**USAR (texto final):**
> "Converse com seus mentores por aqui — este é o seu canal direto com o time"

### 6.3 Descrições de conectores que sugerem vigilância de terceiros (ajuste de claim — amarelo)
> **Nota ao dev/UX:** as descrições de Email ("Analisa padroes de comunicacao profissional" `:158`), redes sociais ("Analisa consumo visual" `:279`, "Detecta interesses" `:305`) e Spotify ("Detecta humor pela musica" `:429`) **não estão no MVP de saúde** e, se mantidas, devem deixar claro que analisam **o conteúdo do próprio titular**, nunca de terceiros, e sob consentimento específico. No MVP as **únicas fontes de saúde** são **Oura + Google Calendar** (RN-063) — os demais conectores de saúde/social ficam **fora** ou desabilitados. Recomendação: exibir só os conectores do MVP, ou marcar os demais como "em breve".

### 6.4 Micro-texto de consentimento granular (Camada 2 — usar nos toggles)
| Toggle (opt-in) | Texto de finalidade (final) |
|---|---|
| **Dados do Oura (sono e atividade)** | "Autorizo a KTANA a ler meus dados de sono e atividade do Oura para acompanhar meus hábitos. Não interpretamos isso como diagnóstico." |
| **Google Calendar** | "Autorizo a leitura da minha agenda para entender minha rotina e sugerir horários. Não lemos o conteúdo de convidados." |
| **Bem-estar mental (o que eu registro)** | "Autorizo acompanhar meu humor pelo que **eu** registro. Não é avaliação psicológica nem diagnóstico." |
| **Canal WhatsApp** | "Autorizo conversar com meus mentores pelo WhatsApp. Não lemos suas conversas com outras pessoas." |

### 6.5 Disclaimer nuclear (manter em toda tela sensível — RN-071)
> "A KTANA é uma IA de bem-estar. Não substitui profissional de saúde, psicologia ou finanças; não faz diagnóstico nem prescreve. Em crise emocional: **CVV 188** (24h). Emergência médica: **SAMU 192** / Bombeiros **193**."

---

## 7. Checklist de fechamento da DA-3 (para o build)
- [ ] `connect.html:493` substituído pelo texto de §6.1 (RN-058; G-14).
- [ ] `connect.html:132` substituído pelo texto de §6.2 (RN-065; G-14).
- [ ] Toggles de consentimento granular com textos de §6.4 (RN-049).
- [ ] Disclaimer nuclear §6.5 em toda tela sensível (RN-071).
- [ ] Conectores fora do MVP de saúde ocultos/"em breve" (RN-063/064) — §6.3.
- [ ] Canal DPO `dpo@ktana.ai` visível (rodapé + Configurações + Política) — RN-055.
- [ ] Política de retenção (§5) validada pelo DPO antes do M6.

---
**Fim · POLITICA-DE-DADOS-DA3-v1 · KTANA PF** — DA-3 resolvida: o produto **ARMAZENA** com consentimento, cifra AES-256, residência BR, minimização e revogação/eliminação. Copy corrigida pronta em §6.
