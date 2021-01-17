# QR Code estático x QR Code dinâmico

## QR Code Dinâmico

Ideal para sistemas ERP e ou onde necessita do acompanhamento do status de cada cobrança, vinculo com pedidos, inclusão de multas, juros e outros. 
Carrega as características de uma fatura de cobrança.

#### ✅ Pontos fortes:
- É possível recuperar informações do status de pagamento
- É possível usar todos os end points da [api oficial do pix](https://bacen.github.io/pix-api/#/Pix/get_pix) disponibilizadas pelo seu PSP

#### ❌ Pontos fracos:
- Requer um PSP
- Necessita de autenticação
- Necessita de conexão com a internet

#### ⚠ Importante!
- Não é possível pagar cobranças geradas em ambiente de homologação/desenvolvimento.

## QR Code Estático
Ideal para cobranças simples, sem a necessidade do acompanhamento de status ou outros tipos de registros.
Carrega as característica da maquininha de cartão.

#### ✅ Pontos fortes:
- Não necessita de conexão com a internet
- Não necessita de autenticação
- Não requer um PSP

#### ❌ Pontos fracos:
- Não é possível recuperar informações do status de pagamento
- Não é possível usar quaisquer endpoints da [api oficial do pix](https://bacen.github.io/pix-api/#/Pix/get_pix)

#### ⚠ Importante!
- Não é possível pagar para si mesmo usando a mesma Chave x PSP, ex: gerar um QrCode para uma chave na Nubank e tentar pagar com a própria conta da Nubank.

## Saiba como gerar [aqui](https://github.com/alexandresanlim/pix-payload-generator.net)
