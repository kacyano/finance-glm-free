# xx-beastmodel

Sistema web completo com autenticação de usuários, desenvolvido com Vue.js + Tailwind CSS no front-end e Node.js + Express.js no back-end, utilizando PostgreSQL como banco de dados.

## Estrutura do Projeto

```
xx-beastmodel/
├── backend/                 # Back-end com Node.js + Express.js
│   ├── src/
│   │   ├── config/         # Configurações do banco de dados
│   │   ├── routes/         # Rotas da API
│   │   ├── database/       # Scripts do banco de dados
│   │   └── server.js       # Servidor principal
│   ├── package.json
│   └── .env.example        # Exemplo de variáveis de ambiente
│
├── frontend/               # Front-end com Vue.js + Tailwind CSS
│   ├── src/
│   │   ├── assets/         # Recursos estáticos
│   │   ├── components/     # Componentes Vue
│   │   ├── views/          # Páginas
│   │   ├── stores/         # Gerenciamento de estado (Pinia)
│   │   ├── router/         # Configuração de rotas
│   │   └── main.js         # Arquivo principal
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── .env.example        # Exemplo de variáveis de ambiente
│
└── README.md
```

## Funcionalidades

- ✅ Sistema de autenticação (login e registro)
- ✅ Dashboard básico
- ✅ Gerenciamento de estado com Pinia
- ✅ Roteamento protegido
- ✅ Design responsivo com Tailwind CSS
- ✅ Configuração de ambiente

## Pré-requisitos

- Node.js (v16+)
- PostgreSQL (v12+)
- npm ou yarn

## Instalação

### 1. Configurar o Banco de Dados

1. Instale o PostgreSQL e crie um banco de dados:
   ```sql
   CREATE DATABASE xx_beastmodel;
   ```

2. Configure as variáveis de ambiente no back-end:
   ```bash
   cd backend
   cp .env.example .env
   ```

3. Edite o arquivo `.env` com suas configurações do banco de dados.

4. Execute o script de setup do banco de dados:
   ```bash
   psql -h localhost -U postgres -d xx_beastmodel -f src/database/setup.sql
   ```

### 2. Instalar Dependências do Back-end

```bash
cd backend
npm install
```

### 3. Instalar Dependências do Front-end

```bash
cd frontend
npm install
```

## Executar o Projeto

### Back-end

```bash
cd backend
npm run dev
```

O servidor será iniciado na porta `3000`.

### Front-end

```bash
cd frontend
npm run dev
```

O front-end será iniciado na porta `5173`.

## Variáveis de Ambiente

### Back-end (.env)

```env
# Configuração do Servidor
PORT=3000
NODE_ENV=development

# Configuração do Banco de Dados
DB_HOST=localhost
DB_PORT=5432
DB_NAME=xx_beastmodel
DB_USER=postgres
DB_PASSWORD=password

# Configuração JWT
JWT_SECRET=sua_chave_secreta_aqui
JWT_EXPIRES_IN=24h
```

### Front-end (.env)

```env
# Configuração do Ambiente
VITE_API_BASE_URL=http://localhost:3000
VITE_APP_TITLE=xx-beastmodel
```

## Endpoints da API

### Autenticação

- `POST /api/auth/login` - Login de usuário
- `POST /api/auth/register` - Registro de novo usuário

## Estrutura do Banco de Dados

### Tabela users

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | SERIAL | ID primário |
| name | VARCHAR(255) | Nome do usuário |
| email | VARCHAR(255) | Email do usuário (único) |
| password | VARCHAR(255) | Senha criptografada |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data de atualização |

## Tecnologias Utilizadas

### Back-end
- Node.js
- Express.js
- PostgreSQL
- JWT (JSON Web Tokens)
- bcryptjs
- express-validator
- helmet

### Front-end
- Vue.js 3
- Vue Router 4
- Pinia
- Tailwind CSS
- Axios
- Vite

## Desenvolvimento

Para desenvolvimento simultâneo de front-end e back-end:

1. Inicie o back-end:
   ```bash
   cd backend && npm run dev
   ```

2. Inicie o front-end:
   ```bash
   cd frontend && npm run dev
   ```

O Vite está configurado para fazer proxy das requisições para o back-end automaticamente.

## Licença

ISC