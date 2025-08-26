# 📦 Installation

Get VueVN running on your system in minutes with this step-by-step guide.

## 🔧 Prerequisites

**Required:**
- **Node.js 22.0.0+** (LTS recommended)
- **npm** (comes with Node.js) or **yarn**

**Recommended:**
- **Git** for version control
- **VS Code** with Vue and TypeScript extensions
- Modern web browser for testing

### Verify Installation
```bash
node --version   # Should be 22.0.0 or higher
npm --version    # Should be 8.0.0 or higher
```

## 🚀 Quick Install

### 1. Clone Repository
```bash
git clone https://github.com/DevOpsBenjamin/VueVN.git
cd VueVN
```

### 2. Install Dependencies
```bash
# Using npm (recommended)
npm install

# Using yarn (alternative)  
yarn install
```

### 3. Create Your First Project
```bash
# Create a new visual novel project
npm run add-project my-first-novel

# Start development server
npm run dev my-first-novel
```

### 4. Open in Browser
- **Development Environment**: http://localhost:5173
  - Editor interface with integrated floating game window
  - Shared Pinia state for seamless development and testing

**Dependencies installed:**
- Vue 3.5.17 - Frontend framework
- TypeScript 5.9.2 - Type safety
- Vite 7.0.0 - Build tool and dev server
- Tailwind CSS 3.4.17 - Styling framework
- Pinia 3.0.3 - State management

### 3. Initialize Git Submodules
```bash
git submodule update --init --recursive
```

This initializes the wiki submodule for documentation.

### 4. Create Your First Project
```bash
npm run add-project my-visual-novel
```

**This creates:**
- Complete project structure in `projects/my-visual-novel/`
- Sample events, assets, and configuration
- TypeScript interfaces and stores
- Default game state and settings

### 5. Start Development
```bash
npm run dev my-visual-novel
```

**Development server provides:**
- 🔥 Hot-reload at `http://localhost:5173`
- 📊 Automatic code generation
- ⚡ Debug mode with reduced delays
- 👀 File watching for live updates

### 6. Verify Installation
Visit `http://localhost:5173` and you should see:
- VueVN engine loading screen
- Sample project with intro event
- Working navigation (arrows/clicks)
- Functional save/load system

## 🎮 Test the Sample Project

The sample project demonstrates all engine features:

**🎯 Test Navigation:**
- Left/Right arrows for history navigation
- Click to advance dialogue
- Escape for main menu

**🎲 Test Features:**
- Save/Load system (Escape → Save/Load)
- Choice navigation in bedroom events  
- Custom minigame (timing game)
- Go back/forward through history

**📍 Sample Events:**
- `events/start/intro.ts` - Basic narrative
- `events/bedroom/morning/after-intro.ts` - State changes
- `events/bedroom/choice-event.ts` - Player choices
- `events/bedroom/timing-event.ts` - Custom minigame

## 🏗️ Production Build

Test production build to ensure everything works:

```bash
npm run build my-visual-novel
```

**Output:** Single HTML file in `dist/` directory (~120kB) with all assets.

## ⚙️ Development Setup

### VS Code Extensions (Recommended)
```json
{
  "recommendations": [
    "Vue.volar",
    "Vue.vscode-typescript-vue-plugin",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-typescript-next"
  ]
}
```

### TypeScript Configuration
The project includes comprehensive TypeScript setup:
- Strict type checking enabled
- Path aliases configured (`@/` for src)
- Generated types for project resources
- Full IDE autocomplete support

## 🔧 Troubleshooting

### Common Issues

**❌ Node.js Version Error**
```
Error: This project requires Node.js 22.0.0 or higher
```
**✅ Solution:** Install Node.js 22+ from [nodejs.org](https://nodejs.org)

**❌ Permission Errors on npm install**
```
EACCES: permission denied
```
**✅ Solution:** 
```bash
# Use npx to avoid global installation issues
npx npm install

# Or fix npm permissions:
npm config set prefix ~/.npm-global
```

**❌ Port 5173 Already in Use**
```
Port 5173 is already in use
```
**✅ Solution:**
```bash
# Kill existing processes
npx kill-port 5173

# Or use different port
npm run dev my-visual-novel -- --port 3000
```

**❌ VUEVN_PROJECT Not Set**
```
Error: Please provide a project name
```
**✅ Solution:** Always specify project name:
```bash
npm run dev my-visual-novel
npm run build my-visual-novel
```

### Debug Mode Issues

**❌ TypeScript Errors**
- `npm run check` may show UI component errors
- Build and runtime still work correctly
- Focus on event development, UI improvements coming

**❌ Asset Loading**
- Ensure assets are in `projects/[name]/assets/`
- Use absolute paths: `/assets/images/bg.png`
- Check browser dev tools for 404 errors

## 🌐 Docker Setup (Optional)

For containerized development:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev", "sample"]
```

```bash
docker build -t vuevn .
docker run -p 5173:5173 vuevn
```

## 🚀 Next Steps

**✅ Installation Complete!**

1. 📖 **Learn the Basics**: Read [Project Structure](Project-Structure)
2. ✍️ **Create Events**: Follow [Event Format](Event-Format) guide  
3. 🎮 **Engine API**: Explore [Engine API](Engine-API) reference
4. 🏗️ **Architecture**: Understand [Engine Architecture](Engine-Architecture)

**💡 Tips for Success:**
- Start with simple dialogue events
- Use the sample project as reference
- Test frequently during development
- Join the community for support and examples

---

**Ready to create your visual novel? Let's start with [Project Structure](Project-Structure)!**
