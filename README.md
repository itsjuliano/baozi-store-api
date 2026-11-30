# Baozi Store - API REST

API REST desenvolvida em Java com Spring Boot para controle de clientes, produtos e pedidos da **Baozi Store**, disciplina de **Desenvolvimento Web Back-End** (UNINTER).

**Aluno:** Juliano da Cruz Ferreira Moraes  
**RU:** 5176380  
**Local:** Teresina – Piauí  

## Tecnologias Utilizadas
* Java 17+
* Spring Boot (Spring Web, Spring Data JPA)
* Banco de Dados Relacional H2 (em memória)
* Maven

## Arquitetura do Projeto (MVC)
* `br.com.uninter.baozi_store.model`: Entidades JPA (`Cliente`, `Produto`, `Pedido`)
* `br.com.uninter.baozi_store.repository`: Interfaces `JpaRepository`
* `br.com.uninter.baozi_store.controller`: Controladores REST (`ClienteController`, `ProdutoController`, `PedidoController`)

## Endpoints Disponíveis

### Clientes (`/clientes`)
* `POST /clientes` — Cadastra um novo cliente
* `GET /clientes` — Lista todos os clientes
* `GET /clientes/{id}` — Consulta cliente por ID
* `PUT /clientes/{id}` — Atualiza um cliente
* `DELETE /clientes/{id}` — Remove um cliente

### Produtos (`/produtos`)
* `POST /produtos` — Cadastra um novo produto
* `GET /produtos` — Lista todos os produtos
* `GET /produtos/{id}` — Consulta produto por ID
* `PUT /produtos/{id}` — Atualiza um produto
* `DELETE /produtos/{id}` — Remove um produto

### Pedidos (`/pedidos`)
* `POST /pedidos` — Registra um novo pedido
* `GET /pedidos` — Lista todos os pedidos
* `GET /pedidos/{id}` — Consulta pedido por ID
* `PUT /pedidos/{id}` — Atualiza um pedido
* `DELETE /pedidos/{id}` — Remove um pedido

## Como Executar
1. Clone o repositório: `git clone https://github.com/itsjuliano/baozi-store-api.git`
2. Abra o projeto no VS Code ou IDE de preferência.
3. Execute a classe principal `BaoziStoreApplication.java`.
4. A API estará disponível em `http://localhost:8080`.