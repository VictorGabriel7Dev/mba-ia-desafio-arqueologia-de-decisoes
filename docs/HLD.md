# HLD - Horalis (estado atual, HEAD)

Retrato do Horalis como ele está hoje no HEAD do repositório, conferido no código. Decisões
históricas que explicam cada escolha estão nas [ADRs](adrs/README.md); este documento descreve o
**que existe agora**, não como chegou aqui. Os diagramas C4 correspondentes estão em
[`c4/`](c4/).

> Nota: o `docs/ARQUITETURA.md` (2019) está desatualizado em pontos centrais (schema por clínica,
> anexos em disco local, lembrete por e-mail). O retrato vigente é este HLD.

## 1. Objetivo técnico

Oferecer um SaaS de agendamento para clínicas, multi-inquilino, com:

- um **painel web** (renderizado no servidor) para a equipe da clínica (recepção, profissional,
  admin) gerenciar agenda, pacientes, anexos e lista de espera;
- uma **API REST** (`/api/v1`) consumida pelo app mobile do paciente (marcar, remarcar, cancelar e
  consultar agendamentos; o app não faz parte deste repositório);
- **lembretes automáticos** de consulta, hoje por WhatsApp (principal) com SMS de fallback.

Isolamento de dados entre clínicas e proteção de dados sensíveis (LGPD) são requisitos
transversais.

## 2. Arquitetura geral

Monólito Laravel ([ADR-001](adrs/ADR-001-monolito-laravel-blade.md)) empacotado em contêineres e
operado em nuvem (AWS) com múltiplas instâncias da aplicação atrás de um load balancer
([ADR-008](adrs/ADR-008-infra-aws-multiplas-instancias-atras-de-lb.md)). A mesma base de código
serve o painel (Blade) e a API (`/api/v1`), e também roda o worker de filas e o scheduler como
processos separados.

Containers de hoje (ver [`c4/horalis-c2.puml`](c4/horalis-c2.puml) e `docker-compose.yml`):

- **Nginx** - servidor web e proxy reverso; serve `public/` e encaminha para a aplicação.
- **Aplicação** (PHP 8.2 / Laravel 10, PHP-FPM) - painel + API; stateless, replicável.
- **Worker** - `php artisan queue:work redis --queue=notificacoes,default`; envia os lembretes
  ([ADR-003](adrs/ADR-003-fila-assincrona-redis-para-lembretes.md)).
- **Scheduler** - `php artisan schedule:work`; dispara `lembretes:enfileirar` a cada 10 minutos.
- **PostgreSQL 16** (RDS em produção) - banco único com `tenant_id`
  ([ADR-011](adrs/ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)).
- **Redis 7** (ElastiCache em produção) - fila de jobs, cache e sessões do painel.
- **Object storage / S3** (AWS S3 em produção; `adobe/s3mock` no dev) - arquivos de anexos
  ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-pre-assinada.md)).

A aplicação é **stateless**: sessão e cache no Redis e anexos no S3, para que qualquer instância
atenda qualquer requisição atrás do balanceador.

## 3. Componentes

Dentro da aplicação (ver [`c4/horalis-c3.puml`](c4/horalis-c3.puml)):

- **Painel web** - controllers HTTP + views Blade (`app/Http/Controllers/*`, `resources/views/`):
  agenda, agendamentos, pacientes, profissionais, lista de espera, anexos e login.
- **API v1** - `app/Http/Controllers/Api/V1/` (auth por token, horários livres, agendamentos).
- **Tenancy** - middleware `IdentificarTenant`, `TenantContext`, trait `BelongsToTenant` e
  `TenantScope` (escopo global por `tenant_id`).
- **Autenticação** - sessão (painel) e Sanctum, token opaco por dispositivo, para a API
  ([ADR-007](adrs/ADR-007-autenticacao-da-api-com-sanctum.md)).
- **Disponibilidade** - `app/Agenda/Disponibilidade.php`: horários livres e conflitos.
- **Armazenamento de anexos** - `app/Anexos/ArmazenamentoAnexos.php`: grava no S3 e gera URL
  pré-assinada temporária.
- **Criptografia** - casts `encrypted` + `app/Criptografia/HashCpf.php`
  ([ADR-010](adrs/ADR-010-criptografia-de-campo-cpf-e-notas-clinicas.md)).
- **Eventos/listeners** - `AgendamentoStatusAlterado` → registra no log e avisa a lista de espera.
- **Lembretes** - comando `EnfileirarLembretes`, job `EnviarLembreteAgendamento` e os canais
  (`CanalLembrete`, `FabricaDeCanais`, `CanalComFallback`, `WhatsAppCloud`, `SmsTwilio`)
  ([ADR-004](adrs/ADR-004-interface-de-canal-de-lembrete.md),
  [ADR-005](adrs/ADR-005-sms-via-twilio-como-canal-adicional.md),
  [ADR-012](adrs/ADR-012-whatsapp-como-canal-principal-com-fallback-sms.md)).
- **Modelos** - Eloquent: `Tenant`, `User`, `Paciente`, `Profissional`, `Servico`,
  `Disponibilidade`, `Bloqueio`, `Agendamento`, `Anexo`, `ListaEspera`.

## 4. Fluxo de requisição

**Painel (equipe da clínica).** Navegador → Nginx → PHP-FPM (Laravel). O grupo de rotas `web`
exige `auth` + `tenant`: `IdentificarTenant` resolve a clínica pelo usuário logado e fixa o
`TenantContext`; o escopo global passa a filtrar toda consulta Eloquent por `tenant_id`. A
resposta é uma view Blade. A sessão fica no Redis.

**API (app do paciente).** App → Nginx → Laravel, sob `prefix('v1')`. `POST /api/v1/auth/token`
recebe e-mail, senha e o slug da clínica e devolve um token Sanctum. As demais rotas exigem
`auth:sanctum` + `tenant`; o tenant vem do `tenant_id` do paciente dono do token. Respostas em
JSON (`AgendamentoResource`).

**Lembretes (assíncrono).** Scheduler executa `lembretes:enfileirar` a cada 10 min
(`withoutOverlapping`): para cada clínica, calcula "agora" no fuso da clínica, seleciona os
agendamentos ativos das próximas 24h sem lembrete, e despacha um `EnviarLembreteAgendamento` por
agendamento na fila `notificacoes`, com trava anti-duplicação no cache (`Cache::add`). O worker
consome o job, resolve o canal (WhatsApp → fallback SMS) conforme o opt-in do paciente, envia e
grava `lembrete_enviado_em`.

**Anexos.** Upload (`POST /agendamentos/{id}/anexos`) grava no S3 por `tenant`/agendamento e
registra metadados no banco. Download (`GET /anexos/{id}`) redireciona para uma URL pré-assinada do
S3, válida por ~10 minutos; o arquivo nunca é público.

## 5. Modelo de dados

Banco **único** PostgreSQL, schema `public`. A tabela `tenants` (clínicas: `nome`, `slug`,
`timezone`) e `users` (equipe) são comuns. As tabelas por clínica carregam `tenant_id` (FK para
`tenants`, com índice): `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`,
`agendamentos`, `anexos`, `lista_espera`
([ADR-011](adrs/ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)).

Pontos relevantes:

- `pacientes`: `cpf` criptografado (cast `encrypted`), `cpf_hash` (HMAC-SHA256) para busca,
  `senha` (hash, para login na API), `aceita_whatsapp`, único por (`tenant_id`, `email`).
- `agendamentos`: `inicio`, `fim`, `status` (agendado, confirmado, cancelado, faltou, realizado),
  `link_teleconsulta`, `convenio`, `notas_clinicas` (criptografado), `lembrete_enviado_em`.
- `anexos`: `caminho` no S3, `nome_original`, `tipo`, `tamanho`.
- `lista_espera`: `data_desejada`, `profissional_id` opcional, `avisado_em`.
- Infra do framework: `personal_access_tokens` (Sanctum, com `expires_at`), `failed_jobs`
  (UUID), `password_resets`.

Dados sensíveis (`cpf`, `notas_clinicas`) só são legíveis pela aplicação, com a chave
([ADR-010](adrs/ADR-010-criptografia-de-campo-cpf-e-notas-clinicas.md)).

## 6. Interfaces públicas

**API REST `/api/v1`** ([ADR-006](adrs/ADR-006-api-rest-versionada-na-url.md)), em `routes/api.php`:

- `POST /api/v1/auth/token` - login do paciente (e-mail, senha, clínica, dispositivo).
- `GET /api/v1/horarios` - horários livres de um profissional/serviço numa data (auth + tenant).
- `GET /api/v1/agendamentos` - agendamentos do paciente, paginados.
- `POST /api/v1/agendamentos` - cria/reagenda (checa conflito, retorna 409 se o horário foi
  ocupado).
- `DELETE /api/v1/agendamentos/{id}` - cancela (404 se o agendamento não é do paciente).

**Painel web** (`routes/web.php`): `/login`, `/agenda`, `/agendamentos...`, `/pacientes...`,
`/profissionais`, `/lista-espera`, `/anexos/{id}`.

**Health check:** `GET /health` → `{"status":"ok"}`, para o load balancer.

## 7. Escalabilidade

- **Aplicação stateless** replicável atrás do load balancer
  ([ADR-008](adrs/ADR-008-infra-aws-multiplas-instancias-atras-de-lb.md)); sessão/cache no Redis e
  anexos no S3 ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-pre-assinada.md)) permitem adicionar
  instâncias sem afinidade de sessão.
- **Banco único** com `tenant_id`: as migrations rodam uma vez, independentemente do número de
  clínicas ([ADR-011](adrs/ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)) - o que
  resolveu o gargalo de deploy do modelo por schema. O RDS é hoje uma única instância (ponto de
  escala vertical; ver riscos).
- **Lembretes assíncronos** ([ADR-003](adrs/ADR-003-fila-assincrona-redis-para-lembretes.md)): o
  envio sai do caminho síncrono e o worker pode escalar horizontalmente; o `enfileirar` roda em
  segundos. ~900 clínicas ativas (`contexto/slack/geral.md`, 2025-02-03).

## 8. Segurança

- **Isolamento multi-inquilino** por escopo global (`TenantScope`) em todas as consultas Eloquent
  das tabelas com `tenant_id`; testes de isolamento entre clínicas na suíte. Consultas fora do
  escopo (SQL cru, `DB::table`, `withoutGlobalScopes`) são o ponto de atenção (ver riscos).
- **Criptografia de campo** de `cpf` e `notas_clinicas`, com `cpf_hash` para busca; chave do hash
  (`CPF_HASH_KEY`) fora do banco ([ADR-010](adrs/ADR-010-criptografia-de-campo-cpf-e-notas-clinicas.md)).
- **Autenticação:** painel por sessão (Redis); API por token opaco Sanctum, um por dispositivo,
  revogável apagando a linha ([ADR-007](adrs/ADR-007-autenticacao-da-api-com-sanctum.md)).
- **Anexos** nunca públicos; acesso só por URL pré-assinada de curta duração
  ([ADR-009](adrs/ADR-009-anexos-no-s3-com-url-pre-assinada.md)).
- Proteções padrão do Laravel: CSRF no painel, throttle na API, validação de upload
  (tipos/tamanho).

## 9. Observabilidade

- **Sentry** para erros da aplicação (`config/sentry.php`, `sentry-laravel`), configurado por
  `SENTRY_LARAVEL_DSN`. No incidente de 2022 detectou o problema em ~2 minutos
  (`docs/postmortems/2022-04-12-deploy-travado.md`).
- **Logs** via canal configurável (`LOG_CHANNEL`, `stderr` por padrão no `.env.example`), coletados
  pela plataforma de contêineres; o fallback de canal de lembrete e o aviso à lista de espera
  escrevem no log.
- **Health check** `GET /health` para o balanceador.
- `failed_jobs` registra jobs que falharam na fila.

## 10. Riscos

Problemas e pontos de atenção que enxergamos no estado atual (não são decisões; ficam aqui por
orientação do desafio):

1. **Vazamento entre clínicas por consulta fora do escopo.** Com a base unificada, a separação é
   lógica (escopo global), não física. Qualquer `DB::table`, SQL cru ou `withoutGlobalScopes`
   sem filtro de `tenant_id` pode cruzar clínicas. Mitigação existente: testes de isolamento e
   revisão; risco permanece estrutural ([ADR-011](adrs/ADR-011-base-unificada-com-tenant-id-e-escopo-global.md)).
2. **RDS como instância única.** O banco é ponto único de escala e de falha; o crescimento (≈900
   clínicas) pressiona a escala vertical. Não há, nas fontes, decisão registrada sobre réplica de
   leitura ou sharding.
3. **Deploy com migration ainda troca o código antes de migrar.** A unificação eliminou o estado
   misto por schema, mas a ordem "código novo → migration" do pipeline (descrita no postmortem de
   2022) continua sendo um cuidado em migrations pesadas.
4. **Chave de hash de CPF sem rotação.** `CPF_HASH_KEY` é determinística e rotacioná-la exige
   reprocessar todos os `cpf_hash`; não há procedimento registrado.
5. **Dependência de terceiros no caminho do lembrete.** WhatsApp (Meta) e Twilio são externos; o
   fallback cobre falha de um canal, mas o incidente de timeout de 2024 mostrou sensibilidade a
   instabilidade do provedor (timeout/tries/backoff do job foram ajustados - `app/Jobs/EnviarLembreteAgendamento.php`).
6. **Documentação histórica desatualizada.** `docs/ARQUITETURA.md` descreve um sistema que não
   existe mais (schema por clínica, anexos locais, e-mail síncrono); foi o gatilho deste trabalho e
   permanece no repositório como fonte, não como verdade.
