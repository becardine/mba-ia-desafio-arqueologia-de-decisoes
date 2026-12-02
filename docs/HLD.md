# HLD — Horalis no estado atual

## Referência e limites

Retrato conferido no código do commit-base `683762ff17c93179b597bb06c703a80d82d82d06` (HEAD antes desta entrega). A aplicação termina em novembro de 2025; commits posteriores do base acrescentam fontes e enunciado. Esta entrega altera apenas documentação e, portanto, preserva esse estado executável.

O Compose prova o ambiente de desenvolvimento. RDS, ElastiCache e duas instâncias atrás de balanceador são uma topologia de produção **relatada** em 2021–2022, não infraestrutura de produção auditada no HEAD. Não há IaC ou pipeline atual que prove capacidade, quantidade de instâncias ou configuração atual desses serviços. Os C4 representam os containers comprovados no Compose e identificam o cliente mobile como externo. Nomes de serviços gerenciados históricos não criam containers adicionais.

## Objetivo técnico

Oferecer agenda por profissional, pacientes, serviços, bloqueios, anexos e lista de espera por clínica; expor autoatendimento por API ao app do paciente e processar lembretes fora da requisição HTTP. O painel e a API compartilham o mesmo monólito; o app mobile não está neste repositório.

## Arquitetura geral

PHP 8.2/Laravel 10, painel Blade e API REST `/api/v1`, Eloquent/PostgreSQL, Redis para fila, cache e sessões, armazenamento compatível com S3, e adaptadores WhatsApp Cloud API/Twilio. Ver escolhas vigentes em [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md), [ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado.md), [ADR-005](adrs/ADR-005-abstracao-de-canais-e-sms-twilio.md), [ADR-006](adrs/ADR-006-api-rest-versionada-na-url.md), [ADR-007](adrs/ADR-007-tokens-opacos-com-sanctum.md), [ADR-008](adrs/ADR-008-migracao-da-vps-para-aws.md), [ADR-009](adrs/ADR-009-anexos-no-s3-com-url-temporaria.md), [ADR-010](adrs/ADR-010-sessoes-compartilhadas-no-redis.md), [ADR-011](adrs/ADR-011-criptografia-de-campos-e-hash-do-cpf.md), [ADR-012](adrs/ADR-012-schema-unico-com-tenant-id-e-escopo-global.md), [ADR-013](adrs/ADR-013-evento-interno-de-mudanca-de-status.md) e [ADR-014](adrs/ADR-014-whatsapp-cloud-com-fallback-sms.md).

As tabelas das clínicas são compartilhadas no schema `public` com `tenant_id` e escopo global Eloquent. Não há schema por clínica no fluxo atual, nem serviço de agenda separado. GraphQL e microsserviço de agenda eram intenções em `docs/ARQUITETURA.md`; não foram implementados no HEAD. Meilisearch/Scout e canal de lembrete por e-mail não integram o sistema atual.

Fontes: [Compose](../docker-compose.yml), [dependências](../composer.json), [rotas web](../routes/web.php), [rotas API](../routes/api.php), [providers](../app/Providers/AppServiceProvider.php).

## Containers e componentes

| Container Compose | Tecnologia e responsabilidade atual | Evidência |
| --- | --- | --- |
| `nginx` | nginx 1.27.5; HTTP na porta local 8080, arquivos públicos e encaminhamento FastCGI para `app:9000` | `docker/nginx/default.conf` |
| `app` | PHP 8.2.34-FPM/Laravel 10; painel Blade, API, autenticação, validação, regras e persistência | `docker/Dockerfile`, `routes/` |
| `worker` | Mesma imagem PHP; `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | `docker-compose.yml` |
| `scheduler` | Mesma imagem PHP; `schedule:work`; enfileiramento a cada dez minutos com `withoutOverlapping` | `docker-compose.yml`, `app/Console/Kernel.php` |
| `postgres` | PostgreSQL 16.15; dados da aplicação e tokens/falhas de jobs; volume `postgres-data`; banco separado `horalis_test` para testes | Compose, `docker/postgres/criar-banco-testes.sql` |
| `redis` | Redis 7.2.16, cliente Predis; fila, cache/travas e sessões compartilhadas | Compose, `config/database.php`, `config/cache.php`, `config/session.php` |
| `s3` | Adobe S3Mock 4.7.0, emulador S3 local; bucket `horalis-anexos` criado na subida, porta 9090 | Compose e `.env.example` |

S3Mock é o componente atual de desenvolvimento. O Slack de 2021 fala em MinIO, que não é a imagem atual. Em produção o armazenamento S3 é relatado naquele rastro; a aplicação escolhe endpoint e credenciais pela configuração ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-temporaria.md)). Não há MailHog no Compose atual.

Dentro de `app`:

- Controllers do painel e views Blade recebem solicitações da equipe; controllers `Api/V1` devolvem JSON via `AgendamentoResource`.
- `IdentificarTenant` define `TenantContext` a partir do usuário autenticado. `BelongsToTenant` registra `TenantScope` e preenche `tenant_id` na criação quando há contexto ([ADR-012](adrs/ADR-012-schema-unico-com-tenant-id-e-escopo-global.md)).
- `App/Agenda/Disponibilidade` calcula horários e conflitos, considerando duração do serviço, agendamentos não cancelados, faixas semanais, bloqueios e feriados. O painel e a API o reutilizam; é um serviço interno.
- Models Eloquent representam agenda e cadastros. `Paciente` e `Agendamento` aplicam casts encrypted; `HashCpf` usa HMAC-SHA256 com `config('app.cpf_hash_key')` ([ADR-011](adrs/ADR-011-criptografia-de-campos-e-hash-do-cpf.md)).
- `ArmazenamentoAnexos` grava objetos S3 e emite URLs temporárias de dez minutos ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-temporaria.md)).
- `Agendamento::alterarStatus` salva e despacha `AgendamentoStatusAlterado` se o valor mudou. `RegistrarMudancaDeStatus` e `AvisarListaEspera` são listeners internos síncronos registrados no provider, sem `ShouldQueue` ([ADR-013](adrs/ADR-013-evento-interno-de-mudanca-de-status.md)).
- `FabricaDeCanais` monta `CanalComFallback` com WhatsApp e SMS. Este código é carregado pelo worker, que executa `EnviarLembreteAgendamento`; não se transforma em um serviço de rede separado ([ADR-005](adrs/ADR-005-abstracao-de-canais-e-sms-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-cloud-com-fallback-sms.md)).

## Fluxos de requisição e processamento

### Painel

1. Navegador acessa nginx por HTTP no Compose; nginx serve assets e encaminha PHP por FastCGI ao FPM.
2. O grupo web aplica sessão, cookies e CSRF; as rotas protegidas exigem `auth` e `tenant`.
3. `IdentificarTenant` busca a clínica de `user.tenant_id`; sem usuário retorna 401, sem clínica 403. O escopo Eloquent aplica o tenant aos models participantes.
4. O controller valida entrada, usa disponibilidade/models/armazenamento e responde Blade ou redirect. Não existe fronteira universal de serviços: controllers também consultam Eloquent diretamente.

### API do paciente

1. `POST /api/v1/auth/token` recebe `email`, `senha`, `clinica` e `dispositivo` opcional. Localiza a clínica pelo slug, define contexto, valida senha e cria token Sanctum, respondendo 201 com token e tipo Bearer; credenciais inválidas retornam 422 ([ADR-007](adrs/ADR-007-tokens-opacos-com-sanctum.md)).
2. Demais rotas exigem `auth:sanctum` antes de `tenant`. A clínica vem do paciente dono do token, não de `X-Clinica` ([ADR-012](adrs/ADR-012-schema-unico-com-tenant-id-e-escopo-global.md)).
3. A criação de agendamento usa transação e `lockForUpdate` no profissional; verifica conflitos e disponibilidade. Conflito retorna 409; horário fora da agenda, 422; criação, 201.
4. Reagendamento usa o mesmo POST com `reagendar_de`: consulta anterior do paciente, cria a nova e cancela a anterior na transação. A listagem é paginada em 20 itens. Cancelar retorna 204; agendamento de outro paciente não é encontrado.

Fontes: [auth](../app/Http/Controllers/Api/V1/AuthController.php), [agendamentos](../app/Http/Controllers/Api/V1/AgendamentoController.php), [horários](../app/Http/Controllers/Api/V1/HorarioController.php).

### Anexos

O upload autenticado é validado com máximo de 10 MiB e tipos PDF/JPG/JPEG/PNG/TXT. A aplicação grava objeto sob `tenants/<tenant>/agendamentos/<agendamento>/<uuid>.<ext>` e metadados no banco. O download em `GET /anexos/{id}` consulta o anexo sob o escopo da clínica e redireciona para URL S3 pré-assinada de dez minutos. O navegador lê o objeto diretamente do endpoint público configurado. No Compose, o cliente interno usa `s3:9090`, e URLs externas usam `localhost:9090`; esses valores pertencem a `.env.example`, não são regras gerais de produção.

Fontes: [controller](../app/Http/Controllers/AnexoController.php), [armazenamento](../app/Anexos/ArmazenamentoAnexos.php), [configuração](../config/filesystems.php).

### Lembretes e eventos

`scheduler` executa `lembretes:enfileirar` a cada dez minutos. O comando percorre tenants, calcula agora no fuso de cada clínica e seleciona agendamentos `agendado` ou `confirmado`, sem envio registrado, nas próximas 24 horas. Usa `Cache::add` por ID com validade de uma hora antes de despachar o job ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado.md)).

O worker busca o agendamento pelo ID, verifica se continua ativo e não enviado, resolve `CanalLembrete`, envia e grava `lembrete_enviado_em`. O job atual transporta **apenas `agendamentoId`**: não carrega `tenant_id` nem estabelece `TenantContext`, apesar do previsto na ata de 2022. Sem contexto, `TenantScope` não adiciona filtro; a consulta é global por ID. Registrar a diferença não prova que o isolamento planejado por job esteja implementado.

A cadeia tenta WhatsApp com consentimento e telefone; sem elegibilidade ou sob exceção tenta SMS. Cada chamada HTTP tem timeout de dez segundos. Se todos falharem, lança exceção para retry. No ambiente de exemplo, ambos usam driver `log`: não há chamada real aos provedores, mas o job marca envio após o retorno do canal ([ADR-014](adrs/ADR-014-whatsapp-cloud-com-fallback-sms.md)).

Configuração atual: job `timeout=30`, `tries=3`, `backoff=[30,120,300]`; worker `timeout=60`, `tries=3`; conexão Redis `retry_after=90`. A sequência e o número de tentativas limitam quais backoffs chegam a ser usados; não prometer quatro tentativas ou exatamente uma entrega. Fontes: [job](../app/Jobs/EnviarLembreteAgendamento.php), [comando](../app/Console/Commands/EnfileirarLembretes.php), [config](../config/queue.php).

Mudança de status dispara evento interno. Quando cancelado, `AvisarListaEspera` seleciona entradas compatíveis por clínica, dia e profissional, em ordem de entrada; grava `avisado_em` e escreve log. **Não envia WhatsApp, SMS nem e-mail** no HEAD. Não confundir o nome do listener com integração de entrega.

## Modelo de dados

| Entidade | Dados e relações relevantes |
| --- | --- |
| `tenants` | Nome, slug único e timezone; a coluna histórica `schema` foi removida em 2022. |
| `users` | Usuário da equipe ligado ao tenant; senha e papel (`admin`, `recepcao`, `profissional`). O campo papel não prova autorização por rota. |
| `pacientes` | Tenant, identificação, contato, consentimento WhatsApp, senha do app com cast hashed; CPF encrypted e `cpf_hash`; unicidade composta tenant/email. |
| `profissionais`, `servicos` | Ligados ao tenant; profissionais ativos; serviço define duração. |
| `disponibilidades`, `bloqueios` | Tenant, profissional, faixas por dia da semana; bloqueios por profissional ou clínica e período. |
| `agendamentos` | Tenant, paciente, profissional e serviço; início/fim, status, convênio, link de teleconsulta, notas encrypted, marcador do lembrete. |
| `anexos` | Tenant/agendamento; caminho do objeto, nome original, tipo e tamanho. Conteúdo fica no S3. |
| `lista_espera` | Tenant, paciente, profissional e serviço opcionais, dia desejado, observação e `avisado_em`. |
| `personal_access_tokens` | Tokens Sanctum associados polimorficamente ao paciente; não são JWT nem sessões Redis. |
| `failed_jobs`, `password_resets` | Suporte do framework; a existência de tabela não implica fluxo público habilitado. |

As migrations e models são as fontes: [migrations](../database/migrations), [models](../app/Models). As chaves estrangeiras de agenda referenciam IDs; não constituem por si uma restrição composta que imponha mesmo tenant entre todas as entidades. As sete tabelas migradas em 2022 receberam `tenant_id` **nullable**; `lista_espera` foi criada depois com tenant obrigatório. Não declarar isolamento físico ou obrigatoriedade universal que o DDL não impõe.

Estados de agendamento: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`. Cancelados não ocupam horário. `Tenant::agora()` usa CarbonImmutable no fuso cadastrado; timestamps de agenda são `dateTime` no DDL. Não inferir armazenamento universal em UTC.

## Interfaces públicas e dependências externas

| Interface | Acesso / dados principais |
| --- | --- |
| `GET /health` | Público; JSON estático `status: ok`, sem teste de banco/Redis/S3. |
| `GET/POST /login`, `POST /logout` | Login de equipe por sessão e logout autenticado. |
| `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status` | Painel autenticado por sessão e tenant. |
| `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes` | Cadastro/listagem/histórico; nome com `ILIKE` no Postgres e CPF por HMAC. |
| `/profissionais`, `/lista-espera` | Listagens do painel. |
| `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` | Upload e redirecionamento a URL temporária. |
| `POST /api/v1/auth/token` | Login por slug da clínica e credenciais do paciente. |
| `GET /api/v1/horarios` | Bearer; `profissional_id`, `servico_id`, `data`; lista horários futuros no dia. |
| `GET/POST /api/v1/agendamentos` | Bearer; listagem e criação/reagendamento do próprio paciente. |
| `DELETE /api/v1/agendamentos/{id}` | Bearer; cancelamento do próprio agendamento. |

Meta WhatsApp Cloud API recebe HTTPS/JSON com Bearer e template em pt_BR; Twilio recebe HTTPS/form com Basic Auth. O endpoint S3 é configurável e usa API S3/assinatura de URLs. Sentry recebe exceções quando DSN está configurado. SMTP e gateways de teleconsulta não são dependências de execução de lembretes no HEAD: há apenas link de teleconsulta no agendamento/mensagem, sem integração com serviço de vídeo.

Comandos operacionais existentes: `lembretes:enfileirar`, `relatorios:faltas {clinica} {--mes=}`, `pacientes:criptografar`. O relatório de faltas não está no scheduler. O entrypoint de `app` espera o Postgres e executa migrations e seed na subida; `worker` e `scheduler` aguardam healthcheck de `app`. O arquivo `/tmp/horalis-pronto` sinaliza inicialização, não saúde contínua de todas as dependências. O seed é invocado a cada inicialização do FPM pelo script, não só uma vez comprovadamente. Fontes: [entrypoint](../docker/entrypoint.sh), [console](../app/Console/Commands).

## Escalabilidade

Worker e scheduler são processos separados do HTTP ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado.md)). Anexos S3 e sessões Redis removem dependências de estado local que impediram duas instâncias ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-temporaria.md), [ADR-010](adrs/ADR-010-sessoes-compartilhadas-no-redis.md)). A topologia de duas instâncias/RDS/ElastiCache é evidência histórica de operação ([ADR-008](adrs/ADR-008-migracao-da-vps-para-aws.md)), mas o Compose atual tem uma instância de cada serviço e não demonstra autoscaling, réplicas, failover ou política de backups. O schema único evita migrations por clínica ([ADR-012](adrs/ADR-012-schema-unico-com-tenant-id-e-escopo-global.md)), mas não garante ausência de indisponibilidade durante DDL.

Concorrência: API usa lock transacional do profissional; painel consulta conflitos e depois cria sem o mesmo lock/transação. Não declarar serialização uniforme. Redis/Postgres/S3 e provedores externos continuam dependências compartilhadas. `withoutOverlapping` evita sobreposição do comando, mas não comprova execução exatamente uma vez com vários schedulers.

## Segurança

Sessão de equipe, cookies e CSRF no grupo web; autenticação Bearer Sanctum no app ([ADR-007](adrs/ADR-007-tokens-opacos-com-sanctum.md)). API aplica limite de 60 requisições/minuto por usuário identificado ou IP no rate limiter (`RouteServiceProvider`); não há fluxo público GraphQL. Senhas do paciente são hashed; login valida via `Hash::check`. Não há rota pública de administração de tokens demonstrada.

Isolamento depende de contexto e escopos da aplicação, com testes existentes em `tests/Feature/Tenancy` ([ADR-012](adrs/ADR-012-schema-unico-com-tenant-id-e-escopo-global.md)). Não usa RLS nem schema por clínica. CPF e notas são encrypted; busca por CPF usa chave HMAC separada ([ADR-011](adrs/ADR-011-criptografia-de-campos-e-hash-do-cpf.md)). Criptografia não impede que a própria aplicação com as chaves leia o conteúdo.

O download de anexo é autenticado e filtrado por tenant antes de gerar URL com prazo ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-temporaria.md)). Consentimento é condição de elegibilidade do canal WhatsApp ([ADR-014](adrs/ADR-014-whatsapp-cloud-com-fallback-sms.md)). Bucket privado/role limitada e criptografia S3 foram relatados no Slack de 2021; não há política de bucket/IAM de produção versionada que permita confirmar esses controles hoje. O Compose expõe HTTP local, não termina TLS; configuração de produção é `Needs Input`.

## Observabilidade

[Handler](../app/Exceptions/Handler.php) integra exceções não tratadas ao Sentry; [config/sentry.php](../config/sentry.php) configura DSN, ambiente, release e amostragem. No exemplo local o DSN é vazio e tracing é zero: integração presente não significa telemetria remota ativa.

Logs: `RegistrarMudancaDeStatus` registra agendamento, tenant, estado anterior/novo e usuário; fallback registra warnings por canal; driver log registra telefone e mensagem; lista de espera registra marcação. A configuração default é `stack` com `single`, há canal `daily` disponível, e `.env.example` seleciona `stderr`. Não afirmar rotação diária obrigatória a partir do commit antigo `abd9fdd`.

Falhas de job são configuradas em `failed_jobs`; `/health` só retorna JSON estático. O postmortem de 2022 prova uso de Sentry e reprocessamento de fila no incidente, mas suas ações propostas não provam alertas atuais implantados. Não há evidência de métricas, dashboards, tracing distribuído ativo ou monitoramento do S3 no HEAD.

## Riscos e questões abertas

Estes são achados desta análise, não decisões novas nem correções de código.

| Risco / limite | Evidência e implicação |
| --- | --- |
| Escopo permissivo sem tenant | `TenantScope::apply` não filtra sem contexto; SQL direto e consultas fora de request exigem cuidado. Job usa ID global e não define tenant, divergindo da ata. |
| Integridade de tenant parcial no DDL | `tenant_id` nullable nas tabelas migradas e FKs apenas por ID; filtros e validações sustentam parte importante do isolamento. |
| Estado do contexto em processos longos | `TenantContext` é singleton; há método limpar, mas middleware mostrado não o chama ao terminar. Não há evidência de Octane no projeto; segurança de reutilização futura do contexto é questão aberta. |
| Corrida no painel | Controller web faz consulta de conflito e insert sem o lock presente na API; o índice profissional/início não é exclusão de intervalos. |
| Duplicação de mensagem externa | Envio ao provedor e gravação de `lembrete_enviado_em` não são operação atômica. Cache de uma hora não é garantia de idempotência no provedor; incidente de 2024 relata repetição. |
| Observabilidade pode conter dados pessoais | Driver log grava telefone e mensagem; `Handler::$dontFlash` lista password, mas não os campos portugueses `senha`, `cpf` e `notas_clinicas`. É superfície a investigar, sem afirmar vazamento ocorrido. |
| Proteção por papel não demonstrada | Existem valores de papel no model, mas rotas inspecionadas usam auth/tenant e `AuthServiceProvider` não registra policies; não afirmar RBAC efetivo. |
| Chaves e recuperação | `.env.example` contém chaves fixas de desenvolvimento. Não há procedimento versionado de rotação, recuperação ou configuração de produção; `Needs Input`. |
| Lista de espera não comunica externamente | O listener só marca/loga; `avisado_em` não prova recebimento de mensagem. |
| Inicialização e disponibilidade | Healthcheck por arquivo e `/health` estático podem continuar positivos com dependência indisponível. Entrada do FPM roda migrate/seed; impacto de várias instâncias subindo juntas não está demonstrado. |
| Limites de fonte | IaC, políticas de bucket, pipeline atual, backups, SLOs, números de instâncias e contrato interno do mobile não constam do HEAD; `Needs Input`. |

## Diagramas e navegação

[C1 — contexto](c4/horalis-c1.puml), [C2 — containers](c4/horalis-c2.puml), [C3 — componentes de app](c4/horalis-c3.puml). A história e os motivos ficam no [índice de ADRs](adrs/README.md); este HLD descreve apenas o estado atual e distingue configuração local de relatos históricos de produção.
