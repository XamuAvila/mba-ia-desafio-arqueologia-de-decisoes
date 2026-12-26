# ADR-014: Criptografia de CPF e notas clínicas, com hash do CPF para busca

- Status: Accepted
- Data: 2022-05-04
- Decisores: Rafael Lima, sob orientação de Paula Mendes (DPO)
- Relações: Relates to [ADR-015](ADR-015-schema-unico-com-tenant-id.md)

## Contexto e problema

A equipe avaliava juntar os dados de todas as clínicas, o que retira a proteção dada pela separação em schemas. A recepção busca paciente por CPF o tempo todo.

## Opções consideradas

- Só a criptografia em repouso do banco gerenciado (insuficiente: protege contra levarem o disco ou um backup, não contra consultas).
- Criptografar junto com a unificação ou depois dela (não recomendada pela DPO).
- Criptografia por campo na aplicação, antes da unificação, com hash com chave para a busca (escolhida).

## Decisão

`cpf` e `notas_clinicas` são gravados criptografados pela aplicação (cast `encrypted`). A busca por CPF usa a coluna `cpf_hash` (HMAC-SHA256 com chave própria, separada do banco). Os dados já gravados são convertidos pelo comando `pacientes:criptografar`.

## Consequências

### Positivas

- Quem olha a tabela vê texto embaralhado.
- A busca por CPF continua funcionando.
- Cumpre a condição para o schema único ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)).

### Negativas

- O CPF criptografado não pode ser pesquisado direto; a busca depende do hash.
- Há chaves que precisam ficar separadas do banco.
- Needs Input: a ata pede confirmar a conversão em todos os schemas; nenhuma fonte registra a confirmação.

## Evidências

- Commits: `1be1d22` (2022-05-10) — feat: criptografia de cpf e notas clínicas; `98ff77d` (2022-05-12) — busca de paciente por cpf com hash; `1896d92` (2022-05-17) — comando para criptografar dados existentes; `0b019de` (2022-05-24) — test: criptografia de campos.
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-03, Paula Mendes): «A criptografia em repouso do banco gerenciado não basta.»; (2022-05-04, Rafael Lima): «Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação». `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20): «Os casts e o `cpf_hash` já estão em produção desde 17/05».
- Observação sobre datas: a ata (2022-05-20) diz que os casts e o `cpf_hash` estão em produção «desde 17/05». No git, os casts são de 2022-05-10 (`1be1d22`) e o hash, de 2022-05-12 (`98ff77d`); 17/05 é o commit do comando de conversão (`1896d92`). Para as datas do código vale o git, que não registra quando cada parte entrou em produção.
