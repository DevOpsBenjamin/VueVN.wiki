# 🎮 Welcome to VueVN

**VueVN** is a simple visual novel engine built with Vue 3, TypeScript, and Vite. It provides a basic framework for creating visual novels with text, choices, and simple state management.

## ✨ What VueVN Actually Provides

📝 **Simple Text Display** - Show dialogue with character names  
🔀 **Choice System** - Present choices that lead to branches  
📊 **Event Management** - Organize story events by location and state  
💾 **Basic Save/Load** - Save game state to localStorage  
⏮️ **History System** - Go back/forward through previous text  
🏗️ **Project System** - Organize multiple VN projects separately  
⚡ **Live Development** - Hot-reload during development

## 🎯 Core Architecture

VueVN is built around these simple concepts:

**Events** - Story segments that show text and present choices  
**Branches** - Code that executes when a choice is selected  
**Game State** - Simple object containing flags, location, and player data  
**Managers** - Classes that handle events, locations, history, etc.

## 🚀 Quick Start

```bash
npm install
npm run add-project my-novel
npm run dev my-novel
```

Open http://localhost:5173 to see your visual novel.

## 📚 Documentation

**Getting Started**
- [📦 Installation](Installation) - Setup and first project
- [🏗️ Project Structure](Project-Structure) - How projects are organized
- [✍️ Event Format](Event-Format) - Writing events with text and choices

**Core Systems**
- [📖 Engine API](Engine-API) - Available methods for events
- [💾 Save System](Save-System) - How save/load works
- [⚡ Development Workflow](Development-Workflow) - Development and build process

---

💡 **New to VueVN?** Start with [Installation](Installation) to create your first project.

🔧 **Want to dive deeper?** Check out the [Engine API](Engine-API) to see what's available.