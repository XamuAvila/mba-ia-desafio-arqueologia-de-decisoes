# Horalis: arqueologia de decisões

Reconstruí as decisões arquiteturais da Horalis (SaaS de agendamento para clínicas, no ar desde 2019) a partir do código, do histórico do git e de rastros incompletos, com IA fazendo o trabalho pesado e uma regra: sem fonte, não entra. A entrega tem 16 ADRs, um índice, o HLD e os diagramas C4 (níveis 1 a 3). O código, a configuração, os testes e os rastros não foram alterados.

Enunciado original: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| Claude Code | ambiente de trabalho: terminal, git e subagentes |
| Claude Opus, como orquestrador | planejou as etapas e delegou o trabalho |
| Claude Opus, como revisor independente | contexto limpo, somente leitura; conferiu as ADRs contra as fontes primárias |
| Claude Sonnet, como subagentes | mineraram o histórico, leram os rastros, escreveram ADRs, HLD e C4 e rodaram as verificações |
| Regras do [ponytail](https://github.com/DietrichGebert/ponytail), nível ultra | aplicadas como texto, para manter o trabalho enxuto |

Fora a IA: scripts de verificação em Node, mantidos fora do repositório (hashes, caminhos, datas, simetria das relações, grafo do índice, seções do HLD, C4), e PlantUML pela imagem Docker oficial para o `-checkonly`.

## Como organizei a investigação

1. **Mapa do material.** Comecei por `contexto/LEIA-ME.md`, que diz o que entrou no export e o que se perdeu.
2. **Histórico e rastros em paralelo.** Um subagente montou a linha do tempo pelo `git log` e a lista de candidatos; outro leu atas, e-mail, Slack, `docs/ARQUITETURA.md` e o postmortem. Saíram duas notas de levantamento, tratadas como pista e não como prova.
3. **Classificação pelos 3 Es** (estrutural, evidente, estável): o que vira ADR e o que vira descarte justificado.
4. **ADRs em ordem cronológica**, um commit por ADR, conferindo cada afirmação na fonte primária. Riscos vistos no caminho foram anotados para o HLD, não para as ADRs.
5. **HLD e C4 do HEAD**, conferidos no código: um commit para o HLD e um por nível do C4, com `-checkonly` após cada arquivo.
6. **Revisão independente das ADRs**, feita sobre o HEAD anterior ao HLD, sem usar as notas de levantamento.
7. **Correções**, verificando cada achado antes de aplicar. A maior: separar a interface de canais do SMS em duas ADRs (de 15 para 16). Os riscos e o estado do HEAD apontados na revisão foram para o HLD.
8. **Índice** (linha do tempo, grafo Mermaid igual aos metadados e descartes).
9. **README**, a partir do registro do processo mantido durante o trabalho.

As verificações foram escritas antes da entrega e rodadas primeiro contra o repositório ainda sem a entrega (falhando), depois a cada etapa.

## Prompts

Versões condensadas das instruções que foram para os subagentes.

**Redação das ADRs**

```text
Escreva as ADRs em MADR, pt-BR, em docs/adrs/, numeradas pela ordem das datas.
Confira tudo nas fontes primárias (contexto/, docs/, git show), não só nas notas de levantamento.

- Motivos, alternativas e consequências SÓ das fontes. Onde as fontes não respondem,
  escreva literalmente "Needs Input:" + o que falta saber.
- A data tem que ser igual à de um commit ou rastro citado na ADR, dentro da janela da decisão.
- Todo hash citado é alcançável a partir da main; todo caminho aparece no git log da main.
- Uma decisão por ADR.
- Nada de opinião ou risco: isso vai para o HLD.
- Substituição e emenda aparecem nas DUAS ADRs do par.
- Registre as divergências entre fontes e a fonte adotada.
- Um commit por ADR. Rode as verificações antes (vermelho) e depois (verde).
```

**Revisão independente**

```text
Você é um revisor cético e independente, com contexto limpo, somente leitura.
Não confie nas notas de quem escreveu: verifique tudo nas fontes primárias
(código no HEAD, git log/show, contexto/, docs/ARQUITETURA.md, postmortems).

Confira: os porquês; datas dentro da janela; uma decisão por ADR; relações e o tipo delas;
divergências não registradas; status contra o HEAD; opinião ou risco vazando para as ADRs;
cobertura contra os 3 Es; evidências (hashes, caminhos, citações).

Classifique os achados em BLOCKER, SHOULD-FIX e NIT, cada um com evidência e correção.
```

**HLD e C4**

```text
Escreva docs/HLD.md e docs/c4/horalis-c{1,2,3}.puml do sistema no HEAD, tudo conferido
no código (compose, config, rotas, app/, migrations). Riscos com evidência (caminho ou hash)
na seção de riscos. Nada removido aparece como atual. De produção, só o que as fontes provam;
o resto é "Needs Input". Todo Rel do C2 com tecnologia. -checkonly após cada arquivo.
```

## Erros da IA que peguei

### 1. Anúncio do WhatsApp no arquivo errado

A nota de levantamento afirmava que o anúncio de 2023-09-12 estava em `contexto/slack/arquitetura.md`, "não em geral.md". É o contrário.
**Evidência:** `grep -n 2023-09-12 contexto/slack/*.md` só encontra o anúncio em `geral.md` (a partir da linha 85).
**Correção:** as ADRs citam `geral.md`, e um script conferiu as 65 citações entre «» contra o arquivo indicado.

### 2. Duas decisões numa ADR só

Uma ADR juntava a interface `CanalLembrete` e o SMS via Twilio.
**Evidência:** são commits de autores diferentes (`850b301`, Rafael; `8aad430` e `ecca671`, Marcos) e motivos diferentes (deixar o caminho pronto para outros canais; reduzir faltas). Quem apontou foi a revisão independente.
**Correção:** separadas em ADR-007 e ADR-008, com renumeração até a ADR-016.

### 3. Contradição sobre onde o worker rodava

Uma ADR dizia que o worker da fila tinha contêiner próprio; outra, que rodava sob supervisor no servidor. E as duas passavam no script.
**Evidência:** `e4cf1d5` cria `scripts/supervisor/horalis-worker.conf`, que roda `queue:work` com o PHP do próprio host, enquanto o Slack fala em contêiner separado.
**Correção:** a ADR-006 registra a divergência, adota o repositório para a produção na VPS e marca `Needs Input`.

### 4. Uma "disputa" que ninguém relatou

A ADR da VPS dizia que banco, SMTP e aplicação "disputavam um servidor".
**Evidência:** a ata só fala no "SMTP do provedor da VPS", e nenhuma fonte fala em disputa.
**Correção:** ficaram apenas os dois sintomas que o Slack cita.

### 5. Consequência atribuída à AWS sem fonte

A ADR da migração listava a segunda instância da aplicação como consequência positiva da AWS.
**Evidência:** nenhuma fonte liga as duas coisas.
**Correção:** trocada pelo que o Slack de 2021-08-10 liga à nuvem: ElastiCache e S3 (ADR-011).

### 6. Rotas lidas como caminhos de arquivo

As rotas `/api/v1` e `/api/v2` estavam entre crases, o mesmo formato dos caminhos citados como evidência.
**Evidência:** `git log main -- /api/v1` falha. Meu script não pegava, porque ignora o que começa com barra; quem pegou foi o revisor.
**Correção:** rotas escritas sem crases na ADR-009.

### 7. Um método que não existe

A nota de levantamento, e a instrução passada ao subagente, diziam que `isAdmin()` não é usado. O método se chama `ehAdmin()`.
**Evidência:** `grep -rn ehAdmin app` acha `app/Models/User.php`; `git log -S isAdmin -- app` volta vazio.
**Correção:** o risco R4 do HLD usa o nome certo.

O revisor também errou: afirmou que o único consumidor do evento de mudança de status só gravava log. No HEAD existe ainda o `AvisarListaEspera` (`3f24942`), e o índice descreve os dois.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/adrs/README.md`](docs/adrs/README.md): linha do tempo, grafo de relações e candidatos descartados.
2. [`docs/adrs/`](docs/adrs/): as 16 ADRs, em ordem cronológica. `Accepted` vale hoje (siga também os `amends`); `Superseded` é histórico.
3. [`docs/HLD.md`](docs/HLD.md): o sistema como está no HEAD, com os riscos encontrados.
4. C4: [`horalis-c1.puml`](docs/c4/horalis-c1.puml) (contexto), [`horalis-c2.puml`](docs/c4/horalis-c2.puml) (containers) e [`horalis-c3.puml`](docs/c4/horalis-c3.puml) (componentes da aplicação).

Para conferir e gerar os diagramas, na raiz do repositório:

```bash
# com Docker
docker run --rm -v "$PWD":/w -w /w plantuml/plantuml -checkonly 'docs/c4/*.puml'
docker run --rm -v "$PWD":/w -w /w plantuml/plantuml -tsvg 'docs/c4/*.puml'

# ou com Java e o plantuml.jar
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```
