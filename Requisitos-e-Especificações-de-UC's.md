<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20casodeusoRequisitos.png?raw=true" alt="logo"/>
</div> <br>

## Requisitos Não-funcionais
- Ser capaz de gerar relatórios com base em períodos
- Ser modular (apenas funções escolhidas pelo usuários são utilizadas/disponibilizadas)
- Ser generalista (compátivel com qualquer modelo de loja de vestuário)
- Ser capaz de lidar com múltiplas transaçoes/operações simultaneamente
- Ser escalável e expansível do ponto de vista do cliente utilizador do sistema (lojista)
- Ser capaz de analisar variabilidades de fluxo para tomada de ações (indicadores)

## Diagrama de Casos de Uso

<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/diagramas%20ucs/diagrama%20uc.png?raw=true" alt="logo"/>
</div> <br>


## Lista de Casos de Uso

### Estoque
* uc001 - gera métricas
* uc002 - Atualizar Especificações do Estoque
* uc003 - cadastra produto

### Pagamento
* uc004 - realiza pagamento
* uc005 - recebe pagamento

### Pedido
* uc006 - realiza pedido
* uc007 - confirma recebimento

## Especificações de UC's

### UC 001 - Gera Métricas
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | gera métricas |
| Atores | lojista |
| Sumário | Geração de relatórios e métricas realizados para o sistema |
| Complexidade | Baixa |
| Pré-condição | Lojista deve enviar as informações da loja para o sistema |
| Pós-condição | sistema devolver o relatório em formado de documento |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Lojista atualiza os dados da loja(vendas, datas, planilhas) | 2 - Sistema recebe essas informações |
|   | 3 - sistema separa os dados |
| 4 - lojista solicita o relatório | 5 - sistema entrega o documento no padrão especificado |

### UC 002 - Atualizar Especificações do Estoque
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Atualizar Especificações do Estoque |
| Atores | Lojista |
| Sumário | Sistema irá atualizar o estoque de acordo com as novas mudanças |
| Complexidade | Baixa |
| Pré-condição |  |
| Pós-condição |  |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Lojista informa as novas mudanças ao sistema | 2 - Sistema recebe os dados passados  |
| 3 - Lojista solicita a atualização do estoque| 4 - Sistema separa as informações e faz a atualização |
|   | 5 - Sistema notifica o status da atualização |

### UC 003 - Cadastra Produto
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Cadastra Produto |
| Atores | Lojista |
| Sumário | O sistema deve cadastrar o novo produto em sua base de dados |
| Complexidade | Baixa |
| Pré-condição | |
| Pós-condição | |
| Ponto de inclusão | UC003 |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Lojista solicita a criação de um novo produto | 2 - Sistema pede as informações necessárias para o cadastro |
| 3 - Lojista informa os dados solicitados | 4 - sistema Armazena os dados Solicitados |
|   | 5 -  Sistema notifica o status da atualização  |

### UC 004 - Realiza Pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Realiza Pagamento |
| Atores | Cliente |
| Sumário | Através de uma integração de terceiros, o cliente paga o pedido realizado através do sistema |
| Complexidade | média |
| Pré-condição | Um pedido em nome do cliente deve ter sido realizado |
| Pós-condição | Pedido deve ser enviado ao fornecedor |
| Ponto de inclusão | UC005 |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Após realizar um pedido, o cliente se direciona para aba de pagamento| 2 - O sistema exibe a plataforma de pagamento |
| 3 - O cliente preenche suas informações de pagamento | |
| 4 - O cliente envia o pagamento | 5 - O sistema confirma o recebimento do pagamento, enviando para o fornecedor a solicitação do produto |

### UC 005 - Recebe Pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Recebe Pagamento |
| Atores | Cliente, Lojista |
| Sumário | Lojista recebe através do sistema todas as confirmações da realização do pagamento de um pedido |
| Complexidade | Alta |
| Pré-condição | Um pagamento deve ter sido realizado |
| Pós-condição | N/A |
| Ponto de inclusão | N/A |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Cliente finaliza um pagamento | 2 - Sistema emite pedido para o fornecedor |
| | 3 - Sistema emite uma nota fiscal do pedido através de integração governamental |
| | 4 - O sistema registra no controle de caixa o pagamento do pedido |

### UC 006 - Realiza Pedido
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Realiza Pedido |
| Atores | Cliente |
| Sumário | Cliente realiza um pedido de um produto |
| Complexidade | Média |
| Pré-condição | N/A |
| Pós-condição | Uma ordem de pagamento dever ser emitida para o pedido |
| Ponto de inclusão | UC004 |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Cliente acessa uma interface de compras, realizando um pedido | 2 - O sistema recebe a solicitação do pedido|
|  | 3 - O sistema emite uma ordem de pagamento para aquele pedido |

### UC 007 - Confirma Recebimento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Confirma Recebebimento |
| Atores | Cliente, Fornecedor |
| Sumário | O cliente confirma o recebimento do produto enviado pelo fornecedor |
| Complexidade | Média |
| Pré-condição | O pagamento de um pedido deve ter sido realizado |
| Pós-condição | N/A |
| Ponto de inclusão | UC004 |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | 1 - Sistema envia para o fornecedor o produto que deve ser enviado|
| 2 - O fornecedor manufatura o produto | |
| 3 - O fornecedor envia para o cliente o produto | |
| 4 - O cliente confirma o recebimento do pedido ||
|| 5 - O sistema atualiza o status do pedido e notifica o lojista do recebimento |

