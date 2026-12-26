# ADR-010: Autenticação do app do paciente com Sanctum

- Status: Accepted
- Data: 2021-02-17
- Decisores: Rafael Lima, Beatriz Nogueira, Juliana Prado
- Relações: Amended by [ADR-015](ADR-015-schema-unico-com-tenant-id.md); Relates to [ADR-009](ADR-009-api-rest-versionada-para-o-app-do-paciente.md)

## Contexto e problema

A API do app precisava autenticar pacientes e permitir derrubar o acesso: paciente que perde o celular ou é bloqueado pela clínica.

## Opções consideradas

- JWT com tymon/jwt-auth (descartada: stateless é difícil de revogar; blacklist ou refresh reinventariam sessão sobre JWT).
- Laravel Sanctum (escolhida).

## Decisão

Sanctum: token opaco guardado no banco, um por dispositivo.

Em 2021-02-18 definiu-se que os tokens ficariam no schema da clínica e que o app mandaria o slug da clínica no login e no header `X-Clinica`. Esse ponto foi emendado pela [ADR-015](ADR-015-schema-unico-com-tenant-id.md): a clínica passou a sair do dono do token.

A configuração não define expiração dos tokens. Needs Input: nenhuma fonte registra a política de expiração.

## Consequências

### Positivas

- Revogar é apagar a linha do token.
- Pacote oficial do Laravel, uma dependência de terceiro a menos.

### Negativas

- Com o token no schema da clínica, e o paciente logando antes de se saber a clínica, o app precisou informá-la em header (até 2022-07-12).

## Evidências

- Commits: `4381c6b` (2021-03-02) — feat(api): instala sanctum; `e75f608` (2021-03-04) — feat(api): login do paciente por token; `9356b12` (2022-07-12) — fix(api): tenant identificado pelo dono do token.
- Arquivos: `config/sanctum.php`, `app/Models/Paciente.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, Juliana Prado): «jwt stateless é chato de revogar.»; (2021-02-17, Rafael Lima): «token opaco guardado no banco, revogar é apagar a linha»; «fechado: REST, /api/v1, Sanctum com um token por dispositivo»; (2021-02-18, Rafael Lima): «no schema da clínica. o app manda o slug da clínica no login e no header X-Clinica».
