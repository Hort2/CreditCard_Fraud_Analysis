# 💳 Análise de Detecção de Fraudes em Transações Financeiras

Este projeto tem como objetivo analisar transações financeiras para identificar padrões associados a fraudes. Através de técnicas de análise de dados, buscamos compreender o comportamento das transações fraudulentas e extrair insights que possam auxiliar sistemas de detecção de fraude.

---

## 📊 Dataset

O dataset contém transações de cartões de crédito com variáveis anonimizadas, incluindo:

- Tempo da transação  
- Valor da transação  
- Variáveis transformadas (V1 a V28)  
- Variável alvo (`Class`):
  - 0 → Transação normal  
  - 1 → Transação fraudulenta  

---

## 🎯 Objetivos do Projeto

- Realizar análise exploratória de dados (EDA)  
- Identificar padrões em transações fraudulentas  
- Analisar variáveis relevantes para detecção de fraude  
- Gerar insights com aplicação no contexto de negócio  

---

## 🔍 Principais Análises

### 📌 Distribuição das Classes
- O dataset apresenta forte desbalanceamento  
- Fraudes representam menos de 1% das transações  

---

### 📌 Análise dos Valores das Transações
- A maioria das transações ocorre em valores baixos  
- Fraudes não se limitam a valores altos  

---

### 📌 Correlação com Fraude
- Algumas variáveis apresentam maior associação com a ocorrência de fraude  
- Destaque para variáveis como **V17** e **V14**  

---

### 📌 Análise de Variáveis Relevantes
- **V17** e **V14** mostram clara separação entre fraude e normal  
- Indicam forte potencial para identificação de padrões anômalos  

---

### 📌 Análise Temporal
- A ocorrência de fraudes varia ao longo do tempo  
- Não há um padrão consistente → comportamento imprevisível  

---

## 💡 Principais Insights

- A detecção de fraude é um problema altamente desbalanceado  
- O valor da transação, isoladamente, não é suficiente para identificar fraudes  
- Variáveis específicas apresentam alto poder de diferenciação  
- A fraude não segue um padrão temporal fixo  
- A análise combinada de múltiplas variáveis é essencial  

---

## 🛠️ Tecnologias Utilizadas

- Python  
- Pandas  
- Matplotlib  
- NumPy  
- Seaborn  

---

## 🚀 Possíveis Evoluções

- Aplicação de modelos de Machine Learning  
- Criação de sistema de classificação de fraude  
- Implementação de pipeline de dados  
- Deploy de modelo em ambiente real  

---

## 📌 Conclusão

Este projeto demonstra como a análise exploratória de dados pode ser utilizada para identificar padrões relevantes em fraudes financeiras. Os resultados mostram que a detecção de fraude exige uma abordagem multifatorial, combinando diferentes variáveis e técnicas analíticas.

---

## 👨‍💻 Autor

Desenvolvido por **Enzo Ramos**  
Estudante de Engenharia de Software | Focado em Dados e Tecnologia