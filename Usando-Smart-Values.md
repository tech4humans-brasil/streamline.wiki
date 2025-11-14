**Streamline Wiki**

# Usando Smart Values

## Smart Values

### O que são Smart Values?
Smart Values são placeholders dinâmicos que são substituídos por valores reais em tempo de execução. Usam a sintaxe `${{caminho.para.valor}}`.

### Contextos Disponíveis

#### 1. Activity (Atividade)
```typescript
${{activity._id}}           // ID da atividade
${{activity.name}}          // Nome da atividade
${{activity.protocol}}      // Protocolo (ex: "2024-001")
${{activity.createdAt}}     // Data de criação
${{activity.updatedAt}}     // Data de atualização
${{activity.status.name}}   // Nome do status atual
```

#### 2. Users (Usuários)
```typescript
${{users}}                  // Todos os usuários (array)
${{users[0].name}}         // Nome do primeiro usuário
${{users[0].email}}        // Email do primeiro usuário
${{users[0]._id}}          // ID do primeiro usuário
${{users[0].matriculation}} // Matrícula do usuário
```

#### 3. Form (Formulário Principal)
```typescript
${{form.field_id}}         // Valor de um campo específico
${{form.nome}}             // Campo "nome"
${{form.email}}            // Campo "email"
${{form.valor}}            // Campo "valor"
```

#### 4. Interactions (Interações)
```typescript
${{interaction.field_id}}          // Campo da última interação
${{interactions[0].form.name}}     // Nome do formulário da interação
${{interactions[0].answers[0].user.name}} // Usuário que respondeu
```

#### 5. Variables (Variáveis do Projeto)
```typescript
${{vars.api_key}}          // Variável do projeto
${{vars.url_base}}         // URL base da API
${{vars.senha_api}}        // Secret descriptografado
```

### Blocos que Suportam Smart Values

| Bloco | Onde | Exemplo |
|-------|------|---------|
| **SendEmail** | to, subject, body | `${{users[0].email}}` |
| **WebRequest** | url, body, headers | `${{form.cpf}}` |
| **Script** | Contexto disponível | `activity.form_draft...` |
| **NewTicket** | fields values | `${{activity.protocol}}` |
| **Clicksign** | signers, fields | `${{users[0].name}}` |

### Processamento de Smart Values
Executado por: `replaceSmartValues` utility
```typescript
// Entrada
"Olá ${{users[0].name}}, seu ticket ${{activity.protocol}} foi aprovado"

// Saída
"Olá João Silva, seu ticket 2024-001 foi aprovado"
```

### Tipos de Substituição

#### String Simples
```typescript
"${{form.nome}}" → "João Silva"
```

#### Arrays
```typescript
"${{users}}" → ["user_id_1", "user_id_2"]
```

#### Objetos Complexos
```typescript
"${{form.endereco.cidade}}" → "São Paulo"
```

#### Concatenação
```typescript
"Cliente: ${{form.nome}} - Email: ${{form.email}}"
→ "Cliente: João Silva - Email: joao@email.com"
```

### Casos Especiais

#### Campos de Arquivo
Quando campo é tipo `File`:
- Sistema atualiza SAS token automaticamente
- Retorna URL temporária de acesso
- Válido por tempo limitado

#### Usuários Múltiplos
```typescript
// Em emails "to"
to: ["${{users}}"] 
// Expande para array de emails de todos os usuários
```

#### Variáveis Criptografadas
```typescript
// Secrets são descriptografados automaticamente
${{vars.senha_api}} // Retorna valor descriptografado
```