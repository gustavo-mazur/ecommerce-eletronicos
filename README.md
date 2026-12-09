# E-commerce de Eletrônicos

> Loja virtual de eletrônicos com vitrine para o Cliente, painel do Administrador e fila do Operador Logístico. Projeto final da disciplina **Fundamentos de Desenvolvimento Web** (UTFPR, Santa Helena), em que o front-end foi construído por uma **orquestração multiagente com loop de verificação e curadoria humana de regras**.

[![CI](https://img.shields.io/github/actions/workflow/status/gustavo-mazur/ecommerce-eletronicos/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/gustavo-mazur/ecommerce-eletronicos/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black?style=flat-square)
![NestJS 12](https://img.shields.io/badge/NestJS-12-E0234E?style=flat-square)
![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-336791?style=flat-square)

Este é um **projeto de disciplina**, e tenho orgulho dele. Em 9 dias a dupla entregou 556 commits, 35 Pull Requests, uma API de 98 operações HTTP, três áreas de usuário completas e uma pasta de documentação que cobre do glossário ao relatório de go/no-go do processo de desenvolvimento. Não há deploy: o projeto roda localmente, e a prova de que funciona está nas capturas, nos testes e nos documentos abaixo.

**Apresentação** · [Slides](./docs/apresentacao/apresentacao-sistemas-web.html) · [Documentação completa](./docs/documentacao-completa.html) · [Fluxo do loop de agentes](./docs/piloto-loop/fluxo-do-loop.html) · [Protótipos](./docs/prototipos/index.html) · [Contrato OpenAPI](./packages/contrato/openapi.yaml)

![Home da loja Volt Eletrônicos no tema claro, com produto em destaque, busca e categorias](./docs/piloto-loop/testes-exploratorios/cliente/01-home-visitante.png)

---

## Apresentação do projeto

O material de apresentação foi feito para ser aberto no navegador. O GitHub mostra arquivos `.html` como código, então **baixe o repositório (ou o arquivo) e abra localmente**.

| Material | O que é | Arquivo |
| :--- | :--- | :--- |
| **Slides** | Apresentação em HTML, 3 partes: documentação e loop de agentes, front-end, back-end. Gerada por `build.mjs` a partir de `partes/`. | [`docs/apresentacao/apresentacao-sistemas-web.html`](./docs/apresentacao/apresentacao-sistemas-web.html) |
| **Roteiro** | Estrutura narrativa e fala dos apresentadores. | [`docs/apresentacao/roteiro-apresentacao.md`](./docs/apresentacao/roteiro-apresentacao.md) |
| **Documentação completa** | Portal único em HTML (6,4 MB) que reúne decisões, regras de negócio, casos de uso, modelo de dados, requisitos e ADRs. | [`docs/documentacao-completa.html`](./docs/documentacao-completa.html) |
| **Fluxo do loop** | Guia visual do dia a dia da orquestração multiagente do front-end. | [`docs/piloto-loop/fluxo-do-loop.html`](./docs/piloto-loop/fluxo-do-loop.html) |
| **Protótipos** | 13 páginas navegáveis das jornadas prioritárias, feitas antes da implementação. | [`docs/prototipos/index.html`](./docs/prototipos/index.html) |
| **Índice da documentação** | Ordem de leitura recomendada de todos os documentos em Markdown. | [`docs/README.md`](./docs/README.md) |

### Galeria

Capturas reais da aplicação em funcionamento, tiradas nos testes exploratórios por papel (72 PNGs em [`docs/piloto-loop/testes-exploratorios/`](./docs/piloto-loop/testes-exploratorios/)). A loja de exemplo se chama "Volt Eletrônicos" e é fictícia.

| | |
| :---: | :---: |
| ![Carrinho com Cupom FIX050 aplicado, barra de progresso de Frete grátis e cálculo de frete por CEP](./docs/piloto-loop/testes-exploratorios/cliente/06-carrinho-cupom-frete.png) | ![Tela de pagamento aprovado por PIX com resumo do Pedido e endereço de entrega](./docs/piloto-loop/testes-exploratorios/cliente/11-pagamento-pix-aprovado.png) |
| **Cliente:** Carrinho com Cupom e Frete grátis calculado por CEP | **Cliente:** Pagamento PIX aprovado e Resumo do Pedido |
| ![Painel do Administrador com receita, ticket médio, pedidos por status e alertas de estoque mínimo](./docs/piloto-loop/testes-exploratorios/admin/04-dashboard-populado.png) | ![Home no tema escuro com o mesmo produto em destaque](./docs/piloto-loop/testes-exploratorios/cliente/20-tema-escuro-home.png) |
| **Administrador:** Dashboard com indicadores e alertas de Estoque Mínimo | **Tema escuro:** mesma Home, tokens OKLCH com contraste medido |
| ![Diálogo de confirmação de expedição de um Pedido na área do Operador Logístico, com transportadora e código de rastreio](./docs/piloto-loop/testes-exploratorios/operador/08-expedicao-confirmacao-dialogo.png) | ![Home em viewport de celular, com busca, produto em destaque e benefícios empilhados](./docs/piloto-loop/testes-exploratorios/cliente/mobile-home-visitante.png) |
| **Operador:** Confirmação de expedição, com dados que não podem ser alterados depois | **Mobile (375 px):** a mesma Home em celular |

---

## Contexto e problema

- **O problema:** a disciplina pedia um sistema web completo, não uma tela isolada. Uma loja tem regras que se cruzam: estoque que não pode ficar negativo, pagamento que chega de forma assíncrona, Cupom que não incide sobre o Frete, pedido que só avança por transições válidas, três papéis com permissões diferentes.
- **A solução:** uma loja de eletrônicos com **três áreas** (Cliente, Administrador e Operador Logístico), contrato OpenAPI como fonte da verdade, front em Next.js que atua como BFF, API em NestJS com PostgreSQL 18 e gateway de pagamento simulado. O código é de dois desenvolvedores, com divisão clara (veja [Autoria e créditos](#autoria-e-créditos)).
- **O resultado:** o fluxo de ponta a ponta funciona e está documentado e testado. Cliente navega, busca, compara, monta Carrinho, paga por PIX, cartão ou boleto e acompanha o Pedido em tempo real. O Operador separa, expede e entrega. O Administrador gere catálogo, estoque, promoções, cupons, frete, ocorrências e contas internas.

### Funcionalidades

- **Cliente:** catálogo em dois níveis, busca facetada com filtros na URL, página de produto com promoção, parcelamento e cálculo de frete por CEP, comparação de 2 a 4 produtos, lista de desejos, Carrinho com Cupom, checkout com PIX, cartão e boleto, linha do tempo do Pedido por SSE, cancelamento com Estorno, avaliações, central de notificações, Privacidade e LGPD, tema claro e escuro.
- **Administrador:** dashboard, categorias, produtos com galeria, ajuste de estoque com movimentações, promoções, cupons, faixas de frete, pedidos, ocorrências, moderação de avaliações, contas internas.
- **Operador Logístico:** fila de pedidos em ordem FIFO com destaque para atrasados, separação, expedição com confirmação, entrega, ocorrências que bloqueiam o fluxo, e tratamento de conflito (`409`) quando dois operadores disputam o mesmo pedido.
- **Qualidade transversal:** Design System próprio ([`DESIGN.md`](./DESIGN.md)), erros no formato RFC 9457, `Idempotency-Key` nos POSTs críticos, sessão em cookie `HttpOnly` e auditoria de acessibilidade com axe em cada tela testada.

---

## Como o front-end foi construído: orquestração multiagente

O front-end (`apps/web`) foi construído pelo Gustavo com uma **orquestração multiagente com loop de verificação e curadoria humana de regras**. A ideia central: o agente nunca avalia o próprio trabalho. Quem decide se uma tarefa está pronta são ferramentas determinísticas, e quem decide o que vira regra permanente é uma pessoa.

**Como funciona:**

1. **Coordenador.** Um Claude Code fatia o trabalho em **micro-tarefas de até 250 linhas** e dispara os workers.
2. **Workers isolados.** Cada micro-tarefa roda em uma worktree própria, criada pelo Orca, com um worker no Antigravity (modelos Neon e Hydrogen). Duas tarefas nunca se pisam.
3. **`verify:tarefa` (leve, 3 a 5 voltas).** O worker repete `tsc`, `eslint`, `vitest` só nos testes relacionados e a conferência de LOC, até passar. Leva em torno de 12 segundos.
4. **`verify:main` (pesado, antes de integrar).** Lint e typecheck completos, testes unitários, `next build`, **E2E Playwright com axe sob Prism `--errors`** em desktop, mobile e Firefox, e **Lighthouse CI com orçamento de JavaScript**. Leva em torno de 3 minutos.
5. **Guardrails que o agente não consegue contornar.** Hooks e regras de ESLint impedem o agente de editar a API e o contrato, de usar `--update-snapshots` e de criar `.skip`, `.only` ou `.fixme`. Eles falham fechados (`exit 2`).
6. **Erros viram traços, e a curadoria é humana.** Cada falha relevante é registrada como "traço". O Gustavo lê os traços e decide o que se torna regra permanente: uma regra de ESLint, um hook, uma linha no `AGENTS.md`, um arquivo em `.claude/rules/` ou uma skill. O agente não escreve na própria memória.

### O self-improving loop como desenho do processo

O "self-improving loop" aqui é o **desenho do processo**: um ciclo em que cada erro encontrado melhora o ambiente das próximas tarefas. A melhoria não vem do modelo aprender sozinho. Vem de a **curadoria do Gustavo** transformar o erro em regra, preferindo sempre a camada mais forte (código e lint antes de prosa em `AGENTS.md`). As regras evoluem, e a próxima micro-tarefa já nasce com elas.

```mermaid
flowchart TD
    DONO["Gustavo: define escopo e marcos"] --> COORD["Coordenador (Claude Code)<br/>fatia em micro-tarefas de até 250 LOC"]
    COORD --> WT["Worktrees isoladas (Orca)<br/>um worker por tarefa"]
    WT --> W["Worker (Antigravity: Neon e Hydrogen)<br/>implementa a micro-tarefa"]
    W --> VT{"verify:tarefa<br/>tsc, eslint, vitest relacionado, LOC<br/>3 a 5 voltas"}
    VT -- "falhou" --> W
    VT -- "passou" --> INT["Coordenador revisa e integra"]
    INT --> VM{"verify:main<br/>build, E2E + axe sob Prism --errors<br/>desktop, mobile, Firefox, Lighthouse CI"}
    VM -- "falhou" --> W
    VM -- "passou" --> MAIN["Integra na branch do Marco"]

    GUARD["Hooks e ESLint<br/>bloqueiam API, contrato,<br/>--update-snapshots e .skip"] -.-> W

    VT -- "erros e falhas" --> TR["Traços"]
    VM -- "erros e falhas" --> TR
    TR --> CUR["Curadoria humana do Gustavo"]
    CUR --> REG["Regras: ESLint, hooks, AGENTS.md,<br/>.claude/rules, skills"]
    REG -.-> W
    REG -.-> GUARD
```

### O que o loop barrou

O relatório [`go-no-go-T20.md`](./docs/piloto-loop/go-no-go-T20.md) avalia o loop com números e dá o veredito **"Go com condições"**. Entre os problemas reais que o processo barrou:

- um **erro 503 mascarado** na camada BFF (`503 SERVICO_CEP_INDISPONIVEL` escondido atrás de um desvio genérico de status 5xx);
- uma **regressão de bundle** na Home, barrada pelo Lighthouse CI (189.324 B contra teto de 185.000 B), corrigida com carregamento sob demanda;
- uma **condição de corrida de `useTransition`** no React 19, em que o aviso de CEP aparecia com o campo ainda bloqueado;
- um defeito de **WCAG 2.5.3** (Label in Name): um link com texto visível "Ver pedido" e `aria-label` "Abrir Pedido #N", acusado pelo axe e corrigido antes de integrar.

### Números do projeto

| Medida | Valor |
| :--- | ---: |
| Commits em 9 dias | 556 |
| Pull Requests | 35 |
| Tarefas de front nos Marcos 2 a 4 | 98 |
| Testes unitários do front (Vitest) | 491 |
| Casos E2E (Playwright + axe) | 72 em 23 specs |
| Execuções E2E (3 projetos: desktop, mobile, Firefox) | 216 |
| Operações HTTP no contrato OpenAPI | 98 |
| ADRs / decisões de produto registradas | 11 / D-01 a D-71 |

Arquivos-chave do processo: [`fluxo-do-loop.html`](./docs/piloto-loop/fluxo-do-loop.html) · [`niveis-de-verificacao.md`](./docs/piloto-loop/niveis-de-verificacao.md) · [`go-no-go-T20.md`](./docs/piloto-loop/go-no-go-T20.md) · [`funil-curadoria.md`](./docs/piloto-loop/funil-curadoria.md) · [`scripts/front-loop/`](./scripts/front-loop/) · [`.claude/`](./.claude/) · [`apps/web/AGENTS.md`](./apps/web/AGENTS.md)

---

## Arquitetura

Monorepo pnpm com três pacotes. O navegador só fala com o Next.js; o Next.js (BFF) é o único cliente da API; o contrato OpenAPI é a fonte da verdade dos dois lados.

```mermaid
flowchart LR
    NAV["Navegador<br/>Cliente, Administrador, Operador"] -->|"cookie __Host- HttpOnly"| WEB
    subgraph MONO["Monorepo pnpm"]
        WEB["apps/web<br/>Next.js 16 (BFF)"]
        API["apps/api<br/>NestJS + TypeORM"]
        CTR["packages/contrato<br/>OpenAPI 3.1 + tipos gerados"]
    end
    WEB -->|"servidor a servidor<br/>Bearer JWT"| API
    API --> DB[("PostgreSQL 18<br/>papéis owner e app")]
    API -->|"SMTP"| MAIL["Mailpit (dev)"]
    API -->|"outbox -> SSE"| WEB
    CTR -.->|"tipos TypeScript"| WEB
    CTR -.->|"tipos TypeScript"| API
    CTR -.->|"Prism mock e proxy --errors"| WEB
```

Detalhes de projeto estão no [guia do front-end e BFF](./docs/frontend.md), nos [fluxos e máquinas de estado](./docs/fluxos/README.md), no [modelo de dados](./docs/modelo-de-dados.md) e nos [ADRs](./docs/adr/).

## Decisões técnicas e trade-offs

| Decisão | Escolha | Por quê, e o que custa |
| :--- | :--- | :--- |
| **Contrato** | OpenAPI 3.1 escrito primeiro, com tipos gerados ([ADR-0001](./docs/adr/0001-contrato-openapi-primeiro.md)) | Front e back trabalham em paralelo, e o TypeScript acusa divergência dos dois lados. O Prism `--errors` serve de oráculo. Custo: todo ajuste de API passa pelo contrato e por aprovação dupla. |
| **Front como BFF** | Next.js chama a API; o JWT fica em cookie `HttpOnly` ([ADR-0002](./docs/adr/0002-next-como-bff-com-cookie.md)) | O token não fica exposto a JavaScript no navegador e não há CORS. Custo: o front tem uma camada de servidor a mais para manter. |
| **Estoque** | Reservado na criação do Pedido, com `UPDATE ... WHERE estoque >= quantidade` ([ADR-0005](./docs/adr/0005-estoque-reservado-na-criacao-do-pedido.md)) | Evita vender a mesma unidade duas vezes enquanto um boleto está pendente. Custo: estoque "preso" em pedidos não pagos, liberado por cancelamento ou expiração. |
| **Pagamento** | Gateway simulado com webhook assinado (HMAC-SHA256) e outbox transacional ([ADR-0008](./docs/adr/0008-outbox-transacional-e-webhooks-de-pagamento.md)) | Comporta-se como um provedor real, com confirmação assíncrona e entrega idempotente. Custo: mais peças do que responder o pagamento na mesma chamada. |
| **Tempo real** | SSE repassado pelo Next ([ADR-0006](./docs/adr/0006-tempo-real-por-sse-repassado-pelo-next.md)) | Mais simples que WebSocket para notificações em um sentido. |
| **Banco** | PostgreSQL 18 com dois papéis (migrações e runtime), TypeORM com migrações escritas à mão ([ADR-0011](./docs/adr/0011-typeorm-com-migracoes-manuais.md)) | A API em runtime só tem DML. Regras como `CHECK (estoque >= 0)` ficam no banco, não no ORM. Custo: escrever migrações manualmente. |
| **Monorepo** | pnpm workspaces, sem Turborepo ([ADR-0004](./docs/adr/0004-monorepo-pnpm-com-pacote-de-contrato.md)) | Com dois desenvolvedores, o ganho de uma ferramenta de build não compensa a configuração. |
| **Micro-tarefas de até 250 LOC** | Coordenador fatia, workers executam em worktrees | PRs pequenos e revisáveis, sem escape para a API. Custo medido no piloto: mais tempo por tarefa (lead time mediano maior que o de trabalho sem loop), em troca de defeitos barrados antes de integrar. |
| **Dois níveis de verificação** | `verify:tarefa` leve na volta, `verify:main` pesado na integração | Feedback em segundos durante o trabalho e prova completa antes do merge. Custo: ~3 min por `verify:main`, dos quais ~1,5 min é o Lighthouse CI. |
| **Memória do agente** | Só a curadoria humana promove regras | Evita que o agente grave regras erradas sobre si mesmo. Custo: depende do tempo do Gustavo. |

---

## Como executar localmente

### Pré-requisitos

- Node.js 24 LTS (o `package.json` exige `>=20.19.0`; o CI usa 24)
- pnpm 10 (`corepack enable` fixa a versão do `packageManager`, `pnpm@10.19.0`)
- Docker com Compose v2 (PostgreSQL 18 e Mailpit)

### Passo a passo

```bash
git clone https://github.com/gustavo-mazur/ecommerce-eletronicos.git
cd ecommerce-eletronicos

pnpm install          # dependências, cria os .env ausentes a partir dos .env.example e gera os tipos do contrato
docker compose up -d  # PostgreSQL 18 (2 papéis) + Mailpit
pnpm dev              # aguarda o banco, aplica migrações e seed, inicia API e Web
```

| Serviço | Endereço |
| :--- | :--- |
| Loja (Web) | http://localhost:3000 |
| API | http://localhost:3001/v1 |
| Mailpit (e-mails de verificação e recuperação de senha) | http://localhost:8025 |

O seed cria um Administrador (`admin@loja-eletronicos.local`, com troca de senha obrigatória no primeiro acesso), um Operador Logístico (`operador@loja-eletronicos.local`) e dois Clientes verificados (`cliente.a@loja-eletronicos.local` e `cliente.b@loja-eletronicos.local`). As senhas de desenvolvimento estão no [guia de desenvolvimento](./docs/guia-desenvolvimento.md) e em `apps/api/.env.example`.

> **Aviso de segurança:** as credenciais em `apps/api/.env.example`, `apps/web/.env.example` e no seed (senhas das contas, `JWT_SECRET`, `WEBHOOK_HMAC_SECRET`, `BFF_PROXY_SHARED_SECRET` e `COOKIE_SECRET`) são **somente para desenvolvimento local**, com nomes que dizem `nao_usar_em_producao`. Nunca as reutilize fora do seu computador e gere segredos novos em qualquer ambiente que não seja local.

### Só o front-end, contra o mock do contrato

Sem subir a API, o front roda contra o Prism:

```bash
# terminal 1
pnpm contrato:mock    # Prism mock do openapi.yaml na porta 4010

# terminal 2: em apps/web/.env, aponte API_BASE_URL para http://localhost:4010
pnpm --filter web dev
```

### Variáveis de ambiente

Todas estão comentadas em [`apps/api/.env.example`](./apps/api/.env.example) e [`apps/web/.env.example`](./apps/web/.env.example). As principais:

| Variável | Onde | Para quê |
| :--- | :--- | :--- |
| `DATABASE_URL_MIGRATIONS` / `DATABASE_URL_API` | api | Papel dono (DDL, seed) e papel de runtime (só DML) |
| `JWT_SECRET`, `WEBHOOK_HMAC_SECRET` | api | Assinatura de tokens e de webhooks (≥ 256 bits) |
| `BFF_PROXY_SHARED_SECRET` | api e web | Segredo compartilhado entre BFF e API; precisa ser idêntico nos dois |
| `API_BASE_URL` | web | URL da API, usada só no servidor |
| `COOKIE_SECRET` | web | Assinatura do estado efêmero do BFF |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_TEMP_PASSWORD` | api | Primeiro Administrador do seed |

---

## Testes e qualidade

```bash
# Em todo o monorepo
pnpm lint
pnpm typecheck
pnpm test                          # Vitest (web) + Jest (api)

# Contrato
pnpm contrato:lint                 # Redocly, OpenAPI 3.1
pnpm contrato:verificar            # tipos gerados sem divergência

# API (PostgreSQL 18 no ar, migrações aplicadas)
# (defina AUTH_E2E_DATABASE=1, use Node 24.9+ e URLs de um banco de teste já migrado; veja apps/api/README.md)
pnpm --filter api test:e2e         # ponta a ponta contra banco real, validando o contrato
pnpm --filter api test:rate-limit

# Front-end: os dois níveis do loop
pnpm --filter web run verify:tarefa   # leve: tsc, eslint, vitest relacionado, LOC
pnpm --filter web run verify:main     # pesado: build, E2E + axe, Lighthouse CI
pnpm --filter web run test:e2e        # só o Playwright (mobile, desktop e Firefox)
```

O Playwright precisa dos navegadores instalados na máquina. Instale uma vez com `pnpm --filter web exec playwright install` (o download leva algum tempo). Os projetos de teste usam só Chromium e Firefox.

- **CI** ([`ci.yml`](./.github/workflows/ci.yml), escrito pelo Caio): `pnpm install --frozen-lockfile`, `pnpm audit --audit-level=high`, lint do contrato, conferência de tipos gerados, lint, typecheck, papéis e migrações em PostgreSQL 18, testes unitários, teste do limite global e testes ponta a ponta da API.
- **E2E do front** roda localmente via `verify:main`; ainda não está no CI (veja [Limitações](#limitações-conhecidas)).
- **Acessibilidade:** o axe roda dentro de cada spec E2E, em desktop e mobile. O objetivo do Design System é WCAG 2.2 AA.

---

## Limitações conhecidas

- **Sem deploy.** O projeto roda localmente. A prova visual está nas capturas e nos slides, e não em uma URL.
- **E2E do front fora do CI.** O workflow cobre contrato, lint, tipos, unitários e API contra PostgreSQL real. Playwright e Lighthouse rodam em `verify:main`, na máquina de quem integra.
- **WebKit (Safari) não é testado.** Os projetos Playwright são Chromium desktop, Chromium mobile e Firefox.
- **Testes visuais de regressão ainda sem baselines.** O projeto `holdout` existe, mas as imagens de referência em Docker Linux ainda não foram geradas.
- **Custo do loop não medido.** O consumo de tokens por tarefa e o tempo de revisão humana não foram cronometrados, por isso o veredito é "Go com condições".
- **Pagamento é simulado.** Não há gateway real. O PIX, o cartão e o boleto passam por um simulador que emite webhooks assinados.
- **Sem licença definida** no repositório por enquanto.

---

## Autoria e créditos

Projeto feito em dupla para a disciplina **Fundamentos de Desenvolvimento Web**, na **UTFPR, câmpus Santa Helena**.

- **[Caio Macedo](https://github.com/maiocacedo): back-end completo.** Toda a API (`apps/api`): NestJS, TypeORM, PostgreSQL 18, autenticação e sessão, estoque e pedidos com concorrência, gateway simulado, webhooks, outbox e SSE, seed e testes. Escreveu o **CI**. Também dirigiu agentes de IA no back-end, com um fluxo adaptado do que usei no front ([`docs/piloto-loop/orquestracao/backend/`](./docs/piloto-loop/orquestracao/backend/)). É meu parceiro de longa data de projetos, e esta entrega não existiria sem ele.
- **[Gustavo](https://github.com/gustavo-mazur): front-end e documentação.** Todo o `apps/web` (Next.js, BFF, telas, Design System, testes), a orquestração multiagente com loop de verificação, a curadoria das regras e toda a documentação em `docs/`, incluindo os slides.

As decisões de contrato e de infraestrutura passaram por aprovação dupla, conforme o [`CODEOWNERS`](./.github/CODEOWNERS).

## Licença

O repositório ainda não tem arquivo de licença. A escolha depende de acordo entre os dois autores.

## Estrutura do repositório

```
apps/web/            Front-end e BFF (Next.js 16 App Router, shadcn/ui sobre Base UI)
apps/api/            Back-end (NestJS + TypeORM + PostgreSQL 18)
packages/contrato/   Contrato da API (OpenAPI 3.1, @loja/contrato) e tipos gerados
infra/postgres/      Script de papéis do PostgreSQL e consulta de inspeção
scripts/front-loop/  Harness de verificação do loop do front-end
.claude/             Hooks, regras e skills do loop
docs/                Documentação, ADRs, protótipos, apresentação e material do loop
DESIGN.md            Design System (tokens, tipografia, movimento, componentes)
GLOSSARY.md          Glossário do domínio
```
