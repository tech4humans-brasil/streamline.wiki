***Streamline Wiki***

# Criando seu Primeiro Workflow

Com o Streamline, você pode criar workflows sem precisar programar utilizando triggers, requisições de APIs e assinaturas de documentos.

## Acesse o Streamline

Para criar seu primeiro workflow, é necessário ter acesso a uma instância do Streamline, seja em produção ou funcionando localmente.

Para aprender a instalar o projeto localmente, siga o [Guia de Início Rápido](https://github.com/tech4humans-brasil/streamline/wiki/Guia-de-In%C3%ADcio-R%C3%A1pido)

Para colocar sua versão do Streamline em Produção, leia sobre [Deploy e Produção]()

Neste tutorial você irá aprender a fazer um fluxo simples de requisição de férias, em que um funcionário abrirá um ticket de solicitação e o RH responderá aprovando ou recusando a requisição.

Para iniciar, é necessário criar um projeto para receber o fluxo.

## Crie um Projeto

Todos os fluxos do Streamline são criados dentro de projetos. Para acessá-los, você precisa clicar no ícone de pasta na página inicial:

<div align="center">
  <img width="1080" alt="print1-entrar-projetos" src="https://github.com/user-attachments/assets/0abc7e4f-d6f5-4f8f-93f7-f24dd95d649a" />
</div>

<br>

Ao clicar, você será redirecionado para a tela de projetos. Para criar seu projeto, clique em "**Criar projeto**":

<div align="center">
  <img width="1080" alt="print2-criar-projeto" src="https://github.com/user-attachments/assets/e19db1da-0df2-4373-ae88-93d7e66f5519" />
</div>

<br>

Insira o nome e descrição do projeto e salve as alterações:

<div align="center">
  <img width="1080" alt="print3-nomear-projeto" src="https://github.com/user-attachments/assets/1030c2bf-93ba-48e9-8d01-bfd2a9fe3b3e" />
</div>

<br>

Agora, é possível abrir o projeto:

<div align="center">
  <img width="1080" alt="print4-selecionar-projeto" src="https://github.com/user-attachments/assets/251c3baf-971b-4019-aa38-36afe58f7071" />
</div>

<br>

Inicialmente, o projeto está vazio. É possível criar **Fluxos**, **Formulários**, **Template de E-mail**, **Status** e **Agendamentos**: 

<div align="center">
  <img width="1080" alt="print5-projeto-vazio" src="https://github.com/user-attachments/assets/8d8afb43-c4a8-476e-8ad8-c536365be92a" />
</div>

- **Fluxos**: Crie fluxos automatizados para envio de e-mails, integrações com times e processamento de tarefas recorrentes.
- **Formulários**:  Os formulários são a base do sistema, usados para capturar as informações necessárias ao longo do fluxo de processo. Eles permitem a definição de atividades e submissão de informações.
  - **Formulário de Criação de Ticket (Criação)**: Este formulário é utilizado para criar novos tickets no sistema, permitindo a definição de parâmetros iniciais como descrição e outras informações que forem necessárias. 
    > *Exemplo: Enviar um e-mail para o solicitante informando que a solicitação foi aprovada.*

  - **Formulário de Interação de Ticket (Interação)**: Usado durante o fluxo para a submissão de informações necessárias em várias etapas, como ações intermediárias, solicitação de novas informações ou entrega de documentos.
    > *Exemplo: Após a criação de um ticket, o fluxo pode ser alterado para um fluxo de aprovação específico para determinado tipo de solicitação.*

- **Template de E-mail**: Utilizados para a criação de templates de comunicação via email. Possibilidade de adicionar imagens, textos e placeholder.
  - **Smart Values**: O Smart Values é uma funcionalidade que permite adicionar placeholders que terão substituição dinâmica de variáveis em textos e entradas de valor, usando dados específicos de uma atividade. Saiba mais em [Smart Values]()

    > *Exemplo: Olá, {{activity.#users.name}} -> Olá, Luis Ricardo*

- **Status**: O Streamline permite acompanhar as tarefas por meio de status personalizáveis, garantindo visibilidade total do processo.

- **Agendamentos**: Dispare ações automáticas com base em formulários, rotinas e webhooks, garantindo eficiência nos processos.

## Crie um Fluxo

Para começar a criar um fluxo, clique no botão com "+" na aba de **Fluxos**:
<div align="center">
  <img width="800" alt="print6-criar-novo-fluxo" src="https://github.com/user-attachments/assets/b9df7e4e-e4ad-4637-a781-cf1bbbb6e2bb" />
</div>

<br>

Nomeie o fluxo como desejar e clique em "Salvar Alterações". Após isso, clique em "Criar fluxo" para fazer a primeira versão:
<p align="center">
  <img src="https://github.com/user-attachments/assets/dc8ff4c2-b4ac-4912-9a71-f14fc34f9122" alt="print7-criacao-do-fluxo" height="200"/>
  <img src="https://github.com/user-attachments/assets/0c12a50a-50b9-45a8-8d97-b11c172b061f" alt="print8-fluxo-criado" height="200"/>
</p>

<br>

Você será redirecionado para a tela de edição de fluxo, que tem 3 componentes principais:

  - **1. Edição Interativa dos Blocos**: Onde os blocos são colocados e conectados entre si, para representar o fluxo.
  - **2. Opções do fluxo**: Contém as ações de administração da versão do fluxo, sendo possível salvar, excluir, alternar entre modo de visualização e edição e publicar a versão.
  - **3. Área de Seleção dos Blocos**: Mostra as opções de tipos de blocos a serem adicionados ao fluxo.

<div align="center">
  <img width="1080" alt="print9-tela-edicao-fluxo" src="https://github.com/user-attachments/assets/460d25e3-e679-4077-bd08-8920e10318d1" />
</div>

Porém, antes de criar o fluxo, é necessário criar um formulário. Ele será responsável por criar os tickets que usarão o fluxo.

## Crie um Formulário

Voltando à tela inicial do projeto, entre na aba **Formulários** e clique no botão com "+":

<div align="center">
  <img width="800" alt="print10-criar-novo-formulario" src="https://github.com/user-attachments/assets/fbcd5c52-7274-417f-8122-210d6521bac5" />
</div>

<br>

Preencha os dados com os valores desejados:

  - **Nome**: O nome do formulário
  - **Ativo**: Se o formulário já estará ativo após a criação. É possível ativar depois
  - **Tipo**: Determina o que o formulário faz e onde será aplicado. Para abertura de tickets usa-se mais os tipos **Criação** para criar tickets e **Interação**, para solicitar dados durante as atividades do fluxo
  - **Domínio**: Identificação do formulário. Deve ser um valor único
  - **Responsáveis**: Equipe responsável pelo formulário, o formulário ficará acessível na páginas de ticket dessa equipe
  - **Status Inicial**: Define o status inicial após criar um ticket. Status customizados podem ser criados na aba **Status** do projeto, mas para fluxos simples normalmente usa-se o "Em andamento"
  - **Fluxo**: O fluxo que usará os dados do formulário. Neste caso, "Meu Primeiro Fluxo"
  - **Quem pode ver**: As equipes que têm acesso ao formulário e, consequentemente, ao uso do fluxo
  - **SLA (opcional)**: Tempo em dias para resolução do ticket
  - **Datas de Abertura e Fechamento (opcional)**: Período que o formulário estará disponível, caso seja necessário

<div align="center">
  <img width="600" alt="print11-tela-criacao-formulario" src="https://github.com/user-attachments/assets/323af3a8-8ec1-4fb4-8f75-fa5be758046c" />
</div>

<br>

Após preencher, clique em "Salvar Alterações". Um botão de "Criar rascunho" aparecerá, clique nele para acessar a tela de rascunho:

<div align="center">
  <img width="800" alt="print12-criar-rascunho-formulario" src="https://github.com/user-attachments/assets/be205171-8afe-4c4b-a0e5-d3c1a25c5d45" />
</div>

<br>

Nesta tela é possível criar o corpo do formulário, escolhendo cada campo de preenchimento e seu comportamento. Para esse exemplo, criaremos um formulário de solicitação de férias.

<div align="center">
  <img width="1080" alt="image" src="https://github.com/user-attachments/assets/a5bbc153-747b-4d48-b775-452418d2aec4" />
</div>

<br>

O rascunho de formulário é criado com o campo padrão de descrição, em que o usuário explica sua necessidade. 

Para criar um novo campo, clique no botão de "+", acima ou abaixo dos campos atuais.

No canto superior direito há botões para duplicar o campo, alterar sua posição no formulário e apagá-lo. No canto superior esquerdo é possível ativar ou desativar a obrigatoriedade de preenchimento. No centro é possível ativar ou desativar a visibilidade para o usuário (certos campos são preenchidos automaticamente e podem ficar transparentes na visão do usuário).

Para cada campo, é necessário preencher a identificação do campo, o rótulo (ou label) e se desejável, um placeholder para o valor, uma descrição, para orientar o usuário e o tipo de dado de entrada.

### Tipos de Campos de Formulário

Os tipos de campo definiem qual será a entrada e podem ser:

  - **Texto**: Texto curto, com opção de validação usando RegEx
  - **Número**: Valor numérico, com opções de valor mínimo e máximo
  - **Email**: Texto no formato de email
  - **Senha**: Entrada de senha, com círculos no lugar dos caracteres, para segurança
  - **Textarea**: Texto longo
  - **Checkbox**: Lista de opções com seleção múltipla
  - **Radio**: Lista de opções com seleção única
  - **Combobox**: Escolha de um item de uma lista predefinida
  - **Multi Combobox**: Escolha de um ou mais itens de uma lista predefinida
  - **Data**: Seleção de data
  - **Arquivo**: Envio de um arquivo
  - **Requisição Web**: Preenchido por respostas de requisições Web, como Webhooks ou callbacks.
  - **Hora**: Envio de um horário
  - **Seção**: 

<div align="center">
  <img width="800" alt="print13-campos-formulario" src="https://github.com/user-attachments/assets/0b393014-5a92-453e-9ade-568bb09ea786" />
</div>

<br>

Para este formulário, serão necessários dois campos de data, para o início e o fim das férias:
<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/4318f681-1a15-4b60-82e4-e92acebe600e" height="300"/>
  <img alt="image" src="https://github.com/user-attachments/assets/45a1571f-e20f-49f1-b4b5-d1573e23f4b2" height="300"/>
</p>

<br>

Para ver um preview, clique no ícone de olho no canto superior direito da tela:

<div align="center">
  <img width="535" alt="image" src="https://github.com/user-attachments/assets/d50383aa-ab42-4038-9ef8-ae53a418e27b" />
</div>

<br>

O preview deve ficar assim:

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/7a5ac216-bfde-46c7-bbb5-865f4ca01f3b" />
</div>

<br>

Para voltar a editar, clique no ícone de lápis.

<div align="center">
  <img width="498" alt="image" src="https://github.com/user-attachments/assets/f85fadf9-51a7-4c43-a931-71669dea3220" />
</div>

<br>

Se estiver tudo ok, clique em "Salvar nova versão" e depois "Publicar".

Voltando para tela do formulário a listagem deve exibir um rascunho publicado na listagem:

<div align="center">
  <img width="600" alt="print15-lista-rascunhos" src="https://github.com/user-attachments/assets/022ecce2-6695-4c7c-92b5-e66e2fe6c3e4" />
</div>

<br>

### Crie um formulário de interação

Para que o RH possa aprovar ou recusar a solicitação de férias, é necessário que ocorra uma interação do departamento com o fluxo. Para isso, criaremos um formulário de **Interação**, com:

 - **Nome**: Aprovação do RH
 - **Ativo**: Check
 - **Tipo**: Interação
 - **Domínio**: aprovacao-rh-demo
 - **Descrição**: Aprovação de férias do colaborador

Salve as Alterações:

<div align="center">
  <img width="1080" alt="image" src="https://github.com/user-attachments/assets/54fad0e8-13f3-43e6-a422-53b969b23913" />
</div>

Em seguida, crie um rascunho e adicione o campo com as seguintes propriedades:
  - *Identificação*: aprovado
  - *Label*: Aprovar Férias?
  - *Descrição*: Vazia (é opcional e aqui não há necessidade)
  - *Tipo*: Radio
  - *Opções*:
    - Sim: *Label*: Sim, *Valor*: aprovado
    - Não: *label*: Não, *Valor*: reprovado

<div align="center">
  <img width="1080" alt="image" src="https://github.com/user-attachments/assets/5689d6b9-09ee-4812-b5c5-f68e5f8b3afa" />
</div>

<br>

O preview deve ficar assim:

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/f9754237-39f9-453f-b2b5-73ffbe3cf07c" />
</div>

<br>

Clique em "Salvar Alterações" e Publicar. Depois disso, as abas da página do projeto devem estar assim:

<p align="center">
  <img height="150" alt="print16-aba-fluxos" src="https://github.com/user-attachments/assets/a94b366e-45d4-40cd-9258-091533b4cec9" />
  <img height="150" alt="image" src="https://github.com/user-attachments/assets/2d8c14be-9578-4006-a613-f0953f766da7" />
</p>

Agora, usando os dados dos formulários, podemos montar o fluxo.

## Montando o fluxo

Para montar o fluxo, volte para a página do fluxo criado anteriormente e clique em "Criar fluxo":

<div align="center">
  <img src="https://github.com/user-attachments/assets/0c12a50a-50b9-45a8-8d97-b11c172b061f" alt="print8-fluxo-criado" width=400"/>

</div>

<br>

Na tela de edição do fluxo, é possível observar o bloco de "**Início**". Ele é um bloco padrão que não pode ser retirado do processo, pois ele representa a criação do ticket. Após o início (envio do formulário preenchido pelo colaborador), é necessário que o departamento de RH interaja. Para isso, devemos clicar e arrastar o bloco de "**Interação**" para o fluxo:

<div align="center">
  <img width="800" alt="print18-selecionar-interacao" src="https://github.com/user-attachments/assets/35ec2fb9-1513-4832-aad5-c5491a43a225" />
</div>

<br>

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/ee9c94f3-4db4-40ef-9172-4859e48a996c" />
</div>

<br>

Observe que no canto superior direito do bloco de Interação há um ícone de exclamação vermelho. Ele indica que o bloco tem um problema de configuração. Esses problemas serão resolvidos a seguir.

Clique no círculo ao lado do bloco de **Início** e conecte-o ao círculo ao lado esquerdo do bloco de **Interação**:

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/c8a1e0ca-e489-4b3a-8687-5d482a878eb8" />
</div>

<br>

A maioria dos blocos têm a entrada de dados do lado esquerdo e a saída do lado direito. Nos casos específicos existe uma orientação do que cada círculo significa.

Agora, clique no bloco. O botão vermelho apaga o bloco e o outro permite configurá-lo. É o que precisamos no momento, então clique nele:
<div align="center">
  <img width="300" alt="print19-botoes-bloco" src="https://github.com/user-attachments/assets/7df93afb-2c90-4066-aabf-c92eb5d8b3d3" />
</div>

<br>

Na aba de configuração, vamos inserir valores de configuração:

  - *Nome*: Aprovação do RH
  - *Formulário*: O formulário de interação crido, "**Aprovação do RH**"
  - *Unidade de tempo*: Dias
  - *Destinatário*: Quem recebe a resposta, usado no próximo bloco. No nosso caso, **Solicitante**.
  - *Esperar por*: Nos casos de mais de um usuário destinados a responder o formulário de interação, é possível exigir que todos respondam, pelo menos 1 ou um número customizado de respostas antes que o fluxo siga para o próximo bloco.

<div align="center">
<img width="350"alt="image" src="https://github.com/user-attachments/assets/03506c00-261c-4874-8a98-a6ae29cf9e16" />
</div>

<br>

O botão "**Adicionar Condição**" permite adicionar condições com base em campos do formulário, mas não será usado neste exemplo.

Clique em "**Salvar**". Você pode observar que, se seguiu os passos corretamente, o ícone de exclamação no bloco sumiu, pois está configurado corretamente.

Salve e publique o fluxo, assim como fizemos com os formulários. Com o fluxo publicado, já é possível testar a primeira versão do fluxo.

## Testando o primeiro fluxo

Para acessar a abertura de tickets, vá para o dashboard:

<div align="center">
  <img width="300" alt="print21-voltar-para-dashboard" src="https://github.com/user-attachments/assets/b5a4e1d9-69ac-4f87-af18-423261a5dd7d" />
</div>

<br>

Clique em "**Novo Ticket**:

<div align="center">
<img width="750" alt="print22-clicar-novo-ticket" src="https://github.com/user-attachments/assets/0384a8ed-42ac-488c-a52c-9cf94a1cdc19" />
</div>

<br>

Nesta tela, é possível observar os nomes das equipes. Os formulários de abertura de tickets ficam na página das equipes colocadas comos responsáveis de cada formulário. No exemplo, foi usada a equipe de DevOps. Você deve procurar qual esquipe é responsável pelo seu formulário. Se necessário, volte à tela de edição do formulário de criação:

<div align="center">
<img width="750" alt="image" src="https://github.com/user-attachments/assets/6113732a-3277-4583-baf2-a1b4be83e432" />
</div>

<br>

Agora ache e clique no formulário "**Meu Primeiro Formulário**", ou o nome que colocou no formulário de inscrição:

<div align="center">
<img width="750" alt="image" src="https://github.com/user-attachments/assets/86c38ea8-3b70-4bd2-9f2d-34370fe81d2b" />
</div>

<br>

Preencha o formulário com as informações e clique em "**Enviar**":

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f9df27a6-220b-47d0-9e27-a288edf51314" />
</div>

<br>

Ao enviar, somos redirecionados para a tela do ticket criado, em que é possível visualizar as informações e andamento do fluxo, através da timeline:

<div align="center">
<img width="1080" alt="image" src="https://github.com/user-attachments/assets/f1326abd-bfb2-48ad-bb3b-c5fe1c8c57d3" />
</div>

<br>

Note que na timeline, o fluxo está aguardando a Aprovação do RH. Em um fluxo real, apenas o setor de RH seria capaz de responder esta etapa. No nosso exemplo, iremos clicar em "**Responder**" para preencher o formulário de interação que criamos.

<div align="center">
  <img width="1080" alt="image" src="https://github.com/user-attachments/assets/cd5ace21-7e68-4616-bc31-2ac1773f5673" />
</div>

<br>

Escolha se aprovará ou não a solicitação e envie. Agora, é possível observar que o fluxo não solicita mais a interação, e no lugar há a resposta que escolhemos:

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/0524e48c-9e2c-4b1d-90c6-5f4d42667d3a" />
</div>

<br>

Também é possível visualizar a data e hora da resposta.

Assim, finalizamos o fluxo, que funcionou como esperado. Porém, o status do continua como "**Em andamento**": 

<div align="center">
<img width="1080" alt="image" src="https://github.com/user-attachments/assets/54a7e1c6-e035-485d-ac84-1936fc12f950" />
</div>

<br>

De fato, o fluxo criado não contempla alteração de status. Esta tópico será abordado no **[próximo capítulo](https://github.com/tech4humans-brasil/streamline/wiki/Incrementando-seu-Workflow)**.