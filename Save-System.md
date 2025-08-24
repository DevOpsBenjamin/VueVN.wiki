# 💾 Save System

VueVN's save system enables **mid-event saves** and **perfect state restoration** through its dual-phase architecture.

## ⚡ Key Features

🎯 **Mid-Event Saves** - Save at any point during events, not just between them  
⚡ **Fast-Forward Replay** - Intelligent replay using action simulation  
🔄 **Perfect Restoration** - Complete game and engine state recovery  
📦 **Version Compatibility** - Save format handles engine updates  
⏮️ **History Integration** - Saves work seamlessly with go back/forward  

## 🔧 How It Works

### Dual-Phase Save Strategy

**During Events:**
1. **Simulation Phase** creates complete action sequences
2. **Current Position** tracked within action sequence  
3. **State Snapshots** captured at each action
4. **Save Data** includes both simulation and current position

**Loading Process:**
1. **Fast Simulation** re-runs events to regenerate actions
2. **Position Restoration** jumps to exact save location
3. **State Recovery** restores complete game/engine state
4. **Seamless Continuation** user continues from exact save point

### Save Data Structure

```typescript
interface SaveData {
  version: string;           // Engine version for compatibility
  timestamp: number;         // When save was created
  
  // Game state
  gameState: GameState;      // Complete game state
  engineState: EngineState;  // Engine UI state
  
  // Event context
  currentEventId: string;    // Which event is running
  actionPosition: number;    // Position within action sequence
  
  // History context
  historyPosition: number;   // Position in history
  historyData: HistoryEntry[];  // Recent history entries
  
  // Metadata
  playTime: number;          // Total play time
  saveSlot: string;          // Save slot identifier
  description: string;       // User description
}
```

## 💾 Save Operations

### Automatic Saves
The engine automatically creates saves at key points:

```typescript
// Auto-save before choices
await engine.showChoices([...]);  // Auto-save created here

// Auto-save at event transitions  
await engine.jump('new_event');   // Auto-save created here

// Auto-save after custom logic
await engine.runCustomLogic('minigame', {...}); // Auto-save created here
```

### Manual Saves
Players can save manually through the save menu (Escape key):

- **Quick Save**: Instant save to slot 0
- **Manual Saves**: Save to numbered slots with descriptions
- **Save Screenshots**: Visual thumbnails for save slots

### Save Menu Integration

```vue
<!-- SaveLoadMenu.vue -->
<template>
  <div class="save-menu">
    <div class="save-slot" v-for="save in saves" :key="save.slot">
      <img :src="save.thumbnail" class="save-thumbnail">
      <div class="save-info">
        <h3>{{ save.description }}</h3>
        <p>{{ formatDate(save.timestamp) }}</p>
        <p>Play Time: {{ formatPlayTime(save.playTime) }}</p>
      </div>
      <button @click="loadSave(save.slot)">Load</button>
    </div>
  </div>
</template>
```

## ⏮️ History Navigation

The save system integrates perfectly with history navigation:

### Text-by-Text Navigation
- **Left Arrow**: Go back one text/action
- **Right Arrow**: Go forward one text/action  
- **Shift + Right Arrow**: Go forward through history

### State Restoration
Each history entry contains complete state snapshots:

```typescript
interface HistoryEntry {
  actionIndex: number;       // Position in action sequence
  gameState: GameState;      // Game state at this point
  engineState: EngineState;  // Engine state at this point
  timestamp: number;         // When this action occurred
  actionType: VNActionEnum;  // Type of action (SHOW_TEXT, etc.)
}
```

### History Limits
- **50 Entry Limit**: Automatic cleanup of old entries
- **Smart Cleanup**: Important entries (choices, events) preserved longer
- **Memory Efficient**: Only essential state data stored

## 🔄 Load Process Details

### Fast-Forward Replay
When loading a mid-event save:

1. **Event Re-simulation**: SimulateRunner re-executes event
2. **Action Generation**: Complete action sequence recreated
3. **Position Jump**: Skip to exact save position
4. **State Restoration**: Apply saved game/engine state
5. **UI Update**: Restore visual elements and dialogue
6. **Continuation**: Player continues from exact save point

### Version Compatibility
```typescript
interface SaveCompatibility {
  engineVersion: string;     // Engine version when saved
  
  // Migration handlers for save format changes
  migrations: {
    '1.0.0': (save: OldSaveData) => SaveData;
    '1.1.0': (save: OldSaveData) => SaveData;
  };
  
  // Compatibility warnings
  warnings: string[];
}
```

## 🎲 Custom Logic Integration

### Minigame Save Support
Custom logic results are preserved across saves:

```typescript
// Minigame with save support
export default {
  id: 'puzzle_minigame',
  async execute(engine, gameState) {
    // This works perfectly with saves
    const result = await engine.runCustomLogic('slidingPuzzle', {
      size: 4,
      timeLimit: 300
    });
    
    // State changes are saved
    if (result.success) {
      gameState.player.puzzlesSolved += 1;
      gameState.flags.unlockedSecretArea = true;
    }
    
    // Continue story - save/load works here too
    await engine.jump('after_puzzle');
  }
};
```

### Custom Logic Results Caching
Complex minigame results are cached during history navigation:

```typescript
// Results cached for go back/forward
const cachedResult = {
  type: 'slidingPuzzle',
  args: { size: 4, timeLimit: 300 },
  result: { success: true, time: 145, moves: 23 }
};

// When going back/forward, cached result is used
// No need to replay the minigame
```

## 📱 UI Integration

### Save Menu Controls
- **Escape**: Open main menu with save option
- **F5**: Quick save to auto-save slot  
- **F9**: Quick load from auto-save slot
- **Mouse**: Click save slots to save/load

### Visual Feedback
```typescript
// Save operation feedback
async function saveGame(slot: number, description: string) {
  showSaveIndicator('Saving...');
  
  try {
    const saveData = await engine.createSave();
    await storageManager.writeSave(slot, saveData);
    showSaveIndicator('Save Complete!', 'success');
  } catch (error) {
    showSaveIndicator('Save Failed!', 'error');
  }
}
```

### Save Thumbnails
Automatic screenshot capture for save visualization:

```typescript
// Capture current game screen
const thumbnail = await captureGameScreen();
saveData.thumbnail = thumbnail;
```

## 🔍 Technical Implementation

### Storage Backend
```typescript
class SaveManager {
  // Local storage for web builds
  async saveToBrowser(slot: string, data: SaveData): Promise<void>;
  
  // File system for desktop builds
  async saveToFile(slot: string, data: SaveData): Promise<void>;
  
  // Cloud storage integration
  async saveToCloud(slot: string, data: SaveData): Promise<void>;
}
```

### Serialization
```typescript
// Efficient save data serialization
function serializeSave(saveData: SaveData): string {
  return JSON.stringify(saveData, (key, value) => {
    // Custom serialization for complex objects
    if (value instanceof Date) {
      return { __type: 'Date', value: value.toISOString() };
    }
    return value;
  });
}
```

## 🚀 Best Practices

### For Developers
- **State Design**: Keep game state serializable (no functions, DOM elements)
- **Version Planning**: Plan save compatibility when changing state structure
- **Testing**: Test saves at various points in your events
- **Description**: Provide meaningful auto-save descriptions

### For Players
- **Multiple Slots**: Use different save slots for different story paths
- **Before Choices**: Save before important decisions
- **Experimental Saves**: Use quick saves for experimentation
- **Backup**: Export saves for important progress

---

**Next**: Learn about [Custom Logic](Custom-Logic) integration and minigame development.