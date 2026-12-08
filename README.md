# API REST - Gerenciamento Financeiro Pessoal

API REST desenvolvida com **Python**, **FastAPI**, **SQLModel** e **SQLAlchemy** para
registrar e gerenciar receitas e despesas pessoais. A aplicação permite
organizar transações por categorias e consultar um resumo financeiro com
o saldo atual, o total de receitas e o total de despesas.

## Funcionalidades

### Transações

-   Cadastrar receitas e despesas.
-   Listar todas as transações.
-   Atualizar parcialmente uma transação.
-   Excluir uma transação pelo identificador.
-   Excluir transações de uma data específica.
-   Consultar um resumo financeiro com saldo atual, total de receitas e
    total de despesas.

### Categorias

-   Listar categorias cadastradas.
-   Consultar uma categoria pelo identificador, incluindo suas
    transações.
-   Criar categorias automaticamente ao registrar uma transação com uma
    categoria ainda não cadastrada.
-   Excluir uma categoria quando não houver transações vinculadas.
-   Excluir todas as categorias que não estejam sendo utilizadas.

### Validações e tratamento de erros

-   Validar os dados de entrada com Pydantic.
-   Normalizar nomes de categorias.
-   Validar o tipo da transação (`income` ou `expense`).
-   Restringir valores monetários a valores não negativos.
-   Tratar erros de domínio e erros inesperados por meio de handlers
    centralizados.

## Tecnologias utilizadas

-   Python
-   FastAPI
-   SQLModel
-   SQLAlchemy
-   Pydantic
-   SQLite
-   Uvicorn
-   python-dotenv
-   Colorama

## Principais endpoints

### Transações

  ------------------------------------------------------------------------------------------------
  Método                  Endpoint                                         Descrição
  ----------------------- ------------------------------------------------ -----------------------
  POST                    `/api/transactions/`                             Cadastra uma transação

  GET                     `/api/transactions/`                             Lista as transações

  GET                     `/api/transactions/summary`                      Retorna o resumo
                                                                           financeiro

  PATCH                   `/api/transactions/{transaction_id}`             Atualiza uma transação

  DELETE                  `/api/transactions/{transaction_id}`             Exclui uma transação

  DELETE                  `/api/transactions/delete/all?data=AAAA-MM-DD`   Exclui transações de
                                                                           uma data
  ------------------------------------------------------------------------------------------------

### Categorias

  --------------------------------------------------------------------------------------------
  Método                  Endpoint                                     Descrição
  ----------------------- -------------------------------------------- -----------------------
  GET                     `/api/transactions/category/all`             Lista as categorias

  GET                     `/api/transactions/category/{category_id}`   Consulta uma categoria
                                                                       e suas transações

  DELETE                  `/api/transactions/category/all`             Exclui categorias não
                                                                       utilizadas

  DELETE                  `/api/transactions/category/{category_id}`   Exclui uma categoria
                                                                       sem transações
                                                                       vinculadas
  --------------------------------------------------------------------------------------------

## Organização do projeto

A aplicação está organizada em módulos e camadas, separando
responsabilidades entre rotas, serviços, repositórios, entidades e
schemas.

``` text
gestao_express/
├── app/
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   └── error_handles.py
│   ├── modules/
│   │   ├── dependencies.py
│   │   └── transactions/
│   │       ├── entity/
│   │       │   ├── BaseModel.py
│   │       │   ├── CategoryModel.py
│   │       │   └── TransactionModel.py
│   │       ├── repository/
│   │       │   ├── BaseRepo.py
│   │       │   ├── CategoryRepo.py
│   │       │   └── TransactionRepo.py
│   │       ├── routes/
│   │       │   ├── CategoryRouter.py
│   │       │   └── TransactionRouter.py
│   │       ├── enum.py
│   │       ├── exception.py
│   │       ├── schema.py
│   │       ├── service.py
│   │       └── unit.py
│   └── routes.py
├── main.py
├── .env
├── .gitignore
└── requirements.txt
```

## Arquitetura e padrões

-   **Separação em camadas:** divisão das responsabilidades entre rotas,
    serviços, repositórios, entidades e schemas.
-   **Repository:** encapsula o acesso e as operações de persistência
    dos dados.
-   **Unit of Work:** centraliza o acesso aos repositórios e o controle
    de commit e rollback das operações.
-   **Injeção de dependências:** utiliza o sistema de dependências do
    FastAPI para fornecer sessão, Unit of Work e serviços às rotas.

## Pré-requisitos

- Python 3.12 ou superior.
- pip.
- Git.

## Instalação e execução

### 1. Clone o repositório

``` bash
git clone https://github.com/ithaloDev/gestao-express
cd gestao_express
```

### 2. Crie e ative um ambiente virtual

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux ou macOS:**

``` bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Instale as dependências

``` bash
pip install -r requirements.txt
```

### 4. Configurar as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto, utilizando o `.env-example` como referência.

### 5. Execute a aplicação

``` bash
python main.py
```

## Documentação da API

O projeto utiliza a documentação automática disponibilizada pelo FastAPI.

Após iniciar a aplicação, acesse:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

Os endpoints da API utilizam o prefixo:

```text
/api/v1
```

## Formato dos dados

Os tipos de transação aceitos são:

-   `income`: receita.
-   `expense`: despesa.

Exemplo de requisição para cadastrar uma transação:

``` json
{
  "amount": 150.00,
  "description": "Compra de mercado",
  "category_name": "alimentação",
  "transaction_type": "expense",
  "transaction_date": "2026-12-08"
}
```

O campo `transaction_date` é opcional. Quando não informado, a aplicação
utiliza a data atual.

## Objetivo do projeto

Projeto desenvolvido com foco no aprendizado e na prática de
desenvolvimento Backend.
