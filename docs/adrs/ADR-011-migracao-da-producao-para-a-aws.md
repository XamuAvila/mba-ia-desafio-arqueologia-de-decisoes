# ADR-011: Migração da produção da VPS para a AWS

- Status: Accepted
- Data: 2021-06-07
- Decisores: Needs Input: Rafael Lima anuncia a migração concluída; nenhuma fonte registra quem decidiu
- Relações: Supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md)

## Contexto e problema

A produção rodava numa VPS única. Needs Input: nenhuma fonte registra o problema que motivou a saída da VPS.

## Opções consideradas

- AWS (escolhida).
- Needs Input: nenhuma fonte registra alternativas, custo estimado ou quando a decisão foi tomada.

## Decisão

Produção na AWS, com RDS, ElastiCache, aplicação e worker. A migração terminou na sexta anterior a 2021-06-07 (data do primeiro registro explícito, adotada aqui); a VPS seria desligada no dia 30.

No repositório: a aplicação é preparada para rodar atrás de load balancer, saem o script de deploy, o crontab e o supervisor da VPS, e o compose de desenvolvimento ganha o contêiner `scheduler`. A infraestrutura de produção não está no repositório.

Needs Input: o postmortem cita uma pipeline de deploy que não está no repositório; nenhuma fonte diz onde ela fica nem quando foi criada.

## Consequências

### Positivas

- Redis gerenciado (ElastiCache) disponível, reaproveitado para as sessões ([ADR-013](ADR-013-sessoes-no-redis.md)).
- Bucket S3 na mesma nuvem, usado depois para os anexos ([ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md)).

### Negativas

- O limite de conexões do RDS era uma preocupação em 2022.
- Atualizar o RDS exige janela de indisponibilidade (cerca de 10 minutos em 2024).

## Evidências

- Commits: `69b2887` (2021-05-11) — chore: configuração para rodar atrás do load balancer; `cad4e26` (2021-06-08) — chore: remove script de deploy da vps; `d93c79b` (2021-06-15) — feat(infra): scheduler em contêiner próprio.
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `scripts/deploy.sh` (removido).
- Rastros: `contexto/slack/arquitetura.md` (2021-06-07, Rafael Lima): «a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30»; (2021-08-10, Rafael Lima): «anexos vão pro S3»; «a sessão vai pro Redis, que a gente já tem no ElastiCache»; (2024-02-07, Thiago Fonseca): «atualização do RDS agendada pra quinta 22h, uns 10 min de indisponibilidade». `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20): «o limite de conexões do RDS já é uma preocupação hoje». `docs/postmortems/2022-04-12-deploy-travado.md` (2022-04-14): «O deploy é feito pela pipeline».
