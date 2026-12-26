# ADR-004: Hospedagem de produção em VPS única

- Status: Superseded
- Data: 2019-04-02
- Decisores: Rafael Lima; Needs Input: nenhuma fonte registra quem mais aprovou
- Relações: Superseded by [ADR-011](ADR-011-migracao-da-producao-para-a-aws.md)

## Contexto e problema

O MVP precisava de um servidor de produção para as três clínicas parceiras, em uso a partir de julho de 2019.

## Opções consideradas

- VPS única contratada pelo CTO (escolhida).
- Needs Input: nenhuma fonte registra alternativas avaliadas.

## Decisão

Produção numa única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, sob os cuidados de Rafael. O deploy é feito por `scripts/deploy.sh` via SSH e o `schedule:run` pelo crontab; em 2020 o worker da fila entra sob supervisor no mesmo servidor.

Needs Input: nenhuma fonte registra por que uma VPS.

## Consequências

### Positivas

- Needs Input: nenhuma fonte registra benefício observado.

### Negativas

- À tarde, o SMTP do provedor da VPS ficava lento e o Postgres já ficava apertado no servidor.
- O disco chegou a 85% e dumps antigos foram limpos à mão (52% depois).

## Divergências entre fontes

- Backup: a ata diz que Rafael cuida dos backups; `docs/ARQUITETURA.md` diz que o backup diário é feito pelo provedor. Needs Input: nenhuma fonte concilia as duas; a divergência não muda a decisão.

## Evidências

- Commits: `48fa4b5` (2019-06-25) — script de deploy na vps; `e4cf1d5` (2020-02-12) — redis e worker no docker-compose; `cad4e26` (2021-06-08) — chore: remove script de deploy da vps.
- Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (removidos).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): «uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups.»; `docs/ARQUITETURA.md` (julho de 2019): «Produção roda numa única VPS»; `contexto/slack/arquitetura.md` (2020-02-11, Juliana Prado): «o smtp da VPS fica lento de tarde»; (2020-02-12, Rafael Lima): «no Postgres, que já fica apertado na VPS de tarde»; (2020-05-06, Marcos Teixeira): «o disco da VPS tá em 85%».
