# Manutenção e Retrofit — Aplicando o Framework em Projetos Já Iniciados

Versão 1.0 · Junho 2026

## Por que isso é um documento separado

Os documentos `00-05` assumem projeto novo, começando do zero. Mas a realidade é que existem sites e SaaS em andamento que nasceram com outro critério — antes deste framework existir, ou inspirados livremente em alguma referência sem metodologia por trás. Forçar esses projetos a recomeçar do zero custa caro e na maioria dos casos não é necessário. O que falta não é reconstrução — é um processo de auditoria que diz exatamente onde o projeto diverge do padrão e o que vale a pena corrigir, nessa ordem.

Este documento cobre duas situações que são, no fundo, a mesma operação aplicada a alvos diferentes:

1. **Auditoria do seu próprio projeto em andamento** — descobrir onde ele diverge do framework e decidir o que corrigir.
2. **Auditoria de uma referência externa** — quando alguém (cliente ou você mesmo) quer usar outro site/produto como inspiração, descobrir o que dali vale adotar e o que é só estética que não serve ao seu objetivo.

---

## 1. Triagem inicial — três perguntas antes de tocar em qualquer coisa

**1. Esse projeto já está em produção recebendo tráfego ou dado real, ou ainda está em desenvolvimento?**
- Em produção → a auditoria de segurança (documento `01`) vem primeiro, sem exceção. Estrutura e polish esperam.
- Em desenvolvimento, sem usuário real ainda → você tem liberdade pra reestruturar com mais profundidade antes do lançamento, sem o risco de quebrar algo que já está em uso.

**2. Esse projeto vai continuar sendo evoluído, ou é "manter vivo até o contrato acabar"?**
- Vai evoluir → vale investir em alinhar estrutura de pastas e criar o `CLAUDE.md` retroativo (seção 3 abaixo) — isso paga de volta em toda manutenção futura.
- Vida curta / vai ser descontinuado em breve → foque só nos itens de risco real (segurança), não vale o esforço de reestruturar pasta de um projeto que vai sumir.

**3. A categoria do projeto (institucional / landing / SaaS) ainda é a mesma que era no início?**
- Projetos crescem fora do escopo original com frequência — um institucional que "ganhou" login de cliente no meio do caminho, por exemplo. Se a categoria mudou, isso já é o gap mais importante da auditoria, porque o resto do checklist depende de saber qual matriz de stack e qual checklist de segurança aplicar.

---

## 2. Processo de auditoria do próprio projeto (4 etapas)

### Etapa 1 — Levantamento do estado atual

Rode, sem corrigir nada ainda, só registrando:

- Checklist de segurança (`01`), item por item: PASS / FAIL / Não se aplica
- Stack atual comparado à matriz da categoria (`00`, seção 2) — anote toda divergência, mesmo que pareça inofensiva
- Estrutura de pastas atual comparada ao padrão (`00`, seção 3)
- Lighthouse (performance + acessibilidade) na versão que está rodando hoje

### Etapa 2 — Gap list

Compile tudo que falhou numa lista única, citando a origem de cada item (vem do checklist de segurança? da matriz de stack? da estrutura de pastas? do Definition of Done?). Não filtre ainda — o objetivo aqui é visibilidade total antes de decidir prioridade.

### Etapa 3 — Priorização por risco x esforço

| | Esforço baixo | Esforço alto |
|---|---|---|
| **Risco alto** | Corrigir agora, antes de qualquer outra coisa | Planejar uma janela dedicada — não é patch de sexta à tarde |
| **Risco baixo** | Corrigir quando sobrar tempo entre entregas | Avaliar se realmente vale o esforço, ou se é dívida aceitável |

Ordem de prioridade dentro de "risco alto": falha de segurança > funcionalidade quebrada para o usuário final > divergência estrutural/padronização > polish visual. Cor de botão errada nunca compete por atenção com RLS ausente numa tabela de SaaS.

### Etapa 4 — Execução incremental

- Corrija em lotes pequenos, um item ou um grupo relacionado por vez — nunca um PR gigante "alinhando tudo de uma vez".
- Re-rode o checklist relevante depois de cada lote, não confie de memória que ficou corrigido.
- Documente cada decisão tomada (seção 3 abaixo) — inclusive as que você decidiu **não** corrigir, e por quê.

---

## 3. Criando o `CLAUDE.md` retroativo

Mesmo um projeto que não nasceu com este framework se beneficia de ter um `CLAUDE.md` na raiz agora. A diferença em relação aos templates `02-04`: em vez de preencher um projeto do zero, você documenta o estado real, incluindo as divergências conscientes.

Adicione uma seção extra que os templates de projeto novo não têm:

```markdown
## Histórico e divergências do padrão

Este projeto começou antes da adoção deste framework. Divergências conhecidas:

- [Ex: usa Prisma em vez de Drizzle — migração não planejada por baixo risco/alto esforço]
- [Ex: estrutura de pastas não segue route groups (auth)/(app) — corrigido em [data]]
- [Ex: sem RLS na tabela X — risco alto, correção agendada para [data/sprint]]
```

Isso evita que toda sessão nova do Claude Code (ou toda pessoa que pegar o projeto depois de você) refaça a mesma pergunta de "por que isso aqui é diferente do padrão".

---

## 4. Caso específico: projeto inspirado em referência de mercado

Quando alguém — cliente ou você mesmo — diz "quero algo no estilo do site X", isso não é um briefing fechado, é um ponto de partida que precisa ser decomposto. Copiar a estética de uma referência sem entender a função por trás de cada elemento é a causa mais comum de site bonito que não cumpre o objetivo que deveria cumprir.

### Processo de benchmarking estruturado (5 passos)

**Passo 1 — Capturar a referência seção por seção.** Print de cada bloco da página de referência, na ordem em que aparece.

**Passo 2 — Para cada seção, responda três perguntas:**
- Qual função essa seção cumpre? (não "como ela parece" — o que ela *faz*: orienta, converte, informa, gera confiança, qualifica o visitante)
- Essa função é relevante para o objetivo do *seu* projeto? Uma referência pode ser um SaaS técnico internacional enquanto seu projeto é um institucional B2B regional — a função pode simplesmente não se aplicar.
- O que dá para aprender da *execução* (hierarquia visual, espaçamento, ordem de informação, copy, microinteração) sem copiar a identidade visual específica daquela marca?

**Passo 3 — Separe em duas colunas:**
- Padrão de estrutura/UX que vale adotar (ex: ordem hero → prova social → FAQ → CTA)
- Estética específica daquela marca, que não deve ser replicada (paleta proprietária, tipografia exclusiva, ilustrações custom, tom de voz que não é o do seu cliente)

**Passo 4 — Rode a própria referência pelo checklist de qualidade.** "Renomado" não é sinônimo de bem executado tecnicamente. Rode Lighthouse na referência também — não é raro um site visualmente impecável estar lento ou com acessibilidade ruim. Não importe um problema junto com a inspiração.

**Passo 5 — Traduza os aprendizados para a seção 6 do PRD (documento `05`).** O formato já existe: para cada referência, "pontos fortes, pontos fracos, insight aplicável a este projeto" — isso transforma a inspiração solta em decisão de design documentada, em vez de "ficou parecido com o site X" sem critério.

### Armadilha a evitar: importar padrão que não serve ao público

Replicar a estética minimalista de um SaaS internacional de produto técnico (ex: dark mode extremo, tipografia ultra-condensada) num institucional de empresa regional tradicional pode comunicar exatamente o oposto do que o cliente precisa — em vez de modernidade, pode passar frieza ou falta de seriedade para o público dele. A pergunta de checagem em toda decisão de design herdada de referência: **essa escolha serve ao objetivo de comunicação/conversão deste projeto específico, ou só está bonita porque funcionou em outro contexto?**

---

## 5. Quando o retrofit não é suficiente — e vale reescrever

Patch incremental não é sempre a resposta certa. Considere reconstrução (não só do código, mas do modelo por trás) quando:

- O SaaS não tem isolamento de tenant nenhum no nível de banco (dado de clientes diferentes na mesma tabela, sem RLS e sem filtro algum na aplicação) — isso não se corrige com patch, é remodelagem de schema.
- O stack está tão fora do padrão que toda manutenção futura custa mais que recomeçar (ex: projeto sem TypeScript, sem nenhuma camada de validação, dependências abandonadas há anos sem atualização possível).
- A categoria do projeto mudou tanto desde o início (ex: institucional que virou SaaS completo) que a estrutura de pastas original não tem como acomodar o que o projeto é hoje sem reescrever a árvore inteira.

Nesses casos, trate como projeto novo: volte ao documento `05` (Prompt Mestre de PRD), rode a entrevista considerando o que já existe como contexto, e siga as fases do documento `00` do zero — mas reaproveitando todo conteúdo, copy e aprendizado de UX que já foi validado no projeto antigo.

---

## 6. Checklist resumido para abrir um retrofit

- [ ] Triagem feita (produção real? vida longa? categoria ainda é a mesma?)
- [ ] Auditoria de segurança (`01`) rodada e registrada
- [ ] Stack e estrutura comparados ao padrão (`00`, seções 2 e 3)
- [ ] Gap list compilada com origem de cada item
- [ ] Matriz de risco x esforço aplicada, ordem de prioridade definida
- [ ] `CLAUDE.md` retroativo criado ou atualizado, com seção de divergências
- [ ] Se houver referência de inspiração envolvida: benchmarking estruturado (seção 4) feito antes de qualquer mudança visual
- [ ] Decisão registrada: retrofit incremental ou reconstrução (seção 5)
