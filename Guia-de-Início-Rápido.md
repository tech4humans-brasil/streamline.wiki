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
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "MONGO_URI": "sua-string-conexao-mongodb",
    "JWT_SECRET": "seu-jwt-secret-super-seguro",
    "FRONTEND_URL": "http://localhost:5173",
    "SENDGRID_API_KEY": "sua-chave-sendgrid",
    "NODE_ENV": "development"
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