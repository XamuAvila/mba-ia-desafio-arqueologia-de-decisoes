# ADR-009: API REST versionada na URL (/api/v1) para o app do paciente

- Status: Accepted
- Data: 2021-02-17
- Decisores: Rafael Lima, Beatriz Nogueira, Marcos Teixeira
- Relações: Relates to [ADR-002](ADR-002-monolito-laravel-com-telas-blade.md); Relates to [ADR-010](ADR-010-autenticacao-do-app-com-sanctum.md)

## Contexto e problema

O app do paciente precisava ver horários livres, marcar, listar e cancelar. O sistema só tinha telas Blade. App de loja não permite forçar atualização: versões antigas ficam meses instaladas.

## Opções consideradas

- REST com a versão na URL (escolhida).
- Versão no header (descartada: na URL é mais fácil de ver no log e de rotear; no app é só a base URL).
- GraphQL, previsto em 2019 em `docs/ARQUITETURA.md`. Needs Input: nenhuma fonte registra se foi reconsiderado em 2021 nem por que saiu.

## Decisão

API REST com a versão na URL (prefixo /api/v1), no mesmo monólito, em `routes/api.php`. O contrato não pode quebrar: mudança grande vira /api/v2, com a v1 viva até os pacientes atualizarem.

Needs Input: nenhuma fonte registra alternativa a colocar a API no mesmo monólito.

## Consequências

### Positivas

- Em 2023, o app 3.0 continuava usando /api/v1, sem precisar de v2.

### Negativas

- A v1 precisa continuar no ar enquanto houver app antigo, mesmo que surja uma v2.

## Divergências entre fontes

- API: `docs/ARQUITETURA.md` (2019) previa GraphQL; o Slack de 2021 decide REST. Adotado o Slack: é o registro da decisão e bate com o código; o documento listava GraphQL só como próximo passo, nunca implementado.
- Contrato: a decisão diz «a gente não pode quebrar contrato», mas em 2021-10-05 (`5da94bb`) os campos `profissional_id` e `servico_id` da resposta viraram objetos `profissional` e `servico`, ainda na v1. Needs Input: nenhuma fonte explica por que sem v2.

## Evidências

- Commits: `e75f608` (2021-03-04) — feat(api): login do paciente por token; `c1f87bc` (2021-03-09) — horários livres; `5d1b376` (2021-03-11) — agendamentos do paciente; `b267361` (2021-03-17) — cancelamento pelo app; `4f09b9c` (2021-03-23) — test(api): endpoints da v1; `5da94bb` (2021-10-05) — dados do profissional e do serviço no agendamento.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, Beatriz Nogueira): «app de loja não dá pra forçar atualização»; «então a gente não pode quebrar contrato. se mudar muito, vira /api/v2»; (2021-02-17, Rafael Lima): «tudo blade. a api mora no mesmo monolito, em routes/api.php»; (2023-08-01, Beatriz Nogueira): «o app 3.0 continua usando /api/v1, não precisou de v2». `docs/ARQUITETURA.md` (julho de 2019): «consumindo uma API GraphQL».
