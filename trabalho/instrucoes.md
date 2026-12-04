# Instruções

1. Todos os grupos devem rodar **sua MH ponto-a-ponto (e variantes) e sua MH populacional (e variantes) para todas as instâncias**;
2. **Condição de parada única para todas as instâncias e todos os grupos**: #facilidades (número que aparece no nome da instância) segundos;
3. **Todos os grupos devem rodar cada instância 10 vezes para cada MH** (ponto-a-ponto e populacional) com sementes distintas; e 
4. **Todos os grupos devem reportar minimamente, para cada instância**:
    - BIni (melhor solução inicial encontrada pela heurística construtiva, considerando as 10 rodadas);
    - Best (melhor valor encontrado por cada MH, considerando as 10 rodadas);
    - Gap = [(BIni - Best)/Best]x100%
    - Max (maior valor encontrado por cada MH, considerando as 10 rodadas);
    - AvgV (valor médio encontrado por cada MH considerando as 10 rodadas); e
    - StdV (desvio padrão dos valores para cada MH considerando as 10 rodadas).

Exemplo (os números não fazem sentido, é apenas para ilustrar o tipo de tabela resumo):

==========================================================

TABELA COMPARATIVA DE MÉTRICAS DE DESEMPENHO PARA 10 RODADAS

==========================================================

Inst   |  MH  |     BIni     |      Best     |    Gap   |      Max      |     Avg      |  Std   | AvgT

------------------------------------------------------------------------------

I_50  |  SA  |  1524.00  |  1466.00  |  3.96%  |  1512.00  |  1498.80  |  11.50 | 51.2

I_50  |  GA  |  1604.00  |  1480.00  |  8.38%  |  1598.00 |  1819.80  |  17.49 | 50.8

==========================================================
