***Streamline Wiki***

# Incrementando seu Workflow

Após **[criar seu primeiro fluxo](https://github.com/tech4humans-brasil/streamline/wiki/Criando-seu-Primeiro-Workflow)**, você notou que, mesmo com o fluxo finalizado, o status continuou **Em andamento**. Além disso, a interação foi simples, com apenas formulários sendo respondidos. 

Nesse capítulo você aprende como adicionar **Status**, envio de e-mails usando **Templates de e-mail** e **Integrações** usando **APIs**.

## Crie um novo Status

Primeiro, acesse seu projeto e entre na aba de Status:

<div align="center">
  <img width="1080" alt="image" src="https://github.com/user-attachments/assets/bf0510f0-6104-43c5-93a7-b8bd612cd411" />
</div>

<br>

Clique no botão de "+" e preencha com as informações:
 - **Nome**: Aprovado
 - **Tipo**: Concluído

<div align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/0f7efb7b-96ac-4aaa-95ef-8a76e1aa1937" />
</div>

<br>

Salve e repita o processo para outro status:
 - **Nome**: Reprovado
 - **Tipo**: Cancelado

<div align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/d7d8a64d-6e32-452b-b6fb-e2200742b297" />
</div>

<br>

Assim, teremos os dois status necessários para incrementar o fluxo de solicitação de férias criado no capítulo anterior:

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/25d780a4-f4d7-4eb5-b0f4-ad6f8a0f166a" />
</div>

<br>

Para aplicar os status no fluxo, entre na aba de **Fluxos**, clique no botão de lápis para editar o fluxo e novamente na versão atual:

<div align="center">
  <img width="400" alt="print27-editar-fluxo" src="https://github.com/user-attachments/assets/f2d8c16e-7dc8-4fcb-b020-35d0c7208556" />
</div>

<br>

Com a tela de edição de fluxo aberta, clique novamente no botão de lápis para editar:

<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/1ee0344e-1af7-4d02-bd5e-8d5b7ead738d" />
</div>

<br>

Escolha o bloco de "**Alterar Status**" e arraste 2 deles para o fluxo:

<div align="center">
  <img width="800" alt="print28-arrastar-bloco-status" src="https://github.com/user-attachments/assets/6a0e7af3-ebae-4422-9cd8-010092d4ee1a" />
</div>

<br>

Primeiro, vamos configurar o bloco de status **Aprovado**. Em cada bloco, clique no botão de configuração e preencha:
 - Primeiro Bloco:
   - **Nome**: Aprovado pelo RH
   - **Status**: Aprovado
   - **Visível**: Check

- Segundo Bloco:
   - **Nome**: Reprovado pelo RH
   - **Status**: Reprovado
   - **Visível**: Check

Não se esqueça de salvar cada bloco.

<p align="center">
  <img height="400" alt="image" src="https://github.com/user-attachments/assets/c82b5cb7-c49b-4915-a6d7-f8c9bf839f6c" />
  <img height="400" alt="image" src="https://github.com/user-attachments/assets/25d98513-8eb5-4fa7-b715-483779cfdcc9" />
</p>

Para configurar a ativação de cada status , é possível adicionar condições ao bloco de interação. Para isso, clique no botão de configuração do bloco de interação e em seguida, em **Adicionar Condição**:

<div align="center">
  <img height="400" alt="print29-adicionar-condicao" src="https://github.com/user-attachments/assets/51d8bbf5-7b90-465c-935c-a8d5392e0b17" />  
</div>

<br>

Preencha os campos:
   - **Campo**: Aprovar Férias?
   - **Operador**: Igual
   - **Valor**: Sim

<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/08322504-fe0d-4ce2-b5b7-909ae71e194a" />
</div>

<br>

Observe que os campos disponíveis são os do formulário de interação criado no capítulo anterior. Agora, o bloco de interação tem um novo conector na parte inferior. Esse conector representa um fluxo alternativo, para quando a condição criada for false:

<div align="center">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/b530a03f-a6a9-47a8-b4c2-5445393801d2" />
</div>

<br>

Com as alterações feitas corretamente, é possível conectar o bloco de interação aos blocos de status, seguindo a lógica de condição verdadeira para "**Aprovado**" e falsa para "**Reprovado**":

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/19f293a7-d588-4753-8c2e-16569aa445cb" />
</div>

<br>

Salve e publique novamente. Uma nova versão do fluxo será criada:

<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/2139e6fe-67b3-46ec-99b6-8f08e1a5dc72" />
</div>

<br>

Para testar a nova versão do fluxo, repita os passos de teste do capítulo anterior e verifique se os status foram aplicados corretamente:

<p align="center">
<img height="200" alt="image" src="https://github.com/user-attachments/assets/fa4acea9-3832-481e-a1f5-1a59e1adce9c" />
<img height="200" alt="image" src="https://github.com/user-attachments/assets/c986eeb5-3960-4470-b4df-9cfcc7421392" />
</p>

<br>

É possível verificar o status pela timeline ou pela seção de informações do fluxo. Eles também são visíveis na listagem de tickets no Dashboard.

Os status são uma ferramenta muito útil para acompanhar o andamento dos processos dentro da plataforma, mas em muitas situações, os envolvidos devem ser notificados de outras maneiras. Por isso, enviar e-mails em certos passos pode ser uma ótima adição ao fluxo.

## Crie um Template de E-mail

No contexto do exemplo de fluxo, imagine que seja necessário avisar a contabilidade através de um e-mail quando uma solicitação de férias for aprovada. O streamline tem a opção de criar um template de e-mail, que será usado dentro do fluxo para atender essa necessidade.

Para criar, vá a tela inicial do projeto, clique na aba template de e-mail e no botão de "+":

<div align="center">
<img width="800" alt="print30-aba-email-template" src="https://github.com/user-attachments/assets/44314897-76b0-4d47-b258-4016ddf40438" />
</div>

<br>

A página de edição template será aberta:

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/09034343-9a47-4596-80d3-9a7c5058b88f" />
</div>

<br>

É possível observar os seguintes itens:
 - **Domínio**: Identificador do template de e-mail.
 - **Assunto**: É o assunto do e-mail. Aceita Smart Values
 - **Layout**: Campo de edição do corpo do template. No menu  do lado direito é possível adicionar elementos, criar camadas e classes.

Para nosso exemplo iremos preencher o domínio com **ferias-contabilidade**. Para o assunto, é interessante colocar o nome do colaborador solicitante. Podemos obter essa informação através dos Smart Values, que vão mudar de acordo com cada ticket aberto. Para acessar a lista de Smart Values, clique no botão de interrogação ao lado do botão de "**Salvar Alterações**":

<div align="center">
<img width="800" alt="print31-acessar-smart-values" src="https://github.com/user-attachments/assets/f4c985ec-c136-470b-a0da-4d08bd5f77c3" />
</div>

<br>

Será aberto um guia para os Smart Values e uma lista de campos disponíveis. Encontre o campo de nome de usuário e copie o valor:

<div align="center">
<img width="400" alt="print32-copiar-smart-values" src="https://github.com/user-attachments/assets/0b0af035-4443-49bc-afeb-ef0ef3014f32" />
</div>

<br>

Com o Smart Value copiado, feche a aba de Smart Values e preencha o assunto com **Férias Colaborador | ${{*activity.#users.name*}}**.

Quando o fluxo enviar o e-mail, substituirá **${{activity.#users.name}}** pelo nome do solicitante do ticket.

<div align="center">
<img width="1080" alt="image" src="https://github.com/user-attachments/assets/83d09d09-6c0d-41e2-8d5f-08a87f42dc51" />
</div>

<br>

Do mesmo modo, podemos usar os Smart Values no **Layout**. Por simplicidade, iremos apenas adicionar um texto dizendo as datas de início e fim das férias.

Quando os valores são customizados, como por exemplo os campos dos formulários, utilizamos os identificadores criados em tais campos. No formulário de criação adicionamos **startdate** e **enddate**.

Clique no ícone de "+" e arraste o bloco de "**Text**" para o corpo:

<div align="center">
<img width="800" alt="print33-adicionar-texto" src="https://github.com/user-attachments/assets/0e2871dd-eae3-47f1-83d1-b39f24fa6df5" />
</div>

<br>

No bloco de texto, escreva "Data das férias é de ${{actvity.startdate}} até ${{activity.enddate}}":

<div align="center">
<img width="1080" alt="image" src="https://github.com/user-attachments/assets/f52c8ad2-6619-429c-95ce-dff80e1f86b7" />
</div>

<br>

Existem várias possibilidades de Smart Values, elementos de Layout e formatação. Explore essas possibilidades se desejar. Após ter o Layout finalizado, clique em "**Salvar Alterações**". Volte à tela inicial do projeto e confira se o template está listado:

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/fa81fad0-0f0f-4b49-8c1f-30902e8876f2" />
</div>

<br>

Agora, volte ao fluxo do projeto e altere a última versão (clique no ícone de lápis na aba de Fluxos, na tela de versões e na visualização do fluxo). Na tela de edição do fluxo, remova o conector entre o bloco de interação e o bloco de status Aprovado (clique na seta e no X):

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/f07bff97-ff6f-493f-b6c9-e7abd52b09e1" />
</div>

<br>

Adicione um bloco de enviar e-mail no lugar do conector removido:

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/0c46aa1e-ffe7-4515-97d9-8aac06e30cb3" />
</div>

<br>

Clique no botão de configuração e insira as seguintes informações:
 - **Nome**: Notificação à Contabilidade
 - **Email do remetente**: noreply@tech4h.com.br
 - **Destinatário**: Solocitante (apenas para simular o email da contabilidade).
 - **Template de Email**: ferias-contabilidade

<div align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/eefd1f62-97d6-46fe-a30d-9b778be5d1e9" />
</div>

<br>

Salve as configurações, verifique se o bloco de e-mail não tem o ícone de exclamação de erro, salve a nova versão e publique:

<div align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/6e0e2857-7713-4dd6-b32e-b6d88beeffea" />
</div>

<br>

Teste novamente o fluxo, aprovando as férias. A linha do tempo deve estar assim:

<div align="center">
<img width="821" height="511" alt="image" src="https://github.com/user-attachments/assets/7d9a7db7-f095-4000-a34c-a72e3d1fbb3f" />
</div>

<br>

Verifique se o e-mail chegou na sua caixa de entrada:

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/46321e67-8008-4b04-9523-2a0e7ba4bfad" />
</div>

<br>

Além do envio de e-mails, o streamline oferece suporte à integrações via API. Uma das possibilidades é o envio de mensagens no Discord, que será mostrado a seguir.

## Crie uma Integração

Parar criar uma integração com o Discord, é necessário criar um webhook, que será usado para enviar mensagens sobre as novas solicitações em um canal específico.

### Crie um Webhook

Usaremos o [Discohook](https://discohook.org/) para criar o payload da mensagem que queremos enviar.

Dentro do Discohook é possível visualizar como a mensagem será exibida no Discord. Na tela inicial, apague tudo que se encontra em **Webhook URL** e **Content** e clique no "**X**" do Embed 2:

<div align="center">
  <img width="1080" alt="print33-discohook" src="https://github.com/user-attachments/assets/306c8c38-022b-4503-aea5-027e195037a5" />
</div>

<br>

Dentro do Embed 1, com o qual trabalharemos, temos a seguinte visualização:

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/fa65cd66-f13a-48a0-bb35-a33cee038c2c" />
</div>

<br>

O objetivo é criar um título e descrição para o card que será publicado no Discord. Para isso, podemos usar os Smart Values, assim como foi feito no template do e-mail. Preencha, nos campos:

- **Title**: `Novo Pedido de Férias - ${{activity.#users.name}} - ${{activity.protocol}}`
- **Description**: `O colaborador ${{activity.#users.name}} pediu férias no período de ${{activity.startdate}} até ${{activity.enddate}}, acesse a plataforma do Streamline para interagir como ticket!`

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f6e552b4-8b22-45d0-8f06-2072e434857f" />
</div>

<br>

É possível observar do lado direito o preview da mensagem:

<div align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/4430a9ba-5b2f-412e-9e83-eaf1f4a64e1e" />
</div>

<br>

Não se preocupe, os Smart Values serão substituídos por valores reais durante a execução.

Clique no botão de **JSON Data Editor** (se não achar role um pouco a tela para baixo) e copie o conteúdo para pegar o payload em formato JSON da mensagem.

<div align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/68e913eb-0a5f-4451-8706-d334679a759d" />
</div>

<br>

Você também pode copiar do trecho abaixo:

```
json

{
  "content": null,
  "embeds": [
    {
      "title": "Novo Pedido de Férias - ${{activity.#users.name}} - ${{activity.protocol}}",
      "description": "O colaborador ${{activity.#users.name}} pediu férias no período de ${{activity.startdate}} até ${{activity.enddate}}, acesse a plataforma do Streamline para interagir como ticket!",
      "color": 5814768
    }
  ],
  "attachments": []
}
```

Este bloco é um payload JSON, que consiste em um objeto raiz encapsulado por chaves `{}`, em que cada elemtno é um par chave-valor. Neste exemplo, temos as seguintes chaves:

- **Content**: valor `null`, pois não há texto direto na mensagem
- **Embeds**: é uma lista de caixas de texto, como na imagem exemplo, em que temos somente um item, que possui **title**, **description** e **color**.
- **Attachments**: valor `[]`, pois não há arquivos anexados à mensagem, então a lista fica vazia.

Podemos manipular essses items livremente com o auxílio do Discohook. Foram nesses campos que inserimos os Smart Values que o Streamline substituirá por informações oriundas do ticket.

## Adicione a Integração ao Fluxo

De volta à edição de fluxo (*Projetos > Selecione o Projeto > Aba Fluxos > Editar > Editar Versão > Editar*), iremos adicionar o bloco de **Requisição Web**. Primeiro, apague a conexão entre o início do processo e o bloco de **Interação**:

<div align="center">
<img width="800" height="219" alt="image" src="https://github.com/user-attachments/assets/4b8683ba-9ac2-4896-a6c6-c1e1ac5727dd" />
</div>

<br>

Agora, adicione um bloco de **Requisição Web** no espaço que foi aberto:

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/67007593-9055-40ee-a0b9-022c94335874" />
</div>

<br>

Clique para configurar o bloco de requisição Web. Preencha os campos com:

-**Nome**: Webhook Discord
-**Assíncrono**: Desmarcado (Requisição síncrona aguarda a resposta para prosseguir, a assíncrona envia e não espera, deixando o processamento ocorrer em paralelo).
-**URL**: URL que vai receber a requisição, iremos obtê-la a seguir
-**Método**: POST
-**Corpo**: O payload criado anteriormente
-**Headers**: Se a requisição precisa de cabecalho, você adiciona os valores aqui
-**Alterar campos da atividade**: caso queira que a resposta da requisição preencha algum campo da atividade, configure aqui

<div align="center">
<img width="250" alt="image" src="https://github.com/user-attachments/assets/5954e406-0d7c-4c7b-8c32-0f6c12a1f7cd" />
</div>

<br>

## Obtenha a URL do payload

A URL é necessária para o bloco saber para quem enviar os dados. Em nosso caso, precisamos da URL do servidor em que queremos enviar as mensagens. Essa URL é disponibilizada pelo Discord com o nome de **Webhook**. Em qualquer servidor, você pode adquirir o **Webhook**:

- Vá às **Configurações de Usuário**:

<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/2b3d8822-bb85-41f9-9b9f-cccadbb79da3" />
</div>

<br>

- Entre em **Avançado** e habilite o **Modo desenvolvedor**:

<div align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/45689659-3570-4b36-85bb-9692a745c2aa" />
</div>

<br>

Isso habilita novas opções de configuração de servidores e canais.

Os Webhooks são para canais, ou seja, cada canal possui um ou mais deles. Para este exemplo, usaremos o servidor "**Monitoramento DevOps**:

<div align="center">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/abd07e43-8c50-4e3e-8eb2-35ad218ac157" />
</div>

<br>

Clique na engrenagem ao lado do nome do canal de texto e em integrações, chegando a essa tela:

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/0c32b605-d23d-4cc7-9a16-ffcb87a0955e" />
</div>

<br>

Clique em Webhooks e **Novo webhook**:

<div align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/ea3d5240-b4aa-4803-8faf-4ebe36ff51d8" />
</div>

<br>

Um novo hook será criado no final da lista, com o nome de **Captain Hook**. Clique nele para configurá-lo:

<div align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/d58b1a0b-48ce-4237-a039-1605ffd3b042" />
</div>

<br>

Troque o nome para **Hook Demo Férias** e copie o URL clicando no botão **Copiar URL webhook**.

Volte ao fluxo copie o link no fluxo e salve as configurações:

<div align="center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/3338cb89-5404-4e77-944d-2f8c0b5e444f" />
</div>

<br>

## Finalizando o Fluxo

O fluxo final deve ser algo parecido com isso:

<div align="center">
  <img width="1837" height="365" alt="image" src="https://github.com/user-attachments/assets/bc425179-5213-4ff2-be40-701e8f075fbe" />
</div>

<br>

Salve as alterações e publique. Teste novamente o fluxo. Ao criar o ticket, o canal que você criou o webhook deve ter recebido uma mensagem com os dados do ticket:

<div align="center">
  <img width="603" height="156" alt="image" src="https://github.com/user-attachments/assets/84a09547-289c-419b-9adb-579bf2510541" />
</div>

<br>

Com isso, finalizamos o tutorial básico de criação dos fluxos do Streamline. Para saber mais leia sobre todos os [Tipos Blocos](https://github.com/tech4humans-brasil/streamline/wiki/Guia-de-Blocos-de-Workflow) e [Smart Values](https://github.com/tech4humans-brasil/streamline/wiki/Usando-Smart-Values)