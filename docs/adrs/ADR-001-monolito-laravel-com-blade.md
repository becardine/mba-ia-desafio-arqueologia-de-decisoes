---
status: Accepted
date: 2019-04-01
---

# ADR-001 — Monólito Laravel com telas Blade

## Contexto

O MVP tinha três meses para atender três clínicas parceiras. Rafael e Juliana dominavam PHP/Laravel; as telas eram formulários e listagens (ata de kickoff, seção 2).

## Opções consideradas

- PHP/Laravel e renderização no servidor com Blade, escolhida.
- Node com SPA React, descartada por falta de experiência do time e curva de aprendizado incompatível com o prazo.

## Decisão

Manter aplicação e painel no mesmo monólito PHP/Laravel, com Blade e sem front-end separado. O primeiro registro executável é de 01/04; a ata de 02/04 confirma a escolha e seus motivos. A API adicionada depois não separou a aplicação em outro serviço.

## Consequências

### Positivas

- Aproveita experiência existente e evita manter dois projetos durante o MVP (ata).

### Negativas e limitações

- Não oferece o front-end separado e a interface rica que Rafael admitiu poder reavaliar no futuro (ata). Needs Input: não há medição de custo ou limitação de escala atribuível a essa escolha.

## Evidências e data

- Commit [`c5c258bd3a316b8e48b29a39dea2534a5dbe3a39`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/c5c258bd3a316b8e48b29a39dea2534a5dbe3a39): cria o Laravel 5.8.
- Commit [`92b00f0e34422d1bbdec3530c7f7677bfaa929cc`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/92b00f0e34422d1bbdec3530c7f7677bfaa929cc): remove o frontend do skeleton e adota Blade.
- Arquivo no HEAD: [composer.json](../../composer.json).
- Arquivo no HEAD: [routes/web.php](../../routes/web.php).
- Arquivo no HEAD: [resources/views/agenda/index.blade.php](../../resources/views/agenda/index.blade.php).
- Rastro: [contexto/atas/2019-04-02-kickoff-tecnico.md](../../contexto/atas/2019-04-02-kickoff-tecnico.md), 2019-04-02, seção 2; motivos e alternativa.
- Rastro: [docs/ARQUITETURA.md](../../docs/ARQUITETURA.md), visão geral de 2019.

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
