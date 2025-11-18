# Histórico de Versões (Changelog)

Todas as alterações notáveis ao projeto NutriApp serão documentadas nesta página.

## [v1.1] - 2025-11-18

### Adicionado
* **Sistema de Logging:** Registo automático de operações e erros em ficheiros `.log`.

* **Arquitetura MVC:** Separação clara entre lógica (`main.py`) e interface (`menus.py`).

* **Documentação Técnica:** Integração com Sphinx para gerar documentação HTML automática.

* **Validações:** Melhoria na robustez do input do utilizador (pesos negativos, menus inválidos).

### Alterado
* Interface de consola limpa (remoção de logs visíveis ao utilizador).

* Refatoração da gestão de base de dados para usar *Context Managers* (mais seguro).

## [v1.0] - 2025-11-01
### Adicionado
* Funcionalidades CRUD básicas para Alimentos e Registos.
* Sistema de Login e Registo de Utilizadores.
* Persistência dos dados em SQLite.