# Preparação do Ambiente: Node.js + Express · PostgreSQL · Prisma

## 1. Preparação do Ambiente

Antes de começar, certifique-se que as tecnologias a seguir estão instaladas na sua máquina.

### 1.1 Node.js

Baixe a versão LTS diretamente na [página de download oficial](https://nodejs.org/pt-br/download). Após a instalação, execute os comandos abaixo no terminal para confirmar se tudo está funcionando:

```bash
node -v 
npm -v
```

### 1.2 PostgreSQL

Acesse a [página de download oficial](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) e escolha a versão compatível com seu sistema operacional. Durante a instalação, mantenha os quatro componentes iniciais selecionados e defina uma senha de fácil memorização (ex: 1234). Utilize a porta padrão 5432, mantenha a localidade como [Default] e, ao finalizar, certifique-se de desmarcar a opção "Launch Stack Builder at exit?".

![gif do instalador do psql](https://github.com/user-attachments/assets/d496bf8c-5d05-4caa-9a03-aeadc38901fa)

Para verificar se a instalação ocorreu de maneira certa, execute o seguinte comando no terminal:

```bash
psql --version
```

> Se o comando acima não for reconhecido, pode ser necessário adicionar o caminho da pasta bin do PostgreSQL às variáveis de ambiente (PATH) do seu sistema.

### 1.3 Prisma — Visão Geral

O Prisma é um ORM (*Object-Relational Mapper*), uma ferramenta que atua como "tradutor" entre o seu código TypeScript e o banco de dados. Em vez de escrever SQL diretamente, você descreve seus dados em um arquivo chamado `schema.prisma` e o Prisma gera automaticamente um cliente com **type safety completo**: o editor te avisa em tempo real se você está fazendo uma query errada ou acessando um campo que não existe.

O Prisma é composto por três partes:

- **Prisma Client** — cliente gerado automaticamente para fazer queries
- **Prisma Migrate** — sistema de migrações declarativo
- **Prisma Studio** — interface visual para explorar os dados do banco

> **Versões utilizadas neste tutorial:** Node.js v22 (LTS ativo) · Prisma 7.x · PostgreSQL 16

---

## 2. Exemplo Prático — API REST de Tarefas

Vamos construir uma API completa com as operações básicas de um CRUD (Create, Read, Update, Delete) para gerenciar tarefas. O exemplo é intencionalmente simples para que o foco fique nas tecnologias em si.

### 2.1 Estrutura do Projeto

```
tasks-api/
├── prisma/
│   ├── schema.prisma       ← modelo de dados (você escreve)
│   └── migrations/         ← histórico de migrações (gerado automaticamente)
├── generated/
│   └── prisma/             ← Prisma Client (gerado automaticamente)
├── src/
│   ├── lib/
│   │   └── prisma.ts       ← instância única do PrismaClient
│   ├── routes/
│   │   └── tasks.ts        ← rotas do CRUD
│   └── server.ts           ← ponto de entrada da aplicação
├── prisma.config.ts        ← configuração do Prisma CLI
├── .env                    ← variáveis de ambiente (URL do banco)
├── .gitignore
├── package.json
└── tsconfig.json
```

---

### 2.2 Inicializando o Projeto

Crie uma pasta para o projeto e entre nela:

```bash
mkdir tasks-api
cd tasks-api
```

Inicialize o projeto Node.js com TypeScript:

```bash
npm init -y
npm install typescript --save-dev
npx tsc --init
```

Abra o `tsconfig.json` e certifique-se de que as seguintes opções estão configuradas:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "rootDir": ".",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

Crie os diretórios que vão abrigar o código da aplicação:

```bash
mkdir -p src/lib src/routes
```

Crie o arquivo `.gitignore` na raiz do projeto para evitar que arquivos sensíveis e dependências sejam enviados ao repositório:

```bash
# .gitignore
node_modules/
.env
dist/
generated/
```

---

### 2.3 Instalando as Dependências

```bash
# Dependências de produção
npm install express @prisma/client @prisma/adapter-pg pg dotenv

# Dependências de desenvolvimento
npm install --save-dev prisma tsx @types/express @types/node @types/pg
```

O que cada pacote faz:

| Pacote | Função |
|---|---|
| `express` | Framework para criar a API REST |
| `@prisma/client` | Runtime do Prisma Client |
| `@prisma/adapter-pg` | Adapter que conecta o Prisma ao PostgreSQL |
| `pg` | Driver nativo do PostgreSQL para Node.js |
| `dotenv` | Carrega variáveis de ambiente do arquivo `.env` |
| `prisma` | CLI do Prisma (comandos `migrate`, `generate`, etc.) |
| `tsx` | Executa TypeScript diretamente, sem compilação prévia |

---

### 2.4 Configurando as Variáveis de Ambiente

Crie o arquivo `.env` na raiz do projeto:

```bash
# .env
DATABASE_URL="postgresql://postgres:1234@localhost:5432/tasksdb"
```

Ajuste `postgres` (usuário), `1234` (senha) e `tasksdb` (nome do banco) de acordo com o que você configurou durante a instalação do PostgreSQL.

---

### 2.5 Criando o Banco de Dados

Antes de continuar, verifique se o serviço do PostgreSQL está em execução na sua máquina. No Windows, você pode conferir isso pelo **Gerenciador de Tarefas** (aba Serviços, procure por `postgresql`). No macOS ou Linux, use o comando:

```bash
pg_isready
```

Com o serviço ativo, crie o banco de dados `tasksdb`. Abra o terminal e execute:

```bash
psql -U postgres -c "CREATE DATABASE tasksdb;"
```

Se solicitado, insira a senha que você definiu na instalação.

---

### 2.6 Configurando o Prisma

Nesta etapa vamos: (1) inicializar o Prisma no projeto, (2) configurar o CLI, (3) definir o modelo de dados e (4) aplicar a migração ao banco.

#### 2.6.1 Inicializando o Prisma

```bash
npx prisma init
```

Este comando cria a pasta `prisma/` com um `schema.prisma` inicial. O arquivo gerado contém uma linha `url = env("DATABASE_URL")` no bloco `datasource` — ela será removida no próximo passo, pois no Prisma 7 a URL de conexão é fornecida de outra forma.

#### 2.6.2 O arquivo `prisma.config.ts`

O Prisma 7 utiliza um arquivo `prisma.config.ts` na raiz do projeto para configurar o CLI. Crie-o com o seguinte conteúdo:

```typescript
import 'dotenv/config';
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    path: 'prisma/migrations',
  },
  datasource: {
    url: env('DATABASE_URL'),
  },
});
```

> O `import 'dotenv/config'` no início é necessário porque o `prisma.config.ts` não carrega o `.env` automaticamente — ao importar o `dotenv` aqui, garantimos que a `DATABASE_URL` esteja disponível quando o Prisma CLI rodar.

#### 2.6.3 Definindo o Schema

Abra `prisma/schema.prisma` e substitua o conteúdo por:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model Task {
  id        Int      @id @default(autoincrement())
  title     String
  done      Boolean  @default(false)
  createdAt DateTime @default(now())
}
```

Entendendo cada parte:

- **`generator client`** — instrui o Prisma a gerar o cliente TypeScript na pasta `generated/prisma`
- **`datasource db`** — define que o banco é PostgreSQL. No Prisma 7, a URL de conexão **não fica mais aqui** — ela é fornecida pelo `prisma.config.ts` (para o CLI de migrações) e pelo adapter passado ao `PrismaClient` (para o código da aplicação)
- **`model Task`** — descreve a tabela `Task` com quatro campos:
  - `id` → chave primária gerada automaticamente
  - `title` → texto obrigatório
  - `done` → booleano com valor padrão `false`
  - `createdAt` → data/hora preenchida automaticamente na criação

#### 2.6.4 Executando a Migração

Com o schema definido, rode o comando abaixo para criar a tabela no banco:

```bash
npx prisma migrate dev --name init
```

O Prisma vai:
1. Comparar o schema com o estado atual do banco
2. Gerar um arquivo SQL de migração em `prisma/migrations/`
3. Executar a migração no banco

> No Prisma 7, o `migrate dev` **não gera o Prisma Client automaticamente**.
> Após a migração, rode o comando abaixo para gerar o client em `generated/prisma/`:

```bash
npx prisma generate
```

---

### 2.7 Implementando a API

#### `src/lib/prisma.ts` — Instância do PrismaClient

```typescript
import 'dotenv/config';
import { PrismaClient } from '../../generated/prisma/client';
import { PrismaPg } from '@prisma/adapter-pg';

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

export const prisma = new PrismaClient({ adapter });
```

> O caminho `../../generated/prisma/client` aponta para a pasta definida no campo `output` do `schema.prisma`. Como esse arquivo fica em `src/lib/`, é preciso subir dois níveis (`../..`) para chegar à raiz do projeto, onde a pasta `generated/` foi criada pelo `npx prisma generate`.

> Exportamos uma única instância do `prisma` e a importamos onde precisarmos. Criar várias instâncias pode causar problemas de conexão com o banco.

O `PrismaPg` é o *driver adapter* — a camada que conecta o Prisma ao driver nativo do PostgreSQL. No Prisma 7, ele é obrigatório ao usar PostgreSQL.

---

#### `src/routes/tasks.ts` — Rotas do CRUD

```typescript
import { Router, Request, Response } from 'express';
import { prisma } from '../lib/prisma';

export const tasksRouter = Router();

// GET /tasks — lista todas as tarefas
tasksRouter.get('/', async (_req: Request, res: Response) => {
  const tasks = await prisma.task.findMany({
    orderBy: { createdAt: 'desc' },
  });
  res.json(tasks);
});

// POST /tasks — cria uma nova tarefa
tasksRouter.post('/', async (req: Request, res: Response) => {
  const { title } = req.body;

  if (!title || typeof title !== 'string') {
    res.status(400).json({ error: 'O campo "title" é obrigatório.' });
    return;
  }

  const task = await prisma.task.create({
    data: { title },
  });
  res.status(201).json(task);
});

// PATCH /tasks/:id — atualiza uma tarefa
tasksRouter.patch('/:id', async (req: Request, res: Response) => {
  const id = Number(req.params.id);
  const { title, done } = req.body;

  const task = await prisma.task.update({
    where: { id },
    data: { title, done },
  });
  res.json(task);
});

// DELETE /tasks/:id — remove uma tarefa
tasksRouter.delete('/:id', async (req: Request, res: Response) => {
  const id = Number(req.params.id);

  await prisma.task.delete({ where: { id } });
  res.status(204).send();
});
```

---

#### `src/server.ts` — Ponto de Entrada

```typescript
import 'dotenv/config';
import express from 'express';
import { tasksRouter } from './routes/tasks';

const app = express();
const PORT = 3000;

app.use(express.json());           // habilita leitura de JSON no body
app.use('/tasks', tasksRouter);    // registra as rotas de tarefas

app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
});
```

---

### 2.8 Rodando a API

Adicione um script de desenvolvimento no `package.json`:

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts"
  }
}
```

> O flag `watch` faz o `tsx` monitorar os arquivos do projeto e reiniciar o servidor automaticamente sempre que uma alteração for salva — o equivalente ao `nodemon`, sem precisar instalar nada extra.

Inicie o servidor:

```bash
npm run dev
```

Você deve ver no terminal:

```
Servidor rodando em http://localhost:3000
```

---

### 2.9 Testando os Endpoints

Com o servidor rodando, você pode testar a API usando o **Thunder Client** (extensão gratuita do VS Code), o **Postman** ou o `curl`.

> Os comandos `curl` abaixo foram escritos para **Windows** (CMD e PowerShell). No Windows, aspas simples não funcionam no `curl` — por isso o JSON é passado com aspas duplas e as aspas internas são escapadas com `\"`.

#### Criar uma tarefa

```bash
curl -X POST http://localhost:3000/tasks -H "Content-Type: application/json" -d "{\"title\": \"Estudar Prisma\"}"
```

Resposta esperada (status `201 Created`):

```json
{
  "id": 1,
  "title": "Estudar Prisma",
  "done": false,
  "createdAt": "2025-11-20T14:00:00.000Z"
}
```

#### Listar todas as tarefas

```bash
curl http://localhost:3000/tasks
```

#### Marcar uma tarefa como concluída

```bash
curl -X PATCH http://localhost:3000/tasks/1 -H "Content-Type: application/json" -d "{\"done\": true}"
```

#### Deletar uma tarefa

```bash
curl -X DELETE http://localhost:3000/tasks/1
```

---

### 2.10 Inspecionando o Banco com o Prisma Studio

O Prisma Studio é uma interface visual para explorar e editar os dados do banco diretamente no navegador. Para abri-lo:

```bash
npx prisma studio
```

O terminal mostrará um link — geralmente `http://localhost:5555`. Abra-o no navegador e você verá a tabela `Task` com todos os registros criados pela API.

---

## 3. Resumo dos Comandos

| Comando | O que faz |
|---|---|
| `npx prisma init` | Inicializa o Prisma no projeto |
| `npx prisma migrate dev --name <nome>` | Cria e aplica uma nova migração |
| `npx prisma generate` | Regenera o Prisma Client |
| `npx prisma studio` | Abre a interface visual do banco |
| `npm run dev` | Inicia o servidor em modo de desenvolvimento |

---

## 4. Referências

- [Documentação oficial do Prisma](https://www.prisma.io/docs)
- [Guia de migração Prisma 5→7](https://www.prisma.io/docs/orm/more/upgrade-guides/upgrading-versions/upgrading-to-prisma-7)
- [Documentação do Express](https://expressjs.com/)
- [Driver adapter PrismaPg](https://www.prisma.io/docs/orm/overview/databases/postgresql)
- [Vincular Node.js com Express ao PostgreSQL via Prisma](https://youtu.be/69cMbxc06nk?si=_6PabuCpbQLuRARP)

