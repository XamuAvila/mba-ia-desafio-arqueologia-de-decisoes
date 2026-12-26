# HLD — Horalis (estado atual)

Retrato do código no HEAD. O `docker-compose.yml` descreve o ambiente de **desenvolvimento**; a infraestrutura de produção não está no repositório (ver [Produção](#produção)). Diagramas: [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml), [C3](c4/horalis-c3.puml).

## Objetivo técnico

SaaS de agendamento para várias clínicas numa mesma instalação:

- painel web para a equipe da clínica (agenda, agendamentos, pacientes, anexos, lista de espera);
- API `/api/v1` para o app do paciente (horários livres, marcar, reagendar, listar, cancelar);
- lembrete automático de consulta por WhatsApp, com SMS como alternativa;
- isolamento dos dados por clínica e criptografia de CPF e notas clínicas.

## Arquitetura geral

Monólito Laravel 10 / PHP 8.2 com telas em Blade ([ADR-002](adrs/ADR-002-monolito-laravel-com-telas-blade.md)). Uma imagem (`horalis-app:dev`) roda em três processos: web (`app`), consumidor de fila (`worker`) e agendador (`scheduler`). Estado fora dos processos: PostgreSQL, Redis e armazenamento S3.

```
navegador / app do paciente → nginx → app (PHP-FPM) → postgres · redis · s3
scheduler → redis (fila) → worker → WhatsApp Cloud API / Twilio
```

### Produção

Fontes: produção na AWS com RDS, ElastiCache, aplicação e worker ([ADR-011](adrs/ADR-011-migracao-da-producao-para-a-aws.md)); anexos no S3 com bloqueio de acesso público e criptografia ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-temporaria.md)); duas instâncias atrás de balanceador (`docs/postmortems/2022-04-12-deploy-travado.md`, retrato de 2022).

**Needs Input / não está no repositório:** o ambiente de staging (o Slack o cita em `contexto/slack/arquitetura.md`, 2022-09-14 e 2023-07-05, sem descrevê-lo), número atual de instâncias, tamanho dos recursos, como o agendador roda, TLS, região, backup, gestão de segredos e pipeline de deploy. O postmortem de 2022 cita uma pipeline de deploy que não está no repositório, e nenhuma fonte diz onde ela fica nem quando foi criada.

## Componentes

### Contêineres (`docker-compose.yml`)

| Serviço | Imagem | Papel |
|---|---|---|
| `nginx` | nginx 1.27.5 | HTTP na porta 8080 do host, gzip, corpo até 20 MB, FastCGI para `app:9000` |
| `app` | `horalis-app:dev` (`docker/Dockerfile`, PHP 8.2 FPM) | painel e API; na subida espera o banco e roda `migrate --force` e `db:seed --force` (`docker/entrypoint.sh`) |
| `worker` | `horalis-app:dev` | `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` |
| `scheduler` | `horalis-app:dev` | `schedule:work` |
| `postgres` | PostgreSQL 16.15 | banco `horalis` (volume `postgres-data`) e `horalis_test` |
| `redis` | Redis 7.2 | fila, sessões, cache, locks e rate limit |
| `s3` | adobe/s3mock 4.7.0 | armazenamento de anexos: **em desenvolvimento**, substituto local do AWS S3 usado em produção ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-temporaria.md)); bucket `horalis-anexos`, porta 9090 |

`worker` e `scheduler` só sobem depois do healthcheck do `app`.

Escolhas: [PostgreSQL](adrs/ADR-001-postgresql-como-banco-de-dados.md), [fila Redis com worker](adrs/ADR-006-fila-redis-com-worker-para-lembretes.md), [interface de canais de lembrete](adrs/ADR-007-interface-canallembrete-para-canais-de-lembrete.md), [sessões no Redis](adrs/ADR-013-sessoes-no-redis.md), [anexos no S3](adrs/ADR-012-anexos-no-s3-com-url-temporaria.md).

### Módulos da aplicação (`app/`)

| Módulo | Responsabilidade |
|---|---|
| `Http/Controllers` | painel: `Auth/LoginController`, `AgendaController`, `AgendamentoController`, `AnexoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController` |
| `Http/Controllers/Api/V1` + `Http/Resources` | `AuthController`, `HorarioController`, `AgendamentoController`, `AgendamentoResource` |
| `Http/Middleware`, `Tenancy` | `IdentificarTenant` define o `TenantContext`; `BelongsToTenant`/`TenantScope` filtram e preenchem `tenant_id` |
| `Agenda/Disponibilidade` | horários livres, conflito, bloqueios e feriados (`config/feriados.php`) |
| `Anexos/ArmazenamentoAnexos` | grava no disco `s3` e gera URL temporária |
| `Criptografia/HashCpf`, `Rules/Cpf` | hash com chave para busca e validação de CPF |
| `Lembretes` | interface `CanalLembrete` ([ADR-007](adrs/ADR-007-interface-canallembrete-para-canais-de-lembrete.md)), `FabricaDeCanais`, `CanalComFallback`, `Canais/{WhatsAppCloud,SmsTwilio,LogCanal}`, `Telefone` |
| `Jobs`, `Console` | `EnviarLembreteAgendamento`; `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar` |
| `Events`, `Listeners` | `AgendamentoStatusAlterado` → `RegistrarMudancaDeStatus`, `AvisarListaEspera` (síncronos) |

## Fluxo de requisição

### Painel web

1. Navegador → `nginx` → `app`.
2. Grupo `web`: cookies, sessão (Redis), CSRF; depois `auth` (guard `web`, usuário em `users`).
3. `tenant` (`IdentificarTenant`): carrega a clínica de `users.tenant_id` e define o `TenantContext`; sem usuário responde 401, sem clínica 403.
4. Controller → models com escopo de clínica → view Blade.
5. Download de anexo: `GET /anexos/{id}` redireciona para URL pré-assinada (10 min); o navegador baixa direto do S3.

### API `/api/v1`

1. App → `nginx` → `app`; grupo `api` com limite de 60 requisições/min por usuário ou IP.
2. `POST auth/token`: a clínica vem do slug `clinica` no corpo; valida e-mail e senha do paciente e devolve um token Sanctum ([ADR-010](adrs/ADR-010-autenticacao-do-app-com-sanctum.md)).
3. Demais rotas: `auth:sanctum` + `tenant`; a clínica sai do paciente dono do token.
4. `POST agendamentos`: numa transação com `lockForUpdate` no profissional, checa conflito (409) e se o horário está na agenda (422); com `reagendar_de`, cancela o anterior.

Mudança de status (painel, cancelamento ou reagendamento pela API) dispara `AgendamentoStatusAlterado`: grava log e, se cancelado, marca `avisado_em` nas entradas compatíveis da lista de espera.

### Lembrete: scheduler → fila → worker → WhatsApp/SMS

1. `scheduler` roda `lembretes:enfileirar` a cada 10 min (`withoutOverlapping`).
2. O comando percorre as clínicas, seleciona agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` que começam nas próximas 24 h (fuso da clínica) e, com um lock de 1 h no cache por agendamento, despacha `EnviarLembreteAgendamento` na fila `notificacoes`.
3. `worker` consome; o job ignora agendamento inativo ou já avisado e monta a mensagem (com link de teleconsulta, se houver).
4. `CanalComFallback`: WhatsApp se `aceita_whatsapp` e há telefone ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)); sem aceite ou com erro, SMS ([ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). Cada chamada tem timeout de 10 s.
5. Sucesso grava `lembrete_enviado_em`. Falha em todos os canais lança `FalhaNoEnvioDoLembrete`: 3 tentativas (backoff 30/120/300 s, timeout do job 30 s) e depois `failed_jobs`.

Com `LEMBRETES_WHATSAPP_DRIVER`/`LEMBRETES_SMS_DRIVER=log` (padrão), o canal apenas escreve no log.

## Modelo de dados

PostgreSQL, um único schema, clínicas separadas por `tenant_id` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)). Fonte: `database/migrations`.

| Tabela | Colunas principais | `tenant_id` |
|---|---|---|
| `tenants` | `nome`, `slug` (único), `timezone` | é a própria clínica |
| `users` | `name`, `email` (único global), `password` (hash), `papel` | obrigatório, sem FK |
| `profissionais` | `nome`, `especialidade`, `registro`, `ativo` | anulável |
| `servicos` | `nome`, `duracao_minutos` | anulável |
| `disponibilidades` | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | anulável |
| `bloqueios` | `profissional_id` (nulo = clínica toda), `data`, `data_fim` | anulável |
| `pacientes` | `nome`, **`cpf` (criptografado)**, `cpf_hash`, `telefone`, `email` (único por clínica), `senha` (hash), `aceita_whatsapp` | anulável |
| `agendamentos` | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status`, **`notas_clinicas` (criptografado)**, `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | anulável |
| `anexos` | `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | anulável |
| `lista_espera` | `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `avisado_em` | obrigatório |
| `personal_access_tokens` | token Sanctum, dono polimórfico, `expires_at` | não tem |
| `failed_jobs` | jobs que esgotaram as tentativas | não tem |
| `password_resets` | sem uso no código | não tem |

- `status`: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`.
- `inicio`/`fim` não carregam fuso; são interpretados no fuso da clínica.
- CPF e notas usam o cast `encrypted` (AES-256-CBC com `APP_KEY`); a busca por CPF usa `cpf_hash`, HMAC-SHA256 com `CPF_HASH_KEY` ([ADR-014](adrs/ADR-014-criptografia-de-campos-pessoais-com-hash-do-cpf.md)).
- Anexos ficam no S3 em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}`.

## Interfaces públicas

### Painel web (`routes/web.php`)

| Método e rota | Acesso |
|---|---|
| `GET /health` | aberto |
| `GET`/`POST /login` | visitante |
| `POST /logout` | autenticado |
| `GET /`, `GET /agenda` | equipe |
| `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status` | equipe |
| `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` | equipe |
| `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes` | equipe |
| `GET /profissionais`, `GET /lista-espera` | equipe |

### API v1 (`routes/api.php`, JSON)

Versão na URL ([ADR-009](adrs/ADR-009-api-rest-versionada-para-o-app-do-paciente.md)). Só existe a v1. Autenticação: `Authorization: Bearer <token>`.

| Método e rota | Entrada | Resposta |
|---|---|---|
| `POST /api/v1/auth/token` | `email`, `senha`, `clinica`, `dispositivo?` | 201 token; 422 |
| `GET /api/v1/horarios` | `profissional_id`, `servico_id`, `data` | horários `HH:MM` livres |
| `GET /api/v1/agendamentos` | — | do paciente, 20 por página |
| `POST /api/v1/agendamentos` | `profissional_id`, `servico_id`, `inicio`, `convenio?`, `reagendar_de?` | 201; 409; 422 |
| `DELETE /api/v1/agendamentos/{id}` | — | 204 (muda status para `cancelado`) |

A API não lista profissionais nem serviços. Needs Input: como o app obtém esses ids não está no repositório.

### CLI

`lembretes:enfileirar` (agendado), `relatorios:faltas {clinica} --mes=AAAA-MM` e `pacientes:criptografar` (manuais).

### Provedores externos

| Provedor | Uso | Protocolo / configuração |
|---|---|---|
| Meta WhatsApp Cloud API | lembrete por template | HTTPS/JSON em `graph.facebook.com/v18.0`; `WHATSAPP_*` |
| Twilio | lembrete por SMS | HTTPS (formulário, Basic Auth) em `api.twilio.com`; `TWILIO_*` |
| Sentry | erros | SDK `sentry/sentry-laravel`; `SENTRY_LARAVEL_DSN` |

As chaves de lembrete são lidas em `config/lembretes.php`. O S3 não entra nesta tabela: o bucket de anexos é armazenamento da própria Horalis, dentro da fronteira do sistema (contêiner `s3` no [C2](c4/horalis-c2.puml); s3mock em desenvolvimento, AWS S3 em produção; configuração `AWS_*`).

## Escalabilidade

- `app` não guarda estado local (sessão e cache no Redis, anexos no S3), o que permite várias instâncias atrás de um balanceador ([ADR-013](adrs/ADR-013-sessoes-no-redis.md), [ADR-012](adrs/ADR-012-anexos-no-s3-com-url-temporaria.md)).
- O envio dos lembretes roda no `worker`, fora da requisição; ele pode ser replicado, pois fila e locks são compartilhados. O compose sobe um de cada.
- `scheduler` usa `withoutOverlapping`, mas não `onOneServer()`: com réplicas, cada uma dispara o comando (o lock por agendamento evita o despacho duplicado).
- Um banco e um schema para todas as clínicas; `tenant_id` indexado; migration única por deploy ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)).
- Pontos que crescem com o volume: `lembretes:enfileirar` percorre as clínicas em sequência a cada 10 min; `/agendamentos/novo` carrega todos os pacientes da clínica; `/profissionais` e `/lista-espera` não paginam.

## Segurança

| Tema | Como está |
|---|---|
| Autenticação da equipe | sessão no Redis, senha bcrypt, CSRF, ID de sessão regenerado no login, cookie `HttpOnly` e `SameSite=Lax` |
| Autenticação do paciente | token Sanctum por dispositivo ([ADR-010](adrs/ADR-010-autenticacao-do-app-com-sanctum.md)) |
| Autorização | por clínica; não há controle por papel |
| Isolamento | escopo global por `tenant_id`, validações `exists`/`unique` filtradas pela clínica, teste em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` |
| Dados sensíveis | CPF e notas criptografados na aplicação; `cpf`, `cpf_hash` e `senha` ocultos na serialização |
| Anexos | pdf, jpg, png ou txt até 10 MB; download só por URL pré-assinada de 10 min |
| Borda | limite de 60/min na API; CORS de `api/*` aberto a qualquer origem; nginx nega arquivos ocultos |

## Observabilidade

- Logs do Laravel em `stderr` (`.env.example`); o nginx mantém log de acesso padrão.
- Eventos logados: mudança de status (com `tenant_id` e usuário), aviso de lista de espera, falha de canal de lembrete.
- Sentry recebe as exceções não tratadas (`app/Exceptions/Handler.php`); PII e bindings SQL desligados por padrão; `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`.
- `GET /health` responde o JSON fixo `{"status":"ok"}` (`routes/web.php`), sem checar banco, Redis ou S3. Por estar no grupo `web`, a requisição passa pela sessão no Redis, mas isso não é uma verificação de saúde.
- Healthchecks no compose: `app` (boot concluído), `postgres`, `redis`. `nginx`, `worker`, `scheduler` e `s3` não têm.
- Jobs perdidos ficam em `failed_jobs`. Não há métricas nem alertas no repositório.

## Riscos

Observados no código e nos rastros. Nada aqui foi corrigido.

### Isolamento, segurança e privacidade

| # | Risco | Evidência |
|---|---|---|
| R1 | O job de lembrete não define o `TenantContext`: no `worker` o escopo por clínica fica desligado, e o teste de isolamento não cobre jobs (a ata de 2022-05-20 previa as duas coisas) | `app/Jobs/EnviarLembreteAgendamento.php`, `827b1b7`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` |
| R2 | O escopo só age com contexto ativo; CLI, SQL cru e `DB::table` dependem de filtro manual | `app/Tenancy/TenantScope.php`, `396964c` |
| R3 | `tenant_id` anulável nas 7 tabelas migradas | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `08fab1a` |
| R4 | Sem autorização por papel: `User::ehAdmin()` não é usado e todo usuário da clínica vê notas clínicas | `app/Models/User.php`, `routes/web.php`, `resources/views/pacientes/show.blade.php` |
| R5 | Tokens Sanctum sem expiração e sem rota ou código que os revogue, embora revogar tenha motivado a escolha. Needs Input: política de expiração | `config/sanctum.php`, `routes/api.php`, `4381c6b` |
| R6 | Login do painel sem limite de tentativas | `routes/web.php`, `app/Http/Controllers/Auth/LoginController.php` |
| R7 | Nenhum proxy é confiável (`$proxies` sem valor): atrás de balanceador, IP e esquema HTTPS do cliente se perdem, e o limite por IP vira compartilhado. O ajuste `'*'` de `69b2887` sumiu no upgrade ([ADR-011](adrs/ADR-011-migracao-da-producao-para-a-aws.md)) | `app/Http/Middleware/TrustProxies.php`, `40d1dc9` |
| R8 | A busca por CPF usa `GET`: o CPF vai na URL e tende a aparecer em logs de acesso, apesar de criptografado no banco | `resources/views/pacientes/index.blade.php`, `routes/web.php`, `98ff77d` |
| R9 | `APP_KEY` e `CPF_HASH_KEY` de desenvolvimento versionadas; sem `CPF_HASH_KEY` o hash usa chave vazia sem erro | `.env.example`, `d1d3c8e`, `app/Criptografia/HashCpf.php` |
| R10 | Sem rotação de chave: `pacientes:criptografar` trata o que não decifra como texto puro, e com outra `APP_KEY` cifraria de novo os dados | `app/Console/Commands/CriptografarDadosPacientes.php` |
| R11 | A ata pede confirmar a conversão de CPF e notas; não há registro da confirmação | [ADR-014](adrs/ADR-014-criptografia-de-campos-pessoais-com-hash-do-cpf.md), `1896d92` |
| R12 | O entrypoint roda `db:seed` na subida: um banco vazio recebe clínicas de demonstração com senha `password`. Needs Input: se a produção usa esta imagem | `docker/entrypoint.sh`, `database/seeders/DatabaseSeeder.php`, `eff7ee9` |

### Agenda e lembretes

| # | Risco | Evidência |
|---|---|---|
| R13 | Marcação pelo painel sem lock nem transação: concorrência pode gerar horário duplo. Também não valida faixa de atendimento, data passada nem profissional ativo | `app/Http/Controllers/AgendamentoController.php`; a API usa lock desde `7be0a67` |
| R14 | Status muda sem regra de transição: reativar um cancelado não checa conflito, e o `DELETE` da API cancela até `realizado`/`faltou`, distorcendo o relatório de faltas | `app/Models/Agendamento.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php` |
| R15 | Feriados móveis cadastrados só para 2019 e 2020 | `config/feriados.php`, `20ed8e7` |
| R16 | Lista de espera: não há rota para incluir paciente, e o "aviso" só grava `avisado_em` e um log; ninguém é notificado | `routes/web.php`, `routes/api.php`, `app/Listeners/AvisarListaEspera.php`, `3f24942` |
| R17 | Driver `log` é o padrão: sem as variáveis de driver, nada é enviado, o agendamento fica marcado como avisado e telefone e mensagem vão para o log | `config/lembretes.php`, `app/Lembretes/Canais/LogCanal.php`, `16d93d2` |
| R18 | `lembrete_enviado_em` é gravado depois do envio: reentrega do job pode duplicar a mensagem | `app/Jobs/EnviarLembreteAgendamento.php`, `83763e2` |
| R19 | Telefone sem DDD recebe `11`, inclusive em clínica de outra região | `app/Lembretes/Telefone.php`, `13eb367` |
| R20 | Aceite de WhatsApp só no cadastro pelo painel; a API não grava e não há edição de paciente, logo não há como revogar o aceite nem trocar a senha do app. O anúncio de 2023 dizia que o aceite entraria no app «na próxima versão»; Needs Input: nenhuma fonte registra se entrou | `app/Http/Controllers/PacienteController.php`, `routes/web.php`, `e1dc55f` |

### Contrato e operação

| # | Risco | Evidência |
|---|---|---|
| R21 | O contrato da v1 mudou sem v2: `profissional_id` e `servico_id` viraram objetos, e versões antigas do app ficam instaladas | `5da94bb`, `app/Http/Resources/AgendamentoResource.php` |
| R22 | Não há comando nem tela para criar clínica, usuário, profissional, serviço, disponibilidade ou bloqueio; só o seed (`tenants:criar` saiu sem substituto) | `827b1b7`, `database/seeders/ClinicaBemEstarSeeder.php` |
| R23 | Produção não é reproduzível a partir do repositório (sem infraestrutura como código nem pipeline) | `docker-compose.yml`, `cad4e26` |
| R24 | Ações do postmortem sem registro de execução (pausar o `worker` no deploy; alerta de erros no Sentry) | `docs/postmortems/2022-04-12-deploy-travado.md` |
| R25 | `docs/ARQUITETURA.md` é de julho de 2019 e não descreve o sistema atual; quem o ler como vigente (pessoa ou agente) erra | `docs/ARQUITETURA.md` |
