# ADR-016: WhatsApp Cloud API como canal principal, com fallback para SMS

- Status: Accepted
- Data: 2023-09-12
- Decisores: Rafael Lima, Juliana Prado; Needs Input: nenhuma fonte registra a reunião ou os demais decisores
- Relações: Amends [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md); Depends on [ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)

## Contexto e problema

O SMS funcionava, mas é caro por mensagem e lido bem menos que o WhatsApp. Um piloto em 40 clínicas (julho e agosto de 2023) baixou as faltas de 18% para 11%.

## Opções consideradas

- Ficar só no SMS (descartada: custo por mensagem e menor leitura).
- WhatsApp por um BSP (descartada: dois avaliados; cobram por mensagem sobre o preço da Meta e seriam mais um intermediário guardando dado de paciente).
- WhatsApp direto na Cloud API da Meta, com fallback para SMS (escolhida).

## Decisão

WhatsApp é o canal principal em todas as clínicas, só para pacientes com `aceita_whatsapp`; sem aceite, ou se a mensagem falhar, sai SMS. A cadeia é uma implementação de `CanalLembrete` ([ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)); a lista `whatsapp`, `sms` é fixa na configuração e substitui a escolha de um canal único por ambiente ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). O aceite é registrado no cadastro do paciente no painel; no app entraria «na próxima versão».

## Consequências

### Positivas

- Faltas menores nas clínicas do piloto.
- Sem intermediário entre a Horalis e a Meta; uma chamada HTTP por lembrete.
- O job quase não mudou.

### Negativas

- Exige template aprovado no gerenciador da Meta e opt-in do paciente.

Fato posterior: o canal de e-mail, já fora da cadeia, foi removido em 2023-12-05 (`5b4aca3`). Needs Input: nenhuma fonte registra o motivo.

## Divergências entre fontes

- **Datas do piloto.** O Slack relata um piloto em 40 clínicas em julho e agosto de 2023; no git, o canal de WhatsApp só aparece em `174d1ba` (2023-09-05) e o opt-in em `e1dc55f` (2023-09-06), sem nada de WhatsApp na `main` antes disso. Adotado o git para a data em que o código entrou na `main`, e o Slack para o motivo e os números. Needs Input: onde rodou o código do piloto (branch, flag, fora do repositório) e como os pacientes do piloto deram aceite antes de `e1dc55f`.

## Evidências

- Commits: `174d1ba` (2023-09-05) — canal de whatsapp pela cloud api; `e1dc55f` (2023-09-06) — opt-in de whatsapp; `16d93d2` (2023-09-12) — whatsapp principal com fallback para sms; `0e38e8f` (2023-09-19) — test: fallback; `5b4aca3` (2023-12-05) — chore: remove canal de e-mail dos lembretes.
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `app/Lembretes/Canais/EmailCanal.php` (removido).
- Rastros: `contexto/slack/geral.md` (2023-09-12, Rafael Lima): «a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback»; «números do piloto (40 clínicas, julho e agosto): faltas caíram de 18% pra 11%»; (2023-09-12, Juliana Prado): «seria mais um intermediário guardando dado de paciente»; (2023-09-12, Beatriz Nogueira): «o aceite fica no cadastro do paciente no painel. no app entra na próxima versão».
