Otimização de Layout e Cross-Selling no Varejo via Market Basket Analysis

📊 Visão Geral do Projeto
Este projeto de Data Science foi desenvolvido para extrair inteligência de dados a partir do histórico de transações de uma unidade de rede de supermercados. 
O foco central é compreender as interações entre produtos no carrinho do consumidor para fundamentar decisões estratégicas de organização física e vendas.

🎯 Objetivos
Identificar Padrões de Consumo: Minerar associações ocultas entre produtos (ex: itens de churrasco e acompanhamentos).
Otimização de Layout: Propor uma reorganização física de corredores e ilhas, posicionando "produtos isca" próximos a "produtos alvo" para facilitar a jornada de compra.
Aumento do Ticket Médio: Estimular a inclusão de itens adicionais através de gatilhos de conveniência baseados em confiança estatística.

🛠️ Metodologia e Técnicas Utilizadas
O projeto utilizou uma abordagem analítica voltada para mineração de regras de associação, empregando as seguintes ferramentas:
Algoritmo Apriori: Utilizado para a identificação de conjuntos de itens frequentes e geração de regras de associação.
Market Basket Analysis (MBA): Técnica aplicada para entender o comportamento de compra conjunta.
Métricas de Avaliação: Utilização de indicadores de Suporte, Confiança e Lift para validar a relevância das associações encontradas.
Processamento de Dados: Emprego da linguagem Python e bibliotecas como pandas, mlxtend e numpy para manipulação e aplicação dos algoritmos.

💡 Principais Achados e Regras de Associação
A análise buscou identificar regras robustas que atendessem aos critérios de sucesso estabelecidos: Confiança de 75% e Lift > 1.2.
Associações Estratégicas: Identificação de itens que servem como gatilhos para a compra de outros, permitindo a criação de combos ou agrupamentos físicos.
Comportamento de Itens Críticos: Mapeamento de categorias que possuem alta frequência e forte correlação com produtos complementares.

🚀 Implementação e Produção
Para operacionalizar os resultados, o projeto previu as seguintes etapas de implementação:
Plano de Ação de Layout: Redesenho da disposição de categorias críticas nas gôndolas com base nas regras de maior Lift.
Estratégia de Cross-Selling: Implementação de ofertas casadas e sugestões de compra baseadas na probabilidade de associação de itens.
Relatório Gerencial: Documentação dos achados para suporte à tomada de decisão dos gestores da unidade.
