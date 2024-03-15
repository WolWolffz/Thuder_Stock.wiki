## Requisitos Não-funcionais
- Ser capaz de gerar relatórios com base em períodos
- Ser modular (apenas funções escolhidas pelo usuários são utilizadas/disponibilizadas)
- Ser generalista (compátivel com qualquer modelo de loja de vestuário)
- Ser capaz de lidar com múltiplas transaçoes/operações simultaneamente
- Ser escalável e expansível do ponto de vista do cliente utilizador do sistema (lojista)
- Ser capaz de analisar variabilidades de fluxo para tomada de ações (indicadores)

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

### UC 01 - Notificar Logista
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Notifica logista |
| Atores | Cliente |
| Sumário | O cliente pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - b | 2 -  |
| 3 - | 4 - |
| 5 -  | 6 -  |

### UC 02 - Gerar Métricas
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Notifica logista |
| Atores | Cliente |
| Sumário | O cliente pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 -  | 2 -  |
| 3 - | 4 - |
| 5 -  | 6 -  |

### UC 03 - Atualizar Estoque
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Notifica logista |
| Atores | Cliente |
| Sumário | O cliente pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 -  | 2 -  |
| 3 - | 4 - |
| 5 -  | 6 -  |

### UC 04 - Cadastrar Produto
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Notifica logista |
| Atores | Cliente |
| Sumário | O cliente pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 -  | 2 -  |
| 3 - | 4 - |
| 5 -  | 6 -  |

### UC 05 - Gerar Pedido de pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Gerar Pedido de pagamento |
| Atores | Cliente |
| Sumário | O sistema gera o pedido de pagamento vinculado ao banco e pedido |
| Complexidade | Baixa |
| Pré-condição | Deve existir um pré-pedido aguardando pagamento. |
| Pós-condição | |
| Ponto de inclusão | UC07 |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 -  | 2 -  |
| 3 - | 4 - |
| 5 -  | 6 -  |

### UC 06 - Registrar Pagamento no Caixa
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Registrar  |
| Atores | Cliente |
| Sumário | O cliente pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 -  | 2 -  |
| 3 - | 4 - |
| 5 -  | 6 -  |

### UC 07 - Gerar Pedido e Ordem de Pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Gerar Pedido e Ordem de Pagamento |
| Atores | Cliente |
| Sumário | O cliente pode, através do sistema, realizar a compra de um produto. |
| Complexidade | Média |
| Pré-condição | Sistema deve receber solicitação de produto pré-cadastrado. |
| Pós-condição | Sistema deve enviar ordem de pagamento (método) para o ator. |
| Ponto de inclusão | UC05 |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Realiza o pedido de um produto | 2 - Verifica estado do produto no estoque |
| | 3 - Registra um pré-pedido (intenção) |
| | 4 - Envia para o ator a solicitação de pagamento |

### UC 08 - Gerar Pedido para Fornecedor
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


### UC 09 - Emitir NF
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | Emitir Nota Fiscal |
| Atores | Lojista, Cliente |
| Sumário | O sistema emitirá a Nota Fiscal de forma automática para os atores. |
| Complexidade | Baixa |
| Pré-condição | Pedido deve ter sido realizado e pagamento confirmado. |
| Pós-condição | A Nota Fiscal deverá ser enviada para o lojista e cliente. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Envia nota fiscal para os atores. |
| 2 - Poderão consultar a Nota Fiscal emitida. | |
