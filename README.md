# 🚀 TeamFlow

> **Portal de Gerenciamento de Tarefas e Comunicação Interna**  
> Construído 100% em [Bubble.io](https://bubble.io) .

[![Bubble](https://img.shields.io/badge/Built%20with-Bubble.io-7C3AED?style=for-the-badge&logo=bubble&logoColor=white)](https://bubble.io)
[![Status](https://img.shields.io/badge/Status-Live-22c55e?style=for-the-badge)](https://teamflow-app.bubbleapps.io)
[![No-Code](https://img.shields.io/badge/No--Code-MVP-f59e0b?style=for-the-badge)]()

---

## 📋 Sobre o Projeto

O **TeamFlow** é um portal web de gestão de tarefas e comunicação interna desenvolvido como MVP para validação rápida de modelo de negócio. A plataforma permite que times colaborem em tempo real, organizem tarefas em um **Kanban Board**, adicionem comentários e acompanhem prazos — tudo em uma interface responsiva e dark-themed.

O projeto foi desenvolvido como Validação de Hipótese com objetivo de demonstrar a entrega de valor do produto.

### 🎯 Problema que Resolve

Empresas iniciantes enfrentam dificuldades na coordenação de atividades entre múltiplos times. O TeamFlow centraliza a gestão em uma única plataforma, eliminando retrabalho e falhas de comunicação.

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| 🔐 **Autenticação** | Cadastro e login de usuários com sessão persistente |
| 👥 **Gestão de Times** | Criação de equipes com membros e papéis (Admin/Member) |
| ✅ **Gestão de Tarefas** | Criação, edição, exclusão e atribuição de tarefas |
| 📋 **Kanban Board** | Visualização por colunas: Backlog → Doing → Done |
| 📊 **List View** | Visualização em lista com filtros por assignee e prioridade |
| 💬 **Comentários** | Sistema de comentários por tarefa |
| 🔔 **Follow/Unfollow** | Acompanhamento seletivo de tarefas |
| 🏷️ **Prioridades** | Classificação por Low / Medium / High / Critical |
| 📅 **Prazos** | Controle de due dates com seção "Próximos Prazos" |
| 🚪 **Logout** | Encerramento seguro de sessão |

---

## 🖥️ Screenshots

### Dashboard Principal
![Dashboard](img/dash.jpg)
> *Painel com visão geral dos times, tarefas por status e próximos prazos*

### Kanban Board
![Kanban](img/board.jpg)
> *Board Kanban com colunas Backlog, Doing e Done — atualização de status em 1 clique*

### Task Detail
![Task Detail](img/task_detail.jpg)
> *Popup de detalhe da tarefa com edição completa, follow e comentários*

### Kanban Board por Equipe
![Kanban Board Timel](img/board_time.jpg)
> *Board para controle detalhado por equipe* 

---


### Roteiro de Teste Completo

```
1. CRIAR CONTA
   └── Acesse o app → clique em "Cadastrar"
   └── Preencha e-mail e senha → confirme

2. CRIAR UMA EQUIPE
   └── No Dashboard → clique em "Nova equipe"
   └── Dê um nome para o time → clique em "Criar"

3. ACESSAR O BOARD DO TIME
   └── No card do time criado → clique em "Ir para o quadro"
   └── O Kanban Board do time será exibido

4. CRIAR UMA TAREFA
   └── No Board → clique em "+ Create Task"
   └── Preencha: título, descrição, prioridade e prazo
   └── Clique em "Create Task"
   └── A tarefa aparecerá na coluna "Backlog"

5. MOVER A TAREFA
   └── No card da tarefa → clique em "Doing" ou "Done"
   └── A tarefa se moverá para a coluna correspondente

6. VER DETALHES E COMENTAR
   └── Clique no ícone 🔗 no card da tarefa
   └── Edite campos, adicione comentário, clique em "Save Task"

7. TESTAR FILTROS
   └── No Board → use os filtros de Assignee e Priority
   └── Clique em "Apply Filters"
```

---

## 🗺️ Fluxo da Aplicação

```mermaid
flowchart TD
    A([Usuário acessa o app]) --> B{Tem conta?}
    B -- Não --> C[Cadastro\nE-mail + Senha]
    B -- Sim --> D[Login]
    C --> D
    D --> E[Dashboard\nPainel Principal]

    E --> F[Criar Nova Equipe]
    E --> G[Criar Tarefa\nno Dashboard]
    E --> H[Acessar Board\nde um Time]

    F --> F1[Create Team]
    F1 --> F2[Membership criada\nautomaticamente\nAdmin]
    F2 --> E

    G --> G1[Popup: Criar Tarefa\nSelecionar Time]
    G1 --> G2[(Task salva\nno banco\nstatus: Backlog)]

    H --> I[Team Board\nKanban View]
    I --> J[Criar Tarefa\nno Board]
    J --> J1[Popup: Criar Tarefa\nTime pré-selecionado\nlocked]
    J1 --> J2[(Task salva\nvinculada ao Time)]
    J2 --> I

    I --> K{Ação na Tarefa}
    K --> K1[Clicar Doing\nou Done]
    K --> K2[Abrir Detalhes 🔗]
    K --> K3[Filtrar por\nAssignee/Priority]

    K1 --> K1a[Make changes to Task\nstatus atualizado]
    K1a --> I

    K2 --> L[Popup: Task Detail]
    L --> L1[Editar campos]
    L --> L2[Adicionar Comentário]
    L --> L3[Follow / Unfollow]
    L --> L4[Delete Task]
    L1 --> L5[Save Task]
    L5 --> I
    L4 --> I

    K3 --> M[Board filtrado]
    M --> I

    E --> N[Logout]
    N --> D

    style A fill:#7C3AED,color:#fff
    style E fill:#1a1a2e,color:#fff
    style I fill:#1a1a2e,color:#fff
    style G2 fill:#166534,color:#fff
    style J2 fill:#166534,color:#fff
    style K1a fill:#166534,color:#fff
    style F2 fill:#166534,color:#fff
    style N fill:#991b1b,color:#fff
```

---

## 🛠️ Tecnologias Utilizadas

### Plataforma Principal

| Tecnologia | Uso |
|---|---|
| **[Bubble.io](https://bubble.io)** | Plataforma no-code completa — frontend, backend, banco de dados e deploy |

### Recursos do Bubble Utilizados

```
📦 Data Types (Banco de Dados)
├── User          → autenticação e perfil
├── Team          → gestão de equipes  
├── Membership    → relacionamento User ↔ Team
├── Task          → entidade principal com 9 campos
├── Comment       → comentários por tarefa
├── TaskWatcher   → sistema de follow
└── Notification  → notificações do sistema

⚙️ Workflows (Lógica de Negócio)
├── Autenticação  → Sign up, Log in, Log out
├── CRUD Teams    → Create, Read
├── CRUD Tasks    → Create, Read, Update, Delete
├── CRUD Comments → Create, Read
└── Navigation    → Go to page com data passing

🎨 UI Components
├── Repeating Groups  → listagem dinâmica de dados
├── Popups            → modais para criação e detalhe
├── Conditionals      → comportamento dinâmico de elementos
├── Option Sets       → valores fixos para status e prioridade
└── Dynamic Data      → binding de dados em tempo real

🌐 Infraestrutura
├── Hosting     → Bubble Cloud (bubbleapps.io)
├── Database    → Bubble DB (PostgreSQL gerenciado)
├── Auth        → Bubble Native Authentication
└── Deploy      → One-click deploy com versionamento
```

### Arquitetura de Dados

```
User ──────────────── Membership ─────────────── Team
  │                       │                        │
  │ (assignee)            │ (role: Admin/Member)   │
  │                       │                        │
  └──────── Task ─────────┘                        │
              │           └─────────────────────────┘
              │                                  (team filter)
              ├── Comment
              │     └── author (User)
              │
              └── TaskWatcher
                    └── user (User)
```

---

## 📁 Estrutura do Projeto no Bubble

```
TeamFlow (Bubble App)
│
├── 📄 Pages
│   ├── index          → Dashboard principal + Login/Signup
│   └── board          → Kanban Board + List View (type: Team)
│
├── 🔲 Reusable Elements
│   └── header A       → Navegação global
│
├── 💬 Popups (index)
│   ├── Popup create-task-popup   → Formulário de nova tarefa
│   └── Popup create-team-popup   → Formulário de nova equipe
│
├── 💬 Popups (board)
│   ├── Popup board-create-task-popup    → Nova tarefa no board
│   └── Popup board-task-detail-popup    → Detalhe e edição da tarefa
│
├── 🗄️ Data Types (7)
│   ├── User, Team, Membership
│   ├── Task, Comment
│   ├── TaskWatcher, Notification
│
└── ⚙️ Workflows (29 no board + 9 no index)
    ├── Autenticação (2)
    ├── Teams (2)
    ├── Tasks (6)
    ├── Navigation (3)
    ├── UI/Popups (16+)
    └── Filters (2)
```

---

### Requisitos Atendidos

| Requisito | Status |
|---|---|
| Banco de dados relacional no Bubble | ✅ 7 Data Types com relacionamentos |
| UI responsiva e lógica de navegação | ✅ Dark theme + navegação entre páginas |
| Workflows com regras de negócio | ✅ 38+ workflows implementados |
| Publicação e manutenção | ✅ Deploy em produção via Bubble |

---
