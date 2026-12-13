# PIX Cielo no checkout do Magento 2 — QR Code, copia e cola e faturamento automatico

Este repositório é documentação do módulo comercial `HEX_CieloPix`, versão 1.0.0, revisada em 13/12/2026. O código não é publicado aqui: a entrega é feita em pacote ZIP para a loja licenciada.

Versão 1.0.0 · Magento 2 · PHP 8.1 ou superior · Licença proprietária

## O problema

Quem vende no Magento 2 e quer receber por PIX pela Cielo precisa de um método de pagamento que gere a cobrança, mostre o QR Code e o código copia e cola ao cliente e marque o pedido como pago quando o dinheiro cai. Sem isso, a cobrança é feita fora da loja: o pedido fica em aberto, o estoque não baixa e a conferência é manual.

## O que o módulo faz

- Registra o método de pagamento `cielopix`, com o título `Pagar com PIX - Cielo`.
- Cria a venda na API e-Commerce da Cielo no momento em que o pedido é finalizado.
- Exibe o QR Code e o código copia e cola na página de sucesso, no e-mail do pedido, na conta do cliente e no admin.
- Consulta o status da cobrança a cada minuto e fatura o pedido quando o pagamento é confirmado.
- Estorna pela tela de credit memo do pedido.

O método vem desligado por padrão (`active = 0`) e precisa ser habilitado depois da configuração.

## Como a confirmação acontece

Não há webhook. A confirmação é feita por consulta: a tarefa agendada `cielopix_status_update` roda a cada minuto, consulta a cobrança pelo `PaymentId` na Cielo e, quando o status volta como pago, gera a fatura do pedido.

Consequência prática: se o agendador do servidor não estiver ativo (`bin/magento cron:run` no crontab do sistema), nada é confirmado automaticamente. O cliente pode pagar e o pedido continuar pendente. A loja precisa manter o cron do Magento rodando, o que é pré-requisito de qualquer instalação.

Também não há ambiente de teste embutido: o módulo usa os endereços de produção da Cielo. Teste de cobrança exige credencial de produção com valor real ou ambiente separado montado pela loja.

## Compatibilidade

| Item | Situação |
| --- | --- |
| PHP | 8.1 ou superior (declarado no `composer.json`) |
| Magento 2 | não há versão declarada no `composer.json`; versão 2.4.x é o alvo de operação |
| Cielo e-Commerce API | endpoints de produção; sandbox não implementado |
| Hyvä | não verificado |
| Multi-loja | não verificado |
| B2B e pedidos de empresa | fora do escopo |

## Instalação

1. Instalar o pacote na raiz do Magento, em `app/code/HEX/CieloPix`.
2. `php bin/magento module:enable HEX_CieloPix`
3. `php bin/magento setup:upgrade`
4. `php bin/magento setup:di:compile`
5. `php bin/magento setup:static-content:deploy -f`
6. `php bin/magento cache:flush`

## Configuração

Caminho: Lojas → Configuração → Vendas → Formas de pagamento → **Cielo PIX - HEX Ecommerce**.

| Campo | Id | O que preencher |
| --- | --- | --- |
| Enabled | `active` | Sim para ligar o método no checkout |
| Title | `title` | Nome exibido ao cliente no checkout |
| Merchant ID | `merchant_id` | Merchant ID fornecido pela Cielo |
| Merchant Key | `merchant_key` | Merchant Key fornecida pela Cielo |
| Deadline for payment (minutes) | `expiration_minutes` | Prazo em minutos para o cliente pagar |
| Debug | `debug` | Sim para gravar detalhes no log enquanto investiga |
| Payment from Applicable Countries | `allowspecific` | Restringir ou liberar por país |
| Payment from Specific Countries | `specificcountry` | Lista usada quando a restrição anterior está ativa |
| Sort Order | `sort_order` | Posição do método na lista do checkout |

Observação medida no módulo: `Merchant Key` é gravada em campo de texto simples no admin, não mascarada. Quem tem acesso ao painel consegue lê-la.

## Erros e mensagens

Log do módulo: `var/log/cielopix.log`.

| Mensagem | Quando aparece | O que fazer |
| --- | --- | --- |
| `Cielo Pix credentials are not configured.` | Merchant ID ou Merchant Key vazios | Preencher os campos na configuração e limpar o cache |
| `Could not create Pix payment in Cielo.` | A Cielo recusou a criação da cobrança | Conferir credencial e o log `HEX_CieloPix createSale failed` |
| `Cielo Pix API error (HTTP %1): %2` | Resposta de erro da API, com código e corpo | Ler o corpo devolvido pela Cielo no log |
| `Cielo Pix request error. Please check connectivity and credentials.` | Falha de rede até a Cielo | Conferir saída de rede do servidor e credencial |
| `Cielo Pix PaymentId not found for query operation.` | Pedido sem `PaymentId` gravado | Verificar se a cobrança foi criada; sem `PaymentId` não há consulta |
| `CRON ERRO Cielo` | Falha na execução da tarefa agendada | Conferir o cron do sistema e o log do módulo |

## Estorno

O estorno é disparado pelo credit memo do pedido (`Model/Payment/Pix.php`, método `refund`), que chama a API da Cielo. O módulo não tem rotina própria de cancelamento do pagamento: cancelamento de pedido não devolve a cobrança automaticamente.

## Perguntas frequentes

**Precisa de webhook ou de expor URL pública?** Não. A confirmação é por consulta periódica.

**Funciona sem cron?** Não para a confirmação automática. Sem a tarefa agendada rodando, o pedido fica pendente mesmo depois do pagamento.

**Tem ambiente de teste?** Não no módulo. Os endereços usados são de produção.

**Dá para pedir só parte do valor de volta?** O estorno é chamado pelo credit memo; estorno parcial não está verificado neste módulo.

**Onde ficam os registros?** Em `var/log/cielopix.log`, quando `Debug` está habilitado.

## Licença, suporte e onde comprar

Licença de uso proprietária, válida para a loja licenciada. Inclui suporte por 12 meses a partir da compra, pelo e-mail contato@hexcommerce.com.br. A licença não permite redistribuir, revender nem publicar o código.

## Arquivos deste repositório

- `README.md` — este documento.
- `CHANGELOG.md` — histórico de versões.
- `SECURITY.md` — como reportar falha de segurança.
- `LICENSE.txt` — termos de licença de uso.
