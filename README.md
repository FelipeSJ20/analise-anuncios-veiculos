# Dashboard Interativo de Anúncios de Veículos

Aplicação web interativa para explorar anúncios de veículos usados e
perceber como a quilometragem se relaciona com o preço anunciado.

**App publicada:** https://my-new-repo-2-owul.onrender.com

## Pergunta de análise

Como se distribui a quilometragem dos veículos anunciados e que relação
existe entre quilometragem (desgaste/uso) e preço? A leitura é descritiva:
mostra associações nos dados, sem afirmar causalidade.

## O que a app faz

- **Histograma de quilometragem** — distribuição da quilometragem dos
  veículos anunciados.
- **Dispersão preço × quilometragem** — cruza as duas variáveis para
  identificar relações visuais entre desgaste e valor do carro.
- Gráficos interativos com **Plotly** (zoom, tooltip ao passar o cursor,
  ajuste dinâmico).
- Os gráficos só são gerados quando o utilizador clica nos botões
  respetivos, para a página carregar mais depressa.

## Dados

- Fonte: `vehicles_us.csv` (anúncios de veículos, incluído no repositório).
- Amostra: anúncios de veículos usados (vehicles_us.csv), explorados no notebook de EDA em notebooks/EDA.ipynb.

## Tecnologias

- Python, Pandas (leitura e preparação do CSV)
- Plotly (visualização interativa)
- Streamlit (aplicação web e publicação)

## Como correr localmente

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Estrutura

- `app.py` — aplicação Streamlit
- `notebooks/` — análise exploratória (EDA)
- `vehicles_us.csv` — dados
- `requirements.txt` — dependências

## Limitações e melhoria futura

- Os dados são um retrato de anúncios num dado momento: preços anunciados
  não são preços de venda, e pode haver anúncios duplicados ou incompletos.
- A relação preço × quilometragem não controla outras variáveis (ano,
  marca, tipo de combustível, estado do veículo).
- Melhoria futura: filtros por marca/ano/combustível e uma leitura da
  relação preço × quilometragem dentro de cada segmento.
