# ADR-008: SMS via Twilio como canal de lembrete

- Status: Accepted
- Data: 2020-03-10
- Decisores: Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- Relações: Amended by [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md); Depends on [ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md); Relates to [ADR-005](ADR-005-envio-sincrono-dos-lembretes-no-comando-agendado.md)

## Contexto e problema

Clínicas relatavam que pacientes não liam e-mail; a Odonto Vila Mariana mediu faltas em 22% em fevereiro de 2020. Elas pediam SMS e, muitas, WhatsApp.

## Opções consideradas

- Continuar só no e-mail, melhorando texto e horário (descartada: o paciente não abre o e-mail, não é questão de horário).
- WhatsApp oficial (adiada: era burocrático; SMS dava para fazer rápido).
- SMS por provedor externo, Twilio (escolhida).
- Canal escolhido por clínica nas configurações (adiada: um canal para todos, no .env, por enquanto).
- Needs Input: nenhuma fonte registra outros provedores de SMS avaliados.

## Decisão

Enviar os lembretes por SMS, por um provedor externo, o Twilio (API simples e número brasileiro). O canal é o mesmo para todas as clínicas, configurado por ambiente, e o padrão passou a ser SMS (`ecca671`). O envio fica atrás da interface `CanalLembrete` ([ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)).

## Consequências

### Positivas

- Needs Input: nenhuma fonte mede o efeito do SMS nas faltas.

### Negativas

- O SMS é caro por mensagem e os pacientes o leem menos que o WhatsApp.
- O envio passou a depender do provedor: em 2024 o Twilio instável deixou jobs presos e lembretes repetidos.

## Evidências

- Commits: `8aad430` (2020-03-12) — canal de sms (twilio); `ecca671` (2020-03-16) — config dos lembretes no env.
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Providers/AppServiceProvider.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, Rafael Lima): «ficar só no e-mail não resolve as faltas. vamos de SMS»; «provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro»; «por enquanto simples: um canal pra todo mundo, configurado no .env»; (2024-03-12, Thiago Fonseca): «ontem à tarde o provedor de SMS ficou instável». `contexto/slack/geral.md` (2023-09-12, Rafael Lima): «é caro por mensagem e paciente lê muito menos que whatsapp».
