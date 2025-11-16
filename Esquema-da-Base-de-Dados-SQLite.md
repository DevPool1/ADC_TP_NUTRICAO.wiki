Esta página descreve o esquema da nossa base de dados SQLite, conforme recomendado para a documentação da Wiki. O ficheiro da base de dados localiza-se em `data/nutricao.db`.

### Tabela: `users`

Armazena a informação de login e perfil dos utilizadores.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `user_id` | INTEGER | Chave Primária, Auto-incremento |
| `username` | TEXT | Único, Não Nulo |
| `password_hash` | TEXT | Não Nulo (Nunca guardar passwords em texto!) |
| `peso_kg` | REAL | Peso atual (ex: 70.5) |
| `altura_cm` | INTEGER | Altura em centímetros (ex: 175) |
| `objetivo_calorias` | INTEGER | Meta diária de calorias |
| `role` | TEXT | Nivel de acesso do utilizador |


### Tabela: `alimentos`

A nossa base de dados de referência para os alimentos.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `alimento_id` | INTEGER | Chave Primária, Auto-incremento |
| `nome` | TEXT | Único, Não Nulo (ex: "Maçã") |
| `calorias` | INTEGER | Calorias |
| `proteinas` | REAL | Proteínas (por 100g) |
| `hidratos` | REAL | Hidratos de Carbono (por 100g) |
| `gorduras` | REAL | Gorduras (por 100g) |

### Tabela: `registos_diarios`

Tabela principal (CRUD) que liga um utilizador a um alimento que consumiu.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `registo_id` | INTEGER | Chave Primária, Auto-incremento |
| `user_id` | INTEGER | Chave Estrangeira (liga a `users.user_id`) |
| `alimento_id` | INTEGER | Chave Estrangeira (liga a `alimentos.alimento_id`) |
| `data_registo` | TEXT | Data/Hora do registo (Formato ISO) |
| `quantidade_gramas` | INTEGER | Quantidade consumida (ex: 150.0) |
| `tipo_refeicao` | TEXT | (ex: "Pequeno-almoço", "Almoço", "Jantar") |

--------------------------------------------------------------------------------------------------

![Schema da base de dados](database_schema.png)

Figura 2 - Esquema da base de dados