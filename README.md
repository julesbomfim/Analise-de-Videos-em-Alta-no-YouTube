# Análise de Vídeos em Alta no YouTube (Sprint 12)

Este repositório contém o projeto final do Sprint 12, focado em "Relatar uma História Usando Dados". O objetivo é analisar dados de vídeos que estiveram em alta no YouTube para identificar padrões e extrair insights que possam ajudar criadores de conteúdo a otimizar suas estratégias de publicação.

A análise foi consolidada em um dashboard interativo no Tableau e uma apresentação em PDF.

## 📂 Deliverables do Projeto

Este projeto é composto por três entregas principais:

1.  **Dashboard Interativo (Tableau Public)**: Um painel interativo que permite explorar os dados e os insights da análise.
    -   **Link para o Dashboard:** [Análise de vídeos em alta no YouTube](https://public.tableau.com/app/profile/jules.bomfim.mangueira/viz/ProjetoTripleten/AnlisedevdeosemaltanoYouTube?publish=yes)

2.  **Apresentação em PDF**: Um documento que resume o contexto do projeto, a metodologia, os principais achados e as recomendações estratégicas. O arquivo está incluído neste repositório.
    -   `Apresentação da Análise de vídeos em alta no YouTube.pdf`

3.  **Conjunto de Dados**: O arquivo `.csv` processado e utilizado como fonte de dados para o dashboard no Tableau.
    -   `trending_by_time.csv`

## 🎯 Objetivo da Análise

O objetivo principal desta análise é responder a perguntas de negócio que ajudem criadores de conteúdo a aumentar a visibilidade e o engajamento de seus vídeos. As principais questões investigadas foram:

-   Quais categorias de vídeo são mais populares e têm maior chance de aparecer "em alta"?
-   Quais são os melhores dias da semana e horários para publicar um vídeo?
-   Como as métricas de engajamento (visualizações, likes, dislikes e comentários) se relacionam?
-   Características do título (como o uso de letras maiúsculas e o comprimento) influenciam o desempenho do vídeo?

## 🛠️ Metodologia

O projeto foi desenvolvido seguindo as seguintes etapas:

1.  **Extração e Preparação dos Dados**: Os dados brutos sobre vídeos em alta no YouTube foram processados e limpos utilizando Python com a biblioteca Pandas. Foram criadas novas colunas, como dia da semana e hora da publicação, para enriquecer a análise.
2.  **Visualização e Criação do Dashboard**: O conjunto de dados preparado (`trending_by_time.csv`) foi carregado no Tableau. Foram criadas diversas visualizações para explorar os dados e responder às perguntas de negócio. Essas visualizações foram consolidadas em um dashboard interativo.
3.  **Análise e Geração de Insights**: Com base nos gráficos do dashboard, foram identificados padrões e tendências, que foram documentados e explicados.
4.  **Apresentação dos Resultados**: Os principais achados e recomendações foram compilados em uma apresentação em formato PDF.

## 📈 Principais Conclusões e Recomendações

-   **Categorias Populares**: As categorias de **Entretenimento** e **Música** são as que mais aparecem nos vídeos em alta, representando as maiores oportunidades de visibilidade.
-   **Melhores Dias para Publicar**: **Terça-feira e Quarta-feira** são os dias com o maior número de vídeos em alta. O fim de semana, por outro lado, apresenta menor volume.
-   **Engajamento**: Existe uma forte correlação positiva entre **visualizações, likes e comentários**, indicando que vídeos que geram discussões tendem a ter um desempenho geral melhor.
-   **Otimização de Títulos**: Títulos inteiramente em **maiúsculas** tendem a ter um desempenho inferior em termos de visualizações em comparação com títulos que usam maiúsculas de forma padrão (apenas no início das palavras).

**Recomendação Final**: Para maximizar as chances de um vídeo entrar "em alta", os criadores devem focar em categorias de grande apelo (como Entretenimento), programar suas publicações para o meio da semana (terças e quartas) e criar títulos que incentivem o engajamento sem abusar do uso de letras maiúsculas.

## 💻 Ferramentas Utilizadas
-   **Python (Pandas)** para limpeza e preparação dos dados.
-   **Tableau Public** para criação de visualizações e do dashboard interativo.
