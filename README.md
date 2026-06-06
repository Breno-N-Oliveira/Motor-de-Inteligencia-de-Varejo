# Trabalho: Motor de Inteligência de Varejo - PoC

## Estrutura do Projeto
- `models.py`: Contém a classe abstrata `ModeloAnalitico` e a implementação `ChurnModel`.
- `data_manager.py`: Gerenciamento de dados massivos com PySpark.
- `recommender.py`: Sistema de recomendação baseado em grafos.

## Como executar
1. Instale as dependências: `pip install pyspark wordcloud networkx`.
2. Execute o notebook principal ou chame as classes via scripts Python.

## Tecnologias
- Python (POO)
- PySpark (Big Data)
- Scikit-learn (ML)
- NetworkX (Grafos)
- WordCloud (NLP)

## Saídas do Projeto
- Matriz de confusão do modelo preditivo
- WordCloud dos comentários dos clientes
- Grafo de recomendação de produtos
