# ADR-007: Autenticação da API com Laravel Sanctum (token por dispositivo), não JWT

## Metadados

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Evidências:**
  - Commits: `4381c6b` ("feat(api): instala sanctum"), `e75f608` ("feat(api): login do paciente por token")
  - Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
  - Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18)
- **Relações:**
  - **depends on** [ADR-006](ADR-006-api-rest-versionada-na-url.md)

## Contexto

A API do app do paciente ([ADR-006](ADR-006-api-rest-versionada-na-url.md)) precisava de
autenticação. Um requisito operacional pesou na escolha: é preciso conseguir revogar o acesso de
um paciente - ele perde o celular, ou a clínica o bloqueia - e derrubar o token na hora
(`contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

1. **JWT com `tymon/jwt-auth`** (descartada). Proposto por Beatriz ("que eu usava no meu emprego
   anterior"). Juliana apontou que "JWT stateless é chato de revogar": para derrubar um token
   seria preciso blacklist no cache ou token curto com refresh, e "aí a gente reinventa sessão em
   cima de JWT" (Rafael, 2021-02-17).
2. **Laravel Sanctum, token opaco guardado no banco** (escolhida). "Revogar é apagar a linha" e
   "é oficial do Laravel, menos uma dependência de terceiro" (Rafael e Beatriz, 2021-02-17).

## Decisão

Autenticar a API com Sanctum, emitindo um token opaco por dispositivo, persistido na tabela
`personal_access_tokens`. O login recebe o e-mail, a senha e o slug da clínica e cria o token
(`app/Http/Controllers/Api/V1/AuthController.php`); as rotas protegidas usam o guard
`auth:sanctum` (`routes/api.php`). Revogar um acesso é apagar a linha do token.

## Consequências

**Positivas**
- Revogação imediata e simples (apagar a linha), sem blacklist nem lógica de refresh.
- Uma dependência oficial do Laravel no lugar de uma biblioteca de terceiro para JWT.

**Negativas**
- Cada verificação de token consulta o banco (token com estado), diferente de um JWT autocontido.
- O token do paciente vive no schema/base da clínica, o que exigiu o app enviar o slug da clínica
  no login e no header para o middleware ajustar o contexto antes do Sanctum (slack 2021-02-18;
  hoje resolvido pelo `tenant_id` do token - ver
  [ADR-011](ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)).
