
<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20PoliticaSLA.png?raw=true" alt="logo"/>
</div> <br>

# Politicas e SLAs

no nosso caso, nossos produtos nao possuem muitas mudanças entre os cliente, pois os modulos sao iguais para os clientes, portnto escolhemos o SLA baseado no serviço, por ser centrado nos serviços prestados pela empresa. Podendo, assim, ser aplicado sem alterações a qualquer cliente.


Serviço Gerar Pedido

Politicas e SLA:
Ser generalista (compátivel com qualquer modelo de loja de vestuário)


Gerenciar Estoque

Politicas e SLA:
Ser capaz de gerar relatórios com base em períodos
Ser capaz de analisar variabilidades de fluxo para tomada de ações (indicadores)
Ser escalável e expansível do ponto de vista do cliente utilizador do sistema (lojista)


Gerenciar Caixa

 Politicas e SLA:
Ser capaz de gerar relatórios com base em períodos
Ser capaz de lidar com múltiplas transaçoes/operações simultaneamente
Ser capaz de analisar variabilidades de fluxo para tomada de ações (indicadores)

Entidade Produto
Politicas e SLA:
Ser escalável e expansível do ponto de vista do cliente utilizador do sistema (lojista)
Ser generalista (compátivel com qualquer modelo de loja de vestuário)


Entidade Fornecedor
Politicas e SLA:
Ser modular (apenas funções escolhidas pelo usuários são utilizadas/disponibilizadas)

Entidade Pedido
Politicas e SLA:
Ser generalista (compátivel com qualquer modelo de loja de vestuário)
Ser escalável e expansível do ponto de vista do cliente utilizador do sistema (lojista)


Utilitário Notificação
Politicas e SLA:
Não Possui

# Mensagem e Interfaces

### Serviço Tarefa Gerar Pedido

![diagrama UML Gerar Pedido](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLGerarPedido.drawio.png)

|<< Mensagem >> <br> DadosGerarPedido |
|---|
| - produtos: Array\<String\> |

|<< Interface >> <br> GerarPedido |
|---|
| + adicionarProduto <br> -> input identificadorProduto: String |
| + concluirPedido <br> <- output pedido: DadosGerarPedido |

### Serviço Tarefa Gerenciar Estoque

![diagrama UML Gerenciar Estoque](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLGerenciarEstoque.drawio.png)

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

![diagrama UML Gerenciar Caixa](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLGerenciarCaixa.drawio.png)

|<< Mensagem >> <br> DadosGerenciarCaixa |
|---|
| - saldoAtual: Float|
| - movimentações: Array\<DadosPedido\>|

|<< Interface >> <br> GerenciarCaixa |
|---|
| + registrarPedido <br> -> input pedido: DadosPedido |
| + gerarMetricasCaixa <br> <- output metricas: csv |

### Serviço Entidade Produto

![diagrama UML Produto](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLProduto.drawio.png)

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
| + buscarTodosProdutos <br> <- output produtos: Array\<DadosProduto\> |
| + editarProduto <br> -> input produto: DadosProduto |
| + excluirProduto <br> -> input produto: String |

### Serviço Entidade Fornecedor

![diagrama UML Fornecedor](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLFornecedor.drawio.png)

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

![diagrama UML Pedido](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLPedido.drawio.png)

|<< Mensagem >> <br> DadosPedido |
|---|
| - identificador: String |
| - produtos: Array\<String\> |
| - valor: Float |
| - data: dateTime |

|<< Interface >> <br> Pedido |
|---|
| + inserirPredido <br> -> input pedido: DadosPedido |
| + buscarPedido <br> -> input pedidoid: String <br> <- output pedido: DadosPedido |

### Serviço Utilitário Notificação

![diagrama UML GNotificação](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLNotificacao.drawio.png)

|<< Mensagem >> <br> DadosNotificacao |
|---|
| - mensagem: String|
| - destinatario: String|

|<< Interface >> <br> Notificacao |
|---|
| + enviarNotificacao <br> -> input notificacao: DadosNotificacao |