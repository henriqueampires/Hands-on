# <div align="center">🗄️ ADOLab</div>

<div align="center">

### Laboratório de ADO.NET em C#

Projeto desenvolvido com **C#**, **ADO.NET** e **SQL Server**

<br>

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge\&logo=c-sharp\&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge\&logo=dotnet\&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge\&logo=microsoft-sql-server\&logoColor=white)

</div>

---

## 📖 Sobre o projeto

O **ADOLab** é um laboratório acadêmico desenvolvido para a disciplina de **Acesso a Bancos de Dados com ADO.NET**.

O projeto implementa um **CRUD completo da entidade Aluno**, utilizando os principais recursos do ADO.NET para demonstrar diferentes técnicas de acesso ao banco de dados, incluindo os modos **conectado** e **desconectado**.

---

## 🎯 Objetivos

* Implementar operações CRUD.
* Utilizar o ADO.NET para acessar o SQL Server.
* Aplicar boas práticas no desenvolvimento.
* Utilizar consultas parametrizadas.
* Demonstrar a diferença entre os modos conectado e desconectado.
* Organizar o código utilizando o Repository Pattern.

---

## 🚀 Funcionalidades

| Operação   | Implementação                    |
| ---------- | -------------------------------- |
| ➕ CREATE   | Inserção de alunos               |
| 📋 READ    | Listagem de todos os registros   |
| 🔍 READ    | Busca por ID                     |
| 🔎 READ    | Busca por nome utilizando `LIKE` |
| 📊 READ    | Contagem total de registros      |
| ✏️ UPDATE  | Atualização de dados             |
| 🗑️ DELETE | Remoção de registros             |
| 💾 READ    | Consulta utilizando `DataTable`  |

---

## 🔄 Fluxo de execução

```text
Banco de dados
        ↓
Criação da tabela
        ↓
Inserção dos registros
        ↓
Consultas
        ↓
Atualização
        ↓
Consulta em modo desconectado
        ↓
Remoção dos registros
        ↓
Validação dos resultados
```

---

## 📁 Estrutura do projeto

```text
ADOLab
│
├── ADOLab.Console
│   ├── Program.cs
│   └── appsettings.json
│
└── ADOLab.Data
    ├── Database
    │   └── DatabaseInitializer.cs
    │
    ├── Models
    │   └── Aluno.cs
    │
    └── Repositories
        └── AlunoRepository.cs
```

---

## 🗃️ Estrutura da tabela

```sql
CREATE TABLE Alunos
(
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Nome NVARCHAR(100) NOT NULL,
    Idade INT NOT NULL,
    Email NVARCHAR(200) NULL,
    DataMatricula DATETIME NOT NULL DEFAULT GETDATE()
);
```

---

## 🛠️ Tecnologias utilizadas

| Tecnologia         | Aplicação                                 |
| ------------------ | ----------------------------------------- |
| ADO.NET            | Acesso aos dados                          |
| SQL Server         | Banco de dados                            |
| SqlConnection      | Gerenciamento da conexão                  |
| SqlCommand         | Execução de comandos SQL                  |
| SqlParameter       | Prevenção contra SQL Injection            |
| SqlDataReader      | Leitura em modo conectado                 |
| SqlDataAdapter     | Leitura em modo desconectado              |
| DataTable          | Armazenamento temporário dos dados        |
| Repository Pattern | Organização da camada de acesso aos dados |

---

## 🔐 Segurança da aplicação

Todas as operações do projeto utilizam **consultas parametrizadas**, reduzindo o risco de ataques de **SQL Injection**.

```csharp
cmd.Parameters.Add(
    "@Nome",
    SqlDbType.NVarChar,
    100
).Value = aluno.Nome;
```

---

## 🔌 Modos de acesso aos dados

### 🔗 Modo conectado

Utiliza o `SqlDataReader`, mantendo a conexão aberta durante a leitura dos dados.

**Métodos utilizados:**

* `ObterTodos()`
* `ObterPorId()`
* `BuscarPorNome()`

---

### 💾 Modo desconectado

Utiliza o `SqlDataAdapter` e o `DataTable`, permitindo que os dados sejam carregados na memória após o fechamento da conexão.

**Método utilizado:**

* `ObterTodosDesconectado()`

---

## ▶️ Como executar o projeto

### Clone o repositório

```bash
git clone https://github.com/isadorameneghetti/hands-on-c.git
```

### Acesse a branch

```bash
git checkout hands-on-08
```

### Entre no diretório do projeto

```bash
cd ADOLab
```

### Restaure os pacotes

```bash
dotnet restore
```

### Compile o projeto

```bash
dotnet build
```

### Execute a aplicação

```bash
dotnet run --project ADOLab.Console/ADOLab.Console.csproj
```

---

## 🧠 Conceitos aplicados

* CRUD
* ADO.NET
* SQL Injection
* Repository Pattern
* SqlDataReader
* SqlDataAdapter
* DataTable
* ExecuteScalar
* ExecuteReader
* ExecuteNonQuery
* Centralização da connection string
* Boas práticas com `using`

---

## 📊 Resultados obtidos

* ✅ CRUD completo implementado.
* ✅ Consultas utilizando o modo conectado.
* ✅ Consultas utilizando o modo desconectado.
* ✅ Proteção contra SQL Injection.
* ✅ Separação das responsabilidades do projeto.
* ✅ Organização da aplicação utilizando o Repository Pattern.

---

## 👨‍💻 Desenvolvedor

| Nome                 | RM           |
| -------------------- | ------------ |
| **Henrique Azevedo** | **RM556707** |

---

## 🎓 Informações acadêmicas

| Item        | Informação                           |
| ----------- | ------------------------------------ |
| Disciplina  | Acesso a Bancos de Dados com ADO.NET |
| Professor   | Vinícius Costa Santos                |
| Instituição | FIAP                                 |
| Ano         | 2026                                 |

---

<div align="center">

### Desenvolvido por Henrique Azevedo 🚀

</div>
