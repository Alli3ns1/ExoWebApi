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
</p>

<p align="center">
  Web API REST desenvolvida em <strong>ASP.NET Core</strong> com <strong>Entity Framework Core</strong> e <strong>SQL Server</strong> para gerenciamento completo (CRUD) de projetos e usuários da empresa <strong>ExoApi</strong>.
</p>

---

## 📋 Sobre o Projeto

API REST desenvolvida para o gerenciamento de projetos e usuários da **ExoApi**. A aplicação conecta-se ao banco de dados **SQL Server** via **Entity Framework Core**, utilizando o padrão **Repository**, e expõe endpoints completos para listagem, busca por ID, cadastro, atualização e remoção de projetos e usuários.

> **Próxima etapa:** implementação da autenticação de usuários com JWT Bearer.

---

## 🏗️ Arquitetura

```
📦 ExoWebApi
 ┣ 📂 Contexts
 ┃ ┗ 📄 ExoContext.cs           → Configuração do DbContext (Projetos e Usuarios) e conexão com o SQL Server
 ┣ 📂 Controllers
 ┃ ┣ 📄 ProjetosController.cs   → Endpoints CRUD de Projetos (api/projetos)
 ┃ ┗ 📄 UsuariosController.cs   → Endpoints CRUD de Usuários (api/usuarios)
 ┣ 📂 Models
 ┃ ┣ 📄 Projeto.cs              → Entidade Projeto (Id, NomeDoProjeto, Area, Status)
 ┃ ┗ 📄 Usuario.cs              → Entidade Usuario (Id, Email, Senha)
 ┣ 📂 Repositories
 ┃ ┣ 📄 ProjetoRepository.cs    → Acesso a dados de Projetos (Listar, BuscarporId, Cadastrar, Atualizar, Deletar)
 ┃ ┗ 📄 UsuarioRepository.cs    → Acesso a dados de Usuários (Login, Listar, BuscaPorId, Cadastrar, Atualizar, Deletar)
 ┣ 📂 Properties
 ┃ ┗ 📄 launchSettings.json     → Perfis de execução e portas locais
 ┣ 📄 cria-db.sql               → Script SQL para criação do banco ExoApi e dados iniciais
 ┣ 📄 Program.cs                → Injeção de dependência e pipeline HTTP
 ┗ 📄 Exo.WebApi.csproj
```

| Camada | Responsabilidade |
|--------|-----------------|
| **Context** | Gerencia a conexão com o banco de dados e mapeia os `DbSet`s (`Projetos` e `Usuarios`) |
| **Model** | Define a estrutura das entidades `Projeto` e `Usuario` |
| **Repository** | Isola as operações CRUD e consulta de login no banco de dados |
| **Controller** | Recebe as requisições HTTP e retorna os códigos de status e JSON |

---

## ✨ Funcionalidades

- [x] Conexão com banco de dados **SQL Server** (`ExoApi`) via **EF Core**
- [x] Arquitetura em camadas com padrão **Repository**
- [x] CRUD completo de **Projetos** (`GET`, `GET/{id}`, `POST`, `PUT/{id}`, `DELETE/{id}`)
- [x] CRUD completo de **Usuários** (`GET`, `GET/{id}`, `POST`, `PUT/{id}`, `DELETE/{id}`)
- [x] Método `Login` no `UsuarioRepository` preparado para autenticação
- [ ] Autenticação de usuários com **JWT Bearer** *(próxima etapa)*

---

## 🔗 Endpoints

### Projetos (`/api/projetos`)

| Método | Rota | Descrição | Retorno |
|--------|------|-----------|---------|
| `GET` | `/api/projetos` | Lista todos os projetos | `200 OK` |
| `GET` | `/api/projetos/{id}` | Busca um projeto pelo ID | `200 OK` / `404 Not Found` |
| `POST` | `/api/projetos` | Cadastra um novo projeto | `201 Created` |
| `PUT` | `/api/projetos/{id}` | Atualiza um projeto existente | `204 No Content` |
| `DELETE` | `/api/projetos/{id}` | Remove um projeto pelo ID | `204 No Content` / `400 Bad Request` |

### Usuários (`/api/usuarios`)

| Método | Rota | Descrição | Retorno |
|--------|------|-----------|---------|
| `GET` | `/api/usuarios` | Lista todos os usuários | `200 OK` |
| `GET` | `/api/usuarios/{id}` | Busca um usuário pelo ID | `200 OK` / `404 Not Found` |
| `POST` | `/api/usuarios` | Cadastra um novo usuário | `201 Created` |
| `PUT` | `/api/usuarios/{id}` | Atualiza um usuário existente | `204 No Content` |
| `DELETE` | `/api/usuarios/{id}` | Remove um usuário pelo ID | `204 No Content` / `400 Bad Request` |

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

URLs base locais:
- **`http://localhost:5038/api/projetos`** (ou `https://localhost:7154/api/projetos`)
- **`http://localhost:5038/api/usuarios`** (ou `https://localhost:7154/api/usuarios`)

---

## 🖥️ Preview

Resposta JSON em `GET /api/projetos`:

```json
[
  {
    "id": 1,
    "nomeDoProjeto": "Projeto A - Obras BR",
    "area": "Construção Civil",
    "status": true
  },
  {
    "id": 2,
    "nomeDoProjeto": "Projeto B - SENAI Fest",
    "area": "Eventos",
    "status": false
  },
  {
    "id": 3,
    "nomeDoProjeto": "Projeto C - Hackathon Fest",
    "area": "Eventos",
    "status": true
  }
]
```

Resposta JSON em `GET /api/usuarios`:

```json
[
  {
    "id": 1,
    "email": "email@sp.br",
    "senha": "1234"
  },
  {
    "id": 2,
    "email": "email_dois@sp.br",
    "senha": "1234"
  }
]
```

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Uso |
|-----------|--------|-----|
| **ASP.NET Core** | 6.0 | Framework Web API |
| **C#** | 10 | Linguagem principal |
| **Entity Framework Core** | 6.0.0 | ORM e acesso a dados |
| **SQL Server** | — | Banco de dados relacional |
| **Swashbuckle (Swagger)** | 6.2.3 | Pacote de documentação OpenAPI |

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja [`LICENSE`](LICENSE) para mais informações.

---

<p align="center">
  Desenvolvido por <a href="https://github.com/Alli3ns1">Alli3ns1</a>
</p>
