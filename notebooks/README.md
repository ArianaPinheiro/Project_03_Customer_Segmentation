# Segmentação de Clientes Atacadistas (Clustering)

##  Visão Geral do Projeto
Este projeto aplica técnicas de Aprendizado Não Supervisionado para segmentar clientes de um atacado com base em seus hábitos de compra anual. O objetivo é identificar perfis distintos de clientes para permitir estratégias de marketing e retenção personalizadas.

##  Insights de Negócio e Engenharia de Atributos
Após aplicar o Método do Cotovelo, definimos **3 clusters** como o número ideal para equilibrar granularidade e ação de negócio:
1. **Cluster de Alto Volume (Geral):** Clientes com gastos massivos em todas as categorias, especialmente *Grocery* e *Detergents_Paper*. Provavelmente grandes redes de varejo ou supermercados.
2. **Cluster de Produtos Frescos:** Clientes com gasto desproporcionalmente alto em *Fresh*. Perfil típico de grandes restaurantes, hotéis ou distribuidores de alimentos.
3. **Cluster de Pequeno/Médio Porte:** Gastos moderados e equilibrados, representando mercearias de bairro ou pequenos cafés.

##  Stack Tecnológica
- **Linguagem:** Python 3.11
- **Manipulação de Dados:** Pandas, NumPy
- **Visualização:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (K-Means, StandardScaler, PCA para visualização 2D)
- **Ambiente:** Jupyter Notebook (VS Code)

##  Estrutura do Projeto
```text
Project_03_Customer_Segmentation/
├── data/
│   └── raw/
│       └── wholesale_customers.csv
├── models/
│   ├── kmeans_customers.pkl
│   └── scaler_customers.pkl
├── notebooks/
│   └── 01_EDA_and_Clustering.ipynb
└── README.md
```

##  Resultados do Modelo
- **Algoritmo:** K-Means com k=3.
- **Pré-processamento:** Dados escalonados com `StandardScaler` para garantir que variáveis de maior magnitude não dominassem o cálculo de distância.
- **Visualização:** Redução de dimensionalidade via PCA (2 componentes) para plotar os clusters em um gráfico 2D, facilitando a interpretação visual da separação dos grupos.

## Como Rodar o Projeto
1. Clone este repositório.
2. Crie um ambiente virtual e instale as dependências:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Abra o notebook `01_EDA_and_Clustering.ipynb` e execute as células em ordem.