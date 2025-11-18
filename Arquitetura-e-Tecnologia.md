Esta secção detalha as escolhas técnicas feitas para o desenvolvimento do NutriApp.

### 1. Linguagem de Programação

* **Python:** A aplicação é escrita em Python, conforme os requisitos do projeto. Não são usadas bibliotecas gráficas ou web.

### 2. Base de Dados

* **SQLite3:** Escolhemos o SQLite por ser uma biblioteca *built-in* do Python. É perfeita para uma aplicação de consola local, pois não requer um servidor de base de dados separado e armazena toda a informação num único ficheiro (ex: `data/nutricao.db`).

### 3. Gestão do Projeto e Colaboração (ADC)

* **Metodologia:** O projeto é gerido usando princípios Agile/Scrum, com o *backlog* de funcionalidades gerido no **GitHub Issues**.
* **Controlo de Versões (Git):** A avaliação valoriza o uso de Git. Por isso, seguimos um fluxo de trabalho (Gitflow) baseado em ramos (`main`, `develop`, `feature/*`), com todo o trabalho a ser integrado via **Pull Requests**.
* **Documentação:** Esta Wiki e as *docstrings* no código fonte cumprem os requisitos de documentação do TP2.

---
### 4. Arquitetura do Código (Separação de Responsabilidades)

Para manter o código limpo e organizado, a aplicação é separada por responsabilidades (um padrão semelhante a *Model-View-Controller*):

* **(`main.py`):** É o ponto de entrada que gere o estado da aplicação (ex: `user_logado`) e decide que menus mostrar ou que funções CRUD chamar.
* **(`menus.py`):** Responsável por **toda** a interação com o utilizador. .
* **Model (CRUD e Classes):**
    * Os ficheiros `crud_alimentos.py`, `crud_login.py` e `crud_registos.py` contêm toda a lógica de negócio e as *queries* SQL, comunicando com a base de dados.
    * As classes `User` e `Admin` (`user.py`, `admin.py`) definem a estrutura dos dados (POO) e centralizam regras de negócio (como o cálculo do IMC ou a validação de dados de perfil).
* **Utilitários (`utils.py`):** Funções genéricas usadas em todo o projeto, como o *hashing* de passwords (SHA-256) e a limpeza do ecrã.

Para uma visão detalhada da estrutura de pastas e da base de dados, consulta:

* **Ver:** [Estrutura de Pastas do Projeto](./Estrutura-de-Pastas-do-Projeto)
* **Ver:** [Esquema da Base de Dados (SQLite)](./Esquema-da-Base-de-Dados-SQLite)

* **Logging (`logging_config.py`):** Sistema de auditoria silencioso. A aplicação regista todas as operações críticas e erros em ficheiros na pasta `logs/` (ex: `nutriapp.log`), sem poluir a interface de consola do utilizador.