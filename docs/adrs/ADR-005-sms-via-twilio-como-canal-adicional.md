# ADR-005: SMS via Twilio como canal adicional de lembrete

## Metadados

- **Status:** Accepted
- **Data:** 2020-03-12
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira
- **Evidências:**
  - Commits: `8aad430` ("canal de sms (twilio)"), `ecca671` ("config dos lembretes no env")
  - Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`
  - Rastros: `contexto/slack/arquitetura.md` (2020-03-10 e 2020-03-11)
- **Relações:**
  - **depends on** [ADR-004](ADR-004-interface-de-canal-de-lembrete.md)
  - **amended by** [ADR-012](ADR-012-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto

Helena relatou que, conversando com clínicas, todas diziam o mesmo: paciente não lê e-mail. A
Odonto Vila Mariana mediu faltas em 22% em fevereiro de 2020. As clínicas pediam SMS
(`contexto/slack/arquitetura.md`, 2020-03-10). Era preciso um canal que o paciente de fato
lesse.

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (descartada). Proposto por Marcos
   ("mandar 24h antes e de novo 2h antes"); Helena respondeu que não resolve, porque "o paciente
   não abre o e-mail, não é questão de horário", e Rafael concordou (slack 2020-03-10).
2. **WhatsApp** (adiado, não escolhido agora). "WhatsApp oficial hoje é bem burocrático"
   (Juliana, 2020-03-10). Ficou como direção futura ("um dia vai ter WhatsApp, deixa preparado"),
   concretizada em 2023 ([ADR-012](ADR-012-whatsapp-como-canal-principal-com-fallback-sms.md)).
3. **SMS por provedor externo (Twilio)** (escolhida). "Provedor externo, não vou inventar nada.
   Olhei o Twilio, API simples e tem número brasileiro" (Rafael, 2020-03-10).

> **Needs Input:** as fontes não registram comparação entre provedores de SMS. Rafael cita apenas
> ter "olhado o Twilio"; por que Twilio e não outro provedor, além de "API simples e número
> brasileiro", não está documentado.

## Decisão

Adicionar o SMS como um segundo canal de lembrete, implementado sobre a interface `CanalLembrete`
([ADR-004](ADR-004-interface-de-canal-de-lembrete.md)), usando o provedor externo Twilio
(`app/Lembretes/Canais/SmsTwilio.php`). As credenciais ficam no `.env` de produção; o canal ativo
é definido por configuração (`config/lembretes.php`). O rollout começou pelas 3 clínicas
parceiras antes de abrir para o resto (slack 2020-03-16).

## Consequências

**Positivas**
- Um canal que o paciente lê, para reduzir faltas - o objetivo pedido pela área comercial.
- Reaproveitou a interface de canal: nenhuma mudança no job de envio.

**Negativas**
- Custo por mensagem (SMS é pago por envio) e dependência de um fornecedor externo. Em 2023 esse
  custo e a baixa leitura do SMS frente ao WhatsApp motivaram rebaixar o SMS para fallback
  ([ADR-012](ADR-012-whatsapp-como-canal-principal-com-fallback-sms.md)).
