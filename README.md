# Carga tributária do Brasil (1990-2024)

![Dashboard](dashboard-carga-tributaria.png.jpeg)
## Pergunta
Como a carga tributária do Brasil evoluiu e de onde ela vem?

## Base de dados
- Receitas tributárias por país (classificação OCDE), importada em PostgreSQL
- 517.709 linhas; cada linha = ano + área + nível de governo + categoria de imposto
- Brasil identificado como `BRA`, série de 1990 a 2024
- Fonte: OCDE, "Estatísticas globais de receita", via [Base dos Dados](https://basedosdados.org/dataset/b0164aa7-1cbe-455c-8776-23de5022f4e8?table=522459d1-6e39-484d-ba0d-d26125175333)

## Cuidados com os dados
- A base tem categorias "pai" e "filha" e vários níveis de governo. Somar tudo duplicaria os valores.
- Usei `government_level_id = 'S13'` (governo geral) e `tax_category_parent_id = '_T'` (6 categorias de topo).
- Validei que S13 é a soma dos subníveis. Em 2024, 15,71 + 7,74 + 2,14 + 8,09 = 33,68% do PIB.

## Consulta principal (SQL)
```sql
SELECT year,
       SUM(pct_gdp) AS carga_tributaria_pct_pib
FROM receitas_tributarias
WHERE reference_area = 'BRA'
  AND government_level_id = 'S13'
  AND tax_category_parent_id = '_T'
GROUP BY year
ORDER BY year;
```

## Principais resultados
1. A carga subiu de 27,8% (1990) para 33,7% (2024), o maior valor da série.
2. O menor valor foi 22,9%, em 1991.
3. Entre 2005 e 2019 ficou estável, entre 31% e 33% do PIB.
4. Em 2024, o governo federal responde por cerca de 47% da arrecadação.

## Ferramentas
PostgreSQL, SQL, Power BI (medidas em DAX)

## Arquivo do dashboard
O arquivo `.pbix` está neste repositório. Ele usa uma conexão com PostgreSQL local; para atualizar os dados, é preciso recriar a tabela `receitas_tributarias` e importar o CSV da fonte.
