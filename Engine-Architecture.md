# 🎮 Engine Architecture

VueVN's core innovation is its **dual-phase architecture** that provides natural TypeScript development with professional-grade runtime capabilities.

## 🔄 Dual-Phase System

### 📋 Simulation Phase
Events execute **without user interaction** to generate complete action sequences:

```typescript
// Your event code runs normally
await engine.showText('Hello world!', 'Narrator');
await engine.setBackground('/assets/bg.png');
const choice = await engine.showChoices([...]);

// Behind the scenes: SimulateRunner captures everything as VNActions
```

**Purpose**: Build complete history and enable perfect save/load at any point.

### ▶️ Playback Phase  
The generated actions replay with **real user interaction**:

```typescript
// ActionExecutor plays back each VNAction
// - Restores exact game/engine state
// - Waits for user input on showText/showChoices
// - Enables go back/forward navigation
```

**Purpose**: Provide interactive experience with full history navigation.

## 🏗️ Manager-Based Architecture

The engine delegates responsibilities to focused managers:

### Core Managers

**🧠 Engine.ts** - Main orchestrator
- Coordinates all managers
- Handles dual-phase execution
- Provides public API for components

**📜 HistoryManager** - Navigation system
- Text-by-text go back/forward
- 50-entry memory limit with cleanup
- Complete state snapshots for restoration

**⚡ ActionExecutor** - Action playback
- Executes VNActions with state restoration
- Handles custom logic integration
- Manages user input waiting

**🎯 EventManager** - Event system
- Loads and manages VNEvents by location
- Handles event caching and filtering
- Manages drawable vs immediate events

**⌨️ InputManager** - User interaction
- Keyboard shortcuts (arrows, escape)
- Click handling and navigation
- Input state management

**🧭 NavigationManager** - State coordination
- Menu open/close state
- UI navigation coordination
- Cross-manager state sync

**⏱️ WaitManager** - Input waiting
- Manages user input delays
- Handles navigation interrupts
- Debug mode timing controls

### Specialized Components

**🔧 SimulateRunner** - Simulation API
- Implements EngineAPI for event simulation
- Captures actions without side effects
- Provides natural development experience

**💾 EngineSave** - Save/load system
- Mid-event save capability
- Version compatibility handling
- State serialization/deserialization

## 🎪 Component Layer System

UI components use z-index stacking for proper visual layering:

| Component | Z-Index | Purpose |
|-----------|---------|---------|
| Background.vue | 0 | Main background image |
| LocationOverlay.vue | 10 | Location navigation |
| ActionOverlay.vue | 10 | Action buttons |
| Drawing.vue | 20 | Characters and sprites |
| Foreground.vue | 30 | Foreground CGs and effects |
| Dialogue.vue | 40 | Text display |
| Choice.vue | 50 | User choices |
| Custom.vue | 60 | Custom minigames |
| MainMenu.vue | 80 | Main menu |
| SaveLoadMenu.vue | 90 | Save/load interface |

## 🔄 Event Execution Flow

```mermaid
graph TD
    A[Event Started] --> B[Simulation Phase]
    B --> C[SimulateRunner executes event]
    C --> D[VNActions captured]
    D --> E[Playback Phase]
    E --> F[ActionExecutor plays actions]
    F --> G[User interaction]
    G --> H[State updates]
    H --> I{More Actions?}
    I -->|Yes| F
    I -->|No| J[Event Complete]
```

### Detailed Flow

1. **Event Initiation**: Engine receives jump to event ID
2. **Simulation**: SimulateRunner executes event with state copies
3. **Action Generation**: All engine calls captured as VNActions
4. **Playback Setup**: ActionExecutor receives action sequence
5. **Interactive Execution**: Each action plays with real user input
6. **State Management**: History tracks every state change
7. **Navigation Support**: Users can go back/forward at any time

## 💡 Key Architectural Benefits

**🎯 Natural Development**
- Write normal async/await TypeScript
- No complex state management required
- Standard programming patterns work naturally

**⏮️ Perfect History**
- Every text display is navigable
- Complete state restoration
- Ren'Py-like user experience

**💾 Flexible Saves**
- Save at any point during events
- Fast-forward replay using simulation
- Version-compatible save format

**🎲 Seamless Integration**
- Minigames work within normal event flow
- Custom logic exits through jumps
- No special patterns required

**🔧 Complete Extensibility**
- Override any engine component
- Plugin system through generated imports
- Project-specific customizations

## 🧩 Plugin System Integration

The architecture maintains extensibility through generated imports:

```typescript
// ✅ Engine files use generated imports
import { HistoryManager } from '@/generate/runtime';
import type { EngineState } from '@/generate/types';

// This allows projects to override:
// projects/my-novel/runtime/HistoryManager.ts - custom implementation
// projects/my-novel/types/EngineState.ts - extended interface
```

**Result**: Users can customize any aspect while maintaining compatibility.

---

**Next**: Learn the complete [Engine API](Engine-API) for event development.