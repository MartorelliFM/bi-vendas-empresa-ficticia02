# bi-vendas-empresa-ficticia02

Dashboard de vendas, custo, margem de lucro e KPI





\## 🔄 Tratamento de Dados (ETL) e Modelagem



Antes da construção dos visuais, as bases passaram por etapas de limpeza e padronização no Power Query:



\- \*\*Clientes:\*\* Promoção da primeira linha como cabeçalho para reconhecimento correto das colunas.

\- \*\*Produtos:\*\* Promoção da primeira linha como cabeçalho e remoção de registro com ID duplicado (identificado via agrupamento).

\- \*\*Pedidos:\*\* Identificação e remoção de registro com ID duplicado, garantindo a integridade da chave primária.

\- \*\*Modelagem Relacional (Star Schema):\*\* Relacionamentos configurados de um-para-muitos (`1:\*`) entre as dimensões (\*\*Clientes\*\*, \*\*Pedidos\*\* e \*\*Produtos\*\*) e a tabela fato (\*\*Vendas\*\*).



!\[Modelo de Relacionamento](modelo-relacionamento.jpg)

