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

