# Checklist de Segurança — Uso Obrigatório Antes de Todo Deploy

Versão 1.0 · Junho 2026

Use este checklist antes de qualquer deploy que vá receber tráfego real ou dado real de cliente. Para sites institucionais e landing pages, a seção 1 já cobre o essencial. Para SaaS, todas as seções aplicam.

---

## 1. Básico — todo projeto, sem exceção

- [ ] Nenhuma chave de API, senha ou secret commitado no Git (rodar `git log -p | grep -i "api_key\|secret\|password"` no histórico inteiro antes do primeiro push público)
- [ ] `.env` e `.env.local` no `.gitignore` desde o primeiro commit
- [ ] HTTPS forçado (sem fallback para HTTP)
- [ ] Headers de segurança configurados: `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`
- [ ] Formulários com proteção contra spam (honeypot field ou rate limiting simples)
- [ ] Dependências sem vulnerabilidade crítica conhecida (`npm audit` ou `pnpm audit` limpo, ou vulnerabilidades aceitas conscientemente)
- [ ] Mensagens de erro genéricas para o usuário final (nunca expor stack trace ou caminho de arquivo em produção)

---

## 2. Autenticação (SaaS)

- [ ] Senhas nunca armazenadas em texto puro — Better Auth já cuida disso, mas confirme o hashing está ativo
- [ ] Sessão expira (não é eterna) e tem renovação controlada
- [ ] Reset de senha usa token de uso único com expiração curta (≤ 1 hora)
- [ ] Rate limiting no endpoint de login (proteção contra brute force — ex: 5 tentativas / 15 min por IP)
- [ ] 2FA disponível pelo menos como opção, se o produto manipula dado financeiro
- [ ] Logout invalida a sessão no servidor, não só no cliente

## 3. Autorização e isolamento de dados (SaaS multi-tenant)

- [ ] RLS (Row Level Security) ativo em **toda** tabela que tem dado de usuário/tenant — não confiar só na lógica da aplicação
- [ ] Teste manual: logar como Tenant A, tentar acessar URL/recurso de Tenant B trocando o ID manualmente na URL — deve falhar
- [ ] Toda query no backend filtra por `tenant_id` ou `user_id`, mesmo com RLS ativo (defesa em profundidade)
- [ ] Roles (admin/membro) checados no servidor, não só escondidos na UI — escondido na UI não é proteção
- [ ] Nenhuma API route assume que o `id` recebido no body/params é confiável sem validar posse

## 4. Pagamentos (Stripe)

- [ ] Webhook valida a assinatura (`stripe-signature` header) antes de processar qualquer evento
- [ ] Webhook é idempotente — reprocessar o mesmo evento duas vezes não duplica efeito (ex: não dar acesso duplicado)
- [ ] Nunca confiar em dado de preço/plano vindo do cliente (frontend) — sempre validar contra o que está configurado no Stripe
- [ ] Customer Portal do Stripe usado para gestão de assinatura, em vez de lógica de cancelamento custom
- [ ] Chave secreta do Stripe (`sk_`) nunca exposta no client — só `pk_` pode estar no frontend

## 5. Banco de dados

- [ ] Migrations versionadas (Drizzle) — nunca alteração manual direta em produção
- [ ] Backup automático configurado antes do primeiro dado real de cliente
- [ ] Conexão ao banco usa SSL
- [ ] Nenhuma query concatenando string de usuário diretamente (usar ORM/prepared statements sempre — proteção contra SQL injection)

## 6. Infraestrutura (Coolify / VPS)

- [ ] Variáveis de ambiente de produção configuradas no Coolify, nunca em arquivo commitado
- [ ] SSH com chave, não senha
- [ ] Firewall liberando só as portas necessárias
- [ ] SSL renovando automaticamente (DNS-01 via Cloudflare, conforme seu setup já validado)
- [ ] Logs de aplicação acessíveis para investigação (não só "deu erro e não sei onde")

## 7. LGPD / dados pessoais (qualquer projeto que colete dado de pessoa física)

- [ ] Formulário de contato/captação tem aviso de finalidade do dado coletado
- [ ] Existe um e-mail/canal para solicitação de exclusão de dado
- [ ] Dado de lead não é compartilhado com terceiro sem necessidade explícita (ex: enviar pro CRM do próprio cliente é ok; vender lista não é)
- [ ] Cookies de analytics/tracking têm aviso visível, mesmo que minimalista

---

## Como aplicar isso no dia a dia

Não é para rodar manualmente item por item toda vez de forma burocrática. A forma prática:

1. Na fase 5 de qualquer projeto SaaS (ou na fase final de institucional/landing), abra este arquivo e vá riscando.
2. Os itens da seção 1 e 7 valem para **todo** projeto — risque mentalmente em 2 minutos.
3. As seções 2-6 só entram em jogo se o projeto tiver aquele componente (sem auth, pula seção 2 e 3).
4. Qualquer item não riscado por decisão consciente (ex: "não vamos ter 2FA nesta v1") deve estar anotado no `CLAUDE.md` do projeto como decisão tomada, não como esquecimento.
