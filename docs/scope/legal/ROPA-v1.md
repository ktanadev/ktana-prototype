# ROPA · Registro das Operações de Tratamento de Dados Pessoais · KTANA PF "Seu time de vida" · v1

- **Base normativa:** LGPD (Lei 13.709/2018) **art. 37** (o controlador e o operador devem manter registro das operações de tratamento, especialmente quando baseado no legítimo interesse). A ANPD tem orientado como boa prática/exigência que agentes de tratamento de dados sensíveis mantenham o registro (Registro das Atividades de Tratamento — RAT/ROPA).
- **Controlador:** KTANA (produto PF). Razão social/CNPJ a preencher pelo DPO.
- **Encarregado (DPO):** `dpo@ktana.ai` (art. 41).
- **Data:** 2026-07-05 · **Fase:** documento regulatório (não código).
- **Fontes canônicas:** `SPEC-regulatorio-saude-v1.md` (§2, §5.2), `REGRAS-DE-NEGOCIO-v1.md` (RN-048→RN-071), `FS-SECURITY-v1.md` (SEC-P0-3/5), `RIPD-DPIA-v1.md`.

> **⚠️ Ressalva de vigência (corte jan/2026):** reconfirmar redação vigente do art. 37 e de eventual regulamento ANPD sobre ROPA/RAT para pequenos/médios agentes antes de publicar.

---

## Como ler: cada linha é uma **operação de tratamento** com finalidade, base legal, dados, titulares, compartilhamento e retenção.

| # | Operação | Finalidade (art. 6º I) | Categoria de dados | Sensível? | Titulares | Base legal | Compartilhamento (operadores) | Retenção | Segurança |
|---|---|---|---|---|---|---|---|---|---|
| **T1** | **Cadastro/conta** | Criar e manter conta; autenticar | Nome, e-mail, telefone E.164, idade (18+) | Não | Usuário | Execução de contrato (art. 7º, V) | Provedor de infra (VPS/DB) | Enquanto durar a conta + obrigações legais | Hash de senha; cookie `__Host-` HttpOnly; RLS; gate 18+ (RN-094) |
| **T2** | **Coaching por chat/WhatsApp** | Conversa titular↔mentores; sugestões de hábito | Mensagens do titular, estado estruturado | Pode revelar saúde → sensível | Usuário | Consentimento (art. 11, I) + execução de contrato | Evolution/WhatsApp (canal); Anthropic (LLM) | Conversa bruta **não persistida** (RN-083); estado enquanto durar a conta | HMAC webhook (RN-078); bloco delimitado anti-injection (RN-082); guardrail clínico (RN-061) |
| **T3** | **Biometria de wearable (Oura)** | Acompanhar sono/atividade/recuperação (hábitos) | Sono (duração/qualidade), FC repouso, HRV, atividade | **SIM** (biométrico + saúde) | Usuário | **Consentimento específico (art. 11, I)** | Oura (fonte); infra (armazenamento) | Bruto ≤ 12 meses (a confirmar DPO); agregado enquanto durar a conta | AES-256-GCM + segregação `health_*` + TLS 1.3 (RN-067); consent-gate (RN-050); minimização (RN-066) |
| **T4** | **Agenda (Google Calendar)** | Entender rotina; sugerir horários | Eventos, títulos, horários | Não (pode revelar rotina) | Usuário | Consentimento (art. 7º I) + execução | Google (fonte) | Enquanto conectado; expurgo ao revogar | OAuth escopo mínimo; token cifrado server-side (RN-069) |
| **T5** | **Bem-estar mental (autorregistro)** | Acompanhar humor pelo que o titular registra | Registros de humor/estado do próprio titular | **SIM** (saúde mental) | Usuário | Consentimento específico (art. 11, I) | Anthropic (LLM, minimizado) | Enquanto durar a conta | Cifra; minimização; **não é avaliação psicológica** (`SPEC §4.4`) |
| **T6** | **Metas, hábitos, check-ins** | Co-criar e acompanhar metas/hábitos | Metas, hábitos, streak, check-ins | Não (salvo se saúde) | Usuário | Execução de contrato (art. 7º V) | Infra | Enquanto durar a conta | RLS; audit de mutação |
| **T7** | **Perfil de autoconhecimento** | Adaptar estilo de comunicação do mentor | Preferências de comunicação (MBTI/Eneagrama **não-clínico**) | Cautela (não sensível se não-clínico) | Usuário | Consentimento (art. 7º I / art. 11 I se inferir saúde) | Anthropic (LLM) | Enquanto durar a conta | Explicabilidade (art. 20); reposicionado não-clínico |
| **T8** | **Cadência proativa (briefings/check-ins)** | Enviar mensagens de coaching nos horários | Telefone, agenda de cadência | Não | Usuário | Consentimento + execução | Evolution/WhatsApp | Enquanto durar a conta | "Não perturbe" 22h-07h (RN-041); audit de envio (RN-079) |
| **T9** | **Consentimento (registro)** | Provar base legal (accountability) | Scope, base legal, versão, timestamp, hash, revokedAt | Metadado de dado sensível | Usuário | Cumprimento de obrigação legal (art. 7º II; art. 37) | Infra | Relação + prazo prescricional | Append-only; hash (RN-049) |
| **T10** | **Audit trail** | Prestação de contas; segurança | quem/quando/finalidade (só referências, sem conteúdo) | Metadado | Usuário | Obrigação legal / legítimo interesse (segurança) | Infra (WORM) | Relação + prazo legal | SHA-256 chain append-only (RN-079); zero PII (RN-083) |
| **T11** | **Segurança/antifraude/rate-limit** | Prevenir abuso e ataques | IP mascarado, UA em hash, tentativas | Não | Usuário | Legítimo interesse (art. 7º IX; art. 10) | Infra | Curto (logs de segurança) | Mascaramento (RN-083); rate-limit (RN-085) |
| **T12** | **Atendimento a direitos do titular** | Export, eliminação, revogação, acesso | Todos os dados do titular sob demanda | Conforme o dado | Usuário | Obrigação legal (art. 18) | — | Registro da requisição | Autenticação forte; audit da operação |

---

## Compartilhamentos / operadores e subprocessadores (art. 39 · consolidado)

| Operador | Papel | Dado | Transferência internacional? (art. 33) | Salvaguarda exigida |
|---|---|---|---|---|
| **Anthropic (Claude)** | Operador — inferência LLM | Trecho minimizado (T2, T5, T7) | **Provável (fora do BR)** → base art. 33 | DPA + cláusulas-padrão; minimização; bloco delimitado |
| **Google (Calendar)** | Fonte/operador | Eventos de agenda (T4) | Possível | DPA; escopo OAuth mínimo |
| **Oura** | Fonte | Biometria (T3) | Possível | OAuth; token cifrado server-side |
| **Evolution / WhatsApp (Meta)** | Canal de mensagens (T2, T8) | Mensagens titular↔mentor | Possível | HMAC; sigilo; DPA |
| **Provedor de infra (VPS/DB)** | Operador — hospedagem | Todos (cifrados) | Preferência: BR | Contrato de operador; cifra; segregação |

**Ação DPO antes do M6:** firmar **contrato de tratamento (art. 39)** com cada operador e estabelecer **base de transferência internacional (art. 33)** para os que processam fora do Brasil (ver `RIPD-DPIA-v1.md §7`).

---

## Identificação dos agentes de tratamento (art. 41)
- **Controlador:** KTANA (decide finalidades e meios).
- **Operadores:** os listados acima (tratam em nome do controlador).
- **Encarregado (DPO):** `dpo@ktana.ai` — canal público (rodapé, Configurações › Privacidade, Política).

---
**Fim · ROPA-v1 · KTANA PF** — registro vivo: atualizar a cada nova operação/fonte/operador. Reconfirmar vigência do art. 37 antes de publicar.
