# ADR-004: Canal de lembrete como interface plugável (padrão Strategy)

## Metadados

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO)
- **Evidências:**
  - Commits: `850b301` ("interface de canal pros lembretes")
  - Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`
  - Rastros: `contexto/slack/arquitetura.md` (2020-03-10)
- **Relações:** -

## Contexto

Em março de 2020, com os lembretes só por e-mail, a área comercial relatava que paciente não lê
e-mail e que as clínicas pediam SMS e, no futuro, WhatsApp
(`contexto/slack/arquitetura.md`, 2020-03-10). Era preciso introduzir um novo meio de envio sem
amarrar o job de lembrete a um provedor específico, e deixando o caminho aberto para mais canais.

## Opções consideradas

1. **O job chamar o provedor (Twilio) diretamente** (descartada implicitamente). Rafael foi
   explícito: "o job não chama o Twilio direto" - chamar o provedor de dentro do job acoplaria o
   envio a um fornecedor e dificultaria adicionar canais depois (slack 2020-03-10).
2. **Uma interface `CanalLembrete` com implementações plugáveis** (escolhida). "Cria uma interface
   `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela.
   O SMS é outra implementação. Quando vier WhatsApp é só mais uma" (Rafael, 2020-03-10).

> **Needs Input:** as fontes não registram a comparação com outras abordagens do próprio
> framework (por exemplo, o sistema de Notifications do Laravel ou eventos/listeners). A escolha
> pela interface própria foi proposta e aceita por Rafael na conversa, sem alternativas de design
> formalmente avaliadas. Falta saber se outras opções chegaram a ser consideradas.

## Decisão

Definir a interface `CanalLembrete` (`nome()`, `aceita($paciente)`, `enviar($paciente, $mensagem)`)
e fazer cada meio de envio ser uma implementação dela. Uma fábrica (`FabricaDeCanais`) monta o
canal a partir da configuração, e o job recebe um `CanalLembrete` por injeção de dependência
(`app/Providers/AppServiceProvider.php` liga `CanalLembrete` à fábrica).

## Consequências

**Positivas**
- Adicionar um canal passou a ser escrever uma nova implementação, sem tocar no job. Em 2023, o
  WhatsApp "entrou como mais uma implementação do `CanalLembrete`" e "a interface de 2020 se pagou"
  (`contexto/slack/geral.md`, 2023-09-12) - ver [ADR-012](ADR-012-whatsapp-como-canal-principal-com-fallback-sms.md).
- Permitiu compor canais (ex.: cadeia com fallback) sem o job saber disso.

**Negativas**
- Uma camada de indireção (interface + fábrica + binding) para o que, no MVP, era uma só forma de
  envio.
