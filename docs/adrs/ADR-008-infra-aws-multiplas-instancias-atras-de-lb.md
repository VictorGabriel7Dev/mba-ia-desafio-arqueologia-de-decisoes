# ADR-008: Infraestrutura em nuvem (AWS) com múltiplas instâncias atrás de load balancer

## Metadados

- **Status:** Accepted
- **Data:** 2021-05-11
- **Decisores:** Rafael Lima (CTO) (demais participantes não registrados)
- **Evidências:**
  - Commits: `69b2887` ("chore: configuração para rodar atrás do load balancer"), `cad4e26` ("chore: remove script de deploy da vps"), `d93c79b` ("feat(infra): scheduler em contêiner próprio"), `3f8c39d` ("feat: rota de health check")
  - Arquivos: `app/Http/Middleware/TrustProxies.php`, `routes/web.php` (rota `/health`), `docker-compose.yml` (serviço `scheduler`)
  - Rastros: `contexto/slack/arquitetura.md` (2021-06-07), `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura")
- **Relações:** -

## Contexto

Em 2021 o Horalis saiu da VPS única inicial ([ADR-001](ADR-001-monolito-laravel-blade.md),
`docs/ARQUITETURA.md` seção "Infraestrutura") para rodar na AWS com serviços gerenciados e mais de
uma instância da aplicação atrás de um balanceador. A mudança aparece nas fontes já como
concluída: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker
rodando lá. A VPS desliga dia 30" (Rafael, `contexto/slack/arquitetura.md`, 2021-06-07). O
postmortem de 2022 confirma o retrato: "Postgres gerenciado na AWS (RDS), uma instância; duas
instâncias da aplicação Laravel atrás de um balanceador; um contêiner de worker; Redis gerenciado
(ElastiCache)".

## Opções consideradas

> **Needs Input:** as fontes **não registram** as alternativas avaliadas nem a discussão que
> levou à escolha da AWS. Não há ata, e-mail ou thread de decisão; a migração aparece apenas
> anunciada como pronta (slack 2021-06-07). Falta saber: por que AWS e não outro provedor; se
> permanecer na VPS escalando verticalmente foi considerado; qual foi o gatilho (custo, carga,
> disponibilidade) e quem decidiu.

O que as fontes **sustentam** como motivação é a necessidade de escalar horizontalmente: pouco
depois subiu-se "a segunda instância da aplicação atrás do balanceador" (slack 2021-08-10), o que
exige serviços de estado compartilhado (banco e cache gerenciados). O resto é marcado como Needs
Input acima.

## Decisão

Operar a aplicação na AWS com PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache) e mais
de uma instância da aplicação atrás de um load balancer, com o worker e o scheduler em contêineres
próprios. A aplicação passa a confiar no proxy (`app/Http/Middleware/TrustProxies.php`,
commit `69b2887`), ganha uma rota de health check para o balanceador (`routes/web.php`,
commit `3f8c39d`) e o scheduler sai do cron da VPS para um contêiner dedicado (commit `d93c79b`);
o script de deploy da VPS é removido (commit `cad4e26`).

## Consequências

**Positivas**
- Escala horizontal (várias instâncias) e serviços de banco e cache gerenciados, com backup e
  operação delegados ao provedor.

**Negativas**
- Rodar em múltiplas instâncias expôs todo estado guardado localmente na aplicação: anexos em
  disco local e sessão em arquivo deixaram de funcionar, causando o incidente de agosto de 2021 e
  a migração para S3 e Redis ([ADR-009](ADR-009-anexos-no-s3-com-url-pre-assinada.md) e descarte
  "Sessão e cache no Redis" no [índice](README.md)).
- A migração por schema ([ADR-002](ADR-002-isolamento-multitenant-por-schema.md)) rodando numa
  única instância de RDS tornou o deploy de 2022 ainda mais caro (postmortem de 12/04/2022).
