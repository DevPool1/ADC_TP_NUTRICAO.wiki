Esta secção detalha as escolhas técnicas feitas para o desenvolvimento do NutriApp.

### 1. Linguagem de Programação

* **Python:** A aplicação é escrita em Python, conforme os requisitos do projeto. Não são usadas bibliotecas gráficas ou web.

### 2. Base de Dados

* **SQLite3:** Escolhemos o SQLite por ser uma biblioteca *built-in* do Python. É perfeita para uma aplicação de consola local, pois não requer um servidor de base de dados separado e armazena toda a informação num único ficheiro (ex: `data/nutricao.db`).

### 3. Gestão do Projeto e Colaboração (ADC)

* **Metodologia:** O projeto é gerido usando princípios Agile/Scrum, com o *backlog* de funcionalidades gerido no **GitHub Issues**.
* **Controlo de Versões (Git):** A avaliação valoriza o uso de Git. Por isso, seguimos um fluxo de trabalho (Gitflow) baseado em ramos (`main`, `develop`, `feature/*`), com todo o trabalho a ser integrado via **Pull Requests**.
* **Documentação:** Esta Wiki e as *docstrings* no código fonte cumprem os requisitos de documentação do TP2.

### 4. Estrutura de Código (Ver páginas específicas)

Para manter o código limpo e organizado, a aplicação é separada por responsabilidades:

* **Ver:** [Estrutura de Pastas do Projeto](./Estrutura-de-Pastas-do-Projeto)
* **Ver:** [Esquema da Base de Dados (SQLite)](./Esquema-da-Base-de-Dados-SQLite)