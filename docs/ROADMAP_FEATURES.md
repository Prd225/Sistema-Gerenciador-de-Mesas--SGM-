# Roadmap de Funcionalidades — SGM (v7.1+)

Especificação enxuta das 3 próximas funcionalidades planejadas sobre a arquitetura atual (`src/` + Dexie IndexedDB). Todos os itens abaixo estão **em planejamento** (nenhum módulo foi implementado ainda em `src/`).

---

## 1. Galeria de Cards de Personagens e Ameaças

**Objetivo:** Substituir a lista compacta de tokens no cabeçalho por uma galeria visual pesquisável com arraste direto para o battlemap.

### Escopo Funcional
- **Modos de visão**: grade padrão, grade compacta e tabela (`grid-standard`, `grid-compact`, `table`).
- **Busca e filtros**: nome/iniciais/habilidades, tipo (`player` vs `threat`), elemento, status no tabuleiro (no mapa vs reserva), favoritos e ordenação.
- **Ações rápidas**: abrir ficha (`TokenSheetModal`), ajustar vitais (PV/PE/SAN), duplicar ameaças em lote (`#2`, `#3`), enviar ao centro da visão ou recolher para reserva (`x: null, y: null`).
- **Drag-and-drop para `StageMap.tsx`**: `onDragStart` envia `token.id` em `text/plain` e payload JSON `{ type: 'sgm-token-card', tokenId }`, reutilizando a conversão de coordenadas de tela para mundo já existente no canvas.

### Módulos Previstos
- `src/types/cardGallery.ts`: tipos de filtros, modo de visão e payload de drag.
- `src/store/useCardGalleryStore.ts`: estado de abertura, filtros e seleção.
- `src/components/card-gallery/`: `CardGalleryModal.tsx` (atalho `C`), `CardGalleryToolbar.tsx`, `CardFilterDrawer.tsx`, `CardGrid.tsx`, `CardListView.tsx`, `CharacterCard.tsx`, `ThreatCard.tsx`, `CardQuickActionsMenu.tsx`.

---

## 2. Starter Pack (Assets e Presets Prontos)

**Objetivo:** Permitir testar ou iniciar uma sessão em menos de 10 segundos com campanha, fichas e mapa prontos.

### Conteúdo Base
- **4 heróis**: Guerreiro (vanguarda), Ladino (infiltração/crítico), Mago (controle/rituais), Clérigo (suporte/cura).
- **3 ameaças**: Goblin (lacaio/bando), Zumbi (padrão/morto-vivo), Dragão (chefe).
- **Mapa padrão ("Cripta dos Ecos Ancestrais")**: 2000x1500 px, grid de 50 px, 3 zonas pré-configuradas (Vestíbulo, Corredor dos Miasmas, Santuário), marcadores e posições iniciais de spawn.

### Serviço de Carga (`StarterPackService`)
```ts
interface StarterPackLoadOptions {
  targetSlot?: number;
  loadMode: 'new_slot' | 'overwrite_current' | 'append_content';
  selectedCharacterIds?: string[];
  selectedThreatIds?: string[];
  selectedMapIds?: string[];
  includeRulesAndNotes: boolean;
  autoPlaceOnBoard: boolean;
}
```
- `new_slot`: grava no primeiro slot livre (1-50) no Dexie sem alterar a campanha ativa.
- `overwrite_current`: hidrata os stores ativos e aciona auto-save.
- `append_content`: mescla apenas os itens selecionados na campanha atual.

### Módulos Previstos
- `src/types/starterPack.ts` e `src/data/starterPackPresets.ts`.
- `src/services/StarterPackService.ts`.
- `src/components/modals/LoadStarterPackModal.tsx` (acionável pelo menu Arquivo e no primeiro acesso com banco vazio).

---

## 3. Pipeline de OCR para Mapas de Batalha

**Objetivo:** Detectar números e rótulos de salas impressos em mapas importados para gerar automaticamente `Marker` e `Zone` após aprovação do mestre.

### Fluxo Técnico (Não-Bloqueante)
1. **Isolamento em Worker**: pré-processamento e OCR executam em Web Worker (`src/workers/map-ocr.worker.ts`) usando `OffscreenCanvas` + `tesseract.js` para não afetar o FPS do Konva.
2. **Pré-processamento**: escala de cinza, normalização de contraste, binarização adaptativa/Otsu, inversão opcional (mapas escuros) e upscaling 1.5x para dígitos pequenos.
3. **Extração Tesseract**: `PSM 11` (texto esparso) com whitelist alfanumérica (`0-9A-Za-z# -`), filtro de padrão de sala (`/^(\d{1,3}[A-Za-z]?|[A-Za-z]\d{1,2}|Sala\s*\d+|Room\s*\d+)$/i`) e descarte abaixo de 50% de confiança.
4. **Auto-Zoning**: gera `Marker` na coordenada detectada e delimita `Zone` via snap de grid, expansão por padding fixo ou detecção de paredes por flood-fill.
5. **Revisão Obrigatória (`MapOcrWizardModal.tsx`)**: exibe sobreposição visual das salas detectadas para o mestre desmarcar falsos positivos antes de gravar atomicamente em `useZoneStore`.

### Módulos Previstos
- `src/types/mapOcr.ts`.
- `src/workers/map-ocr.worker.ts` e `src/services/MapOcrService.ts`.
- `src/components/modals/MapOcrWizardModal.tsx`.
- Dependência nova a adicionar quando iniciar: `tesseract.js`.

---

## 4. Ordem Sugerida e Critérios de Aceite

### Sequência
1. **Starter Pack** (destrava onboarding e massa de teste para as demais features).
2. **Galeria de Cards** (melhora a gestão de tokens/fichas com os presets disponíveis).
3. **Pipeline de OCR** (maior complexidade de processamento e dependência externa).

### Critérios de Aceite
- **Canvas**: manter >= 50 FPS no Konva ao abrir a galeria ou executar OCR em background.
- **Galeria**: busca e filtragem em < 16 ms para até 150 tokens.
- **OCR**: processar imagem 1920x1080 em < 4 s com acerto >= 80% em rótulos de contraste padrão e liberação de `ObjectURL`s após o uso.
- **Persistência**: todo preset ou resultado aprovado persiste no Dexie/IndexedDB após reload e passa em `npm run typecheck`, `npm run lint` e `npm run build`.
