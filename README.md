# Módulo 35 - Cross Validation

Este repositório contém o exercício prático referente ao Módulo 35, focando na aplicação de técnicas de **Validação Cruzada (Cross-Validation)**.

## Sobre o Exercício (`MOD_35_EXERCICIO.ipynb`)

O objetivo do exercício é prever a ocorrência de incêndios (variável alvo `Fire_Alarm`) com base em variáveis ambientais coletadas por sensores IoT.

### Resumo das Etapas Realizadas:
1. **Preparação dos Dados:** Carregamento do dataset `smoke_detection_iot.csv`, verificação de nulos e remoção de colunas não úteis (índice).
2. **Escolha do Modelo:** Utilização do algoritmo de **Regressão Logística**, ideal para este problema de classificação binária.
3. **Divisão dos Dados e Instanciação:** Separação das variáveis preditoras (`X`) e da variável alvo (`y`).
4. **Validação Cruzada:** Aplicação da técnica `KFold` com 5 dobras (folds) para treinar e validar o modelo de forma robusta utilizando o `cross_val_score`.
5. **Avaliação:** Cálculo da acurácia individual de cada dobra e obtenção da média da validação final.