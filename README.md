# curso-claude-code

Projeto base (starter) em Next.js para praticar/estudar workflows com Claude Code. Ainda não possui features de negócio implementadas — é o scaffold inicial (App Router + TypeScript + TailwindCSS), já estruturado com as convenções de arquitetura definidas em `CLAUDE.md`.

## Tech Stack

- [Next.js 16](https://nextjs.org) (App Router, Turbopack)
- [React 19](https://react.dev)
- TypeScript
- [TailwindCSS 4](https://tailwindcss.com)
- shadcn/ui (primitivos em `components/ui/`)
- React Hook Form + Zod (validação de formulários)
- ESLint

## Requisitos

- Node.js >= 20.9.0

## Getting Started

Copie as variáveis de ambiente de exemplo:

```bash
cp .env.example .env.local
```

Rode o servidor de desenvolvimento:

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador.

## Scripts

- `npm run dev` — servidor local (porta 3000)
- `npm run build` — build de produção
- `npm run start` — sobe o build de produção
- `npm run lint` — checagem de lint (ESLint)
- `npm run type-check` — checagem de tipos (`tsc --noEmit`)

## Estrutura do Projeto

```
app/            # rotas (App Router), agrupadas por (grupo)/
actions/        # Server Actions (mutações)
components/     # componentes de feature
components/ui/  # primitivos reutilizáveis (shadcn)
lib/            # helpers e clients (supabase, stripe, etc.)
types/          # tipos globais e schemas Zod compartilhados
public/         # assets estáticos
```

Dentro de cada página/rota, o padrão recomendado (ver `.claude/rules/rules-global.md`) é organizar por camadas:

```
app/nome-da-rota/
├── page.tsx           # Server Component (entrada da rota)
├── _components/       # componentes específicos da página
├── _actions/          # Server Actions da página
└── _data-access/      # Data Access Layer (queries)
```

### Convenções principais

- Server Components por padrão — `'use client'` só quando necessário (hooks, eventos, browser APIs).
- Mutações de dados via Server Actions em `actions/` (ou `_actions/` por rota); nunca chamar o banco diretamente em Client Components.
- Validação de dados sempre com Zod, tanto em formulários (React Hook Form) quanto nas Server Actions.
- Sem `any` explícito — usar `unknown` + type guard.
- Tailwind only — sem CSS inline ou styled-components.
- Nomes de arquivo em kebab-case; componentes em PascalCase.

## Variáveis de Ambiente

- `NEXT_PUBLIC_*` — apenas valores seguros para expor no client.
- Segredos (DB, API keys) — usados apenas em Server Actions ou Route Handlers.
- Veja `.env.example` para a lista de variáveis esperadas.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Learn Next.js](https://nextjs.org/learn)
- [Claude Code Documentation](https://docs.claude.com/claude-code)
