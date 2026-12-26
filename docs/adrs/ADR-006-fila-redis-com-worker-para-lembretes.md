# ADR-006: Fila Redis com worker dedicado para os lembretes

- Status: Accepted
- Data: 2020-02-12
- Decisores: Rafael Lima, Marcos Teixeira, Juliana Prado
- Relações: Supersedes [ADR-005](ADR-005-envio-sincrono-dos-lembretes-no-comando-agendado.md)

## Contexto e problema

O comando que enviava os lembretes passou a demorar mais que o intervalo de 10 minutos do cron; a execução seguinte pegava os mesmos agendamentos e o paciente recebia o lembrete duas ou três vezes. O envio era síncrono, com uma conexão SMTP por e-mail.

## Opções consideradas

- Só `withoutOverlapping` no agendamento (insuficiente: resolve a duplicação, não o tempo; entrou junto com a fila).
- Fila com driver `database` (descartada: polling e lock pesariam no Postgres da VPS; não se sabia em qual schema a tabela ficaria).
- SQS (descartada: o time não estava na AWS e não abriria conta só para ter fila; a opção ficou para ser revista se fosse para lá. Needs Input: nenhuma fonte mostra que foi revista).
- Fila Redis com worker dedicado (escolhida).

## Decisão

O comando vira `lembretes:enfileirar`: só seleciona e despacha um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes`, separada da `default`. O Redis foi aceito por ser leve. Um worker dedicado consome a fila `notificacoes` no Redis; um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O enfileiramento passou a rodar em 3 segundos e no dia seguinte não havia reclamação de duplicado.
- No incidente de 2022, os jobs que falharam ficaram no Redis e puderam ser reprocessados.

### Negativas

- Em 2024, com o provedor de SMS instável, o worker matava o job antes do timeout dele, o job voltava para a fila e às vezes o SMS já tinha saído; timeout, tentativas e backoff foram ajustados.

## Divergências entre fontes

- **Onde o worker roda em produção.** O Slack (2020-02-12 e 2020-02-17) fala em um contêiner separado, `worker`. No repositório, `e4cf1d5` acrescenta o serviço `worker` ao compose de desenvolvimento e, para a VPS, `scripts/supervisor/horalis-worker.conf`, que roda `queue:work` com o PHP do próprio servidor, sob supervisor, com `scripts/deploy.sh` chamando `queue:restart`. Adotado o repositório para a produção na VPS: é o artefato de deploy versionado. Needs Input: nenhuma fonte concilia as duas versões (se havia contêiner na VPS).

## Evidências

- Commits: `e4cf1d5` (2020-02-12) — redis e worker no docker-compose; `2fb26b9` (2020-02-13) — job de envio do lembrete; `d79772d` (2020-02-17) — lembretes:enfileirar; `6252025` (2020-02-19) — tabela de failed jobs; `8142e75` (2020-02-27) — evita lembrete duplicado na fila; `83763e2` (2024-03-12) — chore: ajusta timeout, tries e backoff dos jobs.
- Arquivos: `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf` (removido), `scripts/deploy.sh` (removido), `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `config/queue.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11, Juliana Prado): «resolve a duplicação, não o tempo»; (2020-02-12, Marcos Teixeira): «então redis. sobe um container de redis na VPS e roda o worker num container separado»; (2020-02-12, Rafael Lima): «fechado: redis + worker dedicado.»; (2020-02-17, Marcos Teixeira): «fila no ar. worker rodando no container `worker`, com supervisor reiniciando se cair»; (2020-02-17, Juliana Prado): «o enfileirar tá rodando em 3 segundos agora»; (2024-03-12, Thiago Fonseca): «o worker matava o job antes, ele voltava pra fila, e às vezes o SMS já tinha saído». `docs/postmortems/2022-04-12-deploy-travado.md` (2022-04-14): «Os jobs de lembrete ficaram no Redis e puderam ser reprocessados.»
