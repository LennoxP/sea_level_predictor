# 🌊 Sea Level Predictor

Este projeto é parte do currículo de Ciência de Dados da [freeCodeCamp](https://www.freecodecamp.org/). O objetivo é analisar dados históricos do nível médio global do mar desde 1880 e prever a elevação do nível do mar até o ano de 2050.

---

## 📌 Objetivo

Utilizando **Pandas**, **Matplotlib** e **SciPy**, você irá:

- Visualizar a tendência histórica da elevação do nível do mar.
- Utilizar **regressão linear** para prever o nível do mar até o ano de **2050**, baseado em:
  - Todos os dados desde 1880
  - Apenas os dados a partir de 2000

---

## 📁 Dataset

- Arquivo: `epa-sea-level.csv`
- Fonte: [EPA - U.S. Environmental Protection Agency](https://www.epa.gov/climate-indicators)
- Período: **1880 a 2014**
- Colunas principais:
  - `Year`: Ano da medição
  - `CSIRO Adjusted Sea Level`: Nível do mar ajustado (em polegadas)

---

## 🧪 Etapas do Projeto

### 1. 📥 Carregamento de Dados

- Leitura do arquivo `epa-sea-level.csv` usando `pandas.read_csv`.

---

### 2. 📈 Gráfico de Dispersão (Scatter Plot)

- Eixo X: `Year`
- Eixo Y: `CSIRO Adjusted Sea Level`
- Ferramenta: `matplotlib.pyplot.scatter`

---

### 3. 📉 Regressão Linear (1880–2014)

- Usar `scipy.stats.linregress` para calcular a linha de tendência.
- Traçar a **linha de regressão linear** estendida até **2050**.

---

### 4. 📉 Regressão Linear (2000–2014)

- Criar uma nova linha de tendência apenas com os dados a partir do ano 2000.
- Traçar essa linha até o ano **2050**, para comparar a taxa de elevação recente.

---

### 5. 🖼️ Visualização

- Título: `Rise in Sea Level`
- Eixo X: `Year`
- Eixo Y: `Sea Level (inches)`

---

## 🧪 Testes

- Os testes estão no arquivo `test_module.py`
- Eles são importados no `main.py` para fácil execução e verificação da saída.

---

## 🛠️ Requisitos

Instale as bibliotecas com:

```bash
pip install pandas matplotlib scipy

