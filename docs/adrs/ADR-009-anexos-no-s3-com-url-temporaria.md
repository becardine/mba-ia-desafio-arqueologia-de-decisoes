---
status: Accepted
date: 2021-08-10
---

# ADR-009 — Anexos compartilhados no S3 com URL temporária

## Contexto

A segunda instância causou 404 intermitente: upload em uma máquina e download em outra, pois os anexos estavam no disco local. A instância extra foi retirada até corrigir o estado compartilhado.

## Opções consideradas

- Disco local era o estado anterior e não atendia as duas instâncias.
- S3 privado e URL pré-assinada, escolhidos.
- Needs Input: nenhuma comparação com filesystem compartilhado ou outro object storage foi preservada.

## Decisão

Persistir anexos no S3, migrar arquivos existentes e autorizar o download no Laravel antes de redirecionar a URL temporária. O HEAD usa validade de dez minutos e prefixo tenants/<id>/agendamentos/<id>. O mock local atual é S3Mock; o Slack de 2021 mencionava MinIO.

## Consequências

### Positivas

- Permite upload/download alternando instâncias, testado e relatado em 18/08 (Slack).
- Mantém arquivos privados e acesso por URL com validade limitada; bucket e role restrita foram anunciados no rastro, não auditados nesta entrega.

### Negativas e limitações

- Requer bucket, credenciais/role e migração dos arquivos locais; a cópia de cerca de 41 mil anexos foi relatada em 18/08.
- A URL concede acesso temporário ao portador. Needs Input: não há comparação documentada de custo com outras opções.

## Evidências e data

- Commit [`72295a38d27795c98bbb8ef6b4d4945ca217c90e`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/72295a38d27795c98bbb8ef6b4d4945ca217c90e): disco S3 e emulador local.
- Commit [`1eec607b7224b31120340e53d9a06d750b6213fa`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/1eec607b7224b31120340e53d9a06d750b6213fa): URL temporária.
- Commit [`220dd2ef651ee0203c975ffa143af1b53adb5748`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/220dd2ef651ee0203c975ffa143af1b53adb5748): migração dos anexos.
- Arquivo no HEAD: [app/Anexos/ArmazenamentoAnexos.php](../../app/Anexos/ArmazenamentoAnexos.php).
- Arquivo no HEAD: [app/Http/Controllers/AnexoController.php](../../app/Http/Controllers/AnexoController.php).
- Arquivo no HEAD: [config/filesystems.php](../../config/filesystems.php).
- Rastro: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), 2021-08-10 a 2021-08-19; incidente, decisão e migração.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
