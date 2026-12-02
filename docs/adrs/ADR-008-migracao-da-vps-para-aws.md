---
status: Accepted
date: 2021-05-11
---

# ADR-008 — Migração da VPS para infraestrutura AWS

## Contexto

A arquitetura de 2019 descreve uma única VPS. Em 07/06/2021 Rafael informa migração concluída para AWS, com RDS, ElastiCache, aplicação e worker. O commit de 11/05 já prepara a aplicação para balanceador.

## Opções consideradas

- VPS única era o estado anterior.
- AWS com banco e Redis gerenciados foi implantada.
- Needs Input: não há registro da avaliação de provedores, opções de hospedagem ou justificativa da escolha AWS.

## Decisão

Operar a aplicação e worker na AWS, com PostgreSQL no RDS e Redis no ElastiCache, preparando suporte a balanceador. A data de 11/05 é o primeiro commit de implementação identificado, não uma data presumida de reunião. O anúncio de 07/06 diz que a migração terminou na sexta anterior; o postmortem de 2022 confirma a topologia.

## Consequências

### Positivas

- A topologia posterior comporta duas instâncias e serviços gerenciados (postmortem). Needs Input: não há métrica de disponibilidade, custo ou desempenho que prove benefício atribuído à migração.

### Negativas e limitações

- Needs Input: faltam custos, alternativas rejeitadas, trade-offs discutidos e configuração atual de produção. Não inferir ECS, EKS, EC2 ou automação de backup a partir de nomes de serviços.

## Evidências e data

- Commit [`69b2887b6af87ae28086a233c1d35914f7a477fa`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/69b2887b6af87ae28086a233c1d35914f7a477fa): configuração para load balancer.
- Commit [`cad4e262aea79e3908d6ed40c086e6c8707fd116`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/cad4e262aea79e3908d6ed40c086e6c8707fd116): remove deploy da VPS.
- Commit [`d93c79ba68e899bda630e253308c6f2448b2a726`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/d93c79ba68e899bda630e253308c6f2448b2a726): scheduler em contêiner dedicado.
- Arquivo no HEAD: [app/Http/Middleware/TrustProxies.php](../../app/Http/Middleware/TrustProxies.php).
- Arquivo no HEAD: [docker-compose.yml](../../docker-compose.yml).
- Arquivo histórico: [`scripts/deploy.sh`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/blob/48fa4b5607e100d644f0786655fdc05b77d9d986/scripts/deploy.sh); removido do HEAD.
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2021-06-07; anúncio de migração concluída, sem porquê.
- Rastro: [docs/postmortems/2022-04-12-deploy-travado.md](../../docs/postmortems/2022-04-12-deploy-travado.md), Contexto da infraestrutura; confirmação histórica de RDS/ElastiCache.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
