---
status: Accepted
date: 2021-02-17
---

# ADR-007 — Autenticação do paciente com tokens opacos Sanctum

## Contexto

O app precisava autenticar pacientes por dispositivo e revogar acesso em caso de perda do celular ou bloqueio pela clínica.

## Opções consideradas

- JWT com tymon/jwt-auth, inicialmente proposto por Beatriz.
- JWT com blacklist ou token curto e refresh, discutidos como soluções à revogação; Rafael considerou reinvenção de sessão.
- Sanctum com token opaco persistido no banco, escolhido por revogação via exclusão e integração oficial Laravel.

## Decisão

Usar Sanctum e um token nomeado pelo dispositivo. O cliente recebe Bearer token no login. A identificação inicial por slug/header evoluiu com o modelo de tenancy; no HEAD, login recebe clinica e rotas autenticadas obtêm o tenant do paciente dono do token.

## Consequências

### Positivas

- Revogação pela exclusão do token e dispensa da dependência JWT de terceiro, conforme Slack.

### Negativas e limitações

- A escolha depende da persistência dos tokens no banco, ao contrário do JWT stateless inicialmente proposto. Needs Input: as fontes não registram política operacional de expiração ou interface de revogação; não há rota de logout de token em routes/api.php.

## Evidências e data

- Commit [`4381c6bdf5612e4cd1f7d14a301e9133456816bc`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/4381c6bdf5612e4cd1f7d14a301e9133456816bc): instala Sanctum.
- Commit [`e75f6080ff8b83a1ecdb9754a02260f4eaa3c467`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/e75f6080ff8b83a1ecdb9754a02260f4eaa3c467): login do paciente por token.
- Commit [`9356b121db7b7a40b395f9a8108f1ccced9e6bb0`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/9356b121db7b7a40b395f9a8108f1ccced9e6bb0): tenant pelo dono do token.
- Arquivo no HEAD: [app/Http/Controllers/Api/V1/AuthController.php](../../app/Http/Controllers/Api/V1/AuthController.php).
- Arquivo no HEAD: [routes/api.php](../../routes/api.php).
- Arquivo no HEAD: [database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php](../../database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php).
- Arquivo no HEAD: [app/Http/Middleware/IdentificarTenant.php](../../app/Http/Middleware/IdentificarTenant.php).
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2021-02-17 e 2021-02-18; opções e decisão.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
