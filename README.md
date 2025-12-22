# Análise Exploratória e Estatística de Fatores Associados ao Diabetes

O diabetes é uma doença crônica grave na qual os indivíduos perdem a capacidade de regular efetivamente os níveis de glicose no sangue e pode levar a uma redução na qualidade de vida e na expectativa de vida.

O Sistema de Vigilância de Fatores de Risco Comportamentais (BRFSS) é uma pesquisa telefônica relacionada à saúde que é coletada anualmente pelo CDC (Centro de Controle e Prevenção de Doenças dos Estados Unidos). A cada ano, a pesquisa coleta respostas de milhares de americanos sobre comportamentos de risco relacionados à saúde, condições crônicas de saúde e o uso de serviços preventivos. Para este projeto, foi utilizado conjunto de dados disponível no Kaggle para o ano de 2015.

O objetivo principal deste estudo é realizar uma Análise Exploratória de Dados (EDA) e análises estatísticas inferenciais para identificar padrões e associações entre fatores demográficos, socioeconômicos, comportamentais e de saúde relacionados ao diagnóstico de diabetes.

<p align="center">
  <img src="relatorios/imagens/diabetes.jpg" alt="Análise de Diabetes" width="600">
</p>

## Organização do projeto

```
├── .gitignore         <- Arquivos e diretórios a serem ignorados pelo Git
├── ambiente.yml       <- O arquivo de requisitos para reproduzir o ambiente de análise
├── LICENSE            <- Licença de código aberto (MIT)
├── README.md          <- Documentação principal do projeto
|
├── dados              <- Arquivos de dados para o projeto
|
|
├── notebooks          <- Jupyter Notebooks
│
|   └──src             <- Código-fonte para uso neste projeto
|      │
|      ├── __init__.py  <- Torna um módulo Python
|      ├── config.py    <- Configurações básicas do projeto
|      └── estatistica.py  <- Funções criadas especificamente o projeto
|
├── referencias        <- Dicionários de dados
|
├── imagens         <- Imagens utilizadas no projeto
```

## Configuração do ambiente

1. Clone do repositório:

    ```bash
    git clone git@github.com:AlineLimaa/projeto_teste.git


2. Crie um ambiente virtual para o seu projeto utilizando o `conda`:

   ```bash
    conda env create -f ambiente.yml --name estatistica_diabetes

3. Ative o ambiente:

   ```bash
    conda activate nome_do_ambiente


## A base contém variáveis relacionadas a

O dicionário de dados completo pode ser consultado em: [Cline aqui](referencias/01_dicionario_de_dados.md).

* Características demográficas
* Condições socioeconômicas
* Hábitos e comportamentos de saude
* Doenças crônicas e comorbidades

A variável alvo do projeto é o diagnóstico de diabetes.

## Metodologia de Análise

Foram realizadas as seguintes etapas:

* Limpeza, tradução e padronização das variáveis
* Identificação de variáveis binárias, categóricas e numéricas
* Análise exploratória por meio de visualizações estratificadas pela variável alvo
* Avaliação de assimetria (skewness) e normalidade das distribuições
* Aplicação de testes estatísticos adequados:
    * Kolmorogov-Smirnov
    * Levene
    * Teste t (para comparação)
    * Mann-Whitney U
    * Qui-quadrado de independência
* Análise de correlação utilizando o coeficiente de Spearman
* Visualização das correlações por meio de heatmap

## Resumo dos principais resultados

* Foram identificadas diferenças estatisticamente significativas entre indivíduos com e sem diabetes em variáveis como idade, IMC e saúde geral.

* As distribuições das variáveis numéricas apresentaram forte assimetria, justificando o uso de testes não paramétricos.

* O teste do qui-quadrado indicou associação significativa entre o diagnóstico de diabetes e todas as variáveis categóricas analisadas, incluindo fatores socioeconômicos, comportamentais e de saúde.

* Observou-se um gradiente socioeconômico consistente, com maior prevalência de diabetes em indivíduos com menor escolaridade e renda.

* A análise de correlação de Spearman revelou, em sua maioria, correlações fracas a moderadas, com alguns indícios de relações estruturais entre variáveis categóricas.

Os resultados reforçam a natureza multifatorial do diabetes e fornecem uma base consistente para etapas futuras de modelagem preditiva e seleção de variáveis.