# Arquitetura Técnica — SGM v7.0

Referência da arquitetura atual do Sistema Gerenciador de Mesas: renderização em canvas, motor SGM-SDL, gerenciamento de estado, persistência local, estilização e camada auxiliar de sincronização.

## 1. Visão Geral

O SGM opera como uma SPA React + TypeScript + Vite (`src/`) com persistência *offline-first* em IndexedDB via Dexie (`src/lib/db.ts`). Um servidor auxiliar Node.js + Express + Socket.io vive em `server/src/` para sincronização multiplayer opcional, atualmente em desacoplamento do fluxo principal.

```mermaid
graph TD
    UI["Frontend SPA (src/)<br/>React 19 + Konva + Zustand"]
    DSL["Compilador SGM-SDL<br/>(src/lib/sheet-dsl/)"]
    DB[("IndexedDB / Dexie<br/>(50 slots + JSON)")]
    Server["Servidor Auxiliar (server/src/)<br/>Express + Socket.io (opcional)"]

    UI --> DSL
    UI -->|"Auto-save / Slots"| DB
    UI <==>|"WebSocket (opcional)"| Server
```

## 2. Battlemap 2D (`src/canvas/`)

Implementado com **React-Konva** sobre Canvas 2D. O componente `StageMap.tsx` controla viewport, zoom centrado no cursor, pan e seleção em área (`marquee`), convertendo coordenadas de tela para coordenadas do mundo via inversão da matriz do `Stage`:

```ts
const worldPos = stage.getAbsoluteTransform().copy().invert().point(pointer);
```

### Hierarquia de Camadas (`StageMap.tsx`)

O palco separa elementos estáticos, interativos e temporários em 4 camadas (`<Layer>`) para evitar re-renderizações desnecessárias durante eventos de ponteiro:

1. **Fundo e Grid**: `GridLayer` (padrão repetido via canvas offscreen com `listening={false}`) e `BackgroundLayer` (imagens de cenário editáveis no modo `edit-bg`).
2. **Entidades Interativas**: `ZoneLayer` (retângulos, elipses e polígonos com rótulos escalados pelo zoom), `TokenLayer` (arrasto individual e em lote; ameaças bloqueadas para papel `player`) e `MarkerLayer` (ícones SVG e pings táticos temporários).
3. **Névoa de Guerra**: `FogLayer` (`listening={false}`), gerenciada por `useFogStore`.
4. **Rascunho**: `DrawingLayer`, isolada para pré-visualização em tempo real durante criação de formas ou desenho livre.

## 3. Compilador de Fichas SGM-SDL (`src/lib/sheet-dsl/`)

Pipeline local no frontend que compila fichas declarativas em modelos reativos agnósticos de sistema:

- `lexer.ts` e `parser.ts`: tokenização e geração da AST (suporte a abas, páginas lógicas compartilhadas e blocos de progressão `@progression`, `@step`, `branch`).
- `analyzer.ts`: validação semântica e resolução de estatísticas derivadas via grafo acíclico dirigido (DAG).
- `diceEngine.ts`: avaliação de fórmulas integradas à `DiceTray`.
- `editorIntelligence.ts` e `presets.ts`: autocomplete, diagnósticos do editor (`src/components/modular-sheet/SheetDSLEditor.tsx`) e templates prontos.

## 4. Estado e Persistência (`src/store/` e `src/lib/`)

O estado é fatiado em **20 stores Zustand** especializadas por domínio:

- **Tabuleiro e Sessão**: `useCampaignStore`, `useZoneStore`, `useTokenStore`, `useFogStore`, `useTimerStore`, `useLoadingStore`.
- **Painel do Mestre**: `useMasterPanelStore` (layout de 3 colunas sem duplicação de módulos), `useScenesStore`, `useDiaryStore`, `useNotesStore`, `useRulesStore`, `useTablesStore`, `useRoulettesStore`, `useInventoryStore`, `useSoundpadStore`.
- **Fichas e Dados**: `useModularSheetStore`, `useDiceTrayStore`.
- **Multiplayer / Visão de Jogador**: `useMultiplayerStore`, `usePlayerAudioStore`, `usePlayerHandoutsStore`.

### Persistência Offline-First

`src/lib/db.ts` (Dexie) e `src/lib/saveHelpers.ts` gerenciam até **50 slots de campanha** no IndexedDB com auto-save por debounce, além de exportação/importação completa em `.json`.

## 5. Design System e Responsividade

- **Tokens (`src/index.css` e `tailwind.config.js`)**: variáveis semânticas compatíveis com shadcn/ui (`--background`, `--foreground`, `--card`, `--popover`, `--primary`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--input`, `--ring`, `--sidebar-*`) e tema escuro via classe `.dark`.
- **Primitivos**: componentes base em `src/components/ui/` sobre `@base-ui/react` + Tailwind.
- **Fichas Modulares**: theming dedicado em `src/components/modular-sheet/theme.ts` e classes `.sgm-sheet-card` / `.sgm-sheet-item` (`--sheet-card-bg`, `--sheet-item-bg`).
- **Entrada Híbrida**: `tailwind.config.js` define variantes customizadas `touch:` (`pointer: coarse`) e `mouse:` (`pointer: fine`) independentes da largura da tela.

## 6. Camada Multiplayer Auxiliar (`server/src/` — em desacoplamento)

Mantida como camada opcional, sem bloquear o uso local:

- **`server/src/roomManager.ts`**: estado volátil de salas em memória identificadas por código curto (`SGM-XXXX`), desalocadas quando vazias.
- **`server/src/handlers/socketHandlers.ts`** e **`server/src/playerView.ts`**: roteamento de eventos Socket.io e projeção filtrada para jogadores.
- **`src/store/useMultiplayerStore.ts`**: registra listeners no cliente e despacha atualizações recebidas via métodos `*FromRemote` nos stores locais, evitando loops de eco (ações locais atualizam o store e emitem via socket; ações `*FromRemote` apenas atualizam o store).
- **Pings Táticos**: `Alt + Clique` (ou botão do meio) converte a posição para coordenadas de mundo, envia `map:ping` e renderiza pulso temporário no `MarkerLayer`.
