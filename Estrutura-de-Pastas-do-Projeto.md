Esta página detalha a estrutura de pastas do projeto, conforme recomendado para a documentação da Wiki. A estrutura está organizada para manter uma separação de responsabilidades.

```
/
├── data/ # Base de dados SQLite 
│ └── nutricao.db 
├── logs/ # Ficheiros de log automáticos 
│ └── nutriapp_....log 
├── docs/ # Código fonte da documentação (Sphinx) e diagramas
│   └── Ficheiros de documentação
│   └── diagramas/
│       └── database_schema.png
│       └── diagrama_fluxo_app.png
├── src/ # Código fonte 
│ ├── admin.py # Classe Admin
│ ├── crud_alimentos.py # CRUD para alimentos 
│ ├── crud_login.py # CRUD para utilizadores 
│ ├── crud_registos.py # CRUD para refeições 
│ ├── database.py # Gestão da conexão SQLite 
│ ├── logging_config.py # Configuração do sistema de logging 
│ ├── main.py # Controlador principal 
│ ├── menus.py # A "View" 
│ ├── user.py # Classe User
│ └── utils.py # Funções utilitárias 
├── .gitignore # Ignora ficheiros
├── README.md # Este ficheiro
└── requirements.txt # requirementos de modulos para visualizar documentação
```