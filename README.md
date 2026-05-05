# 🥗 Healthy Recipe Finder

Aplicação web full-stack para descobrir receitas saudáveis, rápidas e práticas para o dia a dia. Construída com **React**, **Express**, **Prisma** e **MariaDB/MySQL**.

---

## 📸 Visão Geral

O Healthy Recipe Finder permite que os usuários naveguem, pesquisem e filtrem receitas saudáveis por tempo de preparo, tempo de cozimento ou ingredientes. Cada receita inclui imagem de capa, lista detalhada de ingredientes, instruções passo a passo e metadados nutricionais.

### Funcionalidades

- 🔍 **Pesquisa** de receitas por nome ou ingrediente
- ⏱️ **Filtros** por tempo máximo de preparo e cozimento
- 📖 **Paginação** na listagem de receitas (6 por página)
- 📄 **Visualização detalhada** com ingredientes e instruções
- 📱 **Design responsivo** para todos os dispositivos
- 🎨 **Interface moderna** com Tailwind CSS v4

---

## 🛠️ Tecnologias

| Camada    | Tecnologia                                                    |
| --------- | ------------------------------------------------------------- |
| Frontend  | React 19, React Router 7, TanStack Query 5, Tailwind CSS 4   |
| Backend   | Node.js, Express 5, Prisma 7 (ORM)                           |
| Banco     | MariaDB / MySQL                                               |
| Ferramentas | Vite 8, React Compiler, ESLint                              |

---

## 📁 Estrutura do Projeto

```
recipefinder/
├── backend/
│   ├── generated/prisma/      # Prisma Client (gerado automaticamente)
│   ├── lib/
│   │   └── prisma.js          # Instância do Prisma Client
│   ├── prisma/
│   │   ├── schema.prisma      # Schema do banco de dados
│   │   └── seed.js            # Dados iniciais (8 receitas)
│   ├── public/
│   │   └── recipes/           # Imagens de capa das receitas
│   ├── prisma.config.js       # Configuração do Prisma
│   ├── server.js              # Servidor da API (Express)
│   ├── .env                   # Variáveis de ambiente
│   └── package.json
│
├── frontend/
│   ├── public/                # Arquivos estáticos (favicon)
│   ├── src/
│   │   ├── assets/            # Imagens, ícones, SVGs
│   │   ├── components/        # Header, Footer
│   │   ├── layouts/           # MainLayout (layout compartilhado)
│   │   ├── pages/             # Home, About, Recipes, RecipeDetail, NotFound
│   │   ├── index.css          # Estilos globais
│   │   └── main.jsx           # Ponto de entrada e rotas
│   ├── .env                   # Variáveis de ambiente do frontend
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
└── README.md
```

---

## ⚙️ Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Node.js](https://nodejs.org/) **v18+**
- [MariaDB](https://mariadb.org/) ou [MySQL](https://www.mysql.com/) **v8+**
- [Git](https://git-scm.com/)

---

## 🚀 Como Rodar o Projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/LuizGTVO/RecipeFinder.git
cd RecipeFinder
```

### 2. Criar o Banco de Dados

Acesse o MariaDB/MySQL e crie o banco:

```sql
CREATE DATABASE recipefinderdb;
```

### 3. Configurar o Backend

```bash
cd backend
npm install
```

Crie ou edite o arquivo `.env` em `backend/`:

```env
# Servidor
PORT=3000
ORIGIN="http://localhost:5173"

# Autenticação
JWT_SECRET="sua-chave-secreta"

# Banco de Dados
DATABASE_URL="mysql://root:sua-senha@localhost:3306/recipefinderdb"
```

### 4. Rodar as Migrations e o Seed

```bash
# Gerar o Prisma Client
npx prisma generate

# Executar as migrations (criar tabelas)
npx prisma migrate dev --name init

# Popular o banco com receitas de exemplo
npx prisma db seed
```

### 5. Iniciar o Backend

```bash
npm run dev
```

A API estará rodando em **http://localhost:3000**

### 6. Configurar e Iniciar o Frontend

Abra um **novo terminal**:

```bash
cd frontend
npm install
```

Crie o arquivo `.env` em `frontend/`:

```env
VITE_API_URL="http://localhost:3000"
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação estará rodando em **http://localhost:5173**

---

## 📡 Endpoints da API

### Receitas v1

| Método | Endpoint                    | Descrição                    |
| ------ | --------------------------- | ---------------------------- |
| `GET`  | `/api/v1/recipes`           | Listar todas as receitas     |
| `GET`  | `/api/v1/recipes/:slug`     | Buscar receita pelo slug     |

### Receitas v2 (com filtros e paginação)

| Método | Endpoint            | Descrição                              |
| ------ | ------------------- | -------------------------------------- |
| `GET`  | `/api/v2/recipes`   | Listar receitas com filtros/paginação  |

**Parâmetros de consulta (v2):**

| Parâmetro     | Tipo     | Descrição                          |
| ------------- | -------- | ---------------------------------- |
| `page`        | `number` | Número da página (padrão: 1)       |
| `maxPrepTime` | `number` | Tempo máximo de preparo (minutos)  |
| `maxCookTime` | `number` | Tempo máximo de cozimento (minutos)|
| `search`      | `string` | Buscar por título ou ingrediente   |

**Exemplo:**

```
GET /api/v2/recipes?page=1&maxPrepTime=10&search=quinoa
```

**Resposta (v2):**

```json
{
  "recipes": [ ... ],
  "pagination": {
    "page": 1,
    "pageSize": 6,
    "total": 8,
    "totalPages": 2
  }
}
```

---

## 🗄️ Schema do Banco de Dados

```
User ──< Recipe ──< Ingredient
                ──< Instruction
```

| Modelo         | Campos Principais                                          |
| -------------- | ---------------------------------------------------------- |
| **User**       | id, name, username, email, password, role                  |
| **Recipe**     | id, slug, title, summary, cover, servings, prep/cook min   |
| **Ingredient** | id, name, order, recipeId                                  |
| **Instruction**| id, description, order, recipeId                           |

---

## 🧪 Comandos Úteis

| Comando                        | Descrição                                  |
| ------------------------------ | ------------------------------------------ |
| `npm run dev`                  | Iniciar servidor de desenvolvimento        |
| `npm run build`                | Gerar build de produção (frontend)         |
| `npx prisma studio`           | Abrir interface gráfica do banco (Prisma)  |
| `npx prisma migrate dev`      | Executar migrations pendentes              |
| `npx prisma db seed`          | Popular o banco com dados iniciais         |
| `npx prisma generate`         | Regenerar o Prisma Client                  |
| `npx prisma migrate reset`    | Resetar o banco e re-executar migrations   |

---

## 📜 Licença

Este projeto é para fins educacionais.

---

<p align="center">
  Feito com 💚 por <a href="https://github.com/LuizGTVO">LuizGTVO</a>
</p>
