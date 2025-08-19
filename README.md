# README – Projeto Telecom X 2.0: Previsão de Churn

## Visão Geral

O projeto **Telecom X 2.0** tem como objetivo prever a evasão (churn) de clientes utilizando técnicas de Machine Learning. Com base em dados históricos, os modelos identificam quais clientes têm maior probabilidade de cancelar serviços, permitindo ações estratégicas de retenção.

## Tecnologias e Bibliotecas Utilizadas

* **Python 3.x**
* **Pandas, NumPy** – manipulação e análise de dados
* **Matplotlib, Seaborn** – visualização de dados
* **Scikit-learn** – pré-processamento, modelagem e métricas
* **XGBoost** – modelo de classificação avançado
* **Ipywidgets** – interatividade no Colab
* **Google Colab** – ambiente de execução

## Estrutura do Projeto

1. **Importação de Bibliotecas** – importação de todas as bibliotecas necessárias.
2. **Carregamento dos Dados** – upload do CSV com informações dos clientes.
3. **Pré-processamento**

   * Tratamento de valores ausentes
   * Conversão de variáveis categóricas em numéricas (Label Encoding)
   * Normalização de variáveis numéricas (StandardScaler)
4. **Separação de Features e Target** – divisão do dataset em X (features) e y (target)
5. **Treinamento de Modelos**

   * Logistic Regression
   * Random Forest
   * XGBoost
6. **Avaliação de Modelos**

   * Acurácia
   * F1-Score
   * ROC-AUC
   * Matriz de Confusão
   * Relatório de Classificação
7. **Visualizações**

   * Curvas ROC
   * Curvas Precision-Recall
   * Importância das variáveis (Random Forest e XGBoost)
8. **Interatividade** – widget para selecionar modelo e visualizar métricas e gráficos dinamicamente.
9. **Conclusões Estratégicas** – insights baseados nos resultados dos modelos.

## Funcionalidades Principais

* Previsão de churn de clientes
* Interatividade para análise dinâmica dos modelos
* Visualização de métricas e gráficos completos
* Identificação das variáveis mais importantes
* Insights estratégicos para retenção de clientes

## Resultados Esperados

* Modelos treinados e validados com métricas claras
* Identificação de fatores críticos para churn, como tenure, tipo de plano e serviços adicionais
* Capacidade de monitoramento em tempo real e ação preventiva

## Conclusão

O projeto **Telecom X 2.0** fornece uma solução preditiva robusta para antecipar a evasão de clientes e apoiar decisões estratégicas. A implementação no Colab, com interatividade e visualizações completas, facilita a análise e apresentação dos resultados.

---

**Autor:** Gabriel Bosso da Silva
**Data:** Agosto 2025
