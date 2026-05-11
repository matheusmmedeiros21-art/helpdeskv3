# HelpDesk — Suporte de TI (standalone)

App **Next.js 15** (App Router) com landing animada Apple-style, formulário público de chamados, fila ao vivo e dashboard administrativo. Pronto pra rodar local no VS Code e deploy 1-clique no **Vercel**.

## Stack

- Next.js 15 + React 19 (App Router)
- TypeScript + Tailwind CSS v4 + shadcn/ui
- PostgreSQL + Drizzle ORM (pg)
- TanStack Query (React Query)
- Framer Motion

## Rotas

| Rota | O que é |
|---|---|
| `/` | Landing animada (CinematicShowcase + TicketFlow + WordsShowcase) |
| `/novo-chamado` | Formulário público de abertura de chamado |
| `/anydesk` | Tutorial AnyDesk |
| `/fila` | Fila pública em tempo real (refetch 5s) |
| `/admin` | Dashboard com auth via localStorage |

**Login admin:** `matheusfuza123` / `15224921` (em `src/app/admin/page.tsx` — troque à vontade).

## Setup local (VS Code)

```bash
# 1. Instalar dependências
npm install

# 2. Criar .env.local
cp .env.example .env.local
# Edite .env.local e preencha:
#   DATABASE_URL=postgresql://...

# 3. Criar tabelas no banco
npm run db:push

# 4. Rodar em desenvolvimento
npm run dev
# Abra http://localhost:3000
```

### Banco PostgreSQL grátis

Use qualquer Postgres. Recomendados (free tier):
- **[Neon](https://neon.tech)** — serverless, integra direto no Vercel
- **[Supabase](https://supabase.com)** — Postgres gerenciado
- **[Railway](https://railway.app)** — Postgres + deploy

Pegue a connection string (`postgresql://user:pass@host/db`) e cole em `DATABASE_URL`.

## Deploy no Vercel

1. **Sobe pro GitHub:**
   ```bash
   git init
   git add .
   git commit -m "init"
   git branch -M main
   git remote add origin git@github.com:SEU_USER/helpdesk.git
   git push -u origin main
   ```

2. **Vercel:**
   - Vai em [vercel.com/new](https://vercel.com/new)
   - Importa o repo
   - Em **Environment Variables**, adiciona `DATABASE_URL`
   - Clica em **Deploy**

3. **Aplica o schema do banco** (uma vez):
   ```bash
   # Local, com .env.local apontando pro DB de produção:
   npm run db:push
   ```

Pronto — o app fica em `https://seu-projeto.vercel.app`.

## Estrutura

```
src/
├── app/
│   ├── layout.tsx           # root + providers
│   ├── providers.tsx        # React Query + Theme + Tooltip
│   ├── globals.css          # design system Apple-style + dark mode
│   ├── page.tsx             # /
│   ├── novo-chamado/page.tsx
│   ├── anydesk/page.tsx
│   ├── fila/page.tsx
│   ├── admin/page.tsx
│   └── api/tickets/...      # serverless routes
├── components/
│   ├── ui/                  # shadcn/ui
│   ├── admin-dashboard.tsx
│   ├── theme-provider.tsx
│   └── theme-toggle.tsx
├── hooks/
│   ├── use-toast.ts
│   └── use-mobile.tsx
└── lib/
    ├── api.ts               # React Query hooks (cliente)
    ├── db.ts                # conexão Drizzle
    ├── schema.ts            # tabelas Postgres
    └── utils.ts             # cn()
```

## Comandos

| Comando | Descrição |
|---|---|
| `npm run dev` | Dev server (localhost:3000) |
| `npm run build` | Build de produção |
| `npm start` | Roda o build |
| `npm run db:push` | Aplica schema no Postgres |
| `npm run db:studio` | Abre Drizzle Studio (UI do banco) |

## Customização rápida

- **Cores / dark mode:** `src/app/globals.css` (tokens CSS)
- **Senha admin:** `src/app/admin/page.tsx`
- **Categorias / prioridades:** `src/lib/schema.ts` + `src/app/api/tickets/route.ts`

## Licença

Uso interno — todo o código é seu pra alterar como quiser.
