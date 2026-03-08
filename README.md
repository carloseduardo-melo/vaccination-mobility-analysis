# Caminhos da Imunização: Análise de Big Data sobre Mobilidade e Deslocamento Vacinal no Ceará 💉📊

Este projeto insere-se na interseção entre Saúde Pública e Geografia Humana, utilizando técnicas de processamento de dados em larga escala para analisar a mobilidade de doentes no Sistema Único de Saúde (SUS) no Brasil.

O foco central da pesquisa é mapear e compreender o fenómeno do **"Deslocamento Vacinal"** — quando cidadãos procuram postos de imunização fora do seu município de residência.

---

## 🎯 Objetivos do Projeto

Após o desenvolvimento do pipeline ETL que extraiu e limpou mais de **4,8 milhões de registos oficiais de vacinação**, esta fase foca-se numa **Análise Exploratória de Dados (EDA)** rigorosa.

Os objetivos específicos incluem:
1. **Estatística Descritiva e Correlações:** Análise de métricas descritivas e comprovação matemática de polos de atração através da Correlação de Pearson.
2. **Engenharia de Atributos (Feature Engineering):** Criação de novas variáveis temporais e demográficas.
3. **Tratamento de Outliers:** Padronização estatística de dados sensíveis utilizando Z-score.
4. **Visualização de Dados:** Geração de gráficos para identificação de padrões temporais e rotas críticas de deslocamento.

---

## 🛠️ Metodologia e Tecnologias Aplicadas

A análise foi integralmente desenvolvida em **Python**, utilizando o ecossistema clássico de Data Science:
* `Pandas` e `NumPy`: Manipulação e processamento avançado dos microdados.
* `Matplotlib` e `Seaborn`: Visualização gráfica e geração de insights.

### Técnicas de Tratamento Avançado
Para garantir a robustez estatística sobre a base do SI-PNI, aplicámos:
* **Extração Temporal:** Derivação da variável `mes_vacinacao` para análise sazonal.
* **Segmentação Demográfica:** Agrupamento de pacientes através da criação da variável categórica `faixa_etaria`.
* **Padronização (Z-Score):** Recálculo de valores extremos na variável idade com base na média e desvio padrão estadual, mitigando o impacto de erros de digitação (ex: idades registadas como 130+ anos).

---

## 📈 Principais Análises e Resultados

A EDA foi orientada para responder graficamente a perguntas complexas de pesquisa de saúde pública:

1. **Correlação de Polos de Atração:**
   * Foi calculada uma **Correlação de Pearson de 0.9713** entre o total de doses aplicadas num município e a quantidade de pacientes recebidos de fora.
   * *Conclusão:* Esta forte correlação positiva valida quantitativamente a hipótese de que grandes polos vacinais regionais concentram logisticamente a maior parte dos deslocamentos no interior do estado.

2. **Comportamento Temporal e Sazonalidade:**
   * A evolução das séries temporais demonstra picos claros na aplicação, geralmente associados a campanhas sazonais nacionais, mapeando momentos de maior pressão na infraestrutura logística.

3. **Distribuições Demográficas e Deslocamento:**
   * Histogramas e boxplots evidenciaram a distribuição das faixas etárias dos utentes e como a propensão ao deslocamento varia consoante a idade.

---

## ⚠️ Limitações dos Dados e Vieses

O trabalho em Big Data governamental exige cautela. Identificámos as seguintes limitações inerentes à base de dados que foram consideradas na análise:

* **Inconsistências Cadastrais:** Valores irreais detetados, corrigidos na fase de padronização.
* **Falsos Deslocamentos:** Utentes que mudam de residência sem atualizar a morada no Cartão SUS geram distorções administrativas no cálculo de distância.
* **Atraso de Sincronização (Delay):** Quedas no volume de vacinação nos meses mais recentes frequentemente refletem atrasos no envio de dados das secretarias municipais para a Rede Nacional de Dados em Saúde (RNDS), e não uma queda real na imunização.

---

---