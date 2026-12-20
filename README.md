# Desafio UX – Relatório de Vendas (Power BI)

Relatório em Power BI criado para o desafio proposto pela professora. O painel analisa o desempenho de vendas, descontos, lucro e produção a partir de uma base financeira, em três páginas navegáveis.

## Base de dados

- **Fonte:** `Financial Sample.xlsx` (tabela `financials`), importada via Power Query.
- **Volume:** 700 linhas, de setembro/2013 a dezembro/2014.
- **Dimensões:** Segment (5), Country (5), Product (6) e Discount Band (4).
- **Principais colunas numéricas:** Units Sold, Manufacturing Price, Sale Price, Gross Sales, Discounts, Sales, COGS e Profit.
- **Países:** Canada, France, Germany, Mexico e United States of America.
- **Segmentos:** Channel Partners, Enterprise, Government, Midmarket e Small Business.
- **Produtos:** Amarilla, Carretera, Montana, Paseo, VTT e Velo.

### Medida DAX criada

| Medida | Expressão | Uso |
|---|---|---|
| `meta_bruta` | `SUM('financials'[Gross Sales]) * 1.3` | Meta de vendas (30% acima do total de vendas brutas) |

## Páginas do relatório

### 1. Home
Visão geral das vendas e das metas.
- **Cards:** meta de vendas (`meta_bruta`) e total vendido (Gross Sales).
- **Gráfico de barras agrupadas:** unidades vendidas por país.
- **Tabela:** quantidade vendida por produto.

### 2. Relatório
Descontos, lucro e composição das vendas.
- **Cards:** total de descontos concedidos no período e lucro líquido.
- **Gráfico de rosca:** total de vendas por produto.
- **Gráfico de funil:** vendas por segmento.

### 3. Relatório 2
Produção e evolução financeira.
- **Cards:** valor e total de itens produzidos (Manufacturing Price).
- **Gráfico de colunas verticais:** valor de produção por mês.
- **3 gráficos de área:** total de descontos, lucro e vendas brutas.

A navegação entre as páginas é feita pelo seletor de páginas (*page navigator*) presente em cada uma delas.

## Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Abra o arquivo `desafio_UX.pbix`.
3. Se o Power BI não encontrar os dados, atualize o caminho da fonte em **Transformar dados > Configurações da fonte de dados**. O arquivo foi criado apontando para um caminho local do computador do autor.

## Ferramentas

- Power BI Desktop
- Power Query (M)
- DAX
