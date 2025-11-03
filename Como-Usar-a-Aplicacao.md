Esta página serve como um guia de utilizador para correr e interagir com o NutriApp.

### 1. Instalação e Execução

A aplicação foi desenhada para funcionar diretamente da consola.

1.  **Clonar o Repositório:**
    ```bash
    git clone [https://github.com/DevPool1/ADC_TP_NUTRICAO.git](https://github.com/DevPool1/ADC_TP_NUTRICAO.git)
    cd ADC_TP_NUTRICAO
    ```
2.  **Executar a Aplicação:**
    ```bash
    python src/main.py
    ```

### 2. Como Funciona: O Menu Principal

Ao executar "main.py", será apresentado um menu principal na consola. A navegação é feita através da introdução de números (ex: 1, 2, 3...) para escolher as opções.

![Fluxo da Consola](diagrama_fluxo_app.png)
Figura 1 - Diagrama de fluxo do utilizador


### 3. Guia de Funcionalidades

Uma vez feito o login, o menu principal expande-se para mostrar as operações CRUD disponíveis.

#### A. Gestão de Utilizador

* **Registar:** Cria um novo utilizador (username, password).
* **Login:** Autentica um utilizador existente.
* **Ver/Editar Perfil:** Permite ao utilizador (CRUD - Update) definir o seu peso, altura e objetivo diário de calorias.

#### B. Gestão da Base de Alimentos (CRUD)

* **Adicionar Alimento (Create):** Permite adicionar um novo alimento à base de dados (ex: "Maçã", 52 kcal, 0.3g prot...).
* **Listar Alimentos (Read):** Mostra todos os alimentos disponíveis na base de dados.
* **Pesquisar Alimento (Read):** Procura um alimento pelo nome.

#### C. Gestão do Registo Diário (O Core do CRUD)

* **Adicionar Refeição (Create):** O utilizador escolhe uma data, um tipo (ex: "Almoço"), um alimento da base de dados e a quantidade (ex: 150g). A aplicação calcula os macros e guarda o registo.
* **Ver Diário (Read):** Mostra todos os registos de um dia específico, agrupados por refeição, e calcula o total de calorias e macros consumidos.
* **Editar Registo (Update):** Permite ao utilizador corrigir a quantidade de um alimento que registou (ex: mudar "150g" para "100g").
* **Remover Registo (Delete):** Apaga um item de uma refeição (ex: remover a "Maçã" do pequeno-almoço).