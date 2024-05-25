
<div style="allign:center;">
<img src="https://github.com/WolWolffz/Thuder_Stock/blob/main/Banners/banner%20logo.png?raw=true" alt="logo"/>
</div> <br>


# Serviço: Gerenciar Estoque

## 📑 Métricas de Monitoramento 📑 
* M1 - Tempo de Atualização entre Estoque e BD; 
* M2 - Status de Informações/Interações do Estoque Simultâneo a Operação;
* M3 - Quantidade de Operações de Diferentes Lojistas Simultaneamente;

## ⚠️ Alertas ⚠️
* M1.A - Alertar a equipe de suporte caso a requisição de alteração e a sua conclusão tenham um intervalo maior que 3 segundos em mais de 10% do total de lojistas utilizadores do sistema num intervalo de 30 minutos.
* M2.A - Alertar a equipe de suporte caso: 1- Haja perca de pacotes em mais de 10% das requisições de comunicação; 2- Haja a parada total de um ou mais serviços.  
* M3.A - Alertar a equipe de suporte caso a quantidade de pacotes exceda 90% do máximo estipulado para a infra do sistema de serviço.

## 📈 Incidências 📈

* M1.I - Uma quantidade excessiva de requisições pode gerar problemas de gargalo no sistema, ocasionando no aumento do tempo de atualização entre estoque e BD.
* M2.I - Um congestionamento na comunicação com o banco de dados pode tornar outros serviços que o utilizam indisponíveis. Problemas na rede da infra podem também gerar percas de pacote.
* M3.I - Uma quantidade maior que a limite de dados na rede dos serviços podem gerar problemas de perca de pacotes, aumento no tempo de resposta e bloquear a interação entre serviços e serviço-BD

## 📚​ Ações Corretivas 📚​

* M1.AC - Verificar a integridade da execução dos serviços e do BD para determinar escopo da resolução. Se for do escopo do sistema, criar outras instâncias de execução dos serviços e realizar reavaliação da infra do sistema. Se não, alertar lojistas afetados sobre possível problemas em suas infras locais.
* M2.AC - Instanciar novas threads de execução para os serviços do sistema e banco de dados e redirecionar o trafego de maneira particionada, a fim de manter o serviço disponível.
* M3.AC - Criar temporariamente outra instância do banco de dados no ambiente de hospedagem, a fim de lidar com o excesso de chamadas.

## 💵​ Métricas de Negócio 💵​

* MN1 - Velocidade na Operação, cortando caminhos manuais como por exemplo requisitar manufatura ao  fornecedor. 
* MN2 - Diminuição de investimento para a compra do produto, selecionando apenas módulos que irá de fato utilizar na operação.
* MN3 - Facilidade de analise dos produtos para o aumento da compra de estoque de emergências apenas com as peças necessárias 
* MN4 - Sugestão de impulsionamentos de produtos mais vendidos, sendo analisado pelas métricas, tendo uma operação mais assertivas.