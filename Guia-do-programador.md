### 1. Ambiente de Desenvolvimento

A aplicação é desenvolvida em Python. Embora o código principal use apenas bibliotecas nativas (`sqlite3`, `logging`), as ferramentas de documentação requerem dependências externas.

*  **Clonar o repositório:**
    ```bash
    git clone <URL_DO_REPOSITORIO>
    cd ADC_TP_NUTRICAO
    ```

*  **Instalar Dependências:**
    É necessário instalar as bibliotecas para gerar a documentação e correr testes:
    ```bash
    pip install -r requirements.txt
    ```

*  **Executar a Aplicação:**
    ```bash
    python src/main.py
    ```
    A base de dados `data/nutricao.db` será criada automaticamente no primeiro arranque.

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