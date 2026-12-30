<div align="center">

# 🚗 VITRINACAR

**SaaS Multi-Tenant para Concessionárias de Veículos**

Plataforma que permite a concessionárias gerenciar inventário, capturar leads e operar vitrines digitais com marca própria sob subdomínios personalizados.

[![Node.js](https://img.shields.io/badge/Node.js-22.20.0-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![Express](https://img.shields.io/badge/Express-5.1-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Drizzle](https://img.shields.io/badge/Drizzle_ORM-0.45-C5F74F?logo=drizzle&logoColor=black)](https://orm.drizzle.team/)

</div>

> **📌 Case study técnico** — Vitrinacar está em **fase de desenvolvimento (MVP)**: código-fonte privado, este repositório documenta a arquitetura, o isolamento multi-tenant e a estratégia de testes.

---

## Índice

- [Visão Geral](#visão-geral)
- [Funcionalidades MVP](#funcionalidades-mvp)
- [Arquitetura](#arquitetura)
- [Tech Stack](#tech-stack)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Configuração do Ambiente](#configuração-do-ambiente)
- [Banco de Dados](#banco-de-dados)
- [Rodando o Projeto](#rodando-o-projeto)
- [API Reference](#api-reference)
- [Testes](#testes)
- [Multi-Tenancy](#multi-tenancy)
- [Planos e Limites](#planos-e-limites)
- [Papéis de Usuário](#papéis-de-usuário)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Padrão de Commits](#padrão-de-commits)
- [Roadmap Pós-MVP](#roadmap-pós-mvp)

---

## Visão Geral

O **VITRINACAR** é uma plataforma SaaS multi-tenant que opera sob subdomínios personalizados (`{slug}.vitrinacar.com.br`). Cada concessionária tem dados completamente isolados, subdomain próprio e identidade visual configurável com cor de marca, logo e números de WhatsApp.

O projeto é dividido em dois aplicativos pnpm independentes:

| Aplicativo | Descrição | Porta |
|---|---|---|
| `app/backend` | API REST — Express 5 + Drizzle ORM | `8080` |
| `app/frontend` | Dashboard — Next.js 16 (App Router) | `3000` |

---

## Funcionalidades MVP

| Funcionalidade | Descrição |
|---|---|
| **Multi-Tenancy** | Isolamento por `tenant_id` em nível de query; resolução de tenant via subdomain |
| **Gestão de Inventário** | CRUD de veículos com marca, modelo, ano, km, preço, transmissão, combustível e carroceria |
| **Captura de Leads** | Formulário público por tenant, rastreamento de source, funil de status |
| **Configurações de Marca** | Cor primária (hex), logo, número(s) WhatsApp, nome da concessionária |
| **Planos e Limites** | BASIC (30 veículos), PRO (ilimitado), ENTERPRISE (domínio customizado) |
| **Trial Gratuito** | 14 dias com acesso PRO; expirado → tenant desativado automaticamente |
| **Autenticação** | Email/senha + Google OAuth via Better Auth; verificação de e-mail |
| **Dashboard Admin** | Visão geral, gestão de veículos e leads, configurações de marca |

### Fora de escopo (MVP)

- ❌ Integração de pagamento (MercadoPago / billing)
- ❌ Vitrine pública para compradores
- ❌ Upload de imagens para Cloudflare R2
- ❌ Domínios customizados por tenant
- ❌ Notificações por e-mail (Brevo / Resend)

---

## Arquitetura

### Backend — Hexagonal (Ports & Adapters)

O backend segue Arquitetura Hexagonal Modular. Cada módulo de negócio é completamente autossuficiente:

```
src/app/modules/<modulo>/
├── domain/
│   ├── entities/        # Entidades puras (sem acoplamento a DB)
│   ├── repositories/    # Interfaces (ports)
│   └── services/        # Regras de negócio
├── dtos/                # Data Transfer Objects com validação Zod
├── factories/           # make<Modulo>Module() — injeção de dependência
└── infrastructure/
    └── repositories/    # Implementações Drizzle (adapters)
```

Módulos de negócio: `tenants` · `vehicles` · `leads`

### Frontend — Feature-based com App Router

```
src/
├── app/(auth)/          # Rotas de autenticação (login, register, verify-email)
├── app/(public)/        # Páginas de erro de tenant
├── app/(dashboard)/     # Rotas protegidas (TENANT_ADMIN)
├── _components/         # UI compartilhada (shadcn/ui + common)
├── _hooks/              # TanStack Query (queries + mutations)
├── _services/           # Camada de chamadas à API
├── _schemas/            # Schemas Zod de validação
└── _types/              # Interfaces TypeScript
```

### Resolução de Tenant

```
subdomain.vitrinacar.com.br
        ↓
  middleware.ts (Next.js)
        ↓
  GET /api/tenants/:slug
        ↓
  cookie vitrinacar-tenant-theme
  { id, slug, name, brandColor, whatsappNumber }
        ↓
  apiClient injeta X-Tenant-Id em toda requisição
```

---

## Tech Stack

### Backend (`app/backend`)

| Camada | Tecnologia |
|---|---|
| Runtime | Node.js 22.20.0 (via nvm) |
| Linguagem | TypeScript 5.8 |
| Framework | Express 5.1.0 |
| ORM | Drizzle ORM 0.45 + drizzle-kit |
| Banco de Dados | PostgreSQL 17 |
| Validação | Zod 4.x |
| Autenticação | Better Auth 1.4.x |
| API Docs | swagger-ui-express 5.0.x |
| Segurança | helmet · cors · express-rate-limit |
| Upload | multer (pós-MVP: Cloudflare R2) |
| Testes | Vitest · Supertest · fast-check |
| Package Manager | pnpm 10.12.4 |

### Frontend (`app/frontend`)

| Camada | Tecnologia |
|---|---|
| Framework | Next.js 16 (App Router) |
| Linguagem | TypeScript 5.8 |
| UI | React 19.1.0 + shadcn/ui (Radix UI) + Tailwind CSS v4 |
| Forms | React Hook Form 7.x + Zod 4.x + @hookform/resolvers 5.x |
| Data Fetching | TanStack Query 5.x + TanStack Table 8.x |
| Autenticação | Better Auth 1.4.x (client) |
| Datas | dayjs 1.x |
| Máscaras | react-number-format 5.x |
| Notificações | sonner 2.x |
| Tema | next-themes 0.4.x |
| Cookies | js-cookie 3.x |
| HTTP Client | axios 1.x |
| Testes | Vitest + Testing Library |

---

## Estrutura do Projeto

```
VITRINACAR/
├── app/
│   ├── backend/                        # API Express — projeto pnpm independente
│   │   ├── src/
│   │   │   ├── server.ts               # Entry point HTTP
│   │   │   ├── config/swagger.ts       # OpenAPI spec
│   │   │   ├── app/
│   │   │   │   ├── index.ts            # createApp() factory
│   │   │   │   ├── modules/
│   │   │   │   │   ├── tenants/        # TenantService + SubscriptionService
│   │   │   │   │   ├── vehicles/       # VehicleService (plan enforcement)
│   │   │   │   │   └── leads/          # LeadService
│   │   │   │   └── shared/             # AppError
│   │   │   └── infrastructure/
│   │   │       ├── auth/               # better-auth.config.ts
│   │   │       ├── database/drizzle.ts # Drizzle client singleton
│   │   │       └── http/
│   │   │           ├── controllers/
│   │   │           ├── middlewares/    # auth · tenant · error-handler · rate-limiter
│   │   │           ├── routes/
│   │   │           └── validators/
│   │   ├── drizzle/
│   │   │   ├── schema.ts               # Schema centralizado (enums + tabelas)
│   │   │   ├── migrations/
│   │   │   └── seed.ts                 # 2 tenants, 5 veículos/tenant, 3 leads/tenant
│   │   ├── tests/modules/              # unit / integration / property tests
│   │   ├── docs/                       # Documentação do backend
│   │   └── scripts/                    # Scripts utilitários
│   │
│   └── frontend/                       # Next.js 16 — projeto pnpm independente
│       └── src/
│           ├── app/
│           │   ├── (auth)/             # login · register · verify-email
│           │   ├── (public)/           # tenant-not-found · tenant-inactive · trial-expired
│           │   ├── (dashboard)/        # dashboard · vehicles · leads · settings
│           │   ├── api/auth/[...all]/  # Better Auth handler
│           │   └── middleware.ts       # Subdomain resolution + auth guard
│           ├── _components/
│           │   ├── common/             # Sidebar · Header · TrialCountdown · PlanBadge
│           │   └── ui/                 # shadcn/ui components
│           ├── _hooks/
│           │   ├── queries/            # use-vehicles · use-leads · use-tenant
│           │   └── mutations/          # use-vehicle-mutations · use-lead-mutations
│           ├── _lib/
│           │   ├── api-client.ts       # Axios + X-Tenant-Id automático via cookie
│           │   └── auth-client.ts      # Better Auth createAuthClient
│           ├── _schemas/               # Zod schemas de validação
│           ├── _services/              # vehicle-service · lead-service · tenant-service
│           └── _types/                 # Interfaces TypeScript
│
└── .kiro/
    ├── specs/                          # Especificações de features
    └── steering/                       # Regras de contexto para o AI
```

---

## Pré-requisitos

- [Node.js 22.20.0](https://nodejs.org/) — recomendado via [nvm](https://github.com/nvm-sh/nvm)
- [pnpm 10.12.4](https://pnpm.io/)
- [Docker](https://www.docker.com/) + Docker Compose

---

## Configuração do Ambiente

### 1. Clone o repositório

```bash
# repositório privado (case study público em VITRINACAR-SHOWCASE)
git clone https://github.com/enderson-millan/VITRINACAR.git
cd vitrinacar
```

### 2. Configure o Node.js

```bash
# Linux / macOS / WSL
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm use 22.20.0
```

### 3. Configure as variáveis de ambiente

**Backend:**
```bash
cd app/backend
cp .env.example .env
# Edite .env com suas credenciais (DB, Google OAuth, Better Auth secret)
```

**Frontend:**
```bash
cd app/frontend
cp .env.example .env.local
# Edite .env.local — copie o DEV_TENANT_ID após rodar o seed
```

### 4. Instale as dependências

```bash
# Backend
cd app/backend && pnpm install

# Frontend
cd app/frontend && pnpm install
```

---

## Banco de Dados

O projeto usa dois containers PostgreSQL 17 independentes via Docker Compose:

| Container | Porta | Database | Uso |
|---|---|---|---|
| `vitrinacar_db_local` | `5444` | `vitrinacar_db` | Desenvolvimento local |
| `vitrinacar_db_test` | `5445` | `vitrinacar_db_test` | Testes automatizados |

### Subir os containers

```bash
# Ambos os containers (cwd: app/backend)
pnpm docker:up

# Apenas o banco de testes
docker compose up postgres_test -d
```

### Aplicar schema e popular dados

```bash
# cwd: app/backend

pnpm db:push      # aplica o schema ao banco de desenvolvimento
pnpm db:migrate   # roda as migrations (alternativa ao push)
pnpm db:seed      # popula: 2 tenants, 5 veículos/tenant, 3 leads/tenant
pnpm db:studio    # abre o Drizzle Studio em http://localhost:4983
```

O banco de testes usa `tmpfs` — os dados são descartados quando o container para, mantendo cada execução de teste limpa.

---

## Rodando o Projeto

### Backend (porta 8080)

```bash
cd app/backend
pnpm dev        # tsx watch com hot-reload
```

### Frontend (porta 3000)

```bash
cd app/frontend
pnpm dev        # next dev
```

### Build de produção

```bash
# Backend
cd app/backend
pnpm build      # tsc + tsc-alias
pnpm start      # node dist/src/server.js

# Frontend
cd app/frontend
pnpm build      # next build
pnpm start      # next start
```

---

## API Reference

- **Backend:** `http://localhost:8080/api`
- **Swagger UI:** `http://localhost:8080/api-docs`

### Grupos de rotas

| Endpoint | Auth | Descrição |
|---|---|---|
| `GET /api/tenants/:slug` | Pública | Resolução de tenant por subdomain |
| `POST /api/leads` | Pública + tenant ctx | Captura de lead público |
| `GET /api/vehicles/:slug` | Pública + tenant ctx | Detalhe público de veículo |
| `/api/auth/*` | Better Auth | Sign-in, sign-up, OAuth, session |
| `/api/admin/tenants` | SUPER_ADMIN | CRUD de tenants |
| `/api/admin/vehicles` | TENANT_ADMIN | CRUD de inventário |
| `/api/admin/leads` | TENANT_ADMIN | Gestão de leads |
| `/api/tenants/:id/settings` | TENANT_ADMIN | Configurações de marca |

### Headers de autenticação multi-tenant

Toda requisição autenticada deve incluir:

```
Authorization: Bearer <token>
X-Tenant-Id: <uuid-do-tenant>
```

O `apiClient` do frontend injeta o `X-Tenant-Id` automaticamente via cookie `vitrinacar-tenant-theme`.

---

## Testes

O projeto tem dois contextos de teste independentes:

| Contexto | Runner | Ambiente | Foco |
|---|---|---|---|
| **Backend** | Vitest | Node | Unit, integration (Supertest), property-based |
| **Frontend** | Vitest | jsdom | Componentes React, hooks, schemas Zod |

### Backend (`cwd: app/backend`)

> Antes de rodar testes de integração, suba o banco de testes:
> ```bash
> docker compose up postgres_test -d
> ```

```bash
# Todos os testes
pnpm vitest run --reporter=verbose

# Filtrar por módulo
pnpm vitest run --reporter=verbose "vehicles"
pnpm vitest run --reporter=verbose "leads"
pnpm vitest run --reporter=verbose "cross-tenant"

# Por tipo
pnpm test:unit          # unit tests apenas
pnpm test:integration   # integration tests apenas
pnpm test:coverage      # cobertura via v8
```

> ⚠️ **Nunca** use `pnpm test --run -- <filtro>` — o separador `--` não funciona e retorna 0 testes.

### Frontend (`cwd: app/frontend`)

```bash
pnpm test             # watch mode
pnpm test:coverage    # cobertura via v8
```

### Organização dos arquivos de teste

```
app/backend/tests/modules/
├── vehicles/
│   ├── vehicle-service.unit.test.ts
│   ├── vehicles.integration.test.ts
│   └── vehicle-limits.property.test.ts
├── leads/
│   ├── lead-service.unit.test.ts
│   └── leads.integration.test.ts
├── tenants/
└── cross-tenant-isolation.test.ts    # testes de isolamento cross-tenant

app/frontend/src/
├── _components/ui/__tests__/
├── _components/common/__tests__/
├── _hooks/__tests__/
└── _schemas/__tests__/
```

### Tipos de teste

**Unit** — serviços e lógica de domínio isolados

**Integration** — endpoints reais via Supertest contra banco de testes

**Property-based** — invariantes do domínio via `fast-check`:

| Property | O que verifica |
|---|---|
| Tenant Data Isolation | `findAll(tenantA.id)` nunca retorna records de outro tenant |
| Plan Limit Enforcement | `createVehicle` lança 403 quando `count >= limit` |
| Trial Plan Privilege | `getEffectivePlanConfig` sempre retorna PRO durante TRIAL |
| Lead Tenant Assignment | `createLead` sempre usa `context.id`, ignora payload |

**Cross-tenant** — verificações obrigatórias para cada módulo multi-tenant:
- Tenant B não lê dados do Tenant A → `GET` retorna array vazio
- Tenant B não modifica dados do Tenant A → `PUT/PATCH` retorna 404
- Tenant B não deleta dados do Tenant A → `DELETE` retorna 404

---

## Multi-Tenancy

O isolamento de dados é garantido em nível de query — sem row-level security no banco, apenas filtros obrigatórios no Drizzle ORM.

### Regras críticas

```typescript
// ✅ CORRETO — sempre filtrar por tenant
await db
  .select()
  .from(vehicles)
  .where(and(eq(vehicles.id, id), eq(vehicles.tenantId, tenantId)));

// ❌ ERRADO — nunca omitir o filtro
await db.select().from(vehicles).where(eq(vehicles.id, id));
```

- **Nunca** confiar no `tenant_id` do payload da requisição — usar sempre `req.tenant.id`
- **Sempre** verificar ownership antes de UPDATE/DELETE — retornar `null` se não bater
- Qualquer query cross-tenant é uma **falha crítica de segurança**

### Tabelas multi-tenant

Todas as queries nessas tabelas exigem `tenant_id` no WHERE ou INSERT:

`vehicles` · `vehicle_images` · `leads`

---

## Planos e Limites

| Feature | BASIC (Starter) | PRO (Professional) | ENTERPRISE (Premium) |
|---|---|---|---|
| Limite de veículos | 30 | Ilimitado | Ilimitado |
| Subdomain | ✅ `{slug}.vitrinacar.com.br` | ✅ | ✅ |
| Domínio customizado | ❌ | ❌ | ✅ |
| WhatsApp | Número único | Múltiplos vendedores | Roteamento inteligente |
| Simulador de financiamento | ❌ | ✅ | ✅ |
| Agendamento Google Meet | ❌ | ❌ | ✅ |

### Trial

- **14 dias** de acesso PRO gratuito para novos tenants
- Fluxo: `TRIAL` → `ACTIVE` (após ativação) | `TRIAL_EXPIRED` (sem ativação)
- Quando `trial_ends_at < now()`: `is_active = false`, usuários bloqueados no middleware

---

## Papéis de Usuário

| Role | Acesso |
|---|---|
| `SUPER_ADMIN` | Gerencia todos os tenants (CRUD), acesso cross-tenant |
| `TENANT_ADMIN` | CRUD de veículos e leads do próprio tenant, configurações de marca |
| `STAFF` | Somente-leitura a veículos e leads *(enforcement pós-MVP)* |

A autenticação é gerenciada pelo **Better Auth** com `drizzleAdapter`. Os guards de rota são `requireSuperAdmin` e `requireTenantAdmin` aplicados nos middlewares Express.

---

## Variáveis de Ambiente

### Backend (`app/backend/.env`)

```env
# Banco de dados
DATABASE_URL=postgresql://postgres:postgres@localhost:5444/vitrinacar_db
DATABASE_URL_TEST=postgresql://postgres:postgres@localhost:5445/vitrinacar_db_test

# CORS
FRONTEND_URL=http://localhost:3000

# Google OAuth
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Better Auth
BETTER_AUTH_SECRET=your-secret-here   # openssl rand -hex 32
BETTER_AUTH_URL=http://localhost:8080

# App
NODE_ENV=development
PORT=8080
```

### Frontend (`app/frontend/.env.local`)

```env
# API
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your-google-client-id

# Dev tenant cookie (apenas em desenvolvimento — preencher após pnpm db:seed)
DEV_TENANT_ID=your-tenant-uuid
DEV_TENANT_SLUG=vitrinacar-demo
DEV_TENANT_NAME=Honda Centro
DEV_TENANT_BRAND_COLOR=#e74c3c
DEV_TENANT_WHATSAPP=+5511999990000
```

> Copie os arquivos `.env.example` — nunca comite `.env` ou `.env.local` no repositório.

---

## Padrão de Commits

O projeto segue [Conventional Commits](https://www.conventionalcommits.org/) em **letras minúsculas**:

```
feat: adiciona endpoint de criação de veículo
fix: corrige isolamento de tenant no repositório de leads
refactor: extrai service de subscription
docs: atualiza swagger com rotas de tenant
test: adiciona property test de isolamento cross-tenant
chore: atualiza dependências do backend
```

---

## Roadmap Pós-MVP

| Feature | Descrição |
|---|---|
| 💳 Billing | Integração MercadoPago — assinaturas e cobrança recorrente |
| 🖼️ Upload de imagens | Cloudflare R2 para fotos de veículos |
| 🌐 Vitrine pública | Páginas públicas de catálogo para compradores |
| 📧 E-mail transacional | Notificações via Resend (leads, trial expirando) |
| 🔗 Domínios customizados | CNAME próprio por tenant (plano ENTERPRISE) |
| 📊 Analytics | Dashboard de métricas de leads e conversão |
| 📅 Agendamento | Google Meet para test-drives (plano ENTERPRISE) |
| 💰 Simulador | Simulador de financiamento integrado (plano PRO+) |

---

<div align="center">

Feito com ☕ e TypeScript

</div>
