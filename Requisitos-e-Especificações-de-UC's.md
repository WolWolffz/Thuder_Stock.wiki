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
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/diagrama%20Casos%20de%20Uso/Diagrama-UC.drawio.png?raw=true" alt="logo"/>
</div> <br>


## Lista de Casos de Uso

### Estoque
* uc001 - gera métricas
* uc002 - Atualizar Preços do Produto
* uc003 - cadastra produto
* uc006 - Atualizar Imagens do Produto
* uc007 - Atualizar Quantidade do Estoque

### Pedido
* uc004 - realiza pedido
* uc005 - notifica fornecedor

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

### UC 002 - Atualizar Preços do Produto
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC002 |
| Atores | Lojista |
| Sumário | Sistema irá atualizar os preços do produto no estoque |
| Complexidade | Baixa |
| Pré-condição | Deve haver um produto cadastrado no estoque |
| Pós-condição |  |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Lojista informa o código do produto | 2 - Sistema mostra os dados do produto solicitado  |
| 3 - Lojista muda os dados de preço do produto | 4 - Sistema salva os novos dados |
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
|   | 5 - Sistema notifica o status da atualização  |

### UC 004 - Realiza Pedido
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Realiza Pedido |
| Atores | Lojista |
| Sumário |Lojista recebe um pedido de um produto |
| Complexidade | Média |
| Pré-condição | N/A |
| Pós-condição | Uma notificação deve ter sido enviada para o lojista e fornecedor |
| Ponto de inclusão | N/A |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Lojista recebe um pedido através de uma plataforma | 2 - O sistema recebe a solicitação do pedido via API |
|  | 3 - O sistema emite uma notificação para o lojista sobre a realização do pedido e uma notificação para o fornecedor manufaturar os produtos do pedido |
|  | 4 - O sistema registra nos controles de movimentação esse pedido |

### UC 005 - Notifica Fornecedor
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC-005 |
| Atores | Fornecedor |
| Sumário | O fornecedor recebe a requisição de um pedido através de API |
| Complexidade | Média |
| Pré-condição | Um pedido deve ter sido realizado |
| Pós-condição | N/A |
| Ponto de inclusão | N/A |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | 1 - Sistema envia para o fornecedor notificação com os produtos do pedido|
| 2 - O fornecedor manufatura o produto | |
| 3 - O fornecedor envia para lojista produto | |
| 4 - O lojista envia o produto para o comprador e confirma no sistema | 5 - O sistema atualiza o status e quantidade no estoque |

### UC 006 - Atualizar Imagens do Produto
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC006 |
| Atores | Lojista |
| Sumário | Sistema irá atualizar as imagens do produto no estoque |
| Complexidade | Baixa |
| Pré-condição | Deve haver um produto cadastrado no estoque |
| Pós-condição |  |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Lojista informa o código do produto | 2 - Sistema mostra os dados do produto solicitado  |
| 3 - Lojista envia novas imagens para aquele produto | 4 - Sistema salva as novas imagens |
|   | 5 - Sistema notifica o status da atualização |

### UC 007 - Atualizar Quantidade do Estoque
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC007 |
| Atores | Lojista |
| Sumário | Sistema irá atualizaras quantidades de produtos no estoque |
| Complexidade | Baixa |
| Pré-condição | Deve haver um produto cadastrado no estoque |
| Pós-condição |  |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Lojista informa o código do produto | 2 - Sistema mostra a quantidade de produtos com aquele código  |
| 3 - Lojista muda a quantidade de unidades manualmente | 4 - Sistema salva os novos dados |
|   | 5 - Sistema notifica o status da atualização |

