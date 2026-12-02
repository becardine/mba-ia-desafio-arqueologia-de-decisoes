---
status: Accepted
date: 2020-02-12
supersedes: "[ADR-003](ADR-003-lembretes-sincronos-por-cron.md)"
---

# ADR-004 — Fila Redis e worker dedicado para lembretes

## Contexto

O envio SMTP demorava mais que o intervalo do cron, sobrepondo execuções e duplicando lembretes (Slack de 11/02). withoutOverlapping sozinho evitaria sobreposição, mas manteria atrasos.

## Opções consideradas

- Somente withoutOverlapping, paliativo insuficiente para o tempo de envio.
- Fila database, descartada por polling/locks no Postgres já pressionado e dúvida sobre o schema de jobs.
- SQS, descartada porque o time ainda não usava AWS e não abriria conta só para a fila.
- Redis e worker dedicado, escolhidos em 12/02.

## Decisão

Separar seleção e envio: lembretes:enfileirar despacha EnviarLembreteAgendamento na fila notificacoes; worker dedicado consome Redis. Usar trava por agendamento e withoutOverlapping no scheduler. Substitui a execução síncrona da ADR-003.

## Consequências

### Positivas

- Após o deploy de 17/02, o comando passou a cerca de três segundos; no dia seguinte não havia novas reclamações de duplicidade (Slack).
- Retira o envio externo da execução do scheduler.

### Negativas e limitações

- Acrescenta Redis e um processo de worker para operar, comprovados no Compose.
- A trava e o marcador não garantem exatamente uma entrega: falha após o provedor aceitar a mensagem pode causar repetição; o ajuste de 2024 relata esse efeito, sem trocar a arquitetura.

## Evidências e data

- Commit [`e4cf1d529e4d30ee85d420fffeab644f8dae13a1`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/e4cf1d529e4d30ee85d420fffeab644f8dae13a1): Redis e worker no Compose.
- Commit [`2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d): job de envio.
- Commit [`d79772dcc23b7b2158cfb6e051cba7285b812311`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/d79772dcc23b7b2158cfb6e051cba7285b812311): comando de enfileirar.
- Commit [`8142e75d0b2ee1555c2af49408d22b04ab9c85ae`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/8142e75d0b2ee1555c2af49408d22b04ab9c85ae): trava contra enfileiramento duplicado.
- Arquivo no HEAD: [docker-compose.yml](../../docker-compose.yml).
- Arquivo no HEAD: [app/Jobs/EnviarLembreteAgendamento.php](../../app/Jobs/EnviarLembreteAgendamento.php).
- Arquivo no HEAD: [app/Console/Commands/EnfileirarLembretes.php](../../app/Console/Commands/EnfileirarLembretes.php).
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2020-02-11 a 2020-02-18; decisão em 12/02 e efeitos.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
