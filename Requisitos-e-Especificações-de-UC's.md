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
![Diagrama de Casos de Uso](https://github.com/WolWolffz/Thuder_Stock/blob/9e85196f2fc679c525098795a25ff6cfa7faca9a/Diagrama%20UC/diagrama_caso_de_uso.png)

## Lista de Casos de Uso

### Estoque
* uc001 - gera métricas
* uc002 - atualiza estoque
* uc003 - cadastra produto

### Pagamento
* uc004 - realiza pagamento
* uc005 - recebe pagamento

### Pedido
* uc006 - realiza pedido
* uc007 - confirma recebimento

## Especificações de UC's

### UC 001 - Gerar Métricas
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

### UC 002 - Atualizar Estoque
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

### UC 003 - Cadastrar Produto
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
| Identificador | |
| Atores |  |
| Sumário |  |
| Complexidade |  |
| Pré-condição |  |
| Pós-condição |  |
| Ponto de inclusão |  |
| Ponto de extensão |  |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | |
|  | |

### UC 005 - Recebe Pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | |
| Atores |  |
| Sumário |  |
| Complexidade |  |
| Pré-condição |  |
| Pós-condição |  |
| Ponto de inclusão |  |
| Ponto de extensão |  |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | |
|  | |

### UC 006 - Realiza Pedido
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | |
| Atores |  |
| Sumário |  |
| Complexidade |  |
| Pré-condição |  |
| Pós-condição |  |
| Ponto de inclusão |  |
| Ponto de extensão |  |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | |
|  | |

### UC 007 - Confirma Recebimento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | |
| Atores |  |
| Sumário |  |
| Complexidade |  |
| Pré-condição |  |
| Pós-condição |  |
| Ponto de inclusão |  |
| Ponto de extensão |  |

| ATOR | SISTEMA |
| -------------- | ----------- |
|  | |
|  | |
