Guia rápido para resolver erros comuns ao executar ou desenvolver o NutriApp.

### Erros de Execução

#### "ModuleNotFoundError: No module named '...'"

* **Causa:** Faltam instalar as dependências do projeto.

* **Solução:** No terminal, na raiz do projeto, corre:
  ```bash
  pip install -r requirements.txt
  ```

### "sqlite3.OperationalError: database is locked"

* **Causa**: A base de dados data/nutricao.db está aberta noutro programa (como o DB Browser for SQLite) enquanto tentas correr a aplicação.

* **Solução**: Fecha qualquer programa externo que esteja a ler a base de dados e tenta novamente.

### "Os logs não aparecem na consola"

* **Causa**: Isto é o comportamento esperado. O sistema de logging foi configurado para ser "silencioso" na consola para não poluir a interface do utilizador.

* **Solução**: Consulta os ficheiros de texto gerados na pasta logs/ para ver o histórico detalhado.

### "Sphinx error: master file ... not found"

* **Solução**: Garante que estás na pasta docs/ antes de correr o comando make html e que o ficheiro index.rst existe.