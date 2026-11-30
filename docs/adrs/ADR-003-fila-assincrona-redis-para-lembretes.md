# ADR-003: Envio de lembretes por fila assíncrona no Redis com worker dedicado

## Metadados

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Evidências:**
  - Commits: `e4cf1d5` ("redis e worker no docker-compose"), `2fb26b9` ("job de envio do lembrete"), `d79772d` ("lembretes:enviar vira lembretes:enfileirar"), `8142e75` ("evita lembrete duplicado na fila"), `6252025` ("tabela de failed jobs")
  - Arquivos: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php`, `docker-compose.yml` (serviço `worker`)
  - Rastros: `contexto/slack/arquitetura.md` (2020-02-11 e 2020-02-12)
- **Relações:** -

## Contexto

No MVP, o comando `lembretes:enviar` enviava os e-mails de forma síncrona, uma conexão SMTP por
e-mail, agendado no cron a cada 10 minutos. Com o crescimento (de 3 para dezenas de clínicas),
uma execução passou a levar 14 minutos e a próxima começava antes de a anterior terminar; as duas
pegavam os mesmos agendamentos e o paciente recebia o lembrete duas ou três vezes
(`contexto/slack/arquitetura.md`, 2020-02-11). O SMTP da VPS ficava lento de tarde.

## Opções consideradas

1. **`withoutOverlapping` no schedule** (paliativo). Resolve a duplicação, mas a execução
   seguinte só pula e os lembretes atrasam; não resolve o tempo (Juliana, 2020-02-11). Foi
   adotado como trava, mas não como solução.
2. **Fila com driver `database`** (descartada). É a mais fácil (só a tabela `jobs`), mas o worker
   faz polling e lock na tabela o tempo todo, o que pesaria no PostgreSQL, já apertado na VPS de
   tarde; e havia a dúvida de em qual schema a tabela ficaria (Rafael, 2020-02-12).
3. **Fila no SQS** (descartada). O time não estava na AWS; "não vou abrir conta na AWS só pra ter
   fila. Se um dia a gente for pra lá a gente revê" (Rafael, 2020-02-12).
4. **Fila no Redis com worker dedicado** (escolhida). Redis é leve; sobe um container de Redis e
   roda o worker num container separado (Marcos/Juliana, 2020-02-12).

## Decisão

Tirar o envio de dentro do comando e processá-lo de forma assíncrona numa fila Redis. O comando
vira `lembretes:enfileirar`: só seleciona o que precisa sair e despacha um job
`EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` (separada da `default`). Uma
trava por agendamento no cache evita despachar o mesmo lembrete duas vezes
(`Cache::add(...)` em `app/Console/Commands/EnfileirarLembretes.php`). O worker roda num container
próprio, com supervisor reiniciando se cair (slack 2020-02-17). A tabela de `failed_jobs` entra
para registrar jobs que falham.

## Consequências

**Positivas**
- O `enfileirar` passou a rodar em ~3 segundos, e o `withoutOverlapping` deixou de ser gargalo.
- Nenhuma reclamação de lembrete duplicado depois do deploy (slack 2020-02-18).
- A arquitetura de fila virou base para os canais de lembrete (SMS, WhatsApp) nos anos seguintes.

**Negativas**
- Mais um componente de infraestrutura para operar e monitorar (Redis e um worker dedicado).
- A entrega passa a ser "pelo menos uma vez": é preciso cuidar de idempotência e de jobs presos,
  o que voltou a aparecer no incidente de timeout de 2024 (ver descarte "Ajuste de timeout/tries/
  backoff dos jobs" no [índice](README.md)).
