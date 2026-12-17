# AWS Serverless Orchestration & IaC — Step Functions & CloudFormation

## 📝 Descrição do Projeto

Projeto de orquestração serverless e Infraestrutura como Código (IaC) na **AWS**, demonstrando o uso integrado do **AWS Step Functions** (Amazon States Language / JSONPath) para controle de fluxo baseado em regras de negócio e do **AWS CloudFormation** (YAML) para provisionamento automatizado de recursos no **Amazon S3**, com auditoria via **CloudWatch** e **CloudTrail**.

## 🗺️ Visão Geral do Fluxo

```mermaid
flowchart LR
    I["Input JSON ({valor: 120})"] --> SF["AWS Step Functions (ASL / JSONPath)"]
    SF --> D{"Choice State: Regra de Negócio"}
    D -->|Condição Atendida| S1["Entrega com Desconto"]
    D -->|Fluxo Padrão| S2["Entrega Padrão"]
    CF["AWS CloudFormation (YAML)"] -->|Provisiona IaC| S3[("Amazon S3 Bucket")]
    SF -->|Logs e Auditoria| CW["CloudWatch & CloudTrail"]
```

---

## 🏗️ Projeto 1: Orquestração com Step Functions

O cenário implementado modela um **Sistema de Entrega com Desconto**, no qual a máquina de estados avalia o payload de entrada e executa transições condicionais de forma declarativa.

### 🛠️ Tecnologias Utilizadas
* **AWS Step Functions**: Orquestração do workflow serverless.
* **Amazon States Language (ASL)**: Definição declarativa da máquina de estados.
* **JSONPath**: Manipulação e consulta de dados no payload.

### 📊 Visualização

* **Diagrama de Estados:**

![Diagrama](./diagrama.png)

* **Execução com Sucesso:**

![Sucesso](./execucao-sucesso.png)

---

## ☁️ Projeto 2: Infraestrutura como Código com CloudFormation

Provisionamento automatizado e reprodutível de um bucket de armazenamento (**Amazon S3**) utilizando template declarativo em YAML no **AWS CloudFormation**.

### 🛠️ Tecnologias Utilizadas
* **AWS CloudFormation**: Gerenciamento e provisionamento de Stacks.
* **YAML**: Definição declarativa do template de infraestrutura.
* **Amazon S3**: Recurso provisionado automaticamente.

### 📊 Evidência de Sucesso
O status **CREATE_COMPLETE** confirma que a infraestrutura foi criada sem erros:

![Status da Stack](./02-cloudformation-stack/stack.png)

---

## 🧠 Insights e Decisões Técnicas

* **Correção de Sintaxe**: A migração de JSONata para **JSONPath** no Step Functions foi crucial para resolver erros de referência (`$`).
* **Automação com IaC**: O CloudFormation demonstrou como reduzir erros manuais e garantir que a infraestrutura seja idêntica e reproduzível em qualquer conta AWS.
* **Monitoramento**: O uso do **CloudWatch** e **CloudTrail** permitiu auditar as ações e monitorar a saúde dos serviços em tempo real.

---

## 🚀 Como Testar (Step Functions)

Para validar o funcionamento, utilize o seguinte input no console da AWS:

```json
{
  "valor": 120
}
```
