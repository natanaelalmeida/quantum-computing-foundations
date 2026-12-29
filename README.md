# Análise dos fundamentos físicos da computação quântica e sua evolução para modelos matemáticos e computacionais

Repositório com os cálculos de apoio ao Trabalho de Conclusão de Curso (TCC) de **Natanael Santos de Almeida**, Bacharelado em Física, UNINTER.

## Conteúdo

O notebook [`TCC Calculos.ipynb`](TCC%20Calculos.ipynb) refaz as contas do artigo e do resumo expandido:

1. **Interferência:** efeito de uma fase relativa no resultado da medição.
2. **Correlação em duas bases:** estado de Bell comparado a uma mistura clássica.
3. **Comparação com frequências publicadas:** distância de variação total entre o modelo ideal e os dados.
4. **Busca de Grover entre oito opções:** uma rodada do algoritmo, com análise do arredondamento, do número de medições e da variação amostral.
5. **Coerência e contraste:** decaimento ilustrativo do contraste no experimento de Ramsey.
6. **Memória quântica e correção de erros:** redução do erro por ciclo a partir de resultados publicados.

Os cálculos com vetores e probabilidades consideram o modelo ideal. Nada foi executado em equipamento quântico: os dados experimentais vêm dos artigos citados.

## Como executar

Os resultados já estão salvos no notebook e podem ser lidos diretamente no GitHub. Para recalculá-los, é preciso ter Python 3.9 ou superior e o Jupyter. Os cálculos usam apenas a biblioteca padrão do Python.

```bash
git clone https://github.com/natanaelalmeida/quantum-computing-foundations.git
cd quantum-computing-foundations
pip install notebook
jupyter notebook "TCC Calculos.ipynb"
```

Execute as células em ordem.

## Principais referências

- Nielsen e Chuang (2010), [*Quantum Computation and Quantum Information*](https://www.cambridge.org/highereducation/books/quantum-computation-and-quantum-information/01E10196D0A682A6AEFFEA52D53BE9AE)
- Grover (1996), [algoritmo de busca quântica](https://dl.acm.org/doi/10.1145/237814.237866)
- Jesus et al. (2021), [Revista Brasileira de Ensino de Física](https://www.scielo.br/j/rbef/a/qRcz9vCVfYMv4J4rDjKqLtP/?lang=pt)
- Krantz et al. (2019), [arXiv:1904.06560](https://arxiv.org/abs/1904.06560)
- Google Quantum AI (2023), [Nature](https://www.nature.com/articles/s41586-022-05434-1)
- Google Quantum AI and Collaborators (2025), [Nature](https://www.nature.com/articles/s41586-024-08449-y)
