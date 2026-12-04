# O Problema: Localização de Facilidades Capacitadas considerando Conflitos

O problema clássico de Localização de Facilidades Capacitadas (CFLP, na sigla em inglês) 
consiste em selecionar facilidades a serem abertas/construídas para atender clientes. 
As restrições referem-se aos clientes, cuja demanda deve ser integralmente atendida, 
e à capacidade das facilidades, que não pode ser excedida. 
Consideraremos a versão de múltiplas fontes do problema, na qual 
cada cliente pode ser atendido por mais de uma facilidade. 
A função objetivo, que deve ser minimizada, consiste na soma dos custos fixos de abertura 
das facilidades e dos custos variáveis de transporte (cliente, facilidade).

A este problema tradicional, adicionaremos a restrição de que certos pares de clientes 
não podem ser atendidos pela mesma facilidade. 
Essa restrição modela situações reais em que os clientes possuem demandas conflitantes 
(por exemplo, componentes químicos que devem ficar bem longe um do outro).

Seja J um conjunto de facilidades tal que cada facilidade j ∈ J possua uma Capacidade_j 
e um CustoFixo_j de abertura/ativação. 
Seja I um conjunto de clientes tal que cada cliente i possui uma Demanda_i, 
que deve ser totalmente atendida por uma ou mais facilidades. 
Há também um CustoTransporte_{ij}, que representa o custo unitário de transportar mercadorias 
da facilidade j para o cliente i. 
Por fim, é fornecido um conjunto de pares de clientes conflitantes: 
para cada (i1, i2) pertencente ao conjunto ParesConflitantes, 
os clientes i1 e i2 não podem ser atendidos pela mesma facilidade.

- Variáveis de decisão:
(i)  Variáveis ​​inteiras não negativas x_{ij}, 
     que representam a quantidade de mercadorias transportadas da facilidade j para o cliente i; e 
(ii) Variáveis ​​binárias y_j, 
     que determinam se uma facilidade j será aberta (y_j = 1) ou não (y_j = 0).
- Formulação matemática:
Min Sum_{j \in J} CustoFixo_j y_j + Sum_{i \in I, j \in J} CustoTransporte_{ij} x_{ij}
s.a.
    Sum_{j \in J} x_{ij} =  Demanda_i, para todo cliente i \in I
    Sum_{I \in I} x_{ij} <= Capacidade_j y_j, para toda facilidade j \in J
    x_{ij} = 0 OU x_{kj} = 0, para todo par de clientes (i,k) com conflito e para toda facilidade j
    y_j \in {0, 1}, para toda facilidade j
    0 <= x_{ij} \in Z^+ <= d_i, para todo cliente i e para toda facilidade j

Todos os valores de entrada são inteiros não negativos (\in Z^+).
