# José André Ramos · Ciência de Dados

**Analista de Dados Sênior** com foco em ciência de dados. Trabalho do dado bruto à decisão: coleta, tratamento, modelagem, análise, machine learning e visualização.

[LinkedIn](https://www.linkedin.com/in/jos%C3%A9-andr%C3%A9-ramos-b25981222/) · [Portfólio](https://andrejarp.github.io/)

## O que eu faço

| Frente | Na prática |
|---|---|
| Ciência de dados | Análise exploratória, clusterização, redução de dimensionalidade e previsão |
| Engenharia de dados | Pipelines em Python, modelo estrela e carga sem duplicação no PostgreSQL |
| BI e visualização | Dashboards em Power BI e Qlik Cloud |
| Automação | Coleta de dados e rotinas com Python, Playwright, Selenium e VBA |

## Projeto em destaque: [combustiveis-brasil](https://github.com/andrejarp/combustiveis-brasil)

Preços de combustíveis no Brasil, de ponta a ponta, com dados públicos da ANP e do IBGE: cerca de 3,33 milhões de registros, de jan/2023 a nov/2026. [Abrir o painel interativo](https://andrejarp.github.io/combustiveis-brasil/docs/painel/).

| Pergunta | Método |
|---|---|
| Que perfis de mercado existem entre os municípios? | KMeans e PCA, com avaliação por silhouette (3 grupos, separação fraca) |
| Onde o mercado é concentrado? | Índice HHI por município |
| Quando o etanol compensa? | Paridade semanal com a gasolina, por estado |
| Dá para prever o preço da semana seguinte? | Gradient boosting, teste separado por data e comparado a um modelo ingênuo |

**Engenharia:** ingestão automatizada, limpeza com testes em pytest, modelo estrela no PostgreSQL e 14 notebooks de análise.

![Mercado: prêmio de bandeira, concentração e dispersão de preços](https://raw.githubusercontent.com/andrejarp/combustiveis-brasil/main/docs/imagens/powerbi_pagina5_mercado.png)

## Stack

| Área | Ferramentas |
|---|---|
| Linguagens | Python, SQL, VBA, PowerShell |
| Análise e machine learning | pandas, scikit-learn, Jupyter |
| Dados e BI | PostgreSQL, Power BI, Qlik Cloud |
| Automação | Playwright, Selenium |

## Como eu trabalho

Começo pela pergunta de negócio, valido com dado real, comparo o modelo com uma referência simples e declaro as limitações.
