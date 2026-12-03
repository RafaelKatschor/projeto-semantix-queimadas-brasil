# Monitoramento e Prevenção de Queimadas no Brasil (2023) — Projeto de Parceria Semantix

🔗 **Acesse o Dashboard Interativo no Looker Studio:** [Clique aqui para visualizar o Dashboard](https://datastudio.google.com/reporting/8cd563fa-7ab0-476a-bf60-8ce4314f6c5a)

---

## 1. Dissertação sobre o Problema
* **Descrição detalhada do problema:** Todos os anos, o Brasil enfrenta surtos sazonais de queimadas e incêndios florestais que atingem múltiplos biomas e todos os 27 estados da federação. Sem uma análise consolidada da distribuição geográfica e do comportamento ao longo dos 12 meses do ano, os órgãos de fiscalização, defesa civil e brigadas ambientais acabam atuando de forma reativa em vez de preventiva.
* **Importância e relevância na sociedade:** As queimadas provocam perda severa de biodiversidade, degradação do solo, prejuízos econômicos à agropecuária e aumento crítico de internações por doenças respiratórias durante o período de estiagem.
* **Como a análise de dados soluciona ou mitiga o problema:** A análise histórica completa dos 12 meses permite identificar com precisão os estados críticos, os biomas mais vulneráveis e o mês exato em que a curva de focos inicia sua aceleração, orientando o planejamento preventivo de brigadas e políticas públicas.

---

## 2. Fontes de Dados Públicas, Caminho da Coleta e Comparação de Fontes
Para garantir total auditabilidade e reprodutibilidade, foram utilizadas duas fontes públicas oficiais:

1. **Fonte Primária — Portal BDQueimadas / Programa Queimadas (INPE):**
   * **Link oficial de acesso:** `https://data.inpe.br/queimadas/bdqueimadas/`
   * **Arquivo oficial exportado:** `focos_AmericaDoSul_Brasil_AQUA_M-T_2023-01-01_2023-12-31.zip` (`bdqueimadas_2023-01-01_2023-12-31.csv`)
   * **Parâmetros e filtros exatos utilizados na coleta:**
     * **Continente:** América do Sul
     * **País:** Brasil
     * **Estados e Municípios:** Todos os estados (27 UFs) e todos os municípios
     * **Período:** `01/01/2023 00:00:00 GMT-03:00` a `31/12/2023 23:59:59 GMT-03:00` (12 meses completos)
     * **Satélite:** `AQUA_M-T` (Satélite de Referência oficial do INPE para séries históricas)
     * **Formato:** `CSV`
     * **Data do download:** `03/12/2026`

2. **Segunda Fonte para Validação Cruzada — MapBiomas Fogo:**
   * **Link oficial:** `https://brasil.mapbiomas.org/colecoes-mapbiomas/` (Módulo MapBiomas Fogo — Monitoramento de Cicatrizes de Queimadas).
   * **Comparação analítica:** Enquanto o BDQueimadas/INPE registra focos ativos de calor detectados diariamente pelo satélite de referência `AQUA_M-T`, o MapBiomas Fogo mapeia a extensão territorial efetivamente cicatrizada pelo fogo por bioma. O cruzamento confirma forte convergência entre as duas fontes: na base de 2023, os biomas **Amazônia (51,94% — 98.646 focos)** e **Cerrado (26,70% — 50.713 focos)** somam **78,64%** de todos os registros ativos do país, alinhando-se ao padrão histórico de área queimada mapeado pelo MapBiomas.

---

## 3. Modelagem e Análise Exploratória de Dados (EDA)
Todo o pipeline foi executado e salvo com saídas visíveis no notebook `analise_exploratoria_queimadas.ipynb`:
1. **Limpeza e Padronização:** Leitura dos **189.926 registros brutos**, verificação de valores nulos (`isnull().sum()`), eliminação de duplicatas (`drop_duplicates()`), padronização textual dos **27 estados** e conversão temporal (`pd.to_datetime`).
2. **Estruturação Temporal Completa:** Extração dos **12 meses do ano** (`01 - Janeiro` a `12 - Dezembro`) e agregação multidimensional por `ano`, `mes`, `estado` e `bioma` (548 combinações consolidadas), gerando a base `dados_queimadas_tratados.csv`.
3. **Estatísticas Descritivas:** Aplicação de `describe()` (média de `346,58` focos e mediana de `53,50` por agrupamento estado/mês/bioma), ranking dos 10 estados mais afetados, curva completa de sazonalidade nos 12 meses e participação percentual por bioma.

---

## 4. Relatório de Insights, Conclusões e Recomendações
* **Principais achados nos dados de 2023 (189.926 focos nos 12 meses):**
  * **Concentração Geográfica e por Bioma:** Cinco estados concentram **61,61%** de todos os focos registrados no Brasil em 2023: **Pará (41.719 focos)**, **Mato Grosso (21.723)**, **Maranhão (21.113)**, **Amazonas (19.604)** e **Piauí (12.957)**. Por bioma, a **Amazônia (98.646)** e o **Cerrado (50.713)** lideram com ampla vantagem sobre Caatinga (21.550), Mata Atlântica (11.720), Pantanal (6.580) e Pampa (717).
  * **Curva Sazonal Completa (12 Meses):** Entre **janeiro (2.494)** e **abril (2.359)**, com vale mínimo em **fevereiro (2.035 focos)**, os registros permanecem baixos devido ao período chuvoso. A partir de **maio (5.286)**, **junho (8.597)** e **julho (13.985)** inicia-se uma escalada acelerada, atingindo o pico crítico em **agosto (28.056)**, **setembro (46.498 focos — aumento de 22,8x em relação a fevereiro)** e **outubro (39.692)**, mantendo-se elevado em **novembro (26.824)** antes de recuar em **dezembro (11.515)**.
* **Recomendações práticas apoiadas nos números:**
  1. **Mobilização Preventiva na Janela de Transição (Maio a Julho):** Como os dados comprovam que os focos já saltam de `2.359` em abril para `5.286` em maio (+124%) e `13.985` em julho antes da explosão de agosto–setembro (`46.498`), a contratação e posicionamento de brigadistas na Amazônia e no Cerrado deve ser concluída entre maio e junho.
  2. **Alocação Prioritária nos Top 5 Estados:** Direcionar monitoramento contínuo por satélite e fiscalização em campo prioritariamente para Pará, Mato Grosso, Maranhão, Amazonas e Piauí entre julho e novembro, período em que se concentra a maior parte dos 189.926 registros.
  3. **Planejamento de Defesa Civil e Saúde Pública:** Acionar planos preventivos de atendimento respiratório nos municípios mais críticos a partir de julho, acompanhando o crescimento da curva mensal identificada no dashboard.