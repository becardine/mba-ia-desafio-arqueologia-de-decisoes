# Horalis — arqueologia de decisões com IA

Entrega do desafio **Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA**. O objetivo foi reconstruir decisões históricas sem inventar motivação e produzir um retrato verificável do sistema atual.

O trabalho foi produzido com assistência do **Codex**, nesta sessão, em 02/12/2026. Não se atribui ao aluno uma revisão manual que não foi registrada na conversa. A validação descrita abaixo foi executada pelo agente com ferramentas locais; a avaliação acadêmica e a revisão de conteúdo pelo responsável pela entrega continuam distintas desses checks.

## Como navegar

1. [Índice de ADRs](docs/adrs/README.md): linha do tempo, 14 decisões, quatro relações entre pares, lacunas e candidatos descartados pelos 3 Es.
2. ADRs históricas: comece pela escolha inicial do monólito; siga cronologicamente. As decisões substituídas estão preservadas com status `Superseded`. Metadados e links registram substituição, emenda e dependência.
3. [HLD atual](docs/HLD.md): arquitetura, containers, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e riscos, conferidos no código.
4. [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml) e [C3](docs/c4/horalis-c3.puml): contexto, containers e componentes do container `app`, em PlantUML com a biblioteca C4.

O [enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md) está preservado no repositório base. Este README foi substituído apenas para narrar o processo, conforme solicitado.

## Ferramentas e papel de cada uma

| Ferramenta | Papel real no trabalho |
| --- | --- |
| Codex | Leitura assistida, seleção de candidatos, confronto de fontes, redação das ADRs/HLD/C4 e autorrevisão. Foi a única ferramenta de IA usada nesta execução. |
| Skills de fluxo, brainstorming, planejamento, diagnóstico e verificação | Instruções de trabalho consultadas pelo Codex para organizar a tarefa e checar resultados; não constituem outra IA nem evidência histórica da Horalis. |
| Git | Histórico completo, datas, diffs, existência dos commits e dos arquivos removidos, ancestralidade e limite das alterações. |
| PowerShell e Python | Leitura e geração dos documentos; verificações pontuais de numeração, metadados, seções, datas, links, hashes e relações. Os scripts auxiliares ficaram na pasta temporária, fora da entrega. |
| PlantUML oficial / Java | Compilação dos três níveis com C4 da biblioteca distribuída no JAR. |
| Conector GitHub | Conferência de que o fork existente é público e usa `main`. |

Não foram usados os plugins de ADR/C4 do professor, Claude Code, um segundo modelo ou agentes paralelos. Não foi necessário instalar dependências PHP nem subir o aplicativo: o enunciado não exige execução da aplicação e a entrega não muda código.

## Organização da investigação

A pasta indicada já continha o fork `becardine/mba-ia-desafio-arqueologia-de-decisoes`, com remotes `origin` e `upstream`, branch `main` e clone não raso. O HEAD inicial era `683762ff17c93179b597bb06c703a80d82d82d06`; ele é o ponto de comparação de todas as restrições.

1. **Fontes e seus limites.** Comecei por `contexto/LEIA-ME.md`, que avisa sobre material perdido e relatos de memória. Li o enunciado anexado e conferi atas, e-mail da DPO, os dois canais Slack, arquitetura de 2019 e postmortem de 2022. A data de export de 2026 não foi usada como data de decisão.
2. **Histórico.** Listei commits de 2019–2025, confrontei os candidatos com seus diffs e distingui discussão, implementação, correção posterior e descarte de experimento. Caminhos removidos foram ligados a commits onde existiam, em vez de apresentados como arquivos atuais.
3. **Decisões.** Redigi 14 ADRs MADR, cada uma com contexto, opções, decisão, consequências positivas/negativas e evidências. Separar REST de autenticação, assim como anexos de sessões, evitou juntar decisões distintas porque ocorreram na mesma conversa. A fila substitui o envio síncrono; o schema único substitui schemas por clínica e depende da criptografia; WhatsApp emenda os canais de 2020.
4. **Estado atual.** Li Compose, Dockerfile, entrypoint, configurações, rotas, middleware, models, serviço de disponibilidade, anexos, job, comandos, canais, eventos e listeners. Só então descrevi o HEAD no HLD e nos C4. Infraestrutura relatada no passado foi identificada como relato histórico, sem inventar IaC ou deploy atual.
5. **Verificação.** Compilei C1 assim que ele foi escrito, corrigi o erro encontrado, depois rodei o mesmo `-checkonly` para os três níveis. Também conferi hashes, caminhos atuais/históricos, links, cronologia, reciprocidade e correspondência entre metadados e Mermaid. A revisão final verificou que só os caminhos permitidos mudaram.

A reconstrução não tenta provar que uma escolha foi boa. Onde o código mostra um mecanismo sem explicar sua adoção, o motivo fica `Needs Input`. Exemplos centrais: razão da migração para AWS e motivo da introdução de eventos de status. As consequências observadas posteriormente foram identificadas como posteriores, sem atribuí-las retroativamente à intenção original.

## Prompts escritos ou adaptados

Estas instruções foram formuladas para orientar e tornar reproduzível o trabalho do Codex. Não são transcrições de mensagens enviadas a um segundo serviço de IA.

```text
Reconstrua as decisões da Horalis a partir do histórico completo e dos rastros.
Para cada candidato, separe: mudança comprovada, data sustentada, motivo explícito,
alternativas registradas e lacunas. Exija commit e arquivo por ADR. Não use o
conhecimento geral de arquitetura para completar o porquê. Marque Needs Input.
Aplique os 3 Es antes de transformar correções, tuning ou experimentos em ADR.
```

```text
Confronte o rascunho do HLD com o HEAD, começando pelo docker-compose.yml,
rotas, configuração, middleware e implementações concretas. Para cada afirmação,
procure o ponto que a comprova. Não transforme o documento de 2019 nem uma ata
em prova de implementação atual. Distinga ambiente local de produção relatada.
Confira especialmente tenant no job, mocks S3, canais de lembrete e listeners.
```

```text
Revise datas e relações das ADRs. A data precisa coincidir com um commit ou
rastro citado. Substituição e emenda devem aparecer nos dois registros;
a decisão substituída precisa estar Superseded. Compare todos os pares com
o Mermaid e confira cada hash com git cat-file e cada caminho com git log main.
Compilar PlantUML é obrigatório; não aceite o diagrama só porque parece válido.
```

## Erros concretos da IA identificados e corrigidos

O agente encontrou e corrigiu os próprios erros durante a execução. Não foi registrado feedback humano apontando esses erros, portanto não o inventamos.

### 1. Sintaxe de nota inventada no C4

O primeiro rascunho dos três arquivos usava `Note(bottom of ..., "...")`, como se essa fosse uma macro disponível. `java -jar plantuml.jar -checkonly` retornou código 1. A análise pela entrada padrão com `-syntax` apontou `ERROR`, linha 19 do C1, `Syntax Error? (Assumed diagram type: component)`. Foi uma geração incorreta da IA, não erro do sistema legado.

**Correção:** substituir a construção por `note as Limites ... end note`, sintaxe reconhecida pelo PlantUML, e repetir `-checkonly` sobre os três arquivos. O comando final retornou código 0. A evidência é a falha e a recompilação nesta execução; não existe commit histórico da Horalis que pudesse comprová-la.

### 2. Comando Git executado sem acesso adequado ao projeto-alvo

O agente tentou `git status --short` no projeto novo usando o sandbox liberado para o projeto anterior. O resultado inicial foi `fatal: this operation must be run in a work tree`; a tentativa com `--work-tree=.` mostrou `fatal: cannot come back to cwd: Permission denied`. Concluir daí que o clone era bare ou recriar o repositório seria errado: `.git/config` trazia `bare = false`, e log/remotes já estavam disponíveis.

**Correção:** executar a verificação com acesso ampliado ao caminho que o usuário havia indicado, sem mudar a configuração Git e sem refazer o clone. `git status --short` então retornou vazio e `git rev-parse --show-toplevel` confirmou a raiz correta. Essa falha de uso das ferramentas reforçou a distinção entre limitação do ambiente do agente e problema do repositório.

## Armadilhas das fontes neutralizadas

Além dos erros de execução acima, o confronto impediu que afirmações convincentes fossem aceitas sem prova:

- **Economia como razão da unificação:** o Slack de 17/10/2023 sugere isso; a ata contemporânea de 20/05/2022 diz expressamente que não foi o motivo. A ADR da unificação preserva as duas versões e prioriza a deliberação contemporânea, corroborada pelo postmortem.
- **Planejado como implementado:** a ata prevê `tenant_id` no payload do job; o HEAD recebe só `agendamentoId`. O Slack chama o armazenamento local de MinIO em 2021, enquanto o Compose atual usa S3Mock. Essas diferenças aparecem no HLD.
- **Nome como comportamento:** `AvisarListaEspera` marca e registra log; não chama canal de envio. `GET /health` retorna JSON estático; não verifica todas as dependências.
- **Arquitetura antiga como contexto atual:** GraphQL, microsserviço de agenda, anexos locais, sessões em arquivo e envio síncrono por e-mail não foram promovidos a componentes atuais.

## Verificações executadas e reprodução

As verificações estruturais confirmaram 14 ADRs numeradas sem buracos e em ordem de data, status/seções, 41 hashes de evidência, 40 caminhos atuais ou históricos, links locais existentes e quatro pares coerentes de relações. A checagem de datas usa o dia do commit ou do rastro citado; a interpretação da janela de cada decisão permanece documentada na ADR, não é deduzida só por expressão regular.

Com histórico completo e a branch `main`:

```sh
git rev-parse --is-shallow-repository
# false
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main
# código 0
git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
# nenhuma saída
git cat-file -e <hash-citado>^{commit}
git log main --oneline -- <caminho-citado>
```

Baixe `plantuml.jar` das [releases oficiais](https://github.com/plantuml/plantuml/releases) e, na raiz, execute:

```sh
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
# código 0 nos três níveis; não requer includes remotos
```

O JAR e arquivos temporários não foram adicionados ao fork. A aplicação e sua suíte não foram executadas, pois não houve mudança funcional. O check estrutural não substitui julgamento sobre cobertura semântica: a lista interna do avaliador não é pública. Não se afirma aprovação pelo avaliador.

Todas as alterações da entrega ficam em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e neste README. Código, configuração, testes, rastros e histórico-base são preservados.
