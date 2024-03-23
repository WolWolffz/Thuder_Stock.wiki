<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20modelosAsIsToBe.png?raw=true" alt="logo"/>
</div> <br>

## ✏️ Modelo de processo As-Is ✏️

O modelo "As Is" descreve o processo atual ou existente de uma atividade, sistema ou operação, sem considerar alterações ou melhorias. Ele documenta como as coisas são feitas atualmente, destacando os passos, procedimentos e fluxos de trabalho utilizados no estado presente. O objetivo do modelo "As Is" é fornecer uma compreensão clara do processo atual para que possam ser identificadas oportunidades de melhoria e eficiência.
Com isso em mente chegamos no modelo abaixo:

<br>

<div style="text-align:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Modelos%20de%20Processos%20As-Is%20e%20To-Be/ModeloAs-Is.drawio.png?raw=true" alt="logo"/>
</div> <br>

Esse modelo mostra o modo como o cliente realiza um pedido e recebe ele, bem como a organização do lojista e do fornecedor.
O cliente realiza o pedido e aguarda o lojista. Enquanto isso o lojista consulta seu estoque para ver se ele tem a peça e passa o valor com o fornecedor  para informar um pagamento para o cliente.
Assim que o cliente paga, o lojista solicita a manufatura e após a chegada do material ele analisa o produto para enviar pro cliente, finalizando a parte de entrega atualizando o caixa e o estoque.
O cliente então recebe o produto e confirma com o lojista com um feedback

## 📐 Modelo de processo To-be 📐

O modelo "To-Be" descreve o estado futuro ou desejado de um processo, sistema ou operação, após a implementação de melhorias ou alterações planejadas. Ele representa a visão idealizada de como as coisas deveriam ser realizadas, incorporando mudanças para otimizar a eficiência, a produtividade e a qualidade. O modelo "To-Be" é desenvolvido com base em análises e revisões do modelo "As Is", identificando áreas de oportunidade e definindo objetivos claros para alcançar um processo aprimorado. Ele serve como um guia para orientar a implementação de mudanças e garantir que os objetivos de melhoria sejam alcançados.
Assim como no As-Is , o modelo To-be foi pensado cuidadosamente para nossa aplicação, chegando no resultado final podendo ser visto abaixo!

<br>

### 📦 To-be Estoque 📦

<br>

<div style="text-align:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Modelos%20de%20Processos%20As-Is%20e%20To-Be/ModeloToBe-estoque.png?raw=true" alt="logo"/>
</div> <br>

nesse modelo to-be o gerenciador de arquivos vai facilitar a conversa entre o cliente e o lojista, facilitando as notificações, geração de métricas e atualização do estoque

### Especificação de Tarefas

| Nome da Tarefa | Gerar Métricas |
|----|----|
| Dados de Entrada | |
| Dados de Saída | Relatórios de fluxo do estoque, caixa, etc |
| Detalhamento | O lojista solicita os relatórios e gráficos de operação do sistema |

| Nome da Tarefa | Atualizar Especificações do Estoque |
|----|----|
| Dados de Entrada | atributos de definição do estoque |
| Dados de Saída | |
| Detalhamento | O lojista modifica especificações do gerenciamento de estoque e seus produtos |

| Nome da Tarefa | Cadastrar Novos Produtos |
|----|----|
| Dados de Entrada | Dados de cadastro para novos produtos, como nome, preço e especificações técnicas |
| Dados de Saída | |
| Detalhamento | O lojista cadastra novos produtos dentro do sistema |

| Nome da Tarefa | Concluir Pedido |
|----|----|
| Dados de Entrada | Dados do Pedido Realizado |
| Dados de Saída | Notificação de Pedido para o Lojista |
| Detalhamento | Cliente realiza o pedido na loja relacionada ao estoque |

| Nome da Tarefa | Notifica Lojista da Venda |
|----|----|
| Dados de Entrada | pedido  realizado pelo cliente |
| Dados de Saída | notificação de pedido |
| Detalhamento | Os sistema envia para o lojista notificação de pedido com os produtos solicitados, para consulta |

| Nome da Tarefa | Atualizar parâmetros do estoque |
|----|----|
| Dados de Entrada | Especificações e dados que serão alterados no estoque e seus produtos |
| Dados de Saída | |
| Detalhamento | O sistema altera seus parâmetros ou parâmetros de produtos cadastrados a partir da inserção de dados pelo lojista |

| Nome da Tarefa | Atualizar Estoque |
|----|----|
| Dados de Entrada | novos produtos cadastrados |
| Dados de Saída | |
| Detalhamento | O sistema adiciona na base os novos produtos cadastrados pelo lojista |

### 💳 To-be pagamento 💳
<br>


<div style="text-align:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Modelos%20de%20Processos%20As-Is%20e%20To-Be/ModeloToBe-pagamento.png?raw=true" alt="logo"/>
</div> <br>

no caso do pagamento o sistema vai auxiliar na emissão do pagamento e registros do controle de caixa, bem como o recebimento do pagamento do produto proveniente do cliente

### Especificações de tarefas

| Nome da Tarefa | Realiza Pagamento |
|----|----|
| Dados de Entrada | Ordem de Pagamento |
| Dados de Saída | Confirmação de pagamento realizado e nota fiscal |
| Detalhamento | Cliente realiza o pagamento através da ordem de pagamento emitida pela aplicação bancária |

| Nome da Tarefa | Recebe Pagamento |
|----|----|
| Dados de Entrada | Notificação de Pagamento e Nota Fiscal |
| Dados de Saída | |
| Detalhamento | Lojista recebe pagamento através da aplicação bancária e emissão da nota fiscal |

| Nome da Tarefa | Gerar pedido de pagamento |
|----|----|
| Dados de Entrada | produtos do pedido |
| Dados de Saída | ordem de pagamento |
| Detalhamento | Sistema gera o pedido de pagamento através da aplicação bancária |

| Nome da Tarefa | Registrar no controle de caixa |
|----|----|
| Dados de Entrada | Confirmação do pagamento |
| Dados de Saída | |
| Detalhamento | O sistema registra no caixa do estoque a transação de produtos e valores após a confirmação do pagamento |

### 🛒 To-be pedido 🛒
<br>

<div style="text-align:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Modelos%20de%20Processos%20As-Is%20e%20To-Be/ModeloToBe-pedido.png?raw=true" alt="logo"/>
</div> <br>

Assim como nos outros 2, a parte do sistema auxilia na troca de mensagens entre as partes, geração de ordem, emissão de nota fiscal passando por todas as fases 

### Especificação de Tarefas

| Nome da Tarefa | Realizar Pedido de Um Produto |
|----|----|
| Dados de Entrada | Produtos selecionados |
| Dados de Saída | Requisição de Pedido |
| Detalhamento | Cliente realiza o pedido através de plataforma de loja que interage com o sistema |

| Nome da Tarefa | Realizar o Pagamento |
|----|----|
| Dados de Entrada | Ordem de Pagamento |
| Dados de Saída | Notificação de Confirmação de Pagamento |
| Detalhamento | Cliente realiza o pagamento através da ordem emitida pela aplicação bancária |

| Nome da Tarefa | Confirmar Recebimento do Produto |
|----|----|
| Dados de Entrada | |
| Dados de Saída | Notificação de recebimento |
| Detalhamento | Cliente confirma o recebimento do produto enviado pela fornecedora |

| Nome da Tarefa | Gerar Pedido e Ordem de Pagamento |
|----|----|
| Dados de Entrada | Pedido realizado pelo cliente (produtos) |
| Dados de Saída | Ordem de pagamento e notificação de pedido |
| Detalhamento | Cliente realiza o pedido, com o sistema gerando a ordem de pagamento na aplicação bancária e notificando o lojista sobre compra |

| Nome da Tarefa | Gerar Pedido para Fornecedor |
|----|----|
| Dados de Entrada | Produtos de um Pedido |
| Dados de Saída | Notificação de confecção dos produtos |
| Detalhamento | Fornecedor é notificado para produzir os produtos com pagamento confirmado |

| Nome da Tarefa | Emitir NF |
|----|----|
| Dados de Entrada | Dados de pagamento e produtos adquiridos |
| Dados de Saída | Nota Fiscal |
| Detalhamento | Sistema emite a nota fiscal através da aplicação governamental |

| Nome da Tarefa | Enviar o Produto para Cliente |
|----|----|
| Dados de Entrada |  |
| Dados de Saída | Notificação de envio do produto |
| Detalhamento | Fornecedor envia o pedido para o cliente, notificando o sistema sobre o envio |