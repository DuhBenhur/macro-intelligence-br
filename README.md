# 🇧🇷 Sistema de Inteligência Macroeconômica (Brasil 2026)

> **Forecasting Híbrido (XGBoost + LSTM) & Análise com GenAI Local**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-CUDA-red)
![XGBoost](https://img.shields.io/badge/XGBoost-GPU-green)
![Status](https://img.shields.io/badge/Status-Concluído-success)

### 🎯 Sobre o Projeto
Este projeto vai além da predição numérica tradicional. O objetivo foi criar um sistema de suporte à decisão econômica capaz de interpretar a volatilidade do mercado brasileiro.

O pipeline consome dados em tempo real do Banco Central, executa uma "batalha de modelos" para encontrar a melhor aderência estatística e utiliza um Agente de IA (LLM rodando localmente) para traduzir a matemática em estratégias de alocação de ativos e gestão de risco para investidores e empresários.

---

### 👨‍💻 Contexto & Motivação Pessoal
Este repositório representa a convergência da minha base acadêmica com minha jornada contínua de especialização técnica.

Após concluir meu **MBA em Data Science & Analytics pela USP/ESALQ**, decidi aprofundar meus conhecimentos em Deep Learning utilizando como guia a obra de referência *"Mãos à Obra com Aprendizado de Máquina"* (Aurélien Géron).

Embora a literatura clássica muitas vezes foque em Keras/TensorFlow, desafiei-me neste projeto a implementar a camada de Deep Learning (LSTM) utilizando **PyTorch**. O objetivo foi duplo:
1.  **Versatilidade:** Dominar os dois principais frameworks de Deep Learning do mercado.
2.  **Performance:** Explorar a otimização de tensores via CUDA (GPU) para séries temporais financeiras.

Além disso, integrei uma camada de **GenAI Local** (via LM Studio) para simular como a IA Generativa pode atuar como um "Copiloto Estratégico", transformando métricas brutas (RMSE, Feature Importance) em inteligência de negócio acionável.

---

### 🛠️ Tech Stack & Arquitetura
O projeto foi estruturado simulando um ambiente de produção real (MLOps):

* **Fonte de Dados:** API Oficial do Banco Central (SGS) via `python-bcb`.
* **Feature Engineering:** Construção de lags, médias móveis e proxies de produtividade (PIB Per Capita).
* **Modelagem Híbrida (Auto-Selection):** Implementei uma competição automática entre:
    * **Gradient Boosting (XGBoost):** Otimizado para dados tabulares e decisão baseada em regras.
    * **Deep Learning (Multivariate LSTM):** Redes Recorrentes via PyTorch para captura de sequências complexas.
* **Validação:** Time Series Cross-Validation (5 Folds) para garantir robustez temporal e evitar overfitting.
* **GenAI Layer:** Integração com LM Studio (Llama-3/Mistral) para geração de relatórios contextualizados.

---

### 🧠 A Lógica de Decisão
O sistema não assume qual modelo é o melhor a priori. O script executa uma **Batalha de Validação**:

1.  Treina o XGBoost e a LSTM em 5 janelas de tempo distintas.
2.  Calcula o RMSE (Root Mean Squared Error) médio de ambos.
3.  **Veredito Automático:** O sistema escolhe a arquitetura vencedora para realizar a projeção final.
    * *Nota:* Nos testes recentes, o XGBoost demonstrou maior estabilidade para a volumetria de dados atual (~160 meses), enquanto a LSTM serviu como benchmark para captura de não-linearidades.

---

### 🚀 Como Executar

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/macro-intelligence-br.git](https://github.com/seu-usuario/macro-intelligence-br.git)