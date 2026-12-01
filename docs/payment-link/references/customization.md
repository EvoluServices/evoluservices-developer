---
sidebar_position: 7
description: Link customizado (CSS) e link em iframe
---
# Personalizar link de pagamento

O parceiro pode adaptar a página de pagamento do Link de Pagamento à sua identidade visual de duas formas, que podem ser usadas juntas:

- **Link customizado:** a página continua no endereço da EvoluServices, mas com cores, fontes e espaçamentos definidos por um arquivo CSS do parceiro.
- **Link em iframe:** o formulário de pagamento é exibido dentro de uma página do próprio parceiro.

As duas opções são configuradas no cadastro do parceiro. Para ativá-las, entre em contato com o time de Integrações da EvoluServices.

## Link customizado

### Como funciona

1. O parceiro cria um arquivo `.css` e o hospeda em um endereço HTTPS próprio.
2. O parceiro envia essa URL para a EvoluServices, que a cadastra uma única vez no cadastro do parceiro.
3. A partir daí, o arquivo é carregado **por cima** do estilo padrão em todos os links de pagamento do parceiro, para todos os estabelecimentos vinculados a ele.

Não é necessário enviar nenhum campo novo no `POST /api/orders`: o `payUrl` retornado já abre com o estilo do parceiro. Para alterar o visual depois, basta atualizar o arquivo no mesmo endereço.

:::tip Dica
O arquivo CSS precisa ser entregue com o cabeçalho `Content-Type: text/css`. Caso contrário, o navegador não aplica o estilo.
:::

### Exemplo

Para comparar, abra o mesmo tipo de link de pagamento no ambiente de testes com e sem o CSS customizado:

| | Link |
|---|---|
| Link padrão | [Abrir link padrão](https://sandbox.evoluservices.com/orders/00897626-2f7c-48fc-989f-3ce610c026fb) |
| Link customizado | [Abrir link customizado](https://sandbox.evoluservices.com/orders/302be511-ca09-4a5e-948a-93b08319e224) |

O link customizado usa este arquivo CSS de exemplo, com uma paleta fictícia em roxo:

[evoluservices.css](https://4xmftmc5sdlq2cpysqkcx7ckri0exvac.lambda-url.us-east-2.on.aws/evoluservices.css)

![Página de pagamento com CSS customizado](/img/payment-link/link-customizado.png)

### Páginas e seletores

Escope todas as regras pelo id da página, para que elas tenham prioridade sobre o estilo padrão sem precisar de `!important`:

| Id | Página |
|---|---|
| `#order` | Pagamento (formulário de cartão e Pix) |
| `#approved` | Pagamento aprovado |
| `#denied` | Pagamento negado |
| `#canceled` | Link cancelado |

```css
/* Cor do botão Pagar em todas as páginas */
:is(#order, #approved, #denied, #canceled) .btn-primary {
  background-color: #7c3aed;
  border-color: #7c3aed;
}
```

### Boas práticas

- Não esconda nem descaracterize o valor, o nome e o documento do estabelecimento, as marcas de segurança e as mensagens de erro.
- Garanta contraste suficiente entre texto e fundo, inclusive nos logos de segurança.
- Não altere a propriedade `display` de elementos que a página mostra e esconde durante o pagamento.
- Não use `@import` nem `url()` apontando para outros domínios.
- Teste em celular e em desktop, com pagamento aprovado e negado.

## Link em iframe

### Como funciona

1. Crie o link de pagamento normalmente com `POST /api/orders`.
2. Acrescente `?embed=true` ao `payUrl` retornado.
3. Use essa URL no `src` de um iframe na página do parceiro.

No modo `embed`, a página esconde o título, o estabelecimento e o valor e exibe apenas o formulário de pagamento. Por isso, a página do parceiro deve mostrar o resumo da cobrança (estabelecimento e valor) acima do iframe.

:::caution Atenção
O domínio onde o iframe será exibido precisa estar autorizado no cadastro do parceiro. Envie esse domínio para a EvoluServices; sem a autorização, o navegador bloqueia a exibição do iframe.
:::

### Exemplo

```html
<!DOCTYPE html>
<html>
<body style="font-family: sans-serif; background: #f8f7fc; margin: 24px;">

<h2>Clínica Exemplo</h2>
<p>Consulta de rotina - R$ 100,00</p>

<iframe
  src="https://sandbox.evoluservices.com/orders/302be511-ca09-4a5e-948a-93b08319e224?embed=true"
  title="Pagamento"
  style="width: 100%; height: 1600px; border: 0;">
</iframe>

</body>
</html>
```

A altura de `1600px` exibe o formulário completo sem barra de rolagem interna. Ajuste conforme o layout da sua página.

### Iframe com CSS customizado

O CSS customizado também é aplicado dentro do iframe, como no exemplo acima. Para estilizar apenas o modo `embed`, use o campo oculto que a página recebe nesse modo:

```css
/* Fundo transparente: o iframe assume a cor da página do parceiro */
#order:has(input[name="embed"][value="true"]) {
  background: transparent;
}
```
