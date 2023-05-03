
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

![image](https://user-images.githubusercontent.com/124386955/235985266-29c9237f-f0b4-4433-912f-8cc54d11a6c4.png)

![image](https://user-images.githubusercontent.com/124386955/235985300-b7345102-babe-46d9-96a8-7f4c637110df.png)

![image](https://user-images.githubusercontent.com/124386955/235985323-595bfcff-0a1e-41b5-af2f-9a51c36c1d31.png)

![image](https://user-images.githubusercontent.com/124386955/235985360-21b24266-ee2b-43c9-95ed-5616d352d543.png)

![image](https://user-images.githubusercontent.com/124386955/235985400-52d0c4bb-7028-4a04-a16d-a90a469ae19b.png)

![image](https://user-images.githubusercontent.com/124386955/235985432-d77f3eef-ddc8-4d2c-acc4-94f5fff57ef2.png)

![image](https://user-images.githubusercontent.com/124386955/235985475-06d3541d-733e-48e7-abef-94a1019e6cb6.png)

![image](https://user-images.githubusercontent.com/124386955/235985507-144ac366-614e-4fea-99d5-bd800c45d057.png)

![image](https://user-images.githubusercontent.com/124386955/235985534-285724b3-ad6e-496e-9c88-55dd22bbfe1d.png)

![image](https://user-images.githubusercontent.com/124386955/235985553-b436d470-1f1c-4352-a7fd-c39b5bc78690.png)

![image](https://user-images.githubusercontent.com/124386955/235985578-a247059a-365b-45a6-a59f-180536ce4960.png)

![image](https://user-images.githubusercontent.com/124386955/235985616-9880cc1b-2fcf-46b7-82d4-c8886c0358f0.png)

![image](https://user-images.githubusercontent.com/124386955/235985655-7ab01580-01ad-4157-9388-1e0f5f7d34e2.png)

![image](https://user-images.githubusercontent.com/124386955/235985694-c4a2edec-dd83-4b7a-b8c5-e470d21170c0.png)

![image](https://user-images.githubusercontent.com/124386955/235985732-ed6a7709-c094-4579-9572-27ec53a93d0c.png)

![image](https://user-images.githubusercontent.com/124386955/235985748-77a47f7f-247a-43c4-a0bc-b4d83abb4fe1.png)

![image](https://user-images.githubusercontent.com/124386955/235985772-934a362a-0fee-4233-997b-fd0a22da29b6.png)

![image](https://user-images.githubusercontent.com/124386955/235985796-8451bd8e-f17a-49f5-a57d-cb03c9890dd4.png)

![image](https://user-images.githubusercontent.com/124386955/235985831-9b865060-5367-441f-af92-3d8e3bfff923.png)

![image](https://user-images.githubusercontent.com/124386955/235985857-b0e99884-4711-4bdb-90ca-e7109ea46a4a.png)

![image](https://user-images.githubusercontent.com/124386955/235985882-7f91dba1-3f79-44fc-9265-c43f0e0a10f3.png)

![image](https://user-images.githubusercontent.com/124386955/235985911-ea4d8dea-ff5b-4f71-8f13-973bb34ff882.png)

![image](https://user-images.githubusercontent.com/124386955/235985938-327830da-9115-42f7-b630-aeca4fe4d1b5.png)

![image](https://user-images.githubusercontent.com/124386955/235985957-d23eec60-054c-495e-b622-6f10210f8d7d.png)

![image](https://user-images.githubusercontent.com/124386955/235985993-bdff08d8-68db-45c4-af17-1cf0da2786ad.png)

![image](https://user-images.githubusercontent.com/124386955/235986027-43057001-7789-494b-bb9c-ad8f6566deda.png)

![image](https://user-images.githubusercontent.com/124386955/235986064-464ab5f5-aad8-4039-8ab7-f5c1c1437c8e.png)

![image](https://user-images.githubusercontent.com/124386955/235986086-75836264-0bcb-4941-ae79-63b325bc6ec6.png)

![image](https://user-images.githubusercontent.com/124386955/235986112-76caf752-ed0c-4e2f-a802-40a564bf8d4f.png)

![image](https://user-images.githubusercontent.com/124386955/235986139-7b0ff821-c6a4-4137-bcee-69001023c4fb.png)

![image](https://user-images.githubusercontent.com/124386955/235986168-ef3e10f5-8ec6-4f0d-8f3b-f11cfdda7c90.png)

![image](https://user-images.githubusercontent.com/124386955/235986193-6dac90f5-4954-4822-b654-0a4cf0e94537.png)


*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*

![image](https://user-images.githubusercontent.com/124386955/235986266-9f5fbb8f-fc52-4b30-95ae-1c2a9a7f5127.png)
















🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F67%20%2D%20Liga%C3%A7%C3%A3o%20Nova%20ou%20Conex%C3%A3o%2C%20GD%20MT&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c52520%2520acl%26viewid%3D2f393e46%252dbc93%252d424d%252d81ed%252da26e5ea5fd2cd81ed%252da26e5ea5fd2c)
