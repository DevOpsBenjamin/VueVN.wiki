# ⚡ Development Workflow

VueVN provides a comprehensive development environment with **hot-reload**, **live editing**, and **automatic code generation**.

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

## 🏗️ Project Development Lifecycle

### 1. Project Creation

```bash
npm run add-project fantasy-adventure
```

This creates a complete project structure:
```
projects/fantasy-adventure/
├── config.json          # Project configuration
├── events/              # Event files organized by location
│   └── start/
│       └── intro.ts     # Starting event
├── assets/              # Project-specific assets
│   ├── images/
│   └── sounds/
├── components/          # Custom Vue components
├── stores/              # Custom state management
├── types/               # TypeScript interfaces
├── locations/           # Location definitions
└── npcs/               # Character definitions
```

### 2. Development Server

```bash
npm run dev fantasy-adventure
```

**What it does:**
- Sets `VUEVN_PROJECT=fantasy-adventure` environment variable
- Runs code generation with file watching
- Starts Vite dev server with hot-reload
- Serves project assets from correct directory
- Enables debug mode for faster testing

**Console Output:**
```
🎮 Starting dev server for: fantasy-adventure
[GEN] ✅ Generated runtime exports (15 files)
[GEN] ✅ Generated type definitions (8 interfaces)  
[GEN] ✅ Generated event index (3 events)
[VITE] 🚀 Dev server running at http://localhost:5173/
[GEN] 👀 Watching for file changes...
```

### 3. Live Development Features

**🔥 Hot Module Replacement (HMR)**
- Vue components update instantly
- CSS changes apply immediately
- TypeScript compilation errors show in browser
- State preservation during component updates

**📊 File Watching**
- New events auto-detected and registered
- Asset changes trigger browser refresh
- Type generation on structure changes
- Component registration updates

**⚡ Debug Mode**
- `engine.wait()` reduced to 100ms
- Skip long animations during testing
- Fast-forward through text for rapid testing
- Console logging for engine actions

### 4. Code Generation System

The build system automatically generates TypeScript files:

**🔄 Generation Triggers:**
- New files added to events/, types/, components/
- Existing files modified or deleted
- Project structure changes
- Manual trigger: `tsx scripts/generate.cts`

**📝 Generated Files:**
```
src/generate/
├── runtime.ts        # All engine/project runtime exports
├── types.ts          # Merged type definitions
├── events.ts         # Auto-indexed events by location
├── components.ts     # Vue component exports
├── stores.ts         # State management exports
├── actions.ts        # Custom action exports
├── enums.ts          # TypeScript enums
├── locations.ts      # Location exports
├── npcs.ts           # Character exports
└── minigames.ts      # Custom logic exports
```

## 🎮 Event Development Workflow

### Creating Events

```typescript
// projects/fantasy-adventure/events/forest/encounter.ts
export default {
  id: 'forest_encounter',
  name: 'Forest Encounter',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/forest_day.png');
    
    await engine.showText('You hear rustling in the bushes...');
    
    const choice = await engine.showChoices([
      { text: 'Investigate', id: 'investigate', jump_id: 'forest_monster' },
      { text: 'Walk away', id: 'ignore', jump_id: 'forest_path' }
    ]);
    
    if (choice.id === 'investigate') {
      gameState.player.courage += 1;
    }
    
    await engine.jump(choice.jump_id);
  }
};
```

**🔄 Development Process:**
1. Create event file in appropriate location directory
2. File automatically detected and added to generated index
3. TypeScript compilation provides immediate error feedback
4. Test event immediately with hot-reload
5. Refine and iterate with instant feedback

### Testing Events

**🎯 Direct Event Testing:**
```bash
# Start at specific event for testing
http://localhost:5173/?start=forest_encounter
```

**⚡ Debug Navigation:**
- Left/Right arrows for history navigation
- Escape for main menu
- Console commands for direct jumps
- State inspection in Vue devtools

### Asset Management

**📁 Asset Organization:**
```
projects/fantasy-adventure/assets/
├── images/
│   ├── background/
│   │   ├── forest_day.png
│   │   └── castle_night.png
│   ├── characters/
│   │   ├── hero_happy.png
│   │   └── wizard_surprised.png
│   └── cg/
│       └── ending_scene.png
├── sounds/
│   ├── music/
│   │   └── forest_theme.mp3
│   └── effects/
│       └── sword_clash.wav
└── videos/
    └── intro_cutscene.mp4
```

**🔄 Asset Hot-Reload:**
- Image changes update immediately in game
- Audio files reload automatically
- Video assets refresh on change
- Asset path validation in development

## 🔧 Build System Deep Dive

### Development Build Chain

```mermaid
graph TD
    A[File Change] --> B[Chokidar Watcher]
    B --> C[Generate Script]
    C --> D[TypeScript Generation]
    D --> E[Vite HMR]
    E --> F[Browser Update]
```

### Generation Scripts

**🎯 Master Generation:**
```bash
tsx scripts/generate.cts --watch
```

**📝 Individual Generators:**
```bash
tsx scripts/generate-events-index.cts       # Event indexing
tsx scripts/generate-types-index.cts        # Type merging
tsx scripts/generate-components-index.cts   # Component registration
tsx scripts/generate-engine-index.cts       # Engine exports
```

### Environment Configuration

**🌍 Environment Variables:**
```bash
VUEVN_PROJECT=my-project     # Active project
NODE_ENV=development         # Development mode
VITE_DEBUG=true             # Debug features enabled
```

**⚙️ Vite Configuration:**
```javascript
// vite.config.js
export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
      '@assets': path.resolve(__dirname, 'projects', currentProject, 'assets')
    }
  },
  server: {
    host: true,
    port: 5173,
    // Custom middleware for project assets
  }
});
```

## 🚀 Production Build Process

### Building for Production

```bash
npm run build my-project
```

**🔄 Build Steps:**
1. **Code Generation**: Generate all TypeScript files
2. **Type Checking**: Validate TypeScript compilation  
3. **Vite Build**: Bundle and optimize for production
4. **Asset Processing**: Optimize images and compress files
5. **Single File**: Create self-contained HTML file
6. **Asset Copy**: Copy project assets to build directory

**📦 Build Output:**
```
dist/
├── index.html           # Single-file build (120.89 kB)
├── assets/             # Project assets
│   ├── images/
│   └── sounds/
└── build-info.json    # Build metadata
```

### Build Optimization

**⚡ Performance Features:**
- Tree-shaking removes unused code
- Image optimization reduces file sizes
- CSS purging eliminates unused styles
- JavaScript minification and compression
- Asset fingerprinting for caching

**📊 Bundle Analysis:**
```bash
# Analyze bundle size
npx vite-bundle-analyzer dist/index.html
```

## 🔍 Debugging and Testing

### Development Tools

**🛠️ Vue DevTools:**
- Component tree inspection
- State management debugging
- Engine state visualization
- History navigation inspection

**📊 Console Commands:**
```javascript
// Direct engine access for debugging
window.engine.jump('specific_event');
window.engine.showText('Debug message');
window.gameState.player.money = 1000;
```

**🎯 Debug Features:**
- Reduced wait times for faster testing
- Console logging of engine actions
- State change notifications
- Error boundary with detailed messages

### Testing Strategies

**📝 Manual Testing:**
- Use sample project as test environment
- Create test events for specific features
- Test save/load at various points
- Verify history navigation works correctly

**🔄 Automated Testing:**
```bash
# Type checking
npm run check

# Build verification  
npm run build sample

# Asset validation
npm run validate-assets
```

## 💡 Best Practices

### Development Workflow
- **Small Iterations**: Make small changes and test immediately
- **Version Control**: Commit frequently with clear messages
- **Asset Organization**: Keep assets well-organized and named consistently
- **Type Safety**: Use TypeScript features for better development experience

### Performance
- **Asset Optimization**: Optimize images and audio for web delivery
- **Code Splitting**: Use dynamic imports for large components
- **Memory Management**: Monitor memory usage during development
- **Bundle Size**: Keep an eye on build output size

### Collaboration
- **Code Style**: Follow consistent coding patterns
- **Documentation**: Document complex events and custom logic
- **Asset Guidelines**: Establish asset naming and organization conventions
- **Testing Protocol**: Create testing checklists for major changes

---

**Next**: Learn about the [Build System](Build-System) and production deployment.