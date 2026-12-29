# shrt — Encurtador de URLs

Serviço de encurtamento e gestão de links com autenticação sem senha por código via e-mail, redirecionamento rápido com contagem de acessos e documentação interativa da API.

- **Licença:** [Unlicense](LICENSE)

---

## Capturas de tela

|       Painel principal de links (`/`)        |        Autenticação por código (`/login`)        |
| :------------------------------------------: | :----------------------------------------------: |
| ![Painel de links](docs/images/dashboard.png) | ![Tela de login por código](docs/images/login.png) |

---

## O que a plataforma resolve

- **Links curtos prontos para compartilhar:** gere slugs únicos automaticamente para qualquer URL `http`/`https`, com redirecionamento direto (`302`) e contabilização de visitas a cada acesso.
- **Acesso simples e sem senhas:** login por código temporário de 6 dígitos enviado por e-mail (OTP), com invalidação automática de códigos anteriores e sessões persistidas em cookies `HttpOnly`.
- **Gestão centralizada dos seus links:** liste seus links com paginação, copie o endereço encurtado rapidamente, acompanhe o total de cliques e remova links quando não forem mais necessários — cada usuário visualiza e gerencia apenas os próprios registros.
- **Proteção por padrão na API:** validação estrita de entradas com rejeição de protocolos inseguros (como `javascript:` e `data:`), limite máximo de paginação, cabeçalhos de segurança HTTP (`@fastify/helmet`), CORS restrito à origem do frontend e respostas de erro sanitizadas em produção.
- **API autodocumentada e pronta para integração:** especificação OpenAPI 3.1 gerada a partir dos schemas de validação, com documentação interativa disponível em `/docs` (Scalar), `/swagger` (Swagger UI) e `/openapi.json`.
- **Operação confiável:** endpoint `/health` para health checks, logging estruturado (`evlog`) e encerramento gracioso (*graceful shutdown*) fechando conexões HTTP e do MongoDB.

---

## Visão geral da arquitetura

```mermaid
flowchart LR
  U[Usuário] --> WEB["apps/frontend<br/>React 19 + Vite + Tailwind v4"]
  V[Visitante] -->|GET /:slug| API["apps/backend<br/>Fastify + Zod + OpenAPI"]
  WEB -->|REST + Cookie HttpOnly| API
  API --> DB[(MongoDB 8)]
```

### Estrutura do monorepo

```text
apps/
  backend/   API REST, autenticação OTP/sessão, redirecionamento e docs OpenAPI (Fastify, MongoDB, Zod)
  frontend/  Interface web para autenticação e gestão de links (React 19, Vite, Tailwind v4)
```

---

## Como rodar localmente

### Pré-requisitos

- Node.js 24+
- pnpm
- Docker (para subir MongoDB e Mongo Express localmente)

### Passo a passo

```bash
pnpm install                                         # instala dependências do monorepo
cp apps/backend/.env.example apps/backend/.env       # variáveis locais do backend
cp apps/frontend/.env.example apps/frontend/.env     # variáveis locais do frontend
docker compose -f apps/backend/docker-compose.yml up -d  # sobe MongoDB e Mongo Express
pnpm run dev                                         # sobe backend (3000) e frontend (5173)
```

- **Frontend:** `http://localhost:5173`
- **API Docs (Scalar):** `http://localhost:3000/docs`
- **API Docs (Swagger UI):** `http://localhost:3000/swagger`
- **Health check:** `http://localhost:3000/health`
- **Mongo Express:** `http://localhost:8081` (`admin` / `pass`)

> Em ambiente local, o código de verificação de 6 dígitos é exibido no terminal do backend ao solicitar o login.

---

## Qualidade e validação automatizada

| Comando | O que garante |
| --- | --- |
| `pnpm run lint` | Lint estático em todo o monorepo (`oxlint`) |
| `pnpm run format:check` | Formatação consistente em todo o monorepo (`oxfmt`) |
| `pnpm run typecheck` | Verificação de tipos TypeScript no backend |
| `pnpm run test` | Suíte de testes automatizados da API (`vitest`) |
| `pnpm run build` | Compilação de produção do backend e do frontend |
| `pnpm run verify` | Executa lint, formatação, typecheck, testes e build em sequência |

O workflow em [.github/workflows/ci.yml](.github/workflows/ci.yml) executa os mesmos checks automaticamente em `push` para `main` e em pull requests.

---

## Variáveis de ambiente

### `apps/backend`

| Variável | Obrigatória | Padrão | Descrição |
| --- | :---------: | --- | --- |
| `NODE_ENV` | Sim | — | Ambiente de execução (`development`, `production`, `test`) |
| `SERVICE_NAME` | Sim | — | Nome do serviço retornado em `/health` e nos logs |
| `HOST` | Sim | — | Endereço de bind do servidor (ex.: `0.0.0.0`) |
| `PORT` | Sim | — | Porta HTTP do servidor (ex.: `3000`) |
| `MONGODB_URI` | Sim | — | String de conexão do MongoDB (ex.: `mongodb://localhost:27017/url-shortener`) |
| `FRONTEND_URL` | Sim | — | Origem permitida no CORS (ex.: `http://localhost:5173`) |
| `AUTH_CODE_EXPIRES_IN` | Não | `10m` | Tempo de expiração do código OTP |
| `SESSION_EXPIRES_IN` | Não | `604800` | Duração da sessão em segundos (padrão: 7 dias) |
| `SESSION_COOKIE_DOMAIN` | Não | — | Domínio opcional para o cookie de sessão (define `SameSite=Lax` quando preenchido; `Strict` caso contrário) |

### `apps/frontend`

| Variável | Obrigatória | Descrição |
| --- | :---------: | --- |
| `VITE_BACKEND_URL` | Sim | URL base da API consumida pelo frontend (ex.: `http://localhost:3000`) |
