# DISCOVERY · KTANA "Seu time de vida" (PF) × Hermes — v1

- **Data:** 2026-07-04
- **Autor:** Arquiteto de Produto/Software (sessão Discovery)
- **Tipo:** Documento de projeto (FASE 0 · Discovery GSD) — NÃO é build
- **Fonte canônica lida:** protótipo `~/ktana-prototype/pf/` (39 telas HTML + 4 auth) = `github.com/ktanadev/ktana-prototype`, publicado em `https://ktanadev.github.io/ktana-prototype/pf/landing.html`
- **Fontes de contexto:** cérebro `memory.ktana.ai` (facts/decisions), coach Hermes em produção (`~/ktana-claude/app/api/whatsapp/*`), embrião admin `~/ktana-claude/app/components/MeView.tsx`
- **Regra anti-alucinação:** cada afirmação cita `arquivo:linha` ou a fonte. Onde o protótipo é inconsistente, o conflito é reportado — não resolvido por invenção.

---

## 0. TL;DR (para o orquestrador)

KTANA PF ("Seu time de vida") é um **app de mentoria de vida por IA**: o usuário ganha um **time de agentes IA** — uma anfitriã/orquestradora (**Yumi**) + **1 mentor nomeado por área de vida** (8 áreas) + **até 3 especialistas por mentor** (24 especialistas → 32 agentes no total) — que **criam** o plano de vida (metas + hábitos por área via conversa), **monitoram** dados reais (wearables, WhatsApp, calendário, laudos), **correlacionam** comportamento (motor SenseiIA), e **coacham** o usuário de forma proativa, tendo o **WhatsApp como canal principal** (`review.html:Ferramentas Calendar,WhatsApp`; `yumi.html:L305-341` "cada mentor faz check-in diário no WhatsApp").

O **Hermes** já existente (`~/ktana-claude/app/api/whatsapp/coach/SOUL.md`) é exatamente esse motor coach — porém hoje é **1 persona única, mono-área, só do Julio, reativo, sem estado estruturado**. O protótipo descreve o produto **maduro** desse mesmo motor: multi-mentor, multi-área, multi-usuário, proativo, com dados. Hermes é o **backend conversacional** que dá vida às 40 telas; as telas são o **espelho visual** do estado que o Hermes cria e monitora.

**Recomendação:** repo novo **`ktana-pf`** (produto standalone), reusando o design do protótipo como referência, com o motor Hermes evoluído de mono-persona para orquestrador multi-mentor. MVP = onboarding conversacional (Yumi) + metas/hábitos por área + coach WhatsApp com cadência (check-in manhã/tarde + review semanal).

---

## 1. Visão do produto

**Pitch (do landing):** *"Seu time de vida. Mentores e especialistas de IA que cuidam da sua saúde, mente, carreira e finanças — 24 horas por dia."* (`landing.html:33-34`). Tag: *"Primeiro assistente grátis, pra sempre"* (`landing.html:32`). CTA de fechamento: *"Cuide da sua vida como cuida do trabalho."* (`landing.html:53`).

**O que é:** um "time pessoal de IA" que traz para a vida pessoal a lógica de gestão que founders aplicam ao trabalho — Roda da Vida (8 áreas), metas, hábitos, check-ins, review — mas operado por personagens IA (mentores estilo samurai/sensei) que conversam com o usuário e agem sobre dados reais dele.

**Público:** adulto que quer estruturar a vida pessoal com apoio contínuo — o arquétipo no protótipo é um empreendedor/profissional 30-40 (onboarding de exemplo: "empreendedora, 34, ansiedade, sono/alimentação/finanças" em `yumi.html:L232-341`; usuário demo "Julio Cesar" em `profile.html:L90`). Freemium com upsell (ver §1.1). Há um contraparte **PJ/negócio** (`settings.html:L342` link "Alternar para ambiente PJ" → `../tenant/dashboard/home.html`), confirmando que PF é um dos dois ambientes do ecossistema KTANA.

**Posicionamento regulatório/ético (baked-in):** toda tela sensível carrega disclaimer "IA não substitui profissional de saúde/psicologia/finanças" + números de emergência BR (CVV 188 em Mente/Propósito/Relacionamentos; SAMU/Bombeiros 192/193 em Saúde/Casa) — ex.: `area-mente.html:L473-477` (card CVV dedicado), `landing.html:60`, `onboarding.html:L213`. Dados "criptografados e armazenados no Brasil" (`onboarding.html:L214`; `settings.html` aba Privacidade E2E + storage SP).

### 1.1 Modelo de monetização (inconsistência a reconciliar)

O protótipo tem **duas tabelas de planos divergentes** — reportado, não resolvido:
- `settings.html` (aba Plano): **RONIN grátis** (1 mentor, 1 área, 100 ações/mês) · **BUSHI R$97** (3 mentores/áreas, 500 ações, voz) · **GUNDAN R$297** (8 mentores, ilimitado, cérebro cruzado) · **BAKUFU R$997** (+família +concierge).
- `review.html`: **"RONIN · R$97/mês"** (tela de ativação).

→ Decisão aberta: nomenclatura/preço dos tiers (ver §10).

---

## 2. Mapa das ~40 telas

Agrupadas por função. "Entidades" = objetos de dados que a tela implica. Citações = arquivo (linhas nas seções detalhadas §4).

### 2.1 Auth + Onboarding
| Tela | Propósito | Entidades/dados | Papel no fluxo |
|---|---|---|---|
| `auth/signup.html` `login.html` `verify.html` `forgot.html` | Criar conta / entrar / verificar email / recuperar senha | Usuário (email, senha, telefone) | Entrada. Signup é o CTA do landing |
| `landing.html` | Página de venda: pitch + 8 áreas + planos | Área (nome, ícone, descrição) | Aquisição |
| `yumi.html` | Conversa de onboarding com Yumi: coleta história → propõe time (áreas+mentores+especialistas). Aceite de termos obrigatório | Consent, história do usuário, proposta de time | Onboarding (entrada) |
| `onboarding.html` | Onboarding conversacional funcional (JS): aceita termos → nome → rotina → seleciona áreas → designa mentor por área → "ativam e mandam WhatsApp" | userName, selectedAreas[], mentor/área | Onboarding (motor). Redireciona p/ `dashboard.html` |
| `review.html` | "Revisar e ativar": mostra plano, áreas, ferramentas (Calendar/WhatsApp), hierarquia mentor→especialistas, avisos obrigatórios por área, consentimento | Plano, área→mentor→especialistas, consents | Gate final do onboarding → ativar |

### 2.2 Núcleo diário
| Tela | Propósito | Entidades/dados | Papel no fluxo |
|---|---|---|---|
| `dashboard.html` ("Meu dia") | Painel do dia: saudação+stats, comando central (chat Yumi), recomendações dos mentores (aceitar/ignorar), grid 8 áreas c/ status, feed de atividade dos mentores, "metas de hoje" monitoradas c/ fonte de confirmação | Stats diários, recomendação, área+status, atividade, meta-do-dia + fonte (Apple Watch/Calendar) | Home pós-login |
| `goals.html` ("Metas de Vida") | Metas com progresso, ring geral, resumo do mentor, CTA falar com mentor | Meta (título, categoria, timeframe, progress%, status, mentor) | Gestão de metas |
| `habits.html` | Hábitos por área com streak, fonte, mentor responsável | Hábito (nome, área, mentor, source, streak) | Gestão de hábitos |
| `chat.html` | Chat completo com um mentor (ex.: Dr. Kenji) — conversa 1:1 in-app | Mensagem, mentor | Interação conversacional (destino de "Falar com [mentor]") |
| `approvals.html` ("Recomendações") | Fila de recomendações dos mentores para aprovar/ignorar | Recomendação (mentor, texto, ação) | Loop de aprovação humana |
| `activity.html` | Log cronológico de tudo que mentores/especialistas fizeram "por você" (filtros Hoje/Semana/Mês) | Activity (time, agente, descrição, área) | Transparência/auditoria |

### 2.3 Roda da Vida (áreas) — template único, 8 instâncias
`area-saude` `area-mente` `area-carreira` `area-financas` `area-proposito` `area-produtividade` `area-relacionamentos` `area-casa`. Cada uma: back link, header da área, **card do mentor** (nome, tom, cadência de check-in, referências reais), **card de especialistas** (3, reportam ao mentor), **gráficos** de dados da área (único bloco que varia), **metas semanais**, **atividade recente do mentor**, disclaimer, botão "Falar com [mentor]".
Entidades: Área, Mentor, Especialista, Meta, Activity, datapoints da área. (detalhe e mentores por área em §4.3).

### 2.4 SenseiIA — inteligência comportamental
| Tela | Propósito | Entidades/dados |
|---|---|---|
| `sensei-painel.html` | Dashboard comportamental: score de plenitude + 4 scores (Saúde/Mente/Social/Energia) + evolução 7d + correlações descobertas | wellbeing score, área-score+trend, correlação (texto, par de fontes, ocorrências, confiança%) |
| `sensei-correlacoes.html` | Explorador de correlações: grafo neural animado + lista ranqueada | correlação (par de nós, direção, força%, fontes, ocorrências, tipo +/−) |
| `sensei-insights.html` | Feed de insights do dia, conversacional (Yumi), c/ ação por insight | insight (severidade crit/warn/ok, texto, ação) |
| `insights.html` | Insights autorados por mentores (Aiko/Yui/Takeshi/Sakura) cruzando áreas | insight (mentor, cadência, área, narrativa, 3 métricas) |
| `sensei-sessoes.html` | Histórico de "sessões" comportamentais analisadas (calls de venda, família, terapia) c/ scores | sessão (modo, título, data, scores Engajamento/Rapport/Tensão/Abertura, recomendação) |
| `sensei-pessoas.html` | Perfis comportamentais das pessoas com quem o usuário interage (CRM-de-humanos) | pessoa (nome, relação, scores, padrões, gatilho, melhor abordagem, série de rapport) |
| `brain.html` ("Seu Cérebro") | Grafo força-dirigido interativo de áreas + correlações c/ coeficiente assinado + atribuição a mentor | nó (20), link (26), correlação (par, coef −0.82..+0.76, narrativa, mentor) |
| `psychology.html` ("Mapa Interior") | Perfil psicológico inferido passivamente da conversa: MBTI + Eneagrama + PNL/VAK + meta-programas + confiança | psychology-profile (MBTI+eixos, Eneagrama tipo/asa/nível, VAK%, meta-programas, confiança, evidência) |
| `frameworks.html` | Catálogo de metodologias por área, cada uma "dona" de um mentor (a camada prescritiva) | framework (área, título, referências, 4 pilares, mentor) |

### 2.5 Conexões / Fontes / Wearables (o "sistema sensorial")
| Tela | Propósito | Entidades/dados |
|---|---|---|
| `connect.html` | Catálogo completo de integrações por categoria (Comunicação, Voz, Saúde, Social, Financeiro, Produtividade, IAs) | Connector (nome, categoria, status) |
| `wearables.html` | "Seus dispositivos = sentidos digitais", conectados via conversa c/ Yumi | Device (nome, tipo, métricas live, tags, last-sync) |
| `sensei-fontes.html` | Fontes que "alimentam o cérebro" (versão SenseiIA), c/ laudos médicos + áudio ambiente | Source (nome, tipo, status, métricas, tags/capacidades) |

### 2.6 Config / Perfil / Meta
| Tela | Propósito | Entidades/dados |
|---|---|---|
| `mentor-config.html` | Configurar 1 mentor: área, nome (sugerido Yumi), **cérebro=referências reais**, tom, agenda, metas | Mentor-config |
| `specialist-config.html` | Configurar especialistas sob um mentor: escopo, tópico, reporting line, tom, frequência | Specialist-config |
| `evolution.html` | "Sua Evolução": score 0-100 no tempo, % de alinhamento a role-models, before/after de comportamentos | evolution score, modeling {figura, área, %}, behavior delta |
| `spirit.html` ("Seu Espírito") | Hub de autoconhecimento/identidade: Ikigai + radar Roda da Vida + MBTI/Jung + valores + timeline | Ikigai quadrantes, valores, radar 8 áreas, jornada |
| `profile.html` | Perfil read-only do usuário como Yumi o entende | Usuário, MBTI, áreas+scores, roster de mentores, conexões |
| `settings.html` | Preferências: Geral (áreas, horários, canal), Conexões, Notificações (WhatsApp/Push/Email/Voz), Privacidade, Plano | preferences, toggles, plan tiers |
| `builder.html` `builder-workflows.html` `solutions.html` | Builder pessoal / builder de workflows / "Soluções para sua vida" — camada avançada de automação/montagem (não deep-read; inferido do título e header) | workflow, solução |

---

## 3. Loops centrais (fluxo de uso)

### 3.1 Loop de ATIVAÇÃO (uma vez)
```
landing → signup/verify → yumi.html/onboarding.html (conversa):
   aceita termos → conta história → seleciona áreas →
   Yumi propõe TIME (1 mentor + 3 especialistas por área) →
   review.html (revisa plano + consents) → "Ativar meus mentores" →
   mentores mandam 1ª mensagem no WhatsApp → dashboard.html
```
Fonte: `onboarding.html:L270-298` (script Yumi passo-a-passo, `resp.msg` do passo 3: *"vou designar um mentor especializado que vai te acompanhar pelo WhatsApp, voz e wearables"*); `review.html` (hierarquia + consent + botão Ativar).

### 3.2 Loop DIÁRIO (o coração)
```
manhã: Yumi envia briefing matinal (dashboard feed 08:00 "Yumi enviou briefing matinal") 
   + cada mentor faz check-in da sua área no WhatsApp
   ↓
dia: mentores MONITORAM dados (wearable/calendar/whatsapp) e emitem RECOMENDAÇÕES
   (dashboard "Recomendações dos mentores": Dr. Kenji, Yui…) → usuário Aceita/Ignora
   ↓
metas do dia sendo CONFIRMADAS por fonte real 
   (dashboard "Seus mentores cuidando hoje": "Apple Watch confirmou 22min às 07:45")
   ↓
tarde/noite: fechamento de hábitos (marca o X / don't break the chain)
```
Fonte: `dashboard.html:L219-430` (feed de atividade dos mentores por horário L352-377; metas monitoradas c/ fonte L384-428). Cadência descrita no Hermes SOUL: check-in manhã / fechamento tarde / review semanal (`SOUL.md:L38-42`).

### 3.3 Loop SEMANAL (review)
```
segunda: review semanal (placar da semana, o que travou, compromisso da próxima)
   ↓
SenseiIA CORRELACIONA a semana (sono×humor, treino×produtividade, instagram×evitação…)
   ↓
insights → ajuste de metas/hábitos → evolution score sobe
```
Fonte: `SOUL.md:L41` (revisão semanal segunda); motor de correlação em `sensei-correlacoes.html` / `brain.html`; evolução em `evolution.html`.

### 3.4 Loop de INTELIGÊNCIA (contínuo, background)
```
Fontes (Apple Watch, Oura, WhatsApp, Calendar, Laudos, Instagram…) 
   → ingestão → motor de correlação (coeficientes + ocorrências + confiança)
   → insights atribuídos a mentores → perfil psicológico refinado (passivo)
   → mentores adaptam TOM/abordagem ao perfil (psychology → communication style)
```
Fonte: `sensei-fontes.html` (catálogo de sensores) → `brain.html`/`sensei-correlacoes.html` (correlações) → `insights.html`/`sensei-insights.html` → `psychology.html:L469` ("Dr. Kenji usa linguagem visual; Takeshi apresenta opções… todos respeitam estilo proativo").

---

## 4. Modelo de dados inferido

### 4.1 Entidades principais e relações
```
User (1)
 ├─ Identity           (perfil, valores, personalidade, princípios)      [MeView MeIdentity]
 ├─ Health             (tipo sanguíneo, condições, meds, sono, dieta…)   [MeView MeHealth]
 ├─ PsychologyProfile  (MBTI, Eneagrama, PNL/VAK, meta-programas, conf%) [psychology.html]
 ├─ Functioning        (peak_hours, energy givers/drainers, decisão…)    [MeView MeFunctioning]
 ├─ LifeArea (8)  ──1:1── Mentor ──1:N── Specialist(≤3)
 │      ├─ Goal (N)     (título, categoria, timeframe, target_date, progress%, status, mentor)
 │      ├─ Habit (N)    (nome, área, mentor, source, streak, cadência)
 │      └─ AreaMetrics  (datapoints da área p/ gráficos)
 ├─ Source/Connector (N)  (wearable, social, banco, calendar, laudo, LLM…)
 │      └─ Signal (N)   (leitura bruta: BPM, sono, HRV, msg sentiment, evento calendar…)
 ├─ Correlation (N)     (par de nós, coeficiente/força, ocorrências, confiança, mentor)
 ├─ Insight (N)         (mentor autor, área, severidade, narrativa, métricas, ação)
 ├─ Recommendation (N)  (mentor, texto, ação, status aceito/ignorado)
 ├─ Session (N)         (modo, scores comportamentais, recomendação)  [sensei-sessoes]
 ├─ Person (N)          (relação, scores, padrões, gatilho, melhor abordagem) [sensei-pessoas]
 ├─ ActivityLog (N)     (timestamp, agente, descrição, área)
 ├─ Channel/Connection  (WhatsApp instance, Email, Push, Voz)
 └─ Plan/Subscription   (tier, quotas, uso)
```

### 4.2 Agentes (é o coração do modelo)
- **Yumi** — anfitriã/orquestradora única. Conduz onboarding, envia briefing matinal, é o "comando central", responde no dashboard, e é o intermediário de TODA configuração ("via Yumi"). (`yumi.html`, `dashboard.html:L455` sender "Yumi — Mentora", `pf-chat-widget.js:L22-37`).
- **Mentor** (1 por área) — persona nomeada com: `nome`, `role`, `área`, `tom` (multi-select: Motivacional/Analítico/Gentil/Direto/Empático/Desafiador/Baseado em dados/Holístico), `cérebro` = lista de **referências reais** (autores/pensadores cuja filosofia ele absorve), `agenda` (check-in diário + revisão semanal). (`mentor-config.html`).
- **Specialist** (≤3 por mentor) — sub-agente de tópico estreito com `reporting line` explícita ao mentor, `tópico`, `escopo` (tags), `tom`, `frequência`. (`specialist-config.html`).

### 4.3 Roster de mentores por área (do protótipo)
| Área | Mentor | Especialistas | Referências (cérebro) | Check-in |
|---|---|---|---|---|
| Saúde | **Dr. Kenji** | Yui (Alimentação), Ryu (Atividade), Aiko (Sono) | Peter Attia, Huberman | diário 07:30 |
| Mente | **Sensei Sora** | Hina (Terapeuta), Zen (Meditação), Taro (Conselheiro) | Brené Brown, Manson, Monja Coen | diário 08:00 |
| Carreira | **Hiroshi** | Mika (Personal Brand), Koji (Networking), Ren (Liderança) | Naval, Sinek, Cal Newport | seg 09:00 |
| Finanças | **Takeshi** | Nao (Orçamento), Shin (Investimentos), Mei (Metas) | Nigro, Housel, Ramit Sethi | seg 08:00 |
| Propósito | **Sensei Hiro** | Yume (Visão), Kaze (Impacto), Tsubame (Autoconhecimento) | Frankl, Ikigai, Sinek | sex 20:00 |
| Produtividade | **Takeshi**† | Ren (Foco), Nao (Rotinas), Jin (Projetos) | Newport, Clear, Allen/GTD | diário 06:30 |
| Relacionamentos | **Sakura** | Hana (Comunicação), Riko (Social), Aki (Família) | Perel, Gottman, Carnegie | qua 19:00 |
| Casa | **Mika**† | Haru (Contas), Sora (Organização), Taro (Compras) | Marie Kondo, Ramit Sethi | seg 09:00 |

Fonte: `area-*.html` (cards de mentor/especialista) + `frameworks.html` + `review.html`.
† **Colisões de nome a reconciliar** (risco se IDs forem por nome): "Takeshi" = Finanças + Produtividade; "Mika" = specialist Carreira + mentor Casa; "Sora" = mentor Mente + specialist Casa; "Ren/Nao/Taro" repetem entre áreas. Também há **roster divergente** entre telas `sensei-*` (analistas genéricos "Sensei") e `pf-*` (mentores nomeados). → §10 decisão aberta.

### 4.4 Catálogo de fontes/sensores (input layer)
- **Wearables:** Apple Watch Ultra 2 (FC/Sono/Atividade/ECG/SpO2), Oura Ring Gen 3 (Readiness/Sono/HRV/Temp); compatíveis: Garmin, Whoop 4.0, Fitbit, Samsung Galaxy Watch, Xiaomi, Meta Ray-Ban. (`wearables.html`, `sensei-fontes.html`)
- **Saúde:** Apple Health, Google Fit, **Laudos Médicos via OCR** (hemograma/cortisol/tireoide). (`connect.html:L216-255`, `sensei-fontes.html`)
- **Comunicação:** WhatsApp (234 contatos, análise tom/frequência/padrões), Telegram, Email (Gmail/Outlook). (`connect.html:L118-157`)
- **Voz:** **ElevenLabs** (voz IA que LIGA para o usuário), Telefone. (`connect.html:L167-193`)
- **Social:** Instagram (tempo→evitação emocional), LinkedIn, Twitter/X, YouTube, TikTok. (`connect.html:L265-330`)
- **Financeiro:** Open Banking/Open Finance, Nubank/Bancos, Google Sheets. (`connect.html:L340-379`)
- **Produtividade:** Google Calendar, Todoist/Notion, Spotify (humor pela música). (`connect.html:L389-428`)
- **Áudio ambiente** (microfone como sensor passivo em reuniões) + **Plugin Videoconferência** (Zoom/Meet/Teams). (`sensei-fontes.html`)
- **LLMs:** Claude (Anthropic) = "LLM principal dos mentores" (status Ativo), Groq, Gemini. (`connect.html:L438-477`)

> Nota de privacidade recorrente: "KTANA não armazena seus dados, consulta em tempo real" (`connect.html:L493`, `sensei-fontes.html:L292`). Isso é uma **promessa de arquitetura** que precisa ser validada — conflita com necessidade de estado (metas/hábitos/correlações históricas). → §10.

---

## 5. Onde o HERMES se integra (o ponto central)

**Tese:** Hermes é o **motor conversacional que cria e monitora** todo o estado do PF. As 40 telas são a **manifestação visual** do que Hermes escreve/lê. Concretamente, o Hermes desempenha 3 papéis que já estão na sua SOUL, mas de forma embrionária:

### 5.1 O Hermes de HOJE (produção)
- Arquivo: `~/ktana-claude/app/api/whatsapp/coach/SOUL.md` + `webhook/route.ts`.
- Persona **única** "HERMES — coach pessoal e chefe de gabinete" (`SOUL.md:L1-4`).
- Frameworks: **4DX** (WIG, lead vs lag) + **Hábitos Atômicos** (óbvio/fácil/satisfatório, identidade>meta) + **Roda da Vida** (`SOUL.md:L16-24`).
- **Uma área por vez** — "NÃO despeje 7 áreas de uma vez" (`SOUL.md:L20`). Área ativa = Founder/Negócio.
- **Cadência definida na SOUL** (check-in manhã / fechamento tarde / review semanal — `SOUL.md:L38-42`), mas **não implementada**: o `webhook/route.ts` é 100% **reativo** (só responde inbound; não há scheduler).
- **Só o Julio:** `AUTHORIZED_NUMBER = "5511951854654"` hardcoded (`webhook/route.ts:L14,L164`). 1 instância Evolution "ktana".
- **Memória não-estruturada:** lê cérebro via `POST /memory/search` e grava aprendizados como `episode` de texto livre via `/agent/remember` (`webhook/route.ts:L43-77,L186`). NÃO há tabela de goals/habits/check-ins estruturada.
- Modelo `claude-haiku-4-5`, stateless (sem histórico de conversa persistido).

### 5.2 O que o Hermes precisa CRIAR (write path)
| Momento | Hermes faz | Escreve em (entidade) | Telas que refletem |
|---|---|---|---|
| Onboarding | conduz a conversa Yumi, extrai história, propõe áreas + designa mentores/especialistas | User, LifeArea, Mentor, Specialist, Consent | `yumi.html`, `onboarding.html`, `review.html` |
| Definição de plano | co-cria metas (4DX WIG + lead measures) e hábitos (Atômicos) por área, com o usuário | Goal, Habit | `goals.html`, `habits.html`, `mentor-config.html` |
| Aprendizado | consolida rotina, gatilhos, "o que tira do trilho", perfil psicológico | Functioning, PsychologyProfile | `psychology.html`, `spirit.html`, `settings` |

### 5.3 O que o Hermes precisa MONITORAR (read + act path)
| Momento | Hermes faz | Lê de | Telas |
|---|---|---|---|
| Check-in manhã | "quais 1-3 movimentos de hoje?" + briefing | Goal, Habit, Calendar | `dashboard.html` feed |
| Durante o dia | detecta sinal (sono curto, HRV baixo) → emite recomendação | Signal (wearable), Correlation | `dashboard`/`approvals.html` |
| Confirmação | valida meta via fonte ("Apple Watch confirmou 22min") | Signal | `dashboard.html:L392` |
| Fechamento tarde | cobra hábitos ("marcou o X?") | Habit/streak | `habits.html` |
| Review semanal | placar + o que travou + correlações | Goal, Correlation, Insight | `review`/`sensei-*`/`evolution` |

### 5.4 SOUL: o que já cobre vs o que falta
| Necessidade do produto | SOUL atual cobre? | Gap |
|---|---|---|
| Coaching 4DX + Hábitos Atômicos + Roda da Vida | ✅ (`SOUL.md:L16-24`) | — |
| Postura de coach (espelho, socrático, accountability) | ✅ (`SOUL.md:L9-14`) | — |
| Constituição/segurança (nunca humano, não inventar, escalar) | ✅ (`SOUL.md:L44-50`) | — |
| **Multi-mentor por área** (Yumi orquestra Kenji/Takeshi/Sakura…) | ❌ persona única | Precisa virar **orquestrador de personas** — 1 SOUL-base + SOULs de área derivadas de `mentor-config` |
| **Todas as áreas em paralelo** | ❌ "uma por vez" | Modelo do protótipo é 8 áreas simultâneas (com cadência distinta por mentor) |
| **Estado estruturado** (goals/habits/check-ins) | ❌ episódios de texto | Precisa de tabelas + tools de leitura/escrita |
| **Ingestão de sinais** (wearable/calendar/social) | ❌ nenhuma | Precisa de conectores + normalização em Signal |
| **Cadência proativa** (scheduler) | ❌ só reativo | Precisa de jobs agendados (manhã/tarde/semanal) |
| **Multi-usuário** | ❌ Julio-only | Precisa de tenant/user isolation por número |

---

## 6. Loop de monitoramento por WhatsApp (arquitetura)

**Premissa validada no protótipo:** o WhatsApp **não é uma área separada** — é o **canal principal** através do qual todos os mentores agem. `settings.html` (Geral → "Canal principal: WhatsApp"); `review.html` lista WhatsApp como "Ferramenta"; `yumi.html:L305-341` "cada mentor faz check-in diário no WhatsApp"; `pf-chat-widget.js:L155` mentor responde "te mando a atualização pelo WhatsApp".

### 6.1 Fluxo reativo (inbound — já existe hoje)
```
Usuário (WhatsApp) → Evolution API (instância) → webhook público c/ token anti-spoof
  → resolve tenant/user pelo número → recall cérebro + estado (goals/habits)
  → seleciona persona (Yumi orquestra, ou mentor da área em foco)
  → Claude (system = SOUL-base + SOUL-área + contexto + perfil psicológico)
  → resposta WhatsApp → grava aprendizado + atualiza estado
```
Já implementado (parcial) em `webhook/route.ts` — falta: resolução multi-user, seleção de persona, estado estruturado.

### 6.2 Fluxo proativo (outbound — a construir)
```
Scheduler (cron por usuário/mentor, respeitando "Não perturbe" 22h-07h de settings)
  ├─ 07:30  Yumi: briefing matinal (resumo dos mentores)
  ├─ manhã  cada mentor: check-in da sua área ("1-3 movimentos de hoje?")
  ├─ evento-driven: sinal de wearable/calendar dispara recomendação do mentor da área
  ├─ ~21:00 fechamento: "marcou o X dos hábitos?"
  └─ segunda: review semanal (placar + correlações do SenseiIA)
```
Cadência já descrita na SOUL (`SOUL.md:L38-42`) e nas telas (dashboard feed 08:00; `settings` horários matinal 07:30/noturno 21:00; check-ins por mentor em §4.3). Falta o **motor de agendamento** e o **motor de eventos** (ingestão → regra → mensagem).

### 6.3 Ingestão de sinais → ação
```
Conector (Apple Watch/Oura/Calendar/WhatsApp-sentiment/Laudo) → normaliza em Signal
  → motor SenseiIA correlaciona (coeficiente, ocorrências, confiança)
  → se limiar → Insight/Recommendation atribuído ao mentor da área
  → mentor decide: notificar agora (WhatsApp) ou guardar p/ review
```
(`sensei-fontes.html` = sensores; `sensei-correlacoes.html`/`brain.html` = motor; `dashboard`/`approvals` = entrega.)

---

## 7. Arquitetura técnica proposta (produto standalone)

```
┌───────────────────────────── FRONTEND (Next.js) ─────────────────────────────┐
│ Web app PF standalone — reusa o design das 40 telas (Zen Dots/#D70030/Satoshi)│
│ landing · auth · onboarding(Yumi) · dashboard · áreas · sensei · config       │
└───────────────┬──────────────────────────────────────────────┬───────────────┘
                │ (API REST/BFF · zero secret no front)          │
┌───────────────▼──────────────── BACKEND (API) ────────────────▼───────────────┐
│ Auth/User · LifeArea/Mentor/Specialist · Goal/Habit/Checkin · Source/Signal   │
│ Correlation/Insight/Recommendation · Person/Session · Plan/Billing · Audit    │
│ Postgres (schema por tenant, à la decisão KTANA Assistant) + Redis + jobs     │
└───────┬──────────────────┬───────────────────┬───────────────────┬───────────┘
        │                  │                   │                   │
┌───────▼──────┐   ┌───────▼───────┐   ┌───────▼────────┐  ┌───────▼──────────┐
│ MOTOR HERMES │   │ CANAL WhatsApp│   │ INGESTÃO SINAIS│  │ MOTOR SENSEI     │
│ Letta(VPS217)│   │ Evolution API │   │ wearables/cal/ │  │ correlação +     │
│ + cérebro    │   │ (webhook+send)│   │ social/laudo   │  │ perfil psi       │
│ SOUL-base +  │   │ 1 inst/tenant │   │ → Signal       │  │ (batch/stream)   │
│ SOUL por área│   │ + scheduler   │   │                │  │                  │
└──────────────┘   └───────────────┘   └────────────────┘  └──────────────────┘
```

- **Frontend:** Next.js reusando o design system do protótipo (o CSS já é maduro; migrar de HTML estático para componentes). Zero secret no front (BFF).
- **Backend:** API própria (NestJS ou Next API routes) com o modelo de dados de §4. **Estado estruturado** (não texto livre no cérebro).
- **Motor Hermes:** **Letta self-hosted (VPS 217.196.63.151)** + cérebro `memory.ktana.ai` como memória de longo prazo (já é o stack do coach hoje). Evoluir de 1 SOUL para **SOUL-base (constituição/postura) + SOUL-área derivada de `mentor-config`** por mentor; Yumi = camada orquestradora.
- **Canal WhatsApp:** Evolution API (instância `ktana` hoje; multi-tenant = 1 instância por usuário ou 1 Meta Business API compartilhada — decisão KTANA Assistant 26/04 previa AMBAS as opções). **Scheduler** para cadência proativa.
- **Ingestão wearables/fontes:** conectores por provedor (Apple Health/Oura/Google Calendar/Open Finance) → normaliza em `Signal`.

### 7.1 Multi-tenant? (o que o protótipo sugere)
- O protótipo é **claramente multi-usuário** (tem `auth/signup`, planos/quotas, "membro desde", perfil por usuário) — logo **produto white-label/SaaS para muitos usuários**, não só Julio. (`auth/signup.html`, `settings` Plano, `profile.html:L90`).
- Porém o **Hermes de hoje é Julio-only hardcoded**. Gap central de MVP→produto.
- Decisão de infra já registrada no cérebro para o KTANA Assistant: **"SCHEMA SEPARADO POR TENANT"** (não RLS shared) + **KYC obrigatório todos os planos** + módulo PF era "POSTERIOR ao PJ" (decisão 26/04/2026). → este Discovery pode reabrir a ordem PF vs PJ (§10).

---

## 8. Recomendação de repo/host

**Recomendado: novo repo `ktana-pf`** (produto standalone).

Justificativa:
1. `ktana-prototype` é um **monorepo de protótipos HTML estáticos** (contém `pf/`, `pj/`, `admin/`, `ktanaads/`, `social-agencia/`, `tenant/` — protótipos de venda/demonstração, GitHub Pages). Não é base de produto — misturar produto real ali polui o protótipo e vice-versa (viola versionamento limpo).
2. O produto real é **Next.js + backend + Letta + Postgres + Evolution**, incompatível com a natureza estática do protótipo.
3. O motor Hermes já vive em `ktana-claude` (admin). O produto PF standalone **não deve** herdar o acoplamento ao admin — daí `MeView.tsx` ser "embrião no admin" e o produto ser "fora do admin".
4. `ktana-prototype/pf/` permanece **imutável como referência de design** (as 40 telas viram o design contract do `ktana-pf`).

**Host:** frontend Vercel (padrão KTANA/EI), backend + Letta na VPS 217 (onde o coach já roda), Evolution já na VPS 217, cérebro `memory.ktana.ai`. Domínio: slug em `ktana.ai` ou subdomínio dedicado (decisão do Julio — não criar sem pedido explícito, cf. regra de slug).

---

## 9. Breakdown do projeto (fases GSD)

```
FASE 0 · DISCOVERY  ← ESTE DOC (entender + organizar)
FASE 1 · SPEC       → especificar o produto standalone (entidades §4, contratos API, telas do MVP)
FASE 2 · ISSUES     → quebrar em issues atômicas
FASE 3 · STORIES    → agrupar em stories ≤2 dias
FASE 4 · PLAN       → ensemble Maestri (arquiteto + PM + eng + UX + jurídico saúde/LGPD)
FASE 5 · EXEC       → build por fatias verticais
FASE 6 · VALIDATE   → RALF + navegação + stakeholder
```

### 9.1 Fases de BUILD priorizadas (proposta de sequência)

**MVP (Fatia 1) — "Coach de vida no WhatsApp que funciona":**
- Objetivo: um usuário faz onboarding conversacional, define metas+hábitos de 1-3 áreas, e recebe coaching proativo por WhatsApp (check-in manhã/tarde + review semanal) com estado estruturado.
- Inclui: auth/onboarding (Yumi) · modelo Goal/Habit/Checkin · Hermes multi-área (SOUL-base + SOUL-área) · canal WhatsApp reativo **+ scheduler proativo** · dashboard "Meu dia" (leitura do estado) · multi-usuário básico (remove Julio-only).
- Entrega valor sozinha: é o "primeiro assistente grátis" do landing, sem depender de wearables/SenseiIA.

**Fatia 2 — Roda da Vida completa (8 áreas + mentores/especialistas):**
- Objetivo: time completo configurável. `mentor-config`/`specialist-config`, telas de área, referências/tom por mentor, hierarquia mentor→especialista.

**Fatia 3 — Sistema sensorial (conexões + wearables):**
- Objetivo: ingestão de sinais. Apple Health/Oura/Google Calendar/WhatsApp-sentiment → `Signal`. Confirmação de metas por fonte real ("Apple Watch confirmou…").

**Fatia 4 — SenseiIA (inteligência comportamental):**
- Objetivo: motor de correlação (coeficientes/ocorrências/confiança), insights atribuídos a mentores, perfil psicológico passivo, `brain`/`correlacoes`/`pessoas`/`sessoes`.

**Fatia 5 — Monetização + camada avançada:**
- Objetivo: planos/quotas/billing, voz (ElevenLabs), builder/workflows/solutions, família (BAKUFU).

---

## 10. Riscos + decisões abertas (para levar ao Julio)

**Decisões abertas (precisam do Julio):**
1. **PF vs PJ — ordem.** Decisão de 26/04/2026 pôs "módulo PF POSTERIOR ao PJ". Este produto PF standalone contradiz isso? Reabrir prioridade?
2. **Repo/host:** aprovar `ktana-pf` novo (recomendado) vs evoluir `ktana-prototype`.
3. **Multi-tenant / público:** produto SaaS white-label para muitos usuários (o protótipo sugere) ou ferramenta pessoal do Julio primeiro? Define tudo (auth, billing, isolamento, KYC).
4. **Planos/preços:** reconciliar `settings.html` (RONIN grátis→BUSHI 97→GUNDAN 297→BAKUFU 997) vs `review.html` (RONIN R$97). Nomenclatura final dos tiers.
5. **Promessa "não armazena dados / consulta em tempo real"** (`connect.html:L493`) vs necessidade de estado histórico (metas/hábitos/correlações). Definir política real de dados — crítico p/ LGPD e p/ arquitetura.
6. **Relação com KTANA ME do admin** (`MeView.tsx`): descontinuar o embrião no admin e migrar p/ `ktana-pf`, ou manter admin como back-office e PF como produto? (recomendação: migrar; admin vira ferramenta interna).
7. **WhatsApp multi-tenant:** 1 instância Evolution por usuário (QR/Baileys) vs Meta Business API oficial compartilhada (decisão 26/04 previa AMBAS — confirmar p/ escala).
8. **Roster de agentes:** unificar nomes (colisões Takeshi/Mika/Sora; roster `sensei-*` genérico vs `pf-*` nomeado). Nomes fixos de fábrica ou o usuário nomeia via Yumi?

**Riscos + mitigação:**
| Risco | Impacto | Mitigação |
|---|---|---|
| **Regulatório saúde/psicologia** (mentores dão conselho de saúde/mental/financeiro) | Alto | Disclaimers já baked-in (IA≠profissional, CVV/SAMU). Envolver `juridico-regulatorio-saude` + LGPD dado sensível (art.11) na SPEC. NÃO diagnosticar. |
| **LGPD — dado sensível massivo** (saúde, biometria wearable, laudos, sentimento de mensagens, áudio ambiente) | Alto | Base legal + consentimento granular (já há aba Privacidade). Áudio ambiente/laudos = alto risco → opt-in explícito, minimização. |
| **Hermes escala de 1 persona/usuário → N×N (multi-mentor×multi-user)** | Alto | Fatiar: MVP multi-área/1 usuário → depois multi-user. Letta + schema por tenant. |
| **Promessa "não armazena" incompatível com produto stateful** | Médio | Resolver decisão #5 antes de codar (evita retrabalho de arquitetura). |
| **Custo LLM proativo** (N mentores × N check-ins/dia × N usuários) | Médio | Roteamento de modelo (haiku p/ check-in, opus p/ review), batat cadência, "Não perturbe". |
| **Ingestão wearables** (APIs Apple/Oura/Whoop têm limites e OAuth complexo) | Médio | Fatia 3 isolada; começar por Apple Health + Google Calendar (mais acessíveis). |
| **Áudio ambiente / plugin de videoconferência** (gravar reuniões) | Alto (legal) | Provavelmente FORA do MVP; requer consentimento de terceiros. Flag jurídico. |

---

## Apêndice · Cobertura de leitura (anti-alucinação)
- **Lidas na íntegra (orquestrador):** `landing.html`, `onboarding.html`, `dashboard.html`, `pf-chat-widget.js`, `goals.html`(parcial), Hermes `SOUL.md` + `webhook/route.ts`, `MeView.tsx`(tipos+greps).
- **Extraídas por agentes Explore (com citação linha):** 8× `area-*.html`; `sensei-painel/sessoes/insights/correlacoes/pessoas/fontes`, `insights`, `brain`, `psychology`, `frameworks`; `connect`, `wearables`, `mentor-config`, `specialist-config`, `activity`, `evolution`, `spirit`, `yumi`, `profile`, `settings`.
- **Confirmadas por título/header (não deep-read):** `chat.html`(chat mentor), `approvals.html`(recomendações), `builder.html`, `builder-workflows.html`, `solutions.html`, `review.html`(grep de copy), `auth/*`.
- **Conflitos reportados (não inventados):** planos RONIN grátis vs R$97; roster de mentores divergente `sensei-*` vs `pf-*`; atribuição de sono "Watch/Check-in" vs "Oura"; promessa "não armazena" vs estado stateful; colisões de nomes de agentes.
</content>
</invoke>
