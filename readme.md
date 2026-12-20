# Projeto Big Data Music

Projeto acadêmico de engenharia de dados no Databricks para analisar um dataset de músicas clássicas (ClassicHit) e enriquecer os dados com a API do Spotify.

## Problema
O dataset original traz atributos musicais e popularidade histórica, mas não tem metadados atuais de álbum, capa, gêneros oficiais e popularidade atual no Spotify. O objetivo foi construir um pipeline em camadas que une as duas fontes e prepara dados para consumo analítico.

## Arquitetura
Arquitetura medalhão no Databricks:

- **Bronze:** ingestão bruta do arquivo ClassicHit e das respostas da API do Spotify.
  - `Carga Bronze - Arquivo.ipynb`
  - `Carga Bronze - API Spotify.ipynb`
  - `Analise Dataset - Bronze ...ipynb`
- **Silver:** limpeza, seleção de colunas e enriquecimento por faixa/artista, cruzando o dataset com metadados do Spotify (álbum, capa, popularidade, gêneros e seguidores do artista quando disponíveis).
  - `Carga Silver - Arquivo.ipynb`
  - `Carga Silver - API Spotify.ipynb`
  - `Analise Dataset - Silver ...ipynb`
- **Gold:** tabela unificada para consumo e dashboard.
  - `Carga Gold.ipynb`
  - `Dashboards.lvdash.json`
- **Monitoria:** `Monitoria Jobs - Databricks.ipynb` acompanha a execução dos jobs.

## Stack
Databricks, PySpark, Delta Lake, API do Spotify, notebooks e dashboard Databricks.

## Como rodar
1. Importe os notebooks para um workspace Databricks.
2. Configure as credenciais da API do Spotify como segredos/variáveis do workspace, nunca no código.
3. Execute as cargas Bronze, depois Silver e por fim Gold, nessa ordem.
4. Abra `Dashboards.lvdash.json` no Databricks para visualizar a camada de consumo.

## Aprendizados
Ingestão de arquivo e API, modelagem em camadas Bronze/Silver/Gold, enriquecimento por chave natural (faixa/artista e `track_id`), preparação de camada Gold para dashboard e monitoria de jobs.

## Observação
Este repositório registra o projeto acadêmico; resultados quantitativos finais não são afirmados aqui para não inventar métricas que não estão documentadas nos notebooks.
