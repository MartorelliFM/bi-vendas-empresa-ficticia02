# Dashboard de Vendas, Custo, Margem de Lucro e KPI — Power BI

![Visualização do Dashboard](dashboard-vendas-kpi.jpg)

Repositório com o dashboard executivo interativo desenvolvido em Power BI para análise de desempenho comercial, logística, lucratividade e acompanhamento de metas a partir de uma base relacional de vendas globais.

---

## 📌 Visão Geral do Projeto
Este projeto consolida dados transacionais e dimensionais em um modelo estrela (*Star Schema*) para apoiar a tomada de decisão gerencial. O painel responde a cinco perguntas estratégicas de negócio envolvendo faturamento por modal logístico, custos de frete por mercado, atingimento de meta mensal (KPI), lucratividade por categoria de produto e evolução da margem de lucro ao longo do tempo.

---

## 🔄 Tratamento de Dados (ETL) e Modelagem

Antes da construção dos visuais, as quatro tabelas base (`Clientes`, `Pedidos`, `Produtos` e `Vendas`) passaram por etapas de higienização e modelagem:

- **Clientes:** Promoção da primeira linha como cabeçalho no Power Query para reconhecimento correto dos atributos.
- **Produtos:** Promoção da primeira linha como cabeçalho e remoção de registro com ID duplicado (identificado via agrupamento).
- **Pedidos:** Identificação e remoção de registro com ID duplicado, assegurando a integridade da chave primária.
- **Modelagem Relacional (Star Schema):** Relacionamentos configurados de um-para-muitos (`1:*`) entre as dimensões (**Clientes**, **Pedidos** e **Produtos**) e a tabela fato (**Vendas**).

### Cálculos em DAX
- **Lucro (Coluna Calculada):** `Lucro = Vendas[Valor Venda] - Vendas[Custo Envio]`
- **Margem de Lucro (Coluna Calculada):** `Margem Lucro = ROUND(DIVIDE(Vendas[Lucro], Vendas[Valor Venda]) * 100, 2)`

---

## 📊 Perguntas de Negócio Respondidas

1. **Qual foi o total de valor venda considerando cada modo de envio dos pedidos?**
   - **Resultado:** O faturamento total acumulado foi de **12,6 milhões**, composto por **Classe Padrão** (**7,6 Mi**), **Segunda Classe** (**2,6 Mi**), **Primeira Classe** (**1,8 Mi**) e **Mesmo Dia** (**0,7 Mi**).
   - **Visual:** Gráfico de Cascata (`Total de Valor de Vendas por Modo de Envio`).

2. **Quais mercados tiveram o maior custo médio de envio dos produtos vendidos?**
   - **Resultado:** No acumulado geral, o mercado **APAC** apresentou o maior custo médio de envio (**29,14**), seguido por **US** (**28,94**), **EU** (**27,84**) e **LATAM** (**26,46**). Os menores custos médios ficaram com **Africa** (**19,44**), **Canada** (**17,78**) e **EMEA** (**17,48**).
   - **Visual:** Gráfico Treemap (`Média de Custo de Envio por Mercado`).

3. **A empresa tem como objetivo (meta) manter uma média de 350 para o valor de venda todos os meses. Mostre um indicador (KPI) com o valor médio de venda. A empresa ficou abaixo ou acima da meta no mês de Abril/2014?**
   - **Resultado:** A empresa ficou **abaixo da meta**, registrando valor médio de venda de **229,62** em Abril/2014 frente ao objetivo estipulado de **350,00**.
   - **Visual:** Gráfico de Medidor/Indicador (`KPI - Média de Valor Venda`) integrado à segmentação temporal.

4. **Considere que o lucro é equivalente a: valor venda - custo envio. Qual categoria de produto apresentou maior lucro médio?**
   - **Resultado:** A categoria **Tecnologia** liderou o lucro médio (representando **50,3%** no recorte de 2011 e **412,69** / **50,29%** em Abril/2014), seguida por **Móveis** (**36,3%**) e **Material de Escritório** (**13,5%**).
   - **Visual:** Gráfico de Rosca (`Média de Lucro por Categoria`).

5. **Qual foi o comportamento da margem de lucro ao longo do tempo? Considere a margem de lucro como o lucro dividido pelo valor venda.**
   - **Resultado:** A margem de lucro apresentou comportamento cíclico com tendência de crescimento ao longo do ano (partindo de **33 Mi** em Jan/2011, atingindo pico intermediário de **91 Mi** em Jun/2011, recuando para **42 Mi** em Jul/2011 e alcançando o maior patamar em Dez/2011 com **113 Mi**).
   - **Visual:** Gráfico de Linhas (`Comportamento da Margem de Lucro ao Longo do Tempo`).

---

## ⚙️ Funcionalidades e Design
- **Segmentação Hierárquica:** Filtro interativo de **Ano e Mês** no cabeçalho superior direito para análise temporal dinâmica de todos os indicadores.
- **Identidade Visual Customizada:** Plano de fundo projetado com containers individuais, ícones temáticos e fundos transparentes nos visuais para facilitar a leitura executiva.

---

## 🛠️ Tecnologias Utilizadas
- **Power BI Desktop** (Modelagem Relacional, DAX e Visualização de Dados)
- **Power Query** (ETL, limpeza e tratamento de duplicatas)
- **GitHub Desktop** (Versionamento e documentação de portfólio)