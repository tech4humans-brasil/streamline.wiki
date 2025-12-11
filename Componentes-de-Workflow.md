***Streamline Wiki***

# Componentes de Workflow

## Introdução

Os workflows no Streamline são compostos por blocos interconectados que automatizam processos de negócio. Cada bloco representa uma ação ou decisão específica dentro do fluxo de trabalho. Quando uma atividade é criada ou atualizada, o workflow associado é executado, processando cada bloco sequencialmente através de um sistema de filas assíncronas.

### Como Funciona o Sistema de Workflows

1. **Criação/Atualização de Atividade**: Quando uma atividade é criada ou modificada, o workflow é acionado
2. **Publicação na Fila**: Cada bloco do workflow publica uma mensagem no Azure Service Bus
3. **Processamento Assíncrono**: Queue processors específicos para cada tipo de bloco processam as mensagens
4. **Encadeamento**: Após a execução de um bloco, o sistema determina o próximo bloco a ser executado
5. **Finalização**: O workflow termina quando não há mais blocos a serem executados

## Nomenclatura

Este documento utiliza uma nomenclatura consistente para descrever cada bloco:

- **Nome Técnico**: Nome usado no código e banco de dados (ex: `change_status`, `send_email`)
- **Nome no Frontend**: Nome exibido na interface do usuário em português (ex: **Alterar status**, **Enviar e-mail**)
- **Tipo**: Identificador do tipo de bloco usado no código TypeScript
- **Fila**: Nome da fila do Azure Service Bus que processa o bloco
- **Categoria**: Agrupamento funcional do bloco (Flow, Communication, Integration, Automation, Special)

Cada seção de bloco inclui todas essas informações para facilitar tanto o desenvolvimento quanto o uso da plataforma.

## Arquitetura de Execução

### Fluxo de Processamento

<div align="center">
<img width="1080" alt="fluxo-workflows-e-atividades" src="https://github.com/user-attachments/assets/cfc1e310-638b-4865-b582-5ab6e14590b7" />
</div>

<br>

### Sistema de Filas

Cada tipo de bloco possui sua própria fila no Azure Service Bus:
- `change_status` - Mudança de status
- `send_email` - Envio de emails
- `interaction` - Solicitação de interações
- `conditional` - Avaliação de condições
- `web_request` - Requisições HTTP
- `script` - Execução de scripts
- `swap_workflow` - Troca de workflow
- `new_ticket` - Criação de novos tickets
- `clicksign` - Assinatura de documentos

## Categorias de Blocos

Os blocos são organizados em 4 categorias principais:

### 🔀 Flow (Fluxo)
Blocos que controlam o fluxo de execução do workflow:
- **Conditional**: Avalia condições e define caminhos
- **ChangeStatus**: Altera o status da atividade
- **SwapWorkflow**: Troca o workflow atual por outro

### 💬 Communication (Comunicação)
Blocos relacionados à comunicação com usuários:
- **SendEmail**: Envia emails personalizados
- **Interaction**: Solicita preenchimento de formulários

### 🔌 Integration (Integração)
Blocos que integram com sistemas externos:
- **WebRequest**: Executa requisições HTTP para APIs externas
- **Clicksign**: Integração com plataforma de assinatura digital

### ⚙️ Automation (Automação)
Blocos para automação avançada:
- **Script**: Executa código JavaScript customizado
- **NewTicket**: Cria automaticamente novos tickets

### 🎯 Special (Especial)
- **Circle**: Nó inicial do workflow (ponto de partida)

---

## Blocos Detalhados

### 1. Circle (Nó Inicial)

**Nome no Frontend**: _(Nó inicial - sem nome exibido)_  
**Categoria**: Special  
**Tipo**: `circle`  
**Ícone**: Círculo

#### Descrição
O bloco Circle é o ponto de entrada de todo workflow. Ele representa o início da execução e é sempre o primeiro bloco a ser processado. Não executa nenhuma ação específica, servindo apenas como marcador de início.

#### Propriedades
```typescript
interface ICircle {
  name: string;      // Nome do bloco
  visible: boolean;  // Se é visível no editor (sempre false)
}
```

#### Comportamento
- Único bloco que não possui entrada (não recebe conexões)
- Sempre possui o ID `"start"`
- Automaticamente conectado ao primeiro bloco real do workflow
- Não publica mensagens na fila (é apenas visual)

#### Uso no Sistema
O bloco Circle é criado automaticamente quando um novo workflow é criado e não pode ser removido. Ele é essencial para o sistema identificar por onde começar a execução do workflow.

---

### 2. ChangeStatus (Mudar Status)

**Nome no Frontend**: **Alterar status**  
**Categoria**: Flow  
**Tipo**: `change_status`  
**Ícone**: Tag  
**Fila**: `WorkChangeStatus`

#### Descrição
Altera o status atual da atividade para um novo status configurado. Além de atualizar o status no banco de dados, envia automaticamente um email notificando os usuários envolvidos sobre a mudança.

#### Propriedades
```typescript
interface IChangeStatus {
  name: string;       // Nome descritivo do bloco
  status_id: string;  // ID do status de destino
  visible: boolean;   // Se é visível no timeline da atividade
}
```

#### Comportamento
1. **Busca o Status**: Consulta no banco de dados o status configurado pelo `status_id`
2. **Atualiza a Atividade**: Modifica o campo `status` da atividade
3. **Registra Histórico**: Mantém referência ao status anterior
4. **Envia Notificação**: Email automático para todos os usuários da atividade informando:
   - Nome da atividade
   - Status anterior
   - Novo status
   - Link para acessar o painel
5. **Continua o Fluxo**: Chama o próximo bloco do workflow

#### Exemplo de Uso
```
Cenário: Ticket aprovado
- Status Atual: "Em Análise"
- Ação: ChangeStatus → "Aprovado"
- Resultado: Status muda para "Aprovado" e email é enviado
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`, `StatusRepository`
- **Serviços**: `EmailService`, `EmailTemplate`
- **Modelo**: Status deve existir e estar ativo no cliente

#### Código de Referência
- Backend: `Backend/src/functions/queues/ChangeStatus.ts`
- Modelo: `Backend/src/models/client/WorkflowDraft.ts`

---

### 3. SendEmail (Enviar Email)

**Nome no Frontend**: **Enviar e-mail**  
**Categoria**: Communication  
**Tipo**: `send_email`  
**Ícone**: Envelope  
**Fila**: `WorkSendEmail`

#### Descrição
Envia emails personalizados para destinatários específicos usando templates pré-configurados. Suporta Smart Values para personalização dinâmica do conteúdo e possui capacidade de enviar arquivos anexados disponíveis na atividade.

#### Propriedades
```typescript
interface ISendEmail {
  name: string;         // Nome descritivo do bloco
  email_id: string;     // ID do template de email
  sender: string;       // Email do remetente
  to: string[];        // Lista de destinatários (IDs ou emails)
  visible: boolean;     // Se aparece no timeline
}
```

#### Comportamento
1. **Busca Template**: Recupera o template de email do banco de dados
2. **Processa Destinatários**: 
   - Aceita emails diretos (ex: `user@example.com`)
   - Aceita IDs de usuários (converte para emails)
   - Suporta Smart Values (ex: `${{users}}`)
3. **Atualiza SAS Tokens**: Para arquivos anexados, gera URLs temporárias de acesso
4. **Substitui Smart Values**: 
   - No assunto do email
   - No corpo HTML
   - Nos destinatários
5. **Envia Email**: Utiliza SendGrid para envio
6. **Continua Workflow**: Avança para o próximo bloco

#### Smart Values Suportados
- `${{activity.name}}` - Nome da atividade
- `${{activity.protocol}}` - Protocolo da atividade
- `${{users}}` - Usuários da atividade
- `${{form.field_id}}` - Valor de campos do formulário
- `${{interaction.field_id}}` - Valor de campos de interações

#### Tratamento de Arquivos
O sistema automaticamente:
- Procura campos do tipo `File` no formulário da atividade
- Procura arquivos nas interações
- Atualiza tokens SAS para acesso temporário
- Disponibiliza URLs nos Smart Values

#### Exemplo de Uso
```
Cenário: Notificar aprovação
- Template: "Email de Aprovação"
- Para: ["${{users}}", "admin@empresa.com"]
- Assunto: "Sua solicitação #${{activity.protocol}} foi aprovada"
- Conteúdo: Usa template com dados dinâmicos
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`, `EmailRepository`, `UserRepository`
- **Serviços**: `EmailService` (SendGrid), `BlobUploader`
- **Utilitários**: `replaceSmartValues`

#### Código de Referência
- Backend: `Backend/src/functions/queues/SendEmail.ts`
- Smart Values: `Backend/src/utils/replaceSmartValues.ts`

---

### 4. Interaction (Interação)

**Nome no Frontend**: **Interação**  
**Categoria**: Communication  
**Tipo**: `interaction`  
**Ícone**: Formulário  
**Fila**: `WorkInteraction`

#### Descrição
Solicita que usuários específicos preencham um formulário. O workflow pausa neste bloco até que as respostas necessárias sejam coletadas. Suporta diferentes estratégias de espera (todos, pelo menos um, quantidade customizada) e possui SLA configurável.

#### Propriedades
```typescript
interface IInteraction {
  name: string;                      // Nome da interação
  form_id: string;                   // ID do formulário
  to: string[];                     // Destinatários (IDs de usuários/institutos)
  sla_value: number | null;          // Valor do SLA
  sla_unit: "minutes" | "hours" | "days" | null;  // Unidade do SLA
  visible: boolean;                  // Visível no timeline
  waitForOne?: boolean;              // Espera apenas um responder (deprecated)
  waitType: "all" | "any" | "custom"; // Tipo de espera
  waitValue: number | null;           // Quantidade customizada
  canAddParticipants: boolean;       // Permite adicionar participantes
  permissionAddParticipants: string[]; // Quem pode adicionar
  conditional: Array<{               // Condições para caminho alternativo
    field: string;
    value: string;
    operator: IOperator;
  }>;
}
```

#### Comportamento
1. **Resolução de Destinatários**:
   - Aceita IDs de usuários individuais
   - Aceita IDs de institutos (envia para todos do instituto)
   - Suporta Smart Value `${{users}}`
   - Verifica se usuários estão ativos

2. **Criação da Interação**:
   - Registra interação no array `interactions` da atividade
   - Cria entrada de resposta para cada usuário (status: `idle`)
   - Calcula prazo baseado no SLA (considera feriados)
   - Define quantidade de respostas necessárias

3. **Cálculo de WaitFor**:
   - `all`: Espera todos responderem (waitFor = total de usuários)
   - `any`: Espera pelo menos 1 (waitFor = 1)
   - `custom`: Espera quantidade específica (waitFor = waitValue)

4. **Notificações por Email**:
   - Email para usuários que devem responder
   - Email separado para usuários que podem adicionar participantes
   - Inclui informações sobre prazo e requisitos

5. **Status do Bloco**:
   - Fica em estado `idle` (pausado)
   - Aguarda respostas através de outro endpoint
   - Quando `waitFor` é atingido, dispara `InteractionProcess`

6. **Processamento de Respostas**:
   - Executado via `InteractionProcess.ts`
   - Avalia condicionais configuradas
   - Decide caminho: `default-source` ou `alternative-source`
   - Continua o workflow

#### Adicionar Participantes
Quando `canAddParticipants` é `true`:
- Usuários em `permissionAddParticipants` recebem email especial
- Podem adicionar mais participantes através da interface
- Sistema recalcula `waitFor` dinamicamente

#### SLA e Cálculo de Prazo
```typescript
// Exemplo de cálculo
sla_value: 2
sla_unit: "days"
// Resultado: Considera apenas dias úteis, exclui feriados
```

O sistema utiliza `Holiday` service para:
- Excluir fins de semana
- Excluir feriados nacionais/regionais
- Calcular data exata de vencimento

#### Condicionais
Após todas as respostas necessárias:
- Avalia condições configuradas nas respostas
- Se condições forem satisfeitas → `default-source`
- Se condições não forem satisfeitas → `alternative-source`

#### Exemplo de Uso
```
Cenário: Aprovação por diretoria
- Formulário: "Parecer da Diretoria"
- Para: [diretor_id, vice_diretor_id]
- WaitType: "any" (apenas 1 precisa responder)
- SLA: 3 dias
- CanAddParticipants: true (secretaria pode adicionar outros)
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`, `FormRepository`, `UserRepository`
- **Serviços**: `EmailService`, `Holiday`
- **Use Cases**: `InteractionHelper`
- **Processamento**: `InteractionProcess.ts`

#### Código de Referência
- Backend: `Backend/src/functions/queues/Interaction.ts`
- Processamento: `Backend/src/functions/queues/InteractionProcess.ts`
- Helper: `Backend/src/use-cases/InteractionHelper/index.ts`

---

### 5. Conditional (Condicional)

**Nome no Frontend**: **Condicional**  
**Categoria**: Flow  
**Tipo**: `conditional`  
**Ícone**: Bifurcação  
**Fila**: `WorkConditional`

#### Descrição
Avalia condições baseadas em campos de formulários e decide qual caminho o workflow deve seguir. É essencial para criar fluxos dinâmicos que se adaptam aos dados da atividade.

#### Propriedades
```typescript
interface IConditional {
  name: string;        // Nome do bloco
  visible: boolean;    // Visível no timeline
  form_id: string;    // ID do formulário a avaliar
  conditional: Array<{ // Lista de condições
    field: string;     // ID do campo
    value: string;     // Valor esperado
    operator: IOperator; // Operador de comparação
  }>;
  ifNotExists: string | null; // Caminho se formulário não existir
}
```

#### Operadores Disponíveis
```typescript
enum IOperator {
  Eq = "eq",           // Igual
  Ne = "ne",           // Diferente
  Gt = "gt",           // Maior que
  Lt = "lt",           // Menor que
  Gte = "gte",         // Maior ou igual
  Lte = "lte",         // Menor ou igual
  In = "in",           // Contém (array)
  NotIn = "notIn",     // Não contém (array)
  IsNull = "isNull",   // É nulo/vazio
  IsNotNull = "isNotNull" // Não é nulo/vazio
}
```

#### Comportamento
1. **Identifica Formulário**:
   - Se `form_id` corresponde ao formulário da atividade → usa `activity.form_draft`
   - Se `form_id` corresponde a uma interação → usa respostas da interação

2. **Coleta Respostas**:
   - Busca todas as respostas do formulário especificado
   - Para interações, considera todas as respostas dos usuários

3. **Avaliação de Condições**:
   - Utiliza `ConditionalEvaluator.evaluate(answers, conditionals)`
   - Avalia TODAS as condições (lógica AND)
   - Retorna `true` se todas as condições forem satisfeitas

4. **Decisão de Caminho**:
   - **Se condições satisfeitas**: Segue pelo `default-source`
   - **Se condições não satisfeitas**: Segue pelo `alternative-source`
   - **Se formulário não existe**: Usa caminho `ifNotExists`

5. **Continua Workflow**: Publica próximo bloco na fila apropriada

#### Sistema de Avaliação
O `ConditionalEvaluator` processa cada condição:
```typescript
// Exemplo de avaliação
{
  field: "aprovacao",
  value: "sim",
  operator: "eq"
}
// Busca campo "aprovacao" nas respostas
// Compara valor usando operador "eq" (igual)
// Retorna true/false
```

#### Conexões
O bloco Conditional possui duas saídas:
- **Saída Padrão (Verde)**: `default-source` - Condições satisfeitas
- **Saída Alternativa (Vermelha)**: `alternative-source` - Condições não satisfeitas

#### Exemplos de Uso

**Exemplo 1: Aprovação Simples**
```
Condição: Campo "status_aprovacao" = "aprovado"
- Se aprovado → Enviar email de aprovação
- Se não aprovado → Enviar email de rejeição
```

**Exemplo 2: Múltiplas Condições**
```
Condições:
  - Campo "valor" > 10000 (maior que 10 mil)
  - Campo "urgente" = "sim"
  
- Se AMBAS verdadeiras → Fluxo de aprovação gerencial
- Se alguma falsa → Fluxo normal
```

**Exemplo 3: Verificar Existência**
```
Condição: Campo "documento" isNotNull
- Se documento anexado → Continuar processo
- Se sem documento → Solicitar documento
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`
- **Utilitários**: `ConditionalEvaluator`
- **Modelos**: `IFormDraft`, `IConditional`

#### Código de Referência
- Backend: `Backend/src/functions/queues/Conditional.ts`
- Evaluator: `Backend/src/utils/conditionalEvaluator.ts`

---

### 6. WebRequest (Requisição Web)

**Nome no Frontend**: **Requisição Web**  
**Categoria**: Integration  
**Tipo**: `web_request`  
**Ícone**: Webhook  
**Fila**: `WorkWebRequest`

#### Descrição
Executa requisições HTTP para APIs externas, permitindo integração com sistemas de terceiros. Suporta operações síncronas e assíncronas, substituição de valores dinâmicos, e pode popular campos da atividade com dados da resposta.

#### Propriedades
```typescript
interface IWebRequest {
  name: string;           // Nome do bloco
  url: string;           // URL da requisição
  method: "GET" | "POST" | "PUT" | "DELETE"; // Método HTTP
  headers: Array<{       // Cabeçalhos HTTP
    key: string;
    value: string;
  }>;
  body: string;          // Corpo da requisição (JSON string)
  visible: boolean;      // Visível no timeline
  is_async: boolean;     // Se é assíncrono
  field_populate?: Array<{ // Campos a popular com resposta
    key: string;         // ID do campo na atividade
    value: string;       // Caminho no JSON de resposta (ex: "data.user.name")
  }>;
}
```

#### Comportamento

##### Modo Síncrono (`is_async: false`)
1. **Preparação**:
   - Busca variáveis do projeto (variáveis normais e secrets)
   - Atualiza SAS tokens de arquivos
   - Substitui Smart Values em: URL, body, headers

2. **Execução**:
   - Monta requisição HTTP com axios
   - Envia requisição
   - Aguarda resposta

3. **Processamento de Resposta**:
   - Se status >= 400: Lança erro
   - Se `field_populate` configurado: Extrai dados da resposta e popula campos
   - Atualiza atividade no banco

4. **Continuação**:
   - Se sucesso: Segue `default-source`
   - Se erro: Segue `alternative-source` (se existir)
   - Status do bloco: `finished`

##### Modo Assíncrono (`is_async: true`)
1. **Criação de Callback**:
   - Cria registro de callback no banco
   - Gera `callback_id` único
   - Adiciona `callback_id` nas variáveis disponíveis

2. **Execução**:
   - Envia requisição com `callback_id` no body/headers
   - Sistema externo pode usar este ID para notificar conclusão

3. **Status**:
   - Bloco fica em estado `idle` (pausado)
   - Workflow não continua automaticamente
   - Aguarda callback externo via endpoint `/api/callback/:id`

4. **Conclusão via Callback**:
   - Sistema externo chama endpoint com resultado
   - Callback é marcado como concluído
   - Workflow retoma execução

#### Variáveis do Projeto
O sistema disponibiliza variáveis configuradas no projeto:
```typescript
// Variáveis normais
vars["api_key"] = "valor_da_variavel"

// Secrets (descriptografadas automaticamente)
vars["senha_api"] = decrypt(valor_encriptado)

// No modo async
vars["callback_id"] = "uuid_do_callback"
```

#### Smart Values em WebRequest
- **URL**: `https://api.sistema.com/user/${{activity.user_id}}`
- **Body**: `{"name": "${{form.nome}}", "email": "${{form.email}}"}`
- **Headers**: `Authorization: Bearer ${{vars.api_token}}`

#### Field Populate
Extrai dados da resposta usando notação de ponto:
```typescript
// Resposta da API:
{
  "data": {
    "user": {
      "id": 123,
      "name": "João Silva"
    },
    "status": "approved"
  }
}

// Configuração field_populate:
[
  { key: "field_user_id", value: "data.user.id" },     // Popula com 123
  { key: "field_username", value: "data.user.name" },  // Popula com "João Silva"
  { key: "field_status", value: "data.status" }        // Popula com "approved"
]
```

#### Tratamento de Erros
- Captura erros de requisição
- Se existe `alternative-source`: Redireciona para lá
- Se não existe: Lança erro e para workflow
- Registra erro no `activityStep.data.error`
- Status do bloco: `error`

#### Exemplos de Uso

**Exemplo 1: Consultar CEP**
```typescript
{
  method: "GET",
  url: "https://viacep.com.br/ws/${{form.cep}}/json/",
  is_async: false,
  field_populate: [
    { key: "endereco", value: "logradouro" },
    { key: "cidade", value: "localidade" },
    { key: "estado", value: "uf" }
  ]
}
```

**Exemplo 2: Notificar Sistema Externo (Async)**
```typescript
{
  method: "POST",
  url: "https://sistema.com/api/processar",
  body: JSON.stringify({
    ticket_id: "${{activity._id}}",
    callback_url: "https://streamline.com/api/callback/${{vars.callback_id}}"
  }),
  is_async: true
}
```

**Exemplo 3: Integração com CRM**
```typescript
{
  method: "POST",
  url: "https://crm.empresa.com/api/leads",
  headers: [
    { key: "Authorization", value: "Bearer ${{vars.crm_api_key}}" },
    { key: "Content-Type", value: "application/json" }
  ],
  body: JSON.stringify({
    name: "${{form.nome}}",
    email: "${{form.email}}",
    phone: "${{form.telefone}}",
    source: "streamline"
  }),
  is_async: false
}
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`, `ProjectRepository`, `WorkflowRepository`, `WorkflowDraftRepository`, `CallbackRepository`
- **Serviços**: `BlobUploader`, `Crypto` (decrypt)
- **Utilitários**: `replaceSmartValues`
- **HTTP Client**: Axios

#### Código de Referência
- Backend: `Backend/src/functions/queues/WebRequest.ts`
- Callback: `Backend/src/models/client/Callback.ts`

---

### 7. Script (Executar Script)

**Nome no Frontend**: **Script**  
**Categoria**: Automation  
**Tipo**: `script`  
**Ícone**: JavaScript  
**Fila**: `WorkScript`  
**Permissão Requerida**: `workflow.script`

#### Descrição
Executa código JavaScript customizado dentro de um ambiente isolado (VM). Oferece máxima flexibilidade para implementar lógica complexa, manipular dados da atividade e fazer requisições HTTP. É o bloco mais poderoso, mas requer permissão especial.

#### Propriedades
```typescript
interface IScript {
  name: string;       // Nome do bloco
  script: string;     // Código JavaScript a executar
  visible: boolean;   // Visível no timeline
}
```

#### Comportamento

1. **Preparação do Contexto**:
   - Busca variáveis do projeto (normais e secrets descriptografadas)
   - Atualiza SAS tokens de todos os arquivos
   - Monta objeto de contexto com:
     - `vars`: Variáveis do projeto
     - `activity`: Objeto completo da atividade
     - `axios`: Biblioteca para requisições HTTP

2. **Execução Segura**:
   - Script é executado em VM isolada (Node.js VM)
   - Timeout configurado: 2 minutos
   - O script deve ser uma função que retorna valor ou Promise
   - Formato: `(async () => { /* código */ })()`

3. **Contexto Disponível no Script**:
```javascript
// Dentro do script você tem acesso a:
{
  vars: {
    // Variáveis do projeto
    api_key: "valor",
    senha: "descriptografada"
  },
  activity: {
    // Objeto completo da atividade
    _id: "...",
    name: "...",
    protocol: "...",
    form_draft: { fields: [...] },
    interactions: [...],
    users: [...]
  },
  axios: axios // Biblioteca axios para HTTP requests
}
```

4. **Manipulação da Atividade**:
   - O objeto `activity` pode ser modificado
   - Alterações são persistidas automaticamente
   - Exemplo: `activity.form_draft.fields[0].value = "novo valor"`

5. **Tratamento de Resultado**:
   - Captura resultado retornado pelo script
   - Captura erros e lança exceção
   - Salva atividade modificada
   - Continua workflow

6. **Limitações de Segurança**:
   - Timeout de 2 minutos
   - Ambiente isolado (sem acesso ao sistema de arquivos)
   - Não pode importar módulos externos (exceto axios fornecido)
   - Não pode acessar variáveis globais do Node.js

#### Exemplos de Uso

**Exemplo 1: Cálculo Complexo**
```javascript
(async () => {
  // Calcular desconto baseado em múltiplos critérios
  const valor = parseFloat(activity.form_draft.fields.find(f => f.id === 'valor').value);
  const categoria = activity.form_draft.fields.find(f => f.id === 'categoria').value;
  const cliente_vip = activity.users[0].metadata?.vip;
  
  let desconto = 0;
  
  if (valor > 10000) desconto += 0.10;
  if (categoria === 'premium') desconto += 0.05;
  if (cliente_vip) desconto += 0.15;
  
  const valorFinal = valor * (1 - desconto);
  
  // Atualizar campo na atividade
  activity.form_draft.fields.find(f => f.id === 'valor_final').value = valorFinal.toFixed(2);
  activity.form_draft.fields.find(f => f.id === 'desconto_aplicado').value = (desconto * 100).toFixed(0) + '%';
  
  return { valorFinal, desconto };
})()
```

**Exemplo 2: Integração com API Externa**
```javascript
(async () => {
  // Buscar dados de múltiplas APIs
  const cpf = activity.form_draft.fields.find(f => f.id === 'cpf').value;
  
  try {
    // Consultar API de validação de CPF
    const validacao = await axios.get(`https://api.validador.com/cpf/${cpf}`, {
      headers: { 'Authorization': `Bearer ${vars.api_validador}` }
    });
    
    // Consultar API de crédito
    const credito = await axios.get(`https://api.credito.com/score/${cpf}`, {
      headers: { 'Authorization': `Bearer ${vars.api_credito}` }
    });
    
    // Atualizar campos
    activity.form_draft.fields.find(f => f.id === 'cpf_valido').value = validacao.data.valid ? 'Sim' : 'Não';
    activity.form_draft.fields.find(f => f.id === 'score_credito').value = credito.data.score;
    activity.form_draft.fields.find(f => f.id === 'analise_credito').value = credito.data.score > 600 ? 'Aprovado' : 'Negado';
    
    return {
      cpf_valido: validacao.data.valid,
      score: credito.data.score
    };
  } catch (error) {
    // Em caso de erro, registrar
    activity.form_draft.fields.find(f => f.id === 'erro_validacao').value = error.message;
    throw new Error('Falha na validação: ' + error.message);
  }
})()
```

**Exemplo 3: Lógica de Negócio Complexa**
```javascript
(async () => {
  // Determinar aprovadores baseado em regras complexas
  const valor = parseFloat(activity.form_draft.fields.find(f => f.id === 'valor').value);
  const departamento = activity.form_draft.fields.find(f => f.id === 'departamento').value;
  const urgente = activity.form_draft.fields.find(f => f.id === 'urgente').value === 'sim';
  
  let aprovadores = [];
  
  // Regras de aprovação
  if (valor < 1000) {
    aprovadores = ['gerente_direto'];
  } else if (valor < 10000) {
    aprovadores = ['gerente_direto', 'gerente_area'];
  } else if (valor < 50000) {
    aprovadores = ['gerente_area', 'diretor'];
  } else {
    aprovadores = ['diretor', 'ceo'];
  }
  
  // Se urgente, adiciona diretor
  if (urgente && !aprovadores.includes('diretor')) {
    aprovadores.push('diretor');
  }
  
  // Departamento financeiro requer aprovação do CFO
  if (departamento === 'financeiro' && valor > 5000) {
    aprovadores.push('cfo');
  }
  
  // Salvar lista de aprovadores
  activity.form_draft.fields.find(f => f.id === 'aprovadores').value = aprovadores.join(', ');
  
  return { aprovadores, total: aprovadores.length };
})()
```

**Exemplo 4: Manipular Interações**
```javascript
(async () => {
  // Consolidar respostas de múltiplas interações
  const interacoes = activity.interactions;
  
  let todasAprovacoes = [];
  
  for (const interacao of interacoes) {
    for (const answer of interacao.answers) {
      if (answer.status === 'finished') {
        const aprovacao = answer.data.fields.find(f => f.id === 'parecer').value;
        todasAprovacoes.push({
          usuario: answer.user.name,
          parecer: aprovacao,
          data: answer.submittedAt
        });
      }
    }
  }
  
  // Calcular resultado
  const aprovados = todasAprovacoes.filter(a => a.parecer === 'aprovado').length;
  const rejeitados = todasAprovacoes.filter(a => a.parecer === 'rejeitado').length;
  
  const resultado = aprovados > rejeitados ? 'APROVADO' : 'REJEITADO';
  
  // Salvar consolidação
  activity.form_draft.fields.find(f => f.id === 'resultado_final').value = resultado;
  activity.form_draft.fields.find(f => f.id === 'total_aprovacoes').value = aprovados.toString();
  activity.form_draft.fields.find(f => f.id === 'total_rejeicoes').value = rejeitados.toString();
  
  return { resultado, aprovados, rejeitados, detalhes: todasAprovacoes };
})()
```

#### Debugging
O script pode usar `console.log()` que aparecerá nos logs do Azure Functions:
```javascript
(async () => {
  console.log('Iniciando script...');
  console.log('Atividade:', activity._id);
  console.log('Usuário:', activity.users[0].name);
  
  // ... lógica ...
  
  console.log('Script concluído com sucesso');
  return { status: 'success' };
})()
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`, `ProjectRepository`, `WorkflowRepository`, `WorkflowDraftRepository`
- **Serviços**: `BlobUploader`, `VMService` (runJavaScriptCode), `Crypto` (decrypt)
- **Bibliotecas**: Axios (fornecido no contexto)

#### Código de Referência
- Backend: `Backend/src/functions/queues/Script.ts`
- VM Executor: `Backend/src/services/vm.ts`

---

### 8. Delay (Aguardar)

**Nome no Frontend**: **Aguardar**  
**Categoria**: Flow  
**Tipo**: `delay`  
**Ícone**: Relógio (Time)  
**Fila**: `Delay`

#### Descrição
Pausa a execução do workflow por um período de tempo específico antes de continuar para o próximo bloco. Útil para criar intervalos entre ações ou aguardar processamentos assíncronos.

#### Propriedades
```typescript
interface IDelay {
  name: string;              // Nome do bloco
  time_value: number;        // Quantidade de tempo
  time_unit: "seconds" | "minutes" | "hours" | "days"; // Unidade
  visible: boolean;          // Visível no timeline
}
```

#### Comportamento

1. **Cálculo do Tempo**:
   - Converte o tempo configurado para milissegundos
   - `seconds`: value × 1000
   - `minutes`: value × 60 × 1000
   - `hours`: value × 60 × 60 × 1000
   - `days`: value × 24 × 60 × 60 × 1000

2. **Agendamento**:
   - Agenda a publicação do próximo bloco na fila
   - Utiliza o sistema de mensagens agendadas do Azure Service Bus
   - O delay é aplicado na propriedade `scheduledEnqueueTimeUtc`

3. **Execução**:
   - Marca bloco atual como `finished`
   - Salva atividade
   - Próximo bloco será executado após o tempo especificado

4. **Tratamento de Erro**:
   - Se houver erro, segue caminho `alternative-source` (se existir)
   - Marca status como `error` e registra mensagem

#### Unidades de Tempo Disponíveis
- **Segundos**: Para delays curtos (ex: testes, validações rápidas)
- **Minutos**: Para intervalos médios (ex: aguardar processamento)
- **Horas**: Para delays longos (ex: período comercial)
- **Dias**: Para delays muito longos (ex: períodos de espera legal)

#### Exemplos de Uso

**Exemplo 1: Aguardar Processamento Externo**
```
Cenário: Após enviar requisição, aguardar processamento
├─ Requisição Web (Processar Pagamento)
├─ Delay
│   ├─ Nome: "Aguardar Processamento"
│   ├─ Tempo: 5
│   ├─ Unidade: Minutos
│   └─ Visível: Sim
└─ Requisição Web (Verificar Status do Pagamento)
```

**Exemplo 2: Intervalo Entre Notificações**
```
Cenário: Enviar lembretes com intervalo
├─ Enviar Email (Primeira Notificação)
├─ Delay
│   ├─ Nome: "Aguardar 24 horas"
│   ├─ Tempo: 1
│   └─ Unidade: Dias
├─ Enviar Email (Lembrete)
├─ Delay
│   ├─ Nome: "Aguardar mais 24 horas"
│   ├─ Tempo: 1
│   └─ Unidade: Dias
└─ Enviar Email (Último Lembrete)
```

**Exemplo 3: Dar Tempo para Correção**
```
Cenário: Após rejeição, dar tempo antes de cancelar
├─ Condicional (Documento Aprovado?)
├─ Se NÃO:
│   ├─ Enviar Email (Solicitar Correção)
│   ├─ Delay
│   │   ├─ Nome: "Prazo para Correção"
│   │   ├─ Tempo: 3
│   │   └─ Unidade: Dias
│   └─ Alterar Status (Cancelado por Falta de Correção)
└─ Se SIM: Continuar processo...
```

**Exemplo 4: Aguardar Horário Comercial**
```
Cenário: Processar apenas em horário comercial
├─ Script (Verificar se é fim de semana ou noite)
├─ Se fora do horário:
│   ├─ Delay
│   │   ├─ Nome: "Aguardar Horário Comercial"
│   │   ├─ Tempo: 12
│   │   └─ Unidade: Horas
│   └─ Continuar processamento
```

#### Casos de Uso Comuns

1. **Aguardar Processamento Assíncrono**: Dar tempo para sistemas externos processarem
2. **Lembretes Escalonados**: Criar sequência de notificações com intervalos
3. **Cooling Period**: Período de espera obrigatório em processos legais
4. **Rate Limiting**: Evitar sobrecarga de APIs externas
5. **Horário Comercial**: Aguardar até horário apropriado para continuar

#### Considerações Importantes

- **Workflow Fica Pausado**: Durante o delay, o workflow não progride
- **Não Bloqueia Sistema**: Outros workflows continuam normalmente
- **Precisão**: O delay é preciso, mas pode ter pequena variação dependendo da carga do sistema
- **Máximo Recomendado**: Azure Service Bus suporta delays de até 30 dias
- **Visibilidade**: Configure como visível para usuários verem o tempo de espera

#### Diferença com Interaction

- **Delay**: Espera tempo fixo, não requer ação humana
- **Interaction**: Espera ação humana (resposta de formulário), pode ter SLA

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`
- **Serviços**: Azure Service Bus (scheduled messages)
- **Utilitários**: `sendNextQueue` (com parâmetro delay)

#### Código de Referência
- Backend: `Backend/src/functions/queues/Delay.ts`
- Modelo: `Backend/src/models/client/WorkflowDraft.ts` (IDelay interface)

---

### 9. SwapWorkflow (Trocar Workflow)

**Nome no Frontend**: **Trocar fluxo**  
**Categoria**: Flow  
**Tipo**: `swap_workflow`  
**Ícone**: Workflow  
**Fila**: `WorkSwapWorkflow`

#### Descrição
Finaliza o workflow atual e inicia um novo workflow na mesma atividade. Útil para transições entre diferentes fases de um processo ou quando diferentes departamentos possuem workflows específicos.

#### Propriedades
```typescript
interface ISwapWorkflow {
  name: string;        // Nome do bloco
  workflow_id: string; // ID do workflow de destino
  visible: boolean;    // Visível no timeline (sempre false)
}
```

#### Comportamento

1. **Validação**:
   - Verifica se workflow de destino existe
   - Busca versão publicada do workflow
   - Valida existência do bloco inicial ("start")

2. **Finalização do Workflow Atual**:
   - Marca workflow atual como `finished: true`
   - Preserva histórico de execução
   - Mantém todos os dados e interações

3. **Inicialização do Novo Workflow**:
   - Adiciona novo workflow ao array `activity.workflows`
   - Cria primeiro step apontando para bloco "start"
   - Status inicial: `inProgress`

4. **Continuação**:
   - Chama `sendNextQueue` que identifica o novo workflow
   - Inicia execução do primeiro bloco real após "start"
   - Marca step "start" como `finished`

5. **Persistência**:
   - Salva atividade com ambos workflows
   - Mantém rastreabilidade completa
   - Timeline mostra transição (se visível)

#### Estrutura de Workflows na Atividade
```typescript
activity.workflows = [
  {
    workflow_draft: { /* workflow 1 */ },
    finished: true,  // Finalizado
    steps: [ /* histórico de execução */ ]
  },
  {
    workflow_draft: { /* workflow 2 */ },
    finished: false, // Em execução
    steps: [ /* steps em execução */ ]
  }
]
```

#### Casos de Uso

**Caso 1: Transição de Fase**
```
Cenário: Ticket de suporte
- Workflow Inicial: "Atendimento Nível 1"
- Após análise, problema requer especialista
- SwapWorkflow → "Atendimento Nível 2"
- Novo workflow tem blocos específicos para casos complexos
```

**Caso 2: Departamentos Diferentes**
```
Cenário: Solicitação de compra
- Workflow Inicial: "Aprovação Gerencial"
- Após aprovação
- SwapWorkflow → "Processo Financeiro"
- Financeiro tem seu próprio fluxo de validações
```

**Caso 3: Exceções**
```
Cenário: Processo padrão
- Workflow Inicial: "Processo Normal"
- Conditional detecta caso especial
- SwapWorkflow → "Processo Excepcional"
- Fluxo diferenciado para casos extraordinários
```

#### Considerações Importantes

- **Dados Preservados**: Todos os dados do formulário e interações anteriores são mantidos
- **Histórico Completo**: Ambos workflows ficam registrados na atividade
- **Não é Reversível**: Uma vez trocado, não volta automaticamente ao anterior
- **Bloco Start**: Novo workflow DEVE ter um bloco "start" (Circle)

#### Diferença com NewTicket
- **SwapWorkflow**: Muda workflow da MESMA atividade
- **NewTicket**: Cria uma NOVA atividade com workflow próprio

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`, `WorkflowRepository`, `WorkflowDraftRepository`
- **Modelos**: `IWorkflowDraft`, `ISwapWorkflow`

#### Código de Referência
- Backend: `Backend/src/functions/queues/SwapWorkflow.ts`

---

### 10. NewTicket (Criar Novo Ticket)

**Nome no Frontend**: **Criar Novo ticket**  
**Categoria**: Automation  
**Tipo**: `new_ticket`  
**Ícone**: Plus Square  
**Fila**: `WorkNewTicket`

#### Descrição
Cria automaticamente um novo ticket (atividade) baseado em um formulário específico, preenchendo seus campos com dados da atividade atual. Útil para criar sub-tickets, tickets relacionados ou processos derivados.

#### Propriedades
```typescript
interface INewTicket {
  name: string;                    // Nome do bloco
  form_id: string;                 // ID do formulário da nova atividade
  visible: boolean;                // Visível no timeline
  fields: Record<string, string>;  // Mapeamento campo → valor
}
```

#### Comportamento

1. **Mapeamento de Campos**:
   - `fields` é um objeto onde:
     - **key**: ID do campo no formulário de destino
     - **value**: Valor a preencher (suporta Smart Values)
   
2. **Substituição de Smart Values**:
   - Cada valor em `fields` passa por `replaceSmartValues`
   - Pode usar dados da atividade atual
   - Exemplo: `"${{form.nome_cliente}}"` → "João Silva"

3. **Autenticação**:
   - Cria token JWT temporário
   - Usuário: Primeiro usuário da atividade atual
   - Permissões: `response.create`
   - Slug: Cliente atual

4. **Criação do Ticket**:
   - Faz POST para `/api/response/{form_id}/created/{activity_id}/true`
   - Envia campos preenchidos no body
   - Novo ticket é vinculado ao ticket atual (parent)
   - Herda contexto do projeto e usuários

5. **Registro de Vínculo**:
   - ID do novo ticket é salvo em `activityStep.data.new_ticket`
   - Permite rastreamento e relacionamento entre tickets

6. **Continuação**:
   - Após criação bem-sucedida, continua workflow
   - Se falhar, lança erro e para workflow

#### Estrutura de Fields
```typescript
{
  "field_cliente": "${{form.nome_cliente}}",
  "field_valor": "${{form.valor_total}}",
  "field_ticket_origem": "${{activity._id}}",
  "field_protocolo_origem": "${{activity.protocol}}",
  "field_descricao": "Ticket criado automaticamente a partir de ${{activity.name}}"
}
```

#### Exemplos de Uso

**Exemplo 1: Criar Sub-ticket de Aprovação**
```typescript
{
  form_id: "form_aprovacao_gerencial",
  fields: {
    "titulo": "Aprovação para ${{activity.name}}",
    "valor": "${{form.valor}}",
    "solicitante": "${{users[0].name}}",
    "ticket_pai": "${{activity._id}}",
    "descricao": "Este ticket requer aprovação gerencial"
  }
}
```

**Exemplo 2: Criar Ticket em Outro Departamento**
```typescript
{
  form_id: "form_financeiro",
  fields: {
    "tipo": "Processamento de Pagamento",
    "valor_total": "${{form.valor_com_desconto}}",
    "beneficiario": "${{form.fornecedor}}",
    "origem": "Compras - Protocolo ${{activity.protocol}}",
    "prazo": "${{form.data_vencimento}}"
  }
}
```

**Exemplo 3: Criar Múltiplas Tarefas**
```
Cenário: Projeto aprovado precisa gerar tarefas
- NewTicket 1 → "Tarefa de Design"
- NewTicket 2 → "Tarefa de Desenvolvimento"  
- NewTicket 3 → "Tarefa de Revisão"
Cada bloco cria um ticket com dados específicos
```

#### Workflow do Novo Ticket
O novo ticket criado:
- Usa formulário especificado em `form_id`
- O formulário deve ter workflow associado
- Workflow do novo ticket executa independentemente
- Não afeta execução do workflow original

#### Acesso ao ID do Novo Ticket
Após criação, o ID fica disponível em:
```typescript
activityStep.data.new_ticket // String com ID do novo ticket
```

Pode ser usado em:
- Scripts posteriores: `activity.workflows[x].steps[y].data.new_ticket`
- Smart Values em blocos seguintes
- Integrações externas

#### Vinculação Parent-Child
```typescript
// Novo ticket tem referência ao pai
newActivity.parent_id = activity_id // ID da atividade atual

// Permite queries como:
// "Buscar todos os tickets filhos deste ticket"
Activity.find({ parent_id: activity._id })
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`
- **Serviços**: `JWT` (token temporário), `Axios` (API interna)
- **Utilitários**: `replaceSmartValues`
- **API Endpoint**: `/api/response/:form_id/created/:parent_id/:auto`

#### Código de Referência
- Backend: `Backend/src/functions/queues/NewTicket.ts`

---

### 11. Clicksign (Assinatura Digital)

**Nome no Frontend**: **Assinatura Clicksign**  
**Categoria**: Integration  
**Tipo**: `clicksign`  
**Ícone**: Signature  
**Fila**: `WorkClicksign`

#### Descrição
Integra com a plataforma Clicksign para envio de documentos para assinatura digital. Cria envelope, adiciona documento a partir de template, define signatários e envia notificações. Suporta múltiplos tipos de assinatura e preenchimento dinâmico de campos no documento.

#### Propriedades
```typescript
interface IClicksign {
  name: string;          // Nome do bloco
  visible: boolean;      // Visível no timeline (sempre false)
  documentKey: string;   // Chave do template no Clicksign
  signers: Array<{      // Lista de signatários
    user: {
      name: string;      // Nome do signatário (suporta Smart Values)
      email: string;     // Email do signatário (suporta Smart Values)
    };
    type: `${string}:${string}`; // Tipo de assinatura (ex: "sign:signature")
  }>;
  fields: Array<{       // Campos a preencher no documento
    key: string;        // Nome do campo no template
    value: string;      // Valor (suporta Smart Values)
  }>;
}
```

#### Tipos de Assinatura Suportados
```typescript
// Formato: "ação:tipo"
"sign:signature"        // Assinatura eletrônica
"sign:initials"         // Rubrica
"sign:text"             // Texto digitado
"sign:date"             // Data
"approve:approver"      // Aprovação
"witness:witness"       // Testemunha
"receipt:receipt"       // Recibo
"intervening:party"     // Parte interveniente
```

#### Comportamento

1. **Configuração Inicial**:
   - Busca configurações do Clicksign do cliente (Admin)
   - Valida existência de API Key
   - Inicializa serviço Clicksign

2. **Processamento de Signatários**:
   - Itera sobre lista de `signers`
   - Substitui Smart Values em nome e email
   - Exemplo: `"${{users[0].name}}"` → "João Silva"
   - Valida formato de email

3. **Processamento de Campos**:
   - Itera sobre `fields`
   - Substitui Smart Values em cada valor
   - Monta objeto de conteúdo para o documento
   - Exemplo: `"${{form.nome_empresa}}"` → "Empresa XYZ"

4. **Criação do Envelope**:
   - Cria envelope no Clicksign
   - Nome: `"Envelope {protocolo} | {nome_bloco}"`
   - Retorna `envelopeId`

5. **Adição do Documento**:
   - Adiciona documento ao envelope usando template
   - Preenche campos do template com valores processados
   - Anexa metadados: `stepId`, `ticketId`, `workflowId`
   - Nome do documento: `"{nome_bloco}.docx"`

6. **Adição de Signatários**:
   - Adiciona cada signatário ao envelope
   - Cria relação signatário-email
   - Retorna lista de IDs dos signatários

7. **Configuração de Requirements**:
   - Define onde cada signatário deve assinar
   - Associa tipo de assinatura a cada signatário
   - Configura ordem e obrigatoriedade

8. **Início do Processo**:
   - Ativa envelope para assinatura
   - Envia notificações por email para cada signatário
   - Mensagem: "Você tem um documento para assinar do ticket {protocolo}"

9. **Registro na Atividade**:
   - Salva informações em `activity.documents`:
     - ID do envelope
     - IDs dos documentos
     - Lista de signatários com roles
     - Campos preenchidos
     - Status de conclusão

10. **Continuação do Workflow**:
    - Marca bloco como concluído
    - Continua para próximo bloco
    - Não aguarda assinaturas (processo assíncrono)

#### Estrutura de Documentos na Atividade
```typescript
activity.documents = [
  {
    activity_workflow_id: "...",
    activity_step_id: "...",
    envelope_id: "uuid-do-envelope",
    documents: [
      {
        id: "uuid-do-documento",
        name: "Contrato.docx",
        fields: [
          { key: "nome_empresa", value: "Empresa XYZ" },
          { key: "cnpj", value: "12.345.678/0001-90" }
        ],
        closed: true,
        users: [
          {
            id: "signer-id",
            name: "João Silva",
            email: "joao@email.com",
            role: "sign:signature"
          }
        ]
      }
    ],
    finished: true
  }
]
```

#### Templates no Clicksign
- Templates devem ser criados previamente na plataforma Clicksign
- Campos no template devem ter nomes exatos matching com `fields[].key`
- `documentKey` é obtido na interface do Clicksign

#### Smart Values em Signers e Fields

**Signers:**
```typescript
{
  signers: [
    {
      user: {
        name: "${{users[0].name}}",          // Nome do usuário principal
        email: "${{users[0].email}}"         // Email do usuário principal
      },
      type: "sign:signature"
    },
    {
      user: {
        name: "${{form.nome_testemunha}}",   // Campo do formulário
        email: "${{form.email_testemunha}}"  // Campo do formulário
      },
      type: "witness:witness"
    }
  ]
}
```

**Fields:**
```typescript
{
  fields: [
    { key: "nome_completo", value: "${{users[0].name}}" },
    { key: "cpf", value: "${{form.cpf}}" },
    { key: "endereco", value: "${{form.endereco}}" },
    { key: "cidade", value: "${{form.cidade}}" },
    { key: "data_nascimento", value: "${{form.nascimento}}" },
    { key: "valor_contrato", value: "${{form.valor}}" },
    { key: "protocolo", value: "${{activity.protocol}}" }
  ]
}
```

#### Exemplos de Uso

**Exemplo 1: Contrato Simples**
```typescript
{
  documentKey: "template-contrato-prestacao-servicos",
  signers: [
    {
      user: {
        name: "${{users[0].name}}",
        email: "${{users[0].email}}"
      },
      type: "sign:signature"
    },
    {
      user: {
        name: "Representante Legal",
        email: "legal@empresa.com"
      },
      type: "sign:signature"
    }
  ],
  fields: [
    { key: "contratante", value: "${{users[0].name}}" },
    { key: "cpf_contratante", value: "${{form.cpf}}" },
    { key: "servico", value: "${{form.descricao_servico}}" },
    { key: "valor", value: "${{form.valor_servico}}" },
    { key: "data", value: "${{activity.createdAt}}" }
  ]
}
```

**Exemplo 2: Termo com Testemunhas**
```typescript
{
  documentKey: "template-termo-responsabilidade",
  signers: [
    {
      user: {
        name: "${{form.nome_responsavel}}",
        email: "${{form.email_responsavel}}"
      },
      type: "sign:signature"
    },
    {
      user: {
        name: "${{form.testemunha1_nome}}",
        email: "${{form.testemunha1_email}}"
      },
      type: "witness:witness"
    },
    {
      user: {
        name: "${{form.testemunha2_nome}}",
        email: "${{form.testemunha2_email}}"
      },
      type: "witness:witness"
    }
  ],
  fields: [
    { key: "responsavel", value: "${{form.nome_responsavel}}" },
    { key: "rg", value: "${{form.rg}}" },
    { key: "descricao_responsabilidade", value: "${{form.descricao}}" }
  ]
}
```

**Exemplo 3: Aprovação com Rubrica**
```typescript
{
  documentKey: "template-aprovacao-orcamento",
  signers: [
    {
      user: {
        name: "Gerente Comercial",
        email: "gerente@empresa.com"
      },
      type: "approve:approver"
    },
    {
      user: {
        name: "Diretor Financeiro",
        email: "diretor.fin@empresa.com"
      },
      type: "sign:initials"  // Apenas rubrica
    }
  ],
  fields: [
    { key: "numero_orcamento", value: "${{activity.protocol}}" },
    { key: "cliente", value: "${{form.nome_cliente}}" },
    { key: "valor_total", value: "${{form.valor_total}}" },
    { key: "itens", value: "${{form.lista_itens}}" }
  ]
}
```

#### Webhook de Callback
Quando documento é assinado, Clicksign pode notificar via webhook:
- Endpoint: `/api/clicksign/webhook`
- Payload contém: `envelope_id`, `document_id`, status
- Sistema atualiza `activity.documents` com status
- Pode disparar continuação de workflow se configurado

#### Tratamento de Erros
```typescript
// Erros tratados:
- "Admin not found" - Cliente não configurado no Clicksign
- "Error creating envelope" - Falha ao criar envelope
- "Error adding requirements" - Falha ao configurar assinaturas
- "Error sending notification" - Falha ao notificar (não crítico)
```

#### Integração com Sistema
- **Repositórios**: `ActivityRepository`, `AdminRepository`, `UserRepository`
- **Serviços**: `ClickSignService`
- **Conexões**: `connectAdmin()` (banco admin global)
- **Utilitários**: `replaceSmartValues`

#### Configuração Necessária
No banco Admin, cliente deve ter:
```typescript
admin.config.clicksign = {
  apiKey: "sua-api-key-clicksign"
}
```

#### Código de Referência
- Backend: `Backend/src/functions/queues/Clicksign.ts`
- Service: `Backend/src/services/clicksign.ts`

## Fluxo de Conexões

### Tipos de Conexões

Cada bloco pode ter até duas saídas:

#### 1. Saída Padrão (Default Source)
- Cor: Verde
- Propriedade: `next["default-source"]`
- Quando: Execução bem-sucedida ou condição verdadeira
- Usado por: TODOS os blocos

#### 2. Saída Alternativa (Alternative Source)
- Cor: Vermelha
- Propriedade: `next["alternative-source"]`
- Quando: Erro, falha ou condição falsa
- Usado por: `Conditional`, `WebRequest`, `Interaction`

### Estrutura de Conexão
```typescript
{
  next: {
    "default-source": "bloco-destino-id",      // ID do próximo bloco
    "alternative-source": "bloco-alternativo-id" // ID do bloco alternativo (opcional)
  }
}
```

## 🔗 Recursos Adicionais

### Modelos de Dados
- WorkflowDraft: `Backend/src/models/client/WorkflowDraft.ts`
- Activity: `Backend/src/models/client/Activity.ts`
- Form: `Backend/src/models/client/FormDraft.ts`

### Implementações Frontend
- Workflow Editor: `Frontend/src/pages/Portal/WorkflowDraft/`
- Flow Panel: `Frontend/src/components/molecules/Workflow/FlowPanel/`
- Node Components: `Frontend/src/components/atoms/Workflow/Nodes/`

### Processadores Backend
- Queues: `Backend/src/functions/queues/`
- Middlewares: `Backend/src/middlewares/queue.ts`
- Utilities: `Backend/src/utils/sendNextQueue.ts`