<h1 align="center">
  <br>
  🚀 ExoApi — API de Gerenciamento de Projetos e Usuários
  <br>
</h1>

<p align="center">
  <img alt="ASP.NET Core" src="https://img.shields.io/badge/ASP.NET_Core-6.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white"/>
  <img alt="Entity Framework Core" src="https://img.shields.io/badge/EF_Core-6.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white"/>
  <img alt="JWT" src="https://img.shields.io/badge/JWT-Bearer-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white"/>
</p>

<p align="center">
  Web API REST desenvolvida em <strong>ASP.NET Core</strong> com <strong>Entity Framework Core</strong>, <strong>SQL Server</strong>, documentação <strong>Swagger</strong> e autenticação <strong>JWT Bearer</strong> para gerenciamento de projetos e usuários da empresa <strong>ExoApi</strong>.
</p>

---

## 📋 Sobre o Projeto

API REST completa para o gerenciamento de projetos e usuários da **ExoApi**. A aplicação conecta-se ao banco de dados **SQL Server** via **Entity Framework Core**, utilizando o padrão **Repository**, e conta com autenticação baseada em **JWT (JSON Web Token)** para proteger operações sensíveis de atualização e remoção de usuários, além de documentação interativa via **Swagger**.

---

## 🏗️ Arquitetura

```
📦 ExoWebApi
 ┣ 📂 Contexts
 ┃ ┗ 📄 ExoContext.cs           → Configuração do DbContext (Projetos e Usuarios) e conexão com o SQL Server
 ┣ 📂 Controllers
 ┃ ┣ 📄 ProjetosController.cs   → Endpoints CRUD de Projetos (api/projetos)
 ┃ ┗ 📄 UsuariosController.cs   → Endpoints de Usuários, Login JWT e rotas protegidas com [Authorize]
 ┣ 📂 Models
 ┃ ┣ 📄 Projeto.cs              → Entidade Projeto (Id, NomeDoProjeto, Area, Status)
 ┃ ┗ 📄 Usuario.cs              → Entidade Usuario (Id, Email, Senha)
 ┣ 📂 Repositories
 ┃ ┣ 📄 ProjetoRepository.cs    → Acesso a dados de Projetos (Listar, BuscarporId, Cadastrar, Atualizar, Deletar)
 ┃ ┗ 📄 UsuarioRepository.cs    → Acesso a dados de Usuários (Login, Listar, BuscaPorId, Cadastrar, Atualizar, Deletar)
 ┣ 📂 Properties
 ┃ ┗ 📄 launchSettings.json     → Perfis de execução e portas locais
 ┣ 📄 cria-db.sql               → Script SQL para criação do banco ExoApi e dados iniciais
 ┣ 📄 Program.cs                → DI, configuração de autenticação JWT Bearer e Swagger
 ┗ 📄 Exo.WebApi.csproj
```

| Camada | Responsabilidade |
|--------|-----------------|
| **Context** | Gerencia a conexão com o banco de dados e mapeia os `DbSet`s (`Projetos` e `Usuarios`) |
| **Model** | Define a estrutura das entidades `Projeto` e `Usuario` |
| **Repository** | Isola as operações CRUD e consulta de login no banco de dados |
| **Controller** | Expõe as rotas HTTP, gera o token JWT e valida autorização (`[Authorize]`) |

---

## ✨ Funcionalidades

- [x] Conexão com banco de dados **SQL Server** (`ExoApi`) via **EF Core**
- [x] Arquitetura em camadas com padrão **Repository**
- [x] CRUD completo de **Projetos** (`GET`, `GET/{id}`, `POST`, `PUT/{id}`, `DELETE/{id}`)
- [x] Listagem, busca por ID, atualização e remoção de **Usuários**
- [x] Autenticação **JWT Bearer** (`POST /api/usuarios`) com expiração de 30 minutos
- [x] Proteção de rotas (`PUT /api/usuarios/{id}` e `DELETE /api/usuarios/{id}`) com `[Authorize]`
- [x] Documentação interativa com **Swagger** (`/swagger`)

---

## 🔗 Endpoints

### Projetos (`/api/projetos`)

| Método | Rota | Auth | Descrição | Retorno |
|--------|------|------|-----------|---------|
| `GET` | `/api/projetos` | — | Lista todos os projetos | `200 OK` |
| `GET` | `/api/projetos/{id}` | — | Busca um projeto pelo ID | `200 OK` / `404 Not Found` |
| `POST` | `/api/projetos` | — | Cadastra um novo projeto | `201 Created` |
| `PUT` | `/api/projetos/{id}` | — | Atualiza um projeto existente | `204 No Content` |
| `DELETE` | `/api/projetos/{id}` | — | Remove um projeto pelo ID | `204 No Content` / `400 Bad Request` |

### Usuários & Autenticação (`/api/usuarios`)

| Método | Rota | Auth | Descrição | Retorno |
|--------|------|------|-----------|---------|
| `POST` | `/api/usuarios` | — | Autentica usuário e retorna token JWT | `200 OK` / `404 Not Found` |
| `GET` | `/api/usuarios` | — | Lista todos os usuários | `200 OK` |
| `GET` | `/api/usuarios/{id}` | — | Busca um usuário pelo ID | `200 OK` / `404 Not Found` |
| `PUT` | `/api/usuarios/{id}` | `Bearer` | Atualiza um usuário existente | `204 No Content` / `401 Unauthorized` |
| `DELETE` | `/api/usuarios/{id}` | `Bearer` | Remove um usuário pelo ID | `204 No Content` / `401 Unauthorized` / `400 Bad Request` |

---

## 🚀 Como Executar

### Pré-requisitos

- [.NET SDK 6.0+](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/pt-br/sql-server/sql-server-downloads) e **SSMS** (SQL Server Management Studio)

### 1. Criar o banco de dados

1. Abra o **SQL Server Management Studio (SSMS)**.
2. Abra e execute o script [`cria-db.sql`](cria-db.sql) para criar o banco `ExoApi`, as tabelas `Projetos` e `Usuarios` e popular os registros iniciais.
3. Caso sua instância do SQL Server seja diferente de `localhost\SQLEXPRESS` com autenticação do Windows, ajuste a string de conexão em `Contexts/ExoContext.cs`.

### 2. Executar a API

```bash
# Clone o repositório
git clone https://github.com/Alli3ns1/ExoWebApi.git

# Acesse a pasta do projeto
cd ExoWebApi

# Restaure as dependências
dotnet restore

# Compile o projeto
dotnet build

# Execute a aplicação
dotnet run
```

> Se estiver rodando em uma máquina apenas com SDK/runtime .NET mais recente (ex.: .NET 10/11), utilize: `dotnet run --roll-forward Major`

URLs locais:
- **Swagger UI:** `http://localhost:5038/swagger` (ou `https://localhost:7154/swagger`)
- **Projetos:** `http://localhost:5038/api/projetos`
- **Usuários / Login:** `http://localhost:5038/api/usuarios`

---

## 🖥️ Preview

Autenticação via `POST /api/usuarios`:

```json
// Request
{
  "email": "email@sp.br",
  "senha": "1234"
}

// Response (200 OK)
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Uso do token nas rotas protegidas (`PUT` / `DELETE`):

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Uso |
|-----------|--------|-----|
| **ASP.NET Core** | 6.0 | Framework Web API |
| **C#** | 10 | Linguagem principal |
| **Entity Framework Core** | 6.0.0 | ORM e acesso a dados |
| **SQL Server** | — | Banco de dados relacional |
| **JWT Bearer (`JwtBearer`)** | 6.0.0 | Autenticação e autorização por token |
| **Swashbuckle (Swagger)** | 6.2.3 | Documentação OpenAPI |

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja [`LICENSE`](LICENSE) para mais informações.

---

<p align="center">
  Desenvolvido por <a href="https://github.com/Alli3ns1">Alli3ns1</a>
</p>
