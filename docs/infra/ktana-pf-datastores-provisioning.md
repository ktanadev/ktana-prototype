# KTANA PF · Datastores Provisioning — Postgres 16 + Redis 7 (BullMQ)

- **Data:** 2026-07-05
- **Tarefas:** E1.T4 (Postgres 16) · E1.T7 (Redis 7 + BullMQ)
- **Sprint:** 1 · Fundação
- **Fonte:** `docs/scope/specs/SPEC-infra-devops-v1.md` §1.2, §5 · `docs/scope/feature-specs/FS-SECURITY-v1.md` (SEC-P0-2, SEC-P0-10)
- **Host:** VPS `217.196.63.151` (compartilhada com Hermes/Letta/Evolution/brain — serviços existentes NÃO tocados)
- **Isolamento:** containers Docker NOVOS, rede própria `ktanapf_net`, portas próprias, **bind loopback `127.0.0.1`** (nunca `0.0.0.0`).

> ⚠️ **Segredos NÃO ficam neste doc.** `DATABASE_URL`/`REDIS_URL` completos com senha vivem só no **cérebro** (`memory.ktana.ai`, facts domain `infra`) e serão injetados como env server-side (VPS/Vault) no deploy do backend. `.gitignore` cobre `.env*`.

## Postgres 16 (E1.T4)

| Campo | Valor |
|---|---|
| Container | `ktanapf-postgres` |
| Imagem | `postgres:16-alpine` (16.13) |
| Rede Docker | `ktanapf_net` |
| Volume | `ktanapf_pgdata` |
| Bind host | `127.0.0.1:5434` → `5432` (container) |
| Database | `ktana_pf` |
| Role | `ktanapf` |
| Senha | **cérebro** (fact `ktana-pf Postgres 16 (E1.T4)`) — nunca aqui |
| Restart policy | `unless-stopped` |

`DATABASE_URL` (formato, sem senha): `postgresql://ktanapf:<SENHA_NO_CEREBRO>@127.0.0.1:5434/ktana_pf`

## Redis 7 + BullMQ (E1.T7)

| Campo | Valor |
|---|---|
| Container | `ktanapf-redis` |
| Imagem | `redis:7-alpine` |
| Rede Docker | `ktanapf_net` |
| Volume | `ktanapf_redisdata` |
| Bind host | `127.0.0.1:6380` → `6379` (container) |
| Auth | `requirepass` (senha no cérebro) |
| Persistência | AOF (`appendonly yes`) |
| Uso | filas BullMQ (scheduler proativo, ingestão) + cache + rate-limit |
| Restart policy | `unless-stopped` |

`REDIS_URL` (formato, sem senha): `redis://:<SENHA_NO_CEREBRO>@127.0.0.1:6380`

## Segurança verificada (AC)

- **Não exposto externamente:** `nc` do Mac para `217.196.63.151:5434` e `:6380` → **timeout/filtrado** (bind loopback + ufw default-deny inbound; portas 5434/6380 NÃO na allowlist ufw). Controle: SSH `:22` conecta OK.
- **Postgres interno OK:** `pg_isready -U ktanapf -d ktana_pf` → accepting connections; DB `ktana_pf` existe.
- **Redis interno OK:** `redis-cli -a <senha> PING` → `PONG`; sem senha → `NOAUTH Authentication required` (requirepass ativo).
- **fail2ban** ativo; **ufw** ativo (default deny incoming).
- **Zero impacto nos serviços existentes:** container count 16→18 (só os 2 novos); Hermes/Letta/Evolution/brain/traefik/ktana-assistant intactos.

## Portas na VPS 217 (contexto — por que 5434/6380)

- `5432` (loopback) = `ktana-assistant-postgres`
- `5433` (loopback) = processo Postgres nativo pré-existente
- `6379` (loopback) = `ktana-assistant-redis`
- **`5434`/`6380` (loopback)** = **ktana-pf** (livres, escolhidos para não conflitar)

## Runbook mínimo

```bash
# status
docker ps --filter name=ktanapf
# logs
docker logs ktanapf-postgres --tail 50
docker logs ktanapf-redis --tail 50
# health interno
docker exec ktanapf-postgres pg_isready -U ktanapf -d ktana_pf
docker exec ktanapf-redis redis-cli -a "<senha_cerebro>" PING
```
