<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20AnalisesGAPS.png?raw=true" alt="logo"/>
</div> <br>

## 🔍 Identificação de Serviços: 🔍

Com base nos casos de uso e modelo to-be, podemos identificar os seguintes serviços essenciais oferecidos pelo Thunder Stock.
Esses serviços fundamentais garantem que o Thunder Stock atenda aos requisitos não-funcionais de ser modular, generalista, escalável e capaz de analisar variabilidades de fluxo para tomada de ações. <br>

|<< Serviço Gerar Pedido>>|
|---|
|Tipo: Tarefa|
|+ Adicionar produto ao pedido|
|+ Concluir pedido de Produtos|

|<< Serviço Gerenciar Estoque >>|
|---|
|Tipo: Tarefa|
|+ Editar parâmetros e especificações|
|+ Gerar Métricas de Fluxo de Produtos|
|+ Requisitar Produto a Fornecedor|

|<< Serviço Gerenciar Caixa >>|
|---|
|Tipo: Tarefa|
|+ Registrar Pedido no controle de caixa|
|+ Gerar Métricas de Fluxo de Caixa|

|<< Serviço Produto>>|
|---|
|Tipo: Entidade|
|+ Inserir Produto|
|+ Obter Produto por identificador|
|+ Obter produtos por especificação|
|+ Obter todos os Produtos|
|+ Editar preço do produto|
|+ Editar imagens do produto|
|+ Editar quantidade em estoque|
|+ Excluir Produto|

|<< Serviço Fornecedor>>|
|---|
|Tipo: Entidade|
|+ Inserir Fornecedor|
|+ Obter Fornecedor por identificador|
|+ Obter todos os Fornecedores|
|+ Editar Fornecedor|
|+ Excluir Fornecedor|

|<< Serviço Pedido >>|
|---|
|Tipo: Entidade|
| + inserirPredido |
| + buscarPedido |

|<< Serviço Notificação >>|
|---|
|Tipo: Utilitário|
|+ Enviar Notificação para destinatário|

<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Servicos/distribuicao%20de%20servicos.png?raw=true" alt="logo"/>
</div> <br>

## 🕳️ Gaps Existentes 🕳️

Na análise de GAP, identificamos apenas duas tarefas que podem ser reaproveitadas de outros sistemas, ambas via API das plataformas de origem. Seriam elas:

* Requisitar Produto a Fornecedor - se comunicando ao sistema de loja através de API. Essa integração (envio de mensagem) pode ter GAP de Formato e/ou GAP de Protocolo, a depender do sistema utilizado pelo Fornecedor.
* Adicionar Produto ao Pedido - se comunicando ao sistema do fornecedor através de API. Essa integração (recepção de mensagem) pode ter GAP de Dados e/ou GAP de Lógica;

### 🔄Possíveis Reuso: 🔄

Com relação aos possíveis reuso em nosso sistema, apenas as operações descritas na análise de GAP, "Requisitar produto ao Fornecedor" e "Adicionar produto ao Pedido" já, possivelmente, existem.

Modelo de Documentação: O modelo de texto da wiki do GitHub pode ser reutilizado para criar uma documentação detalhada para o Thunder Stock, incluindo seções como "Instalação", "Guia de Uso" e "Contribuição". <br>

Ferramentas de Integração do GitHub: As ferramentas e recursos de integração do GitHub podem ser utilizados para integrar o Thunder Stock ao ambiente de desenvolvimento, facilitando o versionamento do código e a colaboração entre desenvolvedores. <br>

Práticas de Gerenciamento de Mudanças: As práticas e ferramentas de gerenciamento de mudanças do GitHub podem ser adaptadas para o Thunder Stock, garantindo uma gestão eficiente das alterações no sistema e a manutenção da estabilidade e escalabilidade. <br>

Análise de Desempenho e Monitoramento: Ferramentas de monitoramento de desempenho e análise de dados do GitHub podem ser incorporadas ao Thunder Stock para monitorar e analisar o desempenho do sistema, identificando áreas de melhoria e otimização. <br>
