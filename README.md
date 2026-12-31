# Contrato do Reino: Padaria Forno de Fluxa

Janeiro de 2027. Empresa e dados inventados, para você treinar em um problema com cara de cliente.

## O problema

A Forno de Fluxa recebe encomendas por mensagem o dia inteiro. Quem atende também assa o pão: pedido fica sem resposta, dois saem trocados e ninguém avisa o cliente quando a fornada está pronta. A dona quer parar de perder encomenda sem contratar mais uma pessoa.

## O que entregar

1. Uma automação que recebe o pedido por mensagem ou formulário.
2. Uma lista do dia, com quem pediu, o quê e para que horas.
3. Um aviso ao cliente quando o pedido fica pronto.

Use a ferramenta que quiser: n8n, código, planilha com automação, um agente.

## O que a equipe olha

- Pedido incompleto recebe uma pergunta, em vez de sumir.
- O mesmo pedido enviado duas vezes não entra duas vezes.
- Quem nunca viu o seu projeto consegue rodar só com o README.

## Dados para testar

- [`dados/cardapio.csv`](dados/cardapio.csv): o que a padaria vende, com preço e tempo de preparo.
- [`dados/mensagens.json`](dados/mensagens.json): dez mensagens de clientes. Há pedido incompleto, repetido, cancelado e um item que não existe no cardápio.

Os telefones são inventados. Não mande mensagem para eles.

## Como participar

1. Copie este repositório para a sua conta: **Use this template**, ou `git clone`.
2. Resolva, troque este README pelo seu e deixe a licença.
3. Confira se nenhuma senha ou chave entrou em algum commit. Se entrou, cancele a chave: apagar o arquivo não basta.
4. Entregue o endereço em **Flowgamer > Contratos**, até 20 de janeiro.

## Licença

[MIT](LICENSE). Pode copiar, mudar e usar.
