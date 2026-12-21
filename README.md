# Sistema Gerenciador de Mesas (SGM v7.0)

Aplicação web *offline-first* para condução de sessões de RPG de mesa, reunindo battlemap 2D, controle de cenas/turnos, painel do mestre, bandeja de dados e fichas modulares orientadas pela DSL **SGM-SDL**.

## Funcionalidades Principais

- **Battlemap 2D (`src/canvas/`)**: Canvas HTML5 via Konva/React-Konva com zoom/pan, imagens de fundo, zonas geométricas, névoa de guerra (`FogLayer`), tokens com seleção em lote, marcadores SVG e desenho livre.
- **Ritmo de Sessão e Combate**: Controle de cena, round, turno, urgência e barra de iniciativa (`InitiativeBar`).
- **Painel do Mestre (`src/components/master-panel/`)**: Layout configurável em 3 colunas com Diário de Campanha, Cenas, Soundpad (YouTube/Spotify), Notas, Regras, Tabelas Roláveis, Roletas e Inventário/Handouts.
- **Fichas Modulares e SGM-SDL (`src/lib/sheet-dsl/`)**: Compilador local (`lexer`, `parser`, `analyzer` em DAG, `diceEngine`, autocomplete) para fichas reativas agnósticas de sistema com progressão por etapas (`@progression`, `@step`, `branch`).
- **Bandeja de Dados (`src/components/dice-tray/`)**: Rolagens animadas com áudio/háptica integradas às fórmulas das fichas.
- **Persistência Local (`src/lib/db.ts`)**: Auto-save com debounce em até 50 slots no IndexedDB (Dexie) e backup/importação completa em `.json`.

## Escopo e Decisões Atuais

- **Foco offline-first**: A prioridade atual é estabilidade local, baixa latência e fluxo direto do mestre (inspeção contextual nas sidebars e painel acoplado).
- **Camada multiplayer em desacoplamento**: O servidor auxiliar Express + Socket.io em `server/src/` (e artefatos de experimentos em `apps/` e `packages/`) existe no repositório, mas não é obrigatório para o fluxo principal.
- **Legado arquivado**: O protótipo monolítico v6 em HTML/CSS/JS puro está preservado em [legacy/README.md](./legacy/README.md) (`legacy/v6/`).

## Estrutura do Repositório

```text
Sistema-Gerenciador-de-Mesas--SGM-/
├── docs/          # Arquitetura (ARCHITECTURE.md) e roadmap (ROADMAP_FEATURES.md)
├── legacy/v6/     # Protótipo v6 arquivado (HTML/CSS/JS)
├── server/src/    # Servidor auxiliar Express + Socket.io (em desacoplamento)
└── src/
    ├── canvas/        # Camadas do battlemap 2D (Konva)
    ├── components/    # UI (layout, master-panel, modular-sheet, sidebar, dice-tray, modals, ui)
    ├── hooks/         # Hooks React customizados
    ├── lib/           # Persistência Dexie, compilador sheet-dsl, áudio de dados e integrações
    ├── store/         # 20 stores Zustand fatiadas por domínio
    └── types/         # Contratos TypeScript do domínio
```

Detalhes técnicos em [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) e planejamento futuro em [docs/ROADMAP_FEATURES.md](./docs/ROADMAP_FEATURES.md).

## Stack Principal

React 19, TypeScript 6, Vite 8, Konva / React-Konva, Zustand 5, Dexie 4 (IndexedDB), Tailwind CSS + shadcn/ui, Oxlint e Prettier. Versões exatas em [package.json](./package.json).

## Como Rodar Localmente

Requisitos: Node.js 18+ (recomendado 20+) e npm.

```bash
git clone https://github.com/Prd225/Sistema-Gerenciador-de-Mesas--SGM-.git
cd Sistema-Gerenciador-de-Mesas--SGM-
npm install
npm run dev:client
```

Aplicação disponível em `http://localhost:5173`. Para subir também o servidor auxiliar em `server/`, use `npm run dev`.

### Scripts (`package.json`)

| Comando | Ação |
| :--- | :--- |
| `npm run dev:client` | Sobe apenas o frontend Vite (modo recomendado). |
| `npm run dev` | Sobe frontend Vite e servidor auxiliar (`server/src/index.ts`). |
| `npm run dev:server` | Sobe apenas o servidor auxiliar. |
| `npm run dev:tunnel` | Sobe cliente, servidor auxiliar e túnel (`scripts/tunnel.js`). |
| `npm run build` | Valida tipos (`tsc -b`) e gera bundle em `dist/`. |
| `npm run preview` | Pré-visualiza o build de produção. |
| `npm run typecheck` | Executa `tsc -b --noEmit`. |
| `npm run lint` | Análise estática com Oxlint. |
| `npm run format` / `format:check` | Formata ou verifica formatação com Prettier. |
