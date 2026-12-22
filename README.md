# Detecção de Ocupação de Salas com Sensores IoT

## O projeto em um minuto

- **Pergunta:** dá para saber se uma sala está ocupada só com sensores de temperatura, umidade, luz e CO2?
- **Resultado:** o modelo escolhido (KNN com K=5) acertou 99,29% das 4.112 leituras de teste. Responder sempre "vazia" acertaria 76,9%.
- **Limite:** treino e teste foram sorteados entre leituras do mesmo período, feitas minuto a minuto, e o K foi escolhido pelo resultado no próprio conjunto de teste. Em outros dias a acurácia pode ser menor.
- **Como ver sem instalar nada:** o [notebook](deteccao_ocupacao.ipynb) abre direto no GitHub, com as tabelas e os gráficos já calculados.

Projeto Avaliativo do curso Integração de IA com Dados (SCTEC Aperfeiçoar).

## O problema

Um prédio com sensores IoT precisa saber se uma sala está ocupada ou vazia, para desligar o ar-condicionado e a iluminação quando não há ninguém e gastar menos energia. Este projeto treina e compara dois modelos de classificação, KNN e Árvore de Decisão, que fazem essa previsão a partir das leituras dos sensores.

A variável alvo é `Occupancy`: 1 para sala ocupada e 0 para sala vazia.

## Vídeo de apresentação

Vídeo de 4 minutos e 25 segundos com o objetivo do projeto, a demonstração do notebook, como executar, a organização das branches, as escolhas técnicas e as melhorias: [assistir no Google Drive](https://drive.google.com/file/d/1LjJwRcqk_I-smpqTj84NXvEXPVK1Ej2q/view?usp=sharing).

## Base de dados

Occupancy Detection Dataset, do UCI Machine Learning Repository, na versão disponibilizada no enunciado do projeto. O arquivo fica em `data/occupancy_completo.csv` e tem 20.560 leituras, de 02/02/2015 a 18/02/2015.

Licença da base: Creative Commons Attribution 4.0 International (CC BY 4.0), conforme a página do conjunto no UCI. Autor: Luis Candanedo. DOI: https://doi.org/10.24432/C5X01N.

| Coluna | Significado |
|---|---|
| `date` | data e hora da leitura (não entra no modelo) |
| `Temperature` | temperatura do ambiente, em °C |
| `Humidity` | umidade relativa do ar, em % |
| `Light` | luminosidade, em Lux |
| `CO2` | concentração de CO2, em ppm |
| `HumidityRatio` | razão de umidade, derivada da temperatura e da umidade |
| `Occupancy` | alvo: 0 = sala vazia, 1 = sala ocupada |

## Técnicas utilizadas

Todo o código está no notebook `deteccao_ocupacao.ipynb`, dividido nas 7 fases do enunciado:

1. Análise exploratória (EDA): dimensões, tipos, `describe()`, histogramas, gráfico de barras das classes e mapa de calor com a correlação de Pearson.
2. Limpeza e tratamento: verificação de duplicados e de valores faltantes, imputação pela mediana (validada com NaN simulados em uma cópia da base) e boxplots para os outliers.
3. Feature engineering: nova coluna `razao_co2_luz = CO2 / (Light + 1)`.
4. Divisão em treino (80%) e teste (20%) com `stratify=y` e `random_state=42`.
5. Escalonamento com `StandardScaler` só para o KNN, com `fit_transform` no treino e `transform` no teste. A árvore usa os dados sem escala.
6. Ajuste de hiperparâmetros: `n_neighbors` no KNN e `max_depth` na árvore, comparando a acurácia de treino e de teste para achar overfitting.
7. Avaliação da acurácia no teste e veredito final.

```mermaid
flowchart LR
    A[CSV dos sensores] --> B[EDA]
    B --> C[Limpeza]
    C --> D[Feature engineering]
    D --> E[Treino 80% e teste 20%]
    E --> F[StandardScaler]
    F --> G[KNN]
    E --> H[Árvore de Decisão]
    G --> I[Acurácia no teste]
    H --> I
```

## Resultados

As classes são desbalanceadas: 76,9% das leituras são de sala vazia. Um modelo que sempre respondesse "vazia" já acertaria 76,9%, então esse é o valor de comparação.

KNN (dados escalonados):

| K | Acurácia no treino | Acurácia no teste |
|---|---|---|
| 1 | 100,00% | 99,17% |
| 3 | 99,64% | 99,27% |
| 5 | 99,53% | 99,29% |
| 7 | 99,45% | 99,20% |
| 9 | 99,39% | 99,15% |
| 11 | 99,29% | 99,08% |

Árvore de Decisão (dados sem escala):

| max_depth | Acurácia no treino | Acurácia no teste |
|---|---|---|
| 2 | 99,01% | 98,78% |
| 3 | 99,03% | 98,83% |
| 5 | 99,17% | 98,78% |
| 10 | 99,70% | 98,81% |
| None | 100,00% | 98,78% |

O overfitting aparece no KNN com K=1 e na árvore com `max_depth` 10 e None: a acurácia de treino chega perto de 100% e a de teste não acompanha.

Modelo escolhido: KNN com K=5, com 99,29% de acurácia no teste, contra 98,83% da árvore com `max_depth=3`. A diferença é pequena (0,46 ponto percentual). A árvore continua sendo uma boa opção quando for preciso explicar as regras da decisão, e ela não precisa de escalonamento.

## Tecnologias

- Python 3.12
- pandas 3.1.1 e numpy 2.5.5: leitura e tratamento dos dados
- matplotlib 3.11.2 e seaborn 0.13.2: gráficos
- scikit-learn 1.9.1: `train_test_split`, `StandardScaler`, `KNeighborsClassifier`, `DecisionTreeClassifier` e `accuracy_score`
- Jupyter Notebook (notebook 7.6.5)
- Git e GitHub para o versionamento

## Como executar

Precisa do Python 3.12 e do Git. No terminal (comandos do Windows):

```bash
git clone https://github.com/gobels2/Projeto-Avaliativo-Integracao-IA-com-Dados-SCTEC.git
cd Projeto-Avaliativo-Integracao-IA-com-Dados-SCTEC
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook deteccao_ocupacao.ipynb
```

Com o notebook aberto, use o menu Run > Run All Cells. A base é lida pelo caminho relativo `data/occupancy_completo.csv`, então o Jupyter precisa ser aberto a partir da pasta do projeto.

No Windows, clone o projeto em uma pasta de caminho curto (por exemplo `C:\projetos`). O Jupyter instala arquivos de nome longo, e em uma pasta muito funda o `pip install` pode falhar pelo limite de 260 caracteres do Windows.

## Estrutura do repositório

```text
Projeto-Avaliativo-Integracao-IA-com-Dados-SCTEC/
├── data/
│   └── occupancy_completo.csv   # base de dados
├── deteccao_ocupacao.ipynb      # notebook com as 7 fases
├── requirements.txt             # bibliotecas com versão fixa
└── README.md
```

## Organização no Git

A `develop` concentra o trabalho. Cada etapa foi feita em uma branch `feature/...` criada a partir da `develop` e entrou por Pull Request. No final, a `develop` foi para a `main`. As branches não foram apagadas.

| Branch | Objetivo |
|---|---|
| `feature/estrutura-projeto` | requirements, base de dados e notebook inicial |
| `feature/fase1-eda` | análise exploratória |
| `feature/fase2-limpeza` | duplicados, valores faltantes e outliers |
| `feature/fase3-feature-engineering` | criação da coluna `razao_co2_luz` |
| `feature/fase4-divisao-treino-teste` | separação de X e y e divisão estratificada |
| `feature/fase5-escalonamento` | StandardScaler para o KNN |
| `feature/fase6-hiperparametros` | testes de K e de max_depth |
| `feature/fase7-avaliacao` | acurácia final e veredito |
| `feature/readme` | documentação |
| `feature/link-video` | link do vídeo de apresentação |

## Melhorias que podem ser aplicadas

- Separar treino e teste por período. As leituras são feitas minuto a minuto, e no sorteio aleatório leituras vizinhas caem nos dois conjuntos, o que pode deixar a acurácia mais alta do que seria com dados de outro dia.
- Escolher K e `max_depth` com validação cruzada, em vez de comparar direto com o conjunto de teste.
- Avaliar também a matriz de confusão, a precisão e o recall. As classes são desbalanceadas e os dois erros custam diferente: desligar o ar com gente na sala é pior do que deixar ligado com a sala vazia.
- Testar os modelos sem `Humidity` ou sem `HumidityRatio`, que têm correlação de 0,93 entre si.
- Salvar o modelo final com joblib para usar em um sistema de automação.

## Autor e referências

Projeto individual de Leo Gobel (GitHub: [gobels2](https://github.com/gobels2) · LinkedIn: [leogobel](https://www.linkedin.com/in/leogobel)) para o curso Integração de IA com Dados - T1 (SCTEC Aperfeiçoar), mentor Felipe Rodrigues Souza.

Referências consultadas:

- UCI Machine Learning Repository, Occupancy Detection Dataset: https://archive.ics.uci.edu/dataset/357/occupancy+detection
- Aulas e slides do curso (pipeline de Machine Learning, métricas, vazamento de dados e divisão estratificada).
- Repositórios das aulas: https://github.com/Desenvolvimento-IA-Analise-Preditiva-T1/introducao-machine-learning e https://github.com/Desenvolvimento-IA-Analise-Preditiva-T1/scikit-learn-pipeline
- Documentação do scikit-learn: https://scikit-learn.org/stable/
- Documentação do pandas: https://pandas.pydata.org/docs/
- Documentação do seaborn: https://seaborn.pydata.org/
