# .github

Repositório compartilhado da organização para a Fase 4 do Tech Challenge SOAT.

## Conteúdo

| Caminho | Descrição |
|---|---|
| `.github/workflows/python-service-ci.yml` | CI reutilizável dos microsserviços Python: lint, formatação, testes com gate de 80% e build da imagem Docker |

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
jobs:
  ci:
    uses: Software-Architecture-Group-7-FIAP/.github/.github/workflows/python-service-ci.yml@main
    with:
      image-name: <servico>
```

O serviço precisa expor as tarefas `poe` `lint`, `format-check` e `test` no `pyproject.toml` (ver `os-service`).

## Convenções

- Actions fixadas por SHA de commit, com a versão em comentário.
- O workflow só chama tarefas `poe`. Nenhuma lógica de build fica escondida no YAML.
- Mudanças aqui afetam todos os serviços: abrir PR para `develop`, validar num serviço e promover para `main`.
