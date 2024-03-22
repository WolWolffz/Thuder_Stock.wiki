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
![Diagrama de Casos de Uso](https://github.com/WolWolffz/Thuder_Stock/blob/5801796988b6648c3478a8087b0403e731815267/diagrama_caso_de_uso.drawio.png)

## Lista de Casos de Uso

### Estoque
* uc001 - Notifica Logista
* uc002 - gera metricas
* uc003 - atualiza estoque
* uc004 - cadastra produto

### Pagamento
* uc005 - gera pagamento
* uc006 - registra pagamento

### Pedido
* uc007 - gera pedido
* uc008 - gere pedido fornecedor
* uc009 - emite nota fiscal

## Especificações de UC's

### UC 001 - Notificar Lojista
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Notifica lojista |
| Atores | Lojista |
| Sumário | Sistema Notifica lojista sobre uma nova venda |
| Complexidade | Baixa |
| Pré-condição | Cliente deve concluir o pedido |
| Pós-condição | não há |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | 1 - sistema envia notificação de novo pedido ao lojista |
| 2 - lojista pode consultar o pedido | |


### UC 002 - Gerar Métricas
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | gerar métricas |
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

### UC 003 - Atualizar Estoque
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | atualiza estoque |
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

### UC 004 - Cadastrar Produto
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

### UC 005 - Gerar Pedido de pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Gerar Pedido de pagamento |
| Atores | Cliente |
| Sumário | O sistema gera o pedido de pagamento vinculado ao banco e pedido |
| Complexidade | Média |
| Pré-condição | Deve existir um pré-pedido aguardando pagamento. |
| Pós-condição | |
| Ponto de inclusão | UC006 |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Utiliza API bancária para criar ordem de pagamento |
| | 2 - Disponibiliza ordem de pagamento para ator |
| 3 - Realiza pagamento da ordem pela aplicação bancária | |

### UC 006 - Registrar Pagamento no Caixa
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Registrar Pagamento no Caixa |
| Atores | Cliente |
| Sumário | Após cada pagamento, o sistema registrará o pagamento internamente. |
| Complexidade | Baixa |
| Pré-condição | Pagamento de um pedido deve ser realizado. |
| Pós-condição | |
| Ponto de inclusão | UC005 |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator realiza pagamento | 2 - Sistema recebe confirmação do pagamento da aplicação bancária |
| | 3 - Sistema registra movimentação no caixa |

### UC 007 - Gerar Pedido e Ordem de Pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Gerar Pedido e Ordem de Pagamento |
| Atores | Cliente,  |
| Sumário | O cliente pode, através do sistema, realizar a compra de um produto. |
| Complexidade | Média |
| Pré-condição | Sistema deve receber solicitação de produto pré-cadastrado. |
| Pós-condição | Sistema deve enviar ordem de pagamento (método) para o ator. |
| Ponto de inclusão | UC007, UC001 |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Realiza o pedido de um produto | 2 - Verifica estado do produto no estoque |
| | 3 - Registra um pré-pedido (intenção) |
| | 4 - Envia para o ator a solicitação de pagamento |

### UC 008 - Gerar Pedido para Fornecedor
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Gerar Pedido para Fornecedor |
| Atores | Fornecedor |
| Sumário | O sistema irá realizar o pedido do produto para o fornecedor. |
| Complexidade | Baixa |
| Pré-condição | O pagamento do pedido vinculado já deve ter sido realizado |
| Pós-condição | A manufatura do produto deverá ter sido inicializada. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - O sistema recebe a confirmação do pagamento do pedido |
| 3 - O ator inicializa a manufatura do processo | 2 - O sistema realiza o envio de um pedido para o fornecedor |


### UC 009 - Emitir NF
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Emitir Nota Fiscal |
| Atores | Lojista, Cliente |
| Sumário | O sistema emitirá a Nota Fiscal de forma automática para os atores. |
| Complexidade | Baixa |
| Pré-condição | Pedido deve ter sido realizado e pagamento confirmado. |
| Pós-condição | A Nota Fiscal deverá ser enviada para o lojista e cliente. |
| Ponto de inclusão | UC006 |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Envia nota fiscal para os atores. |
| 2 - Poderão consultar a Nota Fiscal emitida. | |
