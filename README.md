# Análise Preditiva de Evasão de Clientes (Churn) da Telecom X
## 📄 Descrição do Projeto
Este projeto tem como objetivo analisar os dados de clientes da empresa de telecomunicações "Telecom X" para identificar os principais fatores que levam à evasão (churn). Através da análise exploratória de dados e da construção de modelos de machine learning, buscamos entender o perfil dos clientes que cancelam seus serviços e desenvolver um sistema capaz de prever essa evasão, permitindo que a empresa tome medidas proativas para retenção.

Foram desenvolvidos e avaliados dois modelos preditivos: Regressão Logística e Árvore de Decisão.

## 📊 Análise Exploratória de Dados (EDA)
A análise inicial dos dados revelou insights importantes sobre o comportamento dos clientes e sua relação com a evasão:

Taxa de Evasão: A base de dados possui uma taxa de evasão de 26,5%, indicando que mais de um quarto dos clientes cancelaram seus serviços.

Correlação com a Evasão:

Tempo de Contrato: Clientes com contratos mais curtos, especialmente os mensais (Month-to-month), apresentam uma taxa de evasão significativamente maior.

Gasto Total: Clientes que evadem tendem a ter um gasto total acumulado menor, sugerindo que são clientes mais recentes ou com planos mais básicos.

Gasto Mensal: Foi observada uma correlação positiva entre o gasto mensal e a evasão, indicando que clientes com faturas mensais mais altas são mais propensos a cancelar.

Figura 1: Matriz de correlação entre as variáveis numéricas.

Figura 2: Boxplots comparando Tempo de Contrato e Gasto Total para clientes que evadiram e não evadiram.

## 🤖 Modelagem Preditiva
Para prever a evasão, os dados foram divididos em conjuntos de treino (70%) e teste (30%). Dois modelos de classificação foram treinados e avaliados:

1. Regressão Logística
Este modelo foi escolhido por sua eficiência e interpretabilidade. As variáveis numéricas foram normalizadas (StandardScaler) para garantir que todas tivessem a mesma escala, otimizando o desempenho do modelo.

2. Árvore de Decisão
Este modelo foi selecionado por sua capacidade de capturar relações não-lineares e por ser facilmente visualizado e interpretado. Foi treinado utilizando apenas as variáveis numéricas originais (não normalizadas).

## 📈 Resultados e Avaliação
Os modelos foram avaliados no conjunto de teste usando métricas de Acurácia, Precisão, Recall e F1-Score.

Métrica	Regressão Logística	Árvore de Decisão
Acurácia	0.8069	0.7383
Precisão	0.6651	0.4983
Recall	0.5227	0.5227
F1-Score	0.5854	0.5102

Exportar para as Planilhas
O modelo de Regressão Logística apresentou um desempenho superior em Acurácia, Precisão e F1-Score, sendo o modelo recomendado para prever a evasão de clientes.

## 🔑 Principais Fatores de Evasão
A análise dos coeficientes do modelo de Regressão Logística e da importância das variáveis na Árvore de Decisão destacou os seguintes fatores como os mais influentes na decisão de um cliente evadir:

Tempo de Contrato: O fator mais impactante. Clientes com contratos mensais são muito mais propensos a cancelar.

Gasto Mensal: Faturas mensais mais altas estão positivamente correlacionadas com a evasão.

Gasto Total: Clientes com um histórico de gastos totais mais baixo têm maior probabilidade de sair.

Serviços Adicionais: A ausência de serviços como Suporte Técnico e Backup Online está associada a uma maior taxa de churn.

Forma de Pagamento: Clientes que utilizam cheque eletrônico como forma de pagamento apresentam uma taxa de evasão maior.

## 🎯 Estratégias de Retenção Propostas
Com base nos resultados, as seguintes estratégias são recomendadas para reduzir a evasão de clientes:

Incentivar Contratos de Longo Prazo: Criar campanhas e oferecer descontos para que clientes de planos mensais migrem para contratos anuais ou bianuais.

Revisar a Estrutura de Preços: Analisar os planos com alto custo mensal, especialmente os de fibra óptica, e verificar se o valor percebido pelo cliente justifica o preço.

Promover Serviços de Valor Agregado: Oferecer pacotes promocionais ou períodos de teste para serviços como Suporte Técnico e Backup Online, que demonstraram aumentar a retenção.

Otimizar a Experiência de Pagamento: Investigar possíveis problemas de usabilidade ou insatisfação com o método de pagamento por cheque eletrônico e incentivar a migração para métodos com menor taxa de evasão, como cartão de crédito (débito automático).

Programas de Fidelidade: Desenvolver programas de recompensa para clientes com base no tempo de contrato e no gasto total, aumentando o engajamento e a lealdade.

## Conclusão

Este projeto demonstrou com sucesso a aplicação de técnicas de análise de dados e machine learning para gerar insights acionáveis sobre a evasão de clientes. O modelo de Regressão Logística se mostrou uma ferramenta eficaz para identificar clientes com alto risco de cancelamento, permitindo que a Telecom X implemente estratégias de retenção direcionadas e baseadas em dados.


