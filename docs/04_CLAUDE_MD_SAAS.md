# CLAUDE.md — [PREENCHER: Nome do Projeto]

> Este arquivo fica na raiz do repositório. O Claude Code lê ele automaticamente ao iniciar uma sessão neste projeto. Preencha os campos `[PREENCHER]` antes de começar a codar.

## Contexto do Projeto

- **Nome do produto:** [PREENCHER]
- **Tipo:** SaaS — [PREENCHER: multi-tenant / single-tenant]
- **Domínio de produção:** [PREENCHER]
- **Problema que resolve (1-2 frases):** [PREENCHER]
- **Persona principal:** [PREENCHER]
- **Modelo de monetização:** [PREENCHER — ex: Free + Pro R$X/mês, ou outro]

## Stack fixo (não alterar sem necessidade explícita)

- Next.js 15 (App Router)
- TypeScript strict mode
- Tailwind CSS + shadcn/ui
- Supabase (PostgreSQL + RLS)
- Better Auth (autenticação)
- Drizzle ORM
- Stripe (pagamento, se houver monetização nesta fase)
- Resend (e-mails transacionais)
- pnpm como gerenciador de pacotes
- Deploy: Coolify (VPS)

## Fase atual do projeto

> Atualize esta linha conforme o projeto avança pelas 5 fases. Isso evita que uma sessão nova do Claude Code tente pular etapa.

**Fase atual:** [PREENCHER: 1 - UI com dados fake / 2 - Auth real / 3 - Dados reais / 4 - Monetização / 5 - Segurança e deploy]

Regra: não implementar lógica de uma fase posterior enquanto a fase atual não estiver completa. Se a UI ainda usa dado fake (fase 1), não conectar Stripe (fase 4) ainda que pareça "rápido de fazer agora".

## Restrições obrigatórias (não negociáveis)

- **RLS ativo em toda tabela com dado de tenant/usuário.** Nenhuma tabela nova sem RLS.
- **Toda rota da área `(app)` protegida por middleware** checando sessão antes de renderizar.
- **Toda query no servidor filtra por `tenant_id`/`user_id` explicitamente**, mesmo com RLS ativo — defesa em profundidade, não confiar em uma única camada.
- **Webhook do Stripe sempre valida assinatura** antes de processar evento.
- **Migrations do Drizzle versionadas** — nunca alteração manual direta no banco de produção.
- **Roles/permissões checados no servidor**, nunca só escondidos na UI.

## Estrutura de pastas

```
src/
├─ app/
│  ├─ (marketing)/          (landing pública do produto, sem auth)
│  ├─ (auth)/                (login, signup, reset de senha)
│  ├─ (app)/                 (área logada — protegida por middleware)
│  │  ├─ dashboard/
│  │  ├─ [recurso-principal]/
│  │  └─ settings/
│  └─ api/
│     ├─ webhooks/stripe/route.ts
│     └─ [demais rotas]/
├─ components/
│  ├─ ui/                    (shadcn)
│  └─ [domínio]/
├─ lib/
│  ├─ auth.ts                (config Better Auth)
│  ├─ db/
│  │  ├─ schema.ts
│  │  └─ index.ts
│  ├─ stripe.ts
│  └─ resend.ts
└─ middleware.ts
```

## Modelo de dados (alto nível)

> Preencher conforme o schema evolui. Manter atualizado é mais importante que detalhado.

- **Tabelas principais:** [PREENCHER]
- **Relação de tenant:** [PREENCHER — ex: cada workspace tem `workspace_id`, usuário pertence a workspace via tabela `members`]
- **Roles existentes:** [PREENCHER — ex: admin, membro]

## Definição de pronto por fase

**Fase 1 — UI com dados fake:**
- [ ] Toda tela principal navegável com mock data
- [ ] Zero chamada a banco real, zero API key configurada

**Fase 2 — Auth real:**
- [ ] Login, signup e logout funcionando
- [ ] Rotas de `(app)` inacessíveis sem sessão válida (testado manualmente)

**Fase 3 — Dados reais:**
- [ ] CRUD da fase 1 ligado ao banco real
- [ ] RLS testado tentando acessar dado de outro usuário/tenant — deve falhar

**Fase 4 — Monetização:**
- [ ] Checkout completo de ponta a ponta em modo teste do Stripe
- [ ] Webhook ativando/desativando plano corretamente
- [ ] Customer Portal acessível para o usuário gerenciar a própria assinatura

**Fase 5 — Segurança e deploy:**
- [ ] Checklist completo do `01_SECURITY_CHECKLIST.md` revisado item a item
- [ ] Backup de banco configurado
- [ ] Domínio com SSL ativo, variáveis de produção configuradas no Coolify
- [ ] Monitoramento de erro ativo (logs acessíveis, não só console)

## Design

- Paleta: [PREENCHER, ou padrão do framework: `--accent: #CAFF33; --bg: #0C0C0E`]
- Tipografia: [PREENCHER, ou padrão Syne + DM Sans + IBM Plex Mono]

## Decisões específicas deste projeto

> Anote aqui qualquer desvio do padrão e o motivo — especialmente decisões de segurança conscientemente postergadas (ex: "2FA fica pra v2, decidido em [data]").

- [PREENCHER conforme o projeto avança]
