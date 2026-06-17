# Framework de Desenvolvimento — Sites Institucionais, Landing Pages e SaaS

Versão 1.0 · Junho 2026

## Por que este documento existe

Cada projeto novo hoje começa do zero: decisões de stack repetidas, estrutura de pastas inventada de novo, checklist de segurança que existe só na cabeça, qualidade que varia conforme o cansaço do dia. Isso custa tempo e, mais grave, custa consistência — o que o cliente recebe depende de qual semana o projeto foi feito.

Este framework resolve isso fixando o que **não deveria variar entre projetos**: metodologia, stack por categoria, estrutura de pastas, padrões de segurança e definição de "pronto". O que continua variando é o conteúdo, o design específico e as integrações de cada cliente — é aí que o trabalho de verdade acontece.

A base disso vem do ciclo que já está provado no material da PipeFlow CRM: **Planejar → Construir → Testar → Iterar**. Esse ciclo não muda entre um site institucional e um SaaS multi-tenant; o que muda é a profundidade de cada etapa.

---

## 1. Árvore de decisão: qual caminho seguir

Antes de abrir o editor, classifique o projeto. Isso determina stack, estrutura e tempo estimado.

```
O cliente precisa de login/área restrita para o usuário final?
│
├─ NÃO → Tem formulário de captação com 1 objetivo claro (conversão)?
│         │
│         ├─ SIM → LANDING PAGE
│         └─ NÃO → SITE INSTITUCIONAL
│
└─ SIM → Tem múltiplos clientes/empresas isolados entre si (multi-tenant)?
          │
          ├─ SIM → SAAS (multi-tenant)
          └─ NÃO → SAAS (single-tenant) ou APLICAÇÃO INTERNA
```

Regra prática: se em algum momento você descrever o projeto como "página(s) que apresentam algo", é institucional ou landing. Se você descrever como "sistema onde o usuário faz login e gerencia dados próprios", é SaaS — mesmo que pequeno.

---

## 2. Stack padronizado por categoria

Não usar Supabase + Auth + RLS num site institucional é tão importante quanto usar num SaaS. Stack supersizado em projeto simples é a principal causa de atraso e de superfície de ataque desnecessária.

| Camada | Site Institucional | Landing Page | SaaS |
|---|---|---|---|
| Framework | Next.js 15 (App Router) | Next.js 15 (App Router) | Next.js 15 (App Router) |
| Linguagem | TypeScript | TypeScript | TypeScript |
| Estilo | Tailwind CSS | Tailwind CSS | Tailwind CSS + shadcn/ui |
| Conteúdo | MDX ou JSON estático (sem CMS, salvo pedido explícito) | Hardcoded no componente | Banco de dados |
| Banco de dados | Não tem | Não tem (exceto leads → tabela simples) | Supabase (PostgreSQL + RLS) |
| Autenticação | Não tem | Não tem | Better Auth |
| ORM | — | — | Drizzle ORM |
| Formulários | Contato simples → Resend | Captação → Resend + tabela `leads` | Formulários internos da aplicação |
| Pagamento | Não tem | Não tem (salvo checkout direto) | Stripe |
| Gerenciador de pacotes | pnpm | pnpm | pnpm |
| Deploy | Coolify (VPS) ou Vercel | Coolify (VPS) ou Vercel | Coolify (VPS) — preferencial para controle de custo em multi-tenant |
| Analytics | Plausible ou GA4 | Plausible ou GA4 + pixel de conversão | PostHog (produto) |
| E-mail transacional | Resend | Resend | Resend |

Se um projeto institucional "ganhar" um requisito de SaaS no meio do caminho (ex.: cliente quer área de login depois), isso é replanejamento de categoria, não um patch — volte à árvore de decisão e migre a estrutura de pastas.

---

## 3. Estrutura de pastas padrão

### 3.1 Site Institucional / Landing Page

```
projeto/
├─ src/
│  ├─ app/
│  │  ├─ layout.tsx
│  │  ├─ page.tsx
│  │  ├─ (rotas adicionais para institucional: /sobre, /servicos, /contato)
│  │  └─ api/
│  │     └─ contato/route.ts        (envio via Resend)
│  ├─ components/
│  │  ├─ ui/                        (shadcn, se usado)
│  │  ├─ sections/                  (Hero, Features, CTA, Footer...)
│  │  └─ shared/
│  ├─ lib/
│  │  ├─ resend.ts
│  │  └─ validations.ts             (Zod schemas dos formulários)
│  └─ content/                      (MDX/JSON, se institucional)
├─ public/
├─ CLAUDE.md                        (briefing fixo do projeto — ver seção 6)
├─ .env.local
└─ package.json
```

### 3.2 SaaS

```
projeto/
├─ src/
│  ├─ app/
│  │  ├─ (marketing)/               (landing pública do produto)
│  │  ├─ (auth)/                    (login, signup, reset)
│  │  ├─ (app)/                     (área logada, protegida)
│  │  │  ├─ dashboard/
│  │  │  ├─ [recurso-principal]/    (ex: leads/, pipeline/)
│  │  │  └─ settings/
│  │  └─ api/
│  │     ├─ webhooks/stripe/route.ts
│  │     └─ [outras rotas]/
│  ├─ components/
│  │  ├─ ui/
│  │  └─ [domínio]/
│  ├─ lib/
│  │  ├─ auth.ts                    (Better Auth config)
│  │  ├─ db/
│  │  │  ├─ schema.ts                (Drizzle)
│  │  │  └─ index.ts
│  │  ├─ stripe.ts
│  │  └─ resend.ts
│  └─ middleware.ts                  (proteção de rotas)
├─ supabase/
│  └─ migrations/
├─ CLAUDE.md
├─ .env.local
└─ package.json
```

A regra de oro: **rotas protegidas isoladas por route group `(app)`** e middleware checando sessão antes de qualquer outra coisa. Isso fica padronizado em todo SaaS que você fizer.

---

## 4. Metodologia de execução por fases

Adaptação direta do que já está validado no currículo da PipeFlow CRM (módulos 1 a 5), ajustado pra cada categoria.

### 4.1 Site Institucional (4 fases · estimativa 1-2 semanas)

| Fase | O que acontece | Saída esperada |
|---|---|---|
| 1. Conteúdo e estrutura | Mapear páginas, copy de cada seção, hierarquia de informação | Wireframe + texto definido (mesmo que rascunho) |
| 2. Design responsivo | Aplicar design system, montar componentes, mobile-first | Site navegável em todos os breakpoints |
| 3. Performance e SEO | Meta tags, Open Graph, sitemap, lazy loading de imagens, Lighthouse > 90 | Auditoria de performance aprovada |
| 4. Deploy | Domínio, SSL, formulário de contato testado em produção | URL pública funcionando |

### 4.2 Landing Page (4 fases · estimativa 3-7 dias)

| Fase | O que acontece | Saída esperada |
|---|---|---|
| 1. Copy e oferta | Definir headline, dor, proposta de valor, CTA único | Copy aprovado pelo cliente |
| 2. Design de conversão | Hero forte, prova social, FAQ, CTA repetido | Página visualmente pronta |
| 3. Captação e integração | Formulário → Resend/CRM, pixel de conversão, UTM tracking | Lead de teste chegando no destino certo |
| 4. Deploy e analytics | Domínio, A/B test inicial (se aplicável), analytics validado | Métricas de conversão sendo coletadas |

### 4.3 SaaS (5 fases · estimativa 4-8 semanas, igual ao currículo)

Esta é a sequência mais importante de respeitar — pular fase aqui é onde os bugs de segurança nascem.

| Fase | O que acontece | Saída esperada |
|---|---|---|
| 1. UI com dados fake | Toda a interface construída com mock data. Zero banco, zero API key. | Produto navegável, sem nenhuma lógica real |
| 2. Auth real | Better Auth implementado, proteção de rotas, sessão | Login funcional, rotas protegidas testadas |
| 3. Dados reais | Schema no banco, RLS, CRUD ligado à UI da fase 1 | Dados persistindo, isolados por usuário/tenant |
| 4. Monetização | Stripe Checkout, webhook, planos, customer portal | Pagamento de teste completando o ciclo |
| 5. Segurança e deploy | Auditoria (seção 5), variáveis de ambiente, domínio, monitoramento | Produção rodando com checklist de segurança 100% |

Por que UI antes de backend: erro de design custa um prompt para corrigir. Erro de schema com dado real já gravado custa migração. Validar a experiência com dado fake é mais barato em todos os sentidos.

---

## 5. Checklist de qualidade (Definition of Done)

Um item só está "pronto" quando passa nesta lista — não quando "parece terminado".

**Todo projeto, qualquer categoria:**
- [ ] Responsivo testado em mobile real (não só DevTools)
- [ ] Lighthouse Performance ≥ 85, Accessibility ≥ 90
- [ ] Sem `console.log` esquecido em produção
- [ ] Variáveis sensíveis em `.env`, nunca hardcoded
- [ ] Favicon, meta tags, Open Graph configurados
- [ ] Formulários com validação client-side E server-side (Zod nos dois lados)
- [ ] Testado em pelo menos 2 navegadores diferentes
- [ ] Erros 404 e 500 com página customizada

**Adicional para SaaS:**
- [ ] Nenhuma rota da área logada acessível sem sessão válida
- [ ] RLS testado tentando acessar dado de outro tenant/usuário
- [ ] Webhook do Stripe validando assinatura (não confiar no payload puro)
- [ ] Rate limiting em rotas de API públicas
- [ ] Logs de erro chegando em algum lugar monitorável (não só console)
- [ ] Backup de banco configurado antes do primeiro cliente real

Use o checklist completo de segurança (documento `01_SECURITY_CHECKLIST.md`) antes de qualquer deploy de produção com dado real de cliente.

---

## 6. Como usar isso na prática com Claude Code

1. Ao iniciar um projeto novo, identifique a categoria pela árvore de decisão (seção 1).
2. Copie o template de `CLAUDE.md` correspondente (documentos `02`, `03` ou `04` deste pacote) para a raiz do repositório novo.
3. Preencha as seções marcadas com `[PREENCHER]` no template — nome do projeto, domínio, cliente, paleta específica se diferente do padrão.
4. Rode o scaffold inicial (`npx create-next-app`) seguindo a estrutura de pastas da seção 3.
5. Trabalhe seguindo as fases da seção 4, uma por vez — não pule fase mesmo sob pressão de prazo.
6. Antes do deploy final, rode o checklist da seção 5 e o checklist de segurança completo.
7. Ao final, anote no `CLAUDE.md` do projeto qualquer decisão divergente do padrão e por quê — isso vira histórico para manutenção futura.

O `CLAUDE.md` na raiz de cada repo funciona como a "constituição" daquele projeto especificamente: toda vez que você abrir uma sessão nova do Claude Code naquele repositório, ele lê o arquivo e já sabe stack, padrões e restrições sem você re-explicar.

---

## 7. Design system base (ponto de partida, não regra fixa)

Extraído do material já testado no currículo PipeFlow — serve como ponto de partida neutro para clientes sem identidade visual definida. Para clientes com marca própria, a paleta muda, mas a estrutura (variáveis CSS, hierarquia tipográfica) permanece.

```css
:root {
  --accent: #CAFF33;
  --bg: #0C0C0E;
  --surface: #141416;
  --surface-2: #1A1A1E;
  --border: #2A2A2E;
  --text: #E8E8E8;
  --text-sec: #8A8A8F;
  --text-muted: #555559;
}
```

Tipografia: `Syne` (600-800) para headings, `DM Sans` (400-600) para corpo, `IBM Plex Mono` para dados técnicos/código.

Esse conjunto de variáveis vai dentro de `globals.css` em todo projeto novo como ponto de partida — depois é customizado conforme a marca do cliente.

---

## 8. Documentos complementares deste pacote

- `01_SECURITY_CHECKLIST.md` — checklist de segurança detalhado, usar antes de todo deploy
- `02_CLAUDE_MD_SITE_INSTITUCIONAL.md` — copiar para a raiz de projetos institucionais
- `03_CLAUDE_MD_LANDING_PAGE.md` — copiar para a raiz de landing pages
- `04_CLAUDE_MD_SAAS.md` — copiar para a raiz de projetos SaaS

Este documento (`00`) não muda por projeto — é a referência fixa. Os documentos `02-04` mudam conforme o cliente; use-os como ponto de partida e ajuste o que for específico daquele projeto.
