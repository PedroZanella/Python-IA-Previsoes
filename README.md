# Python-IA-Previsoes

## 📋 Desafio Proposto

O projeto consiste em desenvolver um modelo de **Inteligência Artificial** para prever o **Score de Crédito** dos clientes de um banco.

O objetivo é analisar todos os clientes do banco e, com base nessa análise, criar um modelo que consiga ler as informações do cliente e classificar automaticamente o score de crédito em:
- **Good** (Bom)
- **Standard** (OK)
- **Poor** (Ruim)

## 🛠️ Ferramentas Utilizadas

- **Python** - Linguagem de programação principal
- **Pandas** - Manipulação e análise de dados
- **Scikit-learn** - Biblioteca de Machine Learning
  - `LabelEncoder` - Codificação de variáveis categóricas
  - `train_test_split` - Divisão dos dados em treino e teste
  - `RandomForestClassifier` - Modelo de Árvore de Decisão
  - `KNeighborsClassifier` - Modelo KNN (Vizinhos mais próximos)
  - `accuracy_score` - Métrica de avaliação de acurácia

## 📊 Resultados Obtidos

Foram testados dois modelos de classificação:

| Modelo | Descrição |
|--------|-----------|
| **Random Forest** | Árvore de Decisão |
| **KNN** | K-Nearest Neighbors (Vizinhos mais próximos) |

### Conclusão

O modelo **Random Forest (Árvore de Decisão)** apresentou a melhor acurácia e foi escolhido como o modelo final para fazer previsões de score de crédito em novos clientes.

## 📁 Arquivos do Projeto

- `clientes.csv` - Base de dados dos clientes para treinamento
- `novos_clientes.csv` - Base de dados de novos clientes para previsão
- `inicial.ipynb` - Notebook com o desenvolvimento do projeto
