# 🎲 DominoPontaDeQuina

<div align="center">

### Sistema de Gerenciamento de Jogos de Dominó com Entity Framework Core

Projeto acadêmico desenvolvido para demonstrar a utilização do **Entity Framework Core** na modelagem e no gerenciamento de dados de um sistema de partidas de dominó.

<br>

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge\&logo=c-sharp\&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge\&logo=dotnet\&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity%20Framework-512BD4?style=for-the-badge\&logo=dotnet\&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge\&logo=sqlite\&logoColor=white)

</div>

---

## 📖 Sobre o projeto

O **DominoPontaDeQuina** é um laboratório desenvolvido para a disciplina de **Acesso a Dados com Entity Framework Core**.

O projeto implementa um modelo de dados completo para o jogo **Ponta de Quina**, utilizando o **Entity Framework Core** como ORM para realizar o mapeamento entre as entidades da aplicação e o banco de dados.

O sistema é responsável pelo gerenciamento de:

* 👤 Usuários do sistema.
* 🎮 Perfis dos jogadores.
* 🏆 Partidas de dominó.
* 📊 Participações dos jogadores em cada partida.

---

## 🎯 Objetivos do projeto

* Aplicar os conceitos do Entity Framework Core.
* Implementar diferentes formas de configuração de entidades.
* Utilizar Fluent API, Data Annotations e Convenções.
* Construir relacionamentos entre entidades.
* Criar e aplicar migrações.
* Utilizar o SQLite como banco de dados.

---

## 🏗️ Modelagem das entidades

| Entidade             | Configuração     |
| -------------------- | ---------------- |
| **Usuario**          | Fluent API       |
| **Jogador**          | Data Annotations |
| **Jogo**             | Convenções       |
| **ParticipacaoJogo** | Data Annotations |

---

## 🗄️ Estrutura do banco de dados

```text
Usuario (1) ─────────── (N) Jogador

Jogador (N) ─────────── (N) Jogo

Relacionamento intermediário:

ParticipacaoJogo
├── JogoId
├── JogadorId
├── Posicao
├── Pontuacao
└── Vencedor
```

---

## 📁 Estrutura do projeto

```text
DominoPontaDeQuina
│
├── DominoPontaDeQuina.Domain
│   ├── Entities
│   │   ├── Usuario.cs
│   │   ├── Jogador.cs
│   │   ├── Jogo.cs
│   │   ├── ParticipacaoJogo.cs
│   │   └── StatusJogo.cs
│
├── DominoPontaDeQuina.Repository
│   ├── Context
│   │   └── DominoDbContext.cs
│   │
│   └── Repositories
│       └── UsuarioRepository.cs
│
├── DominoPontaDeQuina.Migrations
│   ├── DominoDbContextFactory.cs
│   ├── SeedData.cs
│   ├── domino.db
│   └── Migrations
│
└── DominoPontaDeQuina.Tests
```

---

## ⚙️ Tecnologias utilizadas

* C#
* .NET 8
* Entity Framework Core
* SQLite
* Fluent API
* Data Annotations
* Migrations
* Repository Pattern
* DbContext
* DbSet

---

## 🔧 Configuração das entidades

### ✅ Usuario — Fluent API

* Configuração realizada no método `OnModelCreating()`.
* Definição da tabela.
* Configuração das propriedades.
* Criação de índices.
* Configuração dos relacionamentos.
* Definição do comportamento de exclusão.

---

### ✅ Jogador — Data Annotations

* Utilização de atributos.
* Configuração da chave primária.
* Definição dos relacionamentos.
* Configuração dos nomes das colunas.
* Definição das restrições das propriedades.

---

### ✅ Jogo — Convenções do Entity Framework

* Configuração automática realizada pelo EF Core.
* Utilização apenas das propriedades da entidade.
* Ausência de atributos e Fluent API.

---

## 🔄 Fluxo da aplicação

```text
Criação das entidades
        ↓
Configuração do DbContext
        ↓
Criação da migração
        ↓
Aplicação da migração
        ↓
Criação do banco SQLite
        ↓
Execução do Seed
        ↓
Validação dos dados
```

---

## 🔧 Comandos de migração

### Instalar o Entity Framework CLI

```bash
dotnet tool install --global dotnet-ef
```

### Criar a migração

```bash
cd DominoPontaDeQuina.Migrations

dotnet ef migrations add InitialCreate \
--context DominoDbContext \
--startup-project .
```

### Aplicar a migração

```bash
dotnet ef database update \
--context DominoDbContext \
--startup-project .
```

### Remover a última migração

```bash
dotnet ef migrations remove \
--context DominoDbContext \
--startup-project .
```

---

## 🚀 Como executar o projeto

### Restaurar os pacotes

```bash
dotnet restore
```

### Entrar no projeto de migrações

```bash
cd DominoPontaDeQuina.Migrations
```

### Criar a migration

```bash
dotnet ef migrations add InitialCreate
```

### Atualizar o banco de dados

```bash
dotnet ef database update
```

### Executar a aplicação

```bash
dotnet run
```

---

## 📚 Conceitos aplicados

* Entity Framework Core.
* ORM (Object-Relational Mapping).
* Fluent API.
* Data Annotations.
* Convenções do EF Core.
* Migrations.
* SQLite.
* Relacionamentos entre entidades.
* DbContext.
* DbSet.
* Seed Data.
* Repository Pattern.

---

## 📈 Resultados obtidos

* ✅ Modelagem completa do banco de dados.
* ✅ Configuração utilizando três abordagens diferentes.
* ✅ Relacionamentos implementados.
* ✅ Migrações funcionando corretamente.
* ✅ Banco SQLite configurado.
* ✅ Seed de dados implementado.
* ✅ Estrutura organizada em camadas.

---

## 👨‍💻 Desenvolvedor

| Nome                 | RM           |
| -------------------- | ------------ |
| **Henrique Azevedo** | **RM556707** |

---

## 🎓 Informações acadêmicas

| Item        | Informação                                     |
| ----------- | ---------------------------------------------- |
| Disciplina  | Entity Framework Core - Acesso a Dados com ORM |
| Professor   | Vinícius Costa Santos                          |
| Instituição | FIAP                                           |
| Ano         | 2026                                           |

---

<div align="center">

### Desenvolvido por Henrique Azevedo 🚀

</div>
