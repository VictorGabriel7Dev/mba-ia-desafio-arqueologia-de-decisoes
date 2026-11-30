# ADR-011: Base unificada em um schema com `tenant_id` e escopo global na aplicação

## Metadados

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Thiago Fonseca, Beatriz Nogueira
- **Evidências:**
  - Commits: `396964c` ("feat: escopo global de tenant nos models"), `e75b0d0` ("feat: middleware IdentificarTenant"), `08fab1a` ("feat: tabelas da clínica no schema public com tenant_id"), `f60eb60` ("chore: comando para copiar os dados dos schemas"), `827b1b7` ("refactor: remove schema por clínica"), `f61f605` ("test: isolamento entre clínicas")
  - Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
  - Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/geral.md` (2023-10-17)
- **Relações:**
  - **supersedes** [ADR-002](ADR-002-isolamento-multitenant-por-schema.md)
  - **depends on** [ADR-010](ADR-010-criptografia-de-campo-cpf-e-notas-clinicas.md)

## Contexto

No deploy de 2022-04-12, a release de convênio exigiu uma coluna nova em todos os schemas; o
`tenants:migrate` levou 5h30 para passar pelos 380 schemas, e clínicas ficaram com erro 500
enquanto seus schemas não eram migrados (`docs/postmortems/2022-04-12-deploy-travado.md`). A
reunião de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`) atacou os dois problemas de
fundo do modelo de schema por clínica ([ADR-002](ADR-002-isolamento-multitenant-por-schema.md)):
o tempo de migração cresce com o número de clínicas (380 à época, previsão de passar de 600) e o
deploy tem um estado misto (parte das clínicas no schema novo, parte no antigo).

## Opções consideradas

Da ata de 2022-05-20:

1. **Manter um schema por clínica, migrando em paralelo por schema** (descartada). Em teste, 8
   processos reduziriam de 5h30 para ~50 min, mas só reduz o tempo; não muda a natureza do
   problema. O tempo continua crescendo com o número de clínicas, o estado misto persiste e o
   paralelismo é limitado pela carga que o banco aguenta em horário de uso.
2. **Um banco por clínica** (descartada). Piora a migração (380 bancos, conexão separada para
   cada) e a gestão de conexões; o limite de conexões do RDS já era preocupação.
3. **Schema único com Row Level Security (RLS) do PostgreSQL** (descartada). Conflita com o pool
   de conexões - seria preciso setar e limpar uma variável de sessão com a clínica a cada
   request, e uma conexão reaproveitada poderia herdar a variável da anterior e enxergar dados de
   outra clínica (justo o que se quer evitar); além disso, ninguém do time dominava RLS.
4. **Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida). A migration
   passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter
   estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém.

## Decisão

Unificar as tabelas das clínicas no schema `public`, com uma coluna `tenant_id` em cada uma
(`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`). A trait
`BelongsToTenant` aplica um escopo global (`TenantScope`) que filtra por `tenant_id` e preenche o
campo na criação; o middleware `IdentificarTenant` resolve a clínica do usuário logado (ou do
token, na API) e guarda o tenant atual da requisição; os jobs carregam o `tenant_id`. O comando
`tenants:migrate` e a coluna `schema` deixam de existir (`827b1b7`,
`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`); volta a ser
`php artisan migrate`. Um comando copiou os dados de todos os schemas para o schema único,
preenchendo `tenant_id`, com verificação de contagem por tabela (`f60eb60`). A janela de migração
em produção ocorreu num sábado de junho de 2022, com contagens batendo (slack 2022-06-27).

**Condição:** a unificação só começou depois que a criptografia de campo pedida pela DPO estava em
produção ([ADR-010](ADR-010-criptografia-de-campo-cpf-e-notas-clinicas.md)), porque a separação
física dos dados deixaria de existir.

## Divergência entre fontes sobre o motivo

Há divergência registrada sobre **por que** a base foi unificada:

- **Helena** (CEO), em `contexto/slack/geral.md`, 2023-10-17, ao montar a apresentação do
  conselho: *"a unificação do banco foi pra economizar no RDS"*.
- A **ata de 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`) registra o oposto como
  decisão: a economia de RDS foi um *"efeito colateral bem-vindo"* citado por Thiago, mas
  **"Não foi motivo da escolha"**; Rafael pediu explicitamente *"para não vender a mudança
  internamente como economia, porque o motivo é o deploy"*.

**Fonte adotada:** a ata de 2022-05-20. Ela é o registro contemporâneo e primário da reunião em
que a decisão foi tomada, com os responsáveis e os motivos escritos no momento; a fala da Helena é
uma recordação posterior (2023), numa conversa de preparação de apresentação comercial, um ano e
meio depois. O motivo da decisão é, portanto, **resolver o deploy/tempo de migração**; a economia
de RDS foi consequência, não causa.

## Consequências

**Positivas**
- A migration roda uma vez, independentemente do número de clínicas; o deploy deixa de ter estado
  misto. Resolve a causa raiz do incidente de 12/04/2022.
- Menos conexões e metadados no banco (efeito colateral; ver divergência acima).

**Negativas**
- A separação física deixou de existir: uma consulta que fuja do escopo global (SQL cru,
  `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação adotada: testes
  de isolamento entre clínicas na suíte (`f61f605`) e revisão obrigatória de qualquer
  `withoutGlobalScopes` ou `DB::table` (ata, "Riscos discutidos").
- O peso dos dados sensíveis em texto claro aumenta; mitigado pela criptografia de campo
  ([ADR-010](ADR-010-criptografia-de-campo-cpf-e-notas-clinicas.md)), que foi condição da mudança.
