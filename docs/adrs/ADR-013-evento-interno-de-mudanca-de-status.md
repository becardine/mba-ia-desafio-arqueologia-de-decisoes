---
status: Accepted
date: 2022-10-04
---

# ADR-013 — Evento interno para mudança de status do agendamento

## Contexto

O commit introduz Agendamento::alterarStatus e AgendamentoStatusAlterado, mudando os controllers do painel e da API para usar o método comum. Em 06/10 um listener passa a registrar o evento no log.

## Opções consideradas

- Evento Laravel despachado pelo model e listeners registrados no provider, implementação observada.
- Needs Input: não há rastro explicando por que evento foi preferido a chamadas diretas, observers ou outra organização. Essas possibilidades não são alternativas historicamente comprovadas.

## Decisão

Persistir a mudança de status no model e despachar evento interno quando o valor muda. Registrar listeners no EventServiceProvider. Não há broker externo nem evidência de processamento assíncrono desses listeners. Em 2023, AvisarListaEspera passa a consumir o mesmo evento.

## Consequências

### Positivas

- O mesmo ponto de despacho é chamado pelo painel e pela API (diff do commit).
- O mecanismo recebeu um segundo listener em 2023 sem alterar os controllers para chamá-lo (código). Esses são efeitos estruturais observados, não intenções atribuídas ao autor.

### Negativas e limitações

- O model passa a disparar efeitos adicionais através dos listeners (código). Needs Input: motivo original, alternativas consideradas e trade-offs aceitos por quem decidiu não foram preservados.
- AvisarListaEspera só marca avisado_em e escreve log no HEAD; não comprova mensagem enviada ao paciente.

## Evidências e data

- Commit [`8aad4ed19f20dd9810bcc786988511cd9442b0ff`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/8aad4ed19f20dd9810bcc786988511cd9442b0ff): introduz evento e método comum.
- Commit [`9c5c3ab1cb193d5c8adb19698500904d81600284`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/9c5c3ab1cb193d5c8adb19698500904d81600284): listener de log.
- Commit [`3f249420ac7606110f1b7816dbcbea99f174ee0b`](https://github.com/becardine/mba-ia-desafio-arqueologia-de-decisoes/commit/3f249420ac7606110f1b7816dbcbea99f174ee0b): listener de lista de espera.
- Arquivo no HEAD: [app/Models/Agendamento.php](../../app/Models/Agendamento.php).
- Arquivo no HEAD: [app/Events/AgendamentoStatusAlterado.php](../../app/Events/AgendamentoStatusAlterado.php).
- Arquivo no HEAD: [app/Providers/EventServiceProvider.php](../../app/Providers/EventServiceProvider.php).
- Arquivo no HEAD: [app/Listeners/AvisarListaEspera.php](../../app/Listeners/AvisarListaEspera.php).

A data nos metadados corresponde ao registro da decisão citado acima (ou ao primeiro commit de implementação quando não há deliberação preservada); não é a data do export de 2026.
