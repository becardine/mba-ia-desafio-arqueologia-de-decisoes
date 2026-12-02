---
status: Accepted
date: 2022-05-20
supersedes: "[ADR-002](ADR-002-isolamento-por-schema-de-clinica.md)"
depends on: "[ADR-011](ADR-011-criptografia-de-campos-e-hash-do-cpf.md)"
---

# ADR-012 — Schema único com tenant_id e escopo global

## Contexto

O deploy de 12/04 levou cerca de 5h30 para 380 schemas, com erro 500 enquanto código novo convivia com schemas ainda antigos. A reunião de 20/05 avaliou como eliminar crescimento do tempo de migration e estado misto.

## Opções consideradas

- Migrations paralelas por schema: reduziriam o tempo estimado para cerca de 50 minutos, mas manteriam crescimento por clínica, estado misto e carga no banco.
- Banco por clínica: pioraria gestão de migrations e conexões.
- Schema único com RLS: descartado pelo risco de herança da variável de sessão no pool e falta de domínio do time.
- Schema único com tenant_id e escopo global na aplicação, escolhido.

## Decisão

Consolidar tabelas no schema public com tenant_id, trait BelongsToTenant, TenantScope e identificação da clínica do usuário/token. Voltar ao migrate padrão. A migração depende da criptografia da ADR-011 e substitui a ADR-002.

## Consequências

### Positivas

- Migration executa uma vez, independentemente da quantidade de clínicas, e remove a divergência de estrutura entre schemas durante o deploy (ata).
- Redução de conexões/metadados e eventual economia de RDS eram efeitos colaterais esperados, explicitamente não motivos (ata).

### Negativas e limitações

- SQL cru, DB::table e withoutGlobalScopes podem ultrapassar a proteção; a ata exige testes de isolamento e revisão desses usos.
- Perde separação física; criptografia é pré-condição, não substituto do filtro de tenant.
- No HEAD, TenantScope só filtra com contexto ativo; o job recebe apenas agendamentoId, diferente do payload com tenant_id previsto na ata. A consulta global permite o processamento por ID, mas não comprova contexto por job.

## Divergência entre fontes

No Slack #geral de 17/10/2023, Helena afirma que a unificação foi para economizar no RDS; Thiago confirma que a conta caiu. A ata contemporânea de 20/05/2022 diz expressamente que economia não foi motivo, e vincula a escolha ao deploy. Adotamos a ata por registrar a deliberação, opções e ressalva explícita dos responsáveis no momento da decisão, corroborada pelo postmortem anterior. O relato posterior sustenta economia como efeito observado, não a motivação original. Não apagamos a divergência nem tratamos a confirmação de redução de custo como confirmação do motivo.


## Evidências e data

- Commit [`396964c118618412a1348f5e32f91c7936a3d59d`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/396964c118618412a1348f5e32f91c7936a3d59d): escopo global.
- Commit [`e75b0d0be105ca7bb80710b31dff58e9f4a14d43`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/e75b0d0be105ca7bb80710b31dff58e9f4a14d43): middleware tenant.
- Commit [`08fab1a32bdad056719035be7f9ff32346cc3092`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/08fab1a32bdad056719035be7f9ff32346cc3092): tenant_id nas tabelas.
- Commit [`f60eb60863b5805ba133ad1a2eb58d95ac4f8961`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/f60eb60863b5805ba133ad1a2eb58d95ac4f8961): cópia dos dados.
- Commit [`827b1b71a4f067c7df7db0d2d6683b90d9a07422`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/827b1b71a4f067c7df7db0d2d6683b90d9a07422): remoção de schema por clínica.
- Commit [`9356b121db7b7a40b395f9a8108f1ccced9e6bb0`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/9356b121db7b7a40b395f9a8108f1ccced9e6bb0): tenant da API pelo dono do token.
- Arquivo no HEAD: [app/Tenancy/BelongsToTenant.php](../../app/Tenancy/BelongsToTenant.php).
- Arquivo no HEAD: [app/Tenancy/TenantScope.php](../../app/Tenancy/TenantScope.php).
- Arquivo no HEAD: [app/Http/Middleware/IdentificarTenant.php](../../app/Http/Middleware/IdentificarTenant.php).
- Arquivo no HEAD: [app/Jobs/EnviarLembreteAgendamento.php](../../app/Jobs/EnviarLembreteAgendamento.php).
- Rastro: [contexto/atas/2022-05-20-reuniao-tenancy.md](../../contexto/atas/2022-05-20-reuniao-tenancy.md), data da decisão; alternativas, motivos e dependência.
- Rastro: [docs/postmortems/2022-04-12-deploy-travado.md](../../docs/postmortems/2022-04-12-deploy-travado.md), problema que motivou a avaliação.
- Rastro: [contexto/slack/geral.md](../../contexto/slack/geral.md), 2023-10-17; relato divergente atribui mudança à economia.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
