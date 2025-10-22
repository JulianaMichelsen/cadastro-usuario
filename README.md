# 📘 Projeto de Estudo: CRUD de Usuário

Este projeto foi desenvolvido com o objetivo de estudar e praticar a criação de um **CRUD (Create, Read, Update, Delete)** utilizando **Java**, **Spring Boot**, **Lombok** e **JPA (Java Persistence API)**.

## 🚀 Tecnologias utilizadas

- **Java 17+**
- **Spring Boot**
- **Spring Data JPA**
- **Lombok**
- **H2 Database** (ou outro banco configurado no `application.properties`)
- **Maven**

## 💡 Descrição

O projeto implementa uma API simples para gerenciar usuários, com operações básicas:

- **Criar** um novo usuário
- **Buscar** usuário por ID
- **Atualizar** dados de um usuário
- **Excluir** um usuário

## 🧩 Estrutura básica

- `controller` → contém o controlador REST (`UsuarioController`)
- `business` → contém a lógica de negócio (`UsuarioService`)
- `infrastructure/entities` → contém a entidade `Usuario`
- `repository` → contém a interface `UsuarioRepository`
- `resources` → contém o arquivo `application.properties`

## ▶️ Como executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/JulianaMichelsen/cadastro-usuario.git
   ```

2. Acesse o diretório do projeto:
   ```bash
   cd cadastro-usuario
   ```

3. Execute o projeto:
   ```bash
   ./mvnw spring-boot:run
   ```

4. Acesse a aplicação no navegador:
   ```
   http://localhost:8080
   ```

## 🔗 Endpoints principais

| Método | Endpoint | Descrição |
|--------|-----------|------------|
| **POST** | `/usuarios` | Cria um novo usuário |
| **GET** | `/usuarios` | Lista todos os usuários |
| **GET** | `/usuarios/{id}` | Busca um usuário pelo ID |
| **PUT** | `/usuarios/{id}` | Atualiza os dados de um usuário |
| **DELETE** | `/usuarios/{id}` | Exclui um usuário |

## 🧠 Objetivo

Este projeto tem fins **educacionais** e foi criado para estudo e prática do desenvolvimento de APIs REST com o ecossistema **Spring Boot**.

---
Feito com ☕ e dedicação para fins de aprendizado.
