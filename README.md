# 🛒 VendaÁgil API

API REST **multi-tenant** para gestão de vendas (PDV — Ponto de Venda) e controle de estoque, projetada para permitir que múltiplas empresas gerenciem seus produtos, operadores e transações comerciais com isolamento de dados e autenticação segura.

---

## 🚀 Tecnologias Utilizadas

* **Linguagem & Framework:** Java 21, Spring Boot
* **Segurança & Autenticação:** Spring Security, JWT (`HS512`), OAuth2 Client (Login com Google)
* **Persistência & Bancos de Dados:**
  * **PostgreSQL:** Armazenamento relacional principal (empresas, usuários, produtos e vendas) via Spring Data JPA / Hibernate
  * **Redis:** Cache e gerenciamento de sessões/tokens
  * **MongoDB:** Logs e registros não-relacionais
* **Documentação da API:** Springdoc OpenAPI (Swagger UI)
* **Infraestrutura & DevOps:** Docker, Docker Compose, Maven, GitHub Actions CI

---

## ✨ Funcionalidades Principais

* **Arquitetura Multi-Tenant:** Isolamento de dados por empresa cadastrada.
* **Autenticação Híbrida:**
  * Cadastro de empresa e usuário administrador (`/api/auth/registrar`)
  * Login tradicional com e-mail e senha (`/api/auth/login`)
  * Login social via **Google OAuth2** (`/oauth2/authorization/google`) com emissão automática de token JWT
* **Controle de Acesso Baseado em Papéis (RBAC):** Perfis de acesso (ex: `ADMIN`, `OPERADOR`).
* **Gestão de Produtos:** Cadastro, consulta por ID, listagem, atualização e remoção de produtos com controle de estoque.
* **Frente de Caixa (PDV / Vendas):** Registro de vendas, listagem, consulta detalhada e cancelamento com estorno de estoque.

---

## ⚙️ Pré-requisitos

Antes de iniciar, certifique-se de ter instalado na sua máquina:

* [Java JDK 21](https://adoptium.net/)
* [Maven 3.9+](https://maven.apache.org/) (ou utilize o wrapper `./mvnw` incluso no projeto)
* [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/)

---

## 🔧 Configuração do Ambiente

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/Cristiano202/vendaagil-api.git](https://github.com/Cristiano202/vendaagil-api.git)
   cd vendaagil-api
   ```

2. **Crie o arquivo `.env` na raiz do projeto** com as variáveis de ambiente necessárias:
   ```env
   # PostgreSQL
   POSTGRES_HOST=localhost
   POSTGRES_DB=vendaagil_db
   POSTGRES_USER=seu_usuario
   POSTGRES_PASSWORD=sua_senha

   # Redis
   REDIS_HOST=localhost
   REDIS_PASSWORD=sua_senha_redis

   # MongoDB
   MONGO_HOST=localhost
   MONGO_DB=vendaagil_mongo
   MONGO_USER=seu_usuario_mongo
   MONGO_PASSWORD=sua_senha_mongo

   # JWT
   JWT_SECRET=sua_chave_secreta_forte_com_pelo_menos_64_caracteres
   JWT_EXPIRATION_MS=86400000

   # Google OAuth2
   GOOGLE_CLIENT_ID=seu_client_id.apps.googleusercontent.com
   GOOGLE_CLIENT_SECRET=seu_client_secret
   FRONTEND_OAUTH_REDIRECT_URI=http://localhost:5173/oauth/callback
   ```

3. **Suba os containers dos bancos de dados com Docker Compose:**
   ```bash
   docker compose up -d
   ```

4. **Execute a aplicação Spring Boot:**
   ```bash
   ./mvnw spring-boot:run
   ```
   A API estará disponível em `http://localhost:8080`.

---

## 📖 Documentação Interativa (Swagger)

Com a aplicação em execução, acesse a interface do Swagger UI para explorar e testar todos os endpoints:

* **Swagger UI:** `http://localhost:8080/swagger-ui/index.html`
* **OpenAPI JSON:** `http://localhost:8080/v3/api-docs`

### Como autenticar no Swagger
1. Crie uma conta em `POST /api/auth/registrar`, faça login em `POST /api/auth/login` ou acesse `http://localhost:8080/oauth2/authorization/google` no navegador.
2. Copie o token JWT retornado.
3. No Swagger UI, clique no botão **Authorize**, cole o token JWT e clique em **Authorize** para liberar as rotas protegidas.

---

## 📌 Resumo dos Endpoints

| Método | Rota | Descrição | Autenticação |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/registrar` | Registra uma nova empresa e usuário administrador | Pública |
| `POST` | `/api/auth/login` | Autentica usuário e retorna token JWT | Pública |
| `GET` | `/oauth2/authorization/google` | Inicia fluxo de login social com Google | Pública |
| `GET` | `/api/produtos` | Lista todos os produtos da empresa | Bearer JWT |
| `GET` | `/api/produtos/{id}` | Busca um produto específico por ID | Bearer JWT |
| `POST` | `/api/produtos` | Cadastra um novo produto | Bearer JWT |
| `PUT` | `/api/produtos/{id}` | Atualiza os dados de um produto | Bearer JWT |
| `DELETE` | `/api/produtos/{id}` | Remove um produto | Bearer JWT |
| `GET` | `/api/vendas` | Lista as vendas realizadas | Bearer JWT |
| `GET` | `/api/vendas/{id}` | Consulta detalhes de uma venda | Bearer JWT |
| `POST` | `/api/vendas` | Registra uma nova venda e baixa estoque | Bearer JWT |
| `PATCH` | `/api/vendas/{id}/cancelar` | Cancela uma venda registrada | Bearer JWT |

---

## 👨‍💻 Autor

Desenvolvido por **Cristiano Carvalho**
* GitHub: [@Cristiano202](https://github.com/Cristiano202)
* LinkedIn: [dev-cristiano-carvalho](https://www.linkedin.com/in/dev-cristiano-carvalho/)
