Esta página detalha a estrutura de pastas do projeto, conforme recomendado para a documentação da Wiki. A estrutura está organizada para manter uma separação de responsabilidades.

```
├── .gitignore # Ficheiro para ignorar ficheiros desnecessários (BD, venv) 
├── README.md # Documentação principal do projeto 
├── data/ # Onde a base de dados SQLite será armazenada 
│ └── nutricao.db 
├── src/ # Todo o código fonte Python 
│ ├── init.py 
│ ├── admin.py # Classe Admin
│ ├── user.py # Classe User (lógica de perfil e IMC)
│ ├── logging_config.py # Configuração do sistema de logging 
│ ├── crud_alimentos.py # Funções CRUD para a tabela 'alimentos' 
│ ├── crud_login.py # Funções CRUD para 'users' (registo, login) 
│ ├── crud_registos.py # Funções CRUD para 'registos_diarios' 
│ ├── menus.py # Funções de display (todos os menus da consola) 
│ ├── main.py # Ponto de entrada da aplicação (controlador principal) 
│ ├── database.py # Funções para interagir com a BD (conexão, tabelas) 
│ └── utils.py # Funções utilitárias (ex: hashing, limpar ecrã) 
└── docs/ # Documentação extra, diagramas, etc.
```