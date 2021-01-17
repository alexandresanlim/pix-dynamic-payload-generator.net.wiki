# QR Code dinâmico, testes

Este projeto possui [testes](https://github.com/alexandresanlim/pix-dynamic-payload-generator.net/tree/master/pix-dynamic-payload-generator.net-test) onde poderão ser usados para fazer os requests conforme sua necessidade, siga estes passos para isso:

1 - Incluir o certificado disponibilizado pelo seu PSP na raiz do projeto, nas propriedades do mesmo marcar o "Copy to output directory" como "Copy always".

2 - Em [TestBase](https://github.com/alexandresanlim/pix-dynamic-payload-generator.net/blob/master/pix-dynamic-payload-generator.net-test/Base/UnitTestBase.cs) inicie seus dados de autenticação:

```csharp
new StartConfig(
                _baseUrl: "https://api-pix.seupsp.com.br",
                _clientId: "Client_Id_",
                _clientSecret: "Client_Secret_",
                _certificate: new System.Security.Cryptography.X509Certificates.X509Certificate2(@".\certificado.p12")
                );
```
Use conforme sua necessidade.

Você poderá usar [este site](https://pix.nascent.com.br/tools/pix-qr-decoder/) para validar e visualizar os QrCodes gerados