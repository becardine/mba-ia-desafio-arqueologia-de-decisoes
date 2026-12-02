---
status: Accepted
date: 2021-02-17
---

# ADR-006 — API REST versionada na URL no monólito

## Contexto

O app do paciente precisava consultar horários, marcar, listar e cancelar consultas. Clientes de loja podem permanecer meses sem atualização, exigindo compatibilidade de contrato.

## Opções consideradas

- REST com versão na URL /api/v1, escolhida.
- Versão no header, descartada em favor de visibilidade em logs e roteamento simples.
- GraphQL aparecia como intenção em 2019; Needs Input: não há comparação ou motivo explícito de seu abandono na conversa de 2021.

## Decisão

Expor REST em routes/api.php dentro do monólito, com /api/v1. Mudanças incompatíveis deveriam ganhar nova versão mantendo a anterior durante a atualização dos clientes. Não há /api/v2 no HEAD.

## Consequências

### Positivas

- Facilita reconhecer a versão nos logs e rotear pedidos; preserva clientes antigos (Slack).

### Negativas e limitações

- Manter contratos antigos é uma obrigação explícita da política de versionamento (Slack). Needs Input: não há prazo de descontinuação registrado.

## Evidências e data

- Commit [`4381c6bdf5612e4cd1f7d14a301e9133456816bc`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/4381c6bdf5612e4cd1f7d14a301e9133456816bc): início da implementação da API com Sanctum.
- Commit [`c1f87bc663c37552fe840188153a5a9cd3dc9d40`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/c1f87bc663c37552fe840188153a5a9cd3dc9d40): rota de horários.
- Commit [`5d1b376bcff091eec242a19917bb923bbaf79abc`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/5d1b376bcff091eec242a19917bb923bbaf79abc): agendamentos.
- Commit [`b2673615d8f79e10ff325c6a73d3fc7eaaf36fd3`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/b2673615d8f79e10ff325c6a73d3fc7eaaf36fd3): cancelamento.
- Arquivo no HEAD: [routes/api.php](../../routes/api.php).
- Arquivo no HEAD: [app/Providers/RouteServiceProvider.php](../../app/Providers/RouteServiceProvider.php).
- Arquivo no HEAD: [app/Http/Controllers/Api/V1/AgendamentoController.php](../../app/Http/Controllers/Api/V1/AgendamentoController.php).
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2021-02-17; versão no header versus URL; 2023-08-01 confirma permanência da v1.
- Rastro: [docs/ARQUITETURA.md](../../docs/ARQUITETURA.md), Próximos passos: intenção GraphQL, não estado atual.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
