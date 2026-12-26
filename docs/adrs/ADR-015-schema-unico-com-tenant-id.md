# ADR-015: Schema único com tenant_id e escopo global

- Status: Accepted
- Data: 2022-05-20
- Decisores: Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- Relações: Supersedes [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md); Amends [ADR-010](ADR-010-autenticacao-do-app-com-sanctum.md); Depends on [ADR-014](ADR-014-criptografia-de-campos-pessoais-com-hash-do-cpf.md)

## Contexto e problema

Em 12/04/2022 o `tenants:migrate` levou 5h30 em 380 schemas, com clínicas em erro 500. O tempo de migration cresce com o número de clínicas (previsão de mais de 600 até o fim de 2023) e o deploy passa por um estado misto.

## Opções consideradas

- Schema por clínica com migrations em paralelo (descartada: cerca de 50 minutos em teste, mas o tempo segue crescendo, há estado misto e a carga do banco limita o paralelismo).
- Um banco por clínica (descartada: piora a migração, o custo e a gestão de conexões).
- Schema único com Row Level Security (descartada: conflita com o pool de conexões e ninguém do time dominava RLS; pode ser revisitada).
- Schema único com `tenant_id` e escopo global na aplicação (escolhida).

## Decisão

Tabelas de clínica no schema `public` com `tenant_id`; a trait `BelongsToTenant` aplica o escopo global e preenche o campo na criação; um middleware identifica a clínica pelo usuário logado ou pelo dono do token. Na API, `827b1b7` identificava a clínica primeiro por um cabeçalho (`IdentificarTenantPorCabecalho`); `9356b12` (2022-07-12) passou a usar o dono do token, como a ata previa. Migrations voltam a ser `php artisan migrate`. A unificação só começou depois da criptografia por campo ([ADR-014](ADR-014-criptografia-de-campos-pessoais-com-hash-do-cpf.md)).

Motivo: o deploy. A migration roda uma vez só e não há mais estado misto.

## Consequências

### Positivas

- Uma migration por deploy, independentemente do número de clínicas.
- Menos conexões e metadados; a conta do RDS caiu (efeito colateral, não motivo).

### Negativas

- Consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica; a mitigação é testes de isolamento e revisão obrigatória.
- A separação física deixa de existir.
- O comando de cópia não leva os tokens do app: os pacientes precisam entrar de novo.
- A reescrita do comando de lembretes na unificação fez os lembretes saírem 3 horas adiantados, corrigido em 2022-11-08.

## Divergências entre fontes

- **Motivo.** A ata (2022-05-20) diz que o motivo é o deploy e que economia «Não foi motivo da escolha». No Slack (2023-10-17), Helena afirma que a unificação «foi pra economizar no RDS» e Thiago confirma que a conta caiu. Adotada a ata: é contemporânea, redigida por um dos decisores e nega expressamente a outra versão; o postmortem corrobora o problema de deploy. A mensagem de 2023 é posterior, de quem não estava na reunião, e a confirmação de Thiago trata da queda da conta.
- **Jobs.** A ata diz que os jobs carregam o `tenant_id` no payload; `827b1b7` removeu `$tenantId` do construtor de `EnviarLembreteAgendamento`, e o job leva só o `agendamentoId`. Adotado o código. Needs Input: por que o payload mudou.

## Evidências

- Commits: `396964c` (2022-06-07) — escopo global de tenant; `e75b0d0` (2022-06-08) — middleware IdentificarTenant; `08fab1a` (2022-06-09) — tabelas no schema public com tenant_id; `f60eb60` (2022-06-14) — comando para copiar os dados; `f61f605` (2022-06-21) — test: isolamento entre clínicas; `827b1b7` (2022-06-28) — remove schema por clínica; `9356b12` (2022-07-12) — tenant pelo dono do token; `81c9949` (2022-11-08) — fix: lembretes saindo 3h adiantados.
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (removido), `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php` (removido), `app/Jobs/EnviarLembreteAgendamento.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20): «A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto»; «os jobs carregam o `tenant_id` no payload». `docs/postmortems/2022-04-12-deploy-travado.md` (2022-04-14): «Migration por schema, em sequência.». `contexto/slack/geral.md` (2023-10-17, Helena Duarte): «a unificação do banco foi pra economizar no RDS»; (2022-11-08, Marcos Teixeira): «isso veio na reescrita do comando na unificação, em junho?».
