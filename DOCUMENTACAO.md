# Documentação: Modernização do Moodle LMS com Containers Serverless na AWS

## 📋 Visão Geral

Este projeto implementa uma arquitetura moderna e escalável para hospedar o **Moodle LMS (Learning Management System)** na AWS utilizando tecnologias de containers serverless. A solução foi desenvolvida usando **AWS CDK (Cloud Development Kit)** e aproveita os serviços gerenciados da AWS para criar uma infraestrutura altamente disponível, elástica e econômica.

### Objetivo Principal

Modernizar a infraestrutura do Moodle, transformando uma arquitetura tradicional em uma solução cloud-native que oferece:
- **Alta disponibilidade** e resiliência
- **Escalabilidade automática** baseada em demanda
- **Redução de custos** através de Fargate Spot
- **Segurança** em múltiplas camadas
- **Monitoramento** e observabilidade completos

---

## 🏗️ Arquitetura da Solução

### Diagrama de Componentes

```
┌─────────────────────────────────────────────────────────────┐
│                    CloudFront + WAF                         │
│              (CDN Global + Proteção DDoS)                   │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│         Application Load Balancer (HTTPS)                  │
│              (Terminação SSL/TLS)                          │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼──────┐ ┌────▼─────┐ ┌─────▼──────┐
│  ECS Fargate │ │ ECS      │ │ ECS        │
│  Container 1 │ │ Fargate  │ │ Fargate    │
│              │ │ Spot     │ │ Spot       │
│  Moodle App  │ │ Container│ │ Container  │
└───────┬──────┘ └────┬─────┘ └─────┬──────┘
        │             │             │
        └─────────────┼─────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
┌───────▼──────┐ ┌───▼──────┐ ┌────▼──────┐
│   RDS MySQL  │ │ ElastiCache│ │   EFS    │
│   (Multi-AZ) │ │   Redis   │ │ (Storage)│
│              │ │  Cluster  │ │          │
└──────────────┘ └───────────┘ └──────────┘
```

### Fluxo de Requisições

1. **Usuário** → Acessa via CloudFront (CDN global)
2. **CloudFront** → Distribui conteúdo e protege contra DDoS (WAF)
3. **ALB** → Balanceia carga entre containers ECS
4. **ECS Fargate** → Executa containers Moodle (auto-scaling)
5. **RDS MySQL** → Armazena dados da aplicação
6. **ElastiCache Redis** → Cache de sessões e performance
7. **EFS** → Armazenamento persistente de arquivos

---

## 🔧 Componentes Principais

### 1. **Amazon ECS com Fargate**

**Descrição**: Orquestração de containers serverless sem necessidade de gerenciar servidores.

**Características**:
- **Cluster**: `moodle-ecs-cluster`
- **Task Definition**: 2 vCPU, 4GB RAM por container
- **Capacity Providers**:
  - **75% Fargate Spot** (economia de até 70%)
  - **25% Fargate On-Demand** (garantia de disponibilidade)
- **Auto-scaling**: Escala de 1 a 10 containers baseado em CPU (target: 50%)
- **Health Checks**: Grace period de 1800 segundos
- **Circuit Breaker**: Rollback automático em caso de falha

**Benefícios**:
- ✅ Sem gerenciamento de servidores
- ✅ Escalabilidade automática
- ✅ Redução significativa de custos com Spot
- ✅ Alta disponibilidade com múltiplas zonas

### 2. **Amazon RDS MySQL**

**Descrição**: Banco de dados gerenciado para armazenar dados do Moodle.

**Configuração**:
- **Engine**: MySQL 8.0.32
- **Instance Type**: `t4g.medium` (ARM-based, mais econômico)
- **Storage**: 30GB inicial, auto-scaling até 300GB (GP3)
- **Backup**: Retenção de 7 dias
- **Encryption**: Criptografia em repouso habilitada
- **Performance Insights**: Habilitado para monitoramento
- **Multi-AZ**: Configurável (atualmente single-AZ para economia)

**Segurança**:
- Credenciais armazenadas em AWS Secrets Manager
- Conexões apenas via Security Groups
- Criptografia SSL/TLS

### 3. **Amazon ElastiCache Redis**

**Descrição**: Cache em memória para sessões e otimização de performance.

**Configuração**:
- **Engine**: Redis
- **Instance Type**: `cache.t4g.small`
- **Cluster Mode**: 2 nós com failover automático
- **Encryption**: At-rest encryption habilitada
- **Multi-AZ**: Failover automático configurado

**Uso no Moodle**:
- Cache de sessões de usuários
- Cache de queries frequentes
- Redução de carga no banco de dados

### 4. **Amazon EFS (Elastic File System)**

**Descrição**: Sistema de arquivos compartilhado e persistente.

**Características**:
- **Lifecycle Policy**: Transição para IA após 30 dias
- **Performance Mode**: General Purpose
- **Throughput Mode**: Elastic (escala automaticamente)
- **Backup**: Automático habilitado
- **Mount Point**: `/bitnami` nos containers

**Uso**:
- Armazenamento de arquivos de cursos
- Uploads de usuários
- Dados persistentes do Moodle

### 5. **Application Load Balancer (ALB)**

**Descrição**: Balanceador de carga de aplicação com terminação SSL.

**Configuração**:
- **Tipo**: Internet-facing
- **Protocolo**: HTTPS (porta 443)
- **Redirect**: HTTP → HTTPS automático
- **Health Check**: Timeout de 20 segundos
- **Target Group**: Containers na porta 8080

**Certificados**:
- SSL/TLS via AWS Certificate Manager (ACM)
- Renovação automática

### 6. **Amazon CloudFront**

**Descrição**: CDN global para distribuição de conteúdo.

**Características**:
- **Domain**: `ava.faculdadejardins.com.br`
- **Protocol**: Redirect HTTP → HTTPS
- **Cache Policy**: Desabilitado (conteúdo dinâmico)
- **Origin Timeout**: 60 segundos
- **WAF Integration**: Proteção contra ataques

**Benefícios**:
- ✅ Latência reduzida globalmente
- ✅ Proteção DDoS integrada
- ✅ Redução de custos de transferência

### 7. **AWS WAF (Web Application Firewall)**

**Descrição**: Proteção contra ataques web na camada do CloudFront.

**Regras Configuradas**:
- **AWS Managed Rules**: IP Reputation List
- **Proteção**: Contra IPs maliciosos conhecidos
- **Monitoring**: CloudWatch Metrics habilitado

### 8. **Amazon VPC**

**Descrição**: Rede isolada e segura para todos os recursos.

**Estrutura**:
- **Availability Zones**: 2 AZs para alta disponibilidade
- **Subnets**:
  - Públicas: ALB
  - Privadas: ECS, RDS, Redis
- **NAT Gateway**: 1 (para economia)
- **VPC Endpoints**:
  - ECR Interface Endpoint
  - S3 Gateway Endpoint
- **Flow Logs**: Habilitado para auditoria

---

## 🐳 Container Docker Customizado

### Base Image
- **Imagem Base**: `bitnami/moodle:4.5.1`
- **Versão Moodle**: 4.5.1

### Otimizações Implementadas

#### 1. **PHP Configuration**
```dockerfile
- Error logging para stderr (logs centralizados)
- OPcache habilitado (performance)
- Upload limits aumentados (128MB)
- Memory limit ilimitado
- Max execution time: 120 segundos
```

#### 2. **Extensões PECL Instaladas**
- **igbinary**: Serialização binária (performance)
- **redis**: Conexão com ElastiCache Redis

#### 3. **Configurações de Segurança**
- Permissões de arquivos otimizadas
- Cache directory preparado (`/var/local/cache`)

---

## 🔒 Segurança

### Camadas de Segurança

1. **WAF (CloudFront)**
   - Proteção contra DDoS
   - Filtragem de tráfego malicioso
   - IP Reputation List

2. **Network Security**
   - VPC isolada
   - Security Groups (controle de tráfego)
   - Subnets privadas para recursos sensíveis

3. **Data Encryption**
   - **In Transit**: SSL/TLS em todas as conexões
   - **At Rest**: 
     - RDS: Criptografia habilitada
     - Redis: Encryption at-rest
     - EFS: Criptografia em trânsito

4. **Secrets Management**
   - Credenciais em AWS Secrets Manager
   - Rotação automática de senhas
   - Sem hardcoding de secrets

5. **Access Control**
   - IAM roles com princípio de menor privilégio
   - ECR VPC endpoints (sem exposição pública)

6. **Monitoring & Auditing**
   - CloudTrail para auditoria de API
   - VPC Flow Logs
   - CloudWatch Logs e Metrics

---

## 📈 Escalabilidade e Performance

### Auto-Scaling

**ECS Service Scaling**:
- **Mínimo**: 1 container
- **Máximo**: 10 containers
- **Métrica**: CPU Utilization (target: 50%)
- **Tempo de resposta**: Escala rápida em minutos

**RDS Auto-Scaling**:
- **Storage**: 30GB → 300GB automático
- **Performance**: Performance Insights para otimização

### Estratégia de Capacity Providers

**Mix Otimizado**:
- **75% Fargate Spot**: Economia significativa
- **25% Fargate On-Demand**: Garantia de disponibilidade

**Benefício**: Redução de custos de até 70% mantendo alta disponibilidade.

### Performance Optimizations

1. **Redis Cache**: Reduz carga no banco de dados
2. **OPcache**: Acelera execução PHP
3. **CloudFront CDN**: Reduz latência global
4. **EFS Elastic Throughput**: Escala automaticamente

---

## 💰 Otimização de Custos

### Estratégias Implementadas

1. **Fargate Spot** (75% da carga)
   - Economia: até 70% vs On-Demand
   - Ideal para workloads tolerantes a interrupções

2. **Instance Types ARM-based**
   - RDS: `t4g.medium` (Graviton2)
   - Redis: `cache.t4g.small` (Graviton2)
   - Benefício: ~20% mais barato que x86

3. **NAT Gateway Único**
   - Compartilhado entre AZs
   - Economia vs múltiplos NATs

4. **EFS Lifecycle Policies**
   - Transição para Infrequent Access após 30 dias
   - Redução de custos de storage

5. **Auto-Scaling Inteligente**
   - Escala para baixo quando não há demanda
   - Evita custos de recursos ociosos

### Estimativa de Custos Mensais (aproximada)

- **ECS Fargate**: ~$150-300 (dependendo do uso)
- **RDS MySQL**: ~$80-120
- **ElastiCache Redis**: ~$30-50
- **EFS**: ~$10-30
- **ALB**: ~$20-25
- **CloudFront**: ~$10-50 (dependendo do tráfego)
- **Data Transfer**: ~$20-50
- **Outros (WAF, CloudTrail)**: ~$10-20

**Total Estimado**: ~$330-645/mês (varia com uso real)

---

## 🚀 Deployment e Configuração

### Pré-requisitos

1. **AWS Account** configurada
2. **AWS CLI** instalado e configurado
3. **Node.js** 18+ e npm
4. **Docker** (para build da imagem)
5. **AWS CDK CLI**: `npm install -g aws-cdk`

### Configuração

O projeto usa **CDK Context** para configuração. Edite `cdk.json`:

```json
{
  "context": {
    "app-config/albCertificateArn": "arn:aws:acm:...",
    "app-config/cfCertificateArn": "arn:aws:acm:...",
    "app-config/cfDomain": "seu-dominio.com",
    "app-config/moodleImageUri": "seu-ecr-repo/moodle-image:latest",
    "app-config/serviceReplicaDesiredCount": 1,
    "app-config/rdsInstanceType": "t4g.medium",
    "app-config/elastiCacheRedisInstanceType": "cache.t4g.small"
  }
}
```

### Passos de Deploy

1. **Build da Imagem Docker**:
```bash
cd src/image/src
docker build -t moodle-image .
docker tag moodle-image:latest <account>.dkr.ecr.<region>.amazonaws.com/moodle-image:latest
```

2. **Push para ECR**:
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account>.dkr.ecr.us-east-1.amazonaws.com
docker push <account>.dkr.ecr.us-east-1.amazonaws.com/moodle-image:latest
```

3. **Instalar Dependências CDK**:
```bash
cd src/cdk
npm install
```

4. **Bootstrap CDK** (primeira vez):
```bash
cdk bootstrap aws://<account>/<region>
```

5. **Deploy**:
```bash
cdk deploy --all
```

### Outputs do Stack

Após o deploy, o CDK retorna:
- **APPLICATION-LOAD-BALANCER-DNS-NAME**: URL do ALB
- **CLOUDFRONT-DNS-NAME**: URL do CloudFront
- **MOODLE-USERNAME**: Usuário admin (`moodleadmin`)
- **MOODLE-PASSWORD-SECRET-ARN**: ARN do secret com senha
- **MOODLE-REDIS-PRIMARY-ENDPOINT**: Endpoint do Redis
- **ECS-CLUSTER-NAME**: Nome do cluster
- **VPC-ID**: ID da VPC criada

---

## 📊 Monitoramento e Observabilidade

### CloudWatch Metrics

- **ECS**: CPU, Memory, Task Count
- **RDS**: CPU, Connections, Storage
- **Redis**: CPU, Memory, Connections
- **ALB**: Request Count, Response Time
- **CloudFront**: Requests, Data Transfer
- **WAF**: Blocked Requests

### CloudWatch Logs

- **ECS Containers**: Logs da aplicação Moodle
- **VPC Flow Logs**: Tráfego de rede
- **CloudTrail**: Auditoria de API calls

### Alertas Configurados

- **RDS Events**: SNS para eventos críticos
  - Availability issues
  - Configuration changes
  - Failures
  - Maintenance
  - Low storage

### Container Insights

- Habilitado no cluster ECS
- Métricas detalhadas de containers
- Performance insights

---

## 🔄 High Availability e Disaster Recovery

### Alta Disponibilidade

1. **Multi-AZ**: Recursos distribuídos em 2 Availability Zones
2. **Auto-Scaling**: Múltiplos containers para redundância
3. **Load Balancing**: Distribuição de carga
4. **Redis Failover**: Failover automático configurado
5. **RDS Backups**: Backups automáticos diários (7 dias)

### Disaster Recovery

1. **EFS Backups**: Automáticos habilitados
2. **RDS Snapshots**: Automáticos + retenção de 7 dias
3. **Infrastructure as Code**: Recriação rápida via CDK
4. **Secrets Manager**: Credenciais seguras e recuperáveis

---

## 🎯 Casos de Uso

### Ideal Para

✅ **Instituições de Ensino** que precisam de:
- Plataforma LMS escalável
- Suporte a múltiplos usuários simultâneos
- Alta disponibilidade
- Redução de custos operacionais

✅ **Organizações** que buscam:
- Modernização de infraestrutura legacy
- Migração para cloud
- Automação de operações
- Compliance e segurança

### Benefícios para Instituições

1. **Escalabilidade**: Suporta crescimento de alunos sem reestruturação
2. **Custo-Benefício**: Redução significativa vs infraestrutura tradicional
3. **Manutenção**: Gerenciamento mínimo (serverless)
4. **Performance**: CDN global + cache Redis
5. **Segurança**: Múltiplas camadas de proteção

---

## 🛠️ Tecnologias Utilizadas

### AWS Services
- **ECS Fargate**: Container orchestration
- **RDS MySQL**: Managed database
- **ElastiCache Redis**: In-memory cache
- **EFS**: Shared file storage
- **ALB**: Application load balancer
- **CloudFront**: CDN
- **WAF**: Web application firewall
- **VPC**: Virtual private cloud
- **Secrets Manager**: Secrets management
- **CloudWatch**: Monitoring & logging
- **CloudTrail**: Audit logging
- **ACM**: SSL/TLS certificates
- **SNS**: Notifications

### Ferramentas de Desenvolvimento
- **AWS CDK**: Infrastructure as Code (TypeScript)
- **Docker**: Containerization
- **Node.js/TypeScript**: CDK development
- **Bitnami Moodle**: Base image

---

## 📝 Próximos Passos e Melhorias

### Possíveis Melhorias

1. **Multi-Region**: Deploy em múltiplas regiões para DR
2. **RDS Multi-AZ**: Habilitar para maior disponibilidade
3. **Redis Multi-AZ**: Habilitar para produção crítica
4. **CI/CD Pipeline**: Automatizar build e deploy
5. **Monitoring Avançado**: X-Ray para tracing distribuído
6. **Cost Optimization**: Reserved Instances para RDS
7. **Backup Automation**: Backups automatizados para EFS
8. **Blue/Green Deployments**: Zero-downtime deployments

### Expansões Futuras

- Integração com outros serviços AWS (S3 para mídia)
- Machine Learning para recomendações de cursos
- Analytics avançado com Amazon QuickSight
- Integração com sistemas acadêmicos via API Gateway

---

## 📚 Referências

- **Blog Post Original**: [Modernize Moodle LMS with AWS serverless containers](https://aws.amazon.com/blogs/publicsector/modernize-moodle-lms-aws-serverless-containers/)
- **AWS CDK Documentation**: https://docs.aws.amazon.com/cdk/
- **Moodle Documentation**: https://docs.moodle.org/
- **Bitnami Moodle**: https://bitnami.com/stack/moodle

---

## 👥 Contribuição

Este projeto segue as diretrizes de contribuição definidas em `CONTRIBUTING.md`. Contribuições são bem-vindas!

---

## 📄 Licença

Consulte o arquivo `LICENSE` para mais informações sobre a licença deste projeto.

---

**Desenvolvido com ❤️ usando AWS CDK**

