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

### 🏗️ [Visão Geral da Arquitetura](https://mermaid.live/edit#pako:eNqdmO9S2zgQwF9F45nOtHPAENIAzYebaeLCtQPlX6AzNf2g2CLR4ViuZFMo6dPchz7BPUFf7FZ_Izsy3B1fsiv9JK2l1e6KxyhlGYmG0Yzjco4mo-sCwZ-op7rhOhrjBc4wygh6W3IiSFHhXz9__cWuI43Kv8v3yQFnRUWKDG2ic4LTCv2GJg8luUg5LasvPoo2N39HyytaERSTO3RB-B3hSyQbtJyovuGgt9c3A2He6-Ipy05hVvT2e80JOqiLtKKsEL6BACStbvicEg33tvd6nnUryVvnj8nkFE04nc0Ib8yqZq6ruZodfuUy4kurH1a7o9WDYowc4j4xfnuTs2-Ss3KIO2B8IRn5G-q_FITLfvkbtCdb0EIZI4UQccrZnyStJGPEEBVjMZ8yzDPJOSVEvltgmktKCSHifSEqWtUVkZRTQuRFhataSExLIeaciBLOV01m5aBdX2taLsCflW1WCZFjtrCcEYM7m-csxdK31PY6Lfgd6Zxkda5stHKbU07_pGNO6AIO2Xom3IDx-clH9IFN17w0rkmMKzKGS5oYGR2zglaMtyz7yCp6Q7XlCvcbnN2843uEGuI09O6epHVzkec_66wmNem8cOM5LmZEH_9Z4mtIDVzzrYpwrK78WeIpQfgCjFNeepY4MQh-ItNz8rUmojpLVnIQHbMio3JFDLN6StgAFS5hdfXrti_MfsOljRQwwtPCduQ0vRV0BtvgxCD4kXybQD8BM5y4BrpTfC40y5BOf_1kjXP88Gmi2lOSgIiM7E2vdt4i-hiMBl4uj-aQ08zjwZdnzPJKiUeBaS_LnOHMcloLYDEVKeOOM6o89Dljtx54Gh9YCER0SApwr6a7u7224GrzpTfChkl38AZcHVvSOMHVcegawSZU_MGhSrNXmhYzjzw6cjOCGPjcU8IXVAiZFN3XrJoCAz7T0oIgtoDnHCLGWdMZPMqeHMQnPMWCrF3-w5xNcR6PkpdaQvHo1bqfw2bEI5G81OKmKEkqQxjA4tV_ikTHUBvlMrCqZLkWidT0ikm0HMjFultKXUlPE04NZ2MNGeX_fYM2ca1-MTWJXsBqHcWJhqwWqEw0IKWOpKwBq3XHarspriFYCGhKyx0ZySBG6yoBNOXUzsxudsnpLfAKc4qnkPg059R_HzhduIQ7D99egKDqVv_YzH0b1cLUtDY0jhq7MIIbcgHRAM-I4WQLMk1-iGJiwQRcKk1pFS4L-Iy9kFCaPHm9TSiDh8HfxJqORdNoHbQTKyBXDnqmHDI2g6oIaulEi-hEKuuxuR2URSjkerG2uYwdlBhL89A0Oqaa0LpF2TMbcMMxlAC8rmqOYefe47H_-RPCOb6Be5E4ySR7f8mYQbLlNzSHpKNEWT1UmBYuenirv3iBDvL6Ho6qhIif0hJToXv0G2up3i2mNBFLuQW6W72WoP-0nuZUzNExEQI8ApCVZ2lypasBpiRbNmuwp1G__nqaXBVfT3Ne7fWMlV7l9czSuuzSkNkk_a5T3BXOaQYl89IrXNYpKYOvyFIZyJUnN2Y17Pj8MkYnJdHZH3beL2A06rfoMawoIPgv3X3VnNXUs9rmx0CXy4u-PZb3CBW6Ar0umQX6mrksAPhZzF_fGaWoRi4KAY08FAJcDgp1NnJQCGjnnxDjJZ5gt592_C-1r2B1lNLVdQscvV_reqx_9JJfuhBqfdleFw9Zn6vpd6bkPYAIAys3ymETOvwmPTHkC_BnL5uEJj5iM_SOc8ZVFPFKU2fsqkkNOCcl45WFQ1Oqh-fDslWNa6bZpqPZycXEwS0fMw8f_T0yHUB0rWWiB2vbBXprkL8EWObx_hpeTNJ3Fef50iUVswc6yKh-XdDDtrpq35_Ne63r2eYkvV2Grkf7ta53grMUQvqyw58bb_WmNZ3eu0pam1swICbgJg9eSmn1gwV3VL4e1lNKN7nmYd2oDWzRRjSDCxENIe-SjWgBrxYs1ehRznAdQUBeQOk0BDHD_FYm5B8wpsTFZ8YWdhhn9WweDW9wLkCrSxnqY4ohta8QuF2Ej1ldVNHwdX9HzRENH6P7aNjf3hr0X_f6uztvenv93vbu7kb0EA13er2t_qC3B33b-73Bm53Bj43ou1p2e2t_f7e3v99_s737etAfDPY2IpLJl9ux_mes-p_sj38ATjHTpQ)


### 🔄 Fluxo de Dados Detalhado

#### Autenticação e Autorização

<div align="center">
<img width="1080" alt="fluxo-dados-auth" src="https://github.com/user-attachments/assets/c9fb740d-c2f5-405b-9492-b11166cff327" />
</div>

<br>

#### Workflows e Atividades

<div align="center">
<img width="1080" alt="fluxo-workflows-e-atividades" src="https://github.com/user-attachments/assets/c3666856-7b89-466a-8239-e153e8a14122" />
</div>

<br>

#### 🧩 Sistema de Formulários Dinâmicos

<div align="center">
<img width="1080" alt="fluxo-formularios" src="https://github.com/user-attachments/assets/1b51b17f-4957-468b-98db-2193679c2bac" />
</div>

<br>

### Componentes

#### Frontend (React)

<div align="center">
<img width="1080" alt="componentes-front" src="https://github.com/user-attachments/assets/dfe9b9c9-bf42-472a-a7e1-c6844d62dfdf" />
</div>

<br>

#### Backend

<div align="center">
<img width="1080" alt="componentes-back" src="https://github.com/user-attachments/assets/84bcfca3-7433-420b-9920-b4953adc6961" />
</div>

<br>
