# 🎲 Custom Logic

VueVN's custom logic system enables seamless integration of **minigames**, **complex interactions**, and **custom UI components** within the normal event flow.

## ⚡ Key Features

🎮 **Minigame Integration** - Complex interactive elements work seamlessly  
💾 **Perfect Save/Load** - Custom logic results preserved across saves  
⏮️ **History Navigation** - Go back/forward works through custom logic  
🔄 **Natural Flow** - Exits through normal jump system  
🎯 **Type Safety** - Full TypeScript support for custom logic  

## 🔧 How It Works

### Custom Logic Flow
```mermaid
graph TD
    A[Event calls engine.runCustomLogic] --> B[CustomLogicRegistry lookup]
    B --> C[Vue component mounts]
    C --> D[User interacts with minigame]
    D --> E[Component returns result]
    E --> F[Result cached in history]
    F --> G[Event continues with result]
```

### Integration Points
1. **Event Calls**: Standard `await engine.runCustomLogic()` in events
2. **Component Registration**: Vue components registered in CustomLogicRegistry
3. **Result Handling**: Results returned to event code for processing
4. **History Integration**: Results cached for go back/forward navigation
5. **Save Compatibility**: Results serialized in save data

## 🎮 Basic Implementation

### 1. Create Custom Logic Component

```vue
<!-- projects/my-novel/components/TimingGame.vue -->
<template>
  <div class="timing-game">
    <div class="game-area">
      <div class="target" :class="{ active: gameActive }">
        Click when green!
      </div>
      <div class="timer-bar">
        <div 
          class="timer-fill" 
          :style="{ width: `${(timeLeft / totalTime) * 100}%` }"
        ></div>
      </div>
    </div>
    
    <div class="game-controls">
      <button @click="startGame" :disabled="gameActive">
        {{ gameStarted ? 'Try Again' : 'Start Game' }}
      </button>
      <button @click="exitGame">Skip Game</button>
    </div>
    
    <div v-if="result" class="result">
      {{ result.success ? 'Perfect timing!' : 'Too slow...' }}
      <p>Your time: {{ result.reactionTime }}ms</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';

// Props from engine
const props = defineProps<{
  args: {
    difficulty: number;
    timeLimit: number;
  };
}>();

// Emit result back to engine
const emit = defineEmits<{
  result: [value: {
    success: boolean;
    reactionTime: number;
    score: number;
  }];
}>();

const gameActive = ref(false);
const gameStarted = ref(false);
const timeLeft = ref(0);
const totalTime = ref(props.args.timeLimit || 5000);
const result = ref<any>(null);

let gameTimer: NodeJS.Timeout | null = null;
let startTime: number = 0;

function startGame() {
  gameStarted.value = true;
  gameActive.value = false;
  result.value = null;
  
  // Random delay before showing target
  const delay = Math.random() * 3000 + 1000;
  
  setTimeout(() => {
    if (gameStarted.value) {
      gameActive.value = true;
      startTime = Date.now();
      
      // Start countdown
      timeLeft.value = totalTime.value;
      gameTimer = setInterval(() => {
        timeLeft.value -= 100;
        if (timeLeft.value <= 0) {
          endGame(false);
        }
      }, 100);
    }
  }, delay);
}

function onClick() {
  if (gameActive.value) {
    const reactionTime = Date.now() - startTime;
    const success = reactionTime < totalTime.value;
    endGame(success, reactionTime);
  }
}

function endGame(success: boolean, reactionTime: number = totalTime.value) {
  gameActive.value = false;
  if (gameTimer) {
    clearInterval(gameTimer);
    gameTimer = null;
  }
  
  const score = success ? Math.max(100 - Math.floor(reactionTime / 10), 10) : 0;
  
  result.value = {
    success,
    reactionTime,
    score
  };
}

function exitGame() {
  // Return default result for skipping
  emit('result', {
    success: false,
    reactionTime: 0,
    score: 0
  });
}

// Handle clicking on target
function handleClick() {
  onClick();
}

onUnmounted(() => {
  if (gameTimer) {
    clearInterval(gameTimer);
  }
});
</script>

<style scoped>
.timing-game {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 100;
}

.game-area {
  background: white;
  padding: 40px;
  border-radius: 10px;
  text-align: center;
  min-width: 300px;
}

.target {
  width: 200px;
  height: 200px;
  border: 3px solid #ccc;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 20px auto;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.3s;
}

.target.active {
  background: #4CAF50;
  color: white;
  border-color: #45a049;
}

.timer-bar {
  width: 100%;
  height: 20px;
  background: #f0f0f0;
  border-radius: 10px;
  overflow: hidden;
  margin: 20px 0;
}

.timer-fill {
  height: 100%;
  background: linear-gradient(90deg, #4CAF50, #FFC107, #f44336);
  transition: width 0.1s linear;
}

.game-controls button {
  margin: 10px;
  padding: 10px 20px;
  font-size: 16px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.result {
  margin-top: 20px;
  font-size: 18px;
  text-align: center;
}
</style>
```

### 2. Register Custom Logic

```typescript
// projects/my-novel/runtime/CustomLogicRegistry.ts
import TimingGame from '../components/TimingGame.vue';

export const customLogicRegistry = {
  timingGame: TimingGame,
  // Add more custom logic components here
  puzzleGame: () => import('../components/PuzzleGame.vue'),
  dialogueSystem: () => import('../components/CustomDialogue.vue'),
};
```

### 3. Use in Events

```typescript
// projects/my-novel/events/bedroom/timing-event.ts
export default {
  id: 'timing_challenge',
  name: 'Timing Challenge',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/training_room.png');
    
    await engine.showText('Time for a reaction test!', 'Trainer');
    await engine.showText('Click when the circle turns green. Ready?');
    
    // Run the timing minigame
    const result = await engine.runCustomLogic('timingGame', {
      difficulty: gameState.player.level,
      timeLimit: 3000
    });
    
    // Handle results
    if (result.success) {
      gameState.player.reflexes += 1;
      gameState.player.money += result.score;
      
      await engine.showText(
        `Excellent! Reaction time: ${result.reactionTime}ms. You earned ${result.score} coins!`,
        'Trainer'
      );
    } else {
      await engine.showText(
        'Too slow! Practice makes perfect.',
        'Trainer'
      );
    }
    
    // Continue story
    await engine.jump('after_training');
  }
};
```

## 🏗️ Advanced Examples

### Complex Puzzle Game

```vue
<!-- PuzzleGame.vue -->
<template>
  <div class="puzzle-game">
    <div class="puzzle-grid">
      <div 
        v-for="(tile, index) in tiles" 
        :key="index"
        class="puzzle-tile"
        :class="{ empty: tile === 0 }"
        @click="moveTile(index)"
      >
        {{ tile || '' }}
      </div>
    </div>
    
    <div class="puzzle-controls">
      <button @click="shuffle">Shuffle</button>
      <button @click="solve">Auto Solve</button>
      <button @click="exitPuzzle">Exit</button>
    </div>
    
    <div class="puzzle-stats">
      <p>Moves: {{ moveCount }}</p>
      <p>Time: {{ formatTime(elapsedTime) }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

const props = defineProps<{
  args: {
    size: number;
    scrambleMoves: number;
  };
}>();

const emit = defineEmits<{
  result: [value: {
    solved: boolean;
    moves: number;
    time: number;
  }];
}>();

const size = props.args.size || 3;
const totalTiles = size * size;
const tiles = ref<number[]>([]);
const moveCount = ref(0);
const startTime = ref(Date.now());
const elapsedTime = ref(0);

// Initialize solved puzzle
function initializePuzzle() {
  tiles.value = Array.from({ length: totalTiles }, (_, i) => 
    i === totalTiles - 1 ? 0 : i + 1
  );
}

// Check if puzzle is solved
const isSolved = computed(() => {
  return tiles.value.every((tile, index) => 
    tile === (index === totalTiles - 1 ? 0 : index + 1)
  );
});

// Move tile logic
function moveTile(index: number) {
  const emptyIndex = tiles.value.indexOf(0);
  
  // Check if move is valid (adjacent to empty space)
  const row = Math.floor(index / size);
  const col = index % size;
  const emptyRow = Math.floor(emptyIndex / size);
  const emptyCol = emptyIndex % size;
  
  const isAdjacent = 
    (Math.abs(row - emptyRow) === 1 && col === emptyCol) ||
    (Math.abs(col - emptyCol) === 1 && row === emptyRow);
  
  if (isAdjacent) {
    // Swap tiles
    [tiles.value[index], tiles.value[emptyIndex]] = 
    [tiles.value[emptyIndex], tiles.value[index]];
    
    moveCount.value++;
    
    // Check for completion
    if (isSolved.value) {
      const totalTime = Date.now() - startTime.value;
      emit('result', {
        solved: true,
        moves: moveCount.value,
        time: totalTime
      });
    }
  }
}

// Shuffle puzzle
function shuffle() {
  const moves = props.args.scrambleMoves || 100;
  for (let i = 0; i < moves; i++) {
    const emptyIndex = tiles.value.indexOf(0);
    const validMoves = getValidMoves(emptyIndex);
    const randomMove = validMoves[Math.floor(Math.random() * validMoves.length)];
    [tiles.value[emptyIndex], tiles.value[randomMove]] = 
    [tiles.value[randomMove], tiles.value[emptyIndex]];
  }
  moveCount.value = 0;
  startTime.value = Date.now();
}

function getValidMoves(emptyIndex: number): number[] {
  const row = Math.floor(emptyIndex / size);
  const col = emptyIndex % size;
  const moves = [];
  
  if (row > 0) moves.push(emptyIndex - size); // Up
  if (row < size - 1) moves.push(emptyIndex + size); // Down
  if (col > 0) moves.push(emptyIndex - 1); // Left
  if (col < size - 1) moves.push(emptyIndex + 1); // Right
  
  return moves;
}

function exitPuzzle() {
  emit('result', {
    solved: false,
    moves: moveCount.value,
    time: Date.now() - startTime.value
  });
}

// Update timer
setInterval(() => {
  elapsedTime.value = Date.now() - startTime.value;
}, 100);

onMounted(() => {
  initializePuzzle();
  shuffle();
});
</script>
```

### Custom Dialogue System

```vue
<!-- CustomDialogue.vue -->
<template>
  <div class="custom-dialogue">
    <div class="npc-portrait">
      <img :src="currentNPC.portrait" :alt="currentNPC.name">
    </div>
    
    <div class="dialogue-area">
      <h3>{{ currentNPC.name }}</h3>
      <p>{{ currentDialogue.text }}</p>
      
      <div class="dialogue-options">
        <button 
          v-for="option in currentDialogue.options"
          :key="option.id"
          @click="selectOption(option)"
          :disabled="!canAfford(option.cost)"
        >
          {{ option.text }}
          <span v-if="option.cost" class="cost">({{ option.cost }} coins)</span>
        </button>
      </div>
    </div>
    
    <div class="player-status">
      <p>Coins: {{ playerMoney }}</p>
      <p>Reputation: {{ playerReputation }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

const props = defineProps<{
  args: {
    npc: string;
    playerMoney: number;
    playerReputation: number;
  };
}>();

const emit = defineEmits<{
  result: [value: {
    selectedOption: string;
    moneySpent: number;
    reputationChange: number;
    items: string[];
  }];
}>();

// NPC data (would normally come from game state)
const npcs = {
  shopkeeper: {
    name: 'Village Shopkeeper',
    portrait: '/assets/images/npcs/shopkeeper.png',
    dialogues: {
      greeting: {
        text: 'Welcome to my shop! What can I get for you today?',
        options: [
          { id: 'sword', text: 'Iron Sword', cost: 50, item: 'iron_sword' },
          { id: 'potion', text: 'Health Potion', cost: 20, item: 'health_potion' },
          { id: 'info', text: 'Any rumors?', cost: 0 },
          { id: 'leave', text: 'Nothing today', cost: 0 }
        ]
      }
    }
  }
};

const currentNPC = npcs[props.args.npc as keyof typeof npcs];
const currentDialogue = ref(currentNPC.dialogues.greeting);
const playerMoney = ref(props.args.playerMoney);
const playerReputation = ref(props.args.playerReputation);

function canAfford(cost: number): boolean {
  return playerMoney.value >= cost;
}

function selectOption(option: any) {
  const result = {
    selectedOption: option.id,
    moneySpent: option.cost || 0,
    reputationChange: 0,
    items: option.item ? [option.item] : []
  };
  
  // Handle special cases
  if (option.id === 'info') {
    result.reputationChange = 1;
  }
  
  emit('result', result);
}
</script>
```

## 🔧 Technical Integration

### CustomLogicRegistry System

```typescript
// src/engine/runtime/CustomRegistry.ts
export class CustomLogicRegistry {
  private components = new Map<string, any>();
  
  register(type: string, component: any): void {
    this.components.set(type, component);
  }
  
  get(type: string): any | null {
    return this.components.get(type) || null;
  }
  
  // Auto-register from project
  autoRegister(registry: Record<string, any>): void {
    Object.entries(registry).forEach(([type, component]) => {
      this.register(type, component);
    });
  }
}
```

### Engine Integration

```typescript
// Engine.ts - runCustomLogic implementation
async runCustomLogic(type: string, args: CustomArgs): Promise<any> {
  return new Promise((resolve) => {
    const component = this.customRegistry.get(type);
    if (!component) {
      throw new Error(`Custom logic type "${type}" not found`);
    }
    
    // Mount Vue component with args
    const instance = mountCustomComponent(component, {
      args,
      onResult: (result: any) => {
        // Cache result for history navigation
        this.historyManager.cacheCustomResult(type, args, result);
        resolve(result);
      }
    });
    
    // Add to Custom.vue layer
    this.engineState.customComponent = instance;
  });
}
```

## 💾 Save/Load Integration

### Result Caching
Custom logic results are automatically cached:

```typescript
interface CachedCustomResult {
  type: string;
  args: CustomArgs;
  result: any;
  timestamp: number;
}

class HistoryManager {
  private customResultCache = new Map<string, CachedCustomResult>();
  
  cacheCustomResult(type: string, args: CustomArgs, result: any): void {
    const key = this.generateCacheKey(type, args);
    this.customResultCache.set(key, {
      type,
      args,
      result,
      timestamp: Date.now()
    });
  }
  
  getCachedResult(type: string, args: CustomArgs): any | null {
    const key = this.generateCacheKey(type, args);
    const cached = this.customResultCache.get(key);
    return cached?.result || null;
  }
}
```

### Save Data Integration
Custom results are included in save data:

```typescript
interface SaveData {
  // ... other save data
  customResults: CachedCustomResult[];
}
```

## 🚀 Best Practices

### Component Development
- **Self-Contained**: Components should be fully functional independently
- **Result Emission**: Always emit results through the standard interface
- **Resource Cleanup**: Clean up timers, listeners in onUnmounted
- **Responsive Design**: Handle different screen sizes appropriately

### Performance
- **Lazy Loading**: Use dynamic imports for large components
- **Memory Management**: Clean up resources to prevent leaks
- **Caching**: Cache complex calculations and results

### User Experience
- **Clear Instructions**: Provide clear guidance for custom interactions
- **Exit Options**: Always provide a way to skip/exit custom logic
- **Visual Feedback**: Show progress, scores, and results clearly
- **Accessibility**: Support keyboard navigation where possible

---

**Next**: Learn about the [Plugin System](Plugin-System) for extending the engine.