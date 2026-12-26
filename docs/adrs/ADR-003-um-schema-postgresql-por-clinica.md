# ADR-003: Um schema PostgreSQL por clínica

- Status: Superseded
- Data: 2019-04-02
- Decisores: Helena Duarte, Rafael Lima, Juliana Prado (orientação do advogado Dr. Otávio)
- Relações: Superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id.md); Depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guarda dados de saúde, que a LGPD trata como sensíveis. O advogado recomendou isolar os dados de cada clínica da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

- Um schema por clínica (escolhida).
- Banco único com coluna `clinica_id` filtrada nas consultas (descartada: basta uma consulta sem o filtro para mostrar dados de outra clínica).

## Decisão

Cada clínica ganha o schema `clinica_<slug>` com as mesmas tabelas; `public` guarda `tenants` e `users`. Um middleware troca o `search_path` conforme o usuário logado; `tenants:migrate` roda as migrations em todos os schemas e `tenants:criar` cria clínica nova.

## Consequências

### Positivas

- Uma consulta esquecida sem filtro não enxerga outra clínica.

### Negativas

- Exigiu um jeito próprio de rodar migrations em todos os schemas e de criar o schema de cada clínica nova.
- Migration de tabela de clínica tinha de ir para `database/migrations/tenant`; na pasta normal, a tabela é criada só no `public` e a tela quebra.
- O tempo de deploy cresce com o número de clínicas: em 12/04/2022, a migration levou cerca de 5h30 em 380 schemas, com erro 500 nas clínicas ainda não migradas. Foi o que levou à [ADR-015](ADR-015-schema-unico-com-tenant-id.md).

## Evidências

- Commits: `3b304c1` (2019-05-06) — wip tenancy; `7a4da6a` (2019-05-08) — schema por clinica; `797ec44` (2019-05-10) — comando tenants:migrate; `a9fcba1` (2019-05-14) — ajustes na agenda; `47031f4` (2019-05-17) — tenants:criar; `827b1b7` (2022-06-28) — refactor: remove schema por clínica.
- Arquivos: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/tenant` (removidos).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): «Com schemas separados, uma consulta esquecida não enxerga outra clínica.»; `docs/ARQUITETURA.md` (julho de 2019): «O isolamento por schema existe por causa da LGPD.»; `docs/postmortems/2022-04-12-deploy-travado.md` (2022-04-14): «O tempo total é a soma do tempo de cada schema, e cresce com o número de clínicas.»
