# MeuPet - Backend 🐾

Sistema de atendimento para petshop, desenvolvido em Java com Spring Boot.  
Este backend expõe uma API REST para cadastro e gerenciamento de **usuários**, **proprietários**, **pets**, **vacinações** e **históricos** de atendimento.

## 🧾 Nome do projeto

**MeuPet - Backend (meupet)**

- *groupId*: `br.com.unisales`
- *artifactId*: `meupet`
- *Descrição*: Sistema de atendimento para petshop

---

## 🛠 Tecnologias utilizadas

- **Java 17**
- **Spring Boot 3.4.1**
  - spring-boot-starter-web
  - spring-boot-starter-data-jpa
  - spring-boot-starter-actuator
- **H2 Database** (banco em memória)
- **Hibernate / JPA**
- **Jakarta Persistence API**
- **Lombok**
- **Spring Boot DevTools**
- **Maven** (build e gerenciamento de dependências)

---

## 🗄 Banco de dados (H2)

O projeto está configurado para utilizar **H2 em memória**, ou seja, os dados são perdidos sempre que a aplicação é reiniciada.  
As principais configurações (em `src/main/resources/application.properties`) são:

- URL: `jdbc:h2:mem:dbpetshop`
- Usuário: `sa`
- Senha: *(vazia)*
- Dialeto: `org.hibernate.dialect.H2Dialect`
- DDL auto: `update`
- Console H2 habilitado em: `/h2-console`

### Acessando o console H2

1. Suba a aplicação (veja a seção **Como rodar** abaixo).
2. Acesse no navegador:

   ```text
   http://localhost:8090/h2-console
   ```

3. Use as credenciais:

   - **JDBC URL**: `jdbc:h2:mem:dbpetshop`
   - **User Name**: `sa`
   - **Password**: *(deixe em branco)*

---

## ▶️ Como rodar o projeto

### Pré-requisitos

- **Java 17** instalado e configurado no `PATH`
- **Maven** instalado (ou usar o wrapper `mvnw` do próprio projeto)

### Passos

1. Clone o repositório e entre na pasta do backend:

   ```bash
   git clone <url-do-repo>
   cd backend
   ```

2. Rode o projeto com Maven:

   ```bash
   mvn spring-boot:run
   ```

   > Também é possível usar o *wrapper* do Maven:
   >
   > - Linux/Mac: `./mvnw spring-boot:run`
   > - Windows: `mvnw.cmd spring-boot:run`

3. A API estará disponível em:

   ```text
   http://localhost:8090
   ```

---

## 🌐 Endpoints principais (visão geral)

Os recursos principais expostos pela API são:

- `/usuarios`
- `/proprietarios`
- `/pets`
- `/vacinacoes`
- `/historicos`

Para cada recurso existem operações típicas de CRUD, por exemplo para `pets`:

- `GET /pets` – lista todos os pets
- `GET /pets/{id}` – busca um pet pelo ID
- `POST /pets` – cadastra um novo pet
- `DELETE /pets/{id}` – remove um pet (se existir)

---

## 🔐 CORS

O backend está configurado para permitir requisições do frontend em:

```text
http://localhost:5173
```

Isso é feito via a classe `CorsConfig`, liberando métodos `GET`, `POST`, `PUT`, `DELETE`, `PATCH` e `OPTIONS`.

---

## 🧪 Testes

Para rodar os testes automatizados:

```bash
mvn test
```

---

## 📂 Estrutura básica do código

- `br.com.unisales.meupet.controller` – Controllers REST (endpoints da API)
- `br.com.unisales.meupet.service` – Regras de negócio e orquestração
- `br.com.unisales.meupet.repository` – Interfaces `JpaRepository` para acesso ao banco
- `br.com.unisales.meupet.table` – Entidades JPA (mapeamento das tabelas)
- `br.com.unisales.meupet.config` – Configurações (CORS, etc.)
- `src/main/resources/application.properties` – Configuração de porta, H2, JPA, etc.

---

## 📌 Resumo

- Projeto backend em **Java + Spring Boot**
- Banco em memória com **H2**
- Execução simples com:

  ```bash
  mvn spring-boot:run
  ```

- Porta padrão configurada: **8090**
- Console H2 disponível em: `http://localhost:8090/h2-console`
