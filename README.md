# HEX_CieloPix — PIX da Cielo para Magento 2

| | |
| --- | --- |
| Módulo | `HEX_CieloPix` |
| Versão | 1.0.0 |
| Compatibilidade | Magento Open Source / Adobe Commerce 2.4.x |
| PHP | 8.1 ou superior |
| Licença | Comercial, proprietária |

Método de pagamento PIX para o checkout do Magento 2 pela API de e-commerce da Cielo. O QR Code e o código copia-e-cola são gerados na criação do pedido, o status é consultado automaticamente e o estorno é feito pela nota de crédito.

## O que o módulo faz

- Adiciona o método `cielopix` ao checkout, com o título padrão "Pagar com PIX - Cielo".
- Cria a venda na Cielo e devolve o QR Code e o código copia-e-cola.
- Exibe o QR Code na página de sucesso do checkout, na visualização do pedido e no painel administrativo.
- Consulta o status do pagamento por cron e fatura o pedido quando o PIX é confirmado.
- Estorna pela nota de crédito do pedido, com chamada de cancelamento à Cielo.
- Grava log de requisições e respostas quando a opção de depuração está ligada.
- Restringe o método por país e por loja, pelas opções padrão do Magento.

O método vem **desabilitado** por padrão e só aparece no checkout depois de configurado.

## Como o pagamento é confirmado

A confirmação é feita por cron, não por webhook. O job `cielopix_status_update` roda a cada minuto, consulta o `PaymentId` na Cielo e atualiza o pedido. Se o cron da loja estiver parado, o pedido permanece pendente mesmo depois do pagamento.

## Requisitos

- Magento Open Source ou Adobe Commerce 2.4.x
- PHP 8.1 ou superior
- Credenciais de e-commerce da Cielo: Merchant ID e Merchant Key
- Cron do Magento em execução
- Extensão cURL do PHP habilitada

## Instalação

O módulo é distribuído como pacote fechado, em ZIP. A instalação é manual:

1. Descompacte o conteúdo em `app/code/HEX/CieloPix/`.
2. Execute, na raiz da instalação:

```
php bin/magento module:enable HEX_CieloPix
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f
php bin/magento cache:flush
```

3. Em modo produção, gere o conteúdo estático e reinicie o PHP-FPM antes de liberar a loja.

## Configuração

Painel em Lojas → Configuração → Vendas → Métodos de pagamento → Cielo PIX - HEX Ecommerce.

| Campo | O que é |
| --- | --- |
| Enabled | Liga ou desliga o método no checkout |
| Title | Nome exibido ao cliente no checkout |
| Merchant ID | Identificador da loja na Cielo |
| Merchant Key | Chave de integração da loja na Cielo |
| Deadline for payment (minutes) | Validade da cobrança PIX, em minutos |
| Debug | Grava requisições e respostas no log do módulo |
| Specific Country | Restringe o método aos países selecionados |
| Sort Order | Posição do método entre os demais |

## Estorno

O estorno é feito pela nota de crédito do pedido. O módulo envia o cancelamento à Cielo e registra o retorno no histórico. Devolução parcial é suportada até o valor total pago.

## Solução de problemas

| Sintoma | Causa provável | Correção |
| --- | --- | --- |
| Método não aparece no checkout | Método desabilitado por padrão | Ligar em Enabled e limpar o cache |
| QR Code não é gerado | Merchant ID ou Merchant Key inválidos | Conferir as credenciais no painel da Cielo |
| Pedido não fatura depois do pagamento | Cron parado ou falhando | Conferir o cron e o log do módulo |
| Erro de comunicação com a Cielo | Bloqueio de saída de rede ou cURL ausente | Liberar saída HTTPS e conferir a extensão cURL |

## Licença e suporte

Módulo proprietário, distribuído sob licença comercial. O código não é público e não pode ser redistribuído. Suporte e atualizações por 12 meses a contar da compra, salvo condição diversa em contrato.

Contato: contato@hexcommerce.com.br
