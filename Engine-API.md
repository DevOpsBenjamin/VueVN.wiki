Events receive an `engine` instance implementing the `EngineAPI` interface. This provides all methods needed for visual novel development.

## 🎨 Visual Methods

### `engine.setBackground(path: string): void`
Change the background image displayed behind all other elements.

```typescript
engine.setBackground('/assets/images/background/bedroom_day.png');
```

### `engine.setForeground(path: string): void`
Set a foreground image that displays above the background but below dialogue.

```typescript
engine.setForeground('/assets/images/cg/special_scene.png');
```

### `engine.clearForeground(): void`
Remove the current foreground image.

```typescript
engine.clearForeground();
```

## 💬 Dialogue Methods

### `await engine.showText(text: string, speaker?: string): Promise<void>`
Display dialogue or narration text. Waits for user interaction to continue.

```typescript
// Narration (no speaker)
await engine.showText('The sun rises over the quiet town.');

// Character dialogue
await engine.showText('Good morning! How are you today?', 'Alice');

// Support for rich formatting
await engine.showText('This is **bold** and *italic* text!', 'Narrator');
```

**Parameters:**
- `text` - The dialogue text to display (supports markdown formatting)
- `speaker` - Optional character name to display

**Behavior:**
- Text displays in the dialogue box with speaker name
- User must click or press key to advance
- Automatically adds to history for go back/forward navigation

## 🎯 Choice Methods

### `await engine.showChoices(choices: Choice[]): Promise<ChoiceResult>`
Present interactive choices to the player and wait for selection.

```typescript
const choice = await engine.showChoices([
  { 
    text: 'Go to school', 
    id: 'school',
    jump_id: 'school_entrance' 
  },
  { 
    text: 'Stay home', 
    id: 'home',
    jump_id: 'home_morning',
    condition: () => gameState.flags.sick === true
  },
  { 
    text: 'Visit the park', 
    id: 'park',
    jump_id: 'park_morning'
  }
]);

// Handle the result
if (choice.id === 'school') {
  gameState.location = 'school';
}

// Automatically jump to the specified event
await engine.jump(choice.jump_id);
```

**Choice Interface:**
```typescript
interface Choice {
  text: string;           // Display text for the choice
  id: string;            // Unique identifier
  jump_id: string;       // Event to jump to when selected
  condition?: () => boolean; // Optional condition to show choice
}
```

**Returns:** `ChoiceResult` with the selected choice data.

## 🎲 Custom Logic Methods

### `await engine.runCustomLogic(type: string, args: any): Promise<any>`
Execute custom minigames or complex interactive elements.

```typescript
// Run a timing minigame
const result = await engine.runCustomLogic('timingGame', {
  difficulty: 2,
  timeLimit: 5000
});

if (result.success) {
  gameState.player.money += 100;
  await engine.showText('Great job! You earned 100 coins!');
} else {
  await engine.showText('Better luck next time...');
}

// Custom logic examples
const dialogueResult = await engine.runCustomLogic('customDialogue', {
  npc: 'shopkeeper',
  items: ['sword', 'potion', 'map']
});

const puzzleResult = await engine.runCustomLogic('puzzleGame', {
  type: 'sliding',
  size: 3
});
```

**Purpose**: Integrate complex interactive elements that require custom Vue components or game logic while maintaining perfect save/load and history compatibility.

## 🔄 Navigation Methods

### `await engine.jump(eventId: string): Promise<void>`
Jump to another event by ID. This is how events connect to create story flow.

```typescript
// Jump to a specific event
await engine.jump('bedroom_morning');

// Jump based on conditions
if (gameState.flags.hasKey) {
  await engine.jump('unlock_door');
} else {
  await engine.jump('door_locked');
}
```

### `await engine.wait(milliseconds: number): Promise<void>`
Pause execution for a specified duration.

```typescript
// Brief pause for dramatic effect
await engine.wait(1000);
await engine.showText('...suddenly...');

// Longer pause
await engine.wait(3000);
await engine.showText('Time passes...');
```

**Note**: In development mode (`npm run dev`), waits are reduced for faster testing.

## 🎵 Audio Methods

### `engine.playSound(path: string, loop?: boolean): void`
Play a sound effect or background music.

```typescript
// Sound effect
engine.playSound('/assets/sounds/door_open.mp3');

// Background music (looping)
engine.playSound('/assets/sounds/peaceful_theme.mp3', true);
```

### `engine.stopSound(): void`
Stop all currently playing audio.

```typescript
engine.stopSound();
```

## 📊 State Access

### `gameState: GameState`
Access and modify the game state directly within events.

```typescript
// Read state
if (gameState.player.level >= 5) {
  await engine.showText('You are now experienced enough!');
}

// Modify state
gameState.player.money += 50;
gameState.flags.metAlice = true;
gameState.inventory.push('mysterious_key');

// Complex state changes
gameState.relationships.alice = Math.min(
  gameState.relationships.alice + 10, 
  100
);
```

**Important**: State changes are automatically tracked for save/load and history navigation.

## 🔍 Complete Example

```typescript
export default {
  id: 'morning_routine',
  name: 'Morning Routine',
  async execute(engine, gameState) {
    // Set the scene
    engine.setBackground('/assets/images/bedroom_morning.png');
    
    // Narration
    await engine.showText('You wake up to sunlight streaming through the window.');
    
    // Character appears
    engine.setForeground('/assets/images/characters/alice_happy.png');
    
    // Dialogue with character
    await engine.showText('Good morning! Ready for our adventure?', 'Alice');
    
    // Player choice
    const choice = await engine.showChoices([
      { text: 'Yes, let\'s go!', id: 'excited', jump_id: 'adventure_start' },
      { text: 'I need coffee first...', id: 'sleepy', jump_id: 'kitchen_scene' }
    ]);
    
    // Update relationship based on choice
    if (choice.id === 'excited') {
      gameState.relationships.alice += 5;
    }
    
    // Custom minigame
    if (gameState.flags.hasMinigame) {
      const result = await engine.runCustomLogic('morningQuiz', { difficulty: 1 });
      if (result.score > 80) {
        gameState.player.intelligence += 1;
      }
    }
    
    // Clear foreground before jumping
    engine.clearForeground();
    
    // Continue story
    await engine.jump(choice.jump_id);
  }
};
```

---

**Next**: Learn about the [Save System](Save-System) and how mid-event saves work.
```
