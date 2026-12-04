# Geração de Solução Inicial Viável Gulosa

A geração da solução inicial gulosa funciona da seguinte forma: o algoritmo abre facilidades, uma a uma, até que a soma das capacidades das facilidades abertas seja maior ou igual à demanda total de todos os clientes.

1. **Escolha da facilidade a ser aberta: aquela com a melhor relação CustoFixo/Capacidade, ou seja, a mais barata por unidade de capacidade.**
2. Verificar se posso/devo atender o cliente i com a facilidade aberta j:
    - O cliente i ainda tem demanda não atendida?
    - A facilidade j ainda tem capacidade sobrando?
    - Verificação de Conflito: o cliente i não pode ter conflito com qualquer cliente que já esteja sendo atendido pela facilidade j.
3. Fazer a alocação: calcular o quanto pode ser enviado da facilidade j para o cliente i: min{demanda não atendida de i, capacidade residual de j}.