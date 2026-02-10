# BENCHMARK Performance
Análise Comparativa & Benchmarking de Performance

## Visão Geral
Este projeto tem como objetivo comparar o desempenho de múltiplas empresas concorrentes
utilizando técnicas de benchmarking, rankings e análise de gaps de performance.

O foco não é analisar números isolados, mas identificar:
- Quem performa melhor
- Quem está abaixo do esperado
- Onde estão os gaps
- Onde estão os riscos e oportunidades

Projeto desenvolvido em Power BI, com base de dados simulada realista,
modelo estrela e métricas executivas comparativas.

## Principais Características
- Comparação Unidade vs Unidade
- Atual vs Meta
- Benchmark competitivo
- Rankings explícitos
- Destaque visual para líderes e críticos
- Dashboard executivo (4 páginas)

## Tecnologias
- Python (geração de dados)
- Power BI
- DAX
- Modelo Estrela

## Público-alvo
- Executivos
- Consultorias
- Analistas Sênior
- Entrevistas técnicas e de negócio

# Dicionário de Dados

## Fato_Performance
| Campo | Descrição |
|------|----------|
| ID_Performance | Identificador único |
| ID_Tempo | Chave da dimensão tempo |
| ID_Unidade | Chave da unidade |
| ID_Regiao | Chave da região |
| ID_Indicador | Chave do indicador |
| ID_Cenario | Chave do cenário |
| Valor_Atual | Valor realizado |
| Valor_Meta | Valor esperado |
| Diferenca_Meta | Diferença entre atual e meta |
| Percentual_Meta | % de atingimento da meta |
| Ranking_Unidade | Ranking da unidade |

## Dimensões
- Dim_Unidade
- Dim_Tempo
- Dim_Regiao
- Dim_Indicador
- Dim_Cenario

# Guia do Dashboard

## Página 1 — Visão Geral Comparativa

<img width="731" height="676" alt="pag1" src="https://github.com/user-attachments/assets/138605e0-c0ee-4e0c-9e5b-f41fa40de452" />

- KPIs executivos
- Ranking de Unidades
- Atual vs Meta

## Página 2 — Benchmarking de Unidades

<img width="553" height="804" alt="pag2" src="https://github.com/user-attachments/assets/18c69e1c-ef6f-4e42-801c-be74cd74b930" />

- Top 5 vs Bottom 5
- Scatter Atual x Meta
- Performance por Indicador

## Página 3 — Comparação Regional

<img width="673" height="803" alt="pag3" src="https://github.com/user-attachments/assets/97dc426c-7fcc-411c-b985-6fee30dd0f23" />

- Ranking Regional
- Mapa de Performance
- Resumo Regional

## Página 4 — Análise Exploratória

<img width="878" height="803" alt="pag4" src="https://github.com/user-attachments/assets/a9fb646c-8b39-46fa-9933-12915f522b78" />

- Slicers avançados
- Tabela detalhada
- Drill-down analítico

# Principais Análises e Insights

## Benchmark Competitivo
Poucas empresas concentram a maior parte da performance,
enquanto um grupo significativo apresenta resultados abaixo da meta.

## Gaps de Performance
Empresas críticas apresentam gaps estruturais,
enquanto líderes superam metas mesmo em cenários mais exigentes.

## Análise Regional
Regiões apresentam assimetria clara de performance,
indicando riscos e oportunidades geográficas.

## Uso Executivo
O dashboard foi projetado para decisões estratégicas,
priorização de investimentos e acompanhamento de performance.

📄 dax/MEDIDAS_DAX.md ⭐ (PARTE MAIS IMPORTANTE)
# Medidas DAX — Benchmark Performance

🔹 Valor Atual Total
Valor Atual Total =
SUM ( Fato_Performance[Valor_Atual] )

🔹 Valor Meta Total
Valor Meta Total =
SUM ( Fato_Performance[Valor_Meta] )

🔹 Gap Total vs Meta
Gap Total vs Meta =
[Valor Atual Total] - [Valor Meta Total]

🔹 % Atingimento da Meta
% Atingimento da Meta =
DIVIDE (
    [Valor Atual Total],
    [Valor Meta Total],
    0
)

🔹 Valor Médio por Unidade
Valor Médio por Unidade =
AVERAGEX (
    VALUES ( Dim_Unidade[Unidade] ),
    [Valor Atual Total]
)

🔹 Ranking das Unidades
Ranking das Unidades =
RANKX (
    ALL ( Dim_Unidade[Unidade] ),
    [Valor Atual Total],
    ,
    DESC,
    DENSE
)

🔹 Evolução Antes x Depois
Valor Atual Antes =
CALCULATE (
    [Valor Atual Total],
    Dim_Cenario[Cenario] = "Antes"
)

Valor Atual Depois =
CALCULATE (
    [Valor Atual Total],
    Dim_Cenario[Cenario] = "Depois"
)

Evolução Antes x Depois =
[Valor Atual Depois] - [Valor Atual Antes]

🔹 Performance YoY
Valor Ano Anterior =
CALCULATE (
    [Valor Atual Total],
    SAMEPERIODLASTYEAR ( Dim_Tempo[Data] )
)

Performance YoY =
[Valor Atual Total] - [Valor Ano Anterior]

🔹 Performance MoM
Valor Mês Anterior =
CALCULATE (
    [Valor Atual Total],
    DATEADD ( Dim_Tempo[Data], -1, MONTH )
)

Performance MoM =
[Valor Atual Total] - [Valor Mês Anterior]

🔹 Score Comparativo Global
Score Comparativo Global =
VAR RankScore =
    1 - DIVIDE ( [Ranking das Unidades] - 1, 19 )

VAR MetaScore =
    [% Atingimento da Meta]

RETURN
( RankScore * 0.6 ) + ( MetaScore * 0.4 )

🔹 Top 5 vs Bottom 5 (lógica de filtro)
Top 5: Ranking das Unidades <= 5
Bottom 5: Ranking das Unidades >= 16

👤 Autor

Projeto desenvolvido por Guilherme Alencar 
Especialista em Análise de Dados, Negócios e Visualização Executiva

📫 LinkedIn: https://www.linkedin.com/in/guilherme-alencar-327413213/ 
📊 Portfólio: https://github.com/GuilhermeAlencarSilva
