# Previsão de Solubilidade Molecular

Projeto introdutório de Machine Learning que utiliza propriedades moleculares para prever a solubilidade de compostos (`logS`). O desenvolvimento e a análise estão disponíveis no notebook [`first-project.ipynb`](first-project.ipynb).

## Sobre o projeto

O conjunto de dados possui 1.144 amostras e quatro variáveis de entrada:

- `MolLogP`: coeficiente de partição da molécula;
- `MolWt`: peso molecular;
- `NumRotatableBonds`: número de ligações rotacionáveis;
- `AromaticProportion`: proporção de átomos aromáticos.

A variável-alvo é `logS`, que representa a solubilidade molecular. Os dados são divididos em 80% para treino e 20% para teste.

## Modelos avaliados

- Regressão Linear;
- Random Forest Regressor.

Os modelos são comparados pelas métricas MSE (Erro Quadrático Médio) e R².

| Modelo | MSE de teste | R² de teste |
|---|---:|---:|
| Regressão Linear | 1,0207 | 0,7892 |
| Random Forest | 1,4077 | 0,7092 |

Neste experimento, a Regressão Linear apresentou o melhor desempenho no conjunto de teste.

## Tecnologias utilizadas

- Python;
- Jupyter Notebook;
- pandas;
- NumPy;
- scikit-learn;
- Matplotlib.

## Como executar

1. Clone este repositório e acesse a pasta do projeto.
2. Instale as dependências:

   ```bash
   pip install pandas numpy scikit-learn matplotlib jupyter
   ```

3. Inicie o Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Abra e execute o arquivo [`first-project.ipynb`](first-project.ipynb).

> O conjunto de dados é carregado diretamente de uma URL pública, portanto é necessário ter acesso à internet durante a execução.

## Fonte dos dados

O notebook utiliza o conjunto de dados de solubilidade de Delaney disponibilizado no repositório público do [Data Professor](https://github.com/dataprofessor/data).
