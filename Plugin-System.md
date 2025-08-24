# 🔧 Plugin System

VueVN's plugin system enables complete customization of the engine through **generated imports** and **project-based overrides**.

## ⚡ Key Features

🔄 **Complete Override Capability** - Replace any engine component  
📦 **Generated Import System** - Maintains compatibility and extensibility  
🎯 **Project Isolation** - Customizations don't affect other projects  
🔧 **Type Safety** - Full TypeScript support for custom implementations  
⚙️ **Hot-Reload Support** - Live development with custom components  

## 🏗️ How It Works

### Generated Import Architecture
The engine uses `@/generate/runtime` imports instead of relative imports:

```typescript
// ✅ Engine files use generated imports (extensible)
import { HistoryManager } from '@/generate/runtime';
import type { EngineState } from '@/generate/types';

// ❌ Direct imports (not extensible)
import HistoryManager from './HistoryManager';
import type { EngineState } from './types';
```

### Override Resolution
The build system prioritizes files in this order:
1. **Project files** - `projects/my-novel/runtime/HistoryManager.ts`
2. **Engine files** - `src/engine/runtime/HistoryManager.ts`

This allows complete engine customization while maintaining compatibility.

## 🎮 Component Override Examples

### Custom History Manager

```typescript
// projects/my-novel/runtime/HistoryManager.ts
import type { EngineState, GameState, VNAction } from '@/generate/types';

export default class CustomHistoryManager {
  private history: HistoryEntry[] = [];
  private maxEntries = 100; // Increased from default 50
  private position = 0;
  
  // Custom implementation with enhanced features
  addEntry(action: VNAction, gameState: GameState, engineState: EngineState): void {
    // Custom logic: preserve choice entries longer
    if (action.type === 'SHOW_CHOICES') {
      this.addImportantEntry(action, gameState, engineState);
    } else {
      this.addRegularEntry(action, gameState, engineState);
    }
  }
  
  // Enhanced navigation with custom bookmarks
  addBookmark(description: string): void {
    const currentEntry = this.getCurrentEntry();
    if (currentEntry) {
      currentEntry.bookmark = description;
    }
  }
  
  getBookmarks(): BookmarkEntry[] {
    return this.history
      .filter(entry => entry.bookmark)
      .map(entry => ({
        position: entry.position,
        description: entry.bookmark!,
        timestamp: entry.timestamp
      }));
  }
  
  jumpToBookmark(position: number): void {
    this.position = position;
    this.restoreState();
  }
  
  // ... rest of implementation
}

interface BookmarkEntry {
  position: number;
  description: string;
  timestamp: number;
}
```

### Custom Dialogue Component

```vue
<!-- projects/my-novel/core/Dialogue.vue -->
<template>
  <div class="custom-dialogue" :class="{ visible: isVisible }">
    <!-- Custom typewriter effect -->
    <div class="dialogue-box">
      <div v-if="speaker" class="speaker-name">
        <img :src="getSpeakerPortrait()" class="speaker-portrait">
        <span>{{ speaker }}</span>
      </div>
      
      <div class="dialogue-text">
        <span 
          v-for="(char, index) in displayedText" 
          :key="index"
          :class="{ 
            'highlighted': isHighlighted(index),
            'emphasis': isEmphasis(char)
          }"
        >
          {{ char }}
        </span>
        <span v-if="isTyping" class="cursor">|</span>
      </div>
      
      <!-- Custom emotion indicators -->
      <div v-if="emotion" class="emotion-indicator">
        {{ getEmotionIcon(emotion) }}
      </div>
      
      <!-- Voice playback controls -->
      <div v-if="hasVoice" class="voice-controls">
        <button @click="toggleVoice">
          {{ voicePlaying ? '⏸️' : '🔊' }}
        </button>
        <div class="voice-waveform">
          <div 
            v-for="n in 20" 
            :key="n"
            class="waveform-bar"
            :style="{ height: getWaveformHeight(n) }"
          ></div>
        </div>
      </div>
    </div>
    
    <!-- Continue indicator with custom animation -->
    <div v-if="canContinue" class="continue-indicator">
      <div class="pulse-ring"></div>
      <span>{{ continueText }}</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onMounted } from 'vue';
import { useEngineState } from '@/generate/stores';

const engineState = useEngineState();
const displayedText = ref('');
const isTyping = ref(false);
const voicePlaying = ref(false);

const isVisible = computed(() => !!engineState.dialogue?.text);
const speaker = computed(() => engineState.dialogue?.from);
const fullText = computed(() => engineState.dialogue?.text || '');

// Custom typewriter with variable speed
const typewriterSpeed = ref(50); // ms per character
const typewriterSpeeds = {
  slow: 100,
  normal: 50,
  fast: 25,
  instant: 0
};

// Enhanced emotion system
function getEmotionIcon(emotion: string): string {
  const emotions = {
    happy: '😊',
    sad: '😢',
    angry: '😠',
    surprised: '😲',
    confused: '🤔',
    love: '😍'
  };
  return emotions[emotion as keyof typeof emotions] || '';
}

// Voice integration
function toggleVoice(): void {
  if (voicePlaying.value) {
    // Stop voice
    voicePlaying.value = false;
  } else {
    // Play voice for current line
    playVoiceLine(speaker.value, fullText.value);
    voicePlaying.value = true;
  }
}

async function playVoiceLine(speaker: string, text: string): Promise<void> {
  // Custom voice synthesis or audio file playback
  const voiceFile = `/assets/voices/${speaker}/${getVoiceFilename(text)}`;
  try {
    const audio = new Audio(voiceFile);
    await audio.play();
    voicePlaying.value = false;
  } catch {
    // Fallback to text-to-speech
    if ('speechSynthesis' in window) {
      const utterance = new SpeechSynthesisUtterance(text);
      speechSynthesis.speak(utterance);
    }
  }
}

// Custom typewriter effect
watch(fullText, (newText) => {
  if (newText) {
    startTypewriter(newText);
  }
});

async function startTypewriter(text: string): Promise<void> {
  isTyping.value = true;
  displayedText.value = '';
  
  for (let i = 0; i < text.length; i++) {
    displayedText.value += text[i];
    
    // Variable speed based on punctuation
    let delay = typewriterSpeed.value;
    if (text[i] === '.' || text[i] === '!' || text[i] === '?') {
      delay *= 3; // Pause at sentence end
    } else if (text[i] === ',' || text[i] === ';') {
      delay *= 2; // Pause at comma
    }
    
    await new Promise(resolve => setTimeout(resolve, delay));
  }
  
  isTyping.value = false;
}
</script>

<style scoped>
.custom-dialogue {
  position: fixed;
  bottom: 20px;
  left: 20px;
  right: 20px;
  background: linear-gradient(135deg, rgba(0,0,0,0.9), rgba(20,20,20,0.9));
  border: 2px solid #444;
  border-radius: 15px;
  padding: 20px;
  transform: translateY(100px);
  opacity: 0;
  transition: all 0.3s ease;
  z-index: 40;
}

.custom-dialogue.visible {
  transform: translateY(0);
  opacity: 1;
}

.speaker-name {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
  color: #ffd700;
  font-weight: bold;
}

.speaker-portrait {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  margin-right: 10px;
}

.dialogue-text {
  color: white;
  font-size: 18px;
  line-height: 1.4;
  min-height: 60px;
}

.highlighted {
  background: rgba(255, 215, 0, 0.3);
  padding: 2px;
  border-radius: 3px;
}

.emphasis {
  font-weight: bold;
  color: #ffd700;
}

.cursor {
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

.emotion-indicator {
  position: absolute;
  top: 10px;
  right: 10px;
  font-size: 24px;
  animation: bounce 2s infinite;
}

.voice-controls {
  display: flex;
  align-items: center;
  margin-top: 10px;
  gap: 10px;
}

.voice-waveform {
  display: flex;
  align-items: end;
  gap: 2px;
}

.waveform-bar {
  width: 3px;
  background: #4CAF50;
  transition: height 0.1s;
}

.continue-indicator {
  position: absolute;
  bottom: -15px;
  right: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  color: #ffd700;
}

.pulse-ring {
  width: 10px;
  height: 10px;
  background: #ffd700;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(2); opacity: 0; }
}
</style>
```

### Custom Engine State

```typescript
// projects/my-novel/types/EngineState.ts
import type { BaseEngineState } from '@/engine/types/EngineState';

export interface EngineState extends BaseEngineState {
  // Enhanced dialogue system
  dialogue: {
    text: string;
    from?: string;
    emotion?: string;
    voiceFile?: string;
    speed?: 'slow' | 'normal' | 'fast' | 'instant';
  } | null;
  
  // Custom particle effects
  particles: {
    type: 'snow' | 'rain' | 'leaves' | 'sparkles';
    intensity: number;
    color?: string;
  } | null;
  
  // Screen effects
  screenEffect: {
    type: 'shake' | 'flash' | 'fade' | 'blur';
    duration: number;
    intensity: number;
  } | null;
  
  // Custom UI overlays
  overlays: {
    [key: string]: {
      component: string;
      props: any;
      zIndex: number;
    };
  };
  
  // Enhanced save system
  saveMetadata: {
    chapter: string;
    characterRelationships: Record<string, number>;
    achievementsUnlocked: string[];
    playTime: number;
  };
}
```

## 🎨 UI Component Overrides

### Custom Main Menu

```vue
<!-- projects/my-novel/menu/MainMenu.vue -->
<template>
  <div class="custom-main-menu">
    <div class="menu-background">
      <video autoplay loop muted>
        <source src="/assets/videos/menu_bg.mp4" type="video/mp4">
      </video>
    </div>
    
    <div class="menu-content">
      <div class="game-logo">
        <img src="/assets/images/logo.png" alt="Game Title">
      </div>
      
      <nav class="menu-navigation">
        <button 
          v-for="item in menuItems" 
          :key="item.id"
          @click="handleMenuAction(item.action)"
          :class="['menu-btn', `menu-btn-${item.id}`]"
          :disabled="!item.enabled"
        >
          <span class="btn-icon">{{ item.icon }}</span>
          <span class="btn-text">{{ item.text }}</span>
          <span v-if="item.badge" class="btn-badge">{{ item.badge }}</span>
        </button>
      </nav>
      
      <div class="menu-footer">
        <div class="version-info">Version {{ gameVersion }}</div>
        <div class="social-links">
          <a href="#" class="social-link">🐦</a>
          <a href="#" class="social-link">📘</a>
          <a href="#" class="social-link">🎮</a>
        </div>
      </div>
    </div>
    
    <!-- Settings panel -->
    <div v-if="showSettings" class="settings-panel">
      <!-- Custom settings implementation -->
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { useEngineState, useGameState } from '@/generate/stores';

const engineState = useEngineState();
const gameState = useGameState();

const showSettings = ref(false);
const gameVersion = '1.0.0';

const menuItems = computed(() => [
  {
    id: 'continue',
    text: 'Continue',
    icon: '▶️',
    action: 'continue',
    enabled: gameState.hasActiveGame
  },
  {
    id: 'new-game',
    text: 'New Game',
    icon: '🆕',
    action: 'newGame',
    enabled: true
  },
  {
    id: 'load',
    text: 'Load Game',
    icon: '📂',
    action: 'load',
    enabled: gameState.hasSaves,
    badge: gameState.saveCount > 0 ? gameState.saveCount.toString() : undefined
  },
  {
    id: 'gallery',
    text: 'Gallery',
    icon: '🖼️',
    action: 'gallery',
    enabled: gameState.unlockedCGs.length > 0
  },
  {
    id: 'settings',
    text: 'Settings',
    icon: '⚙️',
    action: 'settings',
    enabled: true
  },
  {
    id: 'credits',
    text: 'Credits',
    icon: '👥',
    action: 'credits',
    enabled: true
  }
]);

function handleMenuAction(action: string): void {
  switch (action) {
    case 'continue':
      engineState.resumeGame();
      break;
    case 'newGame':
      engineState.startNewGame();
      break;
    case 'load':
      engineState.showLoadMenu = true;
      break;
    case 'settings':
      showSettings.value = true;
      break;
    // ... other actions
  }
}
</script>
```

## 🔧 Build System Integration

### Generated Import Creation

```typescript
// scripts/generate-runtime.cts
import { writeFileSync } from 'fs';
import { resolve } from 'path';

function generateRuntimeIndex(projectPath: string): void {
  const enginePath = resolve(__dirname, '../src/engine/runtime');
  const projectRuntimePath = resolve(projectPath, 'runtime');
  
  const runtimeExports: string[] = [];
  
  // Check for project overrides first
  const overrides = getProjectOverrides(projectRuntimePath);
  const engineFiles = getEngineFiles(enginePath);
  
  // Generate exports with project overrides taking precedence
  [...overrides, ...engineFiles].forEach(file => {
    if (!runtimeExports.includes(file.name)) {
      runtimeExports.push(
        `export { default as ${file.name} } from '${file.path}';`
      );
    }
  });
  
  writeFileSync(
    resolve(__dirname, '../src/generate/runtime.ts'),
    runtimeExports.join('\n')
  );
}
```

### Type System Integration

```typescript
// scripts/generate-types.cts
function generateTypeIndex(projectPath: string): void {
  const engineTypes = getEngineTypes();
  const projectTypes = getProjectTypes(projectPath);
  
  // Merge types with project overrides
  const mergedTypes = mergeTypeDefinitions(engineTypes, projectTypes);
  
  const typeExports = mergedTypes.map(type => 
    `export type { ${type.name} } from '${type.path}';`
  ).join('\n');
  
  writeFileSync(
    resolve(__dirname, '../src/generate/types.ts'),
    typeExports
  );
}

function mergeTypeDefinitions(
  engineTypes: TypeDefinition[], 
  projectTypes: TypeDefinition[]
): TypeDefinition[] {
  const merged = new Map<string, TypeDefinition>();
  
  // Add engine types first
  engineTypes.forEach(type => merged.set(type.name, type));
  
  // Project types override engine types
  projectTypes.forEach(type => merged.set(type.name, type));
  
  return Array.from(merged.values());
}
```

## 🚀 Best Practices

### Plugin Development
- **Interface Compatibility**: Maintain the same public interface as base components
- **Type Safety**: Extend base types rather than replacing them completely
- **Documentation**: Document custom features and changes clearly
- **Testing**: Test overrides with the sample project

### Performance
- **Lazy Loading**: Use dynamic imports for large custom components
- **Tree Shaking**: Ensure unused code is eliminated in builds
- **Bundle Size**: Monitor the impact of customizations on build size

### Maintenance
- **Version Compatibility**: Plan for engine updates and migration paths
- **Code Organization**: Keep custom code well-organized and documented
- **Backup Strategy**: Version control custom implementations

---

**Next**: Continue exploring the VueVN engine capabilities.

<!-- Coming soon: Learn about [UI Components](UI-Components) and visual customization. -->