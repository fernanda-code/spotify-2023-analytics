<div align="center">

# 🟢 SPOTIFY 2023 ANALYTICS

**Business Intelligence • Análise de Dados • Data Visualization**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-1DB954?style=for-the-badge&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

Dashboard interativo para exploração da popularidade e das características musicais de faixas presentes em uma base de músicas populares do Spotify em 2023.

[Sobre](#-sobre-o-projeto) • [Dashboard](#-dashboard) • [Resultados](#-principais-resultados) • [DAX](#-medidas-dax) • [Dados](#-base-de-dados)

</div>

---

## 🎧 Sobre o projeto

O Spotify 2023 Analytics é um projeto de Business Intelligence desenvolvido com o objetivo de transformar dados de streaming e atributos musicais em informações visuais relevantes. O relatório permite explorar rankings de músicas e artistas, relações entre popularidade e presença em playlists, características sonoras e informações individuais das faixas.

O projeto combina preparação de dados, medidas DAX, visualizações interativas e uma identidade visual inspirada no Spotify. Também inclui um gráfico personalizado construído com HTML e CSS, cujo conteúdo é gerado dinamicamente por DAX.

<div align="center">

| 🎵 Faixas | 📊 Gráficos | 📑 Páginas | 🧮 Medidas DAX |
|:---:|:---:|:---:|:---:|
| **951** | **12** | **4** | **5** |

| Indicadores | Segmentações | Tabela detalhada | Visual HTML |
|:---:|:---:|:---:|:---:|
| **4** | **9** | **1** | **1** |

</div>

## 📊 Dashboard

### 01 — Visão Geral

![Visão Geral](images/visao-geral.png)

Apresenta os principais indicadores do conjunto de dados, os rankings das dez músicas e combinações de artistas com maior volume de reproduções e a média de reproduções por ano de lançamento.

### 02 — Análise de Popularidade

![Análise de Popularidade](images/analise-popularidade.png)

Explora a associação entre reproduções e presença em playlists e paradas do Spotify, compara o desempenho médio por quantidade de artistas e apresenta o ranking de faixas por presenças em playlists.

### 03 — Perfil Musical

![Perfil Musical](images/perfil-musical.png)

Analisa a distribuição dos modos musicais maior e menor, compara as médias de dançabilidade, energia, valência e acústica, e investiga as relações entre BPM, dançabilidade e reproduções.

### 04 — Análise Detalhada

![Análise Detalhada](images/analise-detalhada.png)

Disponibiliza uma tabela de consulta por faixa, com informações de artistas, lançamento, reproduções, playlists, BPM e modo musical. Inclui um ranking personalizado das cinco faixas mais ouvidas, desenvolvido com HTML, CSS e DAX.

## 📈 Principais resultados

| Indicador | Resultado aproximado |
|---|---:|
| Total de faixas | 951 |
| Reproduções acumuladas | 489 bilhões |
| Média de reproduções por faixa | 513,92 milhões |
| Presenças em playlists | 5 milhões |

- **Blinding Lights**, de The Weeknd, lidera o ranking de faixas com aproximadamente 3,70 bilhões de reproduções e 43.899 presenças em playlists.
- A presença em playlists apresenta uma associação positiva visualmente mais evidente com as reproduções do que a presença nas paradas.
- Faixas com um artista apresentam média de 568 milhões de reproduções, contra 462 milhões para faixas com dois artistas.
- O modo maior representa 57,73% da amostra (549 faixas), enquanto o modo menor representa 42,27% (402 faixas).
- BPM e dançabilidade, isoladamente, não apresentam uma tendência linear forte nos gráficos de dispersão.

> Os resultados descrevem a amostra analisada. As associações são exploratórias e não demonstram causalidade. As reproduções são acumuladas, e não exclusivamente realizadas em 2023. As presenças em playlists não correspondem à contagem de playlists únicas.

## 🗃️ Base de dados

A base utilizada foi obtida no Kaggle e contém informações sobre músicas populares do Spotify em 2023, com anos de lançamento entre 1930 e 2023.

| Estrutura | Original | Tratada |
|---|---:|---:|
| Registros | 953 | 951 |
| Colunas | 24 | 20 |

### Preparação dos dados

- Remoção de um registro com reproduções inválidas e um registro duplicado.
- Exclusão de campos de outras plataformas para concentrar a análise no Spotify.
- Tradução e padronização dos cabeçalhos e categorias musicais.
- Padronização dos valores numéricos e das datas de lançamento.
- Criação de identificadores únicos por faixa.
- Tratamento dos tons musicais ausentes e conversão para UTF-8.

A limpeza inicial foi realizada externamente no CSV. No Power Query, foram realizadas a importação, promoção de cabeçalhos, definição de tipos de dados e inspeção de qualidade, distribuição e perfil das colunas.

### Limitações

A base representa uma seleção de músicas populares, não todo o catálogo do Spotify. O período exato da coleta não foi confirmado. Alguns nomes contêm caracteres danificados na origem, e artistas em colaboração são registrados em combinações. Faixas antigas também podem ter tido mais tempo para acumular reproduções.

Referência de dataset com estrutura correspondente: [Most Streamed Spotify Songs 2023 — Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023). A origem exata da cópia utilizada e sua licença de redistribuição ainda precisam ser confirmadas.

## 🧮 Medidas DAX

As medidas são reutilizáveis e respondem ao contexto de filtros do relatório.

```dax
Total de Músicas = COUNTROWS('Spotify_2023_Tratado')

Total de Reproduções = SUM('Spotify_2023_Tratado'[Reproduções])

Média de Reproduções = AVERAGE('Spotify_2023_Tratado'[Reproduções])

Presenças em Playlists = SUM('Spotify_2023_Tratado'[Playlists do Spotify])
```

### Ranking HTML + CSS

A quinta medida, `Ranking HTML`, utiliza `TOPN` para selecionar as cinco faixas mais ouvidas, `MAXX` para obter o maior valor, `DIVIDE` para calcular as proporções das barras, `FORMAT` para formatar os valores e `CONCATENATEX` para gerar a estrutura HTML.

O visual HTML Content Secure renderiza o conteúdo, e o CSS inline define as cores, a tipografia, os alinhamentos e as barras proporcionais. Dessa forma, o gráfico é gerado dinamicamente a partir dos dados, sem valores inseridos manualmente.

## 🛠️ Tecnologias e recursos

| Tecnologia | Aplicação |
|---|---|
| Power BI Desktop | Construção do relatório e visualizações |
| Power Query | Importação, tipagem e perfil dos dados |
| DAX | Indicadores, agregações e geração de HTML |
| HTML5 e CSS3 | Visual personalizado de ranking |
| CSV | Armazenamento da base tratada |
| HTML Content Secure | Renderização do gráfico personalizado |

O relatório contém filtros de ano de lançamento, artistas e modo musical nas três primeiras páginas, além de menu de navegação integrado às quatro páginas.

## 📂 Estrutura do repositório

```text
spotify-2023-analytics/
├── images/
│   ├── visao-geral.png
│   ├── analise-popularidade.png
│   ├── perfil-musical.png
│   └── analise-detalhada.png
└── README.md
```

As imagens acima documentam o relatório desenvolvido no Power BI Desktop. Os arquivos PBIX e CSV permanecem fora da publicação enquanto a licença dos dados não for confirmada.

## 🚀 Possibilidades futuras

- Incorporar séries históricas de reproduções.
- Ampliar a análise para músicas de diferentes níveis de popularidade.
- Separar artistas individuais em faixas com colaborações.
- Investigar correlações e modelos multivariados, considerando o ano de lançamento.
- Comparar métricas entre plataformas de streaming.

## 👩‍💻 Autora

**Fernanda Moresco** — Projeto de portfólio em Business Intelligence e Análise de Dados.

[![GitHub](https://img.shields.io/badge/GitHub-fernanda--code-181717?style=for-the-badge&logo=github)](https://github.com/fernanda-code)

---

<div align="center">

**Transformando dados em informações, e informações em conhecimento.**

Projeto independente de caráter educacional, sem afiliação oficial com o Spotify.

</div>
