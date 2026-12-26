# ADR-013: Sessões no Redis

- Status: Accepted
- Data: 2021-08-10
- Decisores: Rafael Lima
- Relações: Depends on [ADR-011](ADR-011-migracao-da-producao-para-a-aws.md); Relates to [ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md); Relates to [ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md)

## Contexto e problema

Com duas instâncias atrás do balanceador e sessão em arquivo local, usuários eram deslogados ao trocar de instância.

## Opções consideradas

- Sessão no Redis que já existia no ElastiCache (escolhida).
- Needs Input: nenhuma fonte registra alternativas avaliadas.

## Decisão

`SESSION_DRIVER=redis`, usando a conexão Redis já existente.

## Consequências

### Positivas

- A sessão deixa de depender da instância; as duas voltaram ao balanceador.

### Negativas

- Needs Input: nenhuma fonte registra consequência negativa.

## Evidências

- Commits: `4e96d46` (2021-08-17) — feat: sessões no redis.
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Fato do mesmo commit: `4e96d46` também muda o padrão do cache de `file` para `redis` em `config/cache.php`; nenhuma fonte discute essa troca, e ela não faz parte desta decisão.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, Juliana Prado): «sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão»; (2021-08-10, Rafael Lima): «e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache»; «sessão é só SESSION_DRIVER=redis, usa a conexão que já existe».
