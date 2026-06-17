# CLAUDE.md — [PREENCHER: Nome do Projeto]

> Este arquivo fica na raiz do repositório. O Claude Code lê ele automaticamente ao iniciar uma sessão neste projeto. Preencha os campos `[PREENCHER]` antes de começar a codar.

## Contexto do Projeto

- **Cliente:** [PREENCHER]
- **Tipo:** Site Institucional
- **Domínio de produção:** [PREENCHER, ex: cliente.com.br]
- **Objetivo do site:** [PREENCHER — ex: apresentar serviços, gerar credibilidade, captar contato]
- **Páginas previstas:** [PREENCHER — ex: Home, Sobre, Serviços, Contato]

## Stack fixo (não alterar sem necessidade explícita)

- Next.js 15 (App Router)
- TypeScript strict mode
- Tailwind CSS
- Conteúdo em MDX ou JSON estático — sem CMS, salvo decisão em contrário
- Formulário de contato → Resend (sem banco de dados)
- Deploy: Coolify (VPS) — domínio configurado via Cloudflare DNS

## Restrições

- Não criar banco de dados para este projeto. Se surgir necessidade de área logada ou dado dinâmico recorrente, isso muda a categoria do projeto — pare e avise antes de implementar.
- Não usar componentes custom quando existir equivalente no Tailwind puro ou shadcn/ui.
- Todo texto visível ao usuário em português, sem erro de português ou acentuação quebrada.
- Imagens sempre com `alt` descritivo.
- Performance é requisito, não opcional: nada de imagem não otimizada, nada de fonte carregando sem `display: swap`.

## Estrutura de pastas

```
src/
├─ app/
│  ├─ layout.tsx
│  ├─ page.tsx
│  ├─ sobre/page.tsx
│  ├─ servicos/page.tsx
│  ├─ contato/page.tsx
│  └─ api/contato/route.ts
├─ components/
│  ├─ sections/        (Hero, Sobre, Servicos, Contato, Footer)
│  └─ shared/           (Nav, Container, Button)
├─ lib/
│  ├─ resend.ts
│  └─ validations.ts
└─ content/              (textos em JSON/MDX, se aplicável)
```

## Design

- Paleta específica deste cliente: [PREENCHER — se não houver marca definida, usar o design system padrão do framework: `--accent: #CAFF33; --bg: #0C0C0E`]
- Tipografia: [PREENCHER, ou manter padrão Syne + DM Sans]
- Tom visual: [PREENCHER — ex: corporativo sério / moderno e leve / técnico]

## Definição de pronto (resumo — checklist completo no framework geral)

- [ ] Responsivo testado em mobile real
- [ ] Lighthouse Performance ≥ 85
- [ ] Meta tags e Open Graph configurados em todas as páginas
- [ ] Formulário de contato testado enviando e-mail real em produção
- [ ] Sem `console.log`, sem variável hardcoded que deveria estar em `.env`
- [ ] Checklist de segurança (seção 1 e 7 do `01_SECURITY_CHECKLIST.md`) revisado

## Decisões específicas deste projeto

> Anote aqui qualquer desvio do padrão e o motivo — isso evita que a próxima sessão (ou outra pessoa) refaça a mesma pergunta.

- [PREENCHER conforme o projeto avança]
