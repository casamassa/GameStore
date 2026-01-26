# 🚀 ASP.NET Core Minimal API — Estudo Prático

Este repositório contém um **projeto de estudo prático** utilizando **ASP.NET Core Minimal APIs**, com foco em boas práticas de desenvolvimento de APIs REST modernas, organização de código e integração com banco de dados usando **Entity Framework Core**.

O objetivo deste projeto é **demonstrar conhecimento prático** nos principais conceitos do ecossistema .NET para backend, servindo também como material de referência e portfólio técnico.

---

## 🧠 O que foi estudado e aplicado

Ao longo do desenvolvimento deste projeto, foram abordados os seguintes tópicos:

### 📌 Fundamentos

- Criação de aplicações **ASP.NET Core**
- Conceitos e princípios de **REST APIs**
- Estruturação de projetos usando **Minimal APIs**

### 📦 Modelagem e Dados

- Introdução ao **Entity Framework Core**
- Definição do **modelo de dados**
- Geração e configuração do banco de dados
- **Seed de dados** para ambiente de desenvolvimento

### 🔁 CRUD Completo

- Implementação de **endpoints CRUD**
- Criação e uso de **DTOs (Data Transfer Objects)**
- Mapeamento entre **Entidades ↔ DTOs**
- Operações de:
  - Criação
  - Consulta
  - Atualização
  - Exclusão

### 🧩 Organização e Boas Práticas

- Uso de **Extension Methods**
- Agrupamento de rotas com **Route Groups**
- Tratamento de **entradas inválidas**
- Separação clara de responsabilidades

### ⚙️ Arquitetura e Infraestrutura

- Sistema de **configuração do ASP.NET Core**
- **Injeção de dependência**
- Compreensão dos **service lifetimes** (Transient, Scoped, Singleton)

### ⚡ Performance e Assincronismo

- Uso do **modelo assíncrono (async/await)**
- Operações assíncronas com banco de dados

---

## 🛠️ Tecnologias Utilizadas

- **.NET 8 / ASP.NET Core**
- **Minimal APIs**
- **Entity Framework Core**
- **C#**
- **REST**
- **Dependency Injection**
- **SQLite**

---

## ▶️ Como executar o projeto

### Pré-requisitos

- [.NET SDK](https://dotnet.microsoft.com/) instalado

### Passos

```bash
# Restaurar dependências
dotnet restore

# Executar a aplicação
dotnet run
```

### A API ficará disponível em:

http://localhost:5239

Você poderá usar os arquivos game.http e genre.http para testar os endpoints.

## 📚 Objetivo do Repositório

Este projeto não tem foco em produção, mas sim em:

- Consolidar conceitos de backend com .NET
- Praticar boas práticas de API REST
