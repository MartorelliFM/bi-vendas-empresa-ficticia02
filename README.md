# bi-vendas-empresa-ficticia02

Dashboard de vendas, custo, margem de lucro e KPI


\## 🔄 Tratamento de Dados (ETL) e Modelagem



Antes da construção dos visuais, as bases passaram por etapas de limpeza e padronização no Power Query:



\- \*\*Clientes:\*\* Promoção da primeira linha como cabeçalho para reconhecimento correto das colunas.

\- \*\*Produtos:\*\* Promoção da primeira linha como cabeçalho e remoção de registro com ID duplicado (identificado via agrupamento).

\- \*\*Pedidos:\*\* Identificação e remoção de registro com ID duplicado, garantindo a integridade da chave primária.

\- \*\*Modelagem Relacional (Star Schema):\*\* Relacionamentos configurados de um-para-muitos (`1:\*`) entre as dimensões (\*\*Clientes\*\*, \*\*Pedidos\*\* e \*\*Produtos\*\*) e a tabela fato (\*\*Vendas\*\*).

!\[Modelo de Relacionamento](modelo-relacionamento.jpg)



## 📊 Perguntas de Negócio Respondidas

1. **Qual foi o total de valor venda considerando cada modo de envio dos pedidos?**
   - **Resultado:** O valor total de vendas acumulado foi de **12,6 milhões**, distribuído entre **Classe Padrão** (**7,6 Mi**), **Segunda Classe** (**2,6 Mi**), **Primeira Classe** (**1,8 Mi**) e **Mesmo Dia** (**0,7 Mi**).
   - **Visual:** Gráfico de Cascata (`Total de Vendas por Modo de Envio`).

2. **Quais mercados tiveram o maior custo médio de envio dos produtos vendidos?**
   - **Resultado:** O mercado **APAC** apresentou o maior custo médio de envio (**29,14**), seguido de perto por **US** (**28,94**), **EU** (**27,84**) e **LATAM** (**26,46**). Os menores custos médios ficaram com **Africa** (**19,44**), **Canada** (**17,78**) e **EMEA** (**17,48**).
   - **Visual:** Gráfico Treemap (`Maior Custo Médio de Envio`).

3. **A empresa tem como objetivo (meta) manter uma média de 350 para o valor de venda todos os meses. Mostre um indicador (KPI) com o valor médio de venda. A empresa ficou abaixo ou acima da meta no mês de Abril/2014?**
   - **Resultado:** A empresa ficou **abaixo da meta**, registrando um valor médio de venda de **229,62** em Abril/2014 frente ao objetivo estipulado de **350,00**.
   - **Visual:** Gráfico de Medidor/Indicador (`Média de Valor Venda`) combinado com segmentações de dados por **Ano** e **Mês**.

4. **Considere que o lucro é equivalente a: valor venda - custo envio. Qual categoria de produto apresentou maior lucro médio?**
   - **Resultado:** A categoria **Tecnologia** apresentou o maior lucro médio (registrando **412,69** ou **50,29%** no recorte de Abril/2014), seguida por **Móveis** (**297,93** / **36,31%**) e **Material de Escritório** (**111,04** / **13,53%**).
   - **Modelagem DAX:** Criação da coluna calculada `Lucro = Vendas[Valor Venda] - Vendas[Custo Envio]` na tabela fato `Vendas`.
   - **Visual:** Gráfico de Rosca (`Média de Lucro por Categoria`).

5. **Qual foi o comportamento da margem de lucro ao longo do tempo? Considere a margem de lucro como o lucro dividido pelo valor venda.**
   - **Resultado:** A margem de lucro apresenta comportamento cíclico e tendência de crescimento ao longo do ano (partindo de **33 Mil** em Jan/2011, atingindo pico intermediário de **81 Mil** em Jun/2011, recuando para **43 Mil** em Jul/2011 e alcançando o maior patamar em Dez/2011 com **113 Mil** no recorte filtrado de 2011).
   - **Modelagem DAX:** Criação da coluna calculada `Margem Lucro = ROUND(DIVIDE(Vendas[Lucro], Vendas[Valor Venda]) * 100, 2)` na tabela fato `Vendas`.
   - **Visual:** Gráfico de Linhas (`Comportamento da Margem de Lucro ao Longo do Tempo`).

