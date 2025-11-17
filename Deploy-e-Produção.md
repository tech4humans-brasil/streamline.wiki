# 🚀 Deployment & Production Guide

Guia prático para deploy do Streamline em produção na Azure.

## 🎯 Visão Geral do Processo

O deploy do Streamline segue este fluxo:

1. **Terraform** → Provisiona toda a infraestrutura Azure automaticamente
2. **Portal Azure** → Verificação e ajustes finos se necessário
3. **GitHub Secrets** → Configuração de credenciais para CI/CD
4. **GitHub Actions** → Deploy automático ao fazer push para `main` ou `develop`

**Não há necessidade de comandos CLI para deploy** - tudo é automatizado via GitHub Actions após a infraestrutura estar pronta.

## 📋 Pré-requisitos

- **Conta Azure** ativa com permissões de Contributor ou superior
- **Acesso ao Portal Azure** (https://portal.azure.com)
- **Repositório GitHub** com acesso de administrador
- **Terraform** >= 1.0 (opcional, para IaC)
- **Node.js** >= 20.0.0 (apenas para desenvolvimento local)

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

## 🔧 1. Provisionamento da Infraestrutura via Terraform

O projeto utiliza **Terraform** para provisionar automaticamente toda a infraestrutura necessária na Azure. Este é o **primeiro passo obrigatório** para criar o ambiente de produção.

### 1.1 Configurar variáveis Terraform

Crie um arquivo `terraform.tfvars` no diretório `/IaC/src/production/`:

```hcl
RESOURCE_GROUP           = "prod-streamline-rg"
LOCATION                 = "eastus2"
FRONTEND_URL             = "https://prod-streamline.azurestaticapps.net"  # ou seu domínio
JWT_SECRET               = "seu-jwt-secret-super-seguro-aqui"
JWT_RESET_PASSWORD_SECRET = "seu-jwt-reset-secret-aqui"
SENDGRID_API_KEY         = "SG.xxxxxxxxxxxxx"
EMAIL_ACCOUNT            = "noreply@seu-dominio.com"
DISCORD_WEBHOOK_URL      = "https://discord.com/api/webhooks/xxx"
NODE_ENV                 = "production"
```

### 1.2 Executar Terraform

O Terraform criará automaticamente todos os recursos necessários:

```bash
cd IaC/src/production

# Autenticar na Azure (apenas uma vez)
az login

# Inicializar Terraform
terraform init

# Verificar o que será criado
terraform plan

# Criar a infraestrutura
terraform apply
```

### 1.3 Recursos criados pelo Terraform

O `terraform apply` provisiona automaticamente:

✅ **Resource Group** (`prod-streamline-rg`)
✅ **CosmosDB** (MongoDB API, modo Serverless)
✅ **Service Bus** + 7 filas automaticamente criadas:
   - `send_email`, `change_status`, `swap_workflow`, `interaction`
   - `interaction_process`, `web_request`, `conditional`, `script`
✅ **Storage Accounts** (2x: arquivos + functions)
✅ **Log Analytics Workspace** + **Application Insights**
✅ **Service Plan** (Consumption Y1 - Linux)
✅ **Function App** Backend (Node.js 20)
✅ **Static Web App** (Frontend React)

**Variáveis de ambiente** do Function App também são configuradas automaticamente pelo Terraform, incluindo connection strings, JWT secrets, SendGrid, etc.

### 1.4 Anotar outputs importantes

Após o `terraform apply`, salve os outputs exibidos:
- **CosmosDB Connection String**
- **Service Bus Connection String**  
- **Storage Account Connection Strings**
- **Application Insights Instrumentation Key**

Você precisará de alguns desses valores para verificações e troubleshooting.

## 📦 2. Verificar Configurações no Portal Azure

O Terraform já configurou automaticamente as variáveis de ambiente e CORS. Esta seção é para **verificação e ajustes** se necessário.

### 2.1 Verificar Variáveis de Ambiente (Function App)

Portal Azure → **Function App** → `prod-streamline-services` → **Configuration** → **Application settings**

Confirme que essas variáveis foram criadas automaticamente pelo Terraform:

```
✅ FUNCTIONS_WORKER_RUNTIME              = node
✅ APPINSIGHTS_INSTRUMENTATIONKEY        = [auto-configurado]
✅ APPLICATIONINSIGHTS_CONNECTION_STRING = [auto-configurado]
✅ AzureWebJobsStorage                   = [auto-configurado]
✅ AZURE_SERVICE_BUS_CONNECTION_STRING   = [auto-configurado]
✅ AZURE_STORAGE_CONNECTION_STRING       = [auto-configurado]
✅ MONGO_URI                             = [auto-configurado]
✅ MONGO_PARAMS                          = [auto-configurado]
✅ JWT_SECRET                            = [do terraform.tfvars]
✅ JWT_RESET_PASSWORD_SECRET             = [do terraform.tfvars]
✅ FRONTEND_URL                          = [do terraform.tfvars]
✅ EMAIL_ACCOUNT                         = [do terraform.tfvars]
✅ SENDGRID_API_KEY                      = [do terraform.tfvars]
✅ LOGGING                               = false
✅ NODE_ENV                              = [do terraform.tfvars]
✅ DISCORD_WEBHOOK_URL                   = [do terraform.tfvars]
```

**Se alguma variável estiver faltando ou incorreta**, você pode adicionar/editar manualmente:
- Clique em **+ New application setting** ou clique na variável existente
- **Save** após alterações

### 2.2 Verificar CORS

Portal Azure → **Function App** → `prod-streamline-services` → **Configuration** → **CORS**

O Terraform já configurou, mas confirme:
- ✅ `https://prod-streamline.azurestaticapps.net` está na lista
- ✅ **Enable Access-Control-Allow-Credentials** está marcado

Se usar domínio customizado, adicione-o aqui também.

## 🌐 3. Obter Tokens de Deployment

### 3.1 Deployment Token do Static Web App

1. Portal Azure → **Static Web Apps** → `prod-streamline`
2. Vá em **Configuration** (ou **Settings**)
3. Clique em **Manage deployment token**
4. Copie o token (você precisará dele para o GitHub Secrets)

### 3.2 Publish Profile do Function App (Opcional)

Se não usar Azure OIDC, você pode usar Publish Profile:

1. Portal Azure → **Function App** → `prod-streamline-services`
2. Clique em **Get publish profile** (no menu superior)
3. Salve o arquivo XML baixado
4. Copie todo o conteúdo do arquivo

Repita para o Assistant se necessário.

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

### 4.3 Configurar Azure OIDC (Autenticação Segura)

Para autenticação sem senha via Federated Credentials:

#### No Portal Azure:

1. **Microsoft Entra ID** (antigo Azure AD) → **App registrations** → **New registration**
   - Nome: `GitHub-Actions-Streamline`
   - Supported account types: Single tenant
   - **Register**

2. Copie:
   - **Application (client) ID** → será o `AZURE_CLIENT_ID`
   - **Directory (tenant) ID** → será o `AZURE_TENANT_ID`

3. Vá em **Certificates & secrets** → **Federated credentials** → **Add credential**
   - Federated credential scenario: **GitHub Actions deploying Azure resources**
   - Organization: `seu-usuario-ou-org`
   - Repository: `streamline`
   - Entity type: **Branch**
   - GitHub branch name: `main`
   - Name: `GitHubActions-Main`
   - **Add**

4. Repita para branch `develop` se necessário

5. **Atribuir permissões:**
   - Vá em **Subscriptions** → sua subscription → **Access control (IAM)**
   - **+ Add** → **Add role assignment**
   - Role: **Contributor**
   - Assign access to: **User, group, or service principal**
   - Select: Busque e selecione `GitHub-Actions-Streamline`
   - **Save**

Agora você tem os 3 valores necessários:
- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_SUBSCRIPTION_ID` (ID da sua subscription)

### 4.4 Ambientes GitHub

Configure em **Settings → Environments**:

- **Development**: Para branch `develop`
- **Production**: Para branch `main` (com proteção e approvals se desejar)

Cada ambiente pode ter suas próprias variáveis e secrets específicos.

## 🔐 5. Configurações Finais

### 5.1 Domínio Personalizado (Opcional)

Se quiser usar seu próprio domínio:

1. **Static Web App** → `prod-streamline` → **Custom domains**
2. Clique em **+ Add**
3. Digite seu domínio: `app.seudominio.com`
4. Copie os registros DNS exibidos (CNAME ou TXT)
5. Adicione esses registros no seu provedor DNS (Cloudflare, GoDaddy, etc.)
6. Volte ao Azure e clique em **Validate + Add**

**SSL/TLS:** Gerenciado automaticamente pelo Azure após validação.

### 5.2 Validar Configurações

1. **Function App:** Verifique se todas as variáveis de ambiente estão salvas
2. **CORS:** Confirme que o frontend está nas origens permitidas
3. **Service Bus:** Confirme que as 7 filas foram criadas
4. **CosmosDB:** Teste a conexão copiando a connection string

## 📊 6. Primeiro Deploy

Com tudo configurado, faça o primeiro deploy:

### 6.1 Via GitHub Actions (Recomendado)

1. Faça commit das suas alterações:
```bash
git add .
git commit -m "chore: configure production environment"
```

2. Push para `main` ou `develop`:
```bash
git push origin main
```

3. Acompanhe no GitHub:
   - Vá em **Actions** no seu repositório
   - Veja os workflows rodando: `[CD] Backend`, `[CD] Frontend`, `[CD] Assistant`
   - Aguarde todos os checkmarks verdes ✅

### 6.2 Acompanhar no Portal Azure

Enquanto o deploy roda:

1. **Function App** → `prod-streamline-services` → **Deployment Center**
   - Veja o status do deployment

2. **Static Web App** → `prod-streamline` → **GitHub Action runs**
   - Link direto para o workflow do GitHub

### 6.3 Validar Deploy

Após sucesso dos workflows:

1. Acesse a URL do Static Web App: `https://prod-streamline.azurestaticapps.net`
2. Teste o login
3. Crie um workflow de teste
4. Verifique logs no Application Insights

## 📊 7. Monitoramento e Logs

### 7.1 Application Insights

Portal Azure → **Application Insights** → `prod-streamline-insights`:

- **Live Metrics**: Monitore requests em tempo real
- **Failures**: Veja exceções e erros
- **Performance**: Analise tempo de resposta
- **Logs**: Query com Kusto (KQL)

### 7.2 Function App Logs

Portal Azure → **Function App** → `prod-streamline-services` → **Log stream**

Veja logs em tempo real das execuções.

### 7.3 Service Bus Monitoring

Portal Azure → **Service Bus** → `prod-streamline-sbus` → **Queues**

Monitore:
- Quantidade de mensagens ativas
- Mensagens dead-letter (erros)
- Taxa de processamento

### 7.4 CosmosDB Metrics

Portal Azure → **Azure Cosmos DB** → `prod-streamline-cosmosdb` → **Metrics**

Acompanhe:
- Request Units (RU/s) consumidas
- Storage utilizado
- Latência de operações

## 🚨 8. Rollback e Troubleshooting

### 8.1 Rollback via GitHub

A forma mais segura é fazer revert do commit e push:

```bash
# Reverter último commit
git revert HEAD

# Push para disparar novo deploy
git push origin main
```

Ou redeploy de commit específico:

```bash
# Criar nova branch do commit anterior
git checkout -b rollback-to-stable <commit-hash-anterior>
git push origin rollback-to-stable

# Fazer PR e merge para main
```

### 8.2 Rollback Manual (Emergência)

**Function App:**
1. Portal Azure → **Function App** → **Deployment Center**
2. Vá em **Logs**
3. Encontre deployment anterior estável
4. Clique em **Redeploy**

**Static Web App:**
1. Portal Azure → **Static Web App** → **History**
2. Selecione versão anterior
3. Clique em **Redeploy**

### 8.3 Problemas Comuns

**Erro: "Cannot connect to MongoDB"**
- Verifique MONGO_URI e MONGO_PARAMS nas variáveis da Function App
- Confirme que CosmosDB permite acesso público ou configurou IP whitelist

**Erro: "CORS policy"**
- Adicione a origem do frontend no CORS da Function App
- Verifique se `Access-Control-Allow-Credentials` está habilitado

**Erro: "Service Bus queue not found"**
- Confirme que as 7 filas foram criadas no namespace
- Verifique a connection string do Service Bus

**Frontend não carrega:**
- Verifique se `VITE_BASE_URL` aponta para a URL correta do backend
- Confirme que build foi feito com variáveis de produção