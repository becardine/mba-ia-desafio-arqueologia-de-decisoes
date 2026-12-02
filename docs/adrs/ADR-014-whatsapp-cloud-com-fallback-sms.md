---
status: Accepted
date: 2023-09-12
amends: "[ADR-005](ADR-005-abstracao-de-canais-e-sms-twilio.md)"
---

# ADR-014 — WhatsApp Cloud API com consentimento e fallback SMS

## Contexto

O piloto em 40 clínicas (julho/agosto) relatou queda de faltas de 18% para 11%. Rafael apontou menor leitura e custo do SMS; WhatsApp passou a canal principal em 12/09.

## Opções consideradas

- Continuar só em SMS, descartado pelos resultados do piloto e pela leitura/custo relatados.
- Dois BSPs, descartados por cobrança adicional por mensagem e outro intermediário armazenando dados de paciente.
- Cloud API direta da Meta com fallback SMS, escolhida pela integração simples com template aprovado.

## Decisão

Emendar a política da ADR-005: compor CanalComFallback em ordem WhatsApp e SMS. WhatsApp exige aceita_whatsapp e telefone; sem aceite ou diante de falha, tentar SMS. Preservar a interface CanalLembrete e o job desacoplado. O canal de e-mail foi removido posteriormente em dezembro.

## Consequências

### Positivas

- Reaproveita a abstração de 2020; quase não alterou o job (Slack).
- Mantém SMS quando WhatsApp não é elegível ou falha. A redução de faltas citada se limita às clínicas do piloto, sem generalização causal.

### Negativas e limitações

- Integração direta exige credenciais, número e template Meta configurados (código e Slack).
- Falha de canal produz warning e tentativa do próximo; se nenhum enviar, há exceção e retry do job (código). Needs Input: não há comparação quantitativa completa de custos nem garantia de entrega final ao aparelho.

## Evidências e data

- Commit [`174d1ba2171ab50deb1b0486cb7c47b5e2623919`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/174d1ba2171ab50deb1b0486cb7c47b5e2623919): canal WhatsApp Cloud.
- Commit [`e1dc55ffc4ed867224f84cf2c1d29d423871706f`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/e1dc55ffc4ed867224f84cf2c1d29d423871706f): consentimento.
- Commit [`16d93d2f5ca9cd398f70e06a17c8811a35c29fab`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/16d93d2f5ca9cd398f70e06a17c8811a35c29fab): cadeia WhatsApp/SMS.
- Commit [`5b4aca3d6165cd03e1c2420f945091cd2bd2686f`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/5b4aca3d6165cd03e1c2420f945091cd2bd2686f): remove canal de e-mail.
- Arquivo no HEAD: [app/Lembretes/CanalComFallback.php](../../app/Lembretes/CanalComFallback.php).
- Arquivo no HEAD: [app/Lembretes/Canais/WhatsAppCloud.php](../../app/Lembretes/Canais/WhatsAppCloud.php).
- Arquivo no HEAD: [app/Lembretes/FabricaDeCanais.php](../../app/Lembretes/FabricaDeCanais.php).
- Arquivo no HEAD: [config/lembretes.php](../../config/lembretes.php).
- Rastro: [contexto/slack/geral.md](../../contexto/slack/geral.md), 2023-09-12; anúncio, piloto e comparação com BSPs.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
