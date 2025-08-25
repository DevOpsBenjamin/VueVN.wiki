# 📖 Engine API

The Engine API provides methods for creating interactive visual novel events. These are the ONLY methods available in the actual VueVN engine.

## 🎯 EngineAPI Interface

```typescript
interface EngineAPI {
  // Display text and wait for user to continue
  showText(text: string, from?: string): Promise<void>;
  
  // Show choices and wait for user selection
  showChoices(choices: Array<Choice>): Promise<void>;
  
  // Set foreground image (non-blocking)  
  setForeground(imagePath: string): void;
}
```

## 💬 Text Display

### `await engine.showText(text: string, from?: string)`

Displays text in the dialogue box and waits for user input to continue.

```typescript
// Narration (no character name)
await engine.showText("The sun rises over the quiet village.");

// Character dialogue
await engine.showText("Good morning! How are you today?", "Alice");
```

**Parameters:**
- `text` - The dialogue text to display
- `from` - Optional character name to show

**Behavior:**
- Text appears in the dialogue box
- User clicks or presses key to advance
- Adds to history for back/forward navigation

## 🎯 Choice System

### `await engine.showChoices(choices: Array<Choice>)`

Displays numbered choices and waits for user selection.

```typescript
await engine.showChoices([
  { text: "Go to school", branch: "school_path" },
  { text: "Stay home", branch: "home_path" },
  { text: "Visit the park", branch: "park_path" }
]);
```

**Choice Interface:**
```typescript
interface Choice {
  text: string;    // Text shown to player
  branch: string;  // Branch ID to execute when selected
}
```

**How it works:**
1. Choices appear as numbered buttons (1, 2, 3...)
2. User clicks choice or presses number key
3. Engine finds matching branch in event's `branches` object
4. Executes the branch's `execute()` function

## 🏗️ Branch System

Branches define what happens when a choice is selected:

```typescript
export default {
  id: 'morning_choice',
  name: 'Morning Choice',
  // ... other event properties
  
  async execute(engine, state) {
    await engine.showText("What do you want to do this morning?");
    await engine.showChoices([
      { text: "Get breakfast", branch: "breakfast" },
      { text: "Go back to sleep", branch: "sleep" }
    ]);
  },
  
  branches: {
    breakfast: {
      async execute(engine, state) {
        state.player.energy += 10;
        await engine.showText("You eat a healthy breakfast and feel energized!");
        // Continue with more story...
      }
    },
    
    sleep: {
      async execute(engine, state) {
        state.player.energy += 5;
        await engine.showText("You sleep for another hour and feel rested.");
        // Continue with more story...
      }
    }
  }
};
```

## 🎨 Visual Methods

### `engine.setForeground(imagePath: string)`

Sets a foreground image overlay (non-blocking).

```typescript
engine.setForeground('/assets/images/characters/alice_happy.png');
await engine.showText("Alice appears with a big smile.", "Alice");
```

## 🎨 Background Images

Background images are handled automatically by the location system. Each event has a `foreground` property that sets the base event image when the event loads.

```typescript
const myEvent: VNEvent = {
  id: 'bedroom_morning',
  name: 'Bedroom Morning',
  foreground: 'assets/images/background/bedroom/morning.png', // This sets the background
  // ... rest of event
};
```

## 📊 State Management

Events have direct access to the game state:

```typescript
async execute(engine, state) {
  // Read state
  if (state.flags.metAlice) {
    await engine.showText("Nice to see you again!");
  } else {
    await engine.showText("Hello, I'm Alice!");
    state.flags.metAlice = true;
  }
  
  // Modify player stats
  state.player.name = "Hero";
  
  // Change location
  state.location_id = "school";
  
  // Set time
  state.gameTime.hour = 14;
  state.gameTime.day = 2;
}
```

## 🔍 Complete Example

Here's a real example from the sample project:

```typescript
// From projects/sample/events/start/intro.ts (actual code)
import { bedroom } from '@/generate/locations';
import type { VNEvent } from '@/generate/types';

const intro: VNEvent = {
  id: 'intro',
  name: 'Introduction',
  foreground: 'assets/images/background/intro/hall.png',
  conditions: () => true,
  unlocked: () => true,
  locked: (state) => state.flags.introSeen, 
  
  async execute(engine, state) {
    const multiline_text = `Welcome to VueVN game sample!
This project is to help developer of game to understand the structure of the game.
You can either start directly or learn about the framework`;
    await engine.showText(multiline_text);
    await engine.showChoices([
      { text: 'Start the adventure', branch: 'start_adventure' },
      { text: 'Learn more about VueVN', branch: 'learn_more' },
      { text: 'Debug MiniGame', branch: 'debug_minigame' },
    ]);
  },

  branches: {
    start_adventure: {
      async execute(engine, state) {    
        state.flags.introSeen = true;
        state.location_id = bedroom.id;
        await engine.showText("Great! Let's begin your adventure.");
        await engine.showText("You head to your bedroom to start your journey.");
      }
    },
    
    learn_more: {
      async execute(engine, state) {        
        await engine.showText("VueVN is a powerful TypeScript-based visual novel engine.");
        await engine.showText("It is build to kinda mimic renpy features.");
        await engine.showText("It supports branching storylines, custom logic, and mini-games!");
        await engine.showText("You can now read about key binding or start your adventure.");
        await engine.showChoices([
          { text: 'Start the adventure', branch: 'start_adventure' },
          { text: 'Learn about KeyBinding', branch: 'learn_key' },
        ]);
      }
    },
    
    debug_minigame: {
      async execute(engine, state) {
        await engine.showText("Starting debug minigame...");
        // Custom logic calls are commented out - not ready yet
      }
    }
  }
};

export default intro;
```

## 🚫 What Does NOT Exist

The following features were in outdated docs but **do not actually exist**:

- `engine.jump()` - Event jumping is not implemented
- `engine.runCustom()` - Custom logic system is not ready
- `engine.wait()` - No timing delays
- Sound/music methods  
- Animation systems
- Rich text formatting
- Advanced character management
- Complex visual effects
- Asset preloading methods

## 💡 Development Tips

- Keep events simple and focused
- Use branches for all choice consequences
- Modify `state` directly for persistence
- Test choices by pressing number keys
- Use browser dev tools to inspect state

---

**Next**: Learn how [Save System](Save-System) preserves your game progress.