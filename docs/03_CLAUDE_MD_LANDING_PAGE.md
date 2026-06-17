# CLAUDE.md — [PREENCHER: Nome do Projeto]

> Este arquivo fica na raiz do repositório. O Claude Code lê ele automaticamente ao iniciar uma sessão neste projeto. Preencha os campos `[PREENCHER]` antes de começar a codar.

## Contexto do Projeto

- **Cliente:** [PREENCHER]
- **Tipo:** Landing Page
- **Domínio de produção:** [PREENCHER]
- **Objetivo de conversão:** [PREENCHER — ex: capturar lead via formulário, gerar agendamento, venda direta de produto único]
- **Público-alvo:** [PREENCHER]
- **Oferta/proposta de valor (1 frase):** [PREENCHER]

## Stack fixo (não alterar sem necessidade explícita)

- Next.js 15 (App Router) — página única, sem necessidade de múltiplas rotas salvo seção dedicada (ex: `/obrigado`)
- TypeScript strict mode
- Tailwind CSS
- Formulário de captação → Resend, e opcionalmente gravação em tabela `leads` simples (sem auth, sem multi-tenant)
- Analytics: [PREENCHER — Plausible / GA4] + UTM tracking se houver campanha paga
- Deploy: Coolify (VPS) ou Vercel

## Restrições

- Esta página tem **um único objetivo de conversão**. Cada seção existe para empurrar o visitante na direção desse objetivo — se uma seção não contribui pra isso, ela não entra.
- CTA principal repetido no mínimo 3 vezes ao longo da página (hero, meio, final).
- Formulário com o mínimo de campos possível — cada campo extra reduz taxa de conversão.
- Sem menu de navegação complexo distraindo do CTA (se houver nav, é âncora pra seções da própria página, não link de saída).
- Mobile é prioridade — a maior parte do tráfego de campanha entra por mobile.

## Estrutura de pastas

```
src/
├─ app/
│  ├─ layout.tsx
│  ├─ page.tsx
│  ├─ obrigado/page.tsx        (página pós-conversão, se aplicável)
│  └─ api/
│     └─ leads/route.ts         (recebe form, envia Resend + grava lead)
├─ components/
│  └─ sections/                  (Hero, ProvaSocial, Beneficios, FAQ, CTAFinal)
└─ lib/
   ├─ resend.ts
   └─ validations.ts
```

## Estrutura de copy esperada

1. **Hero** — headline + subheadline + CTA principal, sem rolar a página
2. **Dor/Problema** — nomear o problema que o público sente
3. **Solução/Benefícios** — como a oferta resolve, em blocos escaneáveis
4. **Prova social** — depoimento, logo de cliente, número de resultado
5. **FAQ** — objeções comuns respondidas antes que o visitante precise perguntar
6. **CTA final** — última chance, geralmente com gatilho de urgência/escassez se aplicável

## Design

- Paleta: [PREENCHER, ou padrão do framework]
- Tom visual: [PREENCHER — ex: urgente e direto / confiável e institucional / jovem e descontraído]

## Definição de pronto

- [ ] CTA testado de ponta a ponta (clique → formulário → confirmação → e-mail recebido)
- [ ] Pixel/tag de conversão disparando corretamente (testar no modo de visualização da plataforma de ads, se houver)
- [ ] Lighthouse Performance ≥ 85 (landing lenta mata conversão de tráfego pago)
- [ ] Testado em mobile real, não só DevTools
- [ ] Checklist de segurança (seção 1 e 7 do `01_SECURITY_CHECKLIST.md`) revisado

## Decisões específicas deste projeto

> Anote aqui qualquer desvio do padrão e o motivo.

- [PREENCHER conforme o projeto avança]
