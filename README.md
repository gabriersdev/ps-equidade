# Programa Sabará — Equidade Racial (`ps-equidade`)

Portal web do **Programa Sabará — Equidade Racial**, desenvolvido com **Next.js (App Router)**, **React**, **TypeScript** e **Tailwind CSS v4**. A aplicação disponibiliza aos participantes o acesso organizado às aulas, calendário de atividades (com exportação em PDF), recursos educacionais e avisos da coordenação.

---

## Principais Funcionalidades

- **Listagem e detalhes de aulas (`/classes`, `/class/[slug]`):** ordenação padrão da aula mais recente para a mais antiga, reordenação via `searchParams` da URL (data ou título) e destaque dinâmico da próxima aula.
- **Calendário de atividades (`/calendar`):** visualização alternável em lista e grade mensal, navegação entre meses, tooltips informativos e exportação de agenda via `jsPDF` / `jspdf-autotable`.
- **Recursos educacionais (`/resources`):** diretório centralizado de materiais e links de apoio.
- **Avisos com validade e ocultamento persistente:** avisos centralizados em `resources/alerts-data.ts`, filtrados automaticamente pela data limite (`datetimeMaxShow`) e dispensáveis com persistência em `localStorage`.
- **Trilhas de navegação (breadcrumbs):** tradução automática de slugs de rota para português e formatação de slugs de data (`AAAAMMDD` → `DD/MM/AAAA`).
- **Área do aluno controlada por feature flag (`/student-page`, `POST /api/login`):** fluxo de autenticação via variável `CREDENTIALS` e cookies `httpOnly` (`auth` e `student_id`), atualmente desativado por padrão (`appConfigs.features.studentAreaEnabled: false` em `resources/resources.ts`).

---

## Stack Tecnológica

- **Framework:** Next.js 16 (App Router) + React 19
- **Linguagem:** TypeScript
- **Estilização:** Tailwind CSS v4 (`@tailwindcss/postcss`) + CSS customizado (`style/styles.css`)
- **Animações:** Framer Motion (respeitando `prefers-reduced-motion`)
- **Exportação e Datas:** `jspdf`, `jspdf-autotable`, `moment` (`pt-br`)
- **Qualidade e Testes:** ESLint 10, Cypress (testes E2E e auditoria visual), Husky, Commitlint e `semantic-release`

---

## Pré-requisitos

- **Node.js:** `^26.13` (conforme `engines.node` em `package.json`)
- **npm**

---

## Configuração e Execução Local

1. Instale as dependências (o hook `postinstall` aplica automaticamente o patch de compatibilidade do `eslint-plugin-react`):

   ```bash
   npm install
   ```

2. Caso ative a Área do Aluno (`studentAreaEnabled: true`), crie o arquivo `.env` a partir do modelo `.env.example`:

   ```bash
   cp .env.example .env
   ```

   Defina a variável `CREDENTIALS` no formato `firstname.lastname=birthdate=id`, separando múltiplos alunos por ponto e vírgula (`;`). Nunca versione credenciais reais no repositório.

3. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

   A aplicação ficará disponível em `http://localhost:3000`.

---

## Scripts Disponíveis

| Script | Descrição |
| :--- | :--- |
| `npm run dev` | Inicia o servidor de desenvolvimento do Next.js |
| `npm run build` | Gera o build de produção |
| `npm run start` | Inicia o servidor de produção após o build |
| `npm run lint` | Executa a verificação de lint com ESLint |
| `npm run cypress` | Executa a suíte E2E e de auditoria visual do Cypress (`cypress/e2e/ui-audit.cy.ts`) |
| `npm run test` | Script acionado pelo hook `pre-commit` do Husky |
| `npm run sync:version` | Sincroniza a versão do `package.json` com a branch `master` via `scripts/sync-version.mjs` |
| `npm run update` | Atualiza dependências e gera commit de atualização |
| `npm run upgrade:deps` | Verifica e atualiza interativamente versões de dependências com `npm-check-updates` |

---

## Estrutura do Projeto

```text
ps-equidade/
├── app/                # Rotas App Router (home, classes, class/[slug], calendar, resources, student-page, api/login)
├── components/         # Componentes de layout, calendário, cards, avisos, animações e login
├── cypress/            # Suíte E2E e auditoria visual em múltiplos viewports
├── docs/               # Documentação técnica e de governança do projeto
├── libs/               # Utilitários de calendário, exportação, animações e validação de login
├── public/             # Arquivos estáticos públicos
├── resources/          # Configurações globais, dicionário de UI e dados estáticos (aulas, eventos, avisos, recursos)
├── scripts/            # Scripts auxiliares de manutenção, build e sincronização de versão
└── style/              # Folha de estilo complementar
```

---

## Documentação

A documentação técnica detalhada está mantida em `docs/`:

- [Arquitetura](./docs/ARCHITECTURE.md)
- [Regras de Negócio](./docs/BUSINESS-RULES.md)
- [Diretrizes de Codificação](./docs/CODING-GUIDELINES.md)
- [Regras de Commit](./docs/COMMIT-RULES.md)
- [Versionamento Automático](./docs/AUTOMATIC-VERSIONING.md)
- [Changelog](./docs/CHANGELOG.md)
