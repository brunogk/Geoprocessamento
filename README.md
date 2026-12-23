🛠️ Arquitetura do Fluxo de Trabalho (Workflow)
O projeto é executado de forma sequencial através de 15 etapas cruciais divididas em três fases principais:

Fase 1: Aquisição e Processamento Geoespacial (Google Earth Engine)
Configuração e Segurança: Inicialização da API do GEE de forma segura via gerenciador de segredos (Secrets do Colab), impedindo a exposição de chaves privadas.
Definição da Área de Estudo e Amostras: Delimitação espacial da Fazenda Canguiri e geração de pontos amostrais georreferenciados contendo medições do solo.
Processamento Sentinel-2: Aplicação de máscaras de nuvens estritas e cálculo do NDVI anual. Criação de um filtro espectral dinâmico para isolar pixels puramente de Solo Exposto (onde o vigor vegetativo é mínimo: 
N
D
V
I
<
0.25
NDVI<0.25).
Modelagem de Relevo (Predritores Topográficos): Extração de variáveis geomorfométricas de micro e macro-relevo utilizando o MDE NASADEM (30m):
Altitude e Declividade.
TPI (Índice de Posição Topográfica): Identificação de cristas, vales e encostas.
TWI (Índice de Umidade Topográfica): Modelagem da propensão ao acúmulo de água no relevo.
Dados Bioclimáticos: Integração de variáveis climáticas globais de temperatura e precipitação do banco WorldClim.
Integração em Stack Multibanda: União de todos os rasters ópticos, topográficos e climáticos em um único arquivo de imagem de alta resolução (10m) amostrado espacialmente nos pontos.
Fase 2: Análise Exploratória de Dados (EDA)
Análise de Correlação: Identificação estatística dos preditores mais fortemente associados à variação espacial do solo. No nosso caso, as variáveis topográficas (Altitude) e bioclimáticas apresentaram correlação dominante de até 
∣
r
∣
=
0.50
∣r∣=0.50 com os teores de argila.
Fase 3: Modelagem Preditiva & Otimização (Machine Learning)
Seleção de Algoritmos: Implementação de três paradigmas robustos baseados em árvores e regras de decisão para regressão:
Random Forest (Algoritmo de bagging de referência).
XGBoost (Gradiente boosting de alta performance).
Cubist (Algoritmo especialista de regras M5 que ajusta equações lineares locais para cada cenário do terreno).
Otimização de Hiperparâmetros via Validação Cruzada: Varredura sistemática (GridSearchCV) utilizando K-Fold de 5 partições para evitar vazamento de dados (data leakage) e maximizar a generalização.
Tratamento de Multicolinearidade: Eliminação automática de variáveis altamente correlacionadas entre si (
∣
r
∣
>
0.9
∣r∣>0.9), simplificando o modelo e mantendo-o parcimonioso.
Importância das Variáveis por Permutação: Avaliação do impacto real de cada variável nos dados de teste embaralhando-as individualmente. O modelo apontou a Altitude e a Curvatura do relevo como as variáveis físicas mais críticas na inferência preditiva.
Mapeamento Final: Aplicação espacial do modelo selecionado (o campeão Cubist) pixel-a-pixel sobre o raster da fazenda, gerando um GeoTIFF preditivo pronto para importação direta no QGIS ou ArcGIS.
📈 Resultados e Algoritmo Campeão
Após o ajuste fino de hiperparâmetros, o algoritmo Cubist consagrou-se campeão, atingindo o menor erro médio quadrático de validação cruzada (RMSE: ~13.03 g/kg), provando ser o mais apto a lidar com as descontinuidades espaciais e a transição gradual dos atributos do solo no relevo paranaense.
