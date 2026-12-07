# WorkSphere

Team Task & Work Management System - an internal tool where managers plan projects, team members create and execute tasks, and everyone collaborates through task comments, with dashboards for progress visibility.

> **Status:** V1, development environment only. This repository currently contains the bare monorepo scaffold; features are added task by task.

## Tech stack

- **Web:** React, TypeScript, Vite, MUI, Tailwind CSS
- **API:** Node.js 22, Express 5, TypeScript
- **Database:** local PostgreSQL with Prisma
- **Tooling:** npm workspaces monorepo

## Folder layout

```
WorkSphere/
├─ apps/
│  ├─ api/          # Express API
│  └─ web/          # React web app
├─ packages/
│  └─ shared/       # Shared schemas, enums and types
├─ .editorconfig
├─ .env.example     # Placeholder environment variables
├─ .gitignore
├─ .nvmrc           # Node 22
├─ package.json     # Workspace root
└─ tsconfig.base.json
```

## Prerequisites

- Node.js 22 (see `.nvmrc`) and npm 10+
- Git
- PostgreSQL 16 (needed from the database tasks onward)

## Getting started

```bash
npm install
npm ls --workspaces
```

Copy `.env.example` to `.env` for local values when later tasks need it. Never commit `.env`.

## Workflow

Work is done on `task/<task-name>` branches created from `develop` and merged through pull requests. Never commit directly to `develop` or `main`.