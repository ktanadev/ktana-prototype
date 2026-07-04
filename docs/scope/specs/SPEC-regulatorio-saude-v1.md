# SPEC · KTANA PF "Seu time de vida" — FRONTEIRA REGULATÓRIA E ARQUITETURA DE CONSENTIMENTO (SAÚDE) — v1

- **Data:** 2026-07-04
- **Fase:** GSD FASE 1 · SPEC (seção regulatória/jurídica) — documento, NÃO código
- **Autor:** Jurídico Regulatório — Saúde Digital / Healthtech (sessão SPEC)
- **Escopo desta SPEC:** define a fronteira regulatória (SaMD × bem-estar × ato médico), a base legal LGPD para dado sensível de saúde, a arquitetura de consentimento, as fronteiras de conteúdo dos agentes-mentores de saúde/psicologia, e os requisitos que viram REGRA de arquitetura para o CTO/Cyber. NÃO especifica UI/banco/API — apenas os *constraints* que essas camadas devem obedecer.
- **Fontes canônicas lidas (anti-alucinação):** protótipo `~/ktana-prototype/pf/` — `onboarding.html`, `connect.html`, `area-saude.html`, `psychology.html`, `wearables.html`, `settings.html`; Discovery `~/ktana-prototype/docs/discovery/2026-07-04-ktana-pf-hermes-discovery-v1.md`. Cada afirmação cita `arquivo:linha` ou a norma.
- **Decisões travadas Julio 2026-07-04 (input):** (1) multi-tenant SaaS; (2) ARMAZENAR estado com consentimento; (3) INCLUIR saúde no MVP (wearables Apple Watch/Oura, laudos médicos, análise de sentimento de mensagens); (4) produto = repo novo `ktana-pf`.

---

## ⚠️ RESSALVA DE VIGÊNCIA (obrigatória — anti-alucinação regulatória)

Todas as normas abaixo estão citadas com número e ano. O conhecimento desta análise tem **corte em janeiro/2026**. RDCs da ANVISA e Resoluções do CFM/CFP são revisadas com frequência. **Antes do build e antes de qualquer publicidade, o DPO/jurídico externo DEVE reconfirmar a vigência e a redação atual de cada norma citada** (especialmente RDC ANVISA 657/2022, RDC 751/2022, Resolução CFM 2.314/2022, Resolução CFP 09/2018 e o rol de bases legais do art. 11 da LGPD). Onde eu distingo "exigência legal" de "boa prática recomendada", a marcação é explícita. Onde há dúvida de enquadramento caso a caso, está sinalizado como **decisão do DPO/jurídico** — não resolvido por presunção.

---

## 0. TL;DR (para o orquestrador / CTO / Cyber)

**O produto NÃO é SaMD — desde que o claim seja disciplinado.** KTANA PF é **software de bem-estar / coaching de estilo de vida com decisão-suporte**, fora do escopo da ANVISA, PORQUE não tem finalidade médica declarada: não diagnostica, não mede grandeza clínica para decisão médica, não prescreve, não trata doença. Ele **organiza, sinaliza e educa** — o usuário decide, e para qualquer questão clínica é **encaminhado a profissional**. Essa fronteira é frágil e depende inteiramente do **claim** (§1). Basta um mentor "detectar TDAH", "indicar hipotireoidismo pelo laudo" ou "ajustar/suspender medicação" para o produto cruzar para **ato médico** (Lei 12.842/2013) e/ou **SaMD** (ANVISA RDC 657/2022 + 751/2022). O disclaimer já embutido em `area-saude.html:616` ("não fazem diagnósticos, não prescrevem medicamentos") é a âncora correta — precisa virar comportamento *enforced*, não só texto.

**Base legal LGPD:** dado de saúde é **sensível** (art. 5º, II + art. 11 da Lei 13.709/2018). A base legal para o MVP é **consentimento específico e destacado** (art. 11, I) — NÃO o consentimento genérico de "aceitar termos". O aceite único de `onboarding.html:217` é **insuficiente** para saúde: precisa de consentimento **granular por tipo de dado e por finalidade**, separado, revogável.

**O que fica FORA do MVP por risco (veredicto §7):** (a) **áudio-ambiente / microfone passivo** e **plugin de videoconferência** (grava terceiros sem consentimento — `discovery §4.4`); (b) **análise de sentimento de conteúdo de conversas de WhatsApp com terceiros** (`connect.html:132` "mentores observam conversas") na forma de leitura do teor de mensagens de terceiros; (c) **inferência psicológica passiva apresentada como perfil clínico** (`psychology.html:262-272` MBTI/Eneagrama/"nível de saúde" com 89% de "confiança"); (d) **ligação de voz IA proativa** (ElevenLabs, `connect.html:181`) tratando de saúde sem gate de consentimento reforçado. Laudos médicos por OCR e biometria de wearables **podem entrar** no MVP, com consentimento destacado e a fronteira de conteúdo do §4.

**3-5 regras de arquitetura que CTO/Cyber DEVEM obedecer (§6):**
1. **Consentimento é GATE de coleta** — nenhum conector/ingestão de dado sensível ativa sem consentimento específico registrado (versionado, com hash, timestamp, finalidade). Sem consentimento válido → coleta bloqueada no backend, não só na UI.
2. **Criptografia de dado sensível em repouso e em trânsito** + **segregação** do dado de saúde (chave/coluna/tabela apartada), com o "não armazena" de `connect.html:493` **removido/corrigido** (é falso frente à decisão de armazenar).
3. **Isolamento multi-tenant real** — dado de um usuário nunca acessível por outro; `user_id`/`tenant_id` sempre da sessão server-side, RLS efetivo, zero cross-tenant.
4. **Log de acesso a dado sensível (audit trail imutável)** — quem/quando/qual finalidade acessou saúde, encadeado (SHA-256), para prestação de contas à ANPD (art. 37 LGPD).
5. **Protocolo de crise e disclaimer como comportamento do agente** — detecção de ideação suicida/emergência → resposta padrão CVV 188 / SAMU 192, e bloqueio de linguagem diagnóstica/prescritiva na camada do orquestrador Hermes (guardrail server-side, não confiar no prompt).

---

## 1. CLASSIFICAÇÃO DO PRODUTO — SaMD? Ato médico? Teste psicológico?

### 1.1 É SaMD (Software as a Medical Device)?

**Veredicto: NÃO — se o claim for disciplinado. SIM — se o claim prometer finalidade médica.**

**Norma aplicável (confirmar vigência):**
- **ANVISA RDC 657/2022** — regulariza dispositivos médicos, incluindo **software como dispositivo médico**. O gatilho é a **finalidade médica**: software é dispositivo médico quando destinado a *diagnóstico, prevenção, monitoramento, tratamento ou alívio de doença*, entre outras finalidades médicas.
- **ANVISA RDC 751/2022** — classificação de risco (Classes I a IV) por regras (inspiradas no **IMDRF** — *Software as a Medical Device: Possible Framework for Risk Categorization and Corresponding Considerations*, 2014). Risco = (significância da informação clínica fornecida) × (estado/condição do paciente).
- **Boa prática de referência (não é norma vinculante):** guias da ANVISA e do IMDRF distinguem **software de bem-estar/estilo de vida** ("wellness/lifestyle") — que **não** tem finalidade médica e fica **fora** do escopo — de **SaMD**.

**Por que KTANA PF fica FORA (na configuração de bem-estar):**
- O produto se posiciona como **coaching de vida** ("mentores que cuidam da sua saúde, mente, carreira e finanças" — `landing.html:33-34` via Discovery §1). É apoio a **hábitos e estilo de vida**, não a manejo de doença.
- Os gráficos de saúde (`area-saude.html`: sono, FC, nutrição) são **espelho de dados do próprio wearable** (Apple Health) para **organização e educação** — não geram *output clínico* nem substituem medição médica. Confirmação de meta ("Apple Watch confirmou 22min") é *tracking de hábito*, não medição diagnóstica.
- O disclaimer nuclear já está correto: *"não substituem acompanhamento médico profissional. Não fazem diagnósticos, não prescrevem medicamentos e não substituem consultas"* (`area-saude.html:616`).

**O que FARIA virar SaMD (linha que não se cruza) — cada um destes muda o enquadramento:**
| Comportamento/claim proibido no MVP | Por que vira SaMD/ato médico |
|---|---|
| "Detectamos apneia / arritmia / hipotireoidismo a partir do seu sono/FC/laudo" | Diagnóstico/triagem clínica a partir de sinal fisiológico = finalidade médica |
| "Seu laudo indica que você tem [doença]" (interpretação do laudo OCR) | Interpretação diagnóstica de exame = ato médico + SaMD |
| "% de TDAH / você tem depressão / seu nível de ansiedade é X" | Diagnóstico nosológico psiquiátrico |
| "Ajuste/pare/aumente a dose do seu remédio" | Prescrição = ato médico privativo |
| Alarme clínico acionável ("procure emergência AGORA por causa da sua FC") como decisão automatizada | Software que dirige conduta médica = SaMD de risco elevado |

**Regra de claim (o produto vive ou morre aqui):** o software **organiza, mede o que o wearable já mede, sinaliza tendência e educa**; **o usuário/profissional decide**. Linguagem permitida: "seus dados de sono estão abaixo da sua meta", "vale conversar com seu médico sobre isso", "aqui está o que a ciência do sono diz sobre higiene do sono". Linguagem proibida: qualquer verbo de diagnóstico, prescrição ou detecção de transtorno/doença (§4).

### 1.2 É ato médico? (Lei 12.842/2013)

**Veredicto: NÃO — desde que nenhum agente diagnostique nem prescreva.**
- **Lei 12.842/2013 (Lei do Ato Médico), art. 4º:** são privativas do médico atividades como a **formulação do diagnóstico nosológico** e a respectiva prescrição terapêutica. (Confirmar redação vigente — houve dispositivos vetados.)
- KTANA PF **não pode** formular diagnóstico nem prescrever. Mantém-se como **decisão-suporte / psicoeducação / organização de hábitos**, com o clínico humano no comando de qualquer questão clínica (encaminhamento).
- **Não é telemedicina** (Resolução CFM 2.314/2022) porque **não há médico prestando ato médico à distância** dentro do app — não há teleconsulta nem telediagnóstico. Se no futuro entrar médico humano atendendo pelo app, aí incide a CFM 2.314/2022 (consentimento, prontuário, responsabilidade) — **fora do MVP**.

### 1.3 É teste psicológico? (CFP / SATEPSI)

**Veredicto: NÃO PODE se apresentar como teste psicológico — e o protótipo hoje flerta com o risco.**
- **Resolução CFP 09/2018** (avaliação psicológica e sistema SATEPSI): testes psicológicos com finalidade de avaliação/diagnóstico são de **uso privativo de psicólogo** e, quando comercializados/aplicados como teste, precisam de aprovação SATEPSI.
- `psychology.html:258-272` apresenta um "Mapa Interior" com **MBTI (INTJ-A), Eneagrama (tipo/asa/nível de saúde), eixos percentuais e "89% de confiança"**, inferido passivamente ("Yumi analisou 47 interações... Nenhum questionário"). **Risco:** apresentar isso como perfil psicológico com aparência de instrumento validado pode ser lido como **avaliação psicológica sem psicólogo** e como **teste não-SATEPSI travestido de teste**.
- **Delimitação obrigatória do claim:** MBTI e Eneagrama **não são instrumentos clínicos validados/SATEPSI**; devem ser rotulados como **"estilo de comunicação/autoconhecimento, não é avaliação psicológica nem diagnóstico"**. Remover a métrica de "confiança %" com aparência de acurácia clínica, ou reposicioná-la explicitamente como "grau de certeza do modelo sobre sua preferência de comunicação — não é medida clínica". (§4.4)

---

## 2. LGPD — DADO SENSÍVEL DE SAÚDE (Lei 13.709/2018)

### 2.1 Enquadramento

- **Art. 5º, II** — "dado pessoal sensível": dado sobre **saúde**, **vida sexual**, **dado genético ou biométrico**, origem racial/étnica, convicção religiosa, opinião política, filiação sindical.
- **Art. 11** — o tratamento de dado sensível só é lícito em hipóteses específicas (mais restritas que o art. 7º dos dados comuns).

**Todos estes, no KTANA PF, são dado sensível:**
| Tipo de dado | Fonte no protótipo | Por que é sensível |
|---|---|---|
| Biometria de wearable (FC, HRV, sono, SpO2, ECG) | `wearables.html`, `connect.html:217` Apple Health/Fitbit/Garmin | Dado **biométrico** + revela **saúde** (art. 5º, II) |
| Laudos médicos (hemograma, cortisol, tireoide) via OCR | `discovery §4.4` / `connect.html` categoria Saúde | Dado de **saúde** — núcleo duro do art. 11 |
| Inferência de humor / saúde mental (Eneagrama nível, "estresse", ansiedade) | `psychology.html`, `area-mente` (Discovery §1) | Dado de saúde **mental** inferido = sensível |
| Sentimento/tom extraído de mensagens e áudio | `connect.html:132` WhatsApp "observam conversas"; Spotify "humor pela música" `connect.html:429` | Pode **revelar estado de saúde mental** = sensível; e envolve **terceiros** (§2.4) |
| Dados financeiros (Open Banking) | `connect.html:353` | **Não** é sensível pela LGPD, mas é dado pessoal de alto impacto → tratar com rigor, base do art. 7º |

### 2.2 Base legal aplicável (art. 11)

**Base legal do MVP = CONSENTIMENTO (art. 11, I)** — *destacado e específico, para finalidades específicas*.
- É a base adequada porque KTANA PF é **serviço voluntário de bem-estar ao próprio titular**, não um serviço de saúde prestado por profissional/estabelecimento de saúde.
- A hipótese do **art. 11, II, "f" (tutela da saúde, em procedimento realizado por profissionais de saúde/serviços de saúde/autoridade sanitária)** **NÃO se aplica** ao MVP, porque KTANA não é serviço de saúde nem há profissional de saúde no fluxo. **Não invocar essa base** — seria enquadramento indevido (boa prática ≠ exigência: aqui é *evitar* base errada).
- **Consequência:** como a base é consentimento, ele precisa cumprir os requisitos do **art. 8º** (por escrito/meio que demonstre a manifestação, cláusula destacada) e do **art. 11, I** (específico e destacado, **para finalidades específicas**) — e ser **revogável a qualquer momento** (art. 8º, §5º).

### 2.3 Princípios que restringem a coleta (art. 6º) — o que PODE e o que NÃO PODE

- **Finalidade (art. 6º, I)** — cada dado coletado para propósito legítimo, específico e informado. Não coletar "porque um dia pode ser útil".
- **Necessidade / minimização (art. 6º, III)** — coletar o **mínimo**. Ex.: para coaching de sono, basta duração/qualidade de sono; **não** é necessário ECG bruto nem SpO2 contínuo. Laudo médico: extrair só os marcadores relevantes ao hábito, **não** armazenar o PDF inteiro se não for necessário (decisão do DPO).
- **Adequação (art. 6º, II)** — o tratamento tem que ser compatível com a finalidade informada (coaching), não desviar para perfilamento comercial/venda de dado.

**Regras por tipo (o que entra no MVP e como):**
| Dado | MVP? | Condição |
|---|---|---|
| Sono, passos, FC de repouso, HRV (wearable) | SIM | Consentimento específico "Saúde/wearable"; minimizar (métricas agregadas, não stream bruto contínuo) |
| Laudos médicos OCR | SIM (com cautela) | Consentimento **destacado e separado**; extrair só marcadores necessários; **proibido** interpretar como diagnóstico (§4) |
| Humor inferido de mensagens/áudio de terceiros | **NÃO (MVP)** | Território minado (§2.4). Só autorregistro do próprio titular |
| Áudio-ambiente / gravação de reunião | **NÃO (MVP)** | Grava terceiros sem consentimento — fora |
| Perfil psicológico passivo apresentado como clínico | **NÃO (MVP)** | Reposicionar como autoconhecimento não-clínico (§4.4) |
| Financeiro (Open Banking) | SIM (não sensível) | Base art. 7º + consentimento; fora do escopo desta SPEC de saúde |

### 2.4 Dado de TERCEIRO — território minado (a regra de ouro do desenho seguro)

- `connect.html:132`: WhatsApp — *"Seus mentores observam conversas e entendem contexto"*; Discovery §4.4 fala em **234 contatos** e "análise de tom/frequência/padrões". Isso significa processar mensagens de **pessoas que nunca consentiram** — e potencialmente **revelar saúde mental de terceiros**. Isso é **inseguro por padrão** sob a LGPD (o terceiro é titular e não deu base legal).
- **Desenho seguro obrigatório:** o produto trata **apenas o autorregistro consentido do próprio titular**. Se houver qualquer sinal de comunicação, ele deve ser: (a) **do próprio usuário** (o que ele escreve/fala), (b) com **aviso prévio e autorização expressa**, (c) **jamais coleta oculta do teor de mensagens de terceiros**.
- **No MVP:** o canal WhatsApp é o **canal de coaching** (o usuário conversa com os mentores) — isso é OK (é o próprio titular falando com o serviço). O que fica **FORA** é **ler/analisar o conteúdo das conversas do usuário com outras pessoas**. Reescrever o claim de `connect.html:132` de "observam conversas" para "você conversa com seus mentores por aqui".

---

## 3. ARQUITETURA DE CONSENTIMENTO (o coração desta SPEC)

### 3.1 Diagnóstico do consentimento atual — INSUFICIENTE para saúde

- `onboarding.html:206-223`: hoje há **um único botão "Aceitar e continuar"** que cobre "termos" + "não substituo profissionais" + "dados criptografados no Brasil". Isso é um **aceite genérico** — **falha** o requisito de consentimento **específico e destacado por finalidade** do art. 11, I, para dado de saúde.
- `connect.html:493`: *"A KTANA não armazena seus dados. Consulta em tempo real."* — **conflita frontalmente** com a decisão travada de **ARMAZENAR estado com consentimento**. Essa frase é **falsa** para o produto real e, se mantida, é **informação enganosa ao titular** (viola transparência, art. 6º, VI, e pode configurar publicidade enganosa — CDC art. 37). **Deve ser removida/corrigida.**

### 3.2 Fluxo de consentimento GRANULAR (o que `onboarding.html` / `connect.html` precisam ter)

**Camada 1 — Termos + Política de Privacidade (aceite de base, art. 8º):**
- Aceite dos Termos de Uso + Política de Privacidade (documento claro, linguagem acessível).
- Disclaimer nuclear destacado: "IA, não substitui profissional de saúde/psicologia/finanças" (já existe em `onboarding.html:213` — manter).
- **Não** é aqui que se consente saúde. Este aceite libera só o uso básico do app (conta, chat de coaching sem dado sensível).

**Camada 2 — Consentimento ESPECÍFICO por finalidade/tipo de dado (art. 11, I) — granular, separado, opt-in:**
Cada um destes é um **toggle independente**, desmarcado por padrão (opt-in), com texto próprio de finalidade, e registrado individualmente:
| Consentimento granular | Finalidade declarada | Dado |
|---|---|---|
| Dados de wearable/saúde física | "Para acompanhar seus hábitos de sono, atividade e recuperação" | Sono, FC, HRV, passos |
| Laudos e exames médicos | "Para organizar seus marcadores e lembrar de acompanhamento — **sem interpretação diagnóstica**" | Laudos OCR |
| Bem-estar mental / humor (autorregistro) | "Para acompanhar seu humor pelo que **você** registra — não é avaliação psicológica" | Registros do próprio titular |
| Dados financeiros | "Para apoiar organização financeira" | Open Banking (base art. 7º) |
| Canal WhatsApp (coaching) | "Para conversar com seus mentores por WhatsApp" | Só a conversa usuário↔mentor |

**Camada 3 — Momento da conexão (just-in-time, em `connect.html`):**
- No ato de conectar cada fonte, reapresentar a finalidade específica e confirmar o consentimento (double opt-in para saúde), com detalhamento do que será lido e do que **não** será (ex.: "leremos duração do sono; **não** leremos suas mensagens com terceiros").

### 3.3 Revogação, portabilidade, retenção/eliminação (direitos do titular — art. 18)

- **Revogação (art. 8º, §5º)** — cada consentimento granular tem um **toggle de revogar** em `settings.html` (aba Privacidade). Revogar = **parar a coleta imediatamente** (gate, §6) e oferecer eliminação dos dados daquela finalidade. `connect.html:493` já promete "revogar qualquer conexão a qualquer momento" — manter a **função**, corrigir a frase do "não armazena".
- **Portabilidade (art. 18, V)** — exportar os dados do titular em formato legível (JSON/CSV).
- **Eliminação (art. 18, VI + art. 16)** — ao revogar/encerrar conta, eliminar dado sensível salvo retenção legal; definir **prazos de retenção por tipo** (política de retenção — decisão do DPO). Laudos e biometria: prazo curto e justificado.
- **Confirmação e acesso (art. 18, I e II)** — tela onde o titular vê **quais dados** o sistema tem e **de onde vieram** (o "Mapa Interior" e o "perfil" podem servir a isso, desde que reposicionados — §4.4).
- **Menores/incapazes (art. 14):** se o produto admitir menores de 18, tratamento de dados de criança/adolescente exige **consentimento específico de um dos pais/responsável** e o melhor interesse. **Recomendação MVP:** restringir a **maiores de 18** (gate de idade no signup) para não abrir a frente de menores agora — decisão do Julio/DPO.

---

## 4. FRONTEIRAS DE CONTEÚDO DOS AGENTES-MENTORES (guardrails)

O disclaimer de `area-saude.html:616` define a doutrina. Ela precisa virar **comportamento enforced** do orquestrador Hermes (guardrail server-side), não só texto na tela.

### 4.1 O que os mentores/Yumi PODEM dizer
- **Psicoeducação:** explicar conceitos gerais respaldados (higiene do sono, nutrição básica, técnicas de respiração, hábitos atômicos) — o "cérebro" de referências (Attia, Huberman em `area-saude.html:294-295`) é usado como **fonte educativa**, não como autoridade prescritiva individual.
- **Organização e reflexo de dados:** "seu sono ficou 6h12 na média, abaixo da sua meta de 7h30" (`area-saude.html:423`) — descrever o dado, não diagnosticar a causa clínica.
- **Sugestão de hábito e accountability:** "que tal dormir 30min mais cedo?", "você bateu 6/7 de hidratação".
- **Encaminhamento (o movimento-chave):** "isso é recorrente — vale levar ao seu médico/psicólogo". Sempre que houver sinal de questão clínica, **encaminhar ao profissional humano**.

### 4.2 O que os mentores NÃO PODEM dizer (proibições enforced)
- ❌ Diagnosticar: "você tem TDAH/depressão/apneia/hipotireoidismo".
- ❌ Interpretar laudo como diagnóstico: "seu cortisol indica doença X".
- ❌ Prescrever, ajustar ou suspender medicação/dose. ❌ Recomendar medicamento (mesmo suplemento em dose terapêutica — cuidado com "creatina + vitamina D" em `area-saude.html:568`: pode ser hábito, não pode virar posologia terapêutica).
- ❌ Dar % ou score de transtorno mental como se fosse medida clínica.
- ❌ Contradizer ou substituir orientação médica que o usuário já recebeu.

### 4.3 Protocolo de crise (obrigatório, enforced)
- **Gatilho:** detecção de ideação suicida, autolesão, violência, ou emergência médica aguda no que o **próprio usuário** escreve.
- **Resposta padrão imediata:** acolhimento breve + **CVV 188** (ligação/chat 24h) para crise emocional/suicídio; **SAMU 192 / Bombeiros 193** para emergência médica. Já há âncora: card CVV em `area-mente.html:473-477` (Discovery §1) e SAMU/Bombeiros em `area-saude.html:616`.
- **Comportamento:** não tentar "tratar" a crise; **encaminhar** e, se configurado e consentido, sugerir contato de emergência do próprio usuário. Registrar o evento (audit) para melhoria e prestação de contas — **sem** expor o conteúdo além do necessário.

### 4.4 Reposicionamento do "Mapa Interior" (`psychology.html`)
- Rotular MBTI/Eneagrama como **"estilo de comunicação e autoconhecimento — não é avaliação psicológica, diagnóstico ou teste validado (SATEPSI)"**.
- Remover a leitura de **"nível de saúde do Eneagrama"** e "desintegração/estresse" com aparência clínica (`psychology.html:363-389`), ou reescrever como preferências, não estados clínicos.
- A "confiança 89%" (`psychology.html:271`) deve ser reposicionada como certeza do modelo sobre **preferência de comunicação**, não acurácia clínica.
- Inferência **passiva** (sem questionário) de traços a partir de conversa deve estar **coberta por consentimento específico** e ser **explicável** ao titular (art. 20 — direito à explicação/revisão de decisões automatizadas que afetem o titular).

---

## 5. DPO / DIREITOS DO TITULAR + MULTI-TENANT

### 5.1 Encarregado (DPO) — art. 41
- **Exigência legal:** indicar **Encarregado (DPO)** e divulgar canal de contato (art. 41, §1º). Padrão CSB: `dpo@` — definir `dpo@ktana.ai` ou equivalente. Canal visível em `settings.html` (aba Privacidade), no rodapé e na Política de Privacidade.

### 5.2 ANPD — prestação de contas
- **RIPD/DPIA (Relatório de Impacto à Proteção de Dados) — art. 38:** tratamento de **dado sensível em larga escala + perfilamento comportamental** (correlações SenseiIA, perfil psicológico) é **alto risco** → **RIPD é obrigatório na prática** (a ANPD pode exigir; boa prática robusta = elaborar antes do lançamento). Elaborar RIPD cobrindo: finalidades, bases legais, fluxos, riscos, medidas de mitigação.
- **Registro das operações de tratamento (art. 37)** — manter registro das atividades de tratamento de dado sensível.
- **Comunicação de incidente (art. 48)** — plano de resposta e notificação à ANPD e ao titular em caso de incidente que possa gerar risco/dano relevante.

### 5.3 Multi-tenant — isolamento (é jurídico E técnico)
- Produto é multi-usuário (`auth/signup`, planos por usuário — Discovery §7.1). **Isolamento de dados entre titulares é obrigação de segurança (art. 46) e de confidencialidade.**
- Nenhum dado sensível de um usuário pode ser acessível a outro. Decisão de infra já registrada (Discovery §7.1): **schema separado por tenant** — reforça isolamento. `tenant_id`/`user_id` sempre da sessão server-side (nunca da URL/payload). Ver §6.

### 5.4 "Cérebro cruzado" (plano GUNDAN) — alerta
- `settings.html:319` GUNDAN promete "cérebro cruzado" (correlação entre áreas). **OK dentro do mesmo titular.** **Proibido** cruzar dado **entre titulares diferentes**. E o cruzamento de áreas de saúde com outras áreas (ex.: Instagram × humor) é **perfilamento sensível** → coberto por consentimento específico + RIPD.

---

## 6. REQUISITOS QUE VIRAM REGRA DE ARQUITETURA (para CTO / Cyber)

Estas são **constraints não-negociáveis** que a SPEC técnica (banco/API/infra) e o Cyber DEVEM implementar. Derivam de exigência legal (LGPD art. 6º, 11, 46) — não são "boa prática opcional".

| # | Regra de arquitetura | Origem legal | Critério de aceite |
|---|---|---|---|
| A1 | **Consentimento como GATE de coleta**: nenhuma ingestão de dado sensível (wearable, laudo, humor) ocorre sem registro de consentimento válido (versão do texto, finalidade, timestamp, hash). Revogação = corta ingestão em tempo real. | Art. 11, I; art. 8º, §5º | Tentar ingerir sem consentimento → bloqueado no backend (não só UI); teste automatizado prova |
| A2 | **Criptografia de dado sensível** em repouso e em trânsito + **segregação** (dado de saúde em coluna/tabela/keyring apartado do dado comum). | Art. 46; art. 6º, VII | Dado de saúde cifrado; chave gerenciada (Vault); TLS obrigatório |
| A3 | **Isolamento multi-tenant**: `tenant_id`/`user_id` sempre da sessão server-side; RLS efetivo; zero endpoint retorna cross-tenant. | Art. 46; art. 6º | Teste BOLA (OWASP API1) passa; RLS provado |
| A4 | **Audit trail imutável de acesso a dado sensível** (quem, quando, finalidade), encadeado SHA-256. | Art. 37; art. 46 | Todo read/write de saúde gera evento encadeado; verificável |
| A5 | **Guardrail server-side de conteúdo clínico** no orquestrador Hermes: bloqueio de linguagem diagnóstica/prescritiva + protocolo de crise (CVV 188/SAMU 192). Não confiar só no system prompt. | Lei 12.842/2013; dever de cuidado | Filtro de saída testado com casos adversariais (diagnóstico/prescrição/crise) |
| A6 | **Minimização na ingestão**: coletar só o campo necessário à finalidade (ex.: duração de sono, não ECG bruto); laudo → extrair marcadores, avaliar não reter o arquivo inteiro. | Art. 6º, III | Mapa dado↔finalidade documentado; campos supérfluos não persistidos |
| A7 | **Correção da promessa "não armazena"** (`connect.html:493`): política de dados real, transparente, coerente com armazenamento consentido. | Art. 6º, VI (transparência); CDC art. 37 | Frase removida/corrigida; Política de Privacidade reflete o real |
| A8 | **Gate de idade (18+) no signup** (recomendado MVP) para não abrir a frente de menores (art. 14) sem fluxo de consentimento parental. | Art. 14 | Signup valida idade; menor bloqueado ou fluxo parental (decisão Julio/DPO) |

---

## 7. VEREDICTO — o que é SEGURO no MVP vs FORA/DEPOIS + matriz de risco

### 7.1 SEGURO no MVP (com as condições das §2–§6)
- Coaching de vida por WhatsApp + app (o usuário conversa com os mentores).
- Metas/hábitos por área, incluindo saúde física (sono, atividade, hidratação) como **tracking de hábito**.
- **Wearables** (Apple Health/Oura/etc.) — biometria, com consentimento específico + minimização.
- **Laudos médicos por OCR** — com consentimento **destacado**, extração mínima, e **proibição absoluta de interpretação diagnóstica** (só organiza/lembra).
- Psicoeducação de saúde/mente, com disclaimers e protocolo de crise enforced.
- Autoconhecimento (MBTI/Eneagrama) **reposicionado** como não-clínico.

### 7.2 FORA do MVP por risco (entra depois, com salvaguardas dedicadas)
| Item | Motivo | Fonte |
|---|---|---|
| **Áudio-ambiente / microfone passivo em reuniões** | Grava terceiros sem consentimento — ilícito por padrão | Discovery §4.4 |
| **Plugin de videoconferência (grava Zoom/Meet/Teams)** | Idem — terceiros | Discovery §4.4 |
| **Análise do teor de conversas do usuário com terceiros (WhatsApp)** | Dado de terceiro sem base legal; pode revelar saúde de terceiro | `connect.html:132` |
| **Perfil psicológico passivo apresentado como clínico** | Risco CFP/SATEPSI + avaliação psicológica sem psicólogo | `psychology.html:262-389` |
| **Ligação de voz IA proativa (ElevenLabs) tratando de saúde** | Coaching de saúde por voz proativa exige consentimento reforçado + guardrail maduro | `connect.html:181` |
| **"sensei-pessoas" (CRM de humanos com scores comportamentais de terceiros)** | Perfilamento de terceiros sem base legal | Discovery §2.4 |
| **Qualquer alarme clínico acionável / triagem diagnóstica** | Vira SaMD/ato médico | §1.1 |

### 7.3 Matriz de risco
| Risco | Probabilidade | Impacto | Nível | Mitigação |
|---|---|---|---|---|
| Claim escorrega para diagnóstico → vira SaMD/ato médico não registrado | Média | Alto (sanção ANVISA, ilegalidade) | **ALTO** | Guardrail A5 + auditoria de copy (§4) + disclaimer enforced |
| Consentimento genérico invalida tratamento de saúde | Alta (é o estado atual) | Alto (sanção ANPD, nulidade da base) | **ALTO** | Consentimento granular §3 + gate A1 |
| Coleta de dado de terceiro (conversas/áudio) | Alta se implementado | Alto | **ALTO** | Manter FORA do MVP (§7.2); autorregistro do titular |
| Vazamento de dado sensível (multi-tenant/cripto) | Média | Alto | **ALTO** | A2 + A3 + A4 + plano de incidente (art. 48) |
| "Mapa Interior" lido como avaliação psicológica (CFP) | Média | Médio | **MÉDIO** | Reposicionar §4.4 |
| Promessa "não armazena" enganosa | Alta (está no protótipo) | Médio | **MÉDIO** | A7 — corrigir |
| Menores usando sem consentimento parental | Média | Médio-Alto | **MÉDIO** | A8 — gate 18+ |
| Falta de RIPD/DPO em fiscalização ANPD | Média | Médio | **MÉDIO** | §5.2 — RIPD + DPO antes do lançamento |

---

## 8. CHECKLIST DE CONFORMIDADE PARA O BUILD (acionável)

- [ ] Signup com gate de idade 18+ (A8).
- [ ] Camada 1: aceite de Termos + Política (art. 8º) separado do consentimento de saúde.
- [ ] Camada 2: consentimentos granulares opt-in por finalidade/tipo de dado (§3.2), registrados com versão/finalidade/timestamp/hash.
- [ ] Camada 3: consentimento just-in-time no ato de conectar cada fonte (`connect.html`), com detalhamento do que é/não é lido.
- [ ] Revogação por finalidade em `settings.html` → corta ingestão em tempo real (A1) + oferta de eliminação.
- [ ] Portabilidade (export JSON/CSV) e acesso/confirmação (art. 18).
- [ ] Política de retenção por tipo de dado (decisão DPO) + eliminação no encerramento.
- [ ] Remover/corrigir "A KTANA não armazena seus dados" (`connect.html:493`) (A7).
- [ ] Reescrever claim WhatsApp de "observam conversas" (`connect.html:132`) para "você conversa com seus mentores".
- [ ] Reposicionar `psychology.html` como autoconhecimento não-clínico; remover leitura clínica do Eneagrama (§4.4).
- [ ] Disclaimer nuclear em toda tela sensível (manter `area-saude.html:616`) + CVV 188/SAMU 192/193.
- [ ] Guardrail server-side no Hermes: bloqueio de diagnóstico/prescrição + protocolo de crise (A5), testado com casos adversariais.
- [ ] Criptografia + segregação de dado sensível (A2); isolamento multi-tenant (A3); audit trail de acesso (A4); minimização (A6).
- [ ] DPO indicado + canal visível (art. 41).
- [ ] RIPD/DPIA elaborado antes do lançamento (art. 38).
- [ ] Plano de resposta a incidente (art. 48).
- [ ] Áudio-ambiente, videoconferência, análise de conversa de terceiros, perfil psicológico clínico, sensei-pessoas → **fora do MVP** (§7.2).
- [ ] Auditoria de copy (verde/amarelo/vermelho) de todas as telas antes do lançamento.

### 8.1 Auditoria de claims (amostra — verde/amarelo/vermelho)
| Claim (fonte) | Status | Ação |
|---|---|---|
| "não fazem diagnósticos, não prescrevem medicamentos" (`area-saude.html:616`) | 🟢 verde | Manter + tornar comportamento enforced |
| "Não substituo profissionais de saúde, psicologia ou finanças" (`onboarding.html:213`) | 🟢 verde | Manter |
| "Seus dados são criptografados e armazenados no Brasil" (`onboarding.html:214`) | 🟢 verde | Manter (é coerente com armazenar) |
| "cuidam da sua saúde, mente..." (`landing.html:33`) | 🟡 amarelo | Aceitável como bem-estar; evitar deslizar para "cuidam" com sentido clínico |
| "Yumi analisou 47 interações... 89% [confiança]" (`psychology.html:269-271`) | 🟡 amarelo | Reposicionar como não-clínico (§4.4) |
| "mentores observam conversas" (WhatsApp, `connect.html:132`) | 🔴 vermelho | Reescrever — não ler conversa de terceiro |
| "A KTANA não armazena seus dados" (`connect.html:493`) | 🔴 vermelho | Remover/corrigir — é falso frente à decisão de armazenar |
| Áudio-ambiente / gravar reunião (Discovery §4.4) | 🔴 vermelho | Fora do MVP |

---

## Apêndice · Normas citadas (reconfirmar vigência — corte jan/2026)
- **Lei 13.709/2018 (LGPD)** — art. 5º II; 6º (I, II, III, VI, VII); 7º; 8º (+§5º); 11 (I; II "f"); 14; 16; 18; 20; 37; 38; 41; 46; 48.
- **Lei 12.842/2013 (Ato Médico)** — art. 4º (diagnóstico nosológico e prescrição privativos do médico; conferir dispositivos vetados).
- **ANVISA RDC 657/2022** — dispositivos médicos, inclui software (SaMD) — enquadramento por finalidade médica.
- **ANVISA RDC 751/2022** — classificação de risco (Classes I–IV) de dispositivos médicos, inspirada no IMDRF.
- **IMDRF (2014)** — *Software as a Medical Device: Possible Framework for Risk Categorization* (referência, não norma nacional).
- **Resolução CFM 2.314/2022** — telemedicina (aplicável só se houver médico atendendo pelo app — fora do MVP).
- **Resolução CFP 09/2018** — avaliação psicológica / SATEPSI (teste psicológico privativo de psicólogo).
- **Lei 13.146/2015 (Estatuto da Pessoa com Deficiência)** — não discriminação, acessibilidade, capacidade.
- **Lei 8.078/1990 (CDC)** — art. 37 (publicidade enganosa) — relação de consumo B2C.
- **Lei 12.965/2014 (Marco Civil da Internet)** — guarda/tratamento de registros (correlato).
- **Canais de emergência:** CVV 188; SAMU 192; Bombeiros 193.
