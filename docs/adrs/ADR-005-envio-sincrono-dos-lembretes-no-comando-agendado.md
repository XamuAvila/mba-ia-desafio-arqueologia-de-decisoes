# ADR-005: Envio síncrono dos lembretes no comando agendado

- Status: Superseded
- Data: 2019-06-03
- Decisores: Rafael Lima, Juliana Prado
- Relações: Superseded by [ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md); Relates to [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)

## Contexto e problema

O escopo do MVP combinado com as três clínicas parceiras incluía lembrete do atendimento para o paciente por e-mail, e a ata do kickoff já previa um comando agendado no cron para os lembretes, com o SMTP do provedor da VPS para o envio. Havia três clínicas.

## Opções consideradas

- Comando agendado que seleciona os agendamentos e envia cada lembrete na hora (escolhida).
- Needs Input: nenhuma fonte registra alternativas avaliadas em 2019 (como uma fila), nem por que o canal escolhido foi o e-mail; o kickoff só o lista no escopo combinado.

## Decisão

O comando `lembretes:enviar`, agendado a cada 10 minutos, busca os agendamentos das próximas 24 horas sem lembrete, envia cada um de forma síncrona, dentro do próprio comando (por e-mail, pelo SMTP), e grava `lembrete_enviado_em`. A escolha pelo síncrono foi declarada provisória, pelo volume da época.

O e-mail como canal sobreviveu a este mecanismo: continuou como padrão depois da fila, até `ecca671` mudar o padrão para SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)), e o código do canal foi removido em `5b4aca3` (2023-12-05).

## Consequências

### Positivas

- Com três clínicas, a execução levava 20 segundos.

### Negativas

- Com o crescimento, a execução chegou a 14 minutos, mais que o intervalo de 10, e pacientes receberam o mesmo lembrete duas ou três vezes.

## Evidências

- Commits: `2187466` (2019-06-04) — lembrete de consulta por email; `4115d91` (2019-07-05) — nao mandar lembrete pra agendamento cancelado; `d79772d` (2020-02-17) — lembretes:enviar vira lembretes:enfileirar; `ecca671` (2020-03-16) — config dos lembretes no env; `5b4aca3` (2023-12-05) — chore: remove canal de e-mail dos lembretes.
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php` (removidos), `app/Console/Kernel.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): «lembrete do atendimento para o paciente por e-mail»; «Envio de e-mail: SMTP do provedor da VPS por enquanto.»; «Lembretes: comando agendado no cron (detalhes com a Juliana).». `contexto/slack/arquitetura.md` (2019-06-03, Rafael Lima): «boa. por enquanto síncrono mesmo, são 3 clínicas»; (2020-02-11, Juliana Prado): «quando eu escrevi isso eram 3 clínicas e rodava em 20 segundos»; (2020-02-11, Marcos Teixeira): «o `lembretes:enviar` ontem às 18h levou 14 min pra rodar».
