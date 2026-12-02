---
status: Accepted
date: 2020-03-10
amended by: "[ADR-014](ADR-014-whatsapp-cloud-com-fallback-sms.md)"
---

# ADR-005 — Canais de lembrete substituíveis e SMS via Twilio

## Contexto

Clínicas relatavam que pacientes não liam e-mail; uma clínica mediu 22% de faltas em fevereiro. Helena pediu SMS e preparação para WhatsApp.

## Opções consideradas

- Continuar só com e-mail, mudando texto ou horário, descartada porque o paciente não abria e-mail.
- SMS via Twilio com interface CanalLembrete, escolhido: API simples e número brasileiro.
- WhatsApp naquele momento, adiado pela burocracia da integração oficial.

## Decisão

Desacoplar o job do provedor por CanalLembrete e acrescentar SmsTwilio. Inicialmente, um canal global era escolhido no .env; e-mail era outra implementação. A ADR-014 emenda essa política para uma cadeia WhatsApp/SMS e preserva a abstração.

## Consequências

### Positivas

- Permite acrescentar canais sem acoplar o job ao Twilio; a reutilização em 2023 foi reconhecida no Slack.

### Negativas e limitações

- SMS introduz custo por mensagem, discutido em 11/03/2020; em 2023 Rafael também relata leitura menor que WhatsApp.
- A configuração inicial era global, sem seleção por clínica (Slack de 10/03).

## Evidências e data

- Commit [`850b301b9730bc3157ab30506e9cbb5809d42bc2`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/850b301b9730bc3157ab30506e9cbb5809d42bc2): introduz CanalLembrete.
- Commit [`8aad430050f5c92105c156df9f0f32b597241d66`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/8aad430050f5c92105c156df9f0f32b597241d66): implementa SMS Twilio.
- Commit [`ecca671ee90ae556433cf8878f91fc705bf215a5`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/ecca671ee90ae556433cf8878f91fc705bf215a5): configura o canal.
- Commit [`5b4aca3d6165cd03e1c2420f945091cd2bd2686f`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/5b4aca3d6165cd03e1c2420f945091cd2bd2686f): remove o canal de e-mail posteriormente.
- Arquivo no HEAD: [app/Lembretes/CanalLembrete.php](../../app/Lembretes/CanalLembrete.php).
- Arquivo no HEAD: [app/Lembretes/Canais/SmsTwilio.php](../../app/Lembretes/Canais/SmsTwilio.php).
- Arquivo histórico: [`app/Lembretes/Canais/EmailCanal.php`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/blob/850b301b9730bc3157ab30506e9cbb5809d42bc2/app/Lembretes/Canais/EmailCanal.php); removido do HEAD.
- Arquivo no HEAD: [config/lembretes.php](../../config/lembretes.php).
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2020-03-10 a 2020-03-16; motivo, alternativas e decisão.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
