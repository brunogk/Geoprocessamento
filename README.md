# Mapeamento Digital de Solos por Inteligência Artificial e Google Earth Engine

Este repositório contém o pipeline completo para a modelagem preditiva de propriedades físicas do solo (teor de argila em g/kg) na **Fazenda Canguiri (Pinhais/PR)**, pertencente à Universidade Federal do Paraná (UFPR). 

O projeto combina o poder do processamento de Big Data geoespacial na nuvem com o **Google Earth Engine (GEE)** e o ajuste fino de algoritmos avançados de **Machine Learning** em Python.

---

## 🗺️ Visão Geral do Fluxo de Trabalho (Workflow)

O ecossistema do projeto divide-se em três etapas principais integradas de forma sequencial:

[Google Earth Engine] (Sentinel-2, NASADEM, WorldClim) │ ▼ [Extração & Amostragem] ──> Matriz de Regressão Consolidada (.csv) │ ▼ [Machine Learning] ──> Validação Cruzada K-Fold ──> Modelo Otimizado (Cubist) │ ▼ [Mapeamento Espacial] ──> Geração de GeoTIFF Preditivo (Pronto para QGIS)


### 1. Processamento e Fusão de Dados Geoespaciais (GEE)
* **Sentinel-2**: Filtragem temporal anual, aplicação de máscara de nuvens (SCL) e isolamento de pixels de **Solo Exposto** através de filtro de vigor vegetativo ($NDVI < 0.25$).
* **Modelagem Topográfica (NASADEM 30m)**: Extração de variáveis de relevo fundamentais no Mapeamento Digital de Solos (MDS):
  * Altitude, Declividade e Curvatura do Terreno.
  * **TPI** (Índice de Posição Topográfica) para classificação geomorfológica.
  * **TWI** (Índice de Umidade Topográfica) para mapear a propensão ao acúmulo hídrico.
* **Dados Climatológicos (WorldClim)**: Coleta de variáveis de temperatura média e precipitação anual.

### 2. Análise Exploratória e Seleção de Atributos
* Geração automatizada da matriz de dados de solo combinando amostras e covariáveis.
* **Análise de Correlação**: Identificação da dominância da Altitude ($r = 0.50$) e Temperatura ($r = -0.39$) no comportamento espacial do solo.
* **Tratamento de Multicolinearidade**: Eliminação automática de variáveis redundantes com alto grau de correlação linear ($|r| > 0.9$).

### 3. Engenharia de Machine Learning e Otimização
O projeto avalia competitivamente três algoritmos robustos baseados em árvores e regras de regressão:
1. **Random Forest** (Regressor por Bagging)
2. **XGBoost** (Gradiente Boosting de Alto Desempenho)
3. **Cubist** (Modelos M5 baseados em Regras Lineares Locais)

---

## 📊 Resultados e Desempenho dos Modelos

A busca de hiperparâmetros por validação cruzada espacial do tipo **5-Fold** no conjunto de treino revelou que o algoritmo **Cubist** obteve a melhor performance e generalização:

| Modelo | RMSE (Validação Cruzada) | Parâmetros Otimizados |
| :--- | :---: | :--- |
| **Cubist** | **13.03** | `n_committees: 1`, `neighbors: 9` |
| **Random Forest** | 14.58 | `max_features: 0.33`, `min_samples_leaf: 5` |
| **XGBoost** | 15.70 | `learning_rate: 0.03`, `max_depth: 4` |

A técnica de **Importância por Permutação** indicou a **Altitude** e a **Curvatura** como as covariáveis mais decisivas para a assertividade do mapeamento.

---

## 📦 Estrutura dos Arquivos Gerados
Após a execução completa, os seguintes produtos são exportados diretamente para o Google Drive:
* `/geo_ia/tabela_regressao.csv`: Matriz consolidada de dados tabulares pronto para modelagem.
* `/geo_ia/stack_P1_portfolio.tif`: Imagem multibanda unindo todas as covariáveis espaciais.
* `/geo_ia/mapa_argila_P2_portfolio.tif`: **GeoTIFF final preditivo** contendo o mapa espacial contínuo de argila pronto para visualização no **QGIS** ou **ArcGIS**.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Google Earth Engine API** (`ee`)
* **Geemap** (Visualização interativa de mapas)
* **Scikit-Learn** (Mecanismo de ML, split, imputação e métricas)
* **XGBoost** & **Cubist**
* **Rasterio** (Manipulação e gravação de arquivos de matriz geoespaciais)
* **Pandas**, **Numpy**, **Matplotlib**
