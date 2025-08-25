# ✍️ Event Format

Events are the core building blocks of VueVN. They define interactive scenes using a simple TypeScript structure based on the actual codebase.

## 🎯 VNEvent Interface

Every event follows this exact interface from the source code:

```typescript
interface VNEvent {
  id: string;                                           // Unique identifier
  name: string;                                         // Display name
  foreground: string;                                   // Image path for event
  conditions: (state: GameState) => boolean;           // When event appears
  unlocked: (state: GameState) => boolean;             // When event is available
  locked: (state: GameState) => boolean;               // When event is locked out
  draw?: (engine: EngineAPI, state: GameState) => void; // Optional draw function
  execute: (engine: EngineAPI, state: GameState) => Promise<void>; // Main event code
  branches?: Record<string, Branch>;                   // Choice branches
}
```

## 🔍 Real Example from Sample Project

Here's the actual intro event from `projects/sample/events/start/intro.ts`:

```typescript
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

## 🏗️ Event Structure Breakdown

### Basic Properties

```typescript
{
  id: 'morning_scene',           // Must be unique across all events
  name: 'Morning Scene',         // Human-readable name for debugging
  foreground: '/assets/bg.png',  // Background image for this event
```

### State Functions

```typescript
  // When this event should appear in available events
  conditions: (state) => state.location_id === 'bedroom',
  
  // When player can actually select this event  
  unlocked: (state) => state.flags.hasKey,
  
  // When event should be hidden (takes precedence)
  locked: (state) => state.flags.alreadyWokeUp,
```

### Main Execution

```typescript
  async execute(engine, state) {
    // Show text and wait for user input
    await engine.showText("You wake up in your bedroom.");
    await engine.showText("What would you like to do?", "Narrator");
    
    // Present choices to player
    await engine.showChoices([
      { text: "Get dressed", branch: "get_dressed" },
      { text: "Stay in bed", branch: "stay_bed" }
    ]);
  },
```

### Choice Branches

```typescript
  branches: {
    get_dressed: {
      async execute(engine, state) {
        state.player.dressed = true;
        await engine.showText("You get dressed and feel ready for the day.");
      }
    },
    
    stay_bed: {
      async execute(engine, state) {
        state.player.energy += 10;
        await engine.showText("You decide to rest a bit longer.");
      }
    }
  }
}
```

## 📂 File Organization

Events are organized by location in the projects directory:

```
projects/my-game/events/
├── start/
│   └── intro.ts
├── bedroom/  
│   ├── morning/
│   │   └── wake_up.ts
│   └── evening/
│       └── bedtime.ts
├── school/
│   ├── entrance.ts
│   └── classroom.ts
└── special/
    └── dream_sequence.ts
```

## 🔄 Event State Management

### Event Lifecycle

1. **Conditions Check** - `conditions()` determines if event should be considered
2. **Unlock Check** - `unlocked()` determines if player can access it  
3. **Lock Check** - `locked()` can override and hide the event
4. **Execution** - `execute()` runs the main event code
5. **Branch Selection** - User chooses branch, executes branch code

### State Modifications

Events can freely modify the game state:

```typescript
async execute(engine, state) {
  // Modify flags
  state.flags.metCharacter = true;
  state.flags.completedQuest = false;
  
  // Change location
  state.location_id = 'school';
  
  // Update time  
  state.gameTime.day += 1;
  
  // Modify player
  state.player.name = "New Name";
  
  // Add custom properties
  state.customData = { score: 100 };
}
```

## 🎨 Visual Elements

### Background Images

The `foreground` property sets the background image:

```typescript
{
  id: 'sunset_scene',
  foreground: 'assets/images/background/sunset.png',
  // ...
}
```

### Background Images

Background images are set by the `foreground` property and cannot be changed during event execution. The background is determined by the event definition only:

```typescript
// Background is set once when event loads
const myEvent: VNEvent = {
  id: 'bedroom_morning',
  foreground: 'assets/images/background/bedroom/morning.png', // Fixed background
  // ...
};
```

### Character Sprites

Use `setForeground()` for character images:

```typescript
async execute(engine, state) {
  engine.setForeground('/assets/images/characters/alice.png');
  await engine.showText("Hello there!", "Alice");
}
```

## 🔀 Advanced Choice Patterns

### Conditional Choices

Branches can show different choices based on state:

```typescript
async execute(engine, state) {
  await engine.showText("What should you do?");
  
  const choices = [
    { text: "Go home", branch: "go_home" }
  ];
  
  // Add conditional choice
  if (state.flags.hasKey) {
    choices.push({ text: "Use the key", branch: "use_key" });
  }
  
  if (state.player.money >= 100) {
    choices.push({ text: "Buy something", branch: "buy_item" });
  }
  
  await engine.showChoices(choices);
}
```

### Looping Choices

Branches can loop back to show choices again:

```typescript
branches: {
  main_menu: {
    async execute(engine, state) {
      await engine.showText("What would you like to do?");
      await engine.showChoices([
        { text: "Check inventory", branch: "inventory" },
        { text: "Continue story", branch: "continue" }
      ]);
    }
  },
  
  inventory: {
    async execute(engine, state) {
      await engine.showText("You have: sword, potion, map");
      // Loop back to main menu
      await engine.showChoices([
        { text: "Back to menu", branch: "main_menu" }
      ]);
    }
  }
}
```

## 📊 Game State Structure

The GameState interface from the actual code:

```typescript
interface GameState {
  player: { name: string };                    // Player info
  location_id: string;                         // Current location
  gameTime: {                                  // Game time
    day: number;
    month: number; 
    year: number;
  };
  flags: Record<string, any>;                  // Story flags
  [key: string]: any;                          // Custom properties
}
```

## 🚫 What Does NOT Work

Based on the actual codebase, these features from old docs **do not exist**:

- `engine.wait()` - No timing delays
- `engine.playSound()` - No audio system
- Complex animations or effects
- Rich text formatting in dialogue
- Advanced character management
- `jump_id` in choices (use branches instead)
- Automatic event chaining

## 💡 Best Practices

### Event Design
- Keep each event focused on one scene or interaction
- Use descriptive IDs that match the file name
- Set appropriate conditions, unlocked, and locked functions
- Always test your branches work correctly

### State Management
- Use `state.flags` for story progress tracking
- Use `state.location_id` to control which events appear
- Time-based conditions should be checked in event `conditions()`, not in `locked()/unlocked()` 
- Keep state modifications in branches, not main execute

### File Organization
- Group related events by location
- Use subdirectories for complex locations
- Name files clearly (wake_up.ts, not event1.ts)
- Export events as default exports

---

**Next**: See all available methods in the [Engine API](Engine-API) reference.