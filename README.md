# 🇧🇷 Sistema de Inteligência Macroeconômica (Brasil 2026)

> **Forecasting Híbrido (XGBoost + LSTM) & Análise com GenAI Local**

### 🎯 Sobre o Projeto
Desenvolvi este projeto com um objetivo claro: ir além da simples predição numérica e criar um sistema de suporte à decisão econômica. Em um cenário volátil como o brasileiro, investidores e gestores precisam de mais do que gráficos; precisam de contexto.

Este pipeline consome dados em tempo real do Banco Central, testa múltiplas arquiteturas de Machine Learning para encontrar a melhor aderência aos dados atuais e utiliza um Agente de IA (LLM rodando localmente) para traduzir a matemática em estratégias de alocação de ativos e gestão de risco.

---

### 🛠️ Tech Stack & Arquitetura
O projeto foi estruturado simulando um ambiente de produção real:

* **Fonte de Dados:** API Oficial do Banco Central (SGS) via `python-bcb`.
* **Feature Engineering:** Construção de lags, médias móveis e proxies de produtividade (PIB Per Capita).
* **Modelagem Híbrida (The Battle):** Implementei uma competição automática entre:
    * **Gradient Boosting (XGBoost):** Otimizado para dados tabulares e decisão baseada em regras.
    * **Deep Learning (Multivariate LSTM):** Redes Recorrentes via PyTorch para captura de sequências complexas e não-lineares.
* **Validação:** Time Series Cross-Validation (5 Folds) para garantir robustez temporal.
* **Explainability (XAI):** Análise de Feature Importance para abrir a "caixa preta" do modelo.
* **GenAI Layer:** Integração com LM Studio (Llama-3/Mistral) para geração de relatórios "human-like".

---

### 🧠 A Lógica de Decisão (Auto-ML)
Um diferencial deste projeto é que ele não assume qual modelo é o melhor a priori. O script executa uma **Batalha de Validação**:

1.  Treina o XGBoost e a LSTM em 5 janelas de tempo distintas.
2.  Calcula o RMSE (Root Mean Squared Error) médio de ambos.
3.  **Veredito Automático:** O sistema escolhe a arquitetura vencedora para realizar a projeção final.
    * *Nota:* Nos testes recentes, o XGBoost demonstrou maior estabilidade para a volumetria de dados atual (~160 meses), superando a LSTM em eficiência computacional e precisão.

---

### 📊 Resultados e Visualização
O sistema gera um **Cone de Volatilidade**, projetando não apenas o valor esperado do IBC-Br (Atividade Econômica), mas também a margem de risco crescente ao longo do tempo (6 meses à frente).

Além disso, o Agente de IA contextualiza a previsão com base em 3 pilares:
1.  **Tendência:** (Expansão ou Contração).
2.  **Custo do Dinheiro:** Juro Real Ex-Ante.
3.  **Drivers:** Quais variáveis (ex: Dólar, Inércia) estão "dirigindo" a economia.

---

### 🚀 Como Executar

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/macro-intelligence-br.git](https://github.com/seu-usuario/macro-intelligence-br.git)