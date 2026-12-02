---
status: Superseded
date: 2019-04-02
superseded by: "[ADR-012](ADR-012-schema-unico-com-tenant-id-e-escopo-global.md)"
---

# ADR-002 — Isolamento por schema de clínica

## Contexto

O advogado orientou separar fortemente os dados de saúde das clínicas para reduzir exposição cruzada por erro de programação (ata de kickoff, seção 3).

## Opções consideradas

- Um schema por clínica, escolhido.
- Tabelas compartilhadas com clinica_id, descartadas pelo risco de consulta sem filtro.

## Decisão

Criar schemas clinica_<slug>, selecionar search_path pelo usuário autenticado e executar migrations por schema. Esta é a decisão de 2019, substituída em 2022; não descreve o HEAD.

## Consequências

### Positivas

- Uma consulta sem filtro de clínica não alcança automaticamente as tabelas de outra clínica pelo search_path usual (ata e arquitetura de 2019).

### Negativas e limitações

- Exige criação de schema e execução de migrations em cada clínica (ata).
- O incidente posterior comprova deploy de cerca de 5h30 para 380 schemas e convivência de estruturas diferentes; é consequência observada em 2022, não motivação conhecida em 2019.

## Evidências e data

- Commit [`7a4da6ad5a62eb8a38caf923518d32ca734cfd84`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/7a4da6ad5a62eb8a38caf923518d32ca734cfd84): middleware search_path e migrations separadas.
- Commit [`797ec444b306458bb6173a1cbd97143ba98c6a5b`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/797ec444b306458bb6173a1cbd97143ba98c6a5b): comando tenants:migrate.
- Commit [`827b1b71a4f067c7df7db0d2d6683b90d9a07422`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/827b1b71a4f067c7df7db0d2d6683b90d9a07422): remoção posterior do modelo por schema.
- Arquivo histórico: [`app/Http/Middleware/DefinirSchemaTenant.php`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/blob/7a4da6ad5a62eb8a38caf923518d32ca734cfd84/app/Http/Middleware/DefinirSchemaTenant.php); removido do HEAD.
- Arquivo histórico: [`app/Console/Commands/TenantsMigrate.php`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/blob/797ec444b306458bb6173a1cbd97143ba98c6a5b/app/Console/Commands/TenantsMigrate.php); removido do HEAD.
- Arquivo histórico: [`database/migrations/tenant/2019_04_16_095000_create_pacientes_table.php`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/blob/7a4da6ad5a62eb8a38caf923518d32ca734cfd84/database/migrations/tenant/2019_04_16_095000_create_pacientes_table.php); removido do HEAD.
- Rastro: [contexto/atas/2019-04-02-kickoff-tecnico.md](../../contexto/atas/2019-04-02-kickoff-tecnico.md), 2019-04-02, seção 3; data da decisão.
- Rastro: [docs/ARQUITETURA.md](../../docs/ARQUITETURA.md), Banco de dados e clínicas.
- Rastro: [docs/postmortems/2022-04-12-deploy-travado.md](../../docs/postmortems/2022-04-12-deploy-travado.md), impacto posterior.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
