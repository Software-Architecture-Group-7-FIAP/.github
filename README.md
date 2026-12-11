# .github

Repositório compartilhado da organização para a Fase 4 do Tech Challenge SOAT.

## Conteúdo

| Caminho | Descrição |
|---|---|
| `.github/workflows/python-service-ci.yml` | CI reutilizável dos microsserviços Python: lint, formatação, Bandit e pip-audit, testes com gate de 80%, renderização dos manifests Kustomize, análise SonarQube Cloud com quality gate e build da imagem Docker. Em push: publica a imagem no GHCR e faz o deploy no k3s (`develop` -> `hml`, `main` -> `prod`) |
| `.github/workflows/terraform-apply.yml` | Terraform dos 6 repositórios com infra: `plan` com role de leitura, aprovação no environment `infra` e `apply` daquele mesmo plano. O arquivo do plano fica no bucket privado do state, porque pode conter segredos |
| [`profile/README.md`](profile/README.md) | Página da organização, com o diagrama geral |
| [`docs/arquitetura.md`](docs/arquitetura.md) | Divisão dos serviços, comunicação, saga, tecnologias e decisões |

## Como um serviço usa a CI

```yaml
# <servico>/.github/workflows/ci.yml
name: ci
on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop, main]
permissions:
  contents: read
  packages: write   # push da imagem no GHCR
  id-token: write   # OIDC da AWS no job de deploy
jobs:
  ci:
    uses: Software-Architecture-Group-7-FIAP/.github/.github/workflows/python-service-ci.yml@main
    with:
      image-name: <servico>
    secrets: inherit
```

O serviço precisa expor as tarefas `poe` `lint`, `format-check`, `security`, `test` e `manifests` no `pyproject.toml` e ter um `sonar-project.properties` (ver `os-service`). O secret `SONAR_TOKEN` é da organização e precisa estar liberado para o repo.

## CD (job `deploy`)

Só em push para `develop` (environment `hml`) ou `main` (environment `prod`):

1. Assume a role `auto-shop-github-deploy` via OIDC (sem secrets da AWS) e lê o kubeconfig no SSM. Se o cluster não responde, falha pedindo para ligar a plataforma (workflow `platform` do `k8s-infra`).
2. Aplica `k8s/overlays/<ambiente>` com a imagem `ghcr.io/<org>/<servico>:sha-<commit>` (kustomization temporária por cima do overlay) e espera o rollout.
3. Smoke test em `http://<ip>/<ambiente>/<servico>/health/ready`; a URL do `/docs` vira o link do environment.

Pré-requisitos no serviço: Deployment com o mesmo nome da imagem, overlays `hml`/`prod` com Ingress no prefixo `/<ambiente>/<servico>`, environments `hml`/`prod` no repo e o repo listado na trust da role (`k8s-infra`).

Exceção consciente à regra "só chama `poe`": o deploy depende de credenciais e do cluster da nuvem, então fica no workflow; o equivalente local é `poe deploy-local`.

## Convenções

- Actions fixadas por SHA de commit, com a versão em comentário.
- O workflow só chama tarefas `poe`. Nenhuma lógica de build fica escondida no YAML.
- Mudanças aqui afetam todos os serviços: todos usam a `main`. Abrir PR direto para ela.
