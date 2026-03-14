# API de Gerenciamento de Tarefas

Projeto backend desenvolvido com **Java** e **Spring Boot** para gerenciamento de usuários e tarefas, com foco em organização em camadas, autenticação e tratamento de erros.

A aplicação foi criada para praticar conceitos importantes do desenvolvimento backend, como estruturação de APIs REST, separação de responsabilidades, persistência de dados e controle de acesso às operações.

---

## Objetivo do projeto

Este projeto foi desenvolvido com o objetivo de reforçar conhecimentos em:

- desenvolvimento de APIs REST com Java e Spring Boot
- autenticação e controle de acesso
- organização do backend em camadas
- persistência de dados
- tratamento global de exceções
- boas práticas de desenvolvimento

---

## Funcionalidades

- cadastro de usuários
- autenticação de acesso
- criação de tarefas
- listagem e gerenciamento de tarefas
- controle de acesso às tarefas
- tratamento global de erros
- organização em camadas para facilitar manutenção e evolução

---

## Estrutura do projeto

A aplicação foi organizada para separar responsabilidades entre as principais camadas do backend:

- **Controller** → recebe e trata as requisições da API
- **Repository** → faz a comunicação com o banco de dados
- **Entity** → representa os dados da aplicação
- **Filter/Auth** → controla autenticação e acesso às rotas
- **Exception Handler** → centraliza o tratamento de erros

---

## Tecnologias utilizadas

- **Java**
- **Spring Boot**
- **Spring Data JPA**
- **Maven**
- **Docker**
- **Git / GitHub**

---

## Conceitos aplicados

- desenvolvimento de APIs REST
- autenticação em backend
- filtro de acesso às requisições
- tratamento global de exceções
- separação de responsabilidades
- organização em camadas
- persistência de dados
- boas práticas de código

---

## Como executar o projeto

### Pré-requisitos

- Java instalado
- Maven instalado
- IDE de sua preferência (IntelliJ IDEA, Eclipse ou VS Code)

### Passos

1. Clone o repositório:


git clone https://github.com/pedroppaf/todolist.git
