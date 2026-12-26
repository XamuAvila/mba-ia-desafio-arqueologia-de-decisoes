# ADR-007: SMS via Twilio para lembretes, atrás da interface CanalLembrete

- Status: Accepted
- Data: 2020-03-10
- Decisores: Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- Relações: Amended by [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md); Relates to [ADR-005](ADR-005-envio-sincrono-dos-lembretes-por-e-mail.md)

## Contexto e problema

Clínicas relatavam que pacientes não liam e-mail; a Odonto Vila Mariana mediu faltas em 22% em fevereiro de 2020. Elas pediam SMS e, muitas, WhatsApp.

## Opções consideradas

- Continuar só no e-mail, melhorando texto e horário (descartada: o paciente não abre o e-mail, não é questão de horário).
- WhatsApp oficial (adiada: era burocrático; SMS dava para fazer rápido).
- SMS por provedor externo, Twilio, atrás de uma interface (escolhida).
- Canal escolhido por clínica nas configurações (adiada: um canal para todos, no .env, por enquanto).
- Needs Input: nenhuma fonte registra outros provedores de SMS avaliados.

## Decisão

O job não chama o Twilio direto: usa a interface `CanalLembrete`, da qual o e-mail é uma implementação e o SMS via Twilio, outra. O canal é o mesmo para todos, configurado por ambiente; o padrão passou a ser SMS. Twilio: API simples e número brasileiro. A interface foi pedida para já deixar o WhatsApp preparado.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou como mais uma implementação, quase sem mexer no job.

### Negativas

- O SMS é caro por mensagem e os pacientes o leem menos que o WhatsApp.
- O envio passou a depender do provedor: em 2024 o Twilio instável deixou jobs presos e lembretes repetidos.

## Evidências

- Commits: `850b301` (2020-03-10) — interface de canal pros lembretes; `8aad430` (2020-03-12) — canal de sms (twilio); `ecca671` (2020-03-16) — config dos lembretes no env.
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/EmailCanal.php` (removido), `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, Rafael Lima): «ficar só no e-mail não resolve as faltas. vamos de SMS»; (2020-03-10, Helena Duarte): «e um dia vai ter WhatsApp, deixa preparado»; (2024-03-12, Thiago Fonseca): «ontem à tarde o provedor de SMS ficou instável». `contexto/slack/geral.md` (2023-09-12, Juliana Prado): «a interface de 2020 se pagou»; (2023-09-12, Rafael Lima): «é caro por mensagem e paciente lê muito menos que whatsapp».
