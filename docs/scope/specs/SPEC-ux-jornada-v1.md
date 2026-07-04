# SPEC · UX / Jornada · KTANA "Seu time de vida" (PF) — v1

- **Fase:** FASE 1 · SPEC (seção UX/jornada) do GSD. Documento — NÃO é build.
- **Data:** 2026-07-04
- **Autor:** UX Auditor Sênior (sessão SPEC)
- **Parent:** `docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md`
- **Design contract (fonte canônica lida):** protótipo `~/ktana-prototype/pf/` (40 telas HTML + 4 auth) + `~/ktana-prototype/shared-nav.js`.
- **Decisões Julio incorporadas:** multi-tenant SaaS · armazenar estado com consentimento · **saúde no MVP** · **WhatsApp = canal principal**.
- **Regra anti-alucinação:** cada afirmação cita `arquivo:linha`. Onde não verifiquei no HTML, digo explicitamente "não verificado". Contrastes marcados como "estimado" precisam de auditoria automatizada (axe/Lighthouse) na FASE 6.

> ⚠️ **Natureza da fonte:** o protótipo é HTML estático com dados hardcoded do usuário-demo "Julio" (ex.: `dashboard.html:221` "Boa tarde, Julio"). Estados vazio/loading/erro **não existem** no protótipo — esta SPEC os define do zero seguindo o padrão estético existente (R20: derivar, não inventar).

---

## 1. Contexto

O produto entrega ao usuário um **time de 32 agentes IA** (Yumi orquestradora + 8 mentores + até 24 especialistas). O maior risco de UX não é estética — é **carga cognitiva**: 32 personagens, 40 telas e uma navegação de **70 entradas** (`shared-nav.js`, contadas via `grep -c "href:"`, das quais ~44 são do ambiente PF) podem transformar "seu time de vida" em caos. A tese de UX desta SPEC: **o WhatsApp e a Yumi são o filtro que esconde a complexidade** (Tesler's Law — a complexidade dos 32 agentes é deslocada para o sistema, não para o usuário); a web é o painel de transparência, não o centro de operação.

**Usuário-alvo (do protótipo):** adulto 30-40, empreendedor/profissional, rotina intensa, dores de saúde/sono/ansiedade/finanças (`yumi.html:269,291`). Baixa tolerância a fricção. Mobile-first (conversa no WhatsApp).

---

## 2. Escopo

**IN (MVP UX — Fatia 1 do Discovery §9.1):**
- Jornada de onboarding conversacional (Yumi) → metas/hábitos por área → check-in diário → review semanal → coerência WhatsApp↔web.
- Fluxo de consentimento LGPD (dado sensível de saúde, art. 11).
- Estados vazio/loading/erro/sucesso das telas do núcleo diário (`dashboard`, `goals`, `habits`).
- Acessibilidade WCAG 2.2 AA das telas do MVP.

**OUT (fora desta SPEC UX):**
- UX de SenseiIA (`brain`, `correlacoes`, `pessoas`, `sessoes`, `psychology`) — Fatia 4.
- UX de builder/workflows/solutions — Fatia 5.
- UX de voz (ElevenLabs "mentor liga") e áudio ambiente — alto risco legal, fora do MVP (Discovery §10).
- Billing/planos (reconciliação de tiers é decisão aberta Discovery §10.4).

---

## 3. Jornadas-chave (Given / When / Then)

Cada passo cita a tela. Onde o protótipo tem lacuna, marco **[LACUNA]** + a definição nova.

### J1 · Onboarding conversacional com Yumi
Telas: `auth/signup.html` → `yumi.html` / `onboarding.html` → `connect.html` → `review.html` → `dashboard.html`.

| # | Given | When | Then |
|---|---|---|---|
| J1.1 | Usuário chegou do landing (`landing.html:32` "grátis, pra sempre") e criou conta | Abre a conversa da Yumi | Yumi apresenta **termos como PRIMEIRA mensagem obrigatória** antes de qualquer coleta (`onboarding.html:207-223`, `yumi.html:234-251`). Input fica `disabled` até aceite (`onboarding.html:241`) |
| J1.2 | Termos exibidos com aviso "não substituo profissionais de saúde/psicologia/finanças" + "dados criptografados no Brasil" (`onboarding.html:213-214`) | Usuário clica "Aceitar e continuar" | Sistema **registra o consent com timestamp+versão dos termos** [LACUNA: hoje o botão só troca o próprio texto para "Aceito", `onboarding.html:255-257` — sem persistência]. Yumi cumprimenta e pergunta o nome (`onboarding.html:230-231`) |
| J1.3 | Yumi conhece o nome | Usuário conta a rotina em texto livre ("empreendedora, ansiedade, sono, finanças" `yumi.html:269,291`) | Yumi reflete com empatia (`yumi.html:280,302`) e pede seleção de áreas. **Barra de progresso** avança 15%→100% (`onboarding.html:199,264,316`) |
| J1.4 | Yumi pediu áreas | Usuário seleciona chips de área (8 opções, `onboarding.html:348-357`) | Chips selecionados marcam com check + cor accent (`onboarding.html:40-43`). Botão "Confirmar áreas" só age se ≥1 área (`onboarding.html:387`) — prevenção de erro (H5) |
| J1.5 | Áreas confirmadas | Yumi monta a proposta de time | Exibe **1 mentor + 3 especialistas por área** (`yumi.html:305-341`). Cada mentor com foto/inicial, nome, escopo. Pergunta "quer ajustar ou seguimos?" (H3 controle) |
| J1.6 | Proposta aceita | Usuário segue para revisão | `review.html`: resumo (plano, áreas, ferramentas, roster), **avisos obrigatórios por área** (`review.html:227-244`), **5 checkboxes de consentimento** (`review.html:250-271`) |
| J1.7 | Consentimentos pendentes | Usuário marca os 5 checkboxes | Botão "Ativar meus mentores" está `disabled` até TODOS marcados (`review.html:274,280-284`) — prevenção de erro forte (H5) |
| J1.8 | Tudo consentido | Usuário clica "Ativar" | Confirmação "Mentores ativados" + promessa "amanhã 07:30 primeiro check-in no WhatsApp" (`review.html:276`) → redireciona para `dashboard.html` |

**Critérios de aceite J1:**
- Tempo mediano de conclusão ≤ **4 minutos** (5 passos: nome→rotina→áreas→proposta→ativar). Hick: nunca mais de **8 opções simultâneas** na tela (chips de área = 8, `onboarding.html:348-357`).
- Aceite dos termos gera registro persistido (user_id, versão_termos, timestamp, ip) — hoje inexistente.
- Zero campo pede RG/CPF na Fase 1 (minimização LGPD art. 6º III).

**Riscos J1 (resolver):**
1. **Duas telas de onboarding divergentes.** `yumi.html` (estática, progress = 5 dots, `yumi.html:223-229`) e `onboarding.html` (funcional, progress = barra %, `onboarding.html:198-201`) descrevem o MESMO passo com **componente de progresso diferente** → violação de consistência (H4). Decisão: **uma canônica só** (recomendo `onboarding.html` funcional; `yumi.html` vira mockup de referência). Padronizar em 1 indicador de progresso.
2. **Consentimento de dado sensível ocorre DEPOIS da disclosure.** O usuário revela ansiedade/sono/saúde no chat da Yumi (`yumi.html:291`) **antes** do consentimento granular de saúde (que só aparece em `review.html`). LGPD art. 11 exige consentimento **específico e destacado** para dado sensível **antes** do tratamento. → ver §4.

---

### J2 · Definição de metas por área
Telas: `dashboard.html` → `goals.html` → `area-*.html` → `chat.html`.

| # | Given | When | Then |
|---|---|---|---|
| J2.1 | Time ativado, primeiro acesso | Abre `goals.html` | **[LACUNA CRÍTICA] Estado vazio ausente.** Hoje `goals.html:234-601` mostra 8 metas hardcoded do Julio. Usuário novo NÃO tem meta. → definir empty state (§5.1) |
| J2.2 | Usuário quer criar/ajustar meta | Toca "Falar com Yumi sobre ajustar minhas metas" (`goals.html:604-608`) | Abre chat conversacional; Yumi co-cria a meta (4DX WIG) via conversa, não formulário. Meta nasce com: área, mentor responsável, timeframe, hábitos-lead |
| J2.3 | Meta criada | Volta a `goals.html` | Meta aparece como card: área+mentor (`goals.html:298-301`), texto (`goals.html:302`), barra de progresso (`goals.html:305-308`), 3 hábitos-lead com progresso (`goals.html:309-326`), 1 linha de status do mentor (`goals.html:327`) |
| J2.4 | Metas existem | Abre `goals.html` | Ring geral de progresso (`goals.html:236-245`) + breakdown 8 áreas (`goals.html:247-288`) + resumo conversacional da Yumi no topo (`goals.html:223-231`) |

**Critérios de aceite J2:**
- Card de meta comunica **em ≤ 3 segundos**: o quê, quem cuida, quanto falta (Miller: 3 hábitos-lead por meta, não mais — `goals.html:309-326` respeita).
- Toda meta tem **mentor atribuído visível** (accountability). Zero meta órfã.
- Empty state definido (§5.1) — sem ele, primeiro acesso é uma mentira visual.

---

### J3 · Hábitos e check-in diário
Telas: `habits.html`, `dashboard.html`.

| # | Given | When | Then |
|---|---|---|---|
| J3.1 | Dia em andamento | Abre `habits.html` | Hero de chat da Yumi resume "5 de 12 hábitos confirmados" (`habits.html:165-166`) + streak ativa (`habits.html:195-197`, "23 dias") + hábitos por bloco Manhã/Tarde/Noite (`habits.html:237-462`) |
| J3.2 | Hábito monitorado por fonte | Fonte confirma (ex.: Apple Watch acordar 6:28) | Status vira **"confirmed"** automaticamente, com selo da fonte (`habits.html:243-257` "Takeshi confirmou via Apple Watch 6:28"). **SEM checkbox manual** (`habits.html:94` comentário "IA detected status, NO checkboxes") |
| J3.3 | Hábito ainda não confirmado | Fonte não reportou | Status "pending" com "quem vai confirmar e quando" (`habits.html:363-371` "Sakura vai confirmar às 20h") |
| J3.4 | **[LACUNA]** Fonte errou / não há fonte | Watch não detectou treino que ocorreu | **Hoje NÃO há override manual.** Usuário fica preso: hábito "pending"/"missed" sem poder corrigir → viola H3 (controle) e gera frustração. → definir affordance "confirmar manualmente / corrigir" (§5) |
| J3.5 | Fim de tarde/noite | Mentor cobra no WhatsApp | Evento do WhatsApp aparece no feed web (`dashboard.html:373-376` "08:00 Yumi enviou briefing") — coerência multi-canal (§4-multicanal) |

**Critérios de aceite J3:**
- Confirmação automática por fonte é o caminho padrão (R21: menos cliques). **Mas** todo hábito tem escape manual "marquei / não fiz" acessível ≤ 1 toque (a definir — hoje ausente).
- Touch target do status do hábito ≥ 44×44px — o protótipo já força `min-height:44px;min-width:44px` (`habits.html:97`). ✅ manter.
- Streak "don't break the chain" visível (`habits.html:195-229`) sem gamificação punitiva.

---

### J4 · Review semanal
Telas: `review.html` (ativação) e o loop semanal descrito no feed. **[LACUNA]** — não há tela dedicada de "review semanal" no protótipo; o loop está só descrito no Discovery §3.3.

| # | Given | When | Then |
|---|---|---|---|
| J4.1 | Segunda-feira | Yumi dispara review no WhatsApp (Discovery §6.2) | Usuário recebe placar da semana no WhatsApp; link "ver no painel" |
| J4.2 | Abre painel | Vê resumo semanal | Reusar `habits.html:468-507` (grid Seg–Dom com %) como base do review + correlação da semana (`habits.html:510-520`) |
| J4.3 | Review conclui | Yumi propõe ajuste de metas | CTA "ajustar metas" → J2.2 |

**Critério de aceite J4:** definir a tela de review reusando o padrão de `habits.html` (grid semanal + card de correlação) — não inventar layout novo (R20).

---

### J5 · Interação por WhatsApp (canal principal)
Telas: WhatsApp (fora do protótipo web) ↔ `dashboard.html` feed.

| # | Given | When | Then |
|---|---|---|---|
| J5.1 | 07:30 | Scheduler dispara (Discovery §6.2) | Yumi envia briefing matinal no WhatsApp; espelha no feed web (`dashboard.html:373-376`) |
| J5.2 | Usuário responde no WhatsApp | Hermes processa (Discovery §6.1) | Estado (goal/habit) atualiza; reflete no dashboard web na próxima carga |
| J5.3 | Sinal de wearable dispara recomendação | Mentor sugere no WhatsApp | Recomendação também aparece em `dashboard.html:239-265` com "Aceitar/Ignorar" |
| J5.4 | "Não perturbe" 22h–07h (Discovery §6.2) | Fora da janela | Sistema não envia proativo — respeitar preferência de `settings` |

**Critério de aceite J5:** ver §4 (coerência multi-canal).

---

## 4. Fluxo de consentimento LGPD (UX-friendly, dado sensível de saúde)

**Restrição legal:** saúde é dado sensível (LGPD art. 11). Consentimento precisa ser **específico, destacado e prévio ao tratamento**. **Restrição de negócio (Julio):** não pode matar a conversão com fricção.

**Diagnóstico do protótipo:**
- Aceite inicial na Yumi **agrega tudo em 1 botão** ("Aceitar e continuar", `onboarding.html:217`) — ToS + privacidade + saúde juntos. Insuficiente para dado sensível.
- Consent granular só existe em `review.html:250-271` (5 checkboxes) — **tarde demais**: o usuário já contou ansiedade/sono no chat (`yumi.html:291`).
- Checkbox de saúde está **diluído** no item "compreendi os avisos" (`review.html:265`), não é um "autorizo tratamento de dado de saúde" explícito.

**Modelo proposto — "consentimento em camadas, na hora certa" (progressive consent):**

1. **Camada 0 — Termos base (onboarding, `onboarding.html:207`):** ToS + privacidade geral. 1 aceite. Mantém baixa fricção.
2. **Camada 1 — Micro-consent contextual, no momento em que a área de saúde é escolhida:** quando o usuário toca o chip "Saúde" (`onboarding.html:349`) ou revela dado de saúde no chat, Yumi insere **inline** uma bolha curta: *"Vou tratar dados de saúde pra te ajudar aqui. Isso é dado sensível — posso? [Autorizo] [Só quero as outras áreas]"*. Consent específico (art. 11), no fluxo, **1 toque**, sem sair da conversa. Registrado com timestamp+finalidade.
3. **Camada 2 — Consent de fontes, no ato de conectar (`connect.html`):** cada conector pede permissão só quando o usuário decide conectá-lo (ex.: Apple Health, `connect.html:219-221`). Granular por finalidade. Já é o padrão da tela (botão "Conectar" por item) — **formalizar o texto de finalidade** por conector.
4. **Camada 3 — Revisão consolidada (`review.html`):** mantém os 5 checkboxes como **confirmação final auditável**, mas **desmembrar** o item de saúde: trocar `review.html:265` por checkbox dedicado *"Autorizo tratamento dos meus dados de saúde (art. 11 LGPD) para os fins descritos"*, separado do "compreendi avisos".

**Regras de ouro (UX + LGPD):**
- Consent é **por finalidade**, não bloco único (art. 9º granularidade).
- **Revogável a ≤ 2 toques** de qualquer tela (link fixo → Configurações › Privacidade). Protótipo promete "pode revogar a qualquer momento" (`review.html:261`) — precisa existir de fato.
- **Prévio ao tratamento:** micro-consent de saúde ANTES da Yumi processar/armazenar o relato de saúde.
- **Corrigir a promessa falsa:** `connect.html:493` afirma *"A KTANA não armazena seus dados. Consulta em tempo real."* — **contradiz** o produto stateful (metas, hábitos, streaks, correlações são claramente armazenados; ex.: streak 23 dias `habits.html:195`). Isso é (a) mentira de UX que quebra confiança quando descoberta e (b) risco CDC/LGPD de informação enganosa. → **reescrever** para a política real: "Armazenamos com seu consentimento, criptografado, no Brasil; você exporta/apaga quando quiser."

**Critérios de aceite §4:**
- Consent de saúde é **específico, destacado, prévio** e registrado (art. 11) — mensurável no audit log.
- Taxa de conclusão de onboarding não cai vs. baseline sem o micro-consent (A/B na FASE 6) — a fricção deve ser 1 toque inline.
- Copy de privacidade consistente entre `connect.html:493`, `onboarding.html:214`, `settings` Privacidade e `legal/privacy.html` (nenhuma afirmação "não armazena").

---

## 5. Multi-canal (coerência web ↔ WhatsApp)

**Premissa (Julio):** WhatsApp é o canal principal; web é o painel. O usuário conversa nos dois; o estado deve ser **um só**.

**O que o protótipo já acerta:**
- Eventos do WhatsApp **espelham no feed web** (`dashboard.html:351-377` — briefing 08:00, check-ins dos mentores por horário).
- Metas confirmadas por fonte aparecem com origem (`dashboard.html:392` "Apple Watch confirmou 22min às 07:45").
- Recomendações do WhatsApp reaparecem no web com "Aceitar/Ignorar" (`dashboard.html:239-265`).

**Lacunas + regras a definir:**
1. **Handoff bidirecional visível.** Falta afford­ance "continuar no WhatsApp" (deep-link `wa.me`) no web e "ver no painel" (link) no WhatsApp. Definir em cada card de recomendação/meta.
2. **Estado único, sem duplicação.** Se o usuário aceita uma recomendação no WhatsApp, o card web correspondente deve refletir "aceito" (não pedir de novo). Regra: recomendação tem `status` global (`Recommendation.status` do modelo Discovery §4.1), não por canal.
3. **Idempotência de check-in.** Se o mentor cobrou hábito no WhatsApp e o usuário respondeu lá, o web mostra "confirmado" — nunca cobrar 2×.
4. **Consistência de persona/voz.** Yumi/mentor devem soar igual nos dois canais (mesma SOUL — Discovery §5). Copy alinhada ao `MICROCOPY` (quando existir).
5. **"Não perturbe" respeitado nos dois** (`settings` 22h–07h, Discovery §6.2).

**Critérios de aceite §5:**
- Ação feita em um canal reflete no outro em ≤ 1 ciclo de carga (web) / push (WhatsApp). Zero dupla-cobrança do mesmo hábito/recomendação (teste de idempotência).
- 100% dos eventos proativos do WhatsApp têm entrada correspondente no feed web (`activity.html` é a auditoria — Discovery §2.2).

---

## 6. Estados (vazio · loading · erro · sucesso)

**[LACUNA sistêmica]** O protótipo só tem o estado "populado/feliz" com dados do Julio. Definições novas (derivadas do padrão existente, R20):

### 6.1 Empty state (usuário novo, pós-onboarding)
- **`dashboard.html`:** trocar "Boa tarde, Julio / 12 ações hoje" (`dashboard.html:221-228`) por saudação real + card da Yumi: *"Seu time acabou de ser ativado. Amanhã 07:30 chega seu primeiro check-in. Quer definir sua primeira meta agora?"* + CTA. Grid de 8 áreas mostra só as **áreas escolhidas** (não 8 fixas `dashboard.html:271-345`).
- **`goals.html`:** sem metas → card central "Você ainda não tem metas. Fale com a Yumi pra criar a primeira" + CTA (`goals.html:604` reusado). NÃO mostrar ring 67% falso.
- **`habits.html`:** sem hábitos → streak "0" com copy encorajadora, não "23 dias" hardcoded (`habits.html:195`).
- Reusar componentes existentes (card, chat-cta) — zero layout novo.

### 6.2 Loading
- Chat (Yumi/mentor): o protótipo já tem indicador de digitação (`.cmd-typing` + dots, `dashboard.html:145-152`). **Ativar de fato** durante a espera do LLM (hoje é `setTimeout` mock, `dashboard.html:453`).
- Cards de dados de fonte (sono, FC): skeleton enquanto ingestão não retornou. Copy honesta: "Dr. Kenji está lendo seu Apple Watch…".
- Nunca bloquear a tela inteira; loading é por-card (a web é painel de leitura).

### 6.3 Erro
- **Fonte offline** (Watch não sincroniza): hábito não vira "missed" automaticamente — vira "sem dado" com "confirmar manualmente?" (resolve J3.4).
- **LLM/mentor falha:** bolha de erro amigável "não consegui falar com o Dr. Kenji agora, tenta de novo" + retry. Nunca stack trace.
- **WhatsApp desconectado (Evolution/Meta):** banner "seu canal WhatsApp caiu — reconectar" (crítico, pois é o canal principal). Estado não existe no protótipo — **definir**.
- **Consent negado:** se usuário recusa dado de saúde (§4 camada 1), a área Saúde não ativa; UI mostra estado "desativada — reativar" sem punir.

### 6.4 Sucesso
- Micro-feedback existente: botão "Aceitar" vira check verde (`dashboard.html:248`), "Mentores ativados" (`review.html:274`). Manter, mas **com toast/estado persistido**, não só troca de texto local.
- **Trigger/Rules/Feedback/Loop** (Saffer): toda microinteração de confirmação precisa de fim claro (o hábito confirmado muda de bloco/some da lista de pendentes).

**Critério de aceite §6:** cada tela do MVP (`dashboard`, `goals`, `habits`, `chat`, `connect`) tem os 4 estados especificados e navegáveis. Zero tela que só funciona com dado hardcoded.

---

## 7. Acessibilidade (WCAG 2.2 AA) — telas do MVP

> Contrastes abaixo são **estimados** por cálculo manual da fórmula WCAG sobre as cores do CSS; **exigem confirmação** por axe-core/Lighthouse na FASE 6 (RALF).

### 7.1 Contraste — o problema #1 (sistêmico)
A paleta usa cinzas estilo Apple para texto secundário, abaixo de 4.5:1 sobre `#F5F5F7`:

| Cor | Uso | Contraste estimado vs `#F5F5F7` | Status AA (texto normal) |
|---|---|---|---|
| `#86868B` | texto secundário onipresente (`onboarding.html:34`, `dashboard.html:188`, `review.html:28`, `connect.html:39`) | ~**3.3:1** | ❌ FALHA |
| `#AEAEB2` | timestamps, meta, fontes, streak label (`dashboard.html:185`, `habits.html:107`, `goals.html:47`) | ~**2.0:1** | ❌ FALHA grave |
| `#D70030` sobre `#F5F5F7` | labels accent, títulos (`onboarding.html:14`) | ~**4.8:1** | ✅ passa (normal e grande) |
| `#86868B` texto do **disclaimer de saúde** sobre `rgba(215,0,48,0.02)` (`area-saude.html:68`, `review.html:55`) | ~**3.3:1** | ❌ FALHA — e é **informação legal crítica** |
| `#FF9500` "188 — CVV" sobre branco (`review.html:57`) | ~**2.1:1** | ❌ FALHA — número de emergência ilegível |

**Recomendação:** escurecer o cinza de texto para ≥ `#6E6E73` (ainda "Apple", ~4.6:1) para todo texto informativo; **disclaimers e números de emergência (SAMU 192, CVV 188) precisam de contraste reforçado (≥ 7:1, AAA)** por serem safety-critical. Não depender de cor: o CVV já usa `<strong>` (bom), manter.

### 7.2 Não depender só de cor
- Status de área usa **dot colorido + rótulo textual** ("Em dia"/"Atenção"/"Ativo", `dashboard.html:279,288`) ✅ — não depende só de cor. Manter esse padrão em todo status.
- Hábito confirmed/pending usa ícone (check/relógio) além de cor (`habits.html:243,339`) ✅.

### 7.3 Touch targets (WCAG 2.5.8 AA, alvo ≥ 24px; meta de produto 44px)
- ✅ Bons: area-chip `min-height:44px` (`onboarding.html:38`); btn-status `min-height:44px` (`connect.html:43`); habit-status `44×44` (`habits.html:97`); btn-activate `64px` (`review.html:68`).
- ❌ **Checkbox de consentimento `20×20px`** (`review.html:62`) — abaixo até do mínimo AA de 24px. Corrigir para ≥ 24px de alvo (com área de toque de 44px). É a interação legal mais importante da tela.
- ⚠️ "Editar" (`review.html:132`, `area-edit`) e "Ignorar/Saber mais" (`dashboard.html:249,263`) — verificar altura de toque; padronizar ≥ 44px.

### 7.4 Movimento / vestibular (WCAG 2.3.3)
- **Nenhuma tela tem `prefers-reduced-motion`.** Há animações infinitas pesadas: orbs de glow (`dashboard.html:47`), borda cônica girando (`habits.html:55` `rotateLine`), pulsos (`goals.html:76`), `msgSlide`/`fadeIn` em cascata. → **adicionar** `@media (prefers-reduced-motion: reduce)` desativando `animation`/`transition` decorativos em todas as telas.

### 7.5 Teclado / semântica / leitores de tela
- **Botões falsos:** consentimento é `<div class="checkbox" onclick>` (`review.html:252`) — não é focável por teclado, sem `role`/`aria-checked`/estado. Trocar por `<input type="checkbox">` real ou `role="checkbox"` + `tabindex` + `aria-checked`. Idem chips de área (`<span onclick>`, `onboarding.html:359`) → `role="button"`/`aria-pressed`.
- **Ícones sem alt/aria:** SVGs decorativos ok; SVGs informativos (status, fonte) precisam de `aria-label`/texto adjacente.
- **Skip-to-content + landmark nav:** com nav de ~44 itens (§8), skip link é obrigatório. Verificar se `shared-nav.js` emite `<nav aria-label>` + `<main>` — **não verificado no HTML gerado**; exigir na implementação.
- **Foco visível:** inputs têm `:focus` de borda (`onboarding.html:54`) ✅; garantir anel de foco visível em TODOS os interativos (chips, checkboxes, cards clicáveis).
- **Tempo em forms:** onboarding conversacional não impõe timeout ✅ (WCAG 2.2.1). Manter — não colocar expiração de sessão que apague o progresso da conversa.

**Critério de aceite §7:** Lighthouse Accessibility ≥ 95 e **zero erro axe-core sério** nas 5 telas do MVP; 100% dos interativos operáveis por teclado com foco visível; disclaimers/emergência ≥ 7:1.

---

## 8. Carga cognitiva (Laws of UX)

### 8.1 Hick's Law — a navegação é o maior risco
`shared-nav.js` tem **70 entradas** (`grep -c "href:"`), das quais **~44 pertencem ao PF** (Painel, 8 Áreas, Mentores, SenseiIA com 6 sub, Cérebro, Frameworks, Espírito, Soluções, Builders, Config com 8 sub…). Um menu plano de 40+ itens é ingerível (>9 = sobrecarga).

**Recomendações:**
- **MVP mostra só o núcleo:** Meu dia · Metas · Hábitos · Áreas · Conversar (Yumi) · Config. O resto (SenseiIA, Cérebro, Frameworks, Espírito, Builders) fica em "Avançado" ou só desbloqueia por Fatia (Discovery §9.1). Progressive disclosure.
- **Yumi como navegação primária** (Ctrl+K / comando central, `dashboard.html` chat-zone): o usuário pede o que quer em vez de caçar em 44 itens (Tesler — complexidade no sistema).
- Agrupar por seção com no máx **7±2 itens visíveis** por grupo (Miller).

### 8.2 Miller's Law — chunking
- Onboarding: 8 chips de área (`onboarding.html:348-357`) — no limite (7±2), aceitável.
- `review.html:161-222`: **roster plano de 12 pessoas** (3 mentores + 9 especialistas) numa lista única → agrupar visualmente por mentor (mentor → seus 3 especialistas), não lista corrida.
- Dashboard: 8 áreas + 2 recomendações + 5 feed + 4 metas = várias seções; ok porque **seccionado com labels** (`dashboard.html:234,268,348,380`).

### 8.3 Fitts's Law
- Ações primárias (Aceitar, Ativar, Enviar) são grandes e escuras (`dashboard.html:163`, `review.html:68`) ✅.
- Enviar no chat = 48px circular (`onboarding.html:56`) ✅.

### 8.4 Aesthetic-Usability — cuidado
O visual é forte (glow, dark chat hero), mas **beleza não pode esconder que estados vazio/erro não existem** e que o texto secundário é ilegível. Priorizar substância (§6, §7) sobre mais efeito.

**Critério de aceite §8:** nav do MVP ≤ 9 itens de topo; nenhuma tela obriga o usuário a escolher entre > 9 ações simultâneas; comando Yumi acessível de qualquer tela.

---

## 9. Microinterações (Trigger · Rules · Feedback · Loop)

| Interação | Trigger | Rules | Feedback | Loop/fim | Status protótipo |
|---|---|---|---|---|---|
| Aceitar recomendação | toque "Aceitar" (`dashboard.html:248`) | marca aceito, notifica mentor | botão → check verde | card sai da fila de novas | ⚠️ só troca texto local; falta persistir + sumir |
| Confirmar hábito por fonte | sinal da fonte (`habits.html:250`) | status→confirmed | selo "confirmou via X + valor" | move de pending | ✅ padrão bom (precisa dado real) |
| Selecionar área (onboarding) | toque no chip (`onboarding.html:379`) | toggle no array | check + cor accent | confirma com botão | ✅ |
| Consent | toque no checkbox (`review.html:252`) | habilita "Ativar" se todos | check + botão sai de disabled | ativa | ⚠️ div não-acessível (§7.5) |
| Enviar msg chat | Enter/send (`habits.html:180`) | append + typing | resposta da Yumi | scroll ao fim | ⚠️ typing indicator existe mas mock |

**Regra:** toda ação de sucesso tem **feedback imediato (<100ms) + estado persistido + fim claro**. Proibido feedback que só muda o texto do próprio botão sem refletir no estado (R21: evitar "toast parado" sem consequência).

---

## 10. Riscos de UX + matriz de mitigação

| # | Risco | Sev. | Impacto | Mitigação | Aceite |
|---|---|---|---|---|---|
| R1 | Texto secundário `#86868B`/`#AEAEB2` abaixo de 4.5:1 (sistêmico) | **Crítico** | Ilegibilidade; barreira legal de acessibilidade | Escurecer paleta de texto ≥ `#6E6E73`; disclaimers ≥7:1 | axe zero erro (§7) |
| R2 | Disclaimer de saúde e nº de emergência (CVV 188, SAMU 192) ilegíveis (`review.html:57`, `area-saude.html:68`) | **Crítico** | Safety-critical; risco jurídico | Contraste AAA + `<strong>` + não depender de cor | ≥7:1 verificado |
| R3 | Consent de dado sensível de saúde **após** disclosure e diluído (`review.html:265`) | **Crítico** | Não-conformidade LGPD art. 11 | Micro-consent inline prévio (§4 camada 1) + checkbox dedicado | audit log prova consent prévio+específico |
| R4 | Promessa "não armazena dados" falsa (`connect.html:493`) | Alto | Quebra de confiança + info enganosa (CDC/LGPD) | Reescrever para política real (§4) | copy consistente 4 telas |
| R5 | Estados vazio/loading/erro inexistentes | Alto | 1º acesso é dado falso; falhas sem tratamento | Especificar 4 estados (§6) | 5 telas com 4 estados navegáveis |
| R6 | Nav de ~44 itens (Hick) | Alto | Paralisia; abandono | Nav MVP ≤9 + Yumi como busca (§8.1) | nav topo ≤9 |
| R7 | Hábito sem override manual (`habits.html:94`) | Alto | Usuário preso a erro da fonte (H3) | Escape "confirmar/corrigir manual" ≤1 toque (J3.4) | toda linha de hábito tem override |
| R8 | Sem `prefers-reduced-motion`; animações infinitas | Médio | Vestibular; distração (R21) | Media query reduce em todas as telas (§7.4) | motion desativável |
| R9 | Checkbox de consent 20px + `<div onclick>` | Médio | Toque difícil; inacessível a teclado/SR | ≥24px alvo + input/role real (§7.3, §7.5) | teclado+SR operável |
| R10 | 2 onboardings divergentes (progress bar vs dots) | Médio | Inconsistência (H4) | 1 canônica; 1 indicador de progresso | zero divergência |
| R11 | Dupla-cobrança WhatsApp↔web | Médio | Ruído; irritação | Estado único + idempotência (§5) | teste idempotência passa |
| R12 | 32 agentes viram caos de identidade (colisão de nomes Takeshi/Mika/Sora, Discovery §4.3) | Médio | Confusão de "quem faz o quê" | Progressive disclosure de agentes; mentor→especialistas agrupado; nomes únicos | usuário identifica o mentor de cada área em ≤5s |

---

## 11. Critérios de aceite mensuráveis (consolidado por jornada)

- **J1 Onboarding:** conclusão mediana ≤ 4 min; ≤ 8 opções simultâneas; consent de termos persistido; micro-consent de saúde prévio (§4).
- **J2 Metas:** empty state real; toda meta com mentor visível; card legível em ≤3s.
- **J3 Hábitos:** confirmação automática + override manual ≤1 toque; touch target ≥44px; streak visível.
- **J4 Review:** tela derivada do padrão `habits.html` (sem layout inventado).
- **J5/§5 Multi-canal:** ação reflete cross-canal ≤1 ciclo; zero dupla-cobrança; 100% eventos WhatsApp no feed web.
- **§4 LGPD:** consent por finalidade, revogável ≤2 toques, prévio; copy sem "não armazena".
- **§6 Estados:** 4 estados por tela do MVP.
- **§7 A11y:** Lighthouse A11y ≥95; axe zero erro sério; disclaimers ≥7:1; teclado 100%.
- **§8 Carga:** nav MVP ≤9; comando Yumi onipresente.

---

## Apêndice · Cobertura de leitura (anti-alucinação)
- **Lidas na íntegra:** `onboarding.html`, `yumi.html`, `dashboard.html`, `review.html`, `goals.html`, `habits.html`, `connect.html`; Discovery v1.
- **Lidas parcialmente (grep/trecho):** `area-saude.html` (disclaimer, header, gráficos de FC/nutrição), `shared-nav.js` (labels/contagem de href).
- **Confirmadas por existência de arquivo:** `legal/{terms,privacy,lgpd,status}.html` (links de consent NÃO são dead) — `ls legal/`.
- **NÃO verificadas (declaradas como tal):** HTML final gerado pelo `shared-nav.js` (landmarks/aria/skip-link); contrastes são cálculo manual, exigem axe/Lighthouse na FASE 6; telas SenseiIA/builder (fora do escopo UX do MVP).
- **Conflitos herdados do Discovery (não resolvidos aqui):** planos RONIN grátis vs R$97; roster de agentes divergente; "não armazena" vs stateful (tratado como risco R4).
