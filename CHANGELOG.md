# Changelog

## [1.3.0](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/compare/v1.2.3...v1.3.0) (2026-12-09)


### Features

* **ci:** add pypi safety gate and workflow_dispatch to release workflow ([bc77849](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/bc77849d8f8d39abc720eb8f69198695aa4b7dde))
* **ci:** adicionar publicação atômica no PyPI e Gate de Segurança ao Release Please ([be2cae0](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/be2cae00a08d0e59b77e35200db9dec755a9ce8b))
* **ci:** automate pypi publishing directly in release please workflow ([fab1f77](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/fab1f773148b83cf114f50c44938b394c408b66a))
* **security:** processa e tipa as metricas de seguranca do SonarQube e do SCM ([#19](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/issues/19)) ([a162a2a](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/a162a2ac4a730f0292e9b508b25ab307ea4fc976))


### Bug Fixes

* **ci:** fixa gh-action-pypi-publish no SHA da v1.12.4 ([71e05e2](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/71e05e258508d1c7c1ce27359f435651af663692))
* **ci:** fixa gh-action-pypi-publish no SHA da v1.12.4 ([226f020](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/226f020b1e7d2cdbd22cfcfaeb9aeedbf18f3b1c))
* **ci:** update pypa/gh-action-pypi-publish to verified v1.12.4 SHA ([32b63a3](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/32b63a365b6c05b824b45637fc0c9eb0c5f8eb99))
* corrige tratamento de erro na requisição à API do GitHub ([d8e54e6](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/d8e54e6e18753af0718110ff1fec59e639a035bd))
* **coverage:** ajusta relatórios e coleta de métricas do Parser ([#17](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/issues/17)) ([e6fb286](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/e6fb28640b91f12436eb00e2abfe0d5fee1487ae))
* **deps:** limita pandas a versões abaixo da 3 ([f5571bc](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/f5571bc0e1f35485f8a2ba844ccf65ae31b310f9))
* **github:** falha de rede vira GithubConnectionError em vez de métricas zeradas ([#20](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/issues/20)) ([ca5fb7e](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/ca5fb7e026b1c67c4fd6914d26d108778523db05))
* **quality:** violações critical e cobertura ≥ 90% no Parser (QA-07, QA-12) ([#18](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/issues/18)) ([2954c7a](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/2954c7a0396bf2bd98701076c39b0dbfa629bdf2))


### Reverts

* **security:** remove a extração das métricas de segurança ([#22](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/issues/22)) ([5671c1d](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/5671c1d5f7cb4ea61deb9b5456370bcafded3e6c))


### Documentation

* [TASK32.04] tira a referência ao fork 2026.1 do PUBLISHING ([#24](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/issues/24)) ([e64cd0d](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/e64cd0deba37bb12a44662e00783734fb057fc10))

## [1.2.3](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/compare/v1.1.0...v1.2.3) (2026-09-28)


### Features

* addition of required import ([555aeb1](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/555aeb1196c697c0ed9de63af6e9b8cd748a0bf0))
* getting metrics to calculate ci feedback time ([2725952](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/2725952ac92ad23781b5e5e7e680ad94aef79f96))


### Bug Fixes

* correcting lint error ([71c7e59](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/71c7e59adfa4b0840cc30f9485ffba981c6f93bd))
* correcting test error ([986b032](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/986b0324a6f4e69723bf2c51f9effb91609fec8c))
* corrige loop infinito na coleta de issues da API do GitHub ([dfe1a97](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/dfe1a9765b66925e6b601553be180c0a38aa1404))
* corrige precedência do token do GitHub quando input_file é dict sem campo token ([42949f2](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/42949f2e49bbd3ab2c12ea4c3f7f544b2bc72e36))
* corrige precedência do token do GitHub quando input_file é dict sem campo token ([265c5bc](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/265c5bc4694e7bf8d5f8035c8bd11ecd657cf9ca))
* remove etapa do SonarCloud no CI ([093f456](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/093f456e21eed3f7c2acc2423c6612b96136a54a))


### Documentation

* centraliza código de conduta no repositório de documentação ([9b25fd8](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/9b25fd8a097a12711c08f5595e3ef89fe4e8a922))
* **code-of-conduct:** atualiza o link para a documentação oficial do código de conduta ([a76e853](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/a76e8534455709edac9120e3209d24986f5246e0))
* **contributing:** atualiza o link para a documentação oficial do guia de contribuição ([550b02c](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/550b02c3dba595ff9cba8847c6381183b439bdb6))
* **readme:** adequa readme para o repositorio central ([da372bb](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/da372bb14fec558fa903946ebb1ae8695aa6a8d9))
* **readme:** atualiza a introdução, badges e o propósito do repositório ([91abd02](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/91abd0260b716061a9d9f937454e417466d89f99))
* **readme:** atualiza urls dos badges do sonarcloud ([ec1c8fd](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/ec1c8fde15ddb194b90b84b335853e59c4358495))
* **readme:** corrige erros ortograficos ([a9c4dab](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/a9c4dabc06d66d097d39a4dbb95f8dcaf45a3145))


### Miscellaneous Chores

* **release:** configure release-please target-branch to main ([ada763e](https://github.com/fga-eps-mds/MeasureSoftGram-Parser/commit/ada763eb334e81421e5e5bdf59a85fc6aafcb68e))
