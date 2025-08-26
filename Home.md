# 🎮 Welcome to VueVN

**VueVN** is a visual novel engine built with Vue 3, TypeScript, and Vite that provides a natural TypeScript development experience with perfect save/load and history functionality like Ren'Py, now featuring **location-centric architecture** for complex sandbox games.

## ✨ Current Features (Post-Architecture Migration)

📍 **Location-Centric Organization** - Resources organized by game locations for better performance  
📝 **Natural TypeScript Events** - Write story logic with standard async/await syntax  
🔀 **Choice System** - Branching narratives with full state management  
📊 **Dual-Phase Engine** - Simulation + Playback for perfect save/load consistency  
💾 **Perfect Save/Load** - Save anywhere, load anywhere with full state restoration  
⏮️ **History System** - Text-by-text navigation like professional VNs  
🏗️ **Project System** - Multiple isolated projects with shared engine  
⚡ **Live Development** - Hot-reload with file watching and auto-generation  
🎨 **Asset Management** - Automatic asset copying with location-based organization  
🧩 **Plugin System** - Override any engine component for complete customization

## 🎯 Architecture Overview

VueVN uses **dual-phase architecture** for reliability:

**Simulation Phase** - Events execute to generate action sequences  
**Playback Phase** - Actions replay with user interaction and perfect save/load

**Manager-Based Engine** delegates to specialized systems:
- **HistoryManager**: Save/load and text navigation
- **ActionExecutor**: Action playback and state management  
- **EventManager**: Event execution and jumping
- **LocationManager**: Location-specific resource loading
- **NavigationManager**: Menu and UI state coordination

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Create your first project
npm run add-project my-novel

# Start development server
npm run dev my-novel
```

Open http://localhost:5173 for the development editor with integrated floating game window for testing.

## 📋 Project Examples

VueVN includes three example projects showcasing different complexity levels:

### **0-template/** - Base Template
- **Purpose**: Template used by `npm run add-project`
- **Structure**: Minimal location-centric setup
- **Contains**: Basic bedroom location with sleep action/event
- **Use Case**: Starting point for new projects

### **1-beginer-sample/** - Basic Demo
- **Purpose**: Demonstrates core VueVN functionality
- **Features**: 
  - Simple location-centric structure
  - Global intro event
  - Bedroom location with sleep functionality
  - Basic asset organization
- **Locations**: bedroom, city, hallway, mother_room, outside
- **Best For**: Learning VueVN fundamentals

### **2-advance-sample/** - Advanced Features Demo
- **Purpose**: Showcases complex VueVN capabilities
- **Features**:
  - **Custom Components**: TimingGame.vue minigame
  - **Advanced UI**: Custom TopBarOverlay, UserInfoPanel
  - **Complex Events**: Multi-branch choice events, relation system
  - **Rich Locations**: bedroom, city, garden, neighbor_entrance with full event trees
  - **Custom Logic**: LocationLinker.ts runtime extensions
  - **Advanced State**: Extended GameState with relationships and complex data
- **Highlight Features**:
  - Timing-based minigames
  - Relationship system (friend/lover/stranger branches)
  - Custom menu overlays
  - Advanced location interactions
- **Status**: In development (demonstrates extensibility patterns)

## 🏗️ Location-Centric Architecture

VueVN's new architecture organizes everything around game locations:

```
projects/1-beginer-sample/
├── global/                 # System-wide resources
│   ├── actions/           # wait.ts
│   ├── events/            # intro.ts
│   ├── images/            # UI assets
│   └── sounds/
└── locations/             # Location-specific content
    ├── bedroom/
    │   ├── actions/       # try_sleep.ts
    │   ├── events/        # try_sleep.ts
    │   ├── images/        # morning.png, night.png
    │   └── sounds/
    ├── city/
    ├── hallway/
    └── mother_room/
```

**Benefits**:
- **Performance**: Only loads resources for current location
- **Organization**: All bedroom content lives in `locations/bedroom/`
- **Scalability**: Support dozens of locations efficiently
- **Development**: Clear separation of concerns

## 📚 Documentation

**Getting Started**
- [📦 Installation](Installation) - Setup and first project
- [🏗️ Project Structure](Project-Structure) - Location-centric architecture details
- [✍️ Event Format](Event-Format) - Writing events with TypeScript

**Core Systems**
- [🏗️ Build System](Build-System) - Code generation and asset management
- [📖 Engine API](Engine-API) - Available methods for events
- [💾 Save System](Save-System) - How perfect save/load works
- [⚡ Development Workflow](Development-Workflow) - Development process and commands

**Advanced Topics**
- [🎨 Engine Architecture](Engine-Architecture) - Manager system and dual-phase design
- [🧩 Plugin System](Plugin-System) - Overriding engine components
- [🎮 Custom Logic](Custom-Logic) - Minigames and custom interactions

## 🔧 Development Commands

```bash
# Project Management
npm run add-project <name>        # Create new project from template
npm run update-template           # Update all projects with latest engine

# Development
npm run dev <project-name>        # Start dev server with hot-reload
npm run build <project-name>      # Build for production

# Maintenance
npm run check                     # TypeScript type checking
```

## 🎯 Current Status

**✅ Core Architecture**: Location-centric system implemented and stable  
**✅ Asset Management**: Automatic copying with correct paths  
**✅ Build System**: Generation scripts working with new structure  
**⚠️ Type System**: Some UI component type errors (builds still work)  
**🚧 Advanced Sample**: 2-advance-sample demonstrates extensibility patterns

**Recent Major Update**: Successfully migrated to location-centric architecture with automatic resource loading while maintaining developer simplicity and engine performance.

---

💡 **New to VueVN?** Start with [Installation](Installation) to create your first project.

🎨 **Ready to build?** Check out [Project Structure](Project-Structure) to understand the location-centric organization.

🔧 **Want to customize?** Explore [Plugin System](Plugin-System) for engine overrides and extensions.