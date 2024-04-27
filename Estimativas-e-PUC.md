<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20estimativasEPUC.png?raw=true" alt="logo"/>
</div> <br>

## 💼 Estimativas e PUC 💼

# Pontos de UC

Tabela completa

| UC | tipo de interação | Regras do negocio | entidades | Tipos de manipulação| Total PNAs | Coeficiente | PA | DA | PUC |
|---|---|---|---|---|---|---|---|---|---|
|uc001 - gera métricas| 3 | 2 | 3 | 1 | 9 | 1 | 9 | 23 | 5,75 |
|uc002 - atualizar preços do produto| 3 | 1 | 1 | 3 | 8 | 1 | 8 | 23 | 5,1 |
|uc003 - cadastra produto| 3 | 1 | 2 | 2 | 8 | 1 | 8 | 23 | 5,1 |
|uc004 - realiza pedido| 1 | 1 | 3 | 2 | 7 | 1 | 7 | 23 | 4,47 |
|uc005 - notifica fornecedor| 1 | 2 | 1 | 1 | 5 | 1 | 5 | 23 | 3,19 |
|uc006 - atualizar imagem do produto| 3 | 1 | 1 | 3 | 8 | 1 | 8 | 23 | 5,1 |
|uc007 - atualizar quantidade do estoque| 3 | 1 | 1 | 3 | 8 | 1 | 8 | 23 | 5,1 |
|Total| 17 | 9 | 12 | 15 | 53 | - | 53 | - | 33,81 |

Calculando os valores dos PUCs usando o valor do DA=23, não 18 como calculado mais abaixo.

Valores
Calcule o esforço, prazo e custo do projeto levando em consideração: tamanho da equipe, valor hora de trabalho = $80,00, jornada de trabalho de 8 horas e uma estimativa de 20horas por PUC.

PA = PNA\*C = total 52

PUC = (PA\*DA)/36 = total 33,81

levando em consideração 20 horas por PUC e 8 horas semanais, o projeto levará **676 horas**, ou cerca de **85 dias divididos para 2 pessoas**, o que dá cerca de **43 dias até a conclusão**.

O custo estimado do projeto, levando em consideração o tempo e valor da hora de trabalho, será de R$54.080,00.

# Dimensões 

Dimensão Organizacional: 4 <br>
Dimensão de infraestrutura de desenvolvimento: 3 <br>
Dimensão da equipe: 1 <br>
Dimensão da tecnologia: 3 <br>
Dimensão de processo: 2 <br>
Dimensão de negócio: 5 <br>

Soma = 18
Coeficiente = 1

# Detalhamento por UC

| UC: | uc001 - gera métricas |
|---|---|
| Tipo de interação: | Complexa (Interface gráfica) |
| Regras de negócio: | 2: O estoque precisa ter produtos cadastrados; O lojista precisa ter habilitado o módulo de métricas |
| Entidades: | 3: Pedidos, Produtos, Caixa |
| Tipo de manipulação: | Leitura - 1 |

| UC: | uc002 - atualizar preço do produto |
|---|---|
| Tipo de interação: | Complexa (Interface gráfica) |
| Regras de negócio: | 1: O estoque precisa ter um produto cadastrado |
| Entidades: | 1: Produto |
| Tipo de manipulação: | Atualizar - 3 |

| UC: | uc003 - cadastra produto |
|---|---|
| Tipo de interação: | Complexa (Interface gráfica) |
| Regras de negócio: | 1: O lojista precisa estar logado no estoque correto |
| Entidades: | 2: Produto, Fornecedor |
| Tipo de manipulação: | Criar - 2 |

| UC: | uc004 - realiza pedido |
|---|---|
| Tipo de interação: | Simples (API) |
| Regras de negócio: | 2: O estoque precisa ter um produto e um fornecedor cadastrados |
| Entidades: | 4: Pedido, Produto, Fornecedor, Caixa |
| Tipo de manipulação: | Criar - 2 |

| UC: | uc005 - notifica fornecedor |
|---|---|
| Tipo de interação: | Simples (API) |
| Regras de negócio: | 2: O estoque precisa ter um fornecedor cadastrado; Um pedido precisa ter sido realizado |
| Entidades: | 1: Fornecedor |
| Tipo de manipulação: | Leitura - 1 |

| UC: | uc006 - atualizar imagem do produto |
|---|---|
| Tipo de interação: | Complexa (Interface Gráfica) |
| Regras de negócio: | 1: O estoque precisa ter um produto cadastrado |
| Entidades: | 1: Produto |
| Tipo de manipulação: | Atualizar - 3 |

| UC: | uc007 - atualizar quantidade do estoque |
|---|---|
| Tipo de interação: | Complexa (Interface Gráfica) |
| Regras de negócio: | 1: O estoque precisa ter um produto cadastrado |
| Entidades: | 1: Produto |
| Tipo de manipulação: | Atualizar - 3 |
