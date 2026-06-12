<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F9BD4,50:2E75B6,100:16265F&height=200&section=header&text=Power%20BI%20—%20Financial%20Sample&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Relatório%203%20Páginas%20com%20DAX%20Avançado%20e%20Análise%20Geográfica&descAlignY=58&descSize=18" width="100%"/>

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://microsoft.com/excel)
[![DAX](https://img.shields.io/badge/DAX-Avançado-orange?style=for-the-badge)](https://learn.microsoft.com/pt-br/dax/)

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](https://microsoft.com/excel)
[![DAX](https://img.shields.io/badge/DAX-FF6F00?style=flat-square)](https://learn.microsoft.com/pt-br/dax/)
[![Maps](https://img.shields.io/badge/Mapas-Geográficos-4CAF50?style=flat-square)](https://powerbi.microsoft.com/)
[![YoY](https://img.shields.io/badge/YoY%2FMoM-Análise%20Temporal-blueviolet?style=flat-square)](https://github.com/fassir)

</div>

---

## 🎯 Sobre o Projeto

Relatório **Power BI de 3 páginas** construído sobre o dataset **Financial Sample** (`Financial Sample.xlsx`), com análises multidimensionais: visão de produto e tendência (Página 1), KPIs e análise por país (Página 2), e mapas geográficos de Sales e Profit (Página 3). Inclui medidas DAX avançadas com inteligência de tempo (YoY, MoM).

---

## 🗂️ Estrutura do Repositório

```
power_bi_1/
├── Financial Sample.xlsx       # Dataset fonte
├── relatorio_3paginas.pbix     # Relatório Power BI (3 páginas)
└── README.md
```

---

## 💡 Tecnologias

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=windows&theme=dark)](https://powerbi.microsoft.com/)

</div>

| Tecnologia | Uso |
|------------|-----|
| Power BI Desktop | Relatório de 3 páginas |
| Excel (Financial Sample) | Fonte de dados primária |
| DAX | Ticket Médio, Margem %, YoY, MoM |
| Power Query (M) | Tratamento e modelagem de dados |
| Mapa Preenchido | Visualização geográfica |

---

## 📊 Página 1 — Produto e Tendência

<div align="center">

```
┌──────────────────────────────────────────────────────────────┐
│  📦 Análise por Produto e Tendência Temporal                 │
├──────────────────────────┬───────────────────────────────────┤
│  🥧 Pizza               │  📈 Área                          │
│  (Participação de        │  (Tendência de vendas             │
│   receita por produto)   │   ao longo do tempo)              │
├──────────────────────────┴───────────────────────────────────┤
│  📊 Colunas Clusterizadas                                    │
│  (Comparativo de Sales vs COGS por produto)                  │
├──────────────────────────────────────────────────────────────┤
│  Segmentadores: Produto │ Período │ País                     │
└──────────────────────────────────────────────────────────────┘
```

</div>

| Visual | Tipo | Dimensão | Métrica |
|--------|------|----------|---------|
| Participação por produto | Pizza | Product | Sales |
| Tendência temporal | Área | Mês/Ano | Sales |
| Sales vs COGS | Colunas Clusterizadas | Product | Sales, COGS |

---

## 📊 Página 2 — KPIs e Análise por País

<div align="center">

```
┌──────────────────────────────────────────────────────────────┐
│  🎯 KPIs: Vendas │ Lucro │ Ticket Médio │ Margem %          │
├──────────────────────────────────────────────────────────────┤
│  🌍 Barras Horizontais: Top países por Sales                 │
│  Destaques: 🇩🇪 Alemanha │ 🇨🇦 Canadá │ 🇲🇽 México │ 🇫🇷 França │
├──────────────────────────────────────────────────────────────┤
│  📉 Variação YoY e MoM por país                              │
├──────────────────────────────────────────────────────────────┤
│  Segmentadores: País │ Categoria │ Período                   │
└──────────────────────────────────────────────────────────────┘
```

</div>

---

## 📊 Página 3 — Mapas Geográficos

<div align="center">

```
┌──────────────────────────────────────────────────────────────┐
│  🗺️ Mapa Preenchido: Sales por País                          │
│  [Escala de cor: branco → azul escuro, por volume de vendas] │
├──────────────────────────────────────────────────────────────┤
│  🗺️ Mapa Preenchido: Profit por País                         │
│  [Escala de cor: vermelho (negativo) → verde (positivo)]     │
├──────────────────────────────────────────────────────────────┤
│  Tooltip: país, sales, profit, margem %                      │
│  Segmentadores: Categoria │ Período                          │
└──────────────────────────────────────────────────────────────┘
```

</div>

---

## 🔢 Medidas DAX

<details>
<summary><strong>📐 Medidas implementadas</strong></summary>

```dax
-- Ticket Médio
Ticket Médio =
DIVIDE([Total Vendas], [Total Unidades], 0)

-- Margem %
Margem % =
DIVIDE([Lucro Total], [Total Vendas], 0)

-- Variação YoY (Ano sobre Ano)
Variação YoY =
VAR atual    = [Total Vendas]
VAR anterior = CALCULATE(
    [Total Vendas],
    SAMEPERIODLASTYEAR(Calendario[Data])
)
RETURN
    IF(
        ISBLANK(anterior),
        BLANK(),
        DIVIDE(atual - anterior, anterior, 0)
    )

-- Variação MoM (Mês sobre Mês)
Variação MoM =
VAR atual    = [Total Vendas]
VAR anterior = CALCULATE(
    [Total Vendas],
    PREVIOUSMONTH(Calendario[Data])
)
RETURN
    DIVIDE(atual - anterior, anterior, 0)

-- COGS Total
COGS Total = SUM(financials[COGS])

-- Desconto Total
Desconto Total = SUM(financials[Discounts])
```

</details>

---

## 📈 Insights Encontrados

<details>
<summary><strong>🔍 Principais descobertas do dataset</strong></summary>

### Por País (Lucro)
```
🥇 Alemanha    — maior volume de lucro absoluto
🥈 Canadá      — segunda posição em profit total
🥉 México      — crescimento expressivo em 2014
🏅 França      — melhor margem percentual entre os top 4
```

### Por Período
```
📅 Picos de vendas identificados:
   • Junho/Julho  — alta sazonal no mid-year
   • Dezembro     — pico de fim de ano (holiday season)
```

### Por Produto
```
🚲 Velo         — líder em receita total
🏔️ VTT          — segundo em receita total
📦 Paseo        — líder em unidades vendidas
💡 Montana      — melhor margem relativa
```

</details>

---

## 🌍 Países no Dataset

| País | Participação estimada | Destaque |
|------|----------------------|----------|
| Alemanha | Alta | Maior lucro absoluto |
| Canadá | Alta | Segundo em profit |
| México | Média | Maior crescimento YoY |
| França | Média | Melhor margem |
| Estados Unidos | Média | Volume de unidades |
| Índia | Baixa | Oportunidade de expansão |

---

## 🚀 Como Usar

1. **Baixe** `Financial Sample.xlsx` e o arquivo `.pbix`
2. **Abra** o Power BI Desktop
3. **Carregue** o `.pbix` e atualize o caminho do Excel se necessário
4. **Navegue** pelas 3 páginas usando a barra inferior
5. Use os **segmentadores** para filtrar por país, produto e período

---

## 👤 Autor

<div align="center">

**Fabio Piassi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/fabio-piassi)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fassir)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16265F,50:2E75B6,100:1F9BD4&height=120&section=footer" width="100%"/>
