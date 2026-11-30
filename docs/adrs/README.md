# Decisões arquiteturais do Horalis (ADRs)

Registro das decisões arquiteturais que moldaram o Horalis de 2019 a 2025 (as decisões caem entre 2019 e 2023; 2024 e 2025 trazem só manutenção e tuning, sem decisão arquitetural nova, como mostram os candidatos descartados), reconstruídas a
partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e
`docs/postmortems/`. Formato **MADR**: cada ADR tem status, data, contexto, opções consideradas,
decisão e consequências, e cita commits e arquivos como evidência.

Regra do registro: todo "porquê" vem de uma fonte. Onde as fontes não respondem, há **Needs
Input**; onde divergem, a ADR registra a divergência e justifica a fonte adotada. Nada aqui é
decisão nova ou opinião sobre as antigas - problemas que enxergamos estão na seção de riscos do
[HLD](../HLD.md).

## Lista de ADRs

| # | Decisão | Status | Data | Link |
|---|---------|--------|------|------|
| 001 | Monólito Laravel com telas em Blade (sem SPA) | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-blade.md) |
| 002 | Isolamento multi-tenant por um schema por clínica | Superseded | 2019-04-02 | [ADR-002](ADR-002-isolamento-multitenant-por-schema.md) |
| 003 | Lembretes por fila assíncrona no Redis com worker dedicado | Accepted | 2020-02-12 | [ADR-003](ADR-003-fila-assincrona-redis-para-lembretes.md) |
| 004 | Canal de lembrete como interface plugável (Strategy) | Accepted | 2020-03-10 | [ADR-004](ADR-004-interface-de-canal-de-lembrete.md) |
| 005 | SMS via Twilio como canal adicional | Accepted | 2020-03-12 | [ADR-005](ADR-005-sms-via-twilio-como-canal-adicional.md) |
| 006 | API REST versionada na URL (`/api/v1`) | Accepted | 2021-02-17 | [ADR-006](ADR-006-api-rest-versionada-na-url.md) |
| 007 | Autenticação da API com Sanctum (token por dispositivo) | Accepted | 2021-02-17 | [ADR-007](ADR-007-autenticacao-da-api-com-sanctum.md) |
| 008 | Infra em nuvem (AWS) com múltiplas instâncias atrás de LB | Accepted | 2021-05-11 | [ADR-008](ADR-008-infra-aws-multiplas-instancias-atras-de-lb.md) |
| 009 | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 | [ADR-009](ADR-009-anexos-no-s3-com-url-pre-assinada.md) |
| 010 | Criptografia de campo (CPF e notas clínicas) + hash de CPF | Accepted | 2022-05-03 | [ADR-010](ADR-010-criptografia-de-campo-cpf-e-notas-clinicas.md) |
| 011 | Base unificada: schema único com `tenant_id` e escopo global | Accepted | 2022-05-20 | [ADR-011](ADR-011-base-unificada-com-tenant-id-e-escopo-global.md) |
| 012 | WhatsApp como canal principal, com fallback para SMS | Accepted | 2023-09-12 | [ADR-012](ADR-012-whatsapp-como-canal-principal-com-fallback-sms.md) |

## Linha do tempo

```
2019-04-02  ADR-001  Monólito Laravel + Blade
2019-04-02  ADR-002  Schema por clínica (LGPD)            ──┐ (substituída em 2022)
2020-02-12  ADR-003  Fila assíncrona no Redis + worker      │
2020-03-10  ADR-004  Interface CanalLembrete (Strategy)     │
2020-03-12  ADR-005  SMS via Twilio                         │
2021-02-17  ADR-006  API REST /api/v1                       │
2021-02-17  ADR-007  Autenticação com Sanctum               │
2021-05-11  ADR-008  AWS + múltiplas instâncias (LB)        │
2021-08-10  ADR-009  Anexos no S3 (URL pré-assinada)        │
2022-05-03  ADR-010  Criptografia de campo (CPF/notas)      │
2022-05-20  ADR-011  Base unificada com tenant_id  ◄────────┘ (supersedes ADR-002)
2023-09-12  ADR-012  WhatsApp principal + fallback SMS
```

## Grafo de relações

As relações declaradas nos metadados das ADRs (e nada além delas):

```mermaid
graph TD
    ADR001["ADR-001<br/>Monólito + Blade"]
    ADR002["ADR-002<br/>Schema por clínica<br/>(Superseded)"]:::superseded
    ADR003["ADR-003<br/>Fila Redis + worker"]
    ADR004["ADR-004<br/>Interface CanalLembrete"]
    ADR005["ADR-005<br/>SMS via Twilio"]
    ADR006["ADR-006<br/>API REST /api/v1"]
    ADR007["ADR-007<br/>Auth Sanctum"]
    ADR008["ADR-008<br/>AWS + LB"]
    ADR009["ADR-009<br/>Anexos no S3"]
    ADR010["ADR-010<br/>Criptografia de campo"]
    ADR011["ADR-011<br/>Base unificada tenant_id"]
    ADR012["ADR-012<br/>WhatsApp principal"]

    ADR011 -->|supersedes| ADR002
    ADR011 -->|depends on| ADR010
    ADR005 -->|depends on| ADR004
    ADR007 -->|depends on| ADR006
    ADR009 -->|depends on| ADR008
    ADR012 -->|depends on| ADR004
    ADR012 -->|depends on| ADR005

    classDef superseded fill:#eee,stroke:#999,color:#777,stroke-dasharray: 5 5;
```

## Candidatos avaliados que **não** viraram ADR

Usamos a **regra dos 3 Es**: uma decisão merece ADR quando é **Estrutural** (molda a arquitetura,
não um detalhe local ou cosmético), tem rationale **não-Evidente** (havia alternativas reais; a
escolha não se impõe sozinha) e é **Estável/duradoura** (uma direção, não um experimento efêmero
ou um ajuste reversível de pronto). Um candidato que falha em qualquer um dos três fica fora. Cada
item abaixo diz qual E ele não satisfaz.

1. **Envio síncrono de e-mail no MVP (2019)** - *falha "não-Evidente".* Foi a escolha simples e
   provisória do MVP, sem alternativas avaliadas: "por enquanto síncrono mesmo, são 3 clínicas"
   (`contexto/slack/arquitetura.md`, 2019-06-03; commit `2187466`). A decisão com trade-off real
   veio depois, ao mover para fila ([ADR-003](ADR-003-fila-assincrona-redis-para-lembretes.md)),
   quando database/Redis/SQS foram pesados.

2. **Sessão e cache movidos para o Redis (2021)** - *falha "não-Evidente".* Resolvido no mesmo dia
   do problema de statelessness, foi consequência direta de já existir o ElastiCache e de rodar em
   múltiplas instâncias: "sessão é só `SESSION_DRIVER=redis`, usa a conexão que já existe" (Rafael,
   `contexto/slack/arquitetura.md`, 2021-08-10; commit `4e96d46`, `config/session.php`). A parte
   estrutural e com alternativas desse episódio - os anexos - virou
   [ADR-009](ADR-009-anexos-no-s3-com-url-pre-assinada.md).

3. **PoC de busca com Laravel Scout + Meilisearch (2023)** - *falha "Estável".* Foi explicitamente
   um experimento de duas semanas ("é teste. Duas semanas e a gente decide", slack 2023-05-09),
   que não compensou e foi revertido em três commits (indexação `a08461f`/`8629f57`; reverts
   `a9de541`, `307e564`, `c99efbb`; slack 2023-06-06). Um experimento revertido não é uma direção
   arquitetural estável; não há componente no HEAD.

4. **Troca do php-cs-fixer pelo Pint (2023)** - *falha "Estrutural" e "não-Evidente".* Adoção do
   formatador oficial do Laravel, sem trade-off real e sem efeito na arquitetura - é padronização
   de estilo de código (commits `d179407`, `97ab0bf`; `pint.json`; slack 2023-01-10).

5. **Upgrades de versão do Laravel/PHP/PostgreSQL (2019-2025)** - *falha "Estrutural" e
   "não-Evidente".* Manutenção evolutiva acompanhando as versões suportadas, sem mudança de
   arquitetura nem alternativa a decidir (ex.: `5f57d55` Laravel 6, `2069974` Laravel 8, `9cae2ef`
   Laravel 9, `40d1dc9` Laravel 10 + PHP 8.2, `c83bd4a` PostgreSQL 16; `composer.json`).

6. **Eventos/listeners para a mudança de status do agendamento (2022)** - *falha "não-Evidente".*
   Uso do mecanismo de eventos do próprio framework, sem alternativa debatida nas fontes e sem
   rationale registrado (commits `8aad4ed`, `9c5c3ab`; `app/Events/AgendamentoStatusAlterado.php`).
   A feature de lista de espera (`3f24942`) apenas pendurou um listener nesse evento; também não é
   decisão arquitetural com trade-off documentado.

7. **Ajuste de timeout/tries/backoff dos jobs (2024)** - *falha "Estrutural".* Afinação de
   parâmetros operacionais após o provedor de SMS ficar instável, dentro da arquitetura de fila já
   existente (commit `83763e2`; `app/Jobs/EnviarLembreteAgendamento.php`; slack 2024-03-12). É
   tuning, não mudança de arquitetura.
