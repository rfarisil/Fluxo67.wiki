
![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217050140-21f92826-3ebc-4b1c-8bd0-d3272a57c511.png)

## 1.2 Escolher Serviço

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":67*

## 1.3 Deseja Realizar Orçamento Estimado?

*Após selecionar o tipo de atividade, terá um radio buton para escolher entre os tipos de orçamentos. Caso o projetista escolha Orçamento Estimado, será redirecionado a outro site [A DEFINIR]*

## 1.4 Escolher Entre Ligação Nova ou Conexão

*Iremos consultar o endpoint:*
*(/api/criarprojeto/consultartipodemedicao?codigoPadrao={codigoPadrao}&tensaoMedicao={tensaoMedicao}&capacidadeTransformacao={capacidadeTransformacao})*

![image](https://user-images.githubusercontent.com/124386955/235940297-158a39ac-30e5-42d3-a47e-c4a2e3258015.png)

*Na sequência iremos consultar o numero de instalação no endpoint (/api/instalacao/numero/{numeroInstalacao}):*

![image](https://user-images.githubusercontent.com/124386955/235940392-d1d11502-81c8-4b2a-9d6b-b2fea7f00c83.png)

*Também o número prévio da atividade da atividade no endpoint (/api/criarprojeto/consultardadosprojetoprevio?numeroAtividadeProjetoPrevio={numeroAtividadeProjetoPrevio}):*

![image](https://user-images.githubusercontent.com/124386955/235940516-aa0520ea-368e-48fc-b3df-9e019fc96fa7.png)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://user-images.githubusercontent.com/124386955/235940639-b2a3b8c5-8e7c-4c3d-bb3c-0c7d04c01dbe.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/235940731-9361d508-cb9c-4018-9340-5278e9591407.png)

## 1.5 Necessária Aprovação Prévia de Projeto?

*Nesta etapa de aprovação prévia de projeto, após passar pelo cadastro reduzido e anexos, será iniciado um protocolo, número de atividade e nota de serviço*

## 1.6 Informar Dados da Instalação

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://user-images.githubusercontent.com/124386955/235941309-c4349a18-ced9-490a-997e-5becf7222b05.png)

*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})*

![image](https://user-images.githubusercontent.com/124386955/235983098-12b1d378-29e0-4c3f-b721-620573062d3b.png)

*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})

![image](https://user-images.githubusercontent.com/124386955/235983173-edf344d2-68f3-4935-96b9-bc7b1701292c.png)


*1.6 Iremos adicionar os dados de instalação ao json de validação de projeto*
*1.7 Iremos adicionar os dados do cliente ao json de validação de projeto*
*1.8  Iremos adicionar os dados ddo Anexo VII ao json de validação de projeto*
*1.9 Iremos adicionar os dados de instalação ao json de validação de projeto*
*1.10 Iremos adicionar os dados de geração ao json de validação de projeto*
*1.11 Iremos adicionar os dados do beneficiario ao json de validação de projeto*

## 1.12 Confirmar Envio do Pedido

*Nesse momento será apresentado a tela para confirmação do pedido que irá realizar posts nos endpoints: (/api/criarProjeto/validarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/235983880-a42b3fb4-44d5-45e0-a705-9a2d2ff91788.png)

*Depois iremos bater no endpoint (/api/criarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/235984852-8f5723b4-5141-47de-a936-9d115b2b4d1b.png)


## 1.13 Anexar Arquivos

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*

![image](https://user-images.githubusercontent.com/124386955/235984999-3fb81715-a38b-4a7b-8788-410b89b36e9e.png)

![image](https://user-images.githubusercontent.com/124386955/235985031-2c6dddeb-373d-41c1-8660-655ad04b3d19.png)


![image](https://user-images.githubusercontent.com/124386955/235985063-1e80adb8-27a1-4b79-9882-cadfb50fd812.png)

![image](https://user-images.githubusercontent.com/124386955/235985100-95e39a26-945d-4c51-9f30-dfdcc7fd2736.png)

![image](https://user-images.githubusercontent.com/124386955/235985130-0d662db6-82cf-4a83-a747-ab6fc9493159.png)















🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F67%20%2D%20Liga%C3%A7%C3%A3o%20Nova%20ou%20Conex%C3%A3o%2C%20GD%20MT&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c52520%2520acl%26viewid%3D2f393e46%252dbc93%252d424d%252d81ed%252da26e5ea5fd2cd81ed%252da26e5ea5fd2c)
