# Metaheurísticas para Otimização Combinatória

Trabalho computacional da disciplina **CPS783 – Metaheurísticas para Otimização Combinatória** (mestrado, UFRJ).

O objetivo é resolver o **Problema de Localização de Facilidades Capacitadas com Conflitos** (CFLP com conflitos) usando uma metaheurística ponto-a-ponto (**GRASP**) e uma populacional (**PSO**), e comparar as duas em um protocolo experimental comum.

## O problema

Dado um conjunto de facilidades `J` (cada uma com capacidade e custo fixo de abertura) e um conjunto de clientes `I` (cada um com uma demanda), decide-se:

- quais facilidades abrir (`y_j ∈ {0,1}`);
- quanto cada facilidade envia a cada cliente (`x_ij ∈ ℤ⁺`).

O objetivo é **minimizar custo fixo + custo de transporte**, com as restrições:

- a demanda de cada cliente é atendida integralmente (um cliente pode ser atendido por várias facilidades, ou seja, múltiplas fontes);
- a capacidade de cada facilidade aberta não é excedida;
- **pares de clientes conflitantes não podem ser atendidos pela mesma facilidade**.

```
min  Σ_j f_j·y_j + Σ_i Σ_j c_ij·x_ij
s.a. Σ_j x_ij = d_i                     ∀ i ∈ I
     Σ_i x_ij ≤ s_j·y_j                 ∀ j ∈ J
     x_ij = 0  ou  x_kj = 0             ∀ (i,k) conflitantes, ∀ j ∈ J
     y_j ∈ {0,1},  0 ≤ x_ij ≤ d_i inteiro
```

A formulação completa, a linearização dos conflitos e a análise de complexidade estão em [`notebooks/00_problem.ipynb`](notebooks/00_problem.ipynb). O enunciado original está em [`trabalho/enunciado.md`](trabalho/enunciado.md).

## Estrutura do repositório

```
.
├── notebooks/
│   ├── 00_problem.ipynb            # formulação matemática, exemplo toy, limites inferiores
│   ├── 01_read_instance.ipynb      # leitura das instâncias .txt e conversão para .npz
│   ├── 02_initial_solution.ipynb   # heurística construtiva gulosa e verificador de viabilidade
│   ├── 03_grasp.ipynb              # GRASP: construção com RCL, busca local (VND), Numba, paralelismo
│   └── SA_Mochila_0_1.ipynb        # exemplo de aula: Simulated Annealing para a mochila 0-1
├── data/
│   ├── raw/                        # instâncias originais (.txt)
│   └── processed/                  # instâncias convertidas para .npz (geradas pelo notebook 01)
├── trabalho/                       # enunciado, instruções de entrega e descrição da solução gulosa
├── aulas/                          # slides das aulas
├── material_complementar/          # artigos de referência
├── pyproject.toml
└── uv.lock
```

A pasta `results/` (CSV das rodadas e soluções salvas) é gerada pelos notebooks e não é versionada.

## Instâncias

| Instância | Facilidades | Clientes | Pares conflitantes |
|-----------|------------:|---------:|-------------------:|
| `toy`     |    4 |   10 |       3 |
| `I_50`    |   50 |  115 |     383 |
| `I_100`   |  100 |  253 |   1 718 |
| `I_150`   |  150 |  345 |   3 447 |
| `I_200`   |  200 |  479 |   6 292 |
| `I_250`   |  250 |  601 |   9 750 |
| `I_300`   |  300 |  705 |  13 701 |
| `I_400`   |  400 | 1012 |  27 635 |
| `I_500`   |  500 | 1277 |  43 632 |
| `I_600`   |  600 | 1483 |  59 477 |
| `I_700`   |  700 | 1733 |  83 291 |
| `I_800`   |  800 | 2020 | 109 668 |
| `I_900`   |  900 | 2159 | 126 847 |
| `I_1000`  | 1000 | 2305 | 142 457 |

## Métodos

### Heurística construtiva gulosa ([`02`](notebooks/02_initial_solution.ipynb))

Abre facilidades pela melhor relação custo fixo/capacidade até cobrir a demanda total e aloca cada cliente respeitando capacidade residual e conflitos. Um verificador independente confere todas as restrições e foi testado com soluções propositalmente inválidas.

### GRASP ([`03`](notebooks/03_grasp.ipynb))

- **Construção:** gulosa-aleatória, com Lista Restrita de Candidatos controlada por `α` e um passo de reparo quando a construção não consegue atender toda a demanda.
- **Busca local (VND)** sobre quatro vizinhanças:
  - N1: realocar demanda de um cliente para outra facilidade;
  - N2: trocar alocações entre clientes;
  - N3: fechar uma facilidade;
  - N4: abrir uma facilidade.
- **Desempenho:** vizinhanças compiladas com **Numba** e uma versão **paralela** com vários processos, cada um com sua própria semente.

### PSO

Metaheurística populacional, desenvolvida pela outra metade do grupo (em andamento).

## Protocolo experimental

Segue [`trabalho/instrucoes.md`](trabalho/instrucoes.md):

- **Parada:** limite de tempo igual ao número de facilidades da instância, em segundos (por exemplo, 50 s para `I_50`);
- **10 rodadas** por instância e por metaheurística, com sementes distintas (1 a 10);
- **Métricas:** `BIni` (melhor solução construtiva), `Best`, `Gap = (BIni − Best)/Best × 100%`, `Max`, `AvgV`, `StdV` e tempo médio.

## Como executar

Requer Python ≥ 3.13 e [uv](https://docs.astral.sh/uv/).

```bash
uv sync                                  # cria o .venv e instala as dependências
uv run --with jupyter jupyter lab        # abre os notebooks
```

Ordem sugerida: `00` → `01` (gera `data/processed/*.npz`) → `02` → `03`.

Dependências principais: `numpy`, `numba`, `matplotlib` e `gurobipy`.
