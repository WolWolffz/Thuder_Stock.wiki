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
* uc005 - confirma recebimento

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
|   | 5 -  Sistema notifica o status da atualização  |

### UC 004 - Realiza Pedido
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Realiza Pedido |
| Atores | Cliente |
| Sumário | Cliente realiza um pedido de um produto |
| Complexidade | Média |
| Pré-condição | N/A |
| Pós-condição | Uma notificação deve ter sido enviada para o lojista e fornecedor |
| Ponto de inclusão | N/A |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Cliente acessa uma interface de compras, realizando um pedido | 2 - O sistema recebe a solicitação do pedido|
|  | 3 - O sistema emite uma notificação para o lojista sobre a realização do pedido e uma notificação para o fornecedor manufaturar os produtos do pedido |
|  | 4 - O sistema registra no controle de caixa o pagamento do pedido |

### UC 005 - Confirma Recebimento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Confirma Recebebimento |
| Atores | Cliente, Fornecedor |
| Sumário | O cliente confirma o recebimento do produto enviado pelo fornecedor |
| Complexidade | Média |
| Pré-condição | O pagamento de um pedido deve ter sido realizado |
| Pós-condição | N/A |
| Ponto de inclusão | N/A |
| Ponto de extensão | N/A |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | 1 - Sistema envia para o fornecedor o produto que deve ser enviado|
| 2 - O fornecedor manufatura o produto | |
| 3 - O fornecedor envia para o cliente o produto | |
| 4 - O cliente confirma o recebimento do pedido ||
|| 5 - O sistema atualiza o status do pedido e notifica o lojista do recebimento |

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

