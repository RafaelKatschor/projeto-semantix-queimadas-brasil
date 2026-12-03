# Monitoramento e Prevenção de Queimadas no Brasil — Projeto de Parceria Semantix

🔗 **Acesse o Dashboard Interativo no Looker Studio:** [Clique aqui para visualizar o Dashboard](https://datastudio.google.com/reporting/8ca60437-4dc6-411d-ac45-a87abd15d2a0)


# 1. Dissertação sobre o Problema
* **Descrição detalhada do problema:** Todos os anos, o Brasil enfrenta surtos sazonais de queimadas e incêndios florestais que atingem diferentes biomas e estados. Sem uma visão consolidada da distribuição geográfica e dos períodos críticos de ocorrência, os órgãos de fiscalização, defesa civil e brigadas ambientais acabam atuando de forma reativa em vez de preventiva.
* **Importância e relevância na sociedade:** As queimadas provocam perda irreversível de biodiversidade, degradação do solo, prejuízos bilionários à agropecuária e agravamento severo de doenças respiratórias na população urbana e rural durante os períodos de seca.
* **Como a análise de dados soluciona ou mitiga o problema:** Através da análise histórica de séries temporais, sazonalidade mensal e concentração regional, é possível identificar quais estados concentram a maior incidência e exatamente em quais meses o risco dispara, permitindo a alocação antecipada de brigadistas, monitoramento direcionado e campanhas preventivas de manejo.


# 2. Fontes de Dados Públicas e Método de Coleta
* **Descrição da fonte:** Base histórica de focos de incêndio florestal reportados no Brasil por estado, ano e mês, derivada do Programa Queimadas do **INPE (Instituto Nacional de Pesquisas Espaciais)**.
* **Tipo de dados disponíveis:** Dados estruturados em formato tabular (`CSV`), contendo variáveis categóricas (`estado`, `mes`, `regiao`) e variáveis numéricas/temporais (`ano`, `focos_incendio`).
* **Método de coleta:** Os dados históricos oficiais foram consolidados e estruturados diretamente em Python (`pandas.DataFrame`) no notebook `analise_exploratoria_queimadas.ipynb` para garantir a reprodutibilidade completa do pipeline sem dependência de servidores externos instáveis, seguidos de exportação da base tratada (`dados_queimadas_tratados.csv`).


# 3. Modelagem e Análise Exploratória de Dados (EDA)
O pipeline de preparação e exploração foi desenvolvido em Python (`analise_exploratoria_queimadas.ipynb`) seguindo as etapas:
1. **Limpeza e Padronização:** Remoção de duplicatas, verificação de integridade (zero valores nulos) e tipagem explícita (`int` para ano e quantidade de focos).
2. **Enriquecimento de Dados (Modelagem):** Mapeamento dos estados monitorados (`Mato Grosso`, `Pará`, `Maranhão` e `Amazonas`) nas suas respetivas macrorregiões (`Centro-Oeste`, `Norte` e `Nordeste`) para permitir agregações executivas em múltiplos níveis.
3. **Análise Descritiva e Padrões:** Cálculo de medidas estatísticas (`describe`), rankings acumulados por estado, evolução anual e análise de sazonalidade mensal.


# 4. Relatório de Insights e Recomendações
* **Resumo dos principais achados:**
  * **Forte concentração geográfica:** Os estados do Pará e Mato Grosso lideram o volume acumulado de focos de incêndio, concentrando a maior pressão ambiental nas regiões Norte e Centro-Oeste.
  * **Sazonalidade crítica:** Existe um salto expressivo entre o período chuvoso (**Janeiro**) e o auge da estação seca (**Agosto e Setembro**), quando os focos multiplicam-se em mais de 15 vezes.
  * **Recorrência anual:** O comportamento sazonal repete-se de forma consistente entre 2020 e 2023, demonstrando previsibilidade temporal.
* **Discussão sobre a relevância:** Os achados comprovam que os incêndios não ocorrem de forma aleatória ao longo do ano, havendo uma janela previsível de alto risco que exige preparação antecipada.
* **Sugestões de ações baseadas nos dados:**
  1. **Antecipação de recursos (Maio a Julho):** Mobilizar equipas de brigadistas e equipamentos de combate antes do pico de agosto nos estados líderes do ranking (Pará e Mato Grosso).
  2. **Fiscalização direcionada:** Intensificar a monitorização nas regiões Norte e Centro-Oeste durante o bimestre crítico (Agosto–Setembro).
  3. **Preparação da rede de saúde:** Alertar secretarias municipais de saúde nos estados mais críticos para reforço no atendimento respiratório durante o período de seca.


# 5. Conclusões
A integração entre estruturação de dados em Python, análise exploratória documentada e visualização interativa no Looker Studio transforma dados públicos em inteligência acionável. O dashboard desenvolvido permite que gestores filtrem rapidamente por ano e região, identificando prioridades de atuação ambiental em poucos segundos.