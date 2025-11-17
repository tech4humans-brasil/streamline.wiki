***Streamline Wiki***

# Arquitetura Detalhada

## 📦 Estrutura de Pastas

### Backend
```
Backend/
├── src/
│   ├── functions/          # Azure Functions
│   │   ├── apis/          # HTTP Triggered Functions
│   │   │   ├── Activity/
│   │   │   ├── Admin/
│   │   │   ├── Auth/
│   │   │   ├── Workflow/
│   │   │   ├── Form/
│   │   │   └── ...
│   │   ├── crons/         # Timer Triggered Functions
│   │   │   ├── DueDate.ts
│   │   │   ├── Notification.ts
│   │   │   └── Schedules.ts
│   │   └── queues/        # Queue Triggered Functions
│   │       ├── ChangeStatus.ts
│   │       ├── Interaction.ts
│   │       ├── SendEmail.ts
│   │       └── ...
│   ├── middlewares/       # Express-like Middlewares
│   ├── models/            # Mongoose Models
│   │   ├── admin/        # Global models
│   │   └── client/       # Client-specific models
│   ├── repositories/      # Data Access Layer
│   ├── use-cases/         # Business Logic
│   ├── services/          # External Services
│   │   ├── mongo.ts
│   │   ├── jwt.ts
│   │   ├── email.ts
│   │   ├── discord.ts
│   │   └── ...
│   └── utils/             # Utility Functions
├── host.json             # Azure Functions Configuration
├── package.json
└── tsconfig.json
```

### Frontend
```
Frontend/
├── src/
│   ├── pages/            # Page Components
│   │   ├── Auth/
│   │   ├── Portal/
│   │   ├── Edit/
│   │   └── ...
│   ├── components/       # Reusable Components
│   ├── apis/             # API Client
│   ├── contexts/         # React Contexts
│   ├── hooks/            # Custom Hooks
│   ├── routes/           # Route Configuration
│   ├── services/         # Frontend Services
│   ├── interfaces/       # TypeScript Interfaces
│   ├── utils/            # Utility Functions
│   ├── i18n/             # Internationalization
│   └── styles/           # Global Styles
├── public/               # Static Assets
├── index.html
├── vite.config.ts
└── package.json
```

### Infrastructure
```
IaC/
├── src/
│   └── production/       # Terraform Scripts
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── ...
├── Dockerfile            # Container Configuration
└── README.md
```

## 🎯 Principais Tecnologias e Bibliotecas

### Backend
- **Runtime**: Node.js 20 + TypeScript
- **Framework**: Azure Functions v4
- **Database**: MongoDB (via Azure Cosmos DB)
- **ODM**: Mongoose
- **Authentication**: JWT + Google OAuth
- **Email**: SendGrid
- **File Storage**: Azure Blob Storage
- **Message Queue**: Azure Service Bus
- **Monitoring**: Sentry
- **Testing**: Jest

### Frontend
- **Framework**: React 18.3
- **Language**: TypeScript
- **Build Tool**: Vite
- **UI Library**: Chakra UI
- **State Management**: React Query + Context API
- **Routing**: React Router v6
- **Forms**: React Hook Form + Zod
- **Workflow Editor**: React Flow
- **Charts**: ApexCharts
- **Code Editor**: CodeMirror
- **Email Builder**: GrapeJS

### DevOps
- **IaC**: Terraform
- **CI/CD**: GitHub Actions
- **Containerization**: Docker
- **Cloud Provider**: Microsoft Azure
- **Monitoring**: Application Insights + Sentry

---

## 📐 Diagramas de Arquitetura

### 🏗️ Visão Geral da Arquitetura


