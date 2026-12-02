# Decisões arquiteturais da Horalis

Reconstrução retrospectiva a partir de código, histórico completo e rastros. A numeração segue as datas de decisão documentadas. `Accepted` significa vigente na última evidência disponível; não é uma aprovação nova desta entrega. `Superseded` preserva a escolha histórica e aponta sua substituição. Ausência de fontes é `Needs Input`, não autorização para completar o motivo.

## Linha do tempo

| ADR | Decisão | Data | Status |
| --- | --- | --- | --- |
| [001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com telas Blade | 2019-04-01 | Accepted |
| [002](ADR-002-isolamento-por-schema-de-clinica.md) | Isolamento por schema de clínica | 2019-04-02 | Superseded |
| [003](ADR-003-lembretes-sincronos-por-cron.md) | Lembretes síncronos por cron | 2019-06-03 | Superseded |
| [004](ADR-004-fila-redis-e-worker-dedicado.md) | Fila Redis e worker dedicado para lembretes | 2020-02-12 | Accepted |
| [005](ADR-005-abstracao-de-canais-e-sms-twilio.md) | Canais de lembrete substituíveis e SMS via Twilio | 2020-03-10 | Accepted |
| [006](ADR-006-api-rest-versionada-na-url.md) | API REST versionada na URL no monólito | 2021-02-17 | Accepted |
| [007](ADR-007-tokens-opacos-com-sanctum.md) | Autenticação do paciente com tokens opacos Sanctum | 2021-02-17 | Accepted |
| [008](ADR-008-migracao-da-vps-para-aws.md) | Migração da VPS para infraestrutura AWS | 2021-05-11 | Accepted |
| [009](ADR-009-anexos-no-s3-com-url-temporaria.md) | Anexos compartilhados no S3 com URL temporária | 2021-08-10 | Accepted |
| [010](ADR-010-sessoes-compartilhadas-no-redis.md) | Sessões compartilhadas no Redis | 2021-08-10 | Accepted |
| [011](ADR-011-criptografia-de-campos-e-hash-do-cpf.md) | Criptografia de campos e HMAC para busca por CPF | 2022-05-04 | Accepted |
| [012](ADR-012-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com tenant_id e escopo global | 2022-05-20 | Accepted |
| [013](ADR-013-evento-interno-de-mudanca-de-status.md) | Evento interno para mudança de status do agendamento | 2022-10-04 | Accepted |
| [014](ADR-014-whatsapp-cloud-com-fallback-sms.md) | WhatsApp Cloud API com consentimento e fallback SMS | 2023-09-12 | Accepted |

O levantamento cobre o histórico até novembro de 2025. A última decisão selecionada é de 2023: não se criou uma ADR por ano ou por commit. Mudanças de 2024–2025 foram examinadas e constam no HLD e na triagem abaixo.

## Relações

As setas seguem o sentido da relação escrita no rótulo. Relações inversas de substituição/emenda estão nos metadados dos dois registros; uma seta representa cada par. A dependência é direcional e consta na ADR dependente.

```mermaid
flowchart LR
    A002["002 Schemas por clínica"]
    A003["003 Envio síncrono"]
    A004["004 Fila Redis"]
    A005["005 Canais e SMS"]
    A011["011 Criptografia e HMAC"]
    A012["012 Schema único"]
    A014["014 WhatsApp e fallback"]
    A004 -->|supersedes| A003
    A012 -->|supersedes| A002
    A012 -->|depends on| A011
    A014 -->|amends| A005
```

A ordem cronológica e uma infraestrutura compartilhada, sozinhas, não provam dependência entre decisões. As outras ADRs não declaram relações formais sem evidência.

## Candidatos que não pediram ADR

Os 3 Es são **estrutural**, **evidente** e **estável**. Cada item abaixo foi avaliado individualmente; tamanho do diff, correção urgente ou assunto técnico não bastam para tornar uma mudança arquitetural.

| Candidato e evidência | Estrutural | Evidente | Estável | Julgamento |
| --- | --- | --- | --- | --- |
| Cor por status na agenda (`9a0c509`) | Não: apresentação do painel | Sim, alteração visível | Pode permanecer, mas não define a arquitetura | Fora: ajuste visual. |
| Troca de php-cs-fixer por Pint e formatação (`d179407`, `97ab0bf`; #geral, 10/01/2023) | Não altera estrutura de execução ou fronteiras | Sim, ferramenta e diff explícitos | A ferramenta permanece; isso não torna a mudança estrutural | Fora: convenção de formatação. |
| Scout/Meilisearch em prova de conceito (`a08461f`, `0494bd3`, `8629f57`; #geral, 09/05 a 07/06/2023) | Teria efeito estrutural se adotado | Sim, experimento e três reverts (`a9de541`, `307e564`, `c99efbb`) | Não: teste temporário, explicitamente encerrado | Fora: não converter experimento descartado em decisão de adoção, nem criar ADR Rejected só para contabilizá-lo. Ganho pequeno para o volume e custo operacional explicam o encerramento, não adoção vigente. |
| Hotfix do fuso dos lembretes (`81c9949`; #geral, 08/11/2022) | Não: corrige cálculo que violava comportamento esperado | Sim, bug e hotfix comprovados | A correção permanece, sem nova arquitetura | Fora: correção de defeito, não escolha entre arquiteturas. |
| Timeout, tries e backoff (`83763e2`; #arquitetura, 12/03/2024) | Não: calibra a fila existente | Sim, valores e incidente explícitos | Parâmetros operacionais ajustáveis | Fora: tuning da arquitetura da ADR-004; os valores atuais estão no HLD. |
| Atualização Laravel/PHP (`40d1dc9`; #arquitetura, 05/07/2023) | Não há mudança de estilo ou fronteira demonstrada | Sim, atualização e contrato externo preservado | As versões ficam fixadas até novo upgrade | Fora: manutenção da stack da ADR-001, sem inventar nova motivação arquitetural. |
| Relatório de faltas (`da7e7f6`, `c9c0c54`) | Não: comando de negócio no monólito | Sim, código e testes | Funcionalidade durável | Fora: funcionalidade sem nova fronteira arquitetural. |
| Extração de disponibilidade e reutilização na API (`e3b2252`, `8cd4f7d`) | Reorganização interna com serviço comum, sem novo container ou contrato público | Sim, refactor comprovado | Implementação atual reutilizada | Fora: refatoração local; o histórico não registra uma decisão arquitetural adicional. Serviço descrito no HLD/C3. |
| Espera do banco, migrations/seed e bucket no Compose (`eff7ee9`, `23ac85a`) | Não redefine a arquitetura | Sim, scripts e configuração | Procedimento de desenvolvimento atual | Fora: operação do ambiente, descrita no HLD. |
| Tags fixas das imagens (`989d7cc`) | Não muda responsabilidades ou comunicação | Sim, Compose | Versões específicas substituíveis | Fora: manutenção da reprodutibilidade local. |

## Método e lacunas

1. Ler [limites do material](../../contexto/LEIA-ME.md), atas, e-mail, Slack, arquitetura antiga e postmortem.
2. Percorrer `git log --reverse`, separar deliberação de implementação e conferir os diffs dos candidatos.
3. Redigir decisões individuais, com data sustentada, status, consequências e relações; conferir o estado atual no código.
4. Produzir [HLD](../HLD.md) e [C4](../c4/horalis-c1.puml), sem promover intenções antigas a componentes atuais.
5. Validar hashes, caminhos históricos, links, cronologia, relações e compilação dos três níveis.

A ADR-008 tem lacuna de motivação e alternativas para AWS. A ADR-013 não possui rastro explicando a escolha de eventos. As demais lacunas são marcadas junto à afirmação afetada. A divergência sobre o motivo da unificação está na ADR-012. A análise atual usa como referência o commit-base `683762ff17c93179b597bb06c703a80d82d82d06`; os commits da entrega apenas acrescentam documentação.
