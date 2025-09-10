# 🚀 Infraestrutura Automatizada com AWS CloudFormation

## 📄 Descrição

Este projeto utiliza **AWS CloudFormation** para criar e gerenciar uma infraestrutura automatizada na AWS. Com templates em YAML ou JSON, é possível provisionar recursos AWS de forma consistente, repetível e segura.

## 🎯 Objetivo

- Automatizar a criação e configuração de recursos AWS.
- Facilitar o versionamento e a reutilização da infraestrutura.
- Garantir consistência entre ambientes (dev, staging, prod).
- Reduzir erros manuais na configuração.

## 🛠️ Pré-requisitos

- Conta AWS ativa com permissões para criar recursos.
- AWS CLI instalado e configurado.
- Familiaridade básica com YAML ou JSON.
- (Opcional) AWS CloudFormation Designer para editar templates visualmente.

## ⚙️ Passo a Passo para Criar a Stack

### Passo 1: Preparar o Template

- Crie um arquivo YAML ou JSON descrevendo os recursos AWS desejados.
- Exemplos de recursos: EC2, VPC, S3, IAM Roles, Security Groups, etc.

### Passo 2: Fazer Upload do Template (Opcional)

- Você pode armazenar o template em um bucket S3 para facilitar a referência.

### Passo 3: Criar a Stack via Console ou CLI

**Via Console AWS:**

1. Acesse o console do CloudFormation.
2. Clique em “Create stack” > “With new resources (standard)”.
3. Escolha o template (upload ou S3).
4. Defina parâmetros, tags, permissões e configurações.
5. Clique em “Create stack”.

**Via AWS CLI:**

```bash
aws cloudformation create-stack --stack-name MinhaStack --template-body file://template.yaml --parameters ParameterKey=Nome,ParameterValue=MeuValor
