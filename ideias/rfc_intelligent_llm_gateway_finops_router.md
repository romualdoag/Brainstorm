# RFC: Intelligent LLM Gateway & FinOps Router

## Metadados da Proposta
* **Status:** Rascunho para Revisão (MVP → Produção)
* **Data:** 24 de dezembro de 2026
* **Provedores Iniciais:** AWS Bedrock e OpenCode (Claude, GPT, GLM e equivalentes)
* **Princípio Central:** O cliente não escolhe o modelo; o Gateway decide com base em complexidade, domínio, estado da sessão, orçamento disponível e permissões vindas do SSO.

---

## 1. Contexto e Objetivos

Atualmente, expor múltiplos modelos e provedores diretamente aos clientes gera três problemas:
1. **Complexidade para o usuário:** Desenvolvedores e áreas de negócio não precisam (nem devem) saber qual modelo é mais adequado para cada tarefa.
2. **Descontrole de custo e cotas:** Falta de balanceamento entre os pools de orçamento disponíveis em cada ferramenta (AWS Bedrock vs. OpenCode) e ausência de teto individual.
3. **Governança e segurança:** Gerenciamento manual de `API_KEY`s dificulta auditoria, revogação e atribuição real de custos.

**Objetivos desta arquitetura:**
* Desacoplar clientes de provedores/modelos via interface única compatível com o padrão *Chat Completions*.
* Eliminar emissão manual de `API_KEY` utilizando autenticação **SSO (OIDC/OAuth 2.0)**.
* Garantir roteamento inteligente, explicável e previsível via regras declarativas (sem "fórmulas mágicas" opacas no MVP).
* Oferecer **load balancing baseado em orçamento (budget-aware)** e **auditoria individual** para cada usuário.

---

## 2. Visão Geral da Arquitetura

O Gateway é organizado em um pipeline de camadas desacopladas:

```text
[Qualquer Cliente: Web / IDE / CLI]
           │
           ▼  (1. Login via SSO - OIDC / Device Flow)
  [Identity Provider (Okta / Entra ID / Google)]
           │
           ▼  (2. JWT ou Virtual Key efêmera)
[API Gateway & Token Validator]
           │
           ▼
[Identity-to-Entitlement Mapper] ◄── [Entitlement Overrides (DB/Redis)]
           │  (Tier máx, Budget individual, Allowed Pools, Escape Hatch)
           ▼
[DLP / Guardrails & Rate Limit (Token Bucket)]
           │
     ┌─────┴──────────────────────────┐
     ▼                                ▼
[Classificador em Cascata]      [Session Store (Redis)]
(Domínio + Complexidade 1-10)   (Provider travado + Tier atual)
     └─────┬──────────────────────────┘
           ▼
[Rule-Based Policy Engine] ◄──── [Model Registry (YAML/GitOps)]
           ▲
           │
[Budget & Quota Ledger (Redis)]  (Saldo individual + Saldo % global)
           │
           ▼
[Adapters: AWS Bedrock / OpenCode] ◄── [Secret Vault (IAM / API Keys)]
           │
           │ (Evento assíncrono pós-stream SSE)
           ▼
[Audit Log Store (DB Analítico)] ──► [Página de Auditoria do Usuário]
```

---

## 3. Autenticação Zero-Touch (SSO + Token Broker)

Nenhum usuário recebe chaves estáticas dos provedores. O Gateway atua como um **Resource Server OAuth 2.0 / OIDC**:

* **Clientes Web / Desktop:** Fluxo *Authorization Code + PKCE*.
* **Clientes CLI / Terminal / Plugins de IDE:** Fluxo *OAuth 2.0 Device Authorization Grant* (`RFC 8628`).
* **Virtual Keys Efêmeras:** Para ferramentas que exigem um header `Authorization: Bearer sk-...`, o **Token Broker** emite chaves virtuais efêmeras vinculadas ao `user_id` e ao `role` do SSO (expiram e são revogadas automaticamente quando o acesso no IdP é removido).
* **Secret Vault:** Credenciais reais (**IAM Role / SigV4** para AWS Bedrock e **API Key mestre** para OpenCode) ficam isoladas em cofre de segredos e são injetadas apenas pelos Adapters no momento do envio.

---

## 4. Identity-to-Entitlement Mapper (RBAC via SSO)

As *claims* do token SSO (`groups`, `department`, `cost_center`) definem automaticamente o teto de acesso e o orçamento do usuário em um arquivo declarativo (em caso de múltiplos grupos, prevalece o maior privilégio):

```yaml
sso_entitlements:
  - match_group: "engenharia-senior"
    tier_max: 4                # Até Claude Opus / GPT Reasoning
    monthly_budget_usd: 150.00
    allowed_pools: ["aws_bedrock", "opencode"]
    escape_hatch:
      enabled: true
      max_tier_bump: 1
      daily_quota: 5

  - match_group: "engenharia"
    tier_max: 3                # Até Claude Sonnet / GPT Coding
    monthly_budget_usd: 80.00
    allowed_pools: ["aws_bedrock", "opencode"]
    escape_hatch:
      enabled: true
      max_tier_bump: 1
      daily_quota: 2

  - match_group: "produto-e-negocios"
    tier_max: 2                # Modelos rápidos/econômicos (GLM, Haiku)
    monthly_budget_usd: 25.00
    allowed_pools: ["opencode", "aws_bedrock"]
    escape_hatch:
      enabled: false

  - match_default: true
    tier_max: 1
    monthly_budget_usd: 10.00
    allowed_pools: ["opencode"]
    escape_hatch:
      enabled: false
```

### 4.1 Camada de Exceções (Entitlement Overrides)
Usuários podem solicitar aumento temporário de `tier_max` ou bônus de orçamento diretamente pela Página de Auditoria, sobrescrevendo o SSO sem alterar o IdP:

$$\text{Entitlement Efetivo} = \text{Default} \longrightarrow \text{SSO Claims} \longrightarrow \text{Active Override}$$

* Todo override exige **justificativa**, **aprovador** (ou política *break-glass* opcional de curta duração) e **TTL obrigatório (`expires_at`)**.
* Ao expirar, o usuário retorna automaticamente ao perfil base do SSO.
* O override nunca ultrapassa o limite do **Pool Global** do provedor.

```json
{
  "override_id": "ovr_8821",
  "user_id": "usr_exemplo",
  "base_sso_group": "engenharia",
  "base_tier_max": 3,
  "override_tier_max": 4,
  "override_budget_bonus_usd": 50.00,
  "reason": "Debugging crítico de arquitetura",
  "approved_by": "mgr_aprovador",
  "status": "active",
  "starts_at": "2026-12-24T13:00:00Z",
  "expires_at": "2026-12-31T23:59:59Z"
}
```

### 4.2 Escape Hatch de Emergência (Restrito por SSO)
Para casos em que o classificador subestima um prompt complexo, clientes autorizados podem enviar o header `X-Gateway-Escalate: true` (botão *"Tentar com modelo mais forte"*):
* Disponível apenas para grupos com `escape_hatch.enabled: true`.
* Sobe no máximo `max_tier_bump` (+1 Tier), respeitando o `tier_max` efetivo e a `daily_quota`.
* Usuários sem permissão têm o header ignorado (ou recebem `403 Forbidden`) e a tentativa é logada.
* Cada acionamento legítimo é registrado como sinal de alta prioridade para calibrar o classificador.

---

## 5. Classificação em Cascata

Orçamento total de latência de roteamento: **< 50–100ms**.

1. **Hard Constraints (Determinístico):** Elimina modelos incompatíveis com anexos (visão/áudio), janela de contexto necessária ou exigência de privacidade/residência de dados.
2. **Nível 1 — Heurística e Cache Semântico (< 5ms):** Respostas idênticas ou muito próximas em Vector DB; saudações e extrações simples vão direto para Tier 1.
3. **Nível 2 — Classificador Leve / Embeddings (10–30ms):** Classifica `{ domínio, complexidade (1–10) }` (ex: `coding`, `reasoning`, `creative`, `summary`).
4. **Nível 3 — LLM-as-a-Judge Leve (Opcional):** Acionado apenas se a confiança do Nível 2 for baixa, retornando JSON estruturado.

---

## 6. Policy Engine Determinístico & Model Registry

No MVP, evita-se fórmulas matemáticas opacas de pontuação em favor de **regras declarativas (YAML)** versionadas via **GitOps**, garantindo auditabilidade e depuração direta.

### 6.1 Exemplo de Regras de Roteamento
```yaml
routes:
  - name: "Triagem e Tarefas Simples"
    match:
      complexity: [1, 2, 3]
    eligible_targets:
      - { provider: "opencode", model: "glm-fast" }
      - { provider: "aws_bedrock", model: "claude-haiku" }

  - name: "Código e Debugging"
    match:
      domain: ["coding"]
      complexity: [4, 5, 6, 7]
    eligible_targets:
      - { provider: "aws_bedrock", model: "claude-sonnet" }
      - { provider: "opencode", model: "gpt-coding" }

  - name: "Arquitetura e Raciocínio Pesado"
    match:
      complexity: [8, 9, 10]
    eligible_targets:
      - { provider: "aws_bedrock", model: "claude-opus" }
      - { provider: "opencode", model: "gpt-reasoning" }
```

### 6.2 Multi-Turn e Provider Pinning (Decisão de MVP)
* **Travamento de Provider na Sessão:** Uma conversa multi-turn escolhe o provider (`aws_bedrock` ou `opencode`) no Turno 1 e **não troca de provider** durante a sessão. Isso elimina bugs de sanitização de histórico (`thinking` blocks, schemas de *tool calling*) e maximiza o aproveitamento de **Prompt Caching**.
* **Regra da Catraca Assimétrica:**
  * Se `nova_complexidade > current_tier` → **Upgrade imediato dentro do mesmo provider**.
  * Se `nova_complexidade <= current_tier` → **Mantém o modelo travado** (consistência de raciocínio e cache quente).
* **Exceção:** Apenas indisponibilidade grave (*Circuit Breaker* aberto) permite fallback entre providers.

---

## 7. Budget & Quota Ledger (FinOps & Load Balancing)

O Ledger mantém o controle de consumo em tempo real (Redis com `INCRBYFLOAT` por mês/usuário/provider) e concilia periodicamente com o faturamento real da AWS e do OpenCode.

### 7.1 Dupla Checagem
1. **Orçamento Individual (Usuário):**
   * `80%`: Alerta na Página de Auditoria (e *soft-cap* opcional de `-1` no `tier_max`).
   * `100%`: Bloqueia Tiers pesados ou restringe exclusivamente a Tier 1 até a virada do mês.
2. **Orçamento Global (Pools AWS Bedrock vs. OpenCode):**
   * No Turno 1 de cada nova sessão, entre os `eligible_targets` permitidos pelo SSO, o roteador aplica **Weighted Budget Routing** proporcional ao saldo percentual restante (`remaining_pct`) de cada pool.

### 7.2 Faixas de Pressão Orçamentária (Thresholds)
* **Normal (`> 30%` restante):** Roteamento padrão.
* **Economia / Throttle (`10% a 30%`):** Redireciona novos fluxos de Tier médio para o pool com mais folga ou modelos menores.
* **Proteção (`< 10%`):** Aceita apenas sessões já travadas ou requisições críticas (Tier 4).
* **Esgotado (`0%`):** *Circuit Breaker* financeiro — bloqueia novas sessões no provider até o próximo ciclo.

---

## 8. Segurança, Confiabilidade e Operação

* **DLP / Redação de Segredos e PII:** Filtro leve (< 5ms) antes do envio externo para mascarar chaves (`sk-...`, `AKIA...`), tokens JWT, senhas e CPFs.
* **Rate Limit & Runaway Guard:** *Token Bucket* no Redis para `RPM`/`TPM` por usuário, além de trava automática caso uma única sessão consuma valor anômalo em curto intervalo (ex: > $5 em 10 min).
* **Contabilização em Streaming (SSE):** Tokens e custos são consolidados de forma assíncrona usando o evento final de `usage` do provedor (com estimativa de fechamento se o usuário cancelar o stream).
* **Shadow Mode (Dry-Run):** Fase inicial de implantação onde o Gateway executa o classificador e o Policy Engine em paralelo, logando o que *teria* sido decidido sem alterar a rota real.

---

## 9. Observabilidade e Página de Auditoria do Usuário

Cada requisição emite um evento assíncrono para o banco analítico (ex: Postgres/TimescaleDB ou ClickHouse):

```json
{
  "request_id": "req_981273",
  "session_id": "sess_4412",
  "user_id": "usr_exemplo",
  "timestamp": "2026-12-24T13:04:00Z",
  "routing_decision": {
    "domain": "coding",
    "complexity": 6,
    "rule_matched": "coding_tier_2_3",
    "selected_provider": "opencode",
    "selected_model": "gpt-coding",
    "escalated_by_user": false,
    "override_id": null,
    "reason": "Provider pinned na sessão (Pool OpenCode: 62% restante vs Bedrock: 28% restante)"
  },
  "usage_and_cost": {
    "input_tokens": 1240,
    "cached_tokens": 800,
    "output_tokens": 410,
    "estimated_cost_usd": 0.0084
  },
  "latency_ms": 1420,
  "status": "success"
}
```

**O que a Página de Auditoria exibe para cada usuário:**
* **Perfil e Cota:** Grupo ativo (via SSO), `tier_max` base + eventual Override com data de expiração, e barra de consumo pessoal do mês.
* **KPIs de Eficiência:** Gasto total, divisão Bedrock vs. OpenCode e tokens economizados com Prompt Caching.
* **Extrato com Explicabilidade:** Histórico filtrável com o motivo (`reason`) exato da escolha de cada modelo/provider.
* **Self-Service:** Botão para solicitar aumento temporário de Tier ou Budget.

---

## 10. Fases de Rollout Sugeridas

1. **Fase 1 — Fundação & Shadow Mode:** API única + SSO/OIDC + Token Broker + Secret Vault + Logs de Auditoria rodando em *Shadow Mode* para calibrar o classificador.
2. **Fase 2 — MVP Ativo:** Rule Engine em YAML (GitOps), Classificador em cascata, Provider Pinning multi-turn e Página de Auditoria v1.
3. **Fase 3 — FinOps & Governança Completa:** Budget & Quota Ledger com *Weighted Budget Routing*, Entitlement Overrides com TTL, Escape Hatch por grupo SSO e DLP/Runaway Guard.