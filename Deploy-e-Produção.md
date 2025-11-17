***Streamline Wiki***

# 🚀 Deployment & Production Guide

Guia prático para deploy do Streamline em produção na Azure.

## 📋 Pré-requisitos

- **Azure CLI** instalado e configurado
- **Terraform** >= 1.0
- **Node.js** >= 20.0.0
- **Azure Functions Core Tools** v4
- Conta Azure ativa com permissões apropriadas

## 🏗️ Infraestrutura

A stack de produção utiliza os seguintes recursos Azure:

```
├─ Azure Static Web App      (Frontend React)
├─ Azure Functions           (Backend Node.js 20)
├─ Azure Functions           (Assistant Python 3.11)
├─ Azure CosmosDB            (MongoDB API, Serverless)
├─ Azure Service Bus         (Filas de mensagens: 7 queues)
├─ Azure Storage Account     (Arquivos e blobs)
└─ Application Insights      (Monitoramento e logs)
```

**Filas do Service Bus:**
- `send_email` - Envio de e-mails via SendGrid
- `change_status` - Mudanças de status de atividades
- `swap_workflow` - Troca/transição de workflows
- `interaction` - Interações de usuários
- `interaction_process` - Processamento de interações
- `web_request` - Requisições HTTP externas
- `conditional` - Avaliações condicionais
- `script` - Execução de scripts customizados

## 🔧 1. Provisionamento da Infraestrutura

### 1.1 Configurar variáveis Terraform

Crie um arquivo `terraform.tfvars` em `/IaC/src/production/`:

```hcl
RESOURCE_GROUP           = "prod-streamline-rg"
LOCATION                 = "eastus2"
FRONTEND_URL             = "https://seu-dominio.com"
JWT_SECRET               = "seu-jwt-secret-super-seguro-aqui"
JWT_RESET_PASSWORD_SECRET = "seu-jwt-reset-secret-aqui"
SENDGRID_API_KEY         = "SG.xxxxxxxxxxxxx"
EMAIL_ACCOUNT            = "noreply@seu-dominio.com"
DISCORD_WEBHOOK_URL      = "https://discord.com/api/webhooks/xxx"
NODE_ENV                 = "production"
```

### 1.2 Provisionar recursos

```bash
cd IaC/src/production

# Autenticar na Azure
az login

# Inicializar Terraform
terraform init

# Verificar plano de execução
terraform plan

# Aplicar infraestrutura
terraform apply
```

**Importante:** Guarde os outputs do Terraform (connection strings, keys) - serão necessários para o deploy.

## 📦 2. Deploy do Backend

### 2.1 Build da aplicação

```bash
cd Backend
npm install
npm run build
```

### 2.2 Deploy para Azure Functions

```bash
# Obter o nome da Function App
FUNCTION_APP_NAME="prod-streamline-services"

# Deploy
func azure functionapp publish $FUNCTION_APP_NAME
```

### 2.3 Verificar variáveis de ambiente

As variáveis são configuradas automaticamente pelo Terraform, mas você pode verificar:

```bash
az functionapp config appsettings list \
  --name $FUNCTION_APP_NAME \
  --resource-group prod-streamline-rg
```

## 🌐 3. Deploy do Frontend

### 3.1 Configurar variáveis de ambiente

Crie `.env.production` no diretório `Frontend/`:

```env
VITE_BASE_URL=https://prod-streamline-services.azurewebsites.net/api
VITE_GOOGLE_CLIENT_ID=seu-google-client-id
```

### 3.2 Build e deploy

```bash
cd Frontend
npm install
npm run build

# Deploy para Azure Static Web App
# Obter o deployment token
az staticwebapp secrets list \
  --name prod-streamline \
  --query "properties.apiKey" \
  --output tsv

# Deploy usando SWA CLI ou GitHub Actions (recomendado)
npx @azure/static-web-apps-cli deploy \
  --deployment-token $DEPLOYMENT_TOKEN \
  --app-location ./dist
```

## 🔄 4. CI/CD com GitHub Actions

O projeto já possui workflows configurados em `.github/workflows/`:

### 4.1 Workflows Existentes

**Backend** (`.github/workflows/cd-backend.yml`)
- Dispara em push para `main` ou `develop` branches
- Jobs: install → build → deploy
- Cache de dependências (pnpm-lock.yaml)
- Remove dev dependencies antes do deploy
- Usa Azure OIDC authentication (mais seguro)
- Suporta múltiplos ambientes (Development/Production)

**Frontend** (`.github/workflows/cd-frontend.yml`)
- Dispara em push para `main` ou `develop` branches
- Jobs: install → build → deploy
- Injeta variáveis de ambiente no build
- Deploy para Azure Static Web Apps
- Suporta múltiplos ambientes com configs diferentes

**Assistant** (`.github/workflows/cd-assistant.yml`)
- Backend adicional em Python 3.11
- Deploy apenas em `main` branch
- Azure Functions com Oryx build

### 4.2 Configurar GitHub Secrets

Navegue para **Settings → Secrets and Variables → Actions** e adicione:

**Secrets:**
```
AZURE_CLIENT_ID           # Para autenticação OIDC
AZURE_SUBSCRIPTION_ID     # ID da subscription Azure
AZURE_TENANT_ID           # ID do tenant Azure
TOKEN                     # API token do Static Web App
SENTRY_AUTH_TOKEN         # Token do Sentry (opcional)
GA_TOKEN                  # Google Analytics (opcional)
GOOGLE_CLIENT_ID          # OAuth Google
PUBLISH_PROFILE_ASSISTANT # Publish profile do Assistant
```

**Variables (Repository Variables):**
```
FUNCTION_NAME             # Nome da Function App (ex: prod-streamline-services)
VITE_BASE_URL            # URL da API (ex: https://prod-streamline-services.azurewebsites.net/api)
```

### 4.3 Configurar Azure OIDC

Para autenticação sem senha (mais seguro), configure Federated Credentials na Azure:

```bash
# Criar Service Principal
az ad sp create-for-rbac \
  --name "GitHub-Actions-Streamline" \
  --role contributor \
  --scopes /subscriptions/{subscription-id}/resourceGroups/prod-streamline-rg \
  --sdk-auth

# Criar Federated Credential para o repositório
az ad app federated-credential create \
  --id <application-id> \
  --parameters '{
    "name": "GitHubActions",
    "issuer": "https://token.actions.githubusercontent.com",
    "subject": "repo:your-org/streamline:ref:refs/heads/main",
    "audiences": ["api://AzureADTokenExchange"]
  }'
```

### 4.4 Ambientes GitHub

Configure em **Settings → Environments**:

- **Development**: Para branch `develop`
- **Production**: Para branch `main` (com proteção e approvals se desejar)

Cada ambiente pode ter suas próprias variáveis e secrets específicos.

## 🔐 5. Configurações de Segurança

### 5.1 CORS

O Terraform já configura CORS automaticamente. Verifique em `main.tf`:

```hcl
cors {
  allowed_origins     = [var.FRONTEND_URL, azurerm_static_web_app.static.default_host_name]
  support_credentials = true
}
```

### 5.2 Domínio Personalizado

Configure DNS apontando para o Static Web App:

```bash
# Obter URL padrão
az staticwebapp show \
  --name prod-streamline \
  --query defaultHostname \
  --output tsv

# Adicionar custom domain (já configurado no Terraform)
```

### 5.3 SSL/TLS

O Azure Static Web App e Functions App já incluem SSL gerenciado automaticamente.

## 📊 6. Monitoramento

### 6.1 Application Insights

Dashboard disponível no portal Azure:
- **Function App**: Monitoramento de execuções e erros
- **Static Web App**: Métricas de performance frontend

```bash
# Ver logs em tempo real
az monitor app-insights metrics show \
  --app prod-streamline-insights \
  --resource-group prod-streamline-rg \
  --metric requests/count
```

### 6.2 Service Bus Monitoring

Monitorar filas de processamento:

```bash
az servicebus queue show \
  --namespace-name prod-streamline-sbus \
  --name send_email \
  --query messageCount
```

## 🔧 7. Manutenção

### 7.1 Backup do Banco de Dados

CosmosDB já está configurado com backup contínuo (`type = "Continuous"` no Terraform).

### 7.2 Scaling

```bash
# Backend (Azure Functions) - Y1 Plan já tem auto-scaling

# Upgrade do Static Web App (se necessário)
az staticwebapp update \
  --name prod-streamline \
  --sku Standard
```

### 7.3 Logs e Troubleshooting

```bash
# Logs do Backend
az functionapp log tail \
  --name prod-streamline-services \
  --resource-group prod-streamline-rg

# Verificar health
curl https://prod-streamline-services.azurewebsites.net/api/health
```

## 🚨 8. Rollback

### Backend
```bash
# Listar deployments
az functionapp deployment list \
  --name prod-streamline-services \
  --resource-group prod-streamline-rg

# Rollback para versão anterior
func azure functionapp publish prod-streamline-services \
  --slot production
```

### Frontend
```bash
# Rollback via portal Azure ou redeploy de commit anterior
git checkout <commit-anterior>
npm run build
# redeploy
```

## 📝 Checklist de Deploy

### Infraestrutura
- [ ] Variáveis de ambiente configuradas no `terraform.tfvars`
- [ ] Autenticação Azure CLI realizada (`az login`)
- [ ] Infraestrutura provisionada com `terraform apply`
- [ ] Outputs do Terraform salvos (connection strings, keys)

### GitHub Actions
- [ ] Secrets configurados no GitHub (AZURE_CLIENT_ID, AZURE_TENANT_ID, etc.)
- [ ] Variables configuradas (FUNCTION_NAME, VITE_BASE_URL)
- [ ] Azure OIDC Federated Credentials criados
- [ ] Environments configurados (Development, Production)

### Deploy de Aplicações
- [ ] Backend buildado e testado localmente
- [ ] Backend deployado via workflow ou manual
- [ ] Assistant deployado (se aplicável)
- [ ] Frontend buildado com variáveis de produção
- [ ] Frontend deployado no Static Web App

### Configurações
- [ ] DNS configurado (se usando domínio personalizado)
- [ ] CORS verificado e funcionando
- [ ] SSL/TLS validado
- [ ] Service Bus queues criadas e acessíveis

### Validação
- [ ] Application Insights recebendo telemetria
- [ ] Testes de smoke realizados
- [ ] Health checks respondendo
- [ ] Logs sendo coletados corretamente
- [ ] Documentação atualizada

## 🔗 URLs de Produção

Após o deploy, suas URLs serão:

- **Frontend**: `https://prod-streamline.azurestaticapps.net` ou seu domínio customizado
- **Backend API**: `https://prod-streamline-services.azurewebsites.net/api`
- **Application Insights**: Portal Azure → prod-streamline-insights