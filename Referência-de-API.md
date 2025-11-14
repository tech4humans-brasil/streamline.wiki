***Streamline Wiki***

# 📚 Referência da API: Streamline v1

## 🌐 Visão Geral do Azure Functions

* **URL Base:** `https://[nome-do-function-app].azurewebsites.net/api/`
* **Modelo de Implantação:** Azure Functions (Serverless)
* **Autenticação:** Token JWT no cabeçalho `Authorization: Bearer <token>`. Alguns endpoints são públicos (marcados como `Anonymous`) e não requerem autenticação.
* **Prefixo de Rota:** `/api/` (configurado no `host.json`)
* **Runtime:** Node.js 20 com TypeScript
* **Versão do Azure Functions:** v4

### 🔐 Autenticação

A API utiliza **JSON Web Tokens (JWT)** para autenticação. Para endpoints protegidos, o token deve ser enviado no cabeçalho:

```
Authorization: Bearer <seu-token-jwt>
```

**Obtendo um Token:**
1. Faça login através do endpoint `/api/auth/login` ou `/api/auth/google`
2. Complete a verificação em duas etapas através do endpoint `/api/auth/two-step-validate`
3. Use o token retornado nas requisições subsequentes

**Estrutura do Token JWT:**
O token contém informações sobre o usuário autenticado:
- `id`: ID do usuário
- `name`: Nome do usuário
- `email`: Email do usuário
- `roles`: Papéis/permissões do usuário
- `institutes`: Institutos associados
- `slug`: Identificador do cliente/organização
- `permissions`: Array de permissões granulares

---

## 📌 Endpoints

### Ping - GET /api/ping

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET`, `POST` |
| **Caminho (Route)** | `/api/ping` |
| **Descrição** | Endpoint de health check para verificar se a API está respondendo. |
| **Auth** | `Anonymous` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| name | Query | string | Não | Nome para personalizar a mensagem de resposta. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | API está funcionando corretamente. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "message": "Hello, world!"
}
```

---

## 🔐 Autenticação

### Login - POST /api/auth/login

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/auth/login` |
| **Descrição** | Autentica um usuário com email e senha, enviando um código de verificação em duas etapas por email. |
| **Auth** | `Anonymous` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| email | Body | string | Sim | Email do usuário. |
| password | Body | string | Sim | Senha do usuário. |
| acronym | Body | string | Sim | Acrônimo/slug do cliente/organização. |

#### Corpo da Requisição

```json
{
  "email": "usuario@exemplo.com",
  "password": "senha123",
  "acronym": "ORG"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Login bem-sucedido. Código de verificação enviado por email. |
| `400 Bad Request` | Dados inválidos ou ausentes. |
| `401 Unauthorized` | Email ou senha incorretos. |
| `404 Not Found` | Usuário ou cliente não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "Verification code sent to your email"
}
```

---

### Login Google - POST /api/auth/google

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/auth/google` |
| **Descrição** | Autentica um usuário usando credenciais do Google OAuth. Cria automaticamente o usuário se não existir. |
| **Auth** | `Anonymous` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| credential | Body | string | Sim | Token de credencial do Google OAuth. |
| client_id | Body | string | Sim | Client ID do Google OAuth. |
| acronym | Body | string | Sim | Acrônimo/slug do cliente/organização. |

#### Corpo da Requisição

```json
{
  "credential": "google-oauth-token",
  "client_id": "seu-client-id.apps.googleusercontent.com",
  "acronym": "ORG"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Login bem-sucedido via Google. |
| `400 Bad Request` | Token do Google inválido. |
| `404 Not Found` | Cliente não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### Registro - POST /api/auth/register

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/auth/register` |
| **Descrição** | Registra um novo usuário externo no sistema. Envia código de verificação por email. |
| **Auth** | `Anonymous` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| name | Body | string | Sim | Nome completo do usuário (mínimo 3 caracteres). |
| email | Body | string | Sim | Email válido do usuário. |
| password | Body | string | Sim | Senha (mínimo 6 caracteres). |
| acronym | Body | string | Sim | Acrônimo/slug do cliente (mínimo 2 caracteres). |

#### Corpo da Requisição

```json
{
  "name": "João Silva",
  "email": "joao@exemplo.com",
  "password": "senha123",
  "acronym": "ORG"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `201 Created` | Usuário registrado com sucesso. Código de verificação enviado. |
| `400 Bad Request` | Dados inválidos, usuário já existe ou usuários externos não são permitidos. |
| `404 Not Found` | Cliente ou instituto não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "Verification code sent to your email"
}
```

---

### Esqueci a Senha - POST /api/auth/forgot-password

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/auth/forgot-password` |
| **Descrição** | Inicia o processo de recuperação de senha enviando um link por email. |
| **Auth** | `Anonymous` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| email | Body | string | Sim | Email cadastrado do usuário. |
| acronym | Body | string | Sim | Acrônimo/slug do cliente. |

#### Corpo da Requisição

```json
{
  "email": "usuario@exemplo.com",
  "acronym": "ORG"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Email de recuperação enviado com sucesso. |
| `400 Bad Request` | Email inválido. |
| `404 Not Found` | Usuário ou cliente não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "success": true
}
```

---

### Alterar Senha - POST /api/auth/alter-password

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/auth/alter-password` |
| **Descrição** | Redefine a senha do usuário usando um token de recuperação. |
| **Auth** | `Anonymous` (requer token de reset no header) |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| password | Body | string | Sim | Nova senha. |
| confirmPassword | Body | string | Sim | Confirmação da nova senha (deve ser igual a password). |

#### Corpo da Requisição

```json
{
  "password": "novaSenha123",
  "confirmPassword": "novaSenha123"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Senha alterada com sucesso. |
| `400 Bad Request` | Senhas não coincidem ou token inválido. |
| `404 Not Found` | Usuário não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "id": "507f1f77bcf86cd799439011",
  "name": "João Silva"
}
```

---

### Validação em Duas Etapas - POST /api/auth/two-step-validate

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/auth/two-step-validate` |
| **Descrição** | Valida o código de verificação em duas etapas e retorna o token JWT final. |
| **Auth** | `Anonymous` (requer token temporário no header) |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| verificationCode | Body | string | Sim | Código de 6 dígitos enviado por email. |
| token | Body | string | Sim | Token temporário recebido no login. |

#### Corpo da Requisição

```json
{
  "verificationCode": "123456",
  "token": "token-temporario"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Código validado com sucesso. Token JWT retornado. |
| `400 Bad Request` | Código de verificação inválido ou token inválido. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## 👥 Usuários

### Criar Usuário - POST /api/user

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/user` |
| **Descrição** | Cria um novo usuário no sistema. Envia email com link para definir senha. |
| **Auth** | `JWT` |
| **Permissão** | `user.create` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| name | Body | string | Sim | Nome do usuário (3-255 caracteres). |
| email | Body | string | Sim | Email válido do usuário. |
| password | Body | string | Não | Senha (mínimo 6 caracteres). Se não fornecida, será gerada automaticamente. |
| roles | Body | array | Sim | Papéis do usuário: `admin`, `student`, `teacher`, `equipment`. |
| isExternal | Body | boolean | Não | Se o usuário é externo (padrão: false). |
| institutes | Body | array | Sim | Array com IDs dos institutos associados. |

#### Corpo da Requisição

```json
{
  "name": "Maria Santos",
  "email": "maria@exemplo.com",
  "password": "senha123",
  "roles": ["student"],
  "isExternal": false,
  "institutes": ["507f1f77bcf86cd799439011"]
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `201 Created` | Usuário criado com sucesso. |
| `400 Bad Request` | Dados inválidos, usuário já existe ou instituto não encontrado. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para criar usuários. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "name": "Maria Santos",
  "email": "maria@exemplo.com",
  "matriculation": "202412345",
  "roles": ["student"]
}
```

---

### Listar Usuários - GET /api/users

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/users` |
| **Descrição** | Lista usuários com paginação e filtros. |
| **Auth** | `JWT` |
| **Permissão** | `user.read` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| page | Query | number | Não | Número da página (padrão: 1, mínimo: 1). |
| limit | Query | number | Não | Itens por página (padrão: 10). |
| name | Query | string | Não | Filtro por nome (mínimo 3 caracteres). |
| matriculation | Query | string | Não | Filtro por matrícula (mínimo 3 caracteres). |
| active | Query | boolean | Não | Filtro por status ativo. |
| isExternal | Query | boolean | Não | Filtro por usuários externos. |
| institute | Query | string | Não | Filtro por ID do instituto (mínimo 3 caracteres). |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Lista de usuários retornada com sucesso. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para listar usuários. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "users": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "João Silva",
      "email": "joao@exemplo.com",
      "roles": ["student"],
      "active": true,
      "isExternal": false,
      "matriculation": "202412345",
      "institutes": [
        {
          "_id": "507f1f77bcf86cd799439012",
          "name": "Instituto de Tecnologia",
          "acronym": "IT"
        }
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "total": 25,
    "totalPages": 3,
    "count": 10
  }
}
```

---

### Obter Usuário - GET /api/user/{id}

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/user/{id}` |
| **Descrição** | Retorna os detalhes de um usuário específico. |
| **Auth** | `JWT` |
| **Permissão** | `user.read` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| id | Path | string | Sim | ID do usuário. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Usuário encontrado. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para visualizar usuário. |
| `404 Not Found` | Usuário não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "João Silva",
  "email": "joao@exemplo.com",
  "roles": ["student"],
  "active": true,
  "isExternal": false,
  "matriculation": "202412345",
  "institutes": [],
  "providers": ["self"],
  "tutorials": [],
  "last_login": "2024-01-15T10:30:00.000Z"
}
```

---

### Atualizar Usuário - PUT /api/user/{id}

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `PUT` |
| **Caminho (Route)** | `/api/user/{id}` |
| **Descrição** | Atualiza os dados de um usuário existente. |
| **Auth** | `JWT` |
| **Permissão** | `user.update` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| id | Path | string | Sim | ID do usuário. |
| name | Body | string | Não | Nome do usuário (3-255 caracteres). |
| email | Body | string | Não | Email válido do usuário. |
| password | Body | string | Não | Nova senha (mínimo 6 caracteres). |
| matriculation | Body | string | Não | Matrícula do usuário. |
| roles | Body | array | Sim | Papéis do usuário. |
| institutes | Body | array | Não | IDs dos institutos. |
| isExternal | Body | boolean | Não | Se é usuário externo. |

#### Corpo da Requisição

```json
{
  "name": "João Silva Atualizado",
  "email": "joao.novo@exemplo.com",
  "roles": ["admin"],
  "institutes": ["507f1f77bcf86cd799439012"]
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Usuário atualizado com sucesso. |
| `400 Bad Request` | Dados inválidos ou instituto não encontrado. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para atualizar usuário. |
| `404 Not Found` | Usuário não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "name": "João Silva Atualizado",
  "email": "joao.novo@exemplo.com",
  "matriculation": "202412345",
  "roles": ["admin"]
}
```

---

### Formulários do Usuário - GET /api/user/forms

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/user/forms` |
| **Descrição** | Retorna listas de institutos e papéis disponíveis para formulários de usuário. |
| **Auth** | `JWT` |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Listas retornadas com sucesso. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "institutes": [
    {
      "label": "Instituto de Tecnologia",
      "value": "507f1f77bcf86cd799439011"
    }
  ],
  "roles": [
    {
      "label": "Admin",
      "value": "admin"
    },
    {
      "label": "Usuário",
      "value": "student"
    },
    {
      "label": "Externo",
      "value": "external"
    },
    {
      "label": "Gestor Ativos",
      "value": "equipment"
    }
  ]
}
```

---

### Tutorial do Usuário - GET /api/user/{id}/tutorial

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/user/{id}/tutorial` |
| **Descrição** | Marca um tutorial como visualizado pelo usuário. |
| **Auth** | `JWT` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| id | Path | string | Sim | ID do usuário. |
| tutorial | Query | string | Sim | Nome/ID do tutorial. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Tutorial marcado como visualizado. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `404 Not Found` | Usuário não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
["tutorial1", "tutorial2"]
```

---

## 📋 Formulários

### Criar Formulário - POST /api/form

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/form` |
| **Descrição** | Cria um novo formulário no sistema. |
| **Auth** | `JWT` |
| **Permissão** | `form.create` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| name | Body | string | Sim | Nome do formulário (3-255 caracteres). |
| slug | Body | string | Condicional | Slug único (3-30 caracteres, formato: a-z0-9-). Obrigatório exceto para tipos "external" e "time-trigger". |
| type | Body | string | Sim | Tipo: `created`, `interaction`, `time-trigger`, `external`. |
| initial_status | Body | string | Condicional | ID do status inicial. Obrigatório para tipo "created". |
| sla | Body | number | Não | SLA em horas. |
| active | Body | boolean | Não | Se o formulário está ativo (padrão: true). |
| period | Body | object | Não | Período de abertura/fechamento do formulário. |
| period.open | Body | string | Não | Data de abertura (ISO 8601). |
| period.close | Body | string | Condicional | Data de fechamento (ISO 8601). Obrigatório se `open` for definido. |
| workflow | Body | string | Condicional | ID do workflow. Obrigatório para tipo "created". |
| description | Body | string | Não | Descrição do formulário. |
| published | Body | string | Não | ID do draft publicado. |
| institute | Body | array | Não | Array de IDs de institutos. |
| visibilities | Body | array | Sim | Array de IDs de institutos com visibilidade. |

#### Corpo da Requisição

```json
{
  "name": "Solicitação de Suporte",
  "slug": "suporte",
  "type": "created",
  "initial_status": "507f1f77bcf86cd799439011",
  "sla": 24,
  "active": true,
  "period": {
    "open": "2024-01-01T00:00:00Z",
    "close": "2024-12-31T23:59:59Z"
  },
  "workflow": "507f1f77bcf86cd799439012",
  "description": "Formulário para solicitações de suporte técnico",
  "institute": [],
  "visibilities": ["507f1f77bcf86cd799439013"]
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `201 Created` | Formulário criado com sucesso. |
| `400 Bad Request` | Dados inválidos ou slug já existe. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para criar formulários. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "_id": "507f1f77bcf86cd799439014",
  "name": "Solicitação de Suporte",
  "slug": "suporte",
  "type": "created",
  "active": true,
  "sla": 24,
  "period": {
    "open": "2024-01-01T00:00:00.000Z",
    "close": "2024-12-31T23:59:59.000Z"
  },
  "workflow": "507f1f77bcf86cd799439012",
  "initial_status": "507f1f77bcf86cd799439011",
  "description": "Formulário para solicitações de suporte técnico",
  "published": "507f1f77bcf86cd799439015",
  "visibilities": ["507f1f77bcf86cd799439013"]
}
```

---

### Listar Formulários - GET /api/forms

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/forms` |
| **Descrição** | Lista formulários com paginação e filtros. |
| **Auth** | `JWT` |
| **Permissão** | `form.read` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| page | Query | number | Não | Número da página (padrão: 1). |
| limit | Query | number | Não | Itens por página (padrão: 20). |
| type | Query | array | Não | Filtro por tipos de formulário. |
| active | Query | boolean | Não | Filtro por status ativo. |
| name | Query | string | Não | Filtro por nome (mínimo 3 caracteres). |
| slug | Query | string | Não | Filtro por slug (mínimo 3 caracteres). |
| project | Query | string | Não | Filtro por ID do projeto. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Lista de formulários retornada. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para listar formulários. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "forms": [
    {
      "_id": "507f1f77bcf86cd799439014",
      "name": "Solicitação de Suporte",
      "type": "created",
      "active": true,
      "slug": "suporte"
    }
  ],
  "pagination": {
    "page": 1,
    "total": 15,
    "totalPages": 1,
    "count": 15
  }
}
```

---

### Obter Formulário - GET /api/form/{id}

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/form/{id}` |
| **Descrição** | Retorna os detalhes de um formulário específico. |
| **Auth** | `JWT` |
| **Permissão** | `form.read` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| id | Path | string | Sim | ID do formulário. |
| fields | Query | string | Não | Se "true", inclui os campos do formulário (published). |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Formulário encontrado. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para visualizar formulário. |
| `404 Not Found` | Formulário não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "_id": "507f1f77bcf86cd799439014",
  "name": "Solicitação de Suporte",
  "slug": "suporte",
  "type": "created",
  "active": true,
  "sla": 24,
  "description": "Formulário para solicitações de suporte técnico",
  "workflow": "507f1f77bcf86cd799439012",
  "initial_status": "507f1f77bcf86cd799439011",
  "published": {
    "_id": "507f1f77bcf86cd799439015",
    "fields": []
  }
}
```

---

### Atualizar Formulário - PUT /api/form/{id}

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `PUT` |
| **Caminho (Route)** | `/api/form/{id}` |
| **Descrição** | Atualiza um formulário existente. |
| **Auth** | `JWT` |
| **Permissão** | `form.update` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| id | Path | string | Sim | ID do formulário. |
| (corpo) | Body | object | Sim | Os mesmos campos do endpoint de criação. |

#### Corpo da Requisição

```json
{
  "name": "Suporte Técnico Atualizado",
  "slug": "suporte-atualizado",
  "type": "created",
  "active": false,
  "sla": 48,
  "period": {
    "open": "2024-01-01T00:00:00Z",
    "close": "2024-12-31T23:59:59Z"
  },
  "workflow": "507f1f77bcf86cd799439012",
  "initial_status": "507f1f77bcf86cd799439011",
  "description": "Descrição atualizada",
  "visibilities": []
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `201 Created` | Formulário atualizado com sucesso. |
| `400 Bad Request` | Dados inválidos ou slug já existe. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para atualizar formulário. |
| `404 Not Found` | Formulário não encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

---

## 🔄 Workflows

### Criar Workflow - POST /api/workflow

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/workflow` |
| **Descrição** | Cria um novo workflow no sistema. |
| **Auth** | `JWT` |
| **Permissão** | `workflow.create` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| name | Body | string | Sim | Nome do workflow (3-255 caracteres). |
| active | Body | boolean | Sim | Se o workflow está ativo. |

#### Corpo da Requisição

```json
{
  "name": "Workflow de Aprovação",
  "active": true
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `201 Created` | Workflow criado com sucesso. |
| `400 Bad Request` | Dados inválidos. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para criar workflows. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "_id": "507f1f77bcf86cd799439016",
  "name": "Workflow de Aprovação",
  "active": true
}
```

---

### Listar Workflows - GET /api/workflows

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/workflows` |
| **Descrição** | Lista workflows com paginação e filtros. |
| **Auth** | `JWT` |
| **Permissão** | `workflow.read` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| page | Query | number | Não | Número da página (padrão: 1). |
| limit | Query | number | Não | Itens por página (padrão: 20). |
| project | Query | string | Não | Filtro por ID do projeto. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Lista de workflows retornada. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para listar workflows. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "workflows": [
    {
      "_id": "507f1f77bcf86cd799439016",
      "name": "Workflow de Aprovação",
      "active": true
    }
  ],
  "pagination": {
    "page": 1,
    "total": 10,
    "totalPages": 1,
    "count": 10
  }
}
```

---

## 📊 Atividades

### Listar Atividades - GET /api/activities

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/activities` |
| **Descrição** | Lista atividades com paginação e filtros. Usuários não-admin veem apenas atividades visíveis aos seus institutos. |
| **Auth** | `JWT` |
| **Permissão** | `activity.view` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| page | Query | number | Não | Número da página (padrão: 1). |
| limit | Query | number | Não | Itens por página (padrão: 10). |
| name | Query | string | Não | Filtro por nome (mínimo 3 caracteres). |
| protocol | Query | string | Não | Filtro por protocolo (mínimo 3 caracteres). |
| status | Query | string | Não | Filtro por status (mínimo 3 caracteres). |
| finished | Query | boolean | Não | Filtro por atividades finalizadas. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Lista de atividades retornada. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para visualizar atividades. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "activities": [
    {
      "_id": "507f1f77bcf86cd799439017",
      "name": "Solicitação de Suporte",
      "protocol": "2024000123",
      "status": {
        "_id": "507f1f77bcf86cd799439011",
        "name": "Em Andamento"
      },
      "users": [
        {
          "_id": "507f1f77bcf86cd799439011",
          "name": "João Silva"
        }
      ],
      "finished_at": null
    }
  ],
  "pagination": {
    "page": 1,
    "total": 50,
    "totalPages": 5,
    "count": 10
  }
}
```

---

### Obter Atividade - GET /api/activity/{id}

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/activity/{id}` |
| **Descrição** | Retorna os detalhes completos de uma atividade, incluindo formulário, interações e workflows. Aplica regras de visibilidade baseadas nas permissões do usuário. |
| **Auth** | `JWT` |
| **Permissão** | `activity.read` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| id | Path | string | Sim | ID da atividade. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Atividade encontrada. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para visualizar atividade. |
| `404 Not Found` | Atividade não encontrada. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "_id": "507f1f77bcf86cd799439017",
  "name": "Solicitação de Suporte",
  "description": "Problema com o sistema",
  "protocol": "2024000123",
  "status": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "Em Andamento"
  },
  "users": [],
  "form_draft": {
    "fields": []
  },
  "interactions": [],
  "workflows": []
}
```

---

## 📁 Projetos

### Criar Projeto - POST /api/projects

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/projects` |
| **Descrição** | Cria um novo projeto. O usuário que cria o projeto automaticamente se torna o proprietário com todas as permissões. |
| **Auth** | `JWT` |
| **Permissão** | `project.create` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| name | Body | string | Sim | Nome do projeto (3-255 caracteres). |
| description | Body | string | Não | Descrição do projeto (máximo 255 caracteres). |

#### Corpo da Requisição

```json
{
  "name": "Projeto de Automação",
  "description": "Projeto para automação de processos internos"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `201 Created` | Projeto criado com sucesso. |
| `400 Bad Request` | Dados inválidos. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para criar projetos. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "_id": "507f1f77bcf86cd799439018",
  "name": "Projeto de Automação",
  "description": "Projeto para automação de processos internos",
  "permissions": [
    {
      "type": "user",
      "user": "507f1f77bcf86cd799439011",
      "institute": null,
      "role": ["view", "update", "delete"],
      "isOwner": true
    }
  ],
  "forms": [],
  "workflows": [],
  "variables": []
}
```

---

## 📊 Dashboard

### Minhas Atividades - GET /api/dashboard/my-activities

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/dashboard/my-activities` |
| **Descrição** | Lista as atividades do usuário autenticado com paginação e filtros. |
| **Auth** | `JWT` |
| **Permissão** | `activity.read` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| page | Query | number | Não | Número da página (padrão: 1). |
| limit | Query | number | Não | Itens por página (padrão: 10). |
| finished | Query | string | Não | Filtro por status: `all`, `true`, `false` (padrão: all). |
| form | Query | array | Não | Array de IDs de formulários para filtrar. |
| search | Query | string | Não | Busca na descrição das atividades. |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Lista de atividades do usuário. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "activities": [
    {
      "_id": "507f1f77bcf86cd799439017",
      "name": "Solicitação de Suporte",
      "description": "Problema com o sistema",
      "protocol": "2024000123",
      "status": {
        "name": "Em Andamento"
      },
      "createdAt": "2024-01-15T10:00:00.000Z",
      "finished_at": null,
      "form": {
        "_id": "507f1f77bcf86cd799439014",
        "name": "Suporte",
        "slug": "suporte"
      }
    }
  ],
  "pagination": {
    "count": 10,
    "total": 25,
    "totalPages": 3,
    "page": 1,
    "limit": 10
  }
}
```

---

### Formulários Abertos - GET /api/dashboard/open-forms

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `GET` |
| **Caminho (Route)** | `/api/dashboard/open-forms` |
| **Descrição** | Lista os formulários abertos disponíveis para o usuário, agrupados por instituto. |
| **Auth** | `JWT` |
| **Permissão** | `activity.create` |

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `200 OK` | Lista de formulários abertos. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão. |
| `404 Not Found` | Nenhum formulário encontrado. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
[
  {
    "institute": {
      "_id": "507f1f77bcf86cd799439013",
      "name": "Instituto de Tecnologia",
      "acronym": "IT"
    },
    "forms": [
      {
        "_id": "507f1f77bcf86cd799439014",
        "name": "Solicitação de Suporte",
        "slug": "suporte",
        "description": "Formulário para solicitações de suporte técnico",
        "period": {
          "open": "2024-01-01T00:00:00.000Z",
          "close": "2024-12-31T23:59:59.000Z"
        },
        "published": "507f1f77bcf86cd799439015"
      }
    ]
  },
  {
    "institute": null,
    "forms": []
  }
]
```

---

## 🔔 Respostas

### Criar Resposta - POST /api/response/{form_id}/created/{parent_id?}/{automatic?}

| Detalhe | Valor |
| :--- | :--- |
| **Método** | `POST` |
| **Caminho (Route)** | `/api/response/{form_id}/created/{parent_id?}/{automatic?}` |
| **Descrição** | Cria uma nova atividade a partir de um formulário do tipo "created". Processa os campos do formulário, cria a atividade, inicia o workflow associado e envia notificações. |
| **Auth** | `JWT` |
| **Permissão** | `response.create` |

#### Parâmetros

| Nome | Local | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| form_id | Path | string | Sim | ID do formulário. |
| parent_id | Path | string | Não | ID da atividade pai (para atividades relacionadas). |
| automatic | Path | string | Não | Se a atividade é automática. |
| description | Body | string | Sim | Descrição da atividade (mínimo 3 caracteres). |
| (campos dinâmicos) | Body | any | Não | Campos dinâmicos baseados na estrutura do formulário. |

#### Corpo da Requisição

```json
{
  "description": "Preciso de suporte para o sistema não está abrindo",
  "prioridade": "alta",
  "categoria": "Sistema"
}
```

#### Respostas

| Código | Descrição |
| :--- | :--- |
| `201 Created` | Atividade criada com sucesso. |
| `400 Bad Request` | Dados inválidos ou formulário não encontrado. |
| `401 Unauthorized` | Token ausente ou inválido. |
| `403 Forbidden` | Sem permissão para criar respostas. |
| `500 Internal Server Error` | Erro interno do servidor. |

**Exemplo de Resposta (Sucesso):**

```json
{
  "_id": "507f1f77bcf86cd799439017",
  "name": "Solicitação de Suporte",
  "description": "Preciso de suporte para o sistema não está abrindo",
  "protocol": "2024000123",
  "status": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "Aberto"
  },
  "users": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "João Silva",
      "email": "joao@exemplo.com"
    }
  ],
  "form": "507f1f77bcf86cd799439014",
  "form_draft": {},
  "workflows": [],
  "due_date": "2024-01-16T10:00:00.000Z"
}
```

---

## 🧱 Modelos de Dados (Schemas)

### Objeto: User

Representa um usuário no sistema.

| Propriedade | Tipo | Descrição |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | ID único do usuário. |
| `name` | `string` | Nome completo do usuário. |
| `email` | `string` | Email único do usuário. |
| `password` | `string` | Senha criptografada (bcrypt). |
| `matriculation` | `string` | Matrícula gerada automaticamente. |
| `roles` | `array<string>` | Papéis: `admin`, `student`, `external`, `equipment`. |
| `allocations` | `array<object>` | Alocações de equipamentos. |
| `institutes` | `array<object>` | Institutos associados ao usuário. |
| `active` | `boolean` | Se o usuário está ativo. |
| `providers` | `array<string>` | Provedores de autenticação: `self`, `google`. |
| `isExternal` | `boolean` | Se é um usuário externo. |
| `tutorials` | `array<string>` | Tutoriais já visualizados. |
| `last_login` | `Date` | Data do último login. |
| `twoStepVerification` | `object` | Dados da verificação em duas etapas. |
| `twoStepVerification.code` | `string` | Código de verificação temporário. |
| `twoStepVerification.expiration` | `Date` | Data de expiração do código. |
| `createdAt` | `Date` | Data de criação. |
| `updatedAt` | `Date` | Data da última atualização. |

---

### Objeto: Form

Representa um formulário no sistema.

| Propriedade | Tipo | Descrição |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | ID único do formulário. |
| `name` | `string` | Nome do formulário. |
| `slug` | `string` | Slug único para URL (nullable para alguns tipos). |
| `initial_status` | `ObjectId` | ID do status inicial (para tipo "created"). |
| `type` | `string` | Tipo: `created`, `interaction`, `time-trigger`, `external`. |
| `period` | `object` | Período de abertura/fechamento. |
| `period.open` | `Date` | Data de abertura. |
| `period.close` | `Date` | Data de fechamento. |
| `active` | `boolean` | Se o formulário está ativo. |
| `sla` | `number` | SLA em horas (nullable). |
| `url` | `string` | URL customizada (nullable). |
| `description` | `string` | Descrição do formulário. |
| `published` | `ObjectId` | ID do FormDraft publicado. |
| `institute` | `array<ObjectId>` | IDs dos institutos associados. |
| `visibilities` | `array<ObjectId>` | IDs dos institutos com visibilidade. |
| `workflow` | `ObjectId` | ID do workflow associado. |
| `project` | `ObjectId` | ID do projeto associado. |
| `createdAt` | `Date` | Data de criação. |
| `updatedAt` | `Date` | Data da última atualização. |

---

### Objeto: Project

Representa um projeto no sistema.

| Propriedade | Tipo | Descrição |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | ID único do projeto. |
| `name` | `string` | Nome do projeto. |
| `description` | `string` | Descrição do projeto. |
| `permissions` | `array<object>` | Permissões do projeto. |
| `permissions[].type` | `string` | Tipo: `user` ou `institute`. |
| `permissions[].user` | `ObjectId` | ID do usuário (se type = user). |
| `permissions[].institute` | `ObjectId` | ID do instituto (se type = institute). |
| `permissions[].role` | `array<string>` | Papéis: `view`, `update`, `delete`. |
| `permissions[].isOwner` | `boolean` | Se é o proprietário do projeto. |
| `forms` | `array<ObjectId>` | IDs dos formulários associados. |
| `workflows` | `array<ObjectId>` | IDs dos workflows associados. |
| `status` | `ObjectId` | ID do status padrão do projeto. |
| `variables` | `array<object>` | Variáveis do projeto. |
| `variables[].name` | `string` | Nome da variável. |
| `variables[].type` | `string` | Tipo: `variable` ou `secret`. |
| `variables[].value` | `string` | Valor da variável (criptografado se secret). |
| `createdAt` | `Date` | Data de criação. |
| `updatedAt` | `Date` | Data da última atualização. |

---

### Objeto: Institute

Representa um instituto/organização no sistema.

| Propriedade | Tipo | Descrição |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | ID único do instituto. |
| `name` | `string` | Nome do instituto. |
| `acronym` | `string` | Acrônimo único do instituto. |
| `active` | `boolean` | Se o instituto está ativo. |
| `createdAt` | `Date` | Data de criação. |
| `updatedAt` | `Date` | Data da última atualização. |

---

### Objeto: Activity

Representa uma atividade/ticket no sistema.

| Propriedade | Tipo | Descrição |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | ID único da atividade. |
| `name` | `string` | Nome da atividade (herdado do formulário). |
| `description` | `string` | Descrição fornecida pelo usuário. |
| `protocol` | `string` | Número do protocolo gerado automaticamente. |
| `status` | `object` | Status atual da atividade. |
| `status._id` | `ObjectId` | ID do status. |
| `status.name` | `string` | Nome do status. |
| `users` | `array<object>` | Usuários envolvidos na atividade. |
| `form` | `ObjectId` | ID do formulário de origem. |
| `form_draft` | `object` | Snapshot dos campos do formulário no momento da criação. |
| `workflows` | `array<object>` | Workflows executados na atividade. |
| `interactions` | `array<object>` | Interações/respostas na atividade. |
| `parent` | `ObjectId` | ID da atividade pai (nullable). |
| `automatic` | `boolean` | Se foi criada automaticamente. |
| `due_date` | `Date` | Data de vencimento baseada no SLA. |
| `finished_at` | `Date` | Data de conclusão (nullable). |
| `createdAt` | `Date` | Data de criação. |
| `updatedAt` | `Date` | Data da última atualização. |

---

### Objeto: Workflow

Representa um workflow/fluxo de trabalho.

| Propriedade | Tipo | Descrição |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | ID único do workflow. |
| `name` | `string` | Nome do workflow. |
| `active` | `boolean` | Se o workflow está ativo. |
| `published` | `ObjectId` | ID do WorkflowDraft publicado. |
| `project` | `ObjectId` | ID do projeto associado. |
| `createdAt` | `Date` | Data de criação. |
| `updatedAt` | `Date` | Data da última atualização. |

---

## 🔑 Sistema de Permissões

O sistema utiliza um modelo de **Role-Based Access Control (RBAC)** com permissões granulares.

### Papéis (Roles)

| Papel | Descrição |
| :--- | :--- |
| `admin` | Administrador com acesso total. |
| `student` | Usuário padrão com acesso limitado. |
| `external` | Usuário externo com acesso restrito. |
| `equipment` | Gestor de equipamentos. |

### Permissões Comuns

As permissões seguem o padrão `recurso.ação`:

- `user.create` - Criar usuários
- `user.read` - Visualizar usuários
- `user.update` - Atualizar usuários
- `user.delete` - Excluir usuários
- `form.create` - Criar formulários
- `form.read` - Visualizar formulários
- `form.update` - Atualizar formulários
- `workflow.create` - Criar workflows
- `workflow.read` - Visualizar workflows
- `workflow.update` - Atualizar workflows
- `activity.view` - Visualizar lista de atividades
- `activity.read` - Visualizar detalhes de atividades
- `activity.create` - Criar atividades
- `project.create` - Criar projetos
- `project.read` - Visualizar projetos
- `project.update` - Atualizar projetos
- `response.create` - Criar respostas

---

## 📝 Códigos de Status HTTP

| Código | Nome | Descrição |
| :--- | :--- | :--- |
| `200` | OK | Requisição bem-sucedida. |
| `201` | Created | Recurso criado com sucesso. |
| `400` | Bad Request | Dados inválidos ou erro de validação. |
| `401` | Unauthorized | Token ausente, inválido ou expirado. |
| `403` | Forbidden | Sem permissão para acessar o recurso. |
| `404` | Not Found | Recurso não encontrado. |
| `500` | Internal Server Error | Erro interno do servidor. |

---

## 🔧 Middlewares e Validação

### Validação de Requisições

Todas as requisições são validadas usando **Yup** schema validation. Os erros de validação retornam:

```json
{
  "status": 400,
  "message": "Mensagem de erro detalhada do campo inválido"
}
```

### Middleware de Autenticação

Para endpoints protegidos:
1. O token JWT é extraído do header `Authorization`
2. O token é verificado e decodificado
3. As informações do usuário são adicionadas à requisição
4. As permissões são verificadas (se configuradas)

### Logging

Quando `LOGGING=true` nas variáveis de ambiente:
- Todas as requisições autenticadas são registradas
- Logs incluem: rota, dados da requisição, usuário, timestamp
- Erros são registrados com stack trace
- Tempo de resposta é calculado

---

## 🌍 Multi-tenancy

O sistema suporta múltiplos clientes (tenants) através de:

1. **Banco de Dados Separado:** Cada cliente tem seu próprio banco MongoDB
2. **Identificação por Slug:** Cada cliente é identificado por um `acronym` único
3. **Conexão Dinâmica:** O middleware conecta ao banco correto baseado no token JWT
4. **Isolamento de Dados:** Dados de diferentes clientes são completamente isolados

---

## 💡 Notas de Implementação

### Azure Functions v4

Este projeto utiliza o modelo de programação v4 do Azure Functions com as seguintes características:

1. **Registro Baseado em Código:** As funções são registradas usando `app.http()` diretamente no código TypeScript
2. **AuthLevel Anonymous:** Todas as funções usam `authLevel: "anonymous"` pois a autenticação é gerenciada pela aplicação via JWT
3. **Middleware Customizado:** A classe `Http` fornece middleware para autenticação, validação e logging
4. **Route Templates:** Rotas são definidas usando templates como `/api/user/{id}`

### Integração com Serviços Externos

- **SendGrid:** Para envio de emails transacionais
- **Azure Blob Storage:** Para upload e armazenamento de arquivos
- **Azure Service Bus:** Para processamento assíncrono de workflows
- **MongoDB:** Banco de dados principal (suporta MongoDB Atlas ou local)
- **Sentry:** Monitoramento de erros (opcional)

### Segurança

1. **Senhas:** Criptografadas usando bcrypt com salt rounds = 10
2. **JWT Tokens:** 
   - Secret configurável via variável de ambiente
   - Tokens diferentes para autenticação normal e reset de senha
   - Expiração configurável
3. **Validação:** Todos os inputs são validados antes do processamento
4. **CORS:** Configurável via `host.json`

---

## 🚀 Próximos Passos

Para começar a usar a API:

1. **Configure o ambiente local** seguindo o [Backend README](Backend/README.md)
2. **Obtenha suas credenciais** através do registro ou login
3. **Explore os endpoints** usando esta documentação
4. **Configure webhooks** para integrações externas
5. **Crie seus workflows** usando o editor visual

---

## 📞 Suporte

Para questões, bugs ou solicitações de features:

- **GitHub Issues:** [github.com/your-org/streamline/issues](https://github.com/your-org/streamline/issues)
- **Documentação Completa:** [docs.streamline.dev](https://docs.streamline.dev)
- **Email:** team@streamline.dev

---

<div align="center">

**Documentação gerada automaticamente a partir da análise do código-fonte.**

Versão da API: **1.0.0** | Última atualização: **Novembro 2024**

</div>

