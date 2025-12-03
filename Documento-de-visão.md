# 📘 **Documento de Visão --- CineUEMS**

## 1. Introdução

### **1.1 Propósito**

Este Documento de Visão apresenta uma visão geral do sistema
**CineUEMS**, descrevendo suas funcionalidades principais, público-alvo,
objetivos, requisitos de alto nível e escopo. Ele serve como guia para
desenvolvedores, stakeholders e colaboradores, garantindo alinhamento
sobre o propósito e o funcionamento esperado do sistema.

### **1.2 Escopo**

O **CineUEMS** é um sistema web desenvolvido para fins acadêmicos que
permite o **gerenciamento de reservas de assentos** em sessões de
cinema. Ele oferece:

-   Uma interface intuitiva para usuários realizarem reservas.
-   Um painel para administradores controlarem sessões, reservas e
    usuários administrativos.

## 2. Visão Geral do Produto

### **2.1 Perspectiva do Produto**

O CineUEMS é um sistema cliente-servidor construído com **Next.js**,
utilizando **API Routes** como backend e **MongoDB** como banco de
dados. Ele fornece tanto uma experiência para usuários comuns quanto um
painel exclusivo para administradores.

### **2.2 Funções do Produto**

#### 👤 **Usuário**

-   Visualizar o filme disponível.
-   Selecionar assentos com interface interativa.
-   Identificação visual de status:
    -   🟩 **Livre**
    -   🟨 **Selecionado**
    -   🟥 **Ocupado**
-   Reserva com nome e CPF.
-   Validação automática de CPF.
-   Limite de **4 ingressos por CPF**.
-   Bloqueio de assentos já ocupados.
-   Atualização em tempo real da ocupação.
-   Obrigatoriedade de assistir a um vídeo antes de reservar.

#### 🔐 **Administrador**

-   Acesso via `/admin/login`.
-   Autenticação com **JWT**.
-   Sessão persistida com LocalStorage.
-   Painel administrativo com:
    -   Listagem de reservas.
    -   Edição e exclusão de reservas.
    -   Cadastro de administradores.
    -   Exclusão de administradores.

### **2.3 Público-Alvo**

| Usuário                       | Descrição                                                  |
|------------------------------|--------------------------------------------------------------|
| **Usuário comum**            | Pessoa que deseja reservar assentos para assistir ao filme. |
| **Administrador**            | Responsável por gerenciar reservas e administradores.       |
| **Equipe de desenvolvimento**| Estudantes que mantêm e evoluem o sistema.                  |


### **2.4 Ambiente Operacional**

-   Navegadores Web (desktop e mobile).
-   Hospedagem na **Vercel**.
-   Banco de dados **MongoDB**.
-   Sistema baseado em Next.js com App Router.

## 3. Requisitos de Alto Nível

### **3.1 Requisitos Funcionais (RF)**

| Código   | Descrição                                              |
|----------|----------------------------------------------------------|
| **RF01** | Permitir ao usuário reservar assentos.                  |
| **RF02** | Validar CPF e limitar 4 reservas por pessoa.            |
| **RF03** | Atualizar status dos assentos em tempo real.            |
| **RF04** | Autenticar administradores via JWT.                     |
| **RF05** | Permitir ao administrador gerenciar reservas (CRUD).    |
| **RF06** | Cadastrar e excluir administradores.                    |
| **RF07** | Exigir visualização de vídeo antes da reserva.          |


### **3.2 Requisitos Não Funcionais (RNF)**

| Código    | Descrição                                               |
|-----------|-----------------------------------------------------------|
| **RNF01** | Interface responsiva e intuitiva.                         |
| **RNF02** | Uso de criptografia nas senhas (bcrypt).                  |
| **RNF03** | Token JWT deve ser seguro e ter expiração configurada.    |
| **RNF04** | Estrutura do código deve ser modular e fácil de manter.   |
| **RNF05** | Sistema escalável com infraestrutura da Vercel.           |


## 4. Restrições

-   O sistema deve ser construído com **Next.js** e **MongoDB**.
-   O projeto é exclusivamente **web**, sem aplicativos nativos.
-   A conexão com o banco é obrigatória para operações administrativas e
    reservas.

## 5. Tecnologias

### **Front-end**

-   Next.js
-   React
-   TypeScript
-   Tailwind CSS
-   Shadcn/UI
-   Lucide React

### **Back-end**

-   Next.js API Routes
-   Node.js (runtime)

### **Banco de Dados**

-   MongoDB

### **Autenticação e Segurança**

-   JWT
-   Bcrypt.js
-   LocalStorage

### **Deploy**

-   Vercel

## 6. Diagramas

### **6.1 Diagrama de Caso de Uso (simplificado)**

          [Usuário]
              |
              |--- Reservar assentos
              |--- Visualizar assentos
              |--- Assistir vídeo obrigatório

          [Administrador]
              |
              |--- Login
              |--- Gerenciar Reservas
              |--- Gerenciar Administradores

### **6.2 Arquitetura Geral (simplificada)**

     ┌─────────────────┐      ┌─────────────────────┐      ┌─────────────────┐
     │     Front-end    │ --->│     API Routes       │ ---> │     MongoDB      │
     │     Next.js      │     │  (Back-end)          │     │  Banco de Dados  │
     └─────────────────┘      └─────────────────────┘      └─────────────────┘

## 7. Conclusão

O **CineUEMS** oferece um sistema funcional, intuitivo e seguro para
gerenciar reservas de cinema, atendendo tanto usuários comuns quanto
administradores.\
Este Documento de Visão estabelece o norte para manutenção e evolução do
projeto, garantindo clareza e alinhamento entre todos os envolvidos.
