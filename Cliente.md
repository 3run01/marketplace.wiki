Crie um novo cliente e guarde o identificador retornado para que você possa executar cobranças recorrentes, vincular cartões de crédito a carteira do cliente, utilizar conta de pagamento em nome do cliente, realizar criação de faturas e pagamentos do tipo boletos.

Para criar um cliente você ter pelo menos uma dentre as informação a seguir: nome, sobrenome, cpf/cnpj, email. Outras informações podem ser enviado na criação de um cliente, conforme documentação de referência.


`POST /v1/marketplaces/{marketplace_id}/buyers`

`{`
    `"first_name": "Fabiano",`
    `"last_name": "Cruz",`
    `"taxpayer_id": "63488360024",`
    `"description": "Customer for jack@example.com",`
    `"email": "fabiano@example.com",`
    `"metadata": `
        `"twitter.id": "1234987650",`
        `"facebook.user_id": "0192837465",`
        `"my-own-customer-id": "12345"`
    `}`
`}`

