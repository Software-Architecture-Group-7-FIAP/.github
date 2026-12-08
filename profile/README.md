# Auto Shop: sistema de oficina mecânica

Tech Challenge da Pós Tech FIAP em Arquitetura de Software (SOAT), Fase 4. O monólito das fases anteriores virou três microsserviços, coordenados por uma saga orquestrada, com deploy automático em Kubernetes.

```mermaid
flowchart TB
    cliente([Cliente]) & admin([Funcionário]) --> cf[CloudFront<br/>frontend em S3]
    cf --> gw[API Gateway<br/>HTTPS]
    cliente -- link do orçamento --> gw
    gw -- login por CPF --> auth[lambda-auth]
    gw --> bill & os & exec
    auth -- REST --> os

    subgraph k3s["Kubernetes (k3s na EC2)"]
        bill[billing-service<br/>orçamento e pagamento]
        os[os-service<br/>OS, clientes e orquestrador da saga]
        exec[execution-service<br/>fila, catálogo e estoque]
    end

    os -- "REST: cotação" --> exec
    bill -- REST --> mp([Mercado Pago])
    bill --> ddbB[(DynamoDB<br/>billing)]
    os --> aurora[(Aurora<br/>PostgreSQL)]
    exec --> ddbE[(DynamoDB<br/>execution)]

    bus[["Mensageria FIFO<br/>SQS: uma fila por serviço, com DLQ<br/>SNS: tópico de eventos"]]
    bill <== "comandos e eventos" ==> bus
    os <== "comandos e eventos" ==> bus
    exec <== "comandos e eventos" ==> bus
```

Linhas finas: chamadas síncronas. Linhas grossas: mensagens. O `os-service` envia comandos; os outros dois respondem com eventos. Cada banco só é acessado pelo próprio serviço. Os três serviços enviam traces, logs e métricas ao New Relic.

**[Arquitetura: divisão dos serviços, saga, tecnologias e decisões](https://github.com/Software-Architecture-Group-7-FIAP/.github/blob/main/docs/arquitetura.md)**

## Endereços

| | hml | prod |
|---|---|---|
| Painel | https://app-hml.oficina-workshop.com.br | https://app.oficina-workshop.com.br |
| APIs | `https://api.oficina-workshop.com.br/hml` | `https://api.oficina-workshop.com.br/prod` |

As APIs só respondem com a plataforma ligada. Prod entra no ar com a promoção para a `main`.

## Repositórios da Fase 4

| Repositório | O que faz | Banco |
|---|---|---|
| [os-service](https://github.com/Software-Architecture-Group-7-FIAP/os-service) | Clientes, veículos, ordem de serviço, login do funcionário e orquestração da saga | Aurora PostgreSQL |
| [billing-service](https://github.com/Software-Architecture-Group-7-FIAP/billing-service) | Orçamento, aprovação pelo cliente e pagamento com Mercado Pago | DynamoDB |
| [execution-service](https://github.com/Software-Architecture-Group-7-FIAP/execution-service) | Catálogo, estoque, fila da oficina e andamento do reparo | DynamoDB |
| [frontend](https://github.com/Software-Architecture-Group-7-FIAP/frontend) | Painel da oficina e acompanhamento do cliente (Angular) | - |
| [lambda-auth](https://github.com/Software-Architecture-Group-7-FIAP/lambda-auth) | Function serverless: login do cliente por CPF | - |
| [k8s-infra](https://github.com/Software-Architecture-Group-7-FIAP/k8s-infra) | Plataforma: rede, k3s, API Gateway, dashboard e alertas | - |
| [.github](https://github.com/Software-Architecture-Group-7-FIAP/.github) | CI/CD reutilizável e documentação geral | - |

Legado, mantido como foi entregue na Fase 3: [auto-shop-system](https://github.com/Software-Architecture-Group-7-FIAP/auto-shop-system) (monólito) e [database-infra](https://github.com/Software-Architecture-Group-7-FIAP/database-infra).
