---
status: Superseded
date: 2019-06-03
superseded by: "[ADR-004](ADR-004-fila-redis-e-worker-dedicado.md)"
---

# ADR-003 — Lembretes síncronos por cron

## Contexto

O MVP atendia três clínicas. No canal de arquitetura, Juliana apresentou o comando de lembrete e Rafael aceitou envio síncrono para aquele volume.

## Opções consideradas

- Envio síncrono por SMTP dentro do comando, escolhido.
- Needs Input: não há discussão de alternativas na decisão inicial; as opções de fila de 2020 não devem ser retroprojetadas para 2019.

## Decisão

Executar lembretes:enviar a cada dez minutos, selecionando consultas das próximas 24 horas, enviando e-mail e gravando lembrete_enviado_em. A data vem da conversa de 03/06, anterior ao commit de 04/06.

## Consequências

### Positivas

- O comando atendia o volume inicial: Juliana relata em 11/02/2020 que, com três clínicas, rodava em 20 segundos.

### Negativas e limitações

- Com o crescimento, uma execução chegou a 14 minutos para periodicidade de dez minutos; execuções sobrepostas enviaram mensagens duplicadas (Slack de 11/02/2020).

## Evidências e data

- Commit [`2187466d07265a1f018c23af82235832e0d99297`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/2187466d07265a1f018c23af82235832e0d99297): implementa comando síncrono e agenda.
- Commit [`d79772dcc23b7b2158cfb6e051cba7285b812311`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/d79772dcc23b7b2158cfb6e051cba7285b812311): substitui envio direto por enfileiramento.
- Arquivo histórico: [`app/Console/Commands/EnviarLembretes.php`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/blob/2187466d07265a1f018c23af82235832e0d99297/app/Console/Commands/EnviarLembretes.php); removido do HEAD.
- Arquivo no HEAD: [app/Console/Kernel.php](../../app/Console/Kernel.php).
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2019-06-03 e 2020-02-11; aceitação inicial e efeito posterior.
- Rastro: [docs/ARQUITETURA.md](../../docs/ARQUITETURA.md), Lembretes.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
