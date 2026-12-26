# ADR-005: Envio síncrono dos lembretes por e-mail no comando agendado

- Status: Superseded
- Data: 2019-06-03
- Decisores: Rafael Lima, Juliana Prado
- Relações: Superseded by [ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md); Relates to [ADR-007](ADR-007-sms-via-twilio-atras-da-interface-canallembrete.md)

## Contexto e problema

O escopo combinado do MVP incluía lembrete do atendimento por e-mail. Havia três clínicas.

## Opções consideradas

- Comando agendado que seleciona os agendamentos e envia cada e-mail na hora (escolhida).
- Needs Input: nenhuma fonte registra alternativas avaliadas em 2019 (fila, outro canal) nem por que o canal é e-mail.

## Decisão

O comando `lembretes:enviar`, agendado a cada 10 minutos, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail de forma síncrona pelo SMTP e grava `lembrete_enviado_em`. A escolha pelo síncrono foi declarada provisória, pelo volume da época.

Esta ADR é substituída, e não apenas emendada, porque o que ela decide (enviar dentro do comando) deixou de existir por inteiro na [ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md). O agendamento a cada 10 minutos continuou, só para enfileirar. O canal mudou depois ([ADR-007](ADR-007-sms-via-twilio-atras-da-interface-canallembrete.md)).

## Consequências

### Positivas

- Com três clínicas, a execução levava 20 segundos.

### Negativas

- Com o crescimento, a execução chegou a 14 minutos, mais que o intervalo de 10, e pacientes receberam o mesmo lembrete duas ou três vezes.

## Evidências

- Commits: `2187466` (2019-06-04) — lembrete de consulta por email; `4115d91` (2019-07-05) — nao mandar lembrete pra agendamento cancelado; `d79772d` (2020-02-17) — lembretes:enviar vira lembretes:enfileirar.
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php` (removidos), `app/Console/Kernel.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): «lembrete do atendimento para o paciente por e-mail»; `contexto/slack/arquitetura.md` (2019-06-03, Rafael Lima): «boa. por enquanto síncrono mesmo, são 3 clínicas»; (2020-02-11, Juliana Prado): «quando eu escrevi isso eram 3 clínicas e rodava em 20 segundos»; (2020-02-11, Marcos Teixeira): «o `lembretes:enviar` ontem às 18h levou 14 min pra rodar».
