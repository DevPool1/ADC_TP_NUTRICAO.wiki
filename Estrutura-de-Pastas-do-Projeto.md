Esta página detalha a estrutura de pastas do projeto, conforme recomendado para a documentação da Wiki. A estrutura está organizada para manter uma separação de responsabilidades.

```
├── .gitignore         \# Ficheiro para ignorar ficheiros desnecessários (BD, venv)
├── README.md          \# Documentação principal do projeto
├── data/              \# Onde a base de dados SQLite será armazenada
│   └── nutricao.db
├── src/               \# Todo o código fonte Python
│   ├── **init**.py
│   ├── main.py        \# Ponto de entrada da aplicação (interface de consola)
│   ├── database.py    \# Funções para interagir com a BD (conexão, queries)
│   ├── models.py      \# Funções de CRUD (ex: register\_user, add\_food)
│   └── utils.py       \# Funções utilitárias (ex: validações, hashing)
└── docs/              \# Documentação extra, diagramas, etc.
```