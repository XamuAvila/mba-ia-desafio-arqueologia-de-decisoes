# ADR-001: PostgreSQL como banco de dados

- Status: Accepted
- Data: 2019-04-01
- Decisores: Rafael Lima

## Contexto e problema

A Horalis começou como um MVP de agendamento para três clínicas parceiras e precisava de um banco de dados. O banco já estava configurado no projeto inicial; a ata do kickoff, no dia seguinte, apenas o registra.

## Opções consideradas

- PostgreSQL (escolhida).
- Needs Input: nenhuma fonte registra quais outros bancos foram avaliados.

## Decisão

Usar PostgreSQL. O projeto inicial já traz `DB_CONNECTION=pgsql` e o serviço `postgres:11` no compose. As atualizações posteriores de versão (13, 15, 16) não mudam a decisão.

Needs Input: nenhuma fonte registra por que o PostgreSQL foi escolhido.

## Consequências

### Positivas

- O isolamento entre clínicas adotado em seguida usou schemas do próprio PostgreSQL, dentro do mesmo banco, com troca do `search_path` (`7a4da6a`; [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)).

### Negativas

- Needs Input: nenhuma fonte atribui consequência negativa à escolha do PostgreSQL.

## Evidências

- Commits: `c5c258b` (2019-04-01) — projeto inicial (laravel 5.8); `7a4da6a` (2019-05-08) — schema por clinica; `ea99585` (2022-01-18) — chore(infra): postgres 13 no compose; `3962b4f` (2023-04-11) — chore(infra): redis 7 e postgres 15; `c83bd4a` (2024-05-14) — chore(infra): postgres 16.
- Arquivos: `config/database.php`, `docker-compose.yml`, `.env.example`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): «Banco: Postgres (o Rafael já deixou configurado)»; `docs/ARQUITETURA.md` (julho de 2019, Rafael): «O banco é PostgreSQL.»
