# Auto Shop: sistema de oficina mecânica

Tech Challenge da Pós Tech FIAP em Arquitetura de Software (SOAT), Fase 4. O monólito das fases anteriores virou três microsserviços, coordenados por uma saga orquestrada, com deploy automático em Kubernetes.

```mermaid
flowchart TB
    cliente([Cliente])
    admin([Funcionário])
    mp[Mercado Pago]
    gw[API Gateway<br/>HTTPS]
    auth[lambda-auth<br/>CPF para JWT]

    subgraph k3s["Kubernetes (k3s na EC2)"]
        os[os-service<br/>OS, clientes e orquestrador da saga]
        bill[billing-service<br/>orçamento e pagamento]
        exec[execution-service<br/>fila, catálogo e estoque]
    end

    aurora[(Aurora PostgreSQL)]
    ddbB[(DynamoDB<br/>billing)]
    ddbE[(DynamoDB<br/>execution)]
    qB[[SQS billing]]
    qE[[SQS execution]]
    sns{{SNS eventos}}
    qO[[SQS os]]

    cliente --> gw
    admin --> gw
    gw --> auth
    gw --> os & bill & exec
    auth -- REST --> os
    os -- REST: cotação --> exec
    bill <-- REST --> mp

    os == comandos ==> qB & qE
    qB ==> bill
    qE ==> exec
    bill & exec == eventos ==> sns
    sns ==> qO ==> os

    os --- aurora
    bill --- ddbB
    exec --- ddbE
```

Linhas finas: chamadas síncronas. Linhas grossas: mensagens. Cada banco só é acessado pelo próprio serviço. Os três serviços enviam traces, logs e métricas ao New Relic.

**[Arquitetura: divisão dos serviços, saga, tecnologias e decisões](https://github.com/Software-Architecture-Group-7-FIAP/.github/blob/main/docs/arquitetura.md)**

## Repositórios da Fase 4

| Repositório | O que faz | Banco |
|---|---|---|
| [os-service](https://github.com/Software-Architecture-Group-7-FIAP/os-service) | Clientes, veículos, ordem de serviço, login do funcionário e orquestração da saga | Aurora PostgreSQL |
| [billing-service](https://github.com/Software-Architecture-Group-7-FIAP/billing-service) | Orçamento, aprovação pelo cliente e pagamento com Mercado Pago | DynamoDB |
| [execution-service](https://github.com/Software-Architecture-Group-7-FIAP/execution-service) | Catálogo, estoque, fila da oficina e andamento do reparo | DynamoDB |
| [lambda-auth](https://github.com/Software-Architecture-Group-7-FIAP/lambda-auth) | Function serverless: login do cliente por CPF | - |
| [k8s-infra](https://github.com/Software-Architecture-Group-7-FIAP/k8s-infra) | Plataforma: rede, k3s, API Gateway, dashboard e alertas | - |
| [.github](https://github.com/Software-Architecture-Group-7-FIAP/.github) | CI/CD reutilizável e documentação geral | - |

Legado, mantido como foi entregue na Fase 3: [auto-shop-system](https://github.com/Software-Architecture-Group-7-FIAP/auto-shop-system) (monólito) e [database-infra](https://github.com/Software-Architecture-Group-7-FIAP/database-infra).
