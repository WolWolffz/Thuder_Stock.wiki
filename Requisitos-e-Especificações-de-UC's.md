requisitos não funcionais
- Ser capaz de gerar relatórios com base em períodos
- Ser modular (apenas funções escolhidas pelo usuários são utilizadas/disponibilizadas)
- Ser generalista (compátivel com qualquer modelo de loja de vestuário)
- Ser capaz de lidar com múltiplas transaçoes/operações simultaneamente
- Ser escalável e expansível do ponto de vista do cliente utilizador do sistema (lojista)

### UCO 01 - Cadastrar ContaCliente
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 01 |
| Atores | Cliente |
| Sumário | O cliente pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em realizar cadastro | 2 - Sistema apresenta ao ator opção para realizar um cadastro. |
| 3 - Ator informa os dados necessários no formulário apresentado e confirma.| 4 - Sistema analisa validade dos dados, criando a conta e mandando confirmação de e-mail para o ator|
| 5 - Ator confirma o e-mail. | 6 - Sistema libera funções de contratação para o usuário. |