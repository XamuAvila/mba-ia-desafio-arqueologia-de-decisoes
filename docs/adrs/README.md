# Decisões de arquitetura da Horalis

Registro das decisões arquiteturais tomadas entre 2019 e 2023, reconstruídas em 2026 a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Cada ADR cita as evidências em que se apoia, e o que as fontes não respondem está marcado como `Needs Input`.

Para saber o que vale hoje, leia as ADRs com status `Accepted` e siga as relações `amends`; as `Superseded` ficam como histórico. O retrato do sistema atual está no [HLD](../HLD.md).

## Linha do tempo

| Nº | Título | Status | Data | Link |
|---|---|---|---|---|
| ADR-001 | PostgreSQL como banco de dados | Accepted | 2019-04-01 | [ADR-001](ADR-001-postgresql-como-banco-de-dados.md) |
| ADR-002 | Monólito Laravel com telas em Blade, sem SPA | Accepted | 2019-04-02 | [ADR-002](ADR-002-monolito-laravel-com-telas-blade.md) |
| ADR-003 | Um schema PostgreSQL por clínica | Superseded | 2019-04-02 | [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md) |
| ADR-004 | Hospedagem de produção em VPS única | Superseded | 2019-04-02 | [ADR-004](ADR-004-hospedagem-em-vps-unica.md) |
| ADR-005 | Envio síncrono dos lembretes no comando agendado | Superseded | 2019-06-03 | [ADR-005](ADR-005-envio-sincrono-dos-lembretes-no-comando-agendado.md) |
| ADR-006 | Fila Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | [ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md) |
| ADR-007 | Interface CanalLembrete para canais de lembrete | Accepted | 2020-03-10 | [ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md) |
| ADR-008 | SMS via Twilio como canal de lembrete | Accepted | 2020-03-10 | [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) |
| ADR-009 | API REST versionada na URL (/api/v1) para o app do paciente | Accepted | 2021-02-17 | [ADR-009](ADR-009-api-rest-versionada-para-o-app-do-paciente.md) |
| ADR-010 | Autenticação do app do paciente com Sanctum | Accepted | 2021-02-17 | [ADR-010](ADR-010-autenticacao-do-app-com-sanctum.md) |
| ADR-011 | Migração da produção da VPS para a AWS | Accepted | 2021-06-07 | [ADR-011](ADR-011-migracao-da-producao-para-a-aws.md) |
| ADR-012 | Anexos no S3 com URL temporária | Accepted | 2021-08-10 | [ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md) |
| ADR-013 | Sessões no Redis | Accepted | 2021-08-10 | [ADR-013](ADR-013-sessoes-no-redis.md) |
| ADR-014 | Criptografia de CPF e notas clínicas, com hash do CPF para busca | Accepted | 2022-05-04 | [ADR-014](ADR-014-criptografia-de-campos-pessoais-com-hash-do-cpf.md) |
| ADR-015 | Schema único com tenant_id e escopo global | Accepted | 2022-05-20 | [ADR-015](ADR-015-schema-unico-com-tenant-id.md) |
| ADR-016 | WhatsApp Cloud API como canal principal, com fallback para SMS | Accepted | 2023-09-12 | [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) |

## Relações entre as ADRs

Cada seta corresponde a um par relacionado nos metadados das ADRs e sai da ADR que declara a relação. Quando as duas ADRs do par declaram relações diferentes, a seta leva a mais forte (`depends on` antes de `relates to`). Linhas sem ponta são `relates to`.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>PostgreSQL"]
    ADR002["ADR-002<br/>Monólito Blade"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>VPS única"]
    ADR005["ADR-005<br/>Envio síncrono"]
    ADR006["ADR-006<br/>Fila Redis e worker"]
    ADR007["ADR-007<br/>Interface CanalLembrete"]
    ADR008["ADR-008<br/>SMS via Twilio"]
    ADR009["ADR-009<br/>API REST v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Sessões no Redis"]
    ADR014["ADR-014<br/>Criptografia de campos"]
    ADR015["ADR-015<br/>Schema único"]
    ADR016["ADR-016<br/>WhatsApp com fallback"]

    ADR003 -.->|depends on| ADR001
    ADR002 ---|relates to| ADR009
    ADR006 -->|supersedes| ADR005
    ADR005 ---|relates to| ADR008
    ADR007 -.->|depends on| ADR006
    ADR008 -.->|depends on| ADR007
    ADR009 ---|relates to| ADR010
    ADR011 -->|supersedes| ADR004
    ADR012 -.->|depends on| ADR011
    ADR013 -.->|depends on| ADR011
    ADR012 ---|relates to| ADR013
    ADR013 ---|relates to| ADR006
    ADR015 -->|supersedes| ADR003
    ADR015 -->|amends| ADR010
    ADR015 -.->|depends on| ADR014
    ADR016 -->|amends| ADR008
    ADR016 -.->|depends on| ADR007
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Uma decisão pede ADR quando é **estrutural** (muda componentes, fronteiras ou o fluxo do sistema), **evidente** (aparece como escolha, nas fontes ou no código, e não como efeito de um padrão) e **estável** (tende a permanecer). Os candidatos abaixo falham em pelo menos um.

| Candidato | Evidência | Estrutural | Evidente | Estável | Por que ficou de fora |
|---|---|---|---|---|---|
| Busca de pacientes com Scout e Meilisearch (prova de conceito) | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Sim: traria um serviço novo | Sim: discutida no Slack | Não: teste com prazo, revertido | Experimento que não passou no próprio teste e não existe no sistema |
| Troca do php-cs-fixer pelo Pint | `d747518`, `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Não: só formatação | Sim | Sim | Ferramenta de estilo, sem efeito na arquitetura |
| Upgrades de Laravel e PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | Não: mesma estrutura | Sim | Não: cada versão é trocada pela seguinte | Manutenção de dependências, sem alternativa avaliada |
| Versões do PostgreSQL e do Redis e tags fixas no compose | `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc` | Não | Sim | Não: mudam a cada atualização | Configuração; a escolha do banco está na [ADR-001](ADR-001-postgresql-como-banco-de-dados.md) |
| Timeout, tentativas e backoff do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Não: parâmetros do job | Sim | Não: ajuste reversível em poucas linhas | Afinação da fila, citada como consequência na [ADR-006](ADR-006-fila-redis-com-worker-para-lembretes.md) |
| Sentry para erros | `2bc64ae`, `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md` | Não: biblioteca ligada por configuração, trocável sem mudar componentes | Não: nenhuma fonte registra uma escolha, só o uso | Sim | Integração de apoio; descrita no HLD (observabilidade) e no C1 |
| Evento de mudança de status do agendamento | `8aad4ed`, `9c5c3ab`, `3f24942` | Não: padrão interno do monólito, com listeners síncronos (log e lista de espera) | Não: sem rastro | Sim | Organização de código, sem mudança de fronteira |
| Remoção do canal de e-mail dos lembretes | `16d93d2`, `5b4aca3`, `9ca4b39` | Não: remove código que já não era usado | Sim | Sim | Limpeza posterior à cadeia da [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md), não uma decisão nova |
| Cache no Redis | `4e96d46` | Não: troca de driver sobre o Redis que o sistema já usava | Não: nenhuma fonte discute | Sim | Uma linha de configuração no mesmo commit das sessões |
| Lock no banco e resposta 409 ao marcar pela API | `7be0a67` | Não: local a um controller | Não: sem rastro | Sim | Correção de concorrência |
| Serviço de disponibilidade da agenda | `e3b2252`, `a09664a`, `8cd4f7d` | Não: refatoração dentro do monólito | Sim | Sim | Entra como componente no C3, não como decisão |
| Entrypoint e bucket do ambiente de desenvolvimento | `eff7ee9`, `23ac85a`; `contexto/slack/arquitetura.md` (2025-03-11) | Não: não afeta a produção | Sim | Sim | Conveniência de ambiente local |
| Planos de 2019 nunca implementados: microsserviço da agenda e API GraphQL | `fd9a487`, `dd800dc`; `docs/ARQUITETURA.md` («Próximos passos») | Sim, se tivessem saído do papel | Não: são planos, sem código | Não: nunca valeram | Não há decisão implementada; o GraphQL aparece como alternativa na [ADR-009](ADR-009-api-rest-versionada-para-o-app-do-paciente.md) |
| Anexos em disco local e sessão em arquivo (2019) | `33e9bfb`; `docs/ARQUITETURA.md` | Sim: definiam onde ficava o estado | Não: padrões do framework, sem escolha registrada | Não: trocados em 2021 | Aparecem como contexto das ADRs [012](ADR-012-anexos-no-s3-com-url-temporaria.md) e [013](ADR-013-sessoes-no-redis.md) |
| Regras de deploy (fora do horário comercial, nunca na sexta) | `a3612e0`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md` (2020-02-14 e 2020-11-27) | Não: processo operacional | Sim | Sim | Regra de trabalho do time, não arquitetura |

## Caso-limite mantido como ADR: sessões no Redis

Pelo tamanho da mudança, a [ADR-013](ADR-013-sessoes-no-redis.md) poderia parecer só configuração, e o próprio Slack diz «sessão é só SESSION_DRIVER=redis». Ela fica porque passa nos três: é estrutural, pois tira da instância o último estado junto com os anexos e permite mais de uma instância atrás do balanceador; é evidente, registrada no Slack de 2021-08-10 e no commit `4e96d46`; e é estável, pois continua valendo no HEAD.
