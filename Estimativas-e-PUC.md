<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20estimativasEPUC.png?raw=true" alt="logo"/>
</div> <br>

## 💼 Estimativas e PUC 💼

# Pontos de UC

Tabela completa

| UC | tipo de interação | Regras do negocio | entidades | Tipos de manipulação| Total PNAs | Coeficiente | PA | DA | PUC |
|---|---|---|---|---|---|---|---|---|---|
|uc001 - gera métricas| 3 | 2 | 3+ | 1 | 9 | 1 | 9 | 18 | 4,5 |
|uc002 - Atualizar Especificações do Estoque| 3 | 1 | 2 | 3 | 9 | 1 | 9 | 18 | 4,5 |
|uc003 - cadastra produto| 3 | 1 | 2 | 2 | 8 | 1 | 8 | 18 | 4 |
|uc004 - realiza pedido| 1 | 1 | 3 | 2 | 7 | 1 | 7 | 18 | 3,5 |
|uc005 - confirma recebimento| 1 | 1 | 1 | 3 | 6 | 1 | 6 | 18 | 3 |
|Total| 13 | 6 | 11 | 11 | 39 | - | 39 | - | 19,5 |

Calculando os valores dos PUCs usando o valor do DA=23

Valores
Calcule o esforço, prazo e custo do projeto levando em consideração: tamanho da equipe, valor hora de trabalho = $80,00, jornada de trabalho de 8 horas e uma estimativa de 20horas por PUC.

PA = PNA\*C = 39

PUC = (PA\*DA)/36 = 19,5

levando em consideração 20 horas por PUC e 8 horas semanais, o projeto levará **390 horas**, ou cerca de **49 dias divididos para 2 pessoas**, o que dá cerca de **25 dias até a conclusão**.

O custo estimado do projeto, levando em consideração o tempo e valor da hora de trabalho, será de R$31.200,00.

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
| Regras de negócio: | 2 |
| Entidades: | 3+ |
| Tipo de manipulação: | Leitura - 1 |

| UC: | uc002 - Atualizar Especificações do Estoque |
|---|---|
| Tipo de interação: | Complexa (Interface gráfica) |
| Regras de negócio: | 1 |
| Entidades: | 2 |
| Tipo de manipulação: | Atualizar - 3 |

| UC: | uc003 - cadastra produto |
|---|---|
| Tipo de interação: | Complexa (Interface gráfica) |
| Regras de negócio: | 1 |
| Entidades: | 2 |
| Tipo de manipulação: | Criar - 2 |

| UC: | uc004 - realiza pedido |
|---|---|
| Tipo de interação: | Simples (API) |
| Regras de negócio: | 1 |
| Entidades: | 4 |
| Tipo de manipulação: | Criar - 2 |

| UC: | uc005 - confirma recebimento |
|---|---|
| Tipo de interação: | Simples (API) |
| Regras de negócio: | 1 |
| Entidades: | 1 |
| Tipo de manipulação: | Atualizar - 3 |
