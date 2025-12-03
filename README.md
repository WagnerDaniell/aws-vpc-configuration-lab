# 🌐 Configuring a VPC Lab

![AWS](https://img.shields.io/badge/AWS-VPC-orange?style=for-the-badge&logo=amazonaws)
![Networking](https://img.shields.io/badge/Networking-Security-blue?style=for-the-badge&logo=aws-vpc)
![Architecture](https://img.shields.io/badge/Architecture-Multi_Tier-green?style=for-the-badge&logo=aws-lambda)

Laboratório prático de criação e configuração de Amazon VPC completa com subnets públicas/privadas, internet gateway, NAT gateway e servidor bastion.

## 🏷️ NOME DO REPOSITÓRIO

**`aws-vpc-configuration-lab`**

## 📝 ABOUT/DESCRIÇÃO

**"Laboratório completo de configuração de Amazon VPC - Implementação de arquitetura de rede multi-tier com segurança, NAT gateway e servidor bastion"**

*Descrição detalhada:*
```
🌐 Lab prático de networking AWS
• Criação de VPC personalizada com CIDR 10.0.0.0/16
• Configuração de subnets públicas e privadas
• Implementação de Internet Gateway e NAT Gateway
• Configuração de route tables e security groups
• Launch de servidor bastion em subnet pública
• Arquitetura de segurança multi-camadas
```

## 🎯 OBJETIVOS DE APRENDIZADO

- ✅ Criar VPC personalizada com configurações específicas
- ✅ Configurar subnets públicas e privadas
- ✅ Implementar Internet Gateway e NAT Gateway
- ✅ Configurar route tables para roteamento correto
- ✅ Lançar servidor bastion em subnet pública
- ✅ Implementar arquitetura de segurança em camadas

## 🏗️ CENÁRIO DA ARQUITETURA

### Arquitetura Final
![Arquitetura Final](images/foto1.jpeg)

| Componente | Especificações | Propósito |
|------------|----------------|-----------|
| **VPC** | Lab VPC (10.0.0.0/16) | Rede isolada |
| **Public Subnet** | 10.0.0.0/24 | Recursos acessíveis publicamente |
| **Private Subnet** | 10.0.2.0/23 | Recursos isolados |
| **Internet Gateway** | Lab IGW | Conexão à internet pública |
| **NAT Gateway** | Lab NAT gateway | Internet para recursos privados |
| **Bastion Server** | t3.micro | Ponto de entrada seguro |

## 🛠️ EXECUÇÃO PASSO A PASSO

### Tarefa 1: Criação da VPC

**Configurações da VPC:**
- **Nome**: `Lab VPC`
- **IPv4 CIDR**: `10.0.0.0/16`
- **Tenancy**: `default`
- **DNS Hostnames**: `Enabled`

![VPC Criada](images/foto2.jpeg)

**Detalhes da VPC:**
- **VPC ID**: `vpc-09e0d9243a6d82db2`
- **Main Route Table**: `rtb-0280ceeee3aab4b30`
- **Main Network ACL**: `acl-0079645875987f83`
- **DNS Resolution**: `Enabled`
- **DNS Hostnames**: `Enabled`

### Tarefa 2: Criação das Subnets

#### Tarefa 2.1: Subnet Pública
- **Nome**: `Public Subnet`
- **CIDR**: `10.0.0.0/24`
- **AZ**: us-west-2a
- **Auto-assign Public IPv4**: `Enabled`

#### Tarefa 2.2: Subnet Privada
- **Nome**: `Private Subnet`
- **CIDR**: `10.0.2.0/23`
- **AZ**: us-west-2a

![Subnets Criadas](images/foto3.jpeg)

### Tarefa 3: Criação do Internet Gateway

**Internet Gateway Configurado:**
- **Nome**: `Lab IGW`
- **Gateway ID**: `igw-0cb4eb939e65533a3`
- **Status**: `Attached` ao Lab VPC

![Internet Gateway](images/foto4.jpeg)

### Tarefa 4: Configuração das Route Tables

#### Route Table Pública:
- **Nome**: `Public Route Table`
- **ID**: `rtb-0755ca4f6e8e99237`
- **Routes**:
  - `0.0.0.0/0` → `igw-0cb4eb939e65533a3` (Internet Gateway)
  - `10.0.0.0/16` → `local` (VPC local)

![Public Route Table](images/foto5.jpeg)

#### Associação com Subnet Pública:
![Associação Subnet Pública](images/foto6.jpeg)

#### Route Table Privada:
- **Nome**: `Private Route Table`
- **ID**: `rtb-0280ceeee3aab4b30`
- **Routes**:
  - `0.0.0.0/0` → `nat-04b6a32c0c72e9275` (NAT Gateway)
  - `10.0.0.0/16` → `local` (VPC local)

![Private Route Table](images/foto12.jpeg)

### Tarefa 5: Lançamento do Bastion Server

**Configurações do Bastion Server:**
- **Nome**: `Bastion Server`
- **AMI**: Amazon Linux 2023
- **Instance Type**: t3.micro
- **VPC**: Lab VPC
- **Subnet**: Public Subnet
- **Security Group**: Bastion Security Group (SSH only)

![Launch Instance](images/foto7.jpeg)

**Detalhes do Bastion Server:**
- **Instance ID**: `i-0175467a61b1e4e58`
- **Public IP**: `16.145.11.245`
- **Private IP**: `10.0.0.122`
- **Subnet**: `subnet-0322da511b355a58f4`
- **Security Group**: Allows SSH from anywhere

![Bastion Server Details](images/foto8.jpeg)

### Tarefa 6: Criação do NAT Gateway

**Configurações do NAT Gateway:**
- **Nome**: `Lab NAT gateway`
- **Subnet**: Public Subnet
- **Connectivity Type**: Public
- **Elastic IP**: Alocado automaticamente

![Create NAT Gateway](images/foto9.jpeg)

**Status do NAT Gateway:**
- **NAT Gateway ID**: `nat-04b6a32c0c72e9275`
- **State**: `Pending` → `Available`
- **Subnet**: `subnet-0322da511b355a58f4`
- **Created**: Nov 27, 2025 22:00:58 GMT-3

![NAT Gateway Details](images/foto10.jpeg)

**Configuração da Route Table Privada com NAT Gateway:**
![Edit Private Route Table](images/foto11.jpeg)

## ⚡ ARQUITETURA TÉCNICA

### Diagrama de Fluxo de Rede
```mermaid
graph TB
    A[Internet] --> B[Internet Gateway]
    B --> C[Public Route Table]
    C --> D[Public Subnet 10.0.0.0/24]
    D --> E[Bastion Server]
    D --> F[NAT Gateway]
    F --> G[Private Route Table]
    G --> H[Private Subnet 10.0.2.0/23]
    H --> I[Private Instance]
    
    E -- SSH --> I
    I -- Internet --> F
    F -- Internet --> B
```

### Especificações de Subnets
| Subnet | CIDR | IPs Disponíveis | Propósito |
|--------|------|----------------|-----------|
| **Public** | 10.0.0.0/24 | 256 IPs | Bastion, NAT Gateway, Load Balancers |
| **Private** | 10.0.2.0/23 | 512 IPs | Aplicações, Bancos de Dados, Backends |

### Configurações de Segurança
- **Bastion Security Group**: SSH apenas (porta 22)
- **Network ACLs**: Configurados por padrão
- **IMDSv2**: Required no Bastion Server
- **Auto-assign Public IP**: Apenas na subnet pública

## 📊 RESULTADOS OBTIDOS

### ✅ Componentes Implementados

| Componente | Status | Especificações | Evidência |
|------------|--------|----------------|-----------|
| **VPC** | ✅ | Lab VPC (10.0.0.0/16) | ![VPC](images/foto2.jpeg) |
| **Public Subnet** | ✅ | 10.0.0.0/24, Auto-assign IP | ![Subnets](images/foto3.jpeg) |
| **Private Subnet** | ✅ | 10.0.2.0/23 | ![Subnets](images/foto3.jpeg) |
| **Internet Gateway** | ✅ | Lab IGW, Attached | ![IGW](images/foto4.jpeg) |
| **Public Route Table** | ✅ | 2 routes, subnet associada | ![Public RT](images/foto5.jpeg) |
| **NAT Gateway** | ✅ | Lab NAT gateway, Public | ![NAT](images/foto10.jpeg) |
| **Private Route Table** | ✅ | 2 routes, NAT gateway | ![Private RT](images/foto12.jpeg) |
| **Bastion Server** | ✅ | t3.micro, Amazon Linux 2023 | ![Bastion](images/foto8.jpeg) |

### ✅ Configurações de Roteamento
- **Public Route Table**: Internet → Internet Gateway
- **Private Route Table**: Internet → NAT Gateway
- **Local Communication**: 10.0.0.0/16 → local

## 🎓 CONCLUSÕES E COMPETÊNCIAS

### ✅ Competências Desenvolvidas
- **VPC Design**: Planejamento de CIDR blocks e subnets
- **Network Routing**: Configuração de route tables e gateways
- **Security Architecture**: Implementação de bastion server e NAT
- **Subnet Strategy**: Separação pública/privada com diferentes propósitos
- **Connectivity**: Configuração de acesso à internet para recursos privados

### 📚 Lições Aprendidas
1. **CIDR Planning**: Escolha apropriada de ranges para crescimento futuro
2. **NAT vs Internet Gateway**: Diferentes propósitos para diferentes needs
3. **Bastion Pattern**: Acesso seguro a instâncias privadas
4. **Route Table Logic**: Como o tráfego é direcionado na VPC
5. **Multi-tier Architecture**: Benefícios de separação de camadas

### 🚀 Aplicações Práticas
- Aplicações web com frontend/backend separados
- Microservices com diferentes requisitos de segurança
- Bancos de dados isolados em subnets privadas
- APIs que requerem acesso limitado à internet
- Ambientes de desenvolvimento/produção segregados

## 📚 RECURSOS ADICIONAIS

### Documentação Oficial
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC Networking Concepts](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Networking.html)
- [NAT Gateway Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)

### Melhores Práticas
```bash
# Estrutura recomendada para VPCs de produção
- Use múltiplas AZs para alta disponibilidade
- Reserve espaço de IP para crescimento futuro
- Use Network ACLs além de Security Groups
- Implemente VPC Flow Logs para auditoria
- Considere VPC Endpoints para serviços AWS
```