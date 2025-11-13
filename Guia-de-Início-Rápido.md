***Streamline Wiki***

## 🚀 Guia de Início Rápido

### 1. Clone o Repositório
```bash
git clone https://github.com/your-org/streamline.git
cd streamline
```

### 2. Configuração do Backend

```bash
cd Backend
npm install

# Configure as variáveis de ambiente
cp local.example.setting.json local.settings.json
# Edite local.settings.json com suas configurações
```

**Variáveis de Ambiente Necessárias:**
```json
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "AzureWebJobsFeatureFlags": "EnableWorkerIndexing",
    "AzureWebJobsStorage": "sua-connection-string-azure-storage-para-webjobs",
    "AZURE_STORAGE_CONNECTION_STRING": "sua-connection-string-azure-storage-para-aplicacao",
    "AZURE_SERVICE_BUS_CONNECTION_STRING": "sua-connection-string-azure-service-bus",
    "JWT_SECRET": "seu-jwt-secret-de-autenticacao",
    "JWT_RESET_PASSWORD_SECRET": "seu-jwt-secret-de-reset-de-senha",
    "MONGO_ADMIN_DB": "nome-do-banco-de-dados-admin-ou-global",
    "FRONTEND_URL": "url-do-seu-frontend",
    "MONGO_URIa": "uri-mongodb-local",
    "MONGO_URI": "uri-mongodb-cosmosdb-desenvolvimento",
    "MONGO_URIb": "uri-mongodb-cosmosdb-producao",
    "MONGO_PARAMSa": "parametros-mongodb-local",
    "MONGO_PARAMS": "parametros-mongodb-cosmosdb-nuvem",
    "EMAIL_ACCOUNT": "seu-email-de-remetente",
    "SENDGRID_API_KEY": "sua-sendgrid-api-key",
    "LOGGIN": "true-ou-false",
    "DISCORD_WEBHOOK_URL": "seu-discord-webhook-url",
    "NODE_ENV": "development-ou-production"
  },
  "Host": {
    "CORS": "*"
  }
}
```

**Inicie o backend:**
```bash
npm run dev
```

### 3. Configuração do Frontend

```bash
cd Frontend
npm install

# Configure as variáveis de ambiente
cp .env.example .env.local
# Edite .env.local com suas configurações
```

**Variáveis de Ambiente do Frontend:**
```env
VITE_BASE_URL=http://localhost:7071/api
VITE_GOOGLE_CLIENT_ID=seu-google-client-id
```

**Inicie o frontend:**
```bash
npm run dev
```

### 4. Acesse a Aplicação
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:7071/api