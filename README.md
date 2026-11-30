# Horalis - Arqueologia de Decisões

Reconstrução das decisões arquiteturais do Horalis (SaaS de agendamento para clínicas, monólito
Laravel/PHP no ar desde 2019) a partir do código, do histórico do git e de rastros incompletos
(atas, e-mails, Slack). Este README conta **como o trabalho foi conduzido com IA**; o enunciado
original do desafio está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Onde está cada parte (e ordem de leitura sugerida)

1. **[`docs/adrs/README.md`](docs/adrs/README.md)** - índice das ADRs: lista, linha do tempo, grafo
   de relações (Mermaid) e os candidatos que **não** viraram ADR (regra dos 3 Es). Comece por aqui.
2. **[`docs/adrs/ADR-001...ADR-012`](docs/adrs/)** - as 12 ADRs, em formato MADR, em ordem
   cronológica da decisão.
3. **[`docs/HLD.md`](docs/HLD.md)** - retrato do sistema **como ele está hoje** (HEAD), com os
   links para as ADRs vigentes.
4. **[`docs/c4/`](docs/c4/)** - diagramas C4 (PlantUML) dos níveis 1, 2 e 3 do sistema atual.

As fontes continuam onde estavam: `contexto/` (atas, e-mails, Slack), `docs/ARQUITETURA.md`
(documento de 2019, hoje desatualizado) e `docs/postmortems/`.

## Ferramentas de IA e o papel de cada uma

- **Claude Code (Claude Opus)** - ferramenta principal. Papel: agente com acesso ao terminal, para
  rodar `git log`/`git show`, ler o código do HEAD, cruzar commits com os rastros, redigir as ADRs,
  o HLD e os diagramas, e rodar o `-checkonly` do PlantUML. Todo "porquê" que a IA propôs foi
  conferido contra uma fonte antes de entrar.
- **Geradores de ADR e de C4 do marketplace do curso** (prompts do
  [claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)) - usados como **ponto de
  partida de formato**, adaptados. O gerador de ADR, em português, traduzia os status e a marcação
  *Needs Input*, usava outro formato de data e não citava commits; foi normalizado para os status
  do curso em inglês (Accepted/Superseded/...), data `AAAA-MM-DD` e citação obrigatória de commit +
  arquivo. O gerador de C4 parte de um FDD, que este repositório não tem; no lugar do FDD entreguei
  a ele o HLD e a leitura direta do `docker-compose.yml` e do código.
- **PlantUML (CLI, `plantuml.jar`) + Java** - não é IA, mas foi o verificador de fato dos diagramas:
  `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` rodado a cada alteração.

## Como organizei a investigação

Ordem das fontes, da mais factual para a mais interpretável:

1. **Código no HEAD** - o que o sistema **é** hoje: `routes/`, `app/`, `config/`, `database/
   migrations/`, `docker-compose.yml`. Base para o HLD e o C4.
2. **Histórico do git** (`git log --all --date=short`, `git log --oneline -- <arquivo>`,
   `git show <hash>`) - **o que mudou e quando**. Cada decisão candidata ganhou o commit que a
   prova.
3. **Rastros** (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`) - **o porquê**. Para cada
   candidata, cruzei o commit com o rastro que explica o motivo e as alternativas.
4. **Cruzamento final** - decidi o que vira ADR (3 Es), o que é descarte, onde falta fonte
   (*Needs Input*) e onde as fontes divergem.

Só depois escrevi, nesta ordem: ADRs → índice → HLD → C4 → este README.

## Prompts que escrevi/adaptei

Prompt de extração de decisões candidatas (cruzando git com rastros), executado com o agente no
terminal:

```
Para cada decisão arquitetural candidata do Horalis:
1. localize no `git log` o(s) commit(s) que a implementam e cite o hash curto;
2. aponte o arquivo no HEAD que prova o estado resultante;
3. encontre nos rastros (contexto/, docs/ARQUITETURA.md, docs/postmortems/) a passagem
   que explica o PORQUE e as alternativas, citando arquivo e data;
4. se o porquê ou as alternativas NAO estiverem nos rastros, marque "Needs Input" e diga
   exatamente o que falta - NAO invente motivo;
5. se duas fontes discordarem do motivo, registre as duas e diga qual eu devo adotar e por quê.
Saída: uma tabela (decisão | hash | arquivo | rastro | data | lacunas).
```

Prompt de redação de uma ADR no formato exigido (adaptado do gerador do curso):

```
Escreva a ADR-NNN em MADR, em português, com:
- metadados: Status em INGLES (Proposed/Accepted/Rejected/Deprecated/Superseded), Data AAAA-MM-DD
  (a data da DECISÃO, igual à de um commit ou rastro citado), Decisores, Evidências (>=1 hash e
  >=1 caminho), Relações (supersedes/superseded by/depends on/relates to, com link);
- seções: Contexto, Opções consideradas, Decisão, Consequências (positivas e negativas);
- use SOMENTE o que está nas fontes; o resto é "Needs Input". Não registre decisão nova nem opinião.
Valide no fim: todo hash existe (git cat-file -e) e todo caminho existe no HEAD ou na main.
```

## Dois erros concretos da IA que peguei (e a correção)

**1. A IA tratou a arquitetura de 2019 como se fosse a atual.** Ao ler `docs/ARQUITETURA.md`
(escrito pelo CTO em 2019, com tom autoritativo), o primeiro rascunho do HLD afirmava "um schema
PostgreSQL por clínica", "anexos no disco local (storage/app/anexos (disco local)), download pelo Laravel" e
"lembrete por e-mail síncrono". **Evidência que denunciou o erro:** o próprio histórico e o HEAD -
`git show 827b1b7` ("remove schema por clínica") e a migration
`2022_06_28_113000_remove_schema_from_tenants_table.php`; `config/database.php` com `search_path`
só `public` e a inexistência da pasta `database/migrations/tenant`; `app/Anexos/ArmazenamentoAnexos.php`
gravando no disco `s3` com `temporaryUrl` (commit `1eec607`); e `config/lembretes.php` com
`'canais' => ['whatsapp', 'sms']`, sem e-mail (commit `5b4aca3`). **Correção:** o HLD passou a
retratar o HEAD (base unificada com `tenant_id`, anexos no S3, WhatsApp/SMS) e o
`docs/ARQUITETURA.md` ficou marcado como fonte histórica desatualizada; as decisões que o tornaram
obsoleto viraram [ADR-011](docs/adrs/ADR-011-base-unificada-com-tenant-id-e-escopo-global.md),
[ADR-009](docs/adrs/ADR-009-anexos-no-s3-com-url-pre-assinada.md) e
[ADR-012](docs/adrs/ADR-012-whatsapp-como-canal-principal-com-fallback-sms.md).

**2. A IA inventou um motivo plausível para a unificação do banco ("economizar no RDS").** Esse
motivo soa razoável e até aparece em uma fonte: Helena, no Slack de 2023-10-17, diz "a unificação
do banco foi pra economizar no RDS". **Evidência que denunciou o erro:** a ata da própria reunião
de decisão (`contexto/atas/2022-05-20-reuniao-tenancy.md`) registra o contrário - a economia de
RDS foi "efeito colateral bem-vindo", **"Não foi motivo da escolha"**, e Rafael pediu "para não
vender a mudança como economia, porque o motivo é o deploy". **Correção:** a divergência foi
registrada em [ADR-011](docs/adrs/ADR-011-base-unificada-com-tenant-id-e-escopo-global.md),
adotando a ata (registro contemporâneo e primário da decisão) sobre a recordação posterior; o
motivo da ADR é o deploy/tempo de migração, não o custo.

> Um terceiro ponto recorrente: sempre que a IA afirmava o porquê de uma decisão, perguntei de onde
> saiu. Quando a resposta não tinha fonte (por exemplo, por que a migração foi para a AWS e não
> outro provedor), virou *Needs Input* na ADR, em vez de um texto convincente sem prova
> ([ADR-008](docs/adrs/ADR-008-infra-aws-multiplas-instancias-atras-de-lb.md)).

## Conferência (o que não tem prova não conta)

Antes de finalizar, cada hash citado foi verificado com `git cat-file -e` e cada caminho com
`git log main --oneline -- <caminho>` (ou presença no HEAD); os três diagramas passam no
`java -jar plantuml.jar -checkonly "docs/c4/*.puml"` (saída 0); e `git diff --stat <base> main`
fora de `docs/adrs`, `docs/HLD.md`, `docs/c4` e `README.md` não lista nenhum arquivo.
