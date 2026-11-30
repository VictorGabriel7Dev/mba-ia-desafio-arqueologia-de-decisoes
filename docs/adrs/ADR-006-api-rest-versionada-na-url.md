# ADR-006: API REST versionada na URL (`/api/v1`) para o app do paciente

## Metadados

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Beatriz Nogueira, Rafael Lima (CTO), Marcos Teixeira
- **Evidências:**
  - Commits: `c1f87bc` ("feat(api): horários livres do profissional"), `5d1b376` ("feat(api): agendamentos do paciente"), `b267361` ("feat(api): cancelamento pelo app")
  - Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`
  - Rastros: `contexto/slack/arquitetura.md` (2021-02-17)
- **Relações:** -

## Contexto

Em fevereiro de 2021 fechou-se o escopo da primeira versão do app do paciente (ver horários
livres, marcar, ver os agendamentos e cancelar). Até então tudo era Blade; o app precisaria de
uma API. Um detalhe importante: app de loja não dá para forçar atualização, e há paciente que
fica meses com a versão velha instalada - logo, não se pode quebrar o contrato
(`contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

1. **Versão na URL (`/api/v1/...`)** (escolhida). "É mais fácil de enxergar no log e de rotear, e
   no app é só a base url" (Beatriz, 2021-02-17). Se mudar muito, vira `/api/v2` e a `v1` continua
   viva até o pessoal atualizar.
2. **Versão no header** (descartada). Marcos levantou que "versão no header não seria mais
   correto?"; Beatriz respondeu que até seria, "mas na URL é mais fácil de enxergar no log e de
   rotear". Rafael fechou: "vai de URL. Simples" (slack 2021-02-17).

## Decisão

Expor o app do paciente por uma API REST servida pelo mesmo monólito, com a versão no caminho:
`routes/api.php` agrupa tudo sob `prefix('v1')`, e os controllers vivem em
`app/Http/Controllers/Api/V1/`. A regra é não quebrar o contrato da `v1`; uma mudança incompatível
viraria `/api/v2` convivendo com a `v1`.

## Consequências

**Positivas**
- Contrato estável e fácil de rotear e observar no log. Em 2023, "o app 3.0 continua usando
  `/api/v1`, não precisou de v2" (slack 2023-08-01): nenhuma quebra de contrato em dois anos.
- A API mora no mesmo monólito ([ADR-001](ADR-001-monolito-laravel-blade.md)), sem um novo serviço
  para operar.

**Negativas**
- Versionar pela URL obriga a manter rotas e controllers paralelos quando (e se) surgir a `v2`.
- A API carrega o mesmo ciclo de vida e deploy do painel, sem isolamento entre os dois públicos.
