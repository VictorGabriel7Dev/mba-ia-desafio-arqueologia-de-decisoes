# ADR-002: Isolamento multi-tenant por um schema PostgreSQL por clínica

## Metadados

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Juliana Prado
- **Evidências:**
  - Commits: `3b304c1` ("wip tenancy"), `7a4da6a` ("schema por clinica: migrations da clinica separadas e search_path no middleware"), `797ec44` (comando `tenants:migrate`)
  - Arquivos: `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"), `database/migrations/2019_05_06_140000_create_tenants_table.php` (coluna `schema`)
  - Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3)
- **Relações:**
  - **superseded by** [ADR-011](ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)

## Contexto

O sistema guardaria dados de saúde de pacientes, que a LGPD trata como dados sensíveis. No
kickoff, Helena trouxe a orientação do advogado da empresa (Dr. Otávio): como são dados sensíveis,
os dados de cada clínica deveriam ficar isolados uns dos outros "da forma mais forte que for
viável", para que um erro de programação não exponha pacientes de uma clínica para outra
(`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3).

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) no mesmo banco PostgreSQL, com as mesmas tabelas
   em cada schema (escolhida). A aplicação identifica a clínica pelo usuário logado e troca o
   `search_path` da conexão a cada requisição (`docs/ARQUITETURA.md`).
2. **Banco único com uma coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas
   (descartada). Descartada na ata pelo risco de vazamento: bastaria uma consulta sem o filtro
   para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não enxerga
   outra clínica (ata de kickoff, seção 3).

## Decisão

Isolar cada clínica em seu próprio schema PostgreSQL. O schema `public` guarda o que é comum
(tabela `tenants` com o nome do schema de cada clínica, e `users`); cada clínica tem um schema
`clinica_<slug>` com as tabelas do dia a dia. O middleware troca o `search_path` para
`clinica_<slug>, public`; as migrations da clínica ficam em `database/migrations/tenant` e rodam
em todos os schemas com `php artisan tenants:migrate`; `php artisan tenants:criar` cria o
registro, o schema e o usuário admin (`docs/ARQUITETURA.md`; commits `7a4da6a`, `797ec44`).

## Consequências

**Positivas**
- Separação física dos dados entre clínicas: um filtro esquecido numa consulta não alcança outra
  clínica. Atende a orientação jurídica de isolamento forte.

**Negativas**
- O tempo de migração cresce com o número de clínicas, porque o `tenants:migrate` percorre os
  schemas um a um. Esse custo estourou no incidente de 2022 (5h30 para 380 schemas) e levou à
  substituição desta decisão - ver `docs/postmortems/2022-04-12-deploy-travado.md` e
  [ADR-011](ADR-011-base-unificada-com-tenant-id-e-escopo-global.md).
- O deploy convive com um estado misto durante a migração (parte das clínicas no schema novo,
  parte no antigo).

## Nota de status

Esta decisão foi **substituída** em 2022 pela base unificada com `tenant_id` e escopo global
([ADR-011](ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)). O comando `tenants:migrate`
e a coluna `schema` da tabela `tenants` deixaram de existir (commit `827b1b7`); a pasta
`database/migrations/tenant` não existe mais no HEAD. Este ADR fica registrado como a decisão
original e seu porquê.
