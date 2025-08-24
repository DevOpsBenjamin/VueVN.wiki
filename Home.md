# 🎮 Welcome to VueVN

**VueVN** is a modern visual novel engine that combines the power of **Vue 3** and **TypeScript** with a unique dual-phase architecture, providing a natural development experience with advanced runtime capabilities.

## ✨ Key Features

🚀 **Dual-Phase Engine** - Simulation + playback for perfect save/load and history  
📝 **Natural TypeScript** - Write events with standard async/await patterns  
⏮️ **Ren'Py-like Navigation** - Text-by-text go back/forward through history  
🎯 **Project Isolation** - Multi-project development with complete separation  
🔧 **Plugin System** - Override any engine component for customization  
🎲 **Minigame Integration** - Seamless custom logic within narrative flow  
⚡ **Hot-Reload Development** - Live editing with automatic regeneration  

## 🏗️ Architecture Overview

VueVN uses a **dual-phase architecture**:

1. **📋 Simulation Phase** - Events execute to generate action sequences
2. **▶️ Playback Phase** - Actions replay with user interaction and state management

This approach enables:
- Perfect save/load at any point in events
- Complete history navigation like professional VN engines
- Natural TypeScript development without complex state management
- Seamless minigame and custom logic integration

## 🚀 Quick Start

```bash
npm install
npm run add-project my-novel
npm run dev my-novel
```

## 📚 Documentation Structure

**Getting Started**
- [📦 Installation](Installation) - Setup and requirements
- [🏗️ Project Structure](Project-Structure) - Understand the codebase organization
- [✍️ Creating Events](Event-Format) - Write your first interactive scenes

**Core Concepts**
- [🎮 Engine Architecture](Engine-Architecture) - Dual-phase system and managers
- [📖 Engine API Reference](Engine-API) - Complete method documentation
- [💾 Save System](Save-System) - Mid-event saves and history navigation

**Advanced Topics**
- [🎲 Custom Logic](Custom-Logic) - Minigames and complex interactions
- [🔧 Plugin System](Plugin-System) - Extend and customize the engine
<!-- Coming soon:
- [🎨 UI Components](UI-Components) - Customize visual elements
- [📁 Asset Management](Asset-Management) - Images, sounds, and media
-->

**Development**
- [⚡ Development Workflow](Development-Workflow) - Hot-reload and live editing
- [🔨 Build System](Build-System) - Production builds and optimization
<!-- Coming soon:
- [📝 TypeScript Integration](TypeScript-Integration) - Type safety and development
-->

---

💡 **New to Visual Novels?** Start with [Installation](Installation) and follow the step-by-step guides.

🔧 **Experienced Developer?** Jump to [Engine Architecture](Engine-Architecture) to understand the unique dual-phase system.