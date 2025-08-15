# Telecom X - Análise de Churn de Clientes

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-1.5.3-green?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12.2-orange?logo=seaborn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 📌 Descrição do Projeto
Este projeto analisa a **evasão de clientes (Churn)** da **Telecom X**, buscando identificar padrões de comportamento, serviços contratados e características dos clientes que influenciam o cancelamento do serviço. A análise fornece **insights estratégicos** para reduzir churn e aumentar a retenção.

---

## 💻 Conteúdo do Repositório
- **Notebook de Análise (`TelecomX_Churn_Analysis.ipynb`)**  
  Inclui:
  - Importação e normalização dos dados.
  - Limpeza e tratamento de variáveis.
  - Análise exploratória (EDA) com gráficos e visualizações.
  - Cálculo de métricas, como faturamento diário (`contas_diarias`).
  - Conclusões e recomendações baseadas nos dados.

- **Dataset (`TelecomX_Data.json`)**: Dados originais para análise.

- **Visualizações**: Boxplots, barplots e gráficos de pizza para entendimento de padrões de evasão.

---

## 📊 Principais Insights
- Clientes com **contratos mensais** têm maior risco de churn (~42%).  
- Pagamentos por **cheque eletrônico** apresentam maior evasão (~45%).  
- Clientes com **tempo de contrato maior** e **total gasto elevado** tendem a permanecer.  
- Diferenças por gênero são pequenas, mas podem complementar segmentações.

---

## 💡 Recomendações
1. Incentivar migração para **contratos anuais ou bienais** com benefícios.  
2. Melhorar processos de **pagamento eletrônico** e oferecer alternativas seguras.  
3. Criar **programas de fidelidade** para clientes com menor tempo de contrato ou menor gasto.  
4. Monitorar clientes com perfil de risco (contrato curto + baixo gasto) para ações proativas.

---

## 🛠 Tecnologias Utilizadas
- **Python 3**  
- **Pandas & NumPy** – manipulação de dados  
- **Matplotlib & Seaborn** – visualização de dados  
- **Jupyter Notebook / Google Colab** – ambiente de execução  

