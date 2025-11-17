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

[Visualizar Diagrama](https://mermaid.live/edit#pako:eNqdmF1u2zgQgK9CCCjQYpPA-XXshwVqq8m2SJo_JwWq9IGWGJsbWVRJKW1a9zT70BPsCXqxHf6akqlkd_PiGfIjOSKHM8N8j1KWkWgYzTgu52gyui0Q_Il6qhtuozFe4AyjjKDXJSeCFBX-9fPXX-w20qj8u36bHHFWVKTI0Ca6JDit0G9o8liSq5TTsvrko2hz83e0vKEVQTF5QFeEPxC-RLJBy4nqG-5v93fNQJj3tnjKsnOYFb3-VnOCjuoirSgrhG8gAEmrGz6nRMN-r7_tWbeSvHX-mEzO0YTT2Yzwxqxq5rqaq9nhVy4jPrX6YbUHWj0qxsgh7gPj93c5-yI5K4e4I8YXkpG_of5rQbjsl79Be7IFLZQxUggR55z9SdJKMkYMUTEW8ynDPJOcU0LkmwWmuaSUECLeFqKiVV0RSTklRF5VuKqFxLQUYi6JKOF81WRWDtr1uablAvxZ2WaVEDlmC8sZMbizec5SLH1Lba_Tgt-RzklW58pGK7c55fRPOuaELuCQrWfCDRhfnr1H79h0zUvjmsS4ImO4pImR0SkraMV4y7L3rKJ3VFuucL_B2c07vkeoIU5Db76StG4u8vxnXdSkJp0XbjzHxYzo479IfA2pgWu-VRGO1ZW_SDwlCF-BccpLLxInBsEPZHpJPtdEVBfJSg6iY1ZkVK6IYVZPCRugwiWsrn7d9oXZL7i0kQJGeFrYjpym94LOYBucGATfky8T6CdghhPXQHeKz4VmGdLpr5-scY7vPkxUe0oSEJGRvenVzltEH4PRwMvl0Rxzmnk8-PKMWV4p8Sgw7XWZM5xZTmsBLKYiZdxxRpWHPmfs3gPP4yMLgYiOSQHu1XR3t9cWXG2-9EbYMOkO3oCbU0saJ7g5DV0j2ISKPzpUafZK02LmkScnbkYQA597TviCCiGTovuaVVNgwEdaWhDEFvCcQ8Q4azqDR9mTg_iEp1iQtct_nLMpzuNR8lJLKB69Wvdz2Ix4JJKXWtwUJUllCANYvPpPkegUaqNcBlaVLNcikZpeMYmWA7lYd0upK-lpwqnhbKwho_y_b9AmrtUvpibRC1itozjRkNUClYkGpNSRlDVgte5YbTfFNQQLAU1puSMjGcRoXSWAppzamdnNLjm9Bd5gTvEUEp_mnPrvA6cLl3Dn4dsLEFTd6h-buW-jWpia1obGUWMXRnBDriAa4BkxnGxBpskPUUwsmIBLpSmtwmUBn7EXEkqTJ6-3CWXwMPibWNOxaBqtg3ZiBeTKQc-UY8ZmUBVBLZ1oEZ1JZT02t4OyCIVcL9Y2l7GDEmNpHppGx1QTWrcoe2YD7jiGEoDXVc0x7NxbPPY_f0I4x3dwLxInmWTvLxkzSLb8juaQdJQoq4cK08JFD2_1Fy_QUV5_haMqIeKntMRU6B79xlqqd4spTcRSboHuVq8l6D-vpzkVc3RKhACPAGTlWZpc6WqAKcmWzRrsadSvv54mV8XX05xXez1jpVd5PbO0Lrs0ZDZJv-sUd4NzmkHJvPQKl3VKyuArslQGcuXJjVkNO768jtFZSXT2h533CxiN-i16DCsKCP5Ld181ZzX1rLb5MdDl8qJvj-U9QoWuQK9LZoG-Zi4LAH4W89d3RimqkYtCQCMPhQCXg0KdjRwUAtr5J8R4iSfY7acd_0vtK1gdpXR13QJH79e6HusfveSXLoRaX7bXxUPW52r6nSl5jyDCwMqNctiEDr9JTwz5AvzZyyahiU_YDL3hnHEVRbzS1Bm7alIDLknJeGXh0JTq4fm4bFXjmmm26Wh2djVxcMvHzMNHf49MBxBda5nowdp2gd4a5C8Blnm8v4YXk_RdxXm-dEnF7IEOMqpfF_Swra7a92fzXut6tjlJ75eh69F-reud4CyFkL7s8OfGW71pTaf3rpLW5hYMiAm4yaOXUlr9YMEDla-H9ZTSTa55WDdqA1u0Ec3gQkRDyLtkI1rAqwVLNfouZ7iNICAvoHQagphhfi8T8g8YU-LiI2MLO4yzeja3Sl3KSB9TDJl9RcDlInzM6qKKhvu9vpoiGn6PvkbDwc7W7uBwb6ffG2wPtg_7OxvRYzTcHhxs7e4e7h_u9fd2d7cP9n5sRN_Umr2twcHg4HBnf3-n1-vt7Q8GGxHJ5LPtVP8nVv1D9sc_5qPTGA)


### 