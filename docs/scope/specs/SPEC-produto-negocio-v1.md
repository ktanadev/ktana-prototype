# SPEC · PRODUTO / NEGÓCIO / PRICING · KTANA PF "Seu time de vida" — v1

- **Data:** 2026-07-04
- **Autor:** Analista de Produto (sessão FASE 1 · SPEC · recorte produto/negócio/pricing)
- **Tipo:** Documento de produto (NÃO é build, NÃO é código)
- **Fonte canônica:** protótipo `~/ktana-prototype/pf/` + Discovery `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md`
- **Regra anti-alucinação:** toda afirmação cita a tela `arquivo:linha`. Divergências entre telas são reconciliadas com fonte declarada, não inventadas. Números de custo LLM/unit economics ficam como **estrutura + placeholder** a validar pelo CTO — não invento $/token.
- **Escopo deste doc:** itens 1–7 do briefing (proposta+ICP, planos, feature matrix, KPIs, monetização/unit economics, priorização MVP, riscos). Modelo de dados, contratos API e arquitetura estão no Discovery §4/§7 e serão detalhados em SPEC técnica separada.

---

## 1. Proposta de valor + ICP

### 1.1 A promessa (do landing)
- **Nome/tagline:** "Seu time de vida." (`landing.html:33`).
- **Pitch:** *"Mentores e especialistas de IA que cuidam da sua saúde, mente, carreira e finanças — 24 horas por dia."* (`landing.html:34`).
- **Gancho de aquisição:** *"Primeiro assistente grátis, pra sempre"* (`landing.html:32`) + *"Sem cartão. Dois minutos."* (`landing.html:54`).
- **Frame de posicionamento (o insight central):** *"Cuide da sua vida como cuida do trabalho."* (`landing.html:53`). É a tese do produto: trazer para a vida pessoal a disciplina de gestão (metas, hábitos, check-in, review) que o público-alvo já aplica ao trabalho.
- **Mecanismo diferencial:** *"Cada uma [área] tem um mentor com cérebro treinado por referências reais."* (`landing.html:40`). Não é um chatbot genérico — é um **time de personas nomeadas**, cada uma ancorada em autores/metodologias reais (frameworks confirmados em `frameworks.html:228,271,314,357,400,443,486,529`).

### 1.2 O que o produto entrega (as 8 áreas)
Roda da Vida com 8 áreas, cada uma com card no landing (`landing.html:42-49`):
Saúde · Mente · Carreira · Finanças · Propósito · Produtividade · Relacionamentos · Casa.

Cada área = 1 mentor + até 3 especialistas (`review.html:126-153` mostra 3 áreas ativas com mentor + 3 especialistas cada → 3 mentores + 9 especialistas em `review.html:116`). No full (GUNDAN) = 8 mentores + 24 especialistas + Yumi orquestradora = 32 agentes (Discovery §0).

### 1.3 ICP (Ideal Customer Profile)
Derivado do arquétipo do protótipo e do frame "como cuida do trabalho":
- **Primário:** profissional/empreendedor 30-45 anos, alta renda, já organizado no trabalho e frustrado por não ter o mesmo sistema na vida pessoal. Arquétipo demo "Julio Cesar" (`settings.html:110`). Onboarding de exemplo no Discovery: "empreendedora, 34, ansiedade, sono/alimentação/finanças" (Discovery §1, `yumi.html`).
- **Sinal de fit:** já usa wearable (Apple Health conectado por default em `settings.html:202`), já usa WhatsApp como canal primário de vida (`settings.html:172` canal principal WhatsApp), valoriza referências de autoridade (Attia, Huberman, Newport, Sethi — `frameworks.html`).
- **Secundário (expansão BAKUFU):** núcleo familiar — "Compartilhar com família: membros da família veem metas e progresso" (`settings.html:273`), tier BAKUFU inclui "+ família" (`settings.html:324`).

### 1.4 Diferencial vs categoria
| Concorrente típico | O que faz | Onde KTANA PF difere (evidência protótipo) |
|---|---|---|
| Apps de hábito (Habitica, Streaks, Fabulous) | rastreiam hábitos que o usuário digita manualmente | KTANA **confirma hábito por fonte real** ("Apple Watch confirmou 22min", Discovery §5.3) e é **proativo por WhatsApp** (`review.html:276`), não passivo |
| Coaching/therapy chatbots genéricos (1 persona) | 1 assistente para tudo | **Time multi-mentor** nomeado, 1 por área, com cérebro de referências reais (`landing.html:40`, `frameworks.html`) + cruzamento entre áreas (SenseiIA, tier GUNDAN "cérebro cruzado" `settings.html:319`) |
| Apps de meditação/finanças isolados | 1 vertical | **8 áreas integradas** sob orquestração única (Yumi), canal único (WhatsApp) |

**Wedge de aquisição:** o tier grátis "pra sempre" com 1 mentor (`landing.html:32`, `settings.html:298`) = custo de entrada zero, hábito diário via WhatsApp, upsell natural quando o usuário quer a 2ª/3ª área.

---

## 2. Modelo de planos (reconciliação da divergência)

### 2.1 A divergência encontrada
- **`settings.html:296-329` (aba Plano)** define **4 tiers**: RONIN grátis, BUSHI R$97, GUNDAN R$297, BAKUFU R$997.
- **`review.html:104`** rotula o plano de ativação como **"RONIN · R$97/mês"** — porém o conteúdo dessa mesma tela (`review.html:108` "3 áreas: Saúde, Mente, Finanças" + `review.html:116` "3 mentores, 9 especialistas") corresponde à especificação do **BUSHI** (`settings.html:311-313`: "3 mentores, 3 áreas, 500 ações, voice"), não do RONIN (`settings.html:298-302`: 1 mentor, 1 área, 100 ações).

### 2.2 Veredicto de reconciliação
**Fonte canônica = `settings.html`.** RONIN é o tier **grátis** (1 mentor/1 área). O plano exibido em `review.html` com 3 áreas/3 mentores custando R$97 é o **BUSHI** — `review.html:104` tem um **bug de rótulo** (nomeou "RONIN" um plano que é BUSHI). Correção a aplicar no build: `review.html` deve ler **"BUSHI · R$97/mês"** quando 3 áreas estão ativas, ou refletir dinamicamente o tier real do usuário.

### 2.3 Estrutura de planos canônica (4 tiers)

| Tier | Preço/mês | Mentores | Áreas | Ações/mês | Recurso âncora | Fonte |
|---|---|---|---|---|---|---|
| **RONIN** | Grátis, pra sempre | 1 | 1 | 100 | Chat ilimitado | `settings.html:297-304` |
| **BUSHI** | R$ 97 | 3 | 3 | 500 | **Voz** (ElevenLabs) | `settings.html:311-314` |
| **GUNDAN** | R$ 297 | 8 (todos) | 8 (todas) | Ilimitado | **Cérebro cruzado** (SenseiIA multi-área) | `settings.html:318-321` |
| **BAKUFU** | R$ 997 | 8 | 8 | Ilimitado | **Família + concierge + prioridade** | `settings.html:324-328` |

Observações:
- **Unidade de cobrança = "ações/mês"** (`settings.html:301,312`), medidor de uso exibido em "Uso deste mês: 67/100 ações" (`settings.html:334`). É a variável que governa custo de LLM (ver §5). "Chat ilimitado" (`settings.html:303`) coexiste com "100 ações/mês" — a distinção precisa de definição: **ação = tarefa proativa/execução do mentor**; **chat = mensagem conversacional**. Decisão aberta (§7, DA-1).
- "1 mentor ativo" no RONIN significa **1 das 8 áreas**; o upgrade vende áreas adicionais, não features soltas.
- **Voz** é o gate BUSHI (toggle "Voz (ElevenLabs) — Mentores ligam por voz", off por default em `settings.html:242`).
- **Cérebro cruzado** (correlação entre áreas do motor SenseiIA) é o gate GUNDAN — coerente com "Mentores acessam dados entre si" (`settings.html:272`), que só tem valor real com ≥2 áreas.

### 2.4 Fluxo Free → Paid
`landing.html:32` "grátis pra sempre" → signup sem cartão (`landing.html:54`) → onboarding ativa 1 área RONIN → uso diário WhatsApp → **gatilho de upgrade** quando: (a) usuário quer 2ª/3ª área (RONIN trava em 1), ou (b) bate teto de 100 ações/mês (`settings.html:334` já mostra 67/100 = medidor de escassez visível), ou (c) quer voz. Upsell in-context ("via Yumi", `settings.html:123`).

---

## 3. Feature matrix por tier + MVP vs depois

### 3.1 Matriz de features × tier

| Feature | RONIN (free) | BUSHI (97) | GUNDAN (297) | BAKUFU (997) | Fonte |
|---|---|---|---|---|---|
| Mentores ativos | 1 | 3 | 8 | 8 | `settings.html:300,312,319,324` |
| Áreas de vida | 1 | 3 | 8 | 8 | `settings.html:302,312,319` |
| Especialistas (3/mentor) | 3 | 9 | 24 | 24 | `review.html:116` (3/mentor) |
| Ações/mês | 100 | 500 | ∞ | ∞ | `settings.html:301,312,319` |
| Chat in-app + WhatsApp | ✅ | ✅ | ✅ | ✅ | `settings.html:303,172` |
| Check-in proativo (manhã/noite) | ✅ | ✅ | ✅ | ✅ | `settings.html:144-154` |
| Voz (ElevenLabs, mentor liga) | — | ✅ | ✅ | ✅ | `settings.html:242,313` |
| Cérebro cruzado (SenseiIA multi-área) | — | — | ✅ | ✅ | `settings.html:319,272` |
| Soluções/automações (catálogo 30) | limitado à área | por área | todas | todas | `solutions.html:207-209` |
| Família (metas/progresso compartilhados) | — | — | — | ✅ | `settings.html:273,324` |
| Concierge + prioridade | — | — | — | ✅ | `settings.html:324` |

### 3.2 O que entra no MVP vs depois
Alinhado ao faseamento do Discovery §9.1 (Fatias 1-5). Recorte de produto:

**No MVP (entrega valor sozinho):**
- RONIN + BUSHI (o motor de receita inicial: free wedge + primeiro tier pago).
- 1–3 áreas configuráveis, mentor por área, onboarding Yumi, check-in proativo WhatsApp, metas/hábitos, dashboard "Meu dia".
- Medidor de ações/mês (governa custo e cria gatilho de upgrade).

**Depois do MVP:**
- **GUNDAN** (8 áreas + cérebro cruzado) — depende da Fatia 4 SenseiIA (correlações), que é o que dá valor real ao "cérebro cruzado". Vender GUNDAN antes de SenseiIA existir = promessa vazia. **Trava de sequência.**
- **BAKUFU** (família + concierge) — depende de multi-conta/compartilhamento familiar (Fatia 5).
- **Voz ElevenLabs** — Fatia 5; BUSHI pode lançar sem voz e adicioná-la depois (ou voz é o diferencial que justifica o BUSHI desde o dia 1 — **decisão aberta DA-2**).
- **Soluções/automações** (`solutions.html`, 30 itens) e **Builder** (`solutions.html:213`) — camada avançada, pós-MVP.
- **Frameworks** (`frameworks.html`) — conteúdo prescritivo; pode entrar cedo como material de marketing/onboarding (baixo custo de build, alto valor percebido), mas não é bloqueador de MVP.

---

## 4. Métricas de produto (KPIs)

Funil e saúde, ancorados nos eventos que as telas já implicam:

### 4.1 Aquisição
- **Signup rate** (landing → conta): CTA "Começar grátis" (`landing.html:35,55`).
- **Custo por signup** (marketing) — a definir com canal de aquisição.

### 4.2 Ativação (evento-chave)
- **Ativação = onboarding completo**: usuário aceita os 5 consentimentos obrigatórios (`review.html:250-270`) e clica "Ativar meus mentores" (`review.html:274`).
- **North-star de ativação:** *recebeu e respondeu o 1º check-in WhatsApp das 07:30* (`review.html:276` "Amanhã às 07:30 você recebe o primeiro check-in no WhatsApp"). Ativação só conta quando o loop de WhatsApp fecha uma vez — não basta ativar, tem que **responder**.
- Sub-métrica: % que completa consentimento (gate de 5 checkboxes pode ter drop-off — `review.html:283` botão fica disabled até todos marcados).

### 4.3 Engajamento
- **Check-ins respondidos/semana** (via WhatsApp) — métrica primária de vida do produto (cadência manhã 07:30 + noite 21:00, `settings.html:144-154`).
- **Ações consumidas/mês vs cota** (`settings.html:334` 67/100) — mede profundidade de uso E proximidade do gatilho de upgrade.
- **Áreas ativas por usuário** (1 no RONIN; alavanca de expansão de receita).
- **Hábitos com streak ativo** ("don't break the chain", Discovery §3.2).

### 4.4 Retenção
- **D1 / D7 / D30 retention** — para produto de hábito, D7 é o sinal mais preditivo (o loop diário precisa pegar na 1ª semana).
- **Streak survival** — % de usuários com streak > 7 dias em ≥1 hábito.
- **Churn de assinatura** (BUSHI+): cancelamento mensal.

### 4.5 Conversão + receita
- **Free → Paid (RONIN → BUSHI)** — conversão principal; gatilhos: 2ª área, teto de ações, voz.
- **Upgrade BUSHI → GUNDAN → BAKUFU** — expansão (net revenue retention).
- **MRR, ARPU, LTV** — LTV depende fortemente de churn e do custo variável de LLM (§5).

### 4.6 Meta métrica do produto (proprietária)
- **Evolution score** (`evolution.html`, Discovery §2.4) — score 0-100 de evolução do usuário no tempo. Bom candidato a **north-star de valor entregue** (não só engajamento): se o score sobe, o produto está funcionando. Correlacioná-lo com retenção valida o modelo.

---

## 5. Monetização + unit economics (estrutura + risco de margem)

> **Nota de escopo:** os números absolutos de custo LLM (R$/token, R$/usuário/mês) são **responsabilidade do CTO** (custo técnico). Aqui entrego a **estrutura de custo, os drivers e o risco de margem** — sem inventar valores. Onde há placeholder, está marcado `[CTO]`.

### 5.1 Receita por tier
RONIN R$0 · BUSHI R$97 · GUNDAN R$297 · BAKUFU R$997 (§2.3). RONIN é **custo puro** (aquisição) — precisa ser teto-limitado para não sangrar.

### 5.2 Drivers de custo variável (por usuário/mês)
1. **Inferência LLM proativa** = Σ(mentores ativos) × (check-ins/dia) × (tokens/mensagem) × (preço modelo) × 30. Este é o driver dominante e **escala com o tier** (RONIN 1 mentor → GUNDAN 8 mentores).
2. **Inferência LLM reativa** = volume de chat/ações do usuário (governado pela cota de ações: 100/500/∞).
3. **WhatsApp/Evolution** — mensagens outbound proativas (custo por conversa Meta Business API ou infra Baileys). Escala com nº de check-ins.
4. **Voz (ElevenLabs)** — só BUSHI+ ; custo por minuto de síntese/chamada (`settings.html:242`).
5. **Ingestão de sinais** (wearables/calendar/social) — custo de polling/webhook, pós-MVP (Fatia 3).
6. **Motor SenseiIA** (correlações) — batch compute, só GUNDAN+ (Fatia 4).
7. **Storage** (estado estruturado: metas/hábitos/histórico/correlações) — baixo relativo, mas cresce com retenção.

### 5.3 A cota de "ações/mês" é o governador de custo (design inteligente)
RONIN = 100 ações (`settings.html:301`) limita o custo do free tier a um teto conhecido. BUSHI = 500. **GUNDAN/BAKUFU = ilimitado** (`settings.html:319`) — é aqui que mora o risco.

### 5.4 RISCO DE MARGEM (sinalizado, para o CTO dimensionar)
- **Tiers "ilimitados" (GUNDAN/BAKUFU) com 8 mentores proativos = custo de LLM sem teto contra preço fixo.** Um usuário GUNDAN power-user com 8 mentores × 2+ check-ins/dia × 30 dias + chat pesado pode corroer ou inverter a margem de R$297. Este é **o risco de negócio nº 1** do modelo.
- **Mitigações (a validar com CTO):**
  - **Fair-use ceiling** mesmo nos tiers "ilimitados" (soft cap + degradação graciosa, não bloqueio).
  - **Roteamento de modelo**: modelo barato/rápido (ex. Haiku — já é o modelo do coach hoje, Discovery §5.1) para check-ins rotineiros; modelo caro (Opus) só para review semanal/análise profunda (Discovery §10 já lista "roteamento de modelo" como mitigação).
  - **Batching de cadência** e respeito a "Não perturbe" 22h-07h (`settings.html:256`) reduz volume proativo.
  - **Custo proativo cresce linearmente com nº de mentores** → o próprio empacotamento (1/3/8 mentores) já é uma alavanca de controle de custo alinhada ao preço.
- **RONIN (free):** com 1 mentor + 100 ações, o custo é limitado — mas em escala (milhares de free users) o agregado importa. Validar CAC vs conversão: o free só se paga se converter % suficiente a BUSHI.

### 5.5 Estrutura de unit economics (a preencher com CTO)
```
Por usuário/mês, por tier:
  Margem contribuição = Preço − (LLM_proativo + LLM_reativo + WhatsApp + Voz + Ingestão + SenseiIA + Storage)
  RONIN:  0    − custo_free            = NEGATIVO (subsidiado; justificado só por conversão)
  BUSHI:  97   − custo_3mentores       = [CTO] — precisa ser fortemente positivo (é o tier de volume)
  GUNDAN: 297  − custo_8mentores_ilim  = [CTO] — RISCO: verificar pior caso power-user
  BAKUFU: 997  − custo_8m_ilim_familia = [CTO] — família multiplica contas → multiplica custo
```
- **LTV/CAC** só fecha se: (a) conversão free→BUSHI ≥ limiar `[CTO/growth]`, e (b) churn baixo o suficiente para amortizar CAC. **A cota de ações é a alavanca-chave** para manter custo variável previsível.

---

## 6. Priorização do MVP (qual fatia entrega valor primeiro)

### 6.1 Recomendação: MVP = "Coach de vida no WhatsApp que funciona" (Discovery Fatia 1)
Escopo mínimo que entrega valor sozinho:
1. **Onboarding conversacional (Yumi)** → aceita termos, conta história, escolhe 1-3 áreas, designa mentor(es) (`onboarding.html`, `yumi.html`, `review.html`).
2. **Metas + hábitos por área** (co-criados com o mentor: 4DX/WIG + Hábitos Atômicos, Discovery §5.2).
3. **Coach proativo por WhatsApp**: check-in manhã 07:30 + noite 21:00 + review semanal, com **estado estruturado** (não texto livre) (`settings.html:144-154`, Discovery §6.2).
4. **Dashboard "Meu dia"** (leitura do estado: metas de hoje, feed dos mentores) (`dashboard.html`).
5. **RONIN grátis + BUSHI R$97** com medidor de ações.

### 6.2 Por que essa fatia primeiro (racional)
- **É a promessa literal do landing** — "primeiro assistente grátis" (`landing.html:32`) e "cuide da vida como cuida do trabalho" (`landing.html:53`) se cumprem sem wearables, sem SenseiIA, sem voz.
- **É o loop de retenção** — o hábito diário de WhatsApp é o que segura o usuário; tudo mais é aprofundamento.
- **Menor risco técnico/regulatório** — não depende de OAuth complexo de wearables (Fatia 3), nem de áudio ambiente/gravação de reuniões (alto risco legal, Discovery §10), nem do motor de correlação.
- **Já tem 70% do motor** — o Hermes em produção já é coach WhatsApp com 4DX + Hábitos Atômicos + Roda da Vida (Discovery §5.1); o gap é multi-mentor + multi-usuário + scheduler + estado estruturado, não construir do zero.
- **Valida a hipótese de receita cedo** — RONIN→BUSHI é a conversão que sustenta tudo; testá-la no MVP evita construir GUNDAN/BAKUFU sobre premissa não validada.

### 6.3 O que explicitamente NÃO entra no MVP
Voz (Fatia 5), wearables/ingestão de sinais (Fatia 3), SenseiIA/correlações/cérebro cruzado (Fatia 4 → destrava GUNDAN), família/concierge (Fatia 5 → BAKUFU), soluções/builder (`solutions.html`), áudio ambiente/plugin videoconferência (fora por risco legal — Discovery §10).

---

## 7. Riscos de produto/negócio + decisões abertas para o Julio

### 7.1 Riscos
| # | Risco | Impacto | Mitigação |
|---|---|---|---|
| R1 | **Margem dos tiers "ilimitados"** (GUNDAN/BAKUFU) — custo LLM sem teto vs preço fixo | Alto | Fair-use ceiling + roteamento de modelo + empacotamento por nº de mentores (§5.4). Dimensionar pior caso com CTO antes de vender GUNDAN. |
| R2 | **Free tier (RONIN) sangra em escala** se conversão for baixa | Alto | Teto de 100 ações limita custo unitário; validar conversão free→BUSHI no MVP antes de escalar aquisição paga. |
| R3 | **Vender GUNDAN "cérebro cruzado" antes do SenseiIA existir** = promessa vazia | Médio-alto | Trava de sequência: GUNDAN só à venda após Fatia 4. MVP vende RONIN+BUSHI. |
| R4 | **Retenção do hábito** — se o loop diário WhatsApp cansar/virar spam, churn dispara | Alto | "Não perturbe" (`settings.html:256`), cadência ajustável, fins de semana reduzidos (`settings.html:257`); medir check-ins **respondidos**, não só enviados. |
| R5 | **Regulatório saúde/psicologia/finanças** — mentores dão conselho em domínios sensíveis | Alto | Disclaimers já baked-in por área + CVV 188 / SAMU 192 (`review.html:231-241`, `landing.html:60`); consent obrigatório (`review.html:250-270`); nunca diagnosticar/prescrever. Envolver jurídico na SPEC técnica. |
| R6 | **LGPD — dado sensível massivo** (saúde, biometria, sentimento de mensagens) | Alto | Consent granular já existe (aba Privacidade `settings.html:262-291`); armazenamento BR/SP (`settings.html:266`); minimização; opt-in explícito para fontes de alto risco. |
| R7 | **Bug de pricing em produção** (`review.html:104` "RONIN R$97") | Baixo (mas embaraçoso) | Corrigir rótulo no build: tier dinâmico real; canônico = `settings.html`. |
| R8 | **Promessa "não armazena dados"** (Discovery §4 nota, `connect.html:L493`) vs produto stateful (metas/hábitos/histórico) | Médio | Resolver política de dados ANTES de codar (evita retrabalho de arquitetura). Ver DA-4. |

### 7.2 Decisões abertas (precisam do Julio)
- **DA-1 · "Ação" vs "chat":** definir a fronteira exata entre "100 ações/mês" e "chat ilimitado" (`settings.html:301,303`). O que conta como ação cobrável? (define custo e gatilho de upgrade).
- **DA-2 · Voz no BUSHI dia 1?** BUSHI é o tier de voz (`settings.html:313`). Lançar BUSHI sem voz (voz vem depois) ou voz é o que justifica os R$97 desde o início?
- **DA-3 · Preços finais:** confirmar R$97/297/997 (`settings.html`) como definitivos ou são placeholders de protótipo. Impacta toda a projeção de receita.
- **DA-4 · Política de dados:** "não armazena / tempo real" (`connect.html`) é incompatível com estado histórico necessário. Definir a política real (crítico p/ LGPD + arquitetura). (Discovery §10 #5).
- **DA-5 · Nomes de agentes de fábrica vs usuário nomeia:** roster tem colisões (Takeshi = Finanças E Produtividade em `frameworks.html:380,466`; Mika = specialist Carreira E mentor Casa). Nomes fixos ou usuário nomeia via Yumi? (afeta identidade do produto e IDs de dados).
- **DA-6 · Família (BAKUFU):** cada membro da família = conta separada (multiplica custo LLM) ou visão compartilhada de 1 conta? (`settings.html:273,324`). Impacta unit economics do tier top.

---

## Apêndice · Cobertura de leitura (anti-alucinação)
- **Lidas na íntegra:** `landing.html` (63 linhas), `settings.html` (377), `review.html` (287), `solutions.html` (753), `frameworks.html` (580), Discovery v1 (405).
- **Divergências reconciliadas com fonte declarada:** pricing RONIN vs BUSHI (canônico `settings.html`); rótulo `review.html:104` = bug.
- **Números NÃO inventados:** custo LLM/token, R$/usuário, conversão, churn, CAC/LTV — todos marcados `[CTO]` ou `[CTO/growth]` para dimensionamento técnico/growth.
- **Fora de escopo deste doc (em outra SPEC):** modelo de dados (Discovery §4), contratos API, arquitetura Hermes/Letta/Evolution (Discovery §5-7).

RALF_STORY_COMPLETE: spec-produto-negocio
