# ADR-012: WhatsApp como canal principal de lembrete, com fallback para SMS, via Cloud API direta

## Metadados

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Evidências:**
  - Commits: `174d1ba` ("feat: canal de whatsapp pela cloud api"), `e1dc55f` ("feat: opt-in de whatsapp no cadastro do paciente"), `16d93d2` ("feat: whatsapp como canal principal com fallback para sms"), `5b4aca3` ("chore: remove canal de e-mail dos lembretes")
  - Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
  - Rastros: `contexto/slack/geral.md` (2023-09-12)
- **Relações:**
  - **depends on** [ADR-004](ADR-004-interface-de-canal-de-lembrete.md)
  - **amends** [ADR-005](ADR-005-sms-via-twilio-como-canal-adicional.md)

## Contexto

O SMS ([ADR-005](ADR-005-sms-via-twilio-como-canal-adicional.md)) reduziu faltas, mas é caro por
mensagem e lido menos que o WhatsApp. Um piloto de WhatsApp em 40 clínicas (julho e agosto de
2023) baixou as faltas de 18% para 11% (`contexto/slack/geral.md`, 2023-09-12). A direção
"um dia vai ter WhatsApp, deixa preparado", de 2020
([ADR-005](ADR-005-sms-via-twilio-como-canal-adicional.md)), amadureceu.

## Opções consideradas

1. **Continuar só no SMS** (descartada). "O SMS é o 18% do piloto. É caro por mensagem e paciente
   lê muito menos que WhatsApp" (Rafael, 2023-09-12).
2. **WhatsApp via BSP (Business Solution Provider)** (descartada). "Olhamos dois BSPs. Cobram por
   mensagem em cima do que a Meta já cobra, e seria mais um intermediário guardando dado de
   paciente" (Juliana, 2023-09-12).
3. **WhatsApp principal com fallback para SMS, direto na Cloud API da Meta** (escolhida). "A Cloud
   API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por
   lembrete" (Rafael, 2023-09-12).

## Decisão

Tornar o WhatsApp o canal principal dos lembretes, com SMS como fallback, usando a Cloud API da
Meta diretamente (`app/Lembretes/Canais/WhatsAppCloud.php`). O WhatsApp só vai para paciente com
`aceita_whatsapp` marcado (opt-in no cadastro, migration `2023_09_06_104000...`); sem aceite, ou
se a mensagem falhar, cai para o SMS. Isso entrou como mais uma implementação de `CanalLembrete`
([ADR-004](ADR-004-interface-de-canal-de-lembrete.md)), composta numa cadeia `CanalComFallback`
que tenta o WhatsApp e cai para o SMS (`config/lembretes.php`: `'canais' => ['whatsapp', 'sms']`).
O canal de e-mail dos lembretes foi removido (commit `5b4aca3`).

## Consequências

**Positivas**
- Queda de faltas de 18% para 11% no piloto; WhatsApp é mais barato e mais lido que SMS.
- Sem intermediário (BSP) guardando dado de paciente, e uma dependência a menos de fornecedor.
- "Quase não mexemos no job": a interface de canal de 2020 "se pagou" (`contexto/slack/geral.md`, 2023-09-12).

**Negativas**
- Dependência direta da Cloud API da Meta e de templates aprovados no gerenciador da Meta.
- O opt-in `aceita_whatsapp` precisa ser coletado; sem ele, o custo volta para o SMS.
- O e-mail deixou de ser um canal de lembrete (commit `5b4aca3`): hoje os canais são apenas
  WhatsApp e SMS.
- Esta decisão emenda a [ADR-005](ADR-005-sms-via-twilio-como-canal-adicional.md) (2020): o SMS
  deixa de ser canal adicional e passa a fallback do WhatsApp. A ADR-005 segue válida (Accepted),
  agora no papel de fallback, não substituída; por isso a relação é `amends`/`amended by`, não
  `supersedes`.
