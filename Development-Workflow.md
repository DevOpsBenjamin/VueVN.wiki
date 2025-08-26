# ⚡ Development Workflow

VueVN provides a comprehensive development environment with **hot-reload**, **live editing**, and **automatic code generation** using the new **location-centric architecture**.

## 🚀 Quick Development Setup

```bash
# 1. Install dependencies
npm install

# 2. Create your project
npm run add-project my-visual-novel

# 3. Start development server
npm run dev my-visual-novel
```

The development server provides:
- 🔥 **Hot-reload** for instant code changes
- 🔄 **Auto-generation** of TypeScript files from project structure  
- ⚡ **Debug mode** with reduced delays for faster testing
- 📊 **Live file watching** for assets and events
- 🎨 **Asset management** with location-centric organization

## 🏗️ Location-Centric Project Development

### 1. Project Creation

```bash
npm run add-project fantasy-adventure
```

This creates a **location-centric project structure**:
```
projects/fantasy-adventure/
├── config.json           # Project configuration
├── global/               # Non-location resources
│   ├── actions/         # System-wide actions
│   │   └── wait.ts     # Global wait action
│   ├── events/          # System events (intro, cutscenes)
│   │   └── intro.ts    # Game intro event
│   ├── images/          # Global UI assets
│   │   ├── intro/
│   │   └── menu/
│   └── sounds/          # Global sound effects
├── locations/           # Location-specific resources
│   └── bedroom/
│       ├── actions/     # Actions available in bedroom
│       │   └── try_sleep.ts
│       ├── events/      # Events that happen in bedroom
│       │   └── try_sleep.ts
│       ├── images/      # Bedroom-specific images
│       │   └── background/
│       ├── sounds/      # Bedroom-specific sounds
│       └── info.ts      # Location configuration
└── plugins/             # Project-specific customizations
    ├── stores/
    └── types/
```

### 2. Development Server Architecture

VueVN uses a **unified development environment** with the editor containing a floating game window for testing:

```bash
npm run dev fantasy-adventure
```

**Available endpoint:**
- **http://localhost:5173** - Development editor (index.html) with integrated floating game window

**What the dev server does:**
- Sets `VUEVN_PROJECT=fantasy-adventure` environment variable
- Runs location-centric code generation with file watching
- Starts single Vite dev server with editor and integrated game window
- Copies assets to `public/` with location-based paths
- Enables debug mode for faster testing
- Shares Pinia state between editor and game for seamless development

**Console Output:**
```
🎮 Starting dev server for: fantasy-adventure
📦 Generating files for project: fantasy-adventure
🏗️  Generating locations and global for project: fantasy-adventure
📍 Found 1 locations: bedroom
🌍 Processing global location
🖨️  Copying assets for project: fantasy-adventure
✅ Copied global images to public/global/images
✅ Copied bedroom images to public/bedroom/images
[VITE] 🚀 Dev server running at http://localhost:5173
  - Editor with integrated floating game window for testing
[GEN] 👀 Watching for file changes...
```

### 3. Live Development Features

**🔥 Hot Module Replacement (HMR)**
- Vue components update instantly in both editor and floating game window
- CSS changes apply immediately with Tailwind CSS
- TypeScript compilation errors show in browser
- Shared Pinia state preservation during component updates

**📊 Location-Centric File Watching**
- New locations auto-detected and indexed
- Location events/actions auto-registered
- Asset changes trigger public/ directory updates
- Type generation on structure changes
- Component registration updates

**⚡ Debug Mode**
- `engine.wait()` reduced to 100ms
- Skip long animations during testing
- Fast-forward through text for rapid testing
- Console logging for engine actions

### 4. Location-Centric Code Generation

The build system automatically generates TypeScript files organized by locations:

**🔄 Generation Triggers:**
- New files added to global/, locations/
- Existing files modified or deleted
- Project structure changes
- Manual trigger: `tsx scripts/generate.cts`

**📝 Generated Files:**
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
    └── [location]/
```

## 🎮 Location-Centric Event Development

### Creating Location Events

```typescript
// projects/fantasy-adventure/locations/forest/events/encounter.ts
export default async function forestEncounter(engine, gameState) {
  // Background automatically resolves to /forest/images/background/day.png
  engine.setBackground('/forest/images/background/day.png');
  
  await engine.showText('You hear rustling in the bushes...');
  
  const choice = await engine.showChoices([
    { text: 'Investigate', id: 'investigate' },
    { text: 'Walk away', id: 'ignore' }
  ]);
  
  if (choice.id === 'investigate') {
    gameState.player.courage += 1;
    await engine.jump('forest_monster');
  } else {
    await engine.jump('forest_path');
  }
}
```

### Creating Global Events

```typescript
// projects/fantasy-adventure/global/events/intro.ts
export default async function intro(engine, gameState) {
  // Global assets from /global/images/
  engine.setBackground('/global/images/intro/hall.png');
  
  await engine.showText('Welcome to Fantasy Adventure!');
  
  // Jump to first location
  await engine.jump('bedroom', 'wake_up');
}
```

**🔄 Development Process:**
1. Create event file in appropriate location directory
2. File automatically detected and added to generated location index
3. Assets copied to `public/[location]/` or `public/global/`
4. TypeScript compilation provides immediate error feedback
5. Test event immediately with hot-reload

### Testing Location Events

**🎯 Integrated Development Testing:**
- Use floating game window in editor to test events
- Editor controls allow direct jumping to specific events/locations
- Real-time state synchronization between editor and game
- Live event editing with immediate game window updates

**⚡ Debug Navigation:**
- Editor panels for direct event/location navigation
- Shared Pinia state inspection in Vue devtools
- Console commands work across both editor and game contexts
- History navigation testing in floating game window

### Location-Centric Asset Management

**📁 Asset Organization:**
```
projects/fantasy-adventure/
├── global/
│   ├── images/           # Global UI, menus, intro
│   │   ├── intro/
│   │   │   └── hall.png
│   │   └── menu/
│   │       └── main.png
│   └── sounds/           # Global sound effects
└── locations/
    ├── forest/
    │   ├── images/       # Forest-specific assets
    │   │   ├── background/
    │   │   │   ├── day.png
    │   │   │   └── night.png
    │   │   └── characters/
    │   │       └── ranger.png
    │   └── sounds/       # Forest ambient sounds
    │       └── birds.mp3
    └── castle/
        ├── images/
        │   └── background/
        │       └── throne_room.png
        └── sounds/
```

**🔄 Asset Processing:**
Assets are automatically copied to `public/` with location-based paths:
- `global/images/intro/hall.png` → `public/global/images/intro/hall.png`
- `locations/forest/images/background/day.png` → `public/forest/images/background/day.png`

**Asset URLs in events:**
```typescript
// Global assets
engine.setBackground('/global/images/intro/hall.png');

// Location-specific assets  
engine.setBackground('/forest/images/background/day.png');
engine.playSound('/forest/sounds/birds.mp3');
```

## 🔧 Build System Deep Dive

### Location-Centric Build Chain

```mermaid
graph TD
    A[Project Locations] --> B[Location Scanner]
    C[Global Resources] --> B
    B --> D[Asset Copying]
    B --> E[Location Indexes]
    D --> F[Public Directory]
    E --> G[Type Generation]
    G --> H[TypeScript Compilation]
    H --> I[Vite Build]
    F --> I
    I --> J[Production Bundle]
```

### Generation Scripts (Updated)

**🎯 Master Generation:**
```bash
VUEVN_PROJECT=my-project tsx scripts/generate.cts --watch
```

**📝 Location-Specific Generators:**
```bash
tsx scripts/generate-locations.cts          # Location indexing
tsx scripts/generate-global-events.cts      # Global event processing  
tsx scripts/generate-location-resources.cts # Location resource manifests
tsx scripts/generate-types.cts              # Type merging
tsx scripts/generate-components.cts         # Component registration
```

### Environment Configuration

**🌍 Environment Variables:**
```bash
VUEVN_PROJECT=my-project     # Active project (required)
NODE_ENV=development         # Development mode
VITE_DEBUG=true             # Debug features enabled
```

**⚙️ Vite Configuration:**

**Main Config (`vite.config.js`):**
```javascript
export default defineConfig({
  plugins: [vue(), vueDevTools(), viteApiPlugin()],
  publicDir: 'public', // Serves location-based assets
  build: {
    rollupOptions: {
      input: 'index.html' // Default editor entry point
    }
  }
});
```

**Game Config (`vite.config.game.js`):**
```javascript
export default defineConfig({
  plugins: [vue(), viteSingleFile()],
  publicDir: 'public', // Same assets as main config
  build: {
    rollupOptions: {
      input: 'game.html' // Game entry point for single-file build
    }
  }
});
```

## 🚀 Production Build Process

### Building for Production

```bash
npm run build my-project
```

**🔄 Updated Build Steps:**
1. **Location Scanning**: Scan all locations and global resources
2. **Asset Copying**: Copy to `public/` with location-based paths
3. **Code Generation**: Generate all TypeScript files and indexes
4. **Type Checking**: Validate TypeScript compilation  
5. **Vite Build**: Bundle and optimize for production
6. **Asset Processing**: Assets already in `public/` are included
7. **Single File**: Create self-contained HTML file

**📦 Build Output:**
```
dist/
├── game.html           # Single-file game build (145.48 kB)
├── global/             # Global assets
│   ├── images/
│   └── sounds/
├── bedroom/            # Location-specific assets
│   ├── images/
│   └── sounds/
├── forest/
│   ├── images/
│   └── sounds/
└── [other-locations]/
```

## 🔍 Debugging and Testing

### Development Tools

**🛠️ Vue DevTools (Unified App):**
- Component tree inspection for both editor and game components
- Shared Pinia state management debugging
- Engine state visualization across editor and game contexts
- History navigation inspection in integrated environment

**📊 Console Commands:**
```javascript
// Direct engine access for debugging
window.engine.jump('forest', 'encounter');
window.engine.setLocation('castle');
window.gameState.player.money = 1000;
```

**🎯 Debug Features:**
- Reduced wait times for faster testing
- Console logging of engine actions and location changes
- State change notifications
- Error boundary with detailed messages

### Testing Strategies

**📝 Project-Based Manual Testing:**
- **1-beginer-sample**: Test basic functionality
- **2-advance-sample**: Test advanced features (minigames, custom components)
- Create test events for specific features
- Test save/load at various locations
- Verify history navigation works correctly

**🔄 Automated Testing:**
```bash
# Type checking
npm run check

# Build verification for specific project
VUEVN_PROJECT=1-beginer-sample npm run build 1-beginer-sample

# Asset validation
npm run validate-assets
```

## 💡 Location-Centric Best Practices

### Development Workflow
- **Location Organization**: Keep all bedroom content in `locations/bedroom/`
- **Global vs Location**: Use `global/` for system-wide content (intro, menus)
- **Asset Naming**: Mirror code structure in asset folders
- **Small Iterations**: Make small changes and test immediately with location hot-reload

### Performance
- **Location Loading**: Engine only loads current location resources
- **Asset Optimization**: Optimize images per-location for web delivery
- **Smart Caching**: Location-based asset caching improves performance
- **Bundle Size**: Monitor location-specific bundle contributions

### Collaboration
- **Location Ownership**: Team members can own specific locations
- **Asset Guidelines**: Establish location-based asset naming conventions
- **Testing Protocol**: Test cross-location navigation and state consistency
- **Documentation**: Document location relationships and dependencies

---

**Next**: Learn about the [Build System](Build-System) and location-centric production deployment.