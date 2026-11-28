# AGENTS.md

Fonte canônica de stack, convenções e comandos do projeto.

## O que é

Dataset mundial de nomes: primeiros nomes e sobrenomes com país, frequência, gênero e escrita, construído só a partir de fontes oficiais e do Wikidata. As listas planas antigas ficam congeladas em `legacy/`.

## Stack

Python 3.12, `uv`, `pytest`, `pyarrow`, `pycountry` e o kit de fontes `benchcommons-tools-dataset` (import `datasettool`), fixado na tag `v0.1.0` do [tools-dataset](https://github.com/BenchCommons/tools-dataset) ([ADR 0013](docs/adr/0013-dependencia-do-tools-dataset.md)). O kit traz o cache de downloads, o leitor de planilhas (com `xlrd` fixado, [ADR 0005](docs/adr/0005-leitor-de-planilhas.md)), a base do adaptador, o registro de fontes e os auxiliares de arquivo do manifesto, e fixa `pyyaml` e `xlrd`. Build com `hatchling`.

O contrato do kit é do tools-dataset ([spec 004 de lá](https://github.com/BenchCommons/tools-dataset/blob/v0.1.0/docs/specs/004-source-toolkit/spec.md)); aqui fica só o que é de nomes ([spec 007](docs/specs/007-tools-dataset/spec.md)). Correção no código genérico é feita lá, numa versão nova, nunca com cópia ou remendo local.

## Comandos

```sh
uv sync --locked             # instala as dependências do uv.lock
uv run pytest -q             # testes (nunca usam a rede)
uv run namescommons --help        # CLI do pipeline
tools/release.sh build <AAAA.MM> <cache> <saída>   # release local, sem publicar (spec 006)
```

A CI também roda o pipeline offline sobre as amostras de `tests/fixtures/`:

```sh
PYTHONPATH=tests uv run namescommons run --offline --sources tests/fixtures/sources.yaml \
  --adapters adaptadores --cache <cache> --out <saída> --release 2026.10
```

## Atualizar o kit de fontes

Procedimento completo no [ADR 0013](docs/adr/0013-dependencia-do-tools-dataset.md):

1. Troque juntas, em `pyproject.toml`, a versão (`benchcommons-tools-dataset==X.Y.Z`) e a tag (`tag = "vX.Y.Z"` em `[tool.uv.sources]`), e as constantes `VERSAO` e `COMMIT` de `tests/test_tools_dataset.py`.
2. `uv lock --upgrade-package benchcommons-tools-dataset && uv sync --locked`.
3. Confira a integridade: `git ls-remote https://github.com/BenchCommons/tools-dataset 'refs/tags/vX.Y.Z^{}'` dá o mesmo commit do `uv.lock` e de `COMMIT`, e `git tag -v vX.Y.Z` num clone do tools-dataset mostra assinatura válida.
4. `uv run pytest -q` e os dois passos offline da CI; compare as saídas com as da versão anterior (`diff -r`).

Só o `uv` lê a origem git fixada; não instale o projeto com `pip install .` ([tools-dataset#10](https://github.com/BenchCommons/tools-dataset/issues/10)).

O cache do kit recusa entradas que resolvem fora do diretório do cache, inclusive links simbólicos ([tools-dataset#9](https://github.com/BenchCommons/tools-dataset/issues/9)): ponha arquivos baixados à mão no cache por cópia ou link físico.

## Passo anual do INSEE

O INSEE publica cada edição do Fichier des prénoms numa página nova, sem listagem estável da mais recente (conferido em 2026-10: nem a página antiga nem o data.gouv.fr apontam para a nova edição). Quando sair uma edição nova (em geral no começo do ano):

1. Abra a [página do Fichier des prénoms](https://www.insee.fr/fr/statistiques/8595130), siga o link da edição mais recente e anote o id da página e o ano.
2. Em `src/namescommons/adapters/fr_insee_births.py`, troque `EDICAO` e `PAGINA`.
3. Em `sources.yaml`, troque `url`, o ano em `attribution` e `retrieved` da fonte `fr-insee-births`.
4. Baixe `prenoms-<ano>-nat_csv.zip`, gere a amostra (cabeçalho e cerca de 10 linhas, com `_PRENOMS_RARES` e `XXXX` se ainda existirem), renomeie com `git mv tests/fixtures/fr-insee-births/<antigo>.zip tests/fixtures/fr-insee-births/<novo>.zip` e atualize a linha em `tests/fixtures/ATRIBUICAO.md`.
5. Confira o formato (colunas `sexe;prenom;periode;valeur;rang`, códigos de sexo) e ajuste `tests/test_fr_insee_births.py` e o `README.md` se algo mudou.
6. Rode `uv run pytest -q`: `tests/test_insee_edicao.py` falha se algum dos lugares acima ficou para trás.

## Publicar uma release

Procedimento da [spec 006](docs/specs/006-publicacao/spec.md) e do [ADR 0014](docs/adr/0014-processo-de-release.md). Só o dono publica; nenhum agente cria tag, rascunho ou release sem aprovação explícita.

1. Escolha o nome em CalVer (`AAAA.MM`, ou `AAAA.MM.N` para mais de uma no mês). Releases são imutáveis: nunca reaproveite um nome.
2. Confira se a [Statistics Canada Open Licence](https://www.statcan.gc.ca/en/reference/licence) mudou desde a versão "Date modified: 2025-07-10". Se mudou, reavalie o [ADR 0004](docs/adr/0004-licenca-statistics-canada.md) antes de seguir.
3. Monte o cache completo: `uv run namescommons fetch --refresh`; baixe pelo navegador o ZIP nacional da SSA e o CSV da Nova Zelândia para os caminhos que as mensagens de erro indicam (por cópia, não link simbólico); atualize `retrieved` em `sources.yaml` e faça o commit em `master` por PR.
4. Ensaie localmente: `tools/release.sh build AAAA.MM cache /tmp/dist/AAAA.MM`. Leia `DATASET_CARD.md` e `ATTRIBUTION.txt` da saída.
5. Empacote o cache e prepare o rascunho:

   ```sh
   tar -czf source-cache.tar.gz -C cache .
   gh release create AAAA.MM --draft --title AAAA.MM --notes "Names Commons Dataset AAAA.MM"
   gh release upload AAAA.MM source-cache.tar.gz
   ```

6. Crie e envie a tag assinada no commit de `master` que gera a release: `git tag -s AAAA.MM -m AAAA.MM && git push origin AAAA.MM`. O workflow `Release` baixa o cache do rascunho, roda o build offline, confere `SHA256SUMS`, envia os assets ao rascunho e remove dele `source-cache.tar.gz`.
7. Revise o rascunho (assets, cartão, atribuições) e publique pelo GitHub. Se o workflow falhar no meio, apague os assets enviados ao rascunho antes de rodar de novo: o envio nunca sobrescreve.

O disparo manual do workflow (`workflow_dispatch`) é só ensaio, sobre as amostras de `tests/fixtures/`.

## Convenções

- **Autoria e assinatura:** cada pessoa ou agente assina só o próprio trabalho. A identidade `Matheus Breguêz <matbrgz@gmail.com>` e a chave GPG `B6FA8458D5176E83` são exclusivas de commits feitos pelo Matheus. Agente de IA commita com identidade própria (ex.: `git -c user.name="Claude" -c user.email="noreply@anthropic.com" -c commit.gpgsign=false commit`), assinando com chave própria do agente quando houver — nunca com a chave do Matheus nem com `--author` de outra pessoa. A aprovação humana acontece na revisão do PR.
- Co-autoria de IA só como trailer no fim da mensagem: `Co-Authored-By: <Agente> <noreply@...>`.
- Spec-Driven Development: uma spec por feature em `docs/specs/<NNN>-<feature>/` (`spec.md`, `plan.md`, `tasks.md`). A ordem e as dependências ficam em [`docs/specs/ROADMAP.md`](docs/specs/ROADMAP.md). O plano antecede o código.
- Decisões arquiteturais em ADRs: [`docs/adr/`](docs/adr/) (uma decisão por arquivo).
- Pendências não ficam no texto: viram issues no GitHub, com checklist.
- Texto em português do Brasil, com acentos, sem travessão.
- Só entram em `sources.yaml` as licenças aceitas pelo [ADR 0001](docs/adr/0001-licenca-dos-dados.md). Valores suprimidos seguem o [ADR 0002](docs/adr/0002-valores-suprimidos.md).
- Os testes nunca acessam a rede: downloads usam o servidor local de `tests/conftest.py`.
- Nada é apagado sem listar antes e ter aprovação.
