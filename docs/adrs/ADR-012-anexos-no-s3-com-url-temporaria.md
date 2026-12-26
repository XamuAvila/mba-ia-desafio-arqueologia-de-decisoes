# ADR-012: Anexos no S3 com URL temporária

- Status: Accepted
- Data: 2021-08-10
- Decisores: Rafael Lima, Thiago Fonseca, Juliana Prado
- Relações: Depends on [ADR-011](ADR-011-migracao-da-producao-para-a-aws.md); Relates to [ADR-013](ADR-013-sessoes-no-redis.md)

## Contexto e problema

Com a segunda instância da aplicação atrás do balanceador, anexos gravados no disco local de uma instância davam 404 quando o download caía na outra. A segunda instância foi retirada até resolver.

## Opções consideradas

- Anexos no S3, baixados por URL pré-assinada (escolhida).
- Needs Input: nenhuma fonte registra alternativas, nem por que o download deixou de passar pela aplicação.

## Decisão

Anexos em bucket S3 com bloqueio de acesso público e criptografia; a aplicação tem role só de put/get. O download redireciona para URL pré-assinada (`temporaryUrl`), válida por 10 minutos no código. Os arquivos existentes foram copiados por comando próprio.

## Consequências

### Positivas

- O arquivo nunca fica público.
- As duas instâncias voltaram ao balanceador; upload e download testados alternando instâncias.

### Negativas

- Needs Input: nenhuma fonte registra consequência negativa.

## Evidências

- Commits: `72295a3` (2021-08-10) — feat: disco s3 e serviço s3 local no compose; `1eec607` (2021-08-11) — feat: anexos no s3 com url temporária; `220dd2e` (2021-08-12) — comando para migrar anexos locais; `6ac7756` (2021-08-24) — fix: content-type dos anexos; `d7a7363` (2022-08-09) — remove comandos de migração.
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, Juliana Prado): «upload caiu numa instância e o download na outra»; (2021-08-10, Rafael Lima): «anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público»; (2021-08-18, Thiago Fonseca): «anexos copiados (uns 41 mil arquivos), sessão no redis, duas instâncias de volta no balanceador».
