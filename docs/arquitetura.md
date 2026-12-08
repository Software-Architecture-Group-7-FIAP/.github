# Arquitetura da Fase 4

O diagrama geral está na [página da organização](https://github.com/Software-Architecture-Group-7-FIAP). Os detalhes de cada serviço ficam no README do repositório dele.

## Requisitos da Fase 4: onde estão

| Requisito | Onde |
|---|---|
| 3 microsserviços, cada um com repositório, infra e banco próprios | `os-service`, `billing-service`, `execution-service`; `infra/terraform` de cada um |
| Pelo menos um banco SQL e um NoSQL | Aurora PostgreSQL (`os-service`); DynamoDB (os outros dois) |
| Nenhum serviço acessa o banco de outro | Só API ou mensagem |
| REST e mensageria | Cotação e login por REST; comandos e eventos por SQS/SNS FIFO |
| Saga com compensação, justificada no README | README do `os-service`, seções "Saga" e "ADR" |
| Pagamento com Mercado Pago | `billing-service`, Checkout Pro |
| Testes com 80% de cobertura por serviço | Gate na CI dos 3 serviços |
| Um fluxo completo em BDD | `os-service/tests/bdd/saga.feature` |
| Qualidade no CI | SonarQube Cloud, com quality gate obrigatório |
| CI/CD independente, com deploy em Kubernetes | `ci.yml` de cada serviço |
| Observabilidade da Fase 3 | New Relic, dashboard e alertas em `k8s-infra/terraform/observability` |

## Divisão dos microsserviços

A divisão segue os contextos de negócio que já existiam como módulos no monólito. Cada serviço cuida de uma área da oficina e é o único dono dos seus dados.

| Serviço | Área da oficina | Módulos do monólito que absorveu | Por que é separado |
|---|---|---|---|
| `os-service` | Atendimento | cliente, veículo, ordem de serviço, autenticação | Dono do status oficial da OS. Por isso também coordena a saga. |
| `billing-service` | Cobrança | orçamento, faturamento | Lida com dinheiro e com um sistema externo (Mercado Pago). Uma queda do pagamento não para a oficina. |
| `execution-service` | Oficina | execução, estoque, produtos, catálogo de serviços | O estoque é consumido pelo reparo, então os dois mudam na mesma transação. |

Ficaram fora da migração: fornecedores, compras e PDF. "Aguardando compra" continua existindo e é liberado pela reposição de estoque.

## Comunicação

| De | Para | Como | Por quê |
|---|---|---|---|
| `os-service` | `execution-service` | REST (cotação) | O funcionário espera a resposta com os preços do catálogo |
| `lambda-auth` | `os-service` | REST (consulta do cliente) | O login precisa do dado atual |
| `billing-service` | Mercado Pago | REST | API do provedor |
| `os-service` | `billing-service` e `execution-service` | Comandos, direto na fila SQS de cada um | O serviço pode estar fora do ar; a mensagem espera |
| `os-service` | Cliente | E-mail a cada mudança de status: fila SQS, Lambda e SES | Uma falha no envio não trava a saga |
| `billing-service` e `execution-service` | `os-service` | Eventos, por um tópico SNS que alimenta a fila dele | Quem publica não conhece o orquestrador |

Nenhum serviço acessa o banco de outro.

## Saga

**Estratégia: orquestrada, com o orquestrador no `os-service`.** Ele já é dono do status da OS, então estado e compensações ficam num lugar só, fáceis de testar, consultar e monitorar.

Caminho normal: orçamento -> aprovação do cliente -> estoque e pagamento em paralelo -> fila da oficina -> reparo -> entrega.

| Falha | Compensação |
|---|---|
| Cliente recusa o orçamento | O orçamento é encerrado e a OS volta a "Em diagnóstico" |
| Pagamento recusado | Libera o estoque, cancela o orçamento e a OS volta a "Em diagnóstico" |
| Cancelamento depois de pago, antes do reparo | Tira da fila, libera o estoque e reembolsa |
| A oficina não consegue concluir o reparo | Libera o estoque, reembolsa o valor total e a OS volta a "Em diagnóstico" |
| Falta de peça | Não desfaz: a OS espera em "Aguardando compra" até a reposição |
| Serviço fora do ar | As mensagens esperam na fila e a saga continua quando ele volta |
| Erro ao processar uma mensagem | Abre um alerta e tenta de novo. Depois de 5 tentativas, a mensagem vai para a DLQ e pode ser reenviada |

Depois de compensada, a OS aceita um novo orçamento. Diagrama de sequência, estados, garantias e ADR: [README do os-service](https://github.com/Software-Architecture-Group-7-FIAP/os-service#saga).

## Tecnologias

| Escolha | Motivo |
|---|---|
| Python 3.12 + FastAPI | Reaproveita as regras e os testes do monólito. Gera o Swagger a partir do código. |
| Arquitetura hexagonal em cada serviço | O domínio é testado sem banco, fila ou provedor de pagamento |
| Aurora PostgreSQL Serverless v2 (`os-service`) | Cliente, veículo, OS e histórico são relacionados, e a saga é gravada na mesma transação da OS. Gerenciado, e pausa sem uso. |
| DynamoDB (`billing-service`, `execution-service`) | Acesso sempre por chave. A escrita condicional resolve a concorrência no pagamento e no estoque. Custo zero parado. |
| SQS e SNS FIFO | Gerenciados, com ordem por OS e DLQ |
| k3s numa EC2 | Kubernetes completo por uma fração do custo do EKS |
| Angular 21 em S3 e CloudFront | Site estático, no ar mesmo com a plataforma desligada |
| Terraform | Cada repositório cria a própria infraestrutura e lê o que precisa da plataforma pelo SSM |
| SonarQube Cloud, Bandit e pip-audit | Verificação de qualidade e segurança em todo PR |
| New Relic | Continuidade da Fase 3, agora com rastreamento distribuído |

## CI/CD e ambientes

Cada serviço tem o seu pipeline, que chama o [workflow reutilizável](../.github/workflows/python-service-ci.yml): lint, scan de segurança, testes com mínimo de 80% de cobertura, Sonar, imagem Docker e deploy no Kubernetes.

- `develop` publica em hml e `main` publica em prod, os dois automáticos. As branches são protegidas: PR obrigatório e checks verdes.
- Terraform: todo PR valida. Depois do merge, a pipeline roda o `plan`, espera aprovação no GitHub e aplica exatamente aquele plano. O dashboard do New Relic é a exceção, aplicado à mão.
- hml e prod ficam no mesmo cluster, em namespaces separados. Tabelas, filas e segredos da aplicação também são separados. O Aurora é um cluster só, com banco e usuário por ambiente.
- Para testar localmente, `uv run poe deploy-local` em cada serviço sobe o sistema no k3d, com filas emuladas e um simulador de pagamento.

## Segurança

| Quem | Como entra |
|---|---|
| Funcionário | Login no `os-service`; JWT validado em cada serviço |
| Cliente consultando a OS | CPF na `lambda-auth`; JWT de 15 minutos, validado no gateway e de novo no `os-service`. Só leitura. |
| Cliente aprovando o orçamento | Link com token aleatório, válido por 7 dias. O `billing-service` guarda só o hash; o `os-service` guarda o link, para o painel e o e-mail. |
| Serviço para serviço | Token próprio por serviço e ambiente. O gateway não expõe `/internal`, mas a EC2 responde no IP público: quem protege é o token. |

O CloudFront serve o `frontend` e encaminha as chamadas de API ao gateway no mesmo endereço, então não há CORS.

Os segredos ficam no SSM Parameter Store. O GitHub acessa a AWS por OIDC, sem chave guardada.

## Observabilidade

- Um trace atravessa os três serviços, inclusive pelas filas. `saga_id` e `service_order_id` juntam todos os traces e logs de uma OS.
- Dashboard "Auto Shop - Saga": sagas concluídas e compensadas, volume diário de OS, tempo médio por status, latência, erros, CPU, memória e pods prontos.
- Alertas: falha em mensagem da saga, taxa de erro e latência.
- CPF, nome, texto de erro e o token do orçamento não são enviados.

## Decisões (ADRs)

### 1. k3s numa EC2 no lugar do EKS
- **Contexto**: créditos da AWS limitados. O EKS cobra pelo plano de controle mesmo sem uso.
- **Decisão**: um nó k3s, ligado só quando necessário.
- **Consequência**: os manifests continuam padrão e o HPA escala os pods, mas não há alta disponibilidade do nó.

### 2. Um banco gerenciado por serviço
- **Contexto**: a Fase 3 pede banco gerenciado; a Fase 4 pede um por serviço, com SQL e NoSQL.
- **Decisão**: Aurora para a OS e DynamoDB para os outros dois, cada um criado pelo Terraform do próprio serviço.
- **Consequência**: não há consulta cruzada entre bancos. O que um serviço precisa do outro vem por API ou mensagem.

### 3. Saga orquestrada
Está no [README do os-service](https://github.com/Software-Architecture-Group-7-FIAP/os-service#adr-saga-orquestrada).

### 4. SQS/SNS FIFO com outbox
- **Contexto**: gravar no banco e enviar a mensagem são duas operações. Uma queda no meio perderia a mensagem.
- **Decisão**: a mensagem é gravada na mesma transação do dado e enviada em seguida. As filas são FIFO, com grupo igual ao id da OS.
- **Consequência**: uma mensagem pode ser entregue duas vezes, então todo consumidor é idempotente.

### 5. Login do cliente consulta a API do os-service
- **Contexto**: na Fase 3 a Lambda lia a tabela de clientes, que agora pertence ao `os-service`.
- **Decisão**: chamada síncrona à API interna dele.
- **Consequência**: um cliente recém-cadastrado já consegue entrar, mas o login depende do `os-service` no ar.

### 6. O pagamento é confirmado por consulta
- **Contexto**: o retorno do checkout e o webhook chegam por rotas públicas, e qualquer um pode chamá-las.
- **Decisão**: os dois só informam um id. O `billing-service` consulta o Mercado Pago com a própria credencial e confere o orçamento e o valor.
- **Consequência**: um aviso falso não muda nada, e avisos repetidos são inofensivos.

### 7. O trace viaja dentro da mensagem
- **Contexto**: o agente do New Relic não propaga o trace por SQS e SNS, e o outbox envia fora da requisição original.
- **Decisão**: a mensagem leva os cabeçalhos W3C do trace.
- **Consequência**: cada ação humana começa um trace novo; os ids da saga e da OS ligam todos.

As decisões da Fase 3 continuam no [repositório legado](https://github.com/Software-Architecture-Group-7-FIAP/auto-shop-system/tree/main/docs/architecture/decisions).

## Limites conhecidos

Aceitos porque o ambiente é de estudo, sem dados nem dinheiro reais. Cada README repete os que valem para o próprio serviço.

- **IAM por nó**: todos os pods usam a role da EC2. Um pod de hml consegue ler os segredos de prod.
- **Prod sem proteção contra exclusão**: Aurora com backup de 1 dia e sem snapshot final; DynamoDB sem PITR.
- **Um papel só**: todo funcionário logado faz tudo.
- **Um pagamento recusado encerra o orçamento** e compensa a saga. O cliente precisa de um novo orçamento.
- **Login por CPF** em prod é ligado depois do primeiro deploy da `lambda-auth` em prod (`customer_auth_environments`, no `k8s-infra`).
- **Nó único**: se a EC2 cair, o sistema para. As mensagens esperam na fila por até 14 dias.
- **Plataforma desligada por padrão**, por custo. Os links só respondem com ela ligada.
- **HTTP até a EC2**, vindo do gateway e da `lambda-auth` (que envia o CPF e o token interno): o certificado fica na borda, não no nó. Do cliente até o gateway é HTTPS.
- **SES em sandbox**, de propósito: só recebe e-mail quem tem o endereço verificado. Os clientes fictícios não geram e-mail para estranhos.
- **Reembolso pela API no sandbox**: já funcionou em hml, mas o Mercado Pago também já recusou a chamada do vendedor de teste. Se recusar, o reembolso é feito pelo painel e a mensagem da DLQ é reenviada.
