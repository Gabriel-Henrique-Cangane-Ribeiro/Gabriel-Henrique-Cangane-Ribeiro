<h1 align="center">Gabriel Henrique</h1>

<p align="center">
  <b>Engenheiro de Dados · Analytics · Business Intelligence</b><br>
  Dados para meios de pagamento e crédito, do sistema transacional ao indicador.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-1f6feb?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/SQL-1f6feb?style=flat-square" alt="SQL">
  <img src="https://img.shields.io/badge/PostgreSQL-1f6feb?style=flat-square" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQL%20Server-1f6feb?style=flat-square" alt="SQL Server">
  <img src="https://img.shields.io/badge/AWS-1f6feb?style=flat-square" alt="AWS">
  <img src="https://img.shields.io/badge/Power%20BI-1f6feb?style=flat-square" alt="Power BI">
  <img src="https://img.shields.io/badge/Metabase-1f6feb?style=flat-square" alt="Metabase">
  <a href="https://www.linkedin.com/in/gabriel-henrique-cangane-ribeiro/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square" alt="LinkedIn"></a>
</p>

<p align="center">
  <img src="/metrics.overview.svg" width="49%" align="top" alt="Atividade no GitHub: commits, pull requests e calendário de contribuições">
  <img src="/metrics.stack.svg" width="49%" align="top" alt="Linguagens mais usadas e projetos em destaque">
</p>

<p align="center"><sub>Painel atualizado todos os dias por GitHub Actions. Inclui contribuições em repositórios privados.</sub></p>

---

## Sobre mim

Sou engenheiro de dados com atuação multidisciplinar em engenharia de dados, analytics e business intelligence. Trabalho no setor de meios de pagamento e crédito, onde construo e mantenho os pipelines que levam a informação dos sistemas transacionais até os indicadores usados pela operação e pela diretoria.

Gosto de acompanhar o dado de ponta a ponta: da integração da fonte à regra de negócio, e dela ao dashboard. Meu interesse de longo prazo é o mercado financeiro, e é para ele que direciono meus estudos em engenharia de dados, ciência de dados e inteligência artificial.

## Atuação atual

| Frente | O que faço |
|---|---|
| **Pipelines ETL/ELT** | Desenvolvimento e manutenção em Python: integração de diferentes fontes, processamento, transformação e carga em camadas bronze, silver e gold. |
| **Automação** | Rotinas de processamento e integração que aumentam a eficiência e a confiabilidade dos processos. |
| **SQL e modelagem** | Desenvolvimento, otimização e manutenção de consultas; modelagem e estruturação de bancos de dados relacionais. |
| **Migração e integração** | Projetos de migração, integração e reestruturação de bancos de dados, incluindo ambientes multi-tenant. |
| **Bancos de dados** | PostgreSQL, Microsoft SQL Server e serviços de banco de dados da AWS, com atenção a desempenho, organização e disponibilidade. |
| **BI e analytics** | Dashboards e modelos analíticos em Power BI (DAX, Power Query) e Metabase, transformando requisitos de negócio em indicadores. |
| **Requisitos** | Análise de requisitos técnicos e de negócio para o desenho de soluções orientadas a dados. |
| **IA e estatística** | Exploração de inteligência artificial, análise estatística e modelagem preditiva para identificar oportunidades de melhoria. |

## Tecnologias

| Área | Ferramentas |
|---|---|
| Linguagens | Python, SQL |
| Processamento | Polars, SQLAlchemy |
| Bancos de dados | PostgreSQL, Microsoft SQL Server, AWS |
| BI | Power BI, DAX, Power Query, Metabase |
| Infraestrutura | Docker, Git, GitHub Actions |

## Projetos

| Projeto | O que é | Tecnologias |
|---|---|---|
| **[multi-tenant-medallion-etl](https://github.com/Gabriel-Henrique-Cangane-Ribeiro/multi-tenant-medallion-etl)** | Pipeline ETL multi-tenant em camadas bronze, silver e gold. Cada cliente entrega os dados em um formato próprio; o pipeline converge tudo para um modelo único, isola linhas inválidas em quarentena, confere cada tabela contra um contrato de schema e concilia os totais em centavos entre as camadas. Inclui dicionário de dados gerado e warehouse com um schema por camada. Dados sintéticos. | Python, Polars, DuckDB, SQL, pytest |
| **[sports-analytics-etl](https://github.com/Gabriel-Henrique-Cangane-Ribeiro/sports-analytics-etl)** | ETL multi-esporte (futebol e hóquei no gelo) que transforma JSON de resultados em um modelo relacional bronze, silver e gold. As diferenças entre os esportes ficam em uma definição declarativa; a carga é idempotente, roda em uma transação e termina com 16 verificações cruzadas em SQL. Ligas fictícias. | Python, SQLAlchemy, SQL, pytest |
| **[telegram-message-router](https://github.com/Gabriel-Henrique-Cangane-Ribeiro/telegram-message-router)** | Roteador assíncrono de mensagens entre chats do Telegram, com rotas em YAML, filtro por palavras-chave, deduplicação e sincronização de respostas e edições. | Python, asyncio, Telethon, pytest |
| **[nexo-gamified-productivity-pwa](https://github.com/Gabriel-Henrique-Cangane-Ribeiro/nexo-gamified-productivity-pwa)** | PWA offline que organiza tarefas, projetos e habilidades com progressão de jogo (XP, nível, patente). | JavaScript, Vite, Playwright |

Os quatro têm testes automatizados e integração contínua no GitHub Actions.

## Formação

- **Tecnólogo em Análise e Desenvolvimento de Sistemas**, concluído (2023–2024).
- **Inglês**: curso intensivo na Hugle Education, com início em janeiro de 2027 e duração de 2 anos e 6 meses.

## Para onde estou indo

- **Engenharia de dados para finanças**: pagamentos, crédito e risco, onde qualidade, rastreabilidade e conciliação dos dados não são opcionais.
- **Ciência de dados em crédito e fraude**: modelos preditivos aplicados a concessão, cobrança e prevenção de perdas.
- **Engenharia de IA e machine learning**: levar modelos do experimento para a produção, com dados confiáveis por trás.
- **Entender o negócio, não só a tabela**: saber como o dinheiro circula em cada operação que os dados descrevem.

## Contato

[LinkedIn](https://www.linkedin.com/in/gabriel-henrique-cangane-ribeiro/)
