### Serviço Tarefa Gerar Pedido

### Serviço Tarefa Gerenciar Estoque

### Serviço Tarefa Gerenciar Caixa

### Serviço Entidade Produto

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
| + buscarFornecedor <br> -> input identificador: String <br> <- output fornecedor: DadosFornecedor|
| + buscarFornecedor <br> -> input identificador: String <br> <- output fornecedor: DadosFornecedor|
| + buscarFornecedor <br> -> input identificador: String <br> <- output fornecedor: DadosFornecedor|

### Serviço Utilitário Notificação

|<< Mensagem >> <br> DadosNotificacao |
|---|
| - mensagem: String|
| - destinatario: String|

|<< Interface >> <br> Notificacao |
|---|
| + enviarNotificacao <br> -> input notificacao: DadosNotificacao |