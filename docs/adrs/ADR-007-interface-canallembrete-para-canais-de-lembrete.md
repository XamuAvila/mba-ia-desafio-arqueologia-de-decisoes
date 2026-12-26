# ADR-007: Interface CanalLembrete para canais de lembrete

- Status: Accepted
- Data: 2020-03-10
- Decisores: Rafael Lima, Helena Duarte
- Relações: Depends on [ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md)

## Contexto e problema

Em março de 2020 o time decidiu acrescentar o SMS aos lembretes, que até então saíam só por e-mail ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)), com o pedido de deixar o WhatsApp preparado. O envio já rodava num job da fila ([ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md)).

## Opções consideradas

- Uma interface `CanalLembrete`, com cada canal como uma implementação (escolhida).
- O job chamar o provedor (Twilio) direto (descartada: o WhatsApp viria um dia e deveria ser «só mais uma» implementação).
- Needs Input: nenhuma fonte registra outros desenhos avaliados.

## Decisão

O job `EnviarLembreteAgendamento` não chama o provedor: recebe um `CanalLembrete` e chama `enviar` com o paciente e a mensagem. O e-mail virou a primeira implementação (`EmailCanal`), e o SMS, outra ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). Motivo registrado: deixar o WhatsApp preparado.

## Consequências

### Positivas

- Em 2023 o WhatsApp e a cadeia de fallback entraram como implementações da mesma interface, quase sem mexer no job ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)). A interface ganhou o método `aceita` na mesma mudança (`16d93d2`).

### Negativas

- Needs Input: nenhuma fonte registra consequência negativa.

## Evidências

- Commits: `850b301` (2020-03-10) — interface de canal pros lembretes; `16d93d2` (2023-09-12) — whatsapp como canal principal com fallback para sms.
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/Canais/EmailCanal.php` (removido), `app/Providers/AppServiceProvider.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, Helena Duarte): «e um dia vai ter WhatsApp, deixa preparado»; (2020-03-10, Rafael Lima): «ok. então o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela»; «o SMS é outra implementação. quando vier whatsapp é só mais uma». `contexto/slack/geral.md` (2023-09-12, Marcos Teixeira): «entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job»; (2023-09-12, Juliana Prado): «a interface de 2020 se pagou».
