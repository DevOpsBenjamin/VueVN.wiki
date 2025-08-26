# 🏗️ Project Structure

VueVN uses a **location-centric architecture** that organizes visual novel projects around locations, enabling complex sandbox games while maintaining developer simplicity and engine performance.

## 📁 Core Architecture

```
VueVN/
├── engine_src/             # Engine source code
│   ├── engine/            # Core VN engine 
│   ├── components/        # Vue UI components
│   ├── stores/            # Pinia state management
│   ├── types/             # TypeScript interfaces
│   └── main.ts            # Engine entry point
├── editor_src/            # Development editor
│   ├── components/        # Editor UI components
│   ├── stores/            # Editor state
│   └── main.ts            # Editor entry point
├── projects/              # Individual VN projects
│   ├── 0-template/        # Template for new projects
│   ├── 1-beginer-sample/  # Basic demo project
│   └── 2-advance-sample/  # Advanced features demo
├── generate/              # Auto-generated files (do not edit)
├── public/                # Static assets (copied from projects)
├── scripts/               # Build and generation scripts
├── wiki/                  # Documentation
└── dist/                  # Production builds
```

## 🎮 Engine Structure

### Dual HTML Structure
- **engine.html**: Main game runtime
- **editor.html**: Development editor interface

### Core Engine (`engine_src/`)

```
engine_src/
├── engine/                # Core engine logic
│   ├── Core/              # Core systems
│   │   ├── Engine.ts      # Main engine orchestrator
│   │   ├── ActionExecutor.ts    # Action playback system
│   │   ├── SimulateRunner.ts    # Event simulation for dual-phase
│   │   └── EngineSave.ts        # Save/load system
│   ├── Managers/          # Specialized managers
│   │   ├── HistoryManager.ts      # Go back/forward navigation
│   │   ├── EventManager.ts        # Event loading and management
│   │   ├── LocationManager.ts     # Location-specific resource loading
│   │   ├── NavigationManager.ts   # UI navigation coordination
│   │   └── InputManager.ts        # User input handling
├── components/            # Vue application components
│   ├── app/              # Main application
│   │   ├── Engine.vue    # Main engine wrapper
│   │   ├── Game.vue      # Game display component
│   │   ├── Loading.vue   # Loading screen
│   │   └── Main.vue      # Application root
│   ├── core/             # UI components (z-index layered)
│   │   ├── Background.vue    # Background images (z:0)
│   │   ├── Drawing.vue       # Character sprites (z:20)
│   │   ├── Foreground.vue    # Foreground CGs (z:30)
│   │   ├── Dialogue.vue      # Text display (z:40)
│   │   └── Choice.vue        # Choice selection (z:50)
│   └── menu/             # Menu system
│       ├── MainMenu.vue      # Main game menu
│       ├── SaveLoadMenu.vue  # Save/load interface
│       └── ActionOverlay.vue # Action buttons
├── types/                # TypeScript interfaces
│   ├── engine/           # Engine-specific types
│   ├── manager/          # Manager-specific types
│   └── stores/           # State management interfaces
├── stores/               # Pinia state management
│   ├── engineState.ts    # Engine state (UI, navigation)
│   └── gameState.ts      # Base game state structure
└── enums/                # TypeScript enums
    ├── EngineStateEnum.ts
    └── VNActionEnum.ts
```

### Generated Files (`generate/`)

**⚠️ Do not edit these files directly - they are auto-generated**

```
generate/
├── components.ts         # Vue component registrations
├── engine.ts            # All engine/project runtime exports
├── enums.ts             # Consolidated enums
├── project.ts           # Project data and configuration
├── stores.ts            # State management exports
├── types.ts             # Merged TypeScript interfaces
├── global/              # Global (non-location) resources
│   ├── actions.ts       # Global actions index
│   ├── events.ts        # Global events index
│   └── index.ts         # Global resources export
└── locations/           # Location-specific resources
    ├── bedroom/
    │   ├── actions.ts   # Bedroom actions index
    │   ├── events.ts    # Bedroom events index
    │   └── index.ts     # Bedroom resources export
    ├── city/
    └── [location]/
```

## 🎯 Project Structure (Location-Centric)

VueVN now uses a **location-centric architecture** that organizes all resources around game locations for better performance and development experience.

### Project Types

**0-template/**: Base template used by `npm run add-project`
**1-beginer-sample/**: Basic demo showing core functionality
**2-advance-sample/**: Advanced demo with custom components, minigames, and complex features

### Complete Location-Centric Layout

```
projects/1-beginer-sample/
├── config.json           # Project configuration
├── global/               # Non-location resources
│   ├── actions/         # System-wide actions
│   │   └── wait.ts     # Global wait action
│   ├── events/          # System events (intro, cutscenes)
│   │   └── intro.ts    # Game intro event
│   ├── images/          # Global UI assets
│   │   ├── intro/
│   │   │   └── hall.png
│   │   └── menu/
│   │       └── main.png
│   └── sounds/          # Global sound effects
├── locations/           # Location-specific resources
│   ├── bedroom/
│   │   ├── actions/     # Actions available in bedroom
│   │   │   └── try_sleep.ts
│   │   ├── events/      # Events that happen in bedroom
│   │   │   └── try_sleep.ts
│   │   ├── images/      # Bedroom-specific images
│   │   │   └── background/
│   │   │       ├── morning.png
│   │   │       └── night.png
│   │   ├── sounds/      # Bedroom-specific sounds
│   │   └── info.ts      # Location configuration
│   ├── city/
│   │   └── info.ts
│   ├── hallway/
│   └── mother_room/
└── plugins/             # Project-specific customizations
    ├── stores/
    │   └── gameState.ts # Custom game state
    └── types/
        └── stores/
            ├── GameState.ts
            └── NPC.ts
```

### Advanced Project Example (2-advance-sample)

```
projects/2-advance-sample/
├── config.json
├── global/              # System-wide resources
│   ├── assets/          # Renamed from 'images' for clarity
│   │   ├── images/
│   │   │   ├── background/
│   │   │   │   ├── bedroom/
│   │   │   │   │   ├── morning.png
│   │   │   │   │   └── night.png
│   │   │   │   └── intro/
│   │   │   │       └── hall.png
│   │   │   └── menu.png
│   │   └── sounds/
│   └── events/
│       └── intro.ts
├── locations/           # Rich location-specific content
│   ├── bedroom/
│   │   ├── actions/     # Multiple bedroom actions
│   │   │   └── try_sleep.ts
│   │   ├── events/      # Complex bedroom events
│   │   │   ├── choice-event.ts
│   │   │   ├── timing-event.ts
│   │   │   ├── try_sleep.ts
│   │   │   └── morning/
│   │   │       └── after-intro.ts
│   │   └── location.ts  # Location configuration
│   ├── city/
│   │   ├── actions/
│   │   │   ├── explore_shops.ts
│   │   │   └── using_atm.ts
│   │   ├── events/
│   │   │   ├── city-center.ts
│   │   │   ├── explore_shops.ts
│   │   │   └── use_atm.ts
│   │   └── location.ts
│   └── neighbor_entrance/
│       ├── actions/
│       │   └── knock_door.ts
│       ├── events/
│       │   ├── knock_door.ts
│       │   ├── late-visit.ts
│       │   └── knock_door/
│       │       ├── knock-door-main.ts
│       │       └── relation/
│       │           ├── friend.ts
│       │           ├── lover.ts
│       │           └── stranger.ts
│       └── location.ts
├── plugins/             # Advanced customizations
│   └── components/      # Custom UI components
│       ├── TimingGame.vue      # Custom minigame
│       └── menu/
│           ├── TopBarOverlay.vue    # Custom top bar
│           └── UserInfoPanel.vue    # Custom user info
├── runtime/             # Engine extensions
│   └── LocationLinker.ts
├── stores/              # Extended state management
│   ├── gameState.ts
│   └── NPC.ts
└── types/               # Advanced type definitions
    └── stores/
        ├── GameState.ts
        ├── GameStateActions.ts
        ├── GameStateStore.ts
        └── Player.ts
```

## 🔧 Location-Centric Benefits

### Automatic Resource Loading
- **Smart Loading**: Only load resources for current and adjacent locations
- **Performance**: Reduced memory usage for large games
- **Organization**: Clear separation of location-specific content
- **Scalability**: Support dozens of locations without performance loss

### Development Experience
- **Logical Organization**: Find all bedroom content in `locations/bedroom/`
- **Asset Management**: Images/sounds automatically linked to locations
- **Code Completion**: Generated indexes provide full IntelliSense
- **Hot Reloading**: Changes reflect immediately in development

### Build System Integration

```
Asset Copying Process:
projects/1-beginer-sample/global/images/ → public/global/images/
projects/1-beginer-sample/locations/bedroom/images/ → public/bedroom/images/
```

Assets are accessible at:
- `/global/images/intro/hall.png`
- `/bedroom/images/background/morning.png`
- `/city/sounds/traffic.mp3`

## 🔄 Generated Import System

The engine uses generated imports for complete extensibility:

### Engine Import Rules

**✅ Correct (Extensible):**
```typescript
// Engine files must use generated imports
import { Engine } from '@/generate/runtime';
import type { EngineState } from '@/generate/types';
```

**❌ Wrong (Not Extensible):**
```typescript
// This prevents project customization
import Engine from './Engine';
```

### Generated Location Resources

```typescript
// generate/locations/bedroom/index.ts (auto-generated)
export * as actions from './actions';
export * as events from './events';

export const locationData = {
  name: 'bedroom',
  displayName: 'Bedroom',
  actions: ['try_sleep'],
  events: ['try_sleep'],
  hasImages: true,
  hasSounds: true
};
```

## 📊 Build System Flow

```mermaid
graph TD
    A[Project Locations] --> B[Generate Scripts]
    C[Global Resources] --> B
    D[Engine Files] --> B
    B --> E[Location Indexes]
    B --> F[Resource Manifests]
    B --> G[Type Definitions]
    E --> H[Asset Copying]
    F --> H
    G --> I[TypeScript Compilation]
    H --> J[Vite Build]
    I --> J
    J --> K[Production Bundle]
```

### Generation Process

1. **Location Scan**: Find all locations and their resources
2. **Resource Indexing**: Create indexes for actions, events, assets
3. **Global Processing**: Handle system-wide resources
4. **Asset Copying**: Copy to public/ with correct paths
5. **Type Generation**: Create type-safe resource access
6. **Compilation**: TypeScript validates everything
7. **Build**: Vite bundles for production

## 🎯 Development Workflow

### Adding New Locations

```bash
# Create location structure
mkdir -p projects/my-novel/locations/kitchen/{actions,events,images,sounds}
echo "export const locationInfo = { name: 'kitchen' };" > projects/my-novel/locations/kitchen/info.ts

# Add images
cp kitchen_bg.png projects/my-novel/locations/kitchen/images/

# Add events
echo "export default async function kitchenIntro() { /* */ }" > projects/my-novel/locations/kitchen/events/intro.ts

# Build automatically detects and indexes everything
npm run dev my-novel
```

### File Organization Best Practices

- **Location Resources**: Keep everything location-specific in `locations/[name]/`
- **Global Resources**: Use `global/` for system-wide content (intro, menus, etc.)
- **Asset Organization**: Mirror code structure in image/sound folders
- **Consistent Naming**: Use kebab-case for files, PascalCase for components

---

**Next**: Learn how to create interactive content with [Event Format](Event-Format).