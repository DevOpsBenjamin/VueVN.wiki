# 🏗️ Project Structure

VueVN uses a **project-based architecture** that separates the engine from individual visual novel projects, enabling multiple projects and complete customization.

## 📁 Core Architecture

```
VueVN/
├── src/                    # Engine source code
│   ├── engine/            # Core VN engine 
│   ├── editor/            # Development tools
│   ├── generate/          # Auto-generated files (do not edit)
│   └── main.ts            # Application entry point
├── projects/              # Individual VN projects
│   ├── sample/           # Demo project
│   └── my-novel/         # Your projects
├── scripts/               # Build and generation scripts
├── wiki/                  # Documentation (git submodule)
└── dist/                  # Production builds
```

## 🎮 Engine Structure

### Core Engine (`src/engine/`)

```
src/engine/
├── runtime/               # Core engine logic
│   ├── Engine.ts         # Main engine orchestrator
│   ├── Managers/         # Specialized managers
│   │   ├── HistoryManager.ts      # Go back/forward navigation
│   │   ├── ActionExecutor.ts      # Action playback system
│   │   ├── EventManager.ts        # Event loading and management
│   │   ├── NavigationManager.ts   # UI navigation coordination
│   │   └── InputManager.ts        # User input handling
│   ├── SimulateRunner.ts # Event simulation for dual-phase
│   └── EngineSave.ts     # Save/load system
├── app/                   # Vue application components
│   ├── Engine.vue        # Main engine wrapper
│   ├── Game.vue          # Game display component
│   ├── Loading.vue       # Loading screen
│   └── Main.vue          # Application root
├── core/                  # UI components (z-index layered)
│   ├── Background.vue    # Background images (z:0)
│   ├── Drawing.vue       # Character sprites (z:20)
│   ├── Foreground.vue    # Foreground CGs (z:30)
│   ├── Dialogue.vue      # Text display (z:40)
│   └── Choice.vue        # Choice selection (z:50)
├── menu/                  # Menu system
│   ├── MainMenu.vue      # Main game menu
│   ├── SaveLoadMenu.vue  # Save/load interface
│   └── ActionOverlay.vue # Action buttons
├── types/                 # TypeScript interfaces
│   ├── engine/           # Engine-specific types
│   └── stores/           # State management interfaces
├── stores/                # Pinia state management
│   ├── engineState.ts    # Engine state (UI, navigation)
│   └── baseGameState.ts  # Base game state structure
└── enums/                 # TypeScript enums
    ├── EngineStateEnum.ts
    └── VNActionEnum.ts
```

### Generated Files (`src/generate/`)

**⚠️ Do not edit these files directly - they are auto-generated**

```
src/generate/
├── runtime.ts            # All engine/project runtime exports
├── types.ts              # Merged TypeScript interfaces  
├── events.ts             # Auto-indexed events by location
├── components.ts         # Vue component registrations
├── stores.ts             # State management exports
├── actions.ts            # Custom action exports
├── enums.ts              # Consolidated enums
├── locations.ts          # Location definitions
├── npcs.ts               # Character exports
└── minigames.ts          # Custom logic components
```

## 🎯 Project Structure

Each project in `projects/` is completely isolated:

### Complete Project Layout

```
projects/my-visual-novel/
├── config.json           # Project configuration
├── events/               # Event files organized by location
│   ├── start/
│   │   └── intro.ts     # Starting event
│   ├── bedroom/
│   │   ├── morning/
│   │   │   └── wake_up.ts
│   │   ├── choice-event.ts
│   │   └── timing-event.ts
│   └── school/
│       ├── entrance.ts
│       └── classroom.ts
├── assets/               # Project-specific media
│   ├── images/
│   │   ├── background/
│   │   │   ├── bedroom_day.png
│   │   │   └── school_exterior.png
│   │   ├── characters/
│   │   │   ├── alice_happy.png
│   │   │   └── bob_surprised.png
│   │   └── cg/
│   │       └── ending_scene.png
│   ├── sounds/
│   │   ├── music/
│   │   │   └── main_theme.mp3
│   │   └── effects/
│   │       └── door_open.wav
│   └── videos/
│       └── intro_cutscene.mp4
├── components/           # Custom Vue components
│   ├── TimingGame.vue   # Custom minigames
│   ├── CustomDialogue.vue
│   └── SpecialEffect.vue
├── stores/               # Custom state management
│   └── gameState.ts     # Project-specific game state
├── types/                # TypeScript interfaces
│   ├── stores/
│   │   ├── GameState.ts
│   │   └── Player.ts
│   └── npcs/
│       ├── Alice_NPC.ts
│       └── Bob_NPC.ts
├── locations/            # Location definitions
│   ├── bedroom.ts
│   ├── school.ts
│   └── park.ts
├── npcs/                 # Character definitions
│   ├── alice.ts
│   └── bob.ts
├── minigames/            # Custom logic implementations
│   └── TimingGameLogic.ts
└── runtime/              # Custom engine overrides (optional)
    ├── HistoryManager.ts # Custom history implementation
    └── CustomComponent.vue
```

### Configuration File

```json
// projects/my-visual-novel/config.json
{
  "name": "My Visual Novel",
  "version": "1.0.0",
  "description": "An amazing visual novel adventure",
  "author": "Your Name",
  "startEvent": "intro",
  "settings": {
    "autoSaveInterval": 30000,
    "maxHistoryEntries": 50,
    "textSpeed": "normal",
    "enableVoices": true
  },
  "features": {
    "saveSystem": true,
    "historyNavigation": true,
    "customMinigames": true,
    "voiceActing": false
  }
}
```

## 🔄 Generated Import System

VueVN uses a **generated import system** for extensibility:

### How It Works

1. **Build System Scan**: Scans both engine and project files
2. **Priority Resolution**: Project files override engine files
3. **Index Generation**: Creates consolidated export files
4. **Type Merging**: Combines TypeScript interfaces

### Example Generated Runtime

```typescript
// src/generate/runtime.ts (auto-generated)

// Engine components (can be overridden by projects)
export { default as Engine } from '../engine/runtime/Engine';
export { default as HistoryManager } from '../engine/runtime/Managers/HistoryManager';
export { default as ActionExecutor } from '../engine/runtime/Managers/ActionExecutor';

// Project overrides (if they exist)
export { default as CustomHistoryManager } from '../../projects/my-novel/runtime/HistoryManager';
export { default as TimingGame } from '../../projects/my-novel/components/TimingGame.vue';

// Auto-detected events
export { default as intro } from '../../projects/my-novel/events/start/intro';
export { default as wake_up } from '../../projects/my-novel/events/bedroom/morning/wake_up';
```

### Engine Import Rules

**✅ Correct (Extensible):**
```typescript
// Engine files must use generated imports
import { HistoryManager, ActionExecutor } from '@/generate/runtime';
import type { EngineState, GameState } from '@/generate/types';
```

**❌ Wrong (Not Extensible):**
```typescript
// This prevents project customization
import HistoryManager from './Managers/HistoryManager';
import type { EngineState } from '../types/EngineState';
```

## 🔧 Plugin System Integration

### Override Any Engine Component

```typescript
// projects/my-novel/runtime/HistoryManager.ts
// This automatically replaces the engine's HistoryManager
export default class CustomHistoryManager {
  // Your custom implementation
  // Must maintain same interface as original
}
```

### Custom UI Components

```vue
<!-- projects/my-novel/core/Dialogue.vue -->
<!-- This replaces the engine's dialogue component -->
<template>
  <div class="custom-dialogue">
    <!-- Your custom dialogue implementation -->
  </div>
</template>
```

### Extended Type Definitions

```typescript
// projects/my-novel/types/stores/GameState.ts
import type { BaseGameState } from '@/engine/types/stores/GameState';

export interface GameState extends BaseGameState {
  // Add your custom properties
  relationships: Record<string, number>;
  achievements: string[];
  customFlags: {
    metSecretCharacter: boolean;
    unlockedSpecialEnding: boolean;
  };
}
```

## 📊 Build System Flow

```mermaid
graph TD
    A[Project Files] --> B[Generate Scripts]
    C[Engine Files] --> B
    B --> D[Runtime Exports]
    B --> E[Type Definitions]
    B --> F[Event Indexes]
    D --> G[TypeScript Compilation]
    E --> G
    F --> G
    G --> H[Vite Build]
    H --> I[Production Bundle]
```

### Generation Process

1. **Scan Phase**: Find all files in engine and current project
2. **Resolution Phase**: Project files override engine files
3. **Generation Phase**: Create consolidated export files
4. **Compilation Phase**: TypeScript validates everything
5. **Build Phase**: Vite bundles for production

## 🎯 Development Workflow

### Adding New Content

**📝 Events**: Create `.ts` files in `events/location/` - auto-detected  
**🎨 Assets**: Add to `assets/` - served automatically  
**🧩 Components**: Create `.vue` files in `components/` - auto-registered  
**📊 State**: Extend interfaces in `types/stores/` - auto-merged  
**🎮 Minigames**: Add to `minigames/` and register in components  

### File Organization Best Practices

- **Events by Location**: Group related events in location folders
- **Asset Categories**: Separate images, sounds, videos clearly  
- **Component Purpose**: Name components by function, not appearance
- **Type Definitions**: Keep interfaces close to their usage
- **Consistent Naming**: Use kebab-case for files, PascalCase for components

---

**Next**: Learn how to create interactive content with [Event Format](Event-Format).
