---
status: Accepted
date: 2022-05-04
---

# ADR-011 — Criptografia de campos e HMAC para busca por CPF

## Contexto

A unificação dos dados reduziria a proteção da separação física. A DPO exigiu criptografia por campo para CPF e notas clínicas, com busca por impressão digital e conversão dos dados antes da unificação.

## Opções consideradas

- Apenas criptografia de disco do RDS, considerada insuficiente pela DPO para acessos via aplicação e consultas.
- Criptografia por campo com hash com chave para CPF, aceita por Rafael em 04/05.
- Unificar e criptografar depois, explicitamente não recomendado pela DPO.

## Decisão

Usar casts encrypted do Laravel em pacientes.cpf e agendamentos.notas_clinicas; calcular cpf_hash com HMAC-SHA256 e chave própria para busca. Converter dados existentes antes de unificar as tabelas. A data é a aceitação por e-mail de Rafael, não o envio inicial da recomendação em 03/05.

## Consequências

### Positivas

- Reduz exposição do conteúdo em consultas diretas às tabelas; preserva busca exata por CPF por hash com chave (DPO).

### Negativas e limitações

- Exige proteção de duas chaves e conversão dos dados existentes; campos cifrados deixam de ser diretamente pesquisáveis (e-mail e código).
- Criptografia não impede leitura por aplicação autorizada com as chaves. Não equivale a isolamento entre tenants (limite explicitado pela DPO).

## Evidências e data

- Commit [`1be1d2263713a962e87f4fadc2d13e584cc94b6c`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/1be1d2263713a962e87f4fadc2d13e584cc94b6c): casts encrypted.
- Commit [`98ff77d5258c648f8b977eb64405bfd9fa09739f`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/98ff77d5258c648f8b977eb64405bfd9fa09739f): busca por hash.
- Commit [`1896d92d18c9b63f4c8b6fec23fa66b33cc26f59`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/1896d92d18c9b63f4c8b6fec23fa66b33cc26f59): conversão de dados existentes.
- Arquivo no HEAD: [app/Models/Paciente.php](../../app/Models/Paciente.php).
- Arquivo no HEAD: [app/Models/Agendamento.php](../../app/Models/Agendamento.php).
- Arquivo no HEAD: [app/Criptografia/HashCpf.php](../../app/Criptografia/HashCpf.php).
- Arquivo no HEAD: [app/Console/Commands/CriptografarDadosPacientes.php](../../app/Console/Commands/CriptografarDadosPacientes.php).
- Rastro: [contexto/emails/2022-05-03-dpo-criptografia.md](../../contexto/emails/2022-05-03-dpo-criptografia.md), 2022-05-03 orientação; 2022-05-04 09:15 aceitação.
- Rastro: [contexto/atas/2022-05-20-reuniao-tenancy.md](../../contexto/atas/2022-05-20-reuniao-tenancy.md), Condição para a migração.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
