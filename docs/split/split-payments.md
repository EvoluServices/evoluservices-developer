---
sidebar_position: 1
---

# Split de Pagamentos

O split divide o valor de uma venda entre o estabelecimento e um ou mais beneficiários (fornecedores). Ele pode ser usado tanto na [Transação Remota](../remote-transaction/create-remote-transaction/how-to-create-remote-transaction.md) quanto no [Link de Pagamento](../payment-link/references/create-order.md).

## Como integrar

1. **Cadastro:** a EvoluServices cadastra o beneficiário e o vincula ao estabelecimento, por meio de formulário.
2. **Código:** consulte os beneficiários do estabelecimento e guarde o `code` de cada um.
3. **Envio:** inclua o split na criação da transação remota ou do link de pagamento.
4. **Retorno:** acompanhe os valores destinados aos beneficiários pela lista `splits`.

## Consultar o código do beneficiário

`GET /remote/merchants/{merchantCode}/recipients`

A resposta traz o nome, o documento e o `code` de cada beneficiário apto a receber splits. Se a lista vier vazia, ainda não há beneficiário cadastrado e vinculado ao estabelecimento.

Veja os detalhes em [Listar os beneficiários](../remote-transaction/list-beneficiary-split/list-beneficiary.md).

## Parâmetros do split

|Propriedade|Tipo|Obrigatório|Descrição|
|-----------|----|-----------|---------|
|`code`|Texto|Sim|Código do beneficiário.|
|`value`|Número|Sim|Valor do split destinado ao beneficiário.|
|`chargeFees`|Booleano|Não|Define se aplica taxas sobre o valor do split ou não. Considera como `true`, caso o campo não seja definido.|

:::danger atenção
O formato do campo `value` muda conforme a integração. Na Transação Remota, ele é decimal. No Link de Pagamento, é um número inteiro, em centavos.
:::

|           |Transação Remota|Link de Pagamento|
|-----------|----------------|-----------------|
|Campo|`transaction.splits`|`order.splits`|
|Formato do `value`|Decimal, com 2 casas|Inteiro, em centavos|
|Exemplo para R$ 96,00|`"96.00"`|`"9600"`|

### Exemplo na Transação Remota

Trecho da requisição, apenas com os campos ligados ao split:

```json
{
  "transaction": {
    "value": "200.00",
    "splits": [
      {
        "code": "<code>",
        "value": "96.00",
        "chargeFees": true
      }
    ]
  }
}
```

### Exemplo no Link de Pagamento

Trecho da requisição, apenas com os campos ligados ao split:

```json
{
  "order": {
    "amount": "20000",
    "maxInstallments": "2",
    "splits": [
      {
        "code": "<code>",
        "value": "9600",
        "chargeFees": true
      }
    ]
  }
}
```

:::info informações
No Link de Pagamento, o campo `maxInstallments` é obrigatório. O campo `minInstallments` é opcional e, se não for enviado, será considerado como `1`.
:::

## Acompanhar os splits

Os valores destinados aos beneficiários vêm na lista `splits`, separada da lista `payments`, que traz os pagamentos do estabelecimento. Cada item informa valor, número, data prevista de pagamento, status, nome e documento do beneficiário.

A lista está disponível no [callback da transação](../remote-transaction/transaction-notification/callback.md) e na [consulta do link de pagamento](../payment-link/references/consult-order.md).

## Erros

Erros relacionados ao split na criação da Transação Remota:

|Mensagem|Descrição|
|--------|---------|
|`SPLIT_SUM_GREATER_THAN_TRANSACTION_VALUE`|A soma dos valores do split ultrapassa o valor total a receber.|
|`SUPPLIER_NOT_FOUND`|O código informado não corresponde a um beneficiário existente.|
|`SUPPLIER_INVALID`|O beneficiário informado não está conectado ao estabelecimento.|

:::info informações
O limite para a soma dos splits é o valor que o estabelecimento tem a receber, e não o valor bruto da venda. Esse valor depende da taxa da bandeira utilizada.
:::

## Perguntas frequentes

### Como cadastrar um fornecedor?

Preencha o formulário de cadastro da marca do estabelecimento:

- [Saúde Service](https://app.pipefy.com/public/form/uZJExmpK/?split_de_pagamento=Manual)
- [EVO Pagamentos](https://app.pipefy.com/public/form/8LjYQXxy)

### Quanto custa o serviço de split?

É cobrado um percentual sobre o total repassado em splits no mês, conforme a contratação.

### Existe mensalidade ou tarifa por split?

Não. A taxa do serviço só é cobrada no mês em que houver split.

### Como a taxa do serviço de split é cobrada?

Por retenção, até o 5º dia útil do mês seguinte. O valor aparece no histórico de retenções do estabelecimento como "cobrança de split".

### É possível dividir a taxa do serviço de split com o beneficiário?

Não. Essa taxa é somente do estabelecimento. Apenas a taxa da transação pode ser dividida.

### Quando o beneficiário recebe?

No mesmo plano do estabelecimento. Se o estabelecimento recebe à vista, o beneficiário também recebe à vista. Se recebe parcelado, o beneficiário também recebe parcelado.

### O beneficiário consegue antecipar os recebíveis do split?

Sim. O beneficiário pode fazer a antecipação no próprio portal (Saúde Service, EVO Pagamentos ou Finpet). Além disso, quando o estabelecimento antecipa uma parcela, os splits dela são antecipados junto.

### O callback traz o valor líquido de cada parcela?

Sim. A lista `payments` traz o valor líquido e a data prevista de cada parcela do estabelecimento.
