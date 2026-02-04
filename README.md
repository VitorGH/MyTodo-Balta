# 📝 MyTodoApp

Uma aplicação web de lista de tarefas (To-Do List) desenvolvida com **ASP.NET Core MVC** e **Entity Framework Core**.

## 📺 Sobre o Projeto

Este projeto foi desenvolvido acompanhando o vídeo do **Balta.io**:

🎬 **[ASP.NET Core MVC - Criando uma aplicação completa](https://www.youtube.com/watch?v=NFQAj5bCgd8)**

> ⚠️ **Diferença:** O vídeo original utiliza uma versão anterior do .NET. Este projeto foi desenvolvido utilizando o **.NET 10.0**.

## 🚀 Tecnologias Utilizadas

- [.NET 10.0](https://dotnet.microsoft.com/)
- [ASP.NET Core MVC](https://docs.microsoft.com/aspnet/core/mvc/)
- [Entity Framework Core 10.0](https://docs.microsoft.com/ef/core/)
- [ASP.NET Core Identity](https://docs.microsoft.com/aspnet/core/security/authentication/identity)
- [SQLite](https://www.sqlite.org/) (banco de dados)
- [Bootstrap 5](https://getbootstrap.com/) (interface)

## 📋 Funcionalidades

- ✅ Autenticação de usuários (registro e login)
- ✅ CRUD completo de tarefas (Criar, Ler, Atualizar, Deletar)
- ✅ Cada usuário visualiza apenas suas próprias tarefas
- ✅ Marcar tarefas como concluídas
- ✅ Interface responsiva com Bootstrap

## 📁 Estrutura do Projeto

```
MyTodoApp/
├── Controllers/
│   ├── HomeController.cs
│   └── TodoController.cs
├── Models/
│   ├── Todo.cs
│   └── ErrorViewModel.cs
├── Views/
│   ├── Home/
│   ├── Shared/
│   └── Todo/
├── Data/
│   ├── ApplicationDbContext.cs
│   └── Migrations/
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── lib/
├── Program.cs
├── appsettings.json
└── MyTodoApp.csproj
```

## ⚙️ Pré-requisitos

- [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) ou superior
- Editor de código (VS Code, Visual Studio, Rider, etc.)

## 🔧 Como Executar

1. **Clone o repositório**
   ```bash
   git clone https://github.com/seu-usuario/MyTodoApp.git
   cd MyTodoApp
   ```

2. **Restaure as dependências**
   ```bash
   dotnet restore
   ```

3. **Execute as migrations do banco de dados**
   ```bash
   dotnet ef database update
   ```

4. **Execute a aplicação**
   ```bash
   dotnet run
   ```
   
   Ou para desenvolvimento com hot reload:
   ```bash
   dotnet watch run
   ```

5. **Acesse no navegador**
   ```
   https://localhost:5001
   ```

## 🗃️ Banco de Dados

O projeto utiliza **SQLite** como banco de dados, com o arquivo `app.db` gerado na raiz do projeto.

### Migrations

Para criar uma nova migration:
```bash
dotnet ef migrations add NomeDaMigration
```

Para aplicar as migrations:
```bash
dotnet ef database update
```

## 📖 O que foi aprendido

- Estrutura de projetos ASP.NET Core MVC
- Padrão MVC (Model-View-Controller)
- Entity Framework Core com Code First
- Migrations para controle de versão do banco
- ASP.NET Core Identity para autenticação
- Autorização e proteção de rotas
- Razor Views e Tag Helpers
- Validação de modelos com Data Annotations

## 🤝 Créditos

- **[Balta.io](https://balta.io/)** - Conteúdo original do curso
- **[André Baltieri](https://github.com/andrebaltieri)** - Instrutor

## 📄 Licença

Este projeto foi criado para fins educacionais, seguindo o tutorial do Balta.io.

---

⭐ Se este projeto te ajudou, deixe uma estrela no repositório!
