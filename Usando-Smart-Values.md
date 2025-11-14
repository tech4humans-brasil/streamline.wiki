**Streamline Wiki**

# Usando Smart Values

## Smart Values

**Smart Values** (ou Smart Values) são códigos especiais que são automaticamente substituídos por dados reais do ticket.

### Sintaxe

```
${{caminho.para.valor}}
```

### Onde Usar

- Campos de texto em qualquer bloco
- Assuntos e corpos de email
- URLs de requisições web
- Campos de novos tickets
- Nome e email de signatários

### Categorias de Valores

#### 📋 Dados do Ticket

```javascript
${{activity._id}}          // ID do ticket
${{activity.name}}         // Nome do ticket
${{activity.protocol}}     // Protocolo (ex: 2024-001)
${{activity.createdAt}}    // Data de criação
${{activity.status.name}}  // Status atual
```

**Exemplo de uso**:
```
Assunto do email: "Ticket #${{activity.protocol}} - ${{activity.name}}"
Resultado: "Ticket #2024-001 - Solicitação de Compra"
```

#### 👥 Usuários

```javascript
${{users}}              // Todos os usuários (lista de emails)
${{users[0].name}}      // Nome do primeiro usuário
${{users[0].email}}     // Email do primeiro usuário
${{users[0]._id}}       // ID do primeiro usuário
```

**Exemplo de uso**:
```
Destinatário: ${{users}}
Resultado: [joao@empresa.com, maria@empresa.com]

Corpo do email: "Olá ${{users[0].name}}, seu ticket foi aprovado."
Resultado: "Olá João Silva, seu ticket foi aprovado."
```

#### 📝 Campos do Formulário

```javascript
${{form.nome_do_campo}}    // Valor de qualquer campo
${{form.cpf}}              // Exemplo: CPF
${{form.valor}}            // Exemplo: Valor monetário
${{form.descricao}}        // Exemplo: Descrição
```

**Exemplo de uso**:
```
URL: https://viacep.com.br/ws/${{form.cep}}/json/
Resultado: https://viacep.com.br/ws/01310100/json/

Email: "O valor solicitado é de R$ ${{form.valor}}"
Resultado: "O valor solicitado é de R$ 5000.00"
```

#### 💬 Interações

```javascript
${{interaction.campo}}     // Campo da última interação
```

**Exemplo de uso**:
```
"O parecer foi: ${{interaction.parecer}}"
Resultado: "O parecer foi: Aprovado com ressalvas"
```

#### 🔐 Variáveis do Projeto

```javascript
${{vars.nome_variavel}}    // Variável configurada no projeto
${{vars.api_key}}          // Exemplo: Chave de API
${{vars.url_base}}         // Exemplo: URL base
```

**Exemplo de uso**:
```
URL: ${{vars.url_base}}/api/clientes
Cabeçalho Authorization: Bearer ${{vars.api_token}}
```

### Exemplos Práticos

**1. Email Personalizado**
```
Assunto: 
Seu ticket ${{activity.protocol}} foi atualizado

Corpo:
Olá ${{users[0].name}},

Seu ticket "${{activity.name}}" teve uma atualização.
Status atual: ${{activity.status.name}}

Para mais detalhes, acesse: 
https://sistema.com/tickets/${{activity._id}}

Atenciosamente,
Equipe
```

**2. Requisição Web**
```
URL: 
https://api.empresa.com/clientes

Corpo:
{
  "nome": "${{form.nome_cliente}}",
  "email": "${{form.email}}",
  "documento": "${{form.cpf}}",
  "ticket_origem": "${{activity.protocol}}"
}
```

**3. Criar Novo Ticket**
```
Campos:
- titulo: "Pagamento - ${{activity.protocol}}"
- valor: "${{form.valor_aprovado}}"
- fornecedor: "${{form.nome_fornecedor}}"
- solicitante: "${{users[0].name}}"
```

### Dicas

💡 **Teste seus valores**: Use um email de teste primeiro  
💡 **Verifique nulos**: Alguns campos podem estar vazios  
💡 **Use arrays**: `${{users}}` para múltiplos destinatários  
💡 **Combine textos**: Misture texto normal com smart values