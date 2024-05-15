
<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20PoliticaSLA.png?raw=true" alt="logo"/>
</div> <br>

# Politicas e SLAs

no nosso caso, nossos produtos não possuem muitas mudanças entre os cliente, pois os modulos sao iguais para os clientes, portanto escolhemos o SLA baseado no serviço, por ser centrado nos serviços prestados pela empresa. Podendo, assim, ser aplicado sem alterações a qualquer cliente.


# Serviço Gerar Pedido
Politicas e SLA: <br>


Segurança : media, com regras de negocio para o pedido seja gerado corretamente <br>
Performance: alta e rápida para as atualizações e leitura. <br>
Disponibilidade : baixa, pois não necessitamos um pedido ser gerado sempre <br>
Interoperabilidade: media, com input que consiga enviar os dados e comunicar-se com o software <br>


# Gerenciar Estoque
Politicas e SLA: <br>

Segurança : media, com a utilização de chaves de acesso e firewalls das maquinas locais <br>
Performance: alta e rápida para as atualizações e leitura. <br>
Disponibilidade : Alta para o sistema sendo ela o coração do produto <br>
Interoperabilidade: Alta pois deve ser capaz de ser dinâmica <br>


# Gerenciar Caixa
Politicas e SLA: <br>

Segurança : media, com a utilização de chaves de acesso e firewalls das maquinas locais <br>
Performance: alta e rápida para as atualizações e leitura. <br>
Disponibilidade : Alta para o sistema sendo ela o coração do produto <br>
Interoperabilidade: Alta pois deve ser capaz de ser dinâmica <br>

# Entidade Produto
Politicas e SLA: <br>

Segurança : baixa para leitura, media para escrita, o produto deve ser publico para todo o tipo de integração e leitura, porem a escrita só pode ser realizada sobre o IP da maquina do cliente. <br>
Performance: alta e rápida para as atualizações e leitura. <br>
Disponibilidade : media a depender do produto, produtos mais acessados devem manter uma disponibilidade mais alta para múltiplos acessos <br>
Interoperabilidade: Alta pois deve ser capaz de ser dinâmica a receber atualizações ou integrações a sistemas e API's diferentes. <br>


# Entidade Fornecedor
Politicas e SLA: <br>

Segurança : baixa, pois será utilizada apenas para a comunicação de mais matéria prima de estoque <br>
Performance: media, pois as mensagens são mandadas sobre um caso de estoque limite <br>
Disponibilidade : baixa, pois não necessita ser utilizada a todo momento <br>
Interoperabilidade: Alta pois deve ser capaz de ser dinâmica para se integrar ao sistema <br>

# Entidade Pedido
Politicas e SLA: <br>

Segurança : baixa, pois são dados públicos para o software <br>
Performance: alta e rápida para as atualizações e leitura. <br>
Disponibilidade : Alta  e media, a depender do numero de requisições <br>
Interoperabilidade: Alta pois deve ser capaz de ser dinâmica para a integração dos módulos e API's <br>


# Utilitário Notificação
Politicas e SLA: <br>

Segurança : baixa, pois são dados públicos para o software <br>
Performance: alta e media, a depender do numero de notificações a ser enviadas <br>
Disponibilidade : Alta  e media, a depender do numero de requisições <br>
Interoperabilidade: baixa, desde que consiga se comunicar e realizar o envio . <br>

# Mensagem e Interfaces

## Serviço Tarefa Gerar Pedido

|<< Mensagem >> <br> DadosGerarPedido |
|---|
| - produtos: Array\<String\> |

|<< Interface >> <br> GerarPedido |
|---|
| + adicionarProduto <br> -> input identificadorProduto: String |
| + concluirPedido <br> <- output pedido: DadosGerarPedido |

![diagrama UML Gerar Pedido](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLGerarPedido.drawio.png)

## Serviço Tarefa Gerenciar Estoque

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

![diagrama UML Gerenciar Estoque](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLGerenciarEstoque.drawio.png)

## Serviço Tarefa Gerenciar Caixa

|<< Mensagem >> <br> DadosGerenciarCaixa |
|---|
| - saldoAtual: Float|
| - movimentações: Array\<DadosPedido\>|

|<< Interface >> <br> GerenciarCaixa |
|---|
| + registrarPedido <br> -> input pedido: DadosPedido |
| + gerarMetricasCaixa <br> <- output metricas: csv |

![diagrama UML Gerenciar Caixa](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLGerenciarCaixa.drawio.png)

## Serviço Entidade Produto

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

![diagrama UML Produto](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLProduto.drawio.png)

## Serviço Entidade Fornecedor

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

![diagrama UML Fornecedor](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLFornecedor.drawio.png)

## Serviço Entidade Pedido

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

![diagrama UML Pedido](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLPedido.drawio.png)

## Serviço Utilitário Notificação

|<< Mensagem >> <br> DadosNotificacao |
|---|
| - mensagem: String|
| - destinatario: String|

|<< Interface >> <br> Notificacao |
|---|
| + enviarNotificacao <br> -> input notificacao: DadosNotificacao |

![diagrama UML GNotificação](https://github.com/WolWolffz/Thuder_Stock/blob/main/design/UMLNotificacao.drawio.png)