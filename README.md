# deteccao_fraude_cartao
Detecção de Fraude em Transações de Cartão de Crédito
Este notebook implementa um pipeline completo de Machine Learning para detecção de fraudes em transações reais de cartão de crédito, um problema clássico de dados altamente desbalanceados (apenas ~0,17% das transações são fraudes).

Etapas do Projeto
Exploração (Explore): Carregamento direto via URL, análise inicial e verificação do desbalanceamento.
Preparação (Prepare): Transformação logarítmica (np.log1p) no valor (Amount), padronização (StandardScaler) e divisão estratificada (stratify).
Treinamento (Train): Regressão Logística (baseline), Random Forest (class_weight='balanced') e XGBoost.
Avaliação (Evaluate): Relatório de classificação, Curva ROC e Curva Precisão-Recall (foco na classe minoritária).
Ajuste (Tune): Pipeline com padronização + modelo, ajuste de limiar de decisão (0.5 -> 0.3) e GridSearchCV otimizando para Recall.
Explicabilidade (Explain): Importância das variáveis e análise com SHAP.
Evolução (Extra): Comparação entre Undersampling e Oversampling (SMOTE).
