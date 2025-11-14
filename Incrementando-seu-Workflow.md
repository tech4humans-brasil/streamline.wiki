***Streamline Wiki***

#Incrementando seu Workflow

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

Os status são uma ferramenta muito útil para acompanhar o andamento dos processos dentro da plataforma, mas em muitas situações, os envolvidos devem ser notificados de outras maneiras. Por isso, enviar emails em certos passos pode ser uma ótima adição ao fluxo.

