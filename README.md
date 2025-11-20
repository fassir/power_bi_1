## Relatório do Desafio Power BI — Síntese e Conclusões

Este relatório descreve a estrutura com as principais conclusões e recomendações que podem ser obtidas a partir dos visuais. A partir do conjunto de dados anexado `Fincial Sample.xlx` a este repositório, as análises e conclusões são formuladas gerando o `Treinamento_Financial_Sample.pbix`.

### 1. Resumo Executivo

Construímos a estrutura do relatório conforme o enunciado (três páginas com KPIs, análises por produto, por país e mapas). A partir da leitura do arquivo `Financial Sample.csv` foram extraídos insights operacionais e comerciais que orientam recomendações imediatas.

Observações principais (dados observados): mercados com maior contribuição de lucro incluem Alemanha, Canada, Mexico e France; produtos com maiores receitas são, entre os mais recorrentes nos dados, `Velo`, `VTT`, `Paseo` e `Amarilla`/`Carretera`; meses com picos recorrentes de vendas: junho, julho e dezembro. Há registros pontuais de operações com lucro negativo que devem ser investigados.

### 2. Objetivos

- Implementar um relatório de Power BI com as páginas solicitadas: Produto (participação e preço médio), Tendência por Ano/Mês/Segment, KPIs e Análise por País, Mapas de Sales/Profit.
- Gerar medidas úteis: `Ticket Médio`, `Margem`, variações % (YoY / MoM) e tooltips ricos para suporte à tomada de decisão.

### 3. Metodologia (resumo)

- Carregamento do `Financial Sample.xlsx` e normalização dos campos numéricos.
- Criação das medidas DAX fundamentais e configuração de slicers para `Ano` e `Mês`.
- Construção dos visuais: pizza, área, colunas clusterizadas, cartões, barras e mapas; renomear visuais para títulos claros.

### 4. Estrutura do relatório (visuais principais)

- Página 1 — Produto e Tendência: participação de vendas por produto (pizza); preço médio por produto (área); contagem de vendas por Ano-Mês e Segmento (colunas clusterizadas) com filtros por Ano/Mês.
- Página 2 — KPIs e País: cartões (`Total Sales`, `Total Units Sold`), `Profit por País` (pizza), `Profit por Ano-Mês` (barras) e `Sales por País` (barras).
- Página 3 — Mapas e Segmentos: mapa de `Sales` e `Units Sold` por país; mapa de `Profit` por país; pizza de `Profit por Segmento`.

### 5. Conclusões extraídas do `Financial Sample.csv` (análise lógica)

- Produtos que lideram receita e aparecem consistentemente com altos valores de `Sales`: `Velo` e `VTT` — são drivers primários de receita e devem ser monitorados por margem e custo.
- `Paseo` e `Amarilla`/`Carretera` também apresentam vendas expressivas em mercados específicos (ex.: United States, Mexico, Canada) — mostram potencial de faturamento elevado.
- Países que mais contribuem para o `Profit` observado: Alemanha, Canada, Mexico e France — quando combinados com produtos de alto ticket (por exemplo, `Velo`/`VTT` em versões de preço elevado) geram fatias relevantes do lucro total.
- Segmento `Government` aparece com muitos registros de ticket alto e lucros absolutos elevados; `Small Business` e `Enterprise` contribuem fortemente também, porém com maior variabilidade (há casos de margem negativa em `Enterprise`).
- Sazonalidade: concentrações de vendas e lucro em `June`, `July` e `December` sugerem picos sazonais. Isso orienta planejamento de estoque e campanhas promocionais.
- Anomalias a investigar: várias linhas com `Profit` negativo em combinações de produto/segmento/país (ex.: alguns `Enterprise` em `Velo`/`Paseo`) e registros com descontos elevados que chegam a reduzir substancialmente a margem.

### 6. Insights acionáveis e recomendações

- Auditar casos com lucro negativo: validar se são erros de custo, promoções, devoluções ou problemas de ingestão de dados.
- Revisar políticas de desconto onde `Sales` são altas mas `Profit` é baixo; considerar limites de desconto por segmento.
- Preparar campanhas sazonalmente para meses com pico (junho/julho/dezembro); para meses de baixa testar ofertas controladas por margem.
- Enriquecer tooltips com `Ticket Médio = DIVIDE([Sales], [Units Sold])`, `Margem = DIVIDE([Profit], [Sales])` e métricas YoY/MoM para permitir decisões rápidas no relatório.
