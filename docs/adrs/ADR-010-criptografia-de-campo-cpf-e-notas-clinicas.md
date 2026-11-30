# ADR-010: Criptografia de campo para CPF e notas clínicas, com hash para busca por CPF

## Metadados

- **Status:** Accepted
- **Data:** 2022-05-03
- **Decisores:** Paula Mendes (DPO, consultoria externa), Rafael Lima (CTO), Juliana Prado
- **Evidências:**
  - Commits: `1be1d22` ("feat: criptografia de cpf e notas clínicas"), `98ff77d` ("feat: busca de paciente por cpf com hash"), `1896d92` ("chore: comando para criptografar dados existentes")
  - Arquivos: `app/Models/Paciente.php` (cast `encrypted` em `cpf` + geração de `cpf_hash`), `app/Models/Agendamento.php` (cast `encrypted` em `notas_clinicas`), `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
  - Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração")
- **Relações:** -

## Contexto

Com o time avaliando unificar a base das clínicas (ver
[ADR-011](ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)), a DPO foi consultada. No
e-mail de 2022-05-03 (`contexto/emails/2022-05-03-dpo-criptografia.md`), Paula Mendes registrou:
ao deixar de separar cada clínica em seu espaço, perde-se o nível de proteção que "vinha de graça"
pela separação; portanto CPF e notas clínicas (dado de saúde, sensível) precisam ser gravados já
criptografados pela aplicação, campo a campo. A busca por CPF, usada o tempo todo pela recepção,
precisa continuar funcionando.

## Opções consideradas

1. **Confiar na criptografia de disco (em repouso) do banco gerenciado** (descartada pela DPO).
   "A criptografia em repouso do banco gerenciado não basta": protege contra roubo de disco ou
   backup, mas não contra acesso pela aplicação nem contra uma consulta mal escrita que traga
   registros de outra clínica (e-mail da DPO, item 2).
2. **Criptografia de campo na aplicação + hash com chave para a busca** (escolhida). CPF e notas
   clínicas criptografados campo a campo; ao lado do CPF, uma "impressão digital" - um hash com
   chave secreta (HMAC) que sempre dá o mesmo resultado para o mesmo CPF mas não permite voltar ao
   número - para a busca. A chave do hash fica separada do banco, como a chave de criptografia
   (e-mail da DPO, itens 1 e 3).

## Decisão

Gravar `cpf` (em `pacientes`) e `notas_clinicas` (em `agendamentos`) com o cast `encrypted` do
Laravel, e manter uma coluna `cpf_hash` (HMAC-SHA256 com chave própria, `app/Criptografia/HashCpf.php`)
preenchida na gravação do paciente (`app/Models/Paciente.php`), usada pela busca por CPF. Os dados
existentes foram convertidos por um comando (`app/Console/Commands/CriptografarDadosPacientes.php`,
commit `1896d92`). Os casts e o `cpf_hash` entraram em produção a partir de 2022-05-17
(`contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração").

## Consequências

**Positivas**
- Quem olha a tabela vê texto embaralhado; só a aplicação, com a chave, lê o CPF e as notas.
- A busca por CPF continua funcionando via `cpf_hash`, sem expor o número.

**Negativas**
- Os campos criptografados não são pesquisáveis nem indexáveis diretamente (apenas o `cpf_hash`).
- Passa a existir uma chave de hash (`CPF_HASH_KEY`) que precisa ser guardada fora do banco e
  nunca rotacionada sem reprocessar os hashes.
- Esta decisão foi a **condição** acordada para a unificação da base
  ([ADR-011](ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)), que só poderia começar
  depois dela em produção.
