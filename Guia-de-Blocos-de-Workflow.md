***Streamline Wiki***

# Guia de Blocos de Workflow

## 🎯 Nó Inicial (Start)

<img width="250" alt="image" src="https://github.com/user-attachments/assets/9068adbb-6cee-46d3-abe9-2cf9bc4eefab" />

<br>

**O que faz**: Marca o início do workflow. Sempre presente e não pode ser removido.

**Quando usar**: Automaticamente criado em todos os workflows.

**Exemplo**:
```
Nome: "Fluxo de Aprovação de Compras"
```

> 📌 **Nota**: Este é o único bloco que não executa nenhuma ação, apenas marca o começo.

---

## 📝 Alterar status

<img width="350" alt="image" src="https://github.com/user-attachments/assets/2ec2ec95-800c-4513-90a5-abcbe1db310a" />

<br>

**O que faz**: Muda o status do ticket e notifica os usuários por email.

**Quando usar**:
- Marcar progresso do ticket (Ex: "Em Análise" → "Aprovado")
- Indicar conclusão de etapas
- Comunicar mudanças de estado

**Como configurar**:

1. **Nome**: Descreva a ação (Ex: "Marcar como Aprovado")
2. **Status**: Selecione o novo status na lista
3. **Visível**: Marque se deve aparecer na linha do tempo do ticket

**Exemplo prático**:
```
Cenário: Após aprovação, mudar status
├─ Nome: "Marcar como Aprovado"
├─ Status: "Aprovado"
└─ Visível: Sim
```

**O que acontece**:
1. Status do ticket é alterado
2. Email automático é enviado aos usuários
3. Mudança aparece na linha do tempo (se visível)

> 💡 **Dica**: Use nomes descritivos que deixem claro o que está acontecendo.

---

## 📧 Enviar e-mail

<img width="350" alt="image" src="https://github.com/user-attachments/assets/905ff6d3-fcd6-45c4-99c0-3c69ecdea5a4" />

<br>

**O que faz**: Envia emails personalizados para uma ou mais pessoas usando templates.

**Quando usar**:
- Notificar aprovações/rejeições
- Enviar lembretes
- Comunicar próximas etapas
- Solicitar informações adicionais

**Como configurar**:

1. **Nome**: Descreva o email (Ex: "Notificar Aprovação")
2. **Template**: Escolha o modelo de email
3. **Remetente**: Email de quem está enviando
4. **Destinatários**: Selecione para quem enviar
5. **Visível**: Se deve aparecer na linha do tempo

**Destinatários possíveis**:
- **Usuários do ticket**: `${{users}}` - Todos os envolvidos
- **Email específico**: `joao@empresa.com`
- **Usuário específico**: Selecione da lista
- **Campo do formulário**: `${{form.email_gestor}}`

**Exemplo prático**:
```
Cenário: Notificar aprovação ao solicitante
├─ Nome: "Email de Aprovação"
├─ Template: "Template - Solicitação Aprovada"
├─ Remetente: "noreply@empresa.com"
├─ Para: ${{users}} (usuários do ticket)
└─ Visível: Sim
```

**Templates disponíveis**:
- Crie templates em "Templates de e-mail" no menu
- Use Valores Inteligentes para personalizar (veja seção específica)

> 💡 **Dica**: Crie templates reutilizáveis para diferentes situações.

---

## 📋 Interação

<img width="350" alt="image" src="https://github.com/user-attachments/assets/f724c6af-0276-4fed-8ce2-d6b223544462" />

<br>

**O que faz**: Solicita que usuários específicos preencham um formulário. O workflow pausa até receber as respostas necessárias.

**Quando usar**:
- Coletar pareceres e aprovações
- Solicitar informações adicionais
- Validar dados com especialistas
- Obter múltiplas aprovações

**Como configurar**:

1. **Nome**: Descreva a interação (Ex: "Parecer do Gestor")
2. **Formulário**: Escolha qual formulário enviar
3. **Destinatários**: Selecione quem deve responder
4. **Tipo de espera**:
   - **Todos**: Aguarda resposta de todos
   - **Pelo menos um**: Prossegue quando 1 pessoa responder
   - **Personalizado**: Define quantidade específica
5. **Prazo (SLA)**:
   - Valor: Número (Ex: 3)
   - Unidade: Minutos, Horas ou Dias
6. **Permitir adicionar participantes**: Outros podem incluir pessoas
7. **Visível**: Aparece na linha do tempo

**Exemplo prático**:
```
Cenário: Parecer de 3 diretores, mínimo 2 respostas
├─ Nome: "Aprovação da Diretoria"
├─ Formulário: "Formulário - Parecer Diretoria"
├─ Para: [Diretor 1, Diretor 2, Diretor 3]
├─ Tipo de espera: Personalizado (2)
├─ Prazo: 5 dias
└─ Visível: Sim
```

**Recursos avançados**:

**Condicionais**: Configure caminhos diferentes baseados nas respostas
- Se resposta = "Aprovado" → Caminho verde
- Se resposta ≠ "Aprovado" → Caminho vermelho

**Adicionar participantes dinamicamente**:
- Selecione usuários que podem adicionar outros respondentes
- Útil quando não sabe exatamente quem deve participar

> 📌 **Nota**: O workflow fica pausado neste bloco até ter respostas suficientes.

---

## 🔀 Condicional

<img width="350" alt="image" src="https://github.com/user-attachments/assets/7e1ec287-952d-453b-aa70-fd0322e4a2d4" />

<br>

**O que faz**: Avalia condições e decide qual caminho seguir (como um "Se/Então/Senão").

**Quando usar**:
- Criar fluxos diferentes baseados em dados
- Validar valores antes de prosseguir
- Direcionar para especialistas específicos
- Aplicar regras de negócio

**Como configurar**:

1. **Nome**: Descreva a condição (Ex: "Valor acima de 10 mil?")
2. **Formulário**: Qual formulário avaliar
3. **Condições**: Configure as regras
   - **Campo**: Selecione o campo
   - **Operador**: Escolha a comparação
   - **Valor**: Defina o valor esperado

**Operadores disponíveis**:
- **Igual (=)**: Valor é exatamente igual
- **Diferente (≠)**: Valor é diferente
- **Maior (>)**: Valor é maior
- **Menor (<)**: Valor é menor
- **Maior ou igual (≥)**: Valor é maior ou igual
- **Menor ou igual (≤)**: Valor é menor ou igual
- **Contém**: Valor está presente (arrays)
- **Não contém**: Valor não está presente
- **É nulo**: Campo está vazio
- **Não é nulo**: Campo tem valor

**Saídas do bloco**:
- **Verde (✓)**: Condição verdadeira - todas as condições satisfeitas
- **Vermelha (✗)**: Condição falsa - pelo menos uma condição não satisfeita

**Exemplo prático 1** - Condição Simples:
```
Cenário: Valores acima de R$ 10.000 precisam de aprovação especial
├─ Nome: "Valor > R$ 10.000?"
├─ Formulário: "Formulário de Solicitação"
├─ Condições:
│   └─ Campo: "valor" > 10000
├─ Se SIM → Enviar para aprovação especial
└─ Se NÃO → Aprovação normal
```

**Exemplo prático 2** - Múltiplas Condições:
```
Cenário: Urgente E caro = Aprovação da diretoria
├─ Nome: "Urgente e Caro?"
├─ Formulário: "Formulário de Solicitação"
├─ Condições:
│   ├─ Campo: "urgente" = "Sim"
│   └─ E Campo: "valor" > 50000
├─ Se AMBAS verdadeiras → Diretoria
└─ Se alguma falsa → Gerência
```

**Exemplo prático 3** - Verificar Preenchimento:
```
Cenário: Documento anexado?
├─ Nome: "Tem Documento?"
├─ Formulário: "Formulário de Solicitação"
├─ Condições:
│   └─ Campo: "documento" não é nulo
├─ Se SIM → Continuar processo
└─ Se NÃO → Solicitar documento
```

> ⚠️ **Importante**: Todas as condições devem ser verdadeiras para seguir o caminho verde (lógica AND).

---

## 🌐 Requisição Web

<img width="350" alt="image" src="https://github.com/user-attachments/assets/451360be-0f14-4050-ba95-85fe3e614207" />

<br>

**O que faz**: Envia requisições HTTP para APIs externas e pode trazer dados de volta para o ticket.

**Quando usar**:
- Consultar CEP para preencher endereço
- Validar CPF/CNPJ em serviços externos
- Integrar com sistemas legados
- Buscar dados de outras plataformas
- Notificar sistemas externos

**Como configurar**:

1. **Nome**: Descreva a requisição (Ex: "Consultar CEP")
2. **URL**: Endereço da API
3. **Método**: GET, POST, PUT ou DELETE
4. **Cabeçalhos**: Headers HTTP (autenticação, content-type, etc)
5. **Corpo**: Dados a enviar (para POST/PUT)
6. **Assíncrono**: Se deve esperar resposta ou continuar
7. **Popular campos**: Quais campos preencher com a resposta

**Exemplo prático 1** - Consultar CEP:
```
Cenário: Buscar endereço pelo CEP
├─ Nome: "Buscar Endereço"
├─ URL: https://viacep.com.br/ws/${{form.cep}}/json/
├─ Método: GET
├─ Assíncrono: Não
└─ Popular campos:
    ├─ Campo "endereco" ← resposta: "logradouro"
    ├─ Campo "cidade" ← resposta: "localidade"
    └─ Campo "estado" ← resposta: "uf"
```

**Exemplo prático 2** - Notificar sistema externo:
```
Cenário: Avisar outro sistema sobre aprovação
├─ Nome: "Notificar Sistema ERP"
├─ URL: https://erp.empresa.com/api/aprovacoes
├─ Método: POST
├─ Cabeçalhos:
│   ├─ Authorization: Bearer ${{vars.token_erp}}
│   └─ Content-Type: application/json
├─ Corpo:
│   {
│     "ticket_id": "${{activity._id}}",
│     "protocolo": "${{activity.protocol}}",
│     "valor": "${{form.valor}}"
│   }
└─ Assíncrono: Não
```

**Modo Assíncrono**:
- **Não**: Aguarda resposta antes de continuar
- **Sim**: Envia requisição e continua imediatamente
  - Sistema externo notifica depois quando terminar
  - Workflow retoma do ponto onde parou

**Saídas do bloco**:
- **Verde (✓)**: Requisição bem-sucedida
- **Vermelha (✗)**: Erro na requisição (se configurada)

> 🔐 **Segurança**: Use variáveis do projeto para armazenar tokens e senhas.

---

## ⚡ Script

<img width="350" alt="image" src="https://github.com/user-attachments/assets/1e60fddc-81cc-4637-a364-a0cbd90eea1c" />

**O que faz**: Executa código JavaScript personalizado para lógicas complexas.

**Quando usar**:
- Cálculos complexos
- Validações customizadas
- Manipulação avançada de dados
- Múltiplas chamadas de API em sequência
- Lógicas que não cabem em outros blocos

**Permissão necessária**: `workflow.script`

**Como configurar**:

1. **Nome**: Descreva o que o script faz
2. **Código**: Escreva o JavaScript
3. **Visível**: Aparece na linha do tempo

**O que está disponível no script**:

```javascript
// Variáveis do projeto (incluindo secrets)
vars.api_key
vars.url_base

// Dados completos do ticket
activity._id
activity.name
activity.protocol
activity.form_draft.fields
activity.interactions

// Biblioteca para requisições
axios.get()
axios.post()
```

**Exemplo prático 1** - Cálculo de Desconto:
```javascript
(async () => {
  // Pegar valores do formulário
  const valor = parseFloat(
    activity.form_draft.fields.find(f => f.id === 'valor').value
  );
  const categoria = activity.form_draft.fields.find(f => f.id === 'categoria').value;
  const quantidade = parseInt(
    activity.form_draft.fields.find(f => f.id === 'quantidade').value
  );
  
  // Calcular desconto
  let desconto = 0;
  if (quantidade > 10) desconto += 0.10; // 10% acima de 10 itens
  if (categoria === 'VIP') desconto += 0.15; // 15% para VIP
  if (valor > 50000) desconto += 0.05; // 5% acima de 50k
  
  // Total com desconto
  const valorFinal = valor * (1 - desconto);
  
  // Salvar resultado nos campos
  activity.form_draft.fields.find(f => f.id === 'desconto_aplicado').value = 
    (desconto * 100).toFixed(0) + '%';
  activity.form_draft.fields.find(f => f.id === 'valor_final').value = 
    valorFinal.toFixed(2);
  
  return { valorFinal, desconto };
})()
```

**Exemplo prático 2** - Consultar Múltiplas APIs:
```javascript
(async () => {
  const cpf = activity.form_draft.fields.find(f => f.id === 'cpf').value;
  
  try {
    // Validar CPF
    const validacao = await axios.get(
      `https://api.validador.com/cpf/${cpf}`,
      { headers: { 'Authorization': `Bearer ${vars.api_validador}` }}
    );
    
    // Consultar score de crédito
    const credito = await axios.get(
      `https://api.credito.com/score/${cpf}`,
      { headers: { 'Authorization': `Bearer ${vars.api_credito}` }}
    );
    
    // Salvar resultados
    activity.form_draft.fields.find(f => f.id === 'cpf_valido').value = 
      validacao.data.valid ? 'Sim' : 'Não';
    activity.form_draft.fields.find(f => f.id === 'score').value = 
      credito.data.score;
    activity.form_draft.fields.find(f => f.id === 'status_credito').value = 
      credito.data.score > 600 ? 'Aprovado' : 'Negado';
    
    return { cpf_valido: validacao.data.valid, score: credito.data.score };
  } catch (error) {
    activity.form_draft.fields.find(f => f.id === 'erro').value = error.message;
    throw new Error('Falha na validação');
  }
})()
```

**Exemplo prático 3** - Consolidar Respostas:
```javascript
(async () => {
  // Pegar todas as interações
  const interacoes = activity.interactions;
  
  let aprovacoes = 0;
  let rejeicoes = 0;
  let comentarios = [];
  
  // Contar votos
  for (const interacao of interacoes) {
    for (const answer of interacao.answers) {
      if (answer.status === 'finished') {
        const voto = answer.data.fields.find(f => f.id === 'voto').value;
        const comentario = answer.data.fields.find(f => f.id === 'comentario').value;
        
        if (voto === 'Aprovar') aprovacoes++;
        else rejeicoes++;
        
        comentarios.push({
          usuario: answer.user.name,
          voto: voto,
          comentario: comentario
        });
      }
    }
  }
  
  // Definir resultado
  const resultado = aprovacoes > rejeicoes ? 'APROVADO' : 'REJEITADO';
  
  // Salvar
  activity.form_draft.fields.find(f => f.id === 'resultado_final').value = resultado;
  activity.form_draft.fields.find(f => f.id === 'total_aprovacoes').value = aprovacoes;
  activity.form_draft.fields.find(f => f.id === 'total_rejeicoes').value = rejeicoes;
  
  console.log('Resultado da votação:', resultado);
  return { resultado, aprovacoes, rejeicoes, comentarios };
})()
```

> ⚠️ **Importante**: Scripts têm timeout de 2 minutos. Use `console.log()` para debug.

---

## 🔄 Trocar fluxo

<img width="350" alt="image" src="https://github.com/user-attachments/assets/e5521a7d-0d07-4bda-b0b7-8ecb98694b0a" />

<br>

**O que faz**: Finaliza o workflow atual e inicia outro workflow diferente no mesmo ticket.

**Quando usar**:
- Transição entre fases de um processo
- Encaminhar para departamentos diferentes
- Processos excepcionais que requerem fluxo específico
- Escalar complexidade de aprovação

**Como configurar**:

1. **Nome**: Descreva a transição (Ex: "Encaminhar para TI")
2. **Workflow**: Selecione o novo workflow
3. **Visível**: Aparece na linha do tempo

**Exemplo prático 1**:
```
Cenário: Problema simples → Problema complexo
├─ Workflow Atual: "Atendimento Nível 1"
├─ Após análise, detecta problema complexo
├─ Trocar fluxo → "Atendimento Nível 2"
└─ Novo workflow tem etapas especializadas
```

**Exemplo prático 2**:
```
Cenário: Compra normal → Compra urgente
├─ Workflow Atual: "Processo de Compras Padrão"
├─ Se identificado como urgente
├─ Trocar fluxo → "Processo de Compras Urgentes"
└─ Workflow urgente tem aprovações aceleradas
```

**O que acontece**:
1. Workflow atual é marcado como finalizado
2. Novo workflow é iniciado no mesmo ticket
3. Todos os dados do ticket são preservados
4. Histórico completo é mantido

> 📌 **Nota**: Diferente de criar um novo ticket - aqui é o mesmo ticket, mas com workflow diferente.

---

## ➕ Criar Novo ticket

<img width="350" alt="image" src="https://github.com/user-attachments/assets/4b1e7c0b-e2ac-412f-94b7-8552974db50e" />

<br>

**O que faz**: Cria automaticamente um novo ticket relacionado, preenchendo campos com dados do ticket atual.

**Quando usar**:
- Gerar sub-tarefas
- Criar tickets em outros departamentos
- Processos derivados
- Gerar múltiplas ações a partir de uma solicitação

**Como configurar**:

1. **Nome**: Descreva o novo ticket (Ex: "Criar Tarefa de Pagamento")
2. **Formulário**: Qual formulário usar no novo ticket
3. **Campos**: Mapeie valores do ticket atual para o novo
4. **Visível**: Aparece na linha do tempo

**Mapeamento de campos**:
```
Campo no novo ticket ← Valor do ticket atual
"titulo" ← ${{activity.name}}
"valor" ← ${{form.valor_aprovado}}
"solicitante" ← ${{users[0].name}}
```

**Exemplo prático 1** - Gerar Sub-tarefa:
```
Cenário: Projeto aprovado → Criar tarefas
├─ Formulário: "Tarefa - Design"
├─ Campos:
│   ├─ titulo: "Design do Projeto ${{activity.name}}"
│   ├─ projeto_origem: "${{activity._id}}"
│   ├─ responsavel: "${{form.designer_id}}"
│   └─ prazo: "${{form.prazo_design}}"
└─ Resultado: Novo ticket é criado e vinculado
```

**Exemplo prático 2** - Criar em Outro Departamento:
```
Cenário: Compra aprovada → Criar tarefa no Financeiro
├─ Formulário: "Financeiro - Processamento de Pagamento"
├─ Campos:
│   ├─ tipo: "Pagamento de Fornecedor"
│   ├─ valor: "${{form.valor_final}}"
│   ├─ fornecedor: "${{form.nome_fornecedor}}"
│   ├─ ticket_origem: "${{activity.protocol}}"
│   └─ prazo_pagamento: "${{form.data_vencimento}}"
└─ Financeiro recebe ticket automaticamente
```

**Exemplo prático 3** - Múltiplas Tarefas:
```
Cenário: Projeto → 3 tarefas paralelas

Bloco 1 - Criar Novo ticket: "Tarefa de Design"
Bloco 2 - Criar Novo ticket: "Tarefa de Desenvolvimento"
Bloco 3 - Criar Novo ticket: "Tarefa de Revisão"

Resultado: 3 tickets criados, todos vinculados ao original
```

**Vinculação**:
- Novo ticket fica vinculado ao ticket original (pai-filho)
- Pode ver tickets relacionados na interface
- Facilita rastreamento de processos complexos

> 💡 **Dica**: Use para criar "checklists" automáticos de tarefas.

---

## ✍️ Assinatura Clicksign

<img width="400" height="176" alt="image" src="https://github.com/user-attachments/assets/1f3697b9-1fa4-4c8c-9961-ec72804642a6" />

<br>

**O que faz**: Envia documentos para assinatura digital através da plataforma Clicksign.

**Quando usar**:
- Contratos que precisam de assinatura
- Termos de aceite
- Documentos oficiais
- Processos que exigem múltiplas assinaturas

**Pré-requisito**: Integração com Clicksign deve estar configurada no sistema.

**Como configurar**:

1. **Nome**: Descreva o documento (Ex: "Contrato de Prestação de Serviços")
2. **Template do Documento**: Selecione o template no Clicksign
3. **Signatários**: Configure quem deve assinar
   - Nome: Use Valores Inteligentes ou digite
   - Email: Use Valores Inteligentes ou digite
   - Tipo: Assinatura, Rubrica, Aprovação, Testemunha
4. **Campos do Documento**: Preencha os campos do template
5. **Visível**: Aparece na linha do tempo

**Tipos de assinatura**:
- **Assinatura**: Assinatura eletrônica completa
- **Rubrica**: Iniciais do signatário
- **Aprovação**: Aprovador (não assina, apenas aprova)
- **Testemunha**: Testemunha do documento
- **Recibo**: Reconhecimento de recebimento

**Exemplo prático 1** - Contrato Simples:
```
Cenário: Contrato entre empresa e cliente
├─ Nome: "Contrato de Serviços"
├─ Template: "template-contrato-servicos" (do Clicksign)
├─ Signatários:
│   ├─ Cliente:
│   │   ├─ Nome: ${{users[0].name}}
│   │   ├─ Email: ${{users[0].email}}
│   │   └─ Tipo: Assinatura
│   └─ Empresa:
│       ├─ Nome: "João Silva - Diretor"
│       ├─ Email: "diretor@empresa.com"
│       └─ Tipo: Assinatura
├─ Campos:
│   ├─ nome_cliente: ${{users[0].name}}
│   ├─ cpf_cliente: ${{form.cpf}}
│   ├─ servico: ${{form.descricao_servico}}
│   ├─ valor: ${{form.valor_servico}}
│   └─ data: ${{activity.createdAt}}
└─ Resultado: Documento enviado para ambos assinarem
```

**Exemplo prático 2** - Com Testemunhas:
```
Cenário: Termo com testemunhas
├─ Nome: "Termo de Responsabilidade"
├─ Template: "template-termo-responsabilidade"
├─ Signatários:
│   ├─ Responsável:
│   │   ├─ Nome: ${{form.nome_responsavel}}
│   │   ├─ Email: ${{form.email_responsavel}}
│   │   └─ Tipo: Assinatura
│   ├─ Testemunha 1:
│   │   ├─ Nome: ${{form.testemunha1_nome}}
│   │   ├─ Email: ${{form.testemunha1_email}}
│   │   └─ Tipo: Testemunha
│   └─ Testemunha 2:
│       ├─ Nome: ${{form.testemunha2_nome}}
│       ├─ Email: ${{form.testemunha2_email}}
│       └─ Tipo: Testemunha
└─ Campos do template preenchidos com dados do formulário
```

**Exemplo prático 3** - Aprovação com Rubrica:
```
Cenário: Orçamento para aprovação
├─ Nome: "Aprovação de Orçamento"
├─ Template: "template-aprovacao-orcamento"
├─ Signatários:
│   ├─ Gerente:
│   │   ├─ Nome: "Maria Santos"
│   │   ├─ Email: "gerente@empresa.com"
│   │   └─ Tipo: Aprovação
│   └─ Diretor:
│       ├─ Nome: "Carlos Oliveira"
│       ├─ Email: "diretor@empresa.com"
│       └─ Tipo: Rubrica (apenas inicial)
└─ Gerente aprova, diretor rubrica
```

**O que acontece**:
1. Documento é gerado a partir do template
2. Campos são preenchidos com valores do ticket
3. Emails são enviados para cada signatário
4. Signatários assinam pela plataforma Clicksign
5. Documento assinado fica disponível no ticket

> 📌 **Nota**: O workflow continua imediatamente. Não aguarda as assinaturas.

---
## ⏱️ Aguardar

<img width="350" alt="image" src="https://github.com/user-attachments/assets/7c0ae87e-185b-4a8a-87b9-cf6389e3e2a7" />

**O que faz**: Pausa a execução do workflow por um período de tempo específico antes de continuar.

**Quando usar**:
- Aguardar processamento de sistemas externos
- Criar intervalos entre notificações
- Dar tempo para correções ou ajustes
- Respeitar rate limits de APIs
- Implementar períodos de espera obrigatórios

**Como configurar**:

1. **Nome**: Descreva o motivo da espera (Ex: "Aguardar Processamento")
2. **Tempo**: Quantidade de tempo a aguardar
3. **Unidade**: Selecione a unidade de tempo
   - **Segundos**: Para esperas curtas
   - **Minutos**: Para intervalos médios
   - **Horas**: Para esperas longas
   - **Dias**: Para períodos extensos
4. **Visível**: Se deve aparecer na linha do tempo

**Exemplo prático 1** - Aguardar Processamento:
```
Cenário: Após enviar dados, aguardar processamento externo
├─ Nome: "Aguardar Processamento do Pagamento"
├─ Tempo: 5
├─ Unidade: Minutos
└─ Visível: Sim

Resultado: Workflow pausa por 5 minutos antes de verificar o status
```

**Exemplo prático 2** - Lembretes Escalonados:
```
Cenário: Enviar lembretes com 24h de intervalo
├─ Enviar Email (Primeira Notificação)
├─ Aguardar
│   ├─ Nome: "Aguardar 1 dia"
│   ├─ Tempo: 1
│   └─ Unidade: Dias
├─ Enviar Email (Segundo Lembrete)
├─ Aguardar
│   ├─ Nome: "Aguardar mais 1 dia"
│   ├─ Tempo: 1
│   └─ Unidade: Dias
└─ Enviar Email (Último Lembrete)
```

**Exemplo prático 3** - Prazo para Correção:
```
Cenário: Dar tempo para correção antes de cancelar
├─ Condicional (Documento Válido?)
└─ Se NÃO:
    ├─ Enviar Email (Solicitar Correção)
    ├─ Aguardar
    │   ├─ Nome: "Prazo de 3 dias para Correção"
    │   ├─ Tempo: 3
    │   └─ Unidade: Dias
    └─ Alterar Status (Cancelado)
```

**Exemplo prático 4** - Respeitar Rate Limit:
```
Cenário: Fazer múltiplas consultas respeitando limite da API
├─ Requisição Web (Consulta Cliente 1)
├─ Aguardar
│   ├─ Nome: "Intervalo entre chamadas"
│   ├─ Tempo: 30
│   └─ Unidade: Segundos
├─ Requisição Web (Consulta Cliente 2)
├─ Aguardar
│   ├─ Tempo: 30
│   └─ Unidade: Segundos
└─ Requisição Web (Consulta Cliente 3)
```

**Comportamento**:
1. Workflow atinge o bloco Aguardar
2. Sistema agenda a continuação para o tempo especificado
3. Bloco é marcado como concluído
4. Após o tempo, próximo bloco é executado automaticamente

**Diferenças importantes**:
- **Aguardar**: Tempo fixo, automático
- **Interação**: Aguarda ação humana, pode ter SLA

> 💡 **Dica**: Use para dar tempo para processos assíncronos ou criar intervalos naturais entre ações.

> 📌 **Nota**: Durante a espera, o workflow fica pausado mas não bloqueia outros processos do sistema.

---

## Conectando Blocos

### Como Conectar

1. **Clique e arraste** da bolinha de saída de um bloco
2. **Solte** sobre outro bloco
3. **Linha aparece** mostrando a conexão

### Tipos de Saída

**Saída Única (Verde)**
```
┌─────────┐
│ Bloco   │──○ → Próximo bloco
└─────────┘
```
Usada pela maioria dos blocos.

**Saídas Duplas (Verde + Vermelha)**
```
┌─────────┐
│Condicio-│──○ → Se verdadeiro (verde)
│   nal   │──○ → Se falso (vermelho)
└─────────┘
```
Usada por: **Condicional**, **Requisição Web** (erro), **Interação** (com condições).

### Regras de Conexão

✅ **Pode**:
- Conectar um bloco a múltiplos blocos (ramificação)
- Criar fluxos paralelos
- Reconectar alterando a saída

❌ **Não pode**:
- Criar loops (círculos infinitos)
- Deixar blocos desconectados (exceto o final)
- Conectar saída vermelha quando não há caminho alternativo

### Exemplo de Fluxo Linear

```
Início → Alterar Status → Enviar Email → [Fim]
```

### Exemplo de Fluxo com Ramificação

```
                  ┌→ Enviar Email (Aprovado)
Início → Condicional
                  └→ Enviar Email (Rejeitado)
```

### Exemplo de Fluxo Complexo

```
Início 
  → Alterar Status (Em Análise)
  → Interação (Solicitar Parecer)
  → Condicional (Aprovado?)
      ├→ SIM: Script (Calcular Valores)
      │        → Requisição Web (Notificar ERP)
      │        → Assinatura Clicksign
      │        → Alterar Status (Aprovado)
      │
      └→ NÃO: Enviar Email (Notificar Rejeição)
              → Alterar Status (Rejeitado)
```

## 📊 Tabela Resumida de Blocos

| Bloco | Nome no Frontend | Categoria | Assíncrono | Tem Alternativa | Permissão Especial |
|-------|-----------------|-----------|------------|-----------------|-------------------|
| Circle | _(Nó inicial)_ | Special | Não | Não | Não |
| ChangeStatus | **Alterar status** | Flow | Não | Não | Não |
| SendEmail | **Enviar e-mail** | Communication | Não | Não | Não |
| Interaction | **Interação** | Communication | Sim* | Sim | Não |
| Conditional | **Condicional** | Flow | Não | Sim | Não |
| WebRequest | **Requisição Web** | Integration | Opcional | Sim | Não |
| Script | **Script** | Automation | Não | Não | Sim (`workflow.script`) |
| SwapWorkflow | **Trocar fluxo** | Flow | Não | Não | Não |
| NewTicket | **Criar Novo ticket** | Automation | Não | Não | Não |
| Clicksign | **Assinatura Clicksign** | Integration | Sim* | Não | Não |

*Assíncrono no sentido que aguarda ação externa (resposta de formulário ou assinatura)

## Boas Práticas

### ✅ Nomenclatura Clara

**BOM**:
- "Enviar Email de Aprovação ao Solicitante"
- "Verificar se Valor > R$ 10.000"
- "Solicitar Parecer da Diretoria"

**RUIM**:
- "Email"
- "Condição 1"
- "Bloco de Interação"

### ✅ Divida Workflows Grandes

Se seu workflow tem mais de 10-15 blocos, considere:
- Dividir em workflows menores
- Usar "Trocar fluxo" para transições
- Agrupar ações relacionadas

### ✅ Use Condicionais Sabiamente

```
BOM:
┌──────────────┐
│ Condicional  │ → Duas ações diferentes
│ Valor > 1000?│
└──────────────┘

EVITE:
┌──────────────┐
│ Condicional  │
│ Tipo = A?    │ → Mais condicionais
└──────────────┘   aninhadas...
```

**Melhor**: Use múltiplas condicionais em sequência do que aninhadas.

### ✅ Teste Progressivamente

1. Crie alguns blocos iniciais
2. **Salve e teste**
3. Adicione mais blocos
4. **Teste novamente**
5. Repita até concluir

Não crie todo o workflow de uma vez!

### ✅ Marque Blocos como Visíveis Estrategicamente

**Marque como visível**:
- Mudanças de status importantes
- Interações com usuários
- Marcos importantes do processo

**Não marque como visível**:
- Requisições técnicas
- Validações internas
- Scripts de cálculo

### ✅ Planeje Antes de Construir

1. **Desenhe no papel** o fluxo desejado
2. **Liste as ações** necessárias
3. **Identifique condições** e ramificações
4. **Então construa** no sistema

### ❌ Evite Complexidade Excessiva

- Múltiplas condicionais seguidas podem confundir
- Considere usar Script para lógicas muito complexas
- Mantenha fluxos legíveis

### ❌ Não Crie Loops

O sistema não permite loops infinitos:
```
PROIBIDO:
Bloco A → Bloco B → Bloco A (loop)
```

### ❌ Não Esqueça Caminhos Alternativos

Se usa saída vermelha em Condicional:
```
SEMPRE conecte ambas as saídas:
┌──────────────┐
│ Condicional  │──○ Verde → Algo
└──────────────┘
        └──○ Vermelho → Outro algo