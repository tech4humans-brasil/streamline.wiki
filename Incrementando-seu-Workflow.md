***Streamline Wiki***

#Incrementando seu Workflow

Após criar seu primeiro fluxo, você notou que, mesmo com o fluxo finalizado, o status continuou em andamento. Além disso, a interação foi simples, com apenas formulários sendo respondidos. 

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


