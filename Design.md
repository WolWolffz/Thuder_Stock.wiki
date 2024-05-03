# UML
![diagrama UML](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/design.drawio.png)

# Politicas e SLAs

# Mensagem e Interfaces

### Serviço Tarefa Gerar Pedido

|<< Mensagem >> <br> DadosGerarPedido |
|---|
| - produtos: Array<String> |
| - pedido: DadosPedido |

|<< Interface >> <br> GerarPedido |
|---|
| + adicionarProduto <br> -> input identificadorProduto: String |
| + concluirPedido <br> <- output pedido: DadosGerarPedido |

### Serviço Tarefa Gerenciar Estoque

|<< Mensagem >> <br> DadosGerenciarEstoque |
|---|
| - tiposDeProdutos: Array\<String\> |
| - produtos: Array\<String\> |
| - movimentações: Array\<String\> |
| - fornecedores: Array\<String\> |

As strings são referências aos identificadores.

|<< Interface >> <br> GerenciarEstoque |
|---|
| + editarParametros <br> -> input estoque: DadosGerenciarEstoque |
| + gerarMetricasEstoque <br> <- output metricas: csv |
| + requisitarProdutoFornecedor <br> -> input identificador: String |

### Serviço Tarefa Gerenciar Caixa

|<< Mensagem >> <br> DadosGerenciarCaixa |
|---|
| - saldoAtual: Float|
| - movimentações: Array\<DadosGerarPedido\>|

|<< Interface >> <br> GerenciarCaixa |
|---|
| + registrarPedido <br> -> input pedido: DadosPedido |
| + gerarMetricasCaixa <br> <- output metricas: csv |

### Serviço Entidade Produto

|<< Mensagem >> <br> DadosProduto |
|---|
| - identificador: String |
| - nome: String |
| - imagens: Array\<Binário\> |
| - idfornecedor: String |
| - quantidade: int |
| - tamanho: String |
| - tipo: String |
| - especificações: String |
| - custo: Float |
| - preço: Float |

|<< Interface >> <br> Produto |
|---|
| + inserirProduto <br> -> input produto: DadosProduto |
| + buscarProduto <br> -> input identificador: String <br> <- output produto: DadosProduto |
| + buscarProduto <br> -> input especificacao: String <br> <- output produtos: Array\<DadosProduto\> |
| + buscarTodosProdutos <br> <- output produtos: Array\<DadosProduto\> |
| + editarProduto <br> -> input produto: DadosProduto |
| + excluirProduto <br> -> input produto: DadosProduto |

### Serviço Entidade Fornecedor

|<< Mensagem >> <br> DadosFornecedor |
|---|
| - identificador: String |
| - nome: String |
| - estado: String |
| - cidade: String |
| - logradouro: String | 
| - contato: String |

|<< Interface >> <br> Fornecedor |
|---|
| + inserirFornecedor <br> -> input fornecedor: DadosFornecedor |
| + buscarFornecedor <br> -> input identificador: String <br> <- output fornecedor: DadosFornecedor |
| + buscarTodosFornecedores <br> <- output fornecedores: Array\<DadosFornecedor\> |
| + editarFornecedor <br> -> input fornecedor: DadosFornecedor |
| + excluirFornecedor <br> -> input identificador: String |

### Serviço Entidade Pedido

|<< Mensagem >> <br> DadosPedido |
|---|
| - identificador: String |
| - produtos: Array\<String\> |
| - valor: Float |
| - data: dateTime |

|<< Interface >> <br> Pedido |
|---|
| + inserirPredido <br> -> input pedido: DadosPedido |
| + buscarPedido <br> <- output pedido: DadosPedido |

### Serviço Utilitário Notificação

|<< Mensagem >> <br> DadosNotificacao |
|---|
| - mensagem: String|
| - destinatario: String|

|<< Interface >> <br> Notificacao |
|---|
| + enviarNotificacao <br> -> input notificacao: DadosNotificacao |