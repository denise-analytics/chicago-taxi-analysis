# Chicago Taxi — Análise de demanda e condições climáticas

Análise de corridas de táxi em Chicago para identificar padrões de demanda, empresas com maior volume de viagens, destinos mais procurados e a associação entre as condições climáticas e a duração dos trajetos.

O projeto combina consultas SQL, web scraping, análise exploratória, visualizações e testes estatísticos em Python para apoiar decisões de planejamento operacional e logística.

## Principais resultados

| Indicador | Resultado |
|---|---:|
| Empresas analisadas | 64 |
| Bairros analisados | 94 |
| Empresa com maior volume de corridas | Flash Cab |
| Corridas da Flash Cab | 19.558 |
| Bairro com maior média de corridas | Loop |
| Média de corridas no Loop | 10.727,47 |
| Registros de viagens entre Loop e O'Hare | 1.068 |
| Duração média com clima bom | 1.999,68 segundos |
| Duração média com clima ruim | 2.427,21 segundos |
| Diferença relativa entre as médias | 21,38% |

Nos sábados analisados, as viagens entre o Loop e o Aeroporto Internacional O'Hare realizadas em condições climáticas ruins apresentaram duração média aproximadamente 7,13 minutos superior àquelas realizadas em condições climáticas boas.

A diferença permaneceu estatisticamente significativa após a exclusão dos registros repetidos em uma análise de sensibilidade.

**Os resultados indicam uma associação entre as condições climáticas e a duração das viagens, sem comprovar uma relação de causa e efeito.**

## Materiais do projeto

- [Notebook — análise completa](notebooks/chicago_taxi_analysis.ipynb)
- [Consultas SQL](sql/queries.sql)
- [Script — coleta dos dados meteorológicos](scripts/weather_scraping.py)
- [Bases de dados](data/)

## Dados e preparação

A análise utiliza três arquivos CSV: dois resultantes de consultas SQL e um conjunto complementar de dados agregados por bairro de destino, além de uma coleta de registros meteorológicos de uma tabela HTML.

| Arquivo | Conteúdo |
|---|---|
| `project_sql_result_01.csv` | Volume de corridas de 64 empresas de táxi |
| `project_sql_result_04.csv` | Média de corridas por destino em 94 bairros |
| `project_sql_result_07.csv` | 1.068 registros de viagens entre Loop e O'Hare |

Os dados das empresas correspondem aos dias 15 e 16 de novembro de 2017. As médias por bairro abrangem novembro de 2017, enquanto a análise climática considera viagens realizadas aos sábados entre o Loop e O'Hare.

A preparação e a análise incluem:

- Extração e agregação dos dados por meio de consultas SQL.
- Coleta complementar de informações meteorológicas por web scraping.
- Inspeção da estrutura e dos tipos de dados.
- Verificação de valores ausentes e registros repetidos.
- Análise da distribuição das corridas por empresa e destino.
- Criação de visualizações.
- Comparação da duração das viagens por condição climática.
- Aplicação de teste estatístico e análise de sensibilidade.

Na base de viagens entre Loop e O'Hare, foram identificados 197 registros repetidos, correspondentes a 18,45% das observações.

Como não existe um identificador único de corrida, não é possível confirmar se esses registros representam duplicações indevidas ou viagens distintas com características idênticas.

Todos os registros foram preservados na análise principal para evitar a exclusão indevida de observações legítimas.

## Distribuição das corridas por empresa

As cinco empresas com maior volume de corridas no período analisado foram:

| Empresa | Corridas |
|---|---:|
| Flash Cab | 19.558 |
| Taxi Affiliation Services | 11.422 |
| Medallion Leasin | 10.367 |
| Yellow Cab | 9.888 |
| Taxi Affiliation Service Yellow | 9.299 |

A Flash Cab apresentou o maior volume de corridas, evidenciando uma distribuição desigual das viagens entre as empresas.

Como os dados representam apenas dois dias de operação, os resultados não devem ser interpretados como participação permanente de mercado.

## Bairros mais procurados

| Bairro | Média de corridas |
|---|---:|
| Loop | 10.727,47 |
| River North | 9.523,67 |
| Streeterville | 6.664,67 |
| West Loop | 5.163,67 |
| O'Hare | 2.546,90 |

O Loop apresentou a maior média de corridas, seguido por River North e Streeterville.

A concentração de viagens nesses bairros é compatível com a presença de atividades comerciais, turísticas e hoteleiras. O'Hare também se destacou entre os principais destinos, indicando a relevância do aeroporto para a demanda por transporte no período analisado.

## Associação entre condições climáticas e duração das viagens

Para comparar a duração média das viagens, foi utilizado o teste t de Welch para duas amostras independentes, com nível de significância de 5%.

O teste permite comparar as médias sem assumir igualdade entre as variâncias populacionais e admite grupos com tamanhos amostrais diferentes.

As hipóteses avaliadas foram:

- **H₀:** a duração média das viagens é igual em condições climáticas boas e ruins.
- **H₁:** a duração média das viagens é diferente entre as condições climáticas.

| Indicador | Clima bom | Clima ruim |
|---|---:|---:|
| Registros | 888 | 180 |
| Duração média (segundos) | 1.999,68 | 2.427,21 |

O teste apresentou estatística t de aproximadamente -7,19 e valor-p de 6,74 × 10⁻¹².

A hipótese nula foi rejeitada ao nível de significância de 5%. Nos dados analisados, as viagens realizadas em condições climáticas ruins apresentaram maior duração média.

A interpretação estatística deve considerar as limitações dos dados observacionais e a hipótese de independência entre as observações.

## Análise de sensibilidade

Para avaliar a influência dos registros repetidos, foi realizado um cenário alternativo com a exclusão desses registros e a reaplicação do teste t de Welch.

| Indicador | Análise principal | Cenário alternativo |
|---|---:|---:|
| Total de registros | 1.068 | 871 |
| Registros com clima bom | 888 | 723 |
| Registros com clima ruim | 180 | 148 |
| Duração média com clima bom (s) | 1.999,68 | 2.032,25 |
| Duração média com clima ruim (s) | 2.427,21 | 2.409,23 |
| Diferença relativa entre as médias | 21,38% | 18,55% |
| Estatística t | -7,19 | -5,53 |
| Valor-p | 6,74 × 10⁻¹² | 9,13 × 10⁻⁸ |
| Decisão estatística | Rejeição de H₀ | Rejeição de H₀ |

A diferença entre as médias permaneceu estatisticamente significativa nos dois cenários, indicando que a conclusão se manteve diante do tratamento alternativo dos registros repetidos.

A análise principal foi preservada como referência, pois não é possível confirmar a natureza desses registros.

## Limitações e recomendações

Os resultados devem ser interpretados considerando as seguintes limitações:

- Os dados das empresas abrangem apenas dois dias de novembro de 2017.
- As médias por bairro representam somente novembro de 2017.
- A análise climática considera exclusivamente viagens realizadas aos sábados entre Loop e O'Hare.
- Os grupos climáticos possuem tamanhos amostrais diferentes.
- A ausência de um identificador único impede a confirmação da natureza dos registros repetidos.
- A possível dependência entre viagens realizadas em horários próximos não foi avaliada.
- A base não contém informações detalhadas sobre trânsito, distância ou eventos locais.
- A natureza observacional dos dados não permite estabelecer causalidade.
- Os resultados históricos podem não representar o comportamento atual do mercado.

Com base nos resultados, recomenda-se:

- Considerar as condições meteorológicas no planejamento das viagens entre Loop e O'Hare.
- Incorporar margens adicionais nas estimativas de chegada em condições climáticas adversas.
- Orientar passageiros sobre possíveis atrasos.
- Monitorar a demanda nos bairros com maior volume de corridas.
- Ajustar a disponibilidade de veículos conforme os padrões de demanda observados.
- Acompanhar continuamente o desempenho das rotas.

Antes da implementação de mudanças permanentes, recomenda-se validar os padrões identificados com dados mais recentes e períodos de observação mais amplos.

## Arquivos principais

| Caminho | Conteúdo |
|---|---|
| `notebooks/chicago_taxi_analysis.ipynb` | Preparação, análise exploratória, visualizações, teste estatístico e análise de sensibilidade |
| `sql/queries.sql` | Seis consultas SQL executadas em PostgreSQL e documentação da fonte complementar de dados |
| `scripts/weather_scraping.py` | Coleta de registros meteorológicos de uma tabela HTML |
| `data/` | Arquivos CSV utilizados pelo notebook |
| `requirements.txt` | Dependências necessárias para execução do projeto |

## Reprodução da análise

1. Clone o repositório:

   ```bash
   git clone https://github.com/denise-analytics/chicago-taxi-analysis.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd chicago-taxi-analysis
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Acesse a pasta do notebook:

   ```bash
   cd notebooks
   ```

5. Inicie o Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Abra `chicago_taxi_analysis.ipynb` e execute as células na ordem, a partir de um kernel reiniciado.

### Coleta dos dados meteorológicos

A partir da pasta principal do projeto, execute:

```bash
python scripts/weather_scraping.py
```

Essa etapa é opcional e depende da disponibilidade da fonte externa. O notebook utiliza os arquivos CSV disponibilizados no repositório e pode ser executado independentemente do script de coleta.

### Consultas SQL

O arquivo `sql/queries.sql` reúne as seis consultas desenvolvidas e executadas em PostgreSQL.

O banco de dados relacional original não foi disponibilizado para download. Dessa forma, a reexecução das consultas SQL depende do acesso à base original.

O arquivo `project_sql_result_04.csv` foi disponibilizado como fonte complementar de dados agregados por bairro de destino.

Os três arquivos CSV incluídos na pasta `data/` permitem reproduzir a análise exploratória, as visualizações, os testes estatísticos e a análise de sensibilidade em Python, independentemente do acesso ao banco de dados original.

## Tecnologias

SQL (PostgreSQL) · Python · Pandas · Matplotlib · SciPy · Requests · Beautiful Soup · Jupyter Notebook

## Autoria

Denise Duarte  
[GitHub — denise-analytics](https://github.com/denise-analytics)