# ADR-002: Monólito Laravel com telas em Blade, sem SPA

- Status: Accepted
- Data: 2019-04-02
- Decisores: Helena Duarte, Rafael Lima, Juliana Prado
- Relações: Relates to [ADR-009](ADR-009-api-rest-versionada-para-o-app-do-paciente.md)

## Contexto e problema

MVP com prazo de três meses e time de duas pessoas desenvolvendo. O escopo era agenda, cadastro de pacientes, marcação pela recepção, lembrete e relatório; app para o paciente ficou fora.

## Opções consideradas

- Monólito PHP/Laravel com telas renderizadas no servidor em Blade (escolhida).
- Back-end em Node com SPA em React (descartada: ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado).

## Decisão

Um monólito em PHP com Laravel, telas em Blade, sem front-end separado.

Motivos registrados: o time domina PHP e Laravel; com três meses não há espaço para aprender stack nova nem para manter dois projetos; as telas do MVP são formulários e listagens.

## Consequências

### Positivas

- Sem front-end separado nem build de JavaScript; o visual vem de um CSS em `public/css/painel.css`.
- Quando veio o app do paciente, a API foi colocada no mesmo monólito ([ADR-009](ADR-009-api-rest-versionada-para-o-app-do-paciente.md)).

### Negativas

- Com tudo em Blade, o app do paciente (2021) exigiu criar uma API.

## Divergências entre fontes

- `docs/ARQUITETURA.md` previa separar a agenda num microsserviço em 2020; o repositório não tem nada disso. Needs Input: nenhuma fonte registra se o plano foi abandonado nem por quê.

## Evidências

- Commits: `c5c258b` (2019-04-01) — projeto inicial (laravel 5.8); `92b00f0` (2019-04-01) — remove frontend do skeleton, vamos de blade puro; `5a498bb` (2019-04-04) — layout base do painel.
- Arquivos: `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `package.json` (removido), `routes/web.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): «com três meses de prazo, não há espaço para aprender stack nova nem para manter dois projetos (API + front)»; Rafael, na mesma ata: «pode fazer sentido rever no futuro se houver app ou front mais rico». `contexto/slack/arquitetura.md` (2021-02-17, Beatriz Nogueira): «vou precisar de uma API. hoje tudo é Blade, né?». `docs/ARQUITETURA.md` (julho de 2019): «Não existe front-end separado nem build de JavaScript».
- Observação sobre a data: o commit que remove o front-end do esqueleto (`92b00f0`) é de 2019-04-01, um dia antes da ata. A data da ADR é a da ata, que registra a decisão com motivos e alternativa.
