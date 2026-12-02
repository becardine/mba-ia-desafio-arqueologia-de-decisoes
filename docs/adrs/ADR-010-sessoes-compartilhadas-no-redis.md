---
status: Accepted
date: 2021-08-10
---

# ADR-010 — Sessões compartilhadas no Redis

## Contexto

A ativação da segunda instância provocou logout intermitente porque sessões estavam em arquivos locais. O mesmo incidente motivou a mudança de anexos, registrada separadamente na ADR-009.

## Opções consideradas

- Sessões em arquivo eram o estado anterior, incompatível com alternância de instância observada.
- Sessões no Redis já disponível no ElastiCache, escolhidas.
- Needs Input: não há avaliação de sticky sessions ou de outros stores no rastro.

## Decisão

Usar SESSION_DRIVER=redis e a conexão existente para compartilhar sessões entre instâncias. A decisão está no Slack de 10/08 e sua implementação no commit de 17/08.

## Consequências

### Positivas

- Elimina a dependência da sessão de uma única máquina; em 18/08 as duas instâncias voltaram ao balanceador com sessões no Redis (Slack).
- Reaproveita Redis já existente (Slack).

### Negativas e limitações

- Sessões passam a depender do Redis, dependência explícita no código e no rastro. Needs Input: não há descrição de failover, persistência ou consequências medidas de indisponibilidade do store.

## Evidências e data

- Commit [`4e96d46f731cf5273a2774d0e6f9f52b987d6af6`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/4e96d46f731cf5273a2774d0e6f9f52b987d6af6): altera sessões para Redis.
- Arquivo no HEAD: [config/session.php](../../config/session.php).
- Arquivo no HEAD: [.env.example](../../.env.example).
- Arquivo no HEAD: [docker-compose.yml](../../docker-compose.yml).
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2021-08-10 e 2021-08-18; decisão e retomada de duas instâncias.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
