### 1. Ambiente de Desenvolvimento

A aplicação é 100% Python e não requer bibliotecas externas para além do `sqlite3`.

1.  Clona o repositório.
2.  Corre a aplicação diretamente: `python src/main.py`
3.  A base de dados `data/nutricao.db` será criada automaticamente.

### 2. Estilo de Código (Code Style)

Para manter a consistência:
* Seguimos as convenções PEP8 sempre que possível.
* **Docstrings:** Todas as funções novas devem ter *docstrings* para explicar o que fazem, os seus parâmetros e o que retornam.

### 3. Como Contribuir (Gitflow)

Nunca faças *commit* diretamente para `develop` ou `main`. Todo o trabalho deve seguir o nosso [Fluxo de Trabalho Git](./Fluxo-de-Trabalho-Git):

1.  Cria uma **Issue** para a tua tarefa.
2.  Cria um **ramo (branch)** novo a partir do `develop` (ex: `feature/nova-funcionalidade`).
3.  Faz o teu trabalho e *commits* nesse ramo.
4.  Abre um **Pull Request** para o `develop`.
5.  Pede a um colega de equipa para rever o teu código antes de fazer *merge*.