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


### 3. Guia de Funcionalidades

Uma vez feito o login, o menu principal expande-se para mostrar as operações CRUD disponíveis.

#### A. Gestão de Utilizador

* **Registar:** Cria um novo utilizador (username, password).
* **Login:** Autentica um utilizador existente.
* **Ver/Editar Perfil:** Permite ao utilizador (CRUD - Update) definir o seu peso, altura e objetivo diário de calorias.

#### B. Gestão da Base de Alimentos

* **Adicionar Alimento :** Permite adicionar um novo alimento à base de dados (ex: "Maçã", 52 kcal, 0.3g prot...).
* **Listar Alimentos :** Mostra todos os alimentos disponíveis na base de dados.
* **Pesquisar Alimento :** Procura um alimento pelo nome.

#### C. Gestão do Registo Diário

* **Adicionar Refeição :** O utilizador escolhe uma data, um tipo (ex: "Almoço"), um alimento da base de dados e a quantidade (ex: 150g). A aplicação calcula os macros e guarda o registo.
* **Ver Diário :** Mostra todos os registos de um dia específico, agrupados por refeição, e calcula o total de calorias e macros consumidos.
* **Editar Registo :** Permite ao utilizador corrigir a quantidade de um alimento que registou (ex: mudar "150g" para "100g").
* **Remover Registo :** Apaga um item de uma refeição (ex: remover a "Maçã" do pequeno-almoço).

---

### Tutorial: O Teu Primeiro Dia no NutriApp

Vamos simular o registo de um almoço:

1.  **Executa a App:** Corre `python src/main.py`.
2.  **Cria Conta:** Escolhe a **Opção 2 (Registar)**. Cria um utilizador (ex: "test", "123") e preenche os teus dados de perfil (peso, altura, etc.).
3.  **Faz Login:** Escolhe a **Opção 1 (Fazer Login)** com os dados que acabaste de criar.
4.  **Adiciona Alimentos:**
    * No menu principal, escolhe **Opção 5 (Gerir Alimentos)**.
    * Escolhe a **Opção 1 (Adicionar novo alimento)**.
    * Adiciona "Peito de Frango" (165 kcal, 31g prot, 0g hidr, 3.6g gord).
    * Adiciona "Arroz Branco" (130 kcal, 2.7g prot, 28g hidr, 0.3g gord).
    * Escolhe a **Opção 0 (Voltar)**.
5.  **Regista o Almoço:**
    * No menu principal, escolhe **Opção 1 (Registar Refeição)**.
    * Seleciona o ID do "Peito de Frango" (ex: ID 5).
    * Indica a quantidade: `150` (gramas).
    * Indica o tipo: `Almoço`.
    * Repete o processo para o "Arroz Branco", indicando `100` gramas e "Almoço".
6.  **Vê o Resultado:**
    * Escolhe a **Opção 2 (Ver Diário)**.
    * Podes filtrar por data (ou deixar em branco para ver tudo).
    * A consola irá mostrar "Peito de Frango (150g)" e "Arroz Branco (100g)" com o total de calorias e proteínas calculados para a tua refeição!