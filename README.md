# 📊 Dashboard Executivo de Vendas e Logística (2010–2021)

> [!IMPORTANT]
> **Aviso sobre os dados:** Todos os números, clientes, pedidos e transações exibidos neste dashboard são **100% fictícios (base sintética)**, desenvolvidos exclusivamente para fins de estudo, análise de dados e portfólio.

🌐 **Acesse o dashboard online (GitHub Pages):**  
👉 **[https://presotto1.github.io/dashboard-vendas-varejo/](https://presotto1.github.io/dashboard-vendas-varejo/)**

---

## 🎯 Objetivo do Projeto

Oferecer uma visão executiva e interativa para apoiar a tomada de decisão em **inteligência comercial**, **rentabilidade** e **eficiência logística** no varejo. O painel consolida 12 anos de histórico (2010–2021, 100.000 transações) em uma aplicação web leve, responsiva e de arquivo único, permitindo navegar da visão estratégica consolidada até o detalhamento analítico por categoria, produto e localidade.

Este painel é a **versão web interativa** — acessível diretamente pelo navegador, sem depender do Power BI Desktop — do mesmo estudo de caso de vendas e logística desenvolvido em Power BI. A versão em Power BI pode ser consultada no repositório [presotto1/power-bi-vendas-pbip](https://github.com/presotto1/power-bi-vendas-pbip).

---

## 🗄️ Arquitetura de Dados (Star Schema)

A modelagem analítica segue o padrão **Star Schema (Esquema Estrela)**, conectando uma tabela fato central a 7 tabelas de dimensão:

- **Tabela Fato**
  - `Fato_Vendas` *(2010–2021)*: registros transacionais de vendas, datas de pedido e entrega, quantidades, valores faturados e chaves estrangeiras.
- **7 Dimensões**
  1. `Canal` — canais de venda (Loja Física e Internet).
  2. `Categoria` — grandes grupos de produtos.
  3. `Subcategoria` — segmentação interna de cada categoria.
  4. `Produto` — catálogo com preço unitário de tabela, custo e tributos.
  5. `Marca` — fabricantes/marcas comercializadas.
  6. `Cliente` — perfil demográfico (gênero, escolaridade, estado civil e cidade).
  7. `Cidade` — localização geográfica (Cidade e UF).

---

## 📈 Principais KPIs e Análises

- **Indicadores Executivos (KPIs):**
  - Receita Bruta e Receita Líquida
  - Lucro e Margem de Lucro (%)
  - Pedidos, Itens Vendidos e Lucro por Pedido
  - Ticket Médio e Clientes Ativos
  - Desconto Médio (%) e Volume Total de Descontos
  - Prazo Médio de Entrega (dias entre venda e entrega)
  - Comparativo automático com o ano anterior (YoY)
- **Análise Automatizada de Insights:** geração dinâmica de destaques executivos conforme o período selecionado (melhor/pior período, variação anual, liderança de categoria, margem, canais e impacto de descontos).
- **Evolução Temporal e Composição Financeira:** gráfico interativo de receita e lucro (anual ou mensal com linha comparativa do ano anterior), participação por canal e decomposição de cada R$ 100 de receita bruta (lucro, custo, tributos e descontos).
- **Análise Interativa por Categoria e Produto (Drill-down):** expansão de cada categoria com filtros por subcategoria, marca, busca textual, ordenação por métrica, Top N e indicador de **Curva ABC**.
- **Segmentação Geográfica Interativa (UF → Cidade → Categoria):** clique em qualquer estado ou cidade para visualizar o mix de categorias mais vendidas localmente e a comparação em pontos percentuais frente à média nacional.
- **Rankings e Perfil Demográfico:** Top 10 Produtos, Top 10 Marcas e distribuição de receita por Gênero, Escolaridade e Estado Civil.

---

## 🛠️ Tecnologias Utilizadas

- **Modelagem & ETL (etapa prévia):** Star Schema e Python (`pandas` e `openpyxl`), utilizados na etapa prévia de ETL (limpeza, tratamento de inconsistências, joins e pré-agregação dos dados) e na geração do arquivo estático `index.html` publicado neste repositório.
- **Front-end:** HTML5, CSS3 (tema escuro responsivo com CSS Grid) e JavaScript interativo (gráficos SVG nativos sem dependências externas).
- **Publicação:** GitHub Pages (`index.html` autocontido, pronto para execução estática).

---

## 📁 Estrutura Principal

```text
├── index.html  # Dashboard executivo autocontido publicado no GitHub Pages
└── README.md   # Documentação do projeto
```
