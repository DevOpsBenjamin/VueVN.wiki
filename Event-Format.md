# ✍️ Event Format

Events are the building blocks of VueVN projects - they define interactive scenes, dialogues, and story progression using natural TypeScript patterns.

## 🎯 Event Structure

Every event is a TypeScript file exporting a `VNEvent` object:

```typescript
// projects/my-novel/events/bedroom/morning_routine.ts
export default {
  id: 'morning_routine',
  name: 'Morning Routine',
  async execute(engine, gameState) {
    // Your event logic here
  }
};
```

## 📋 VNEvent Interface

```typescript
interface VNEvent {
  id: string;                    // Unique identifier for jumping
  name: string;                  // Human-readable name for debugging
  conditions?: (state: GameState) => boolean;  // When event is available
  execute: (engine: EngineAPI, state: GameState) => Promise<void>;
}
```

## 🎮 Basic Event Example

```typescript
// projects/my-novel/events/start/intro.ts
export default {
  id: 'intro',
  name: 'Introduction',
  async execute(engine, gameState) {
    // Set the scene
    engine.setBackground('/assets/images/background/bedroom_morning.png');
    
    // Narration
    await engine.showText('You wake up to sunlight streaming through the window.');
    await engine.showText('Today feels different somehow...');
    
    // Character dialogue  
    await engine.showText('Good morning! Ready for school?', 'Mom');
    
    // Player choice
    const choice = await engine.showChoices([
      { text: 'Yes, I\'m ready!', id: 'ready', jump_id: 'school_day' },
      { text: 'Five more minutes...', id: 'tired', jump_id: 'oversleep' }
    ]);
    
    // Update state based on choice
    if (choice.id === 'ready') {
      gameState.player.energy = 100;
      gameState.flags.onTime = true;
    } else {
      gameState.player.energy = 50;
      gameState.flags.onTime = false;
    }
    
    // Continue story
    await engine.jump(choice.jump_id);
  }
};
```

## 🏗️ Event Organization

### File Structure
Events are organized by **location** for logical grouping:

```
events/
├── start/              # Opening events
│   ├── intro.ts
│   └── character_creation.ts
├── home/               # Home location events
│   ├── bedroom/
│   │   ├── wake_up.ts
│   │   └── night_scene.ts
│   ├── kitchen/
│   │   └── breakfast.ts
│   └── living_room/
│       └── tv_scene.ts
├── school/             # School location events
│   ├── entrance.ts
│   ├── classroom/
│   │   ├── math_class.ts
│   │   └── lunch_break.ts
│   └── after_school.ts
└── special/            # Special events
    ├── flashback.ts
    └── dream_sequence.ts
```

### Auto-Generated Index
The build system automatically creates event indexes:

```typescript
// src/generate/events.ts (auto-generated)
export const events = {
  start: {
    intro: () => import('../../projects/my-novel/events/start/intro'),
    character_creation: () => import('../../projects/my-novel/events/start/character_creation'),
  },
  home: {
    bedroom: {
      wake_up: () => import('../../projects/my-novel/events/home/bedroom/wake_up'),
      night_scene: () => import('../../projects/my-novel/events/home/bedroom/night_scene'),
    },
    // ... more events
  }
};
```

## 🎨 Visual Events

### Setting Backgrounds and Foregrounds

```typescript
export default {
  id: 'romantic_scene',
  name: 'Romantic Scene',
  async execute(engine, gameState) {
    // Set background
    engine.setBackground('/assets/images/background/sunset_park.png');
    
    // Add character sprite
    engine.setForeground('/assets/images/characters/alice_blushing.png');
    
    await engine.showText('The sunset paints everything in golden hues.', 'Narrator');
    await engine.showText('This moment feels perfect...', 'Alice');
    
    // Remove character for dramatic effect
    engine.clearForeground();
    
    await engine.showText('Alice walks closer to you.');
    
    // Continue story
    await engine.jump('confession_scene');
  }
};
```

### Visual Effects and Timing

```typescript
export default {
  id: 'dramatic_reveal',
  name: 'Dramatic Reveal', 
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/dark_room.png');
    
    await engine.showText('You hear footsteps in the darkness...');
    
    // Dramatic pause
    await engine.wait(2000);
    
    await engine.showText('Suddenly, the lights turn on!');
    
    // Quick background change for impact
    engine.setBackground('/assets/images/background/surprise_party.png');
    
    await engine.showText('SURPRISE!', 'Everyone');
    
    // Continue with party scene
    await engine.jump('birthday_party');
  }
};
```

## 🎯 Choice-Driven Events

### Basic Choices

```typescript
export default {
  id: 'study_decision',
  name: 'Study Decision',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/bedroom_evening.png');
    
    await engine.showText('You have a big test tomorrow. What should you do?');
    
    const choice = await engine.showChoices([
      { 
        text: 'Study hard all night', 
        id: 'study', 
        jump_id: 'all_night_study' 
      },
      { 
        text: 'Get some sleep instead', 
        id: 'sleep', 
        jump_id: 'good_night_sleep' 
      },
      { 
        text: 'Call a friend for help', 
        id: 'help', 
        jump_id: 'study_group',
        condition: () => gameState.relationships.bestFriend >= 50
      }
    ]);
    
    // Track choice for future consequences
    gameState.flags.studyChoice = choice.id;
    
    // Immediate state changes
    switch (choice.id) {
      case 'study':
        gameState.player.knowledge += 10;
        gameState.player.energy -= 20;
        break;
      case 'sleep':
        gameState.player.energy += 20;
        break;
      case 'help':
        gameState.relationships.bestFriend += 5;
        break;
    }
    
    await engine.jump(choice.jump_id);
  }
};
```

### Conditional Choices

```typescript
export default {
  id: 'shop_interaction',
  name: 'Shop Interaction',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/magic_shop.png');
    engine.setForeground('/assets/images/characters/shopkeeper.png');
    
    await engine.showText('Welcome to my shop! What interests you?', 'Shopkeeper');
    
    const choices = [
      { 
        text: 'Magic Sword (100 gold)', 
        id: 'sword', 
        jump_id: 'buy_sword',
        condition: () => gameState.player.gold >= 100
      },
      { 
        text: 'Health Potion (50 gold)', 
        id: 'potion', 
        jump_id: 'buy_potion',
        condition: () => gameState.player.gold >= 50
      },
      { 
        text: 'Ancient Tome (500 gold)', 
        id: 'tome', 
        jump_id: 'buy_tome',
        condition: () => gameState.player.gold >= 500 && gameState.player.level >= 5
      },
      { 
        text: 'Just browsing', 
        id: 'browse', 
        jump_id: 'browse_shop' 
      }
    ];
    
    const choice = await engine.showChoices(choices);
    
    // Handle purchase
    if (choice.id !== 'browse') {
      gameState.lastPurchase = choice.id;
    }
    
    await engine.jump(choice.jump_id);
  }
};
```

## 🎲 Custom Logic Integration

### Minigame Events

```typescript
export default {
  id: 'arcade_challenge',
  name: 'Arcade Challenge',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/arcade.png');
    
    await engine.showText('You approach the high-score machine.', 'Narrator');
    await engine.showText('Think you can beat my record?', 'Arcade Owner');
    
    // Run custom minigame
    const result = await engine.runCustomLogic('arcadeGame', {
      difficulty: gameState.player.skill,
      timeLimit: 60000
    });
    
    // Handle results
    if (result.score > gameState.records.arcadeHighScore) {
      gameState.records.arcadeHighScore = result.score;
      gameState.player.money += 100;
      
      await engine.showText('Incredible! New high score!', 'Arcade Owner');
      await engine.showText('Here\'s 100 coins as a reward!');
    } else {
      await engine.showText('Good try, but not quite there yet.', 'Arcade Owner');
    }
    
    await engine.jump('arcade_main');
  }
};
```

### Complex Interactive Sequences

```typescript
export default {
  id: 'cooking_lesson',
  name: 'Cooking Lesson',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/kitchen.png');
    
    await engine.showText('Let\'s learn to make the perfect pasta!', 'Chef');
    
    // Multi-step cooking process
    const steps = [
      {
        instruction: 'First, boil the water. When should you add salt?',
        choices: [
          { text: 'Right away', id: 'early', correct: false },
          { text: 'When it starts boiling', id: 'boiling', correct: true },
          { text: 'After adding pasta', id: 'late', correct: false }
        ]
      },
      {
        instruction: 'How long should we cook the pasta?',
        choices: [
          { text: 'Until very soft', id: 'overcooked', correct: false },
          { text: 'Al dente (firm)', id: 'aldente', correct: true },
          { text: 'Just 2 minutes', id: 'undercooked', correct: false }
        ]
      }
    ];
    
    let correctAnswers = 0;
    
    for (const step of steps) {
      await engine.showText(step.instruction, 'Chef');
      
      const choice = await engine.showChoices(step.choices.map(c => ({
        text: c.text,
        id: c.id,
        jump_id: 'continue' // We'll handle this inline
      })));
      
      const selectedChoice = step.choices.find(c => c.id === choice.id);
      if (selectedChoice?.correct) {
        correctAnswers++;
        await engine.showText('Perfect!', 'Chef');
      } else {
        await engine.showText('Not quite, but that\'s how we learn!', 'Chef');
      }
    }
    
    // Final result
    if (correctAnswers === steps.length) {
      gameState.player.cookingSkill += 10;
      await engine.showText('You\'re a natural chef!', 'Chef');
      await engine.jump('cooking_master');
    } else {
      gameState.player.cookingSkill += 5;
      await engine.showText('Keep practicing!', 'Chef');
      await engine.jump('cooking_novice');
    }
  }
};
```

## 📊 State Management Events

### Character Relationship Events

```typescript
export default {
  id: 'alice_heart_event',
  name: 'Alice Heart Event',
  conditions: (state) => state.relationships.alice >= 75,
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/school_rooftop.png');
    engine.setForeground('/assets/images/characters/alice_nervous.png');
    
    await engine.showText('Thanks for meeting me here...', 'Alice');
    await engine.showText('I wanted to talk to you about something important.');
    
    const choice = await engine.showChoices([
      { text: 'I\'m listening', id: 'listen', jump_id: 'alice_confession' },
      { text: 'Is everything okay?', id: 'concern', jump_id: 'alice_confession' }
    ]);
    
    // Both choices lead to same outcome but affect relationship points
    if (choice.id === 'concern') {
      gameState.relationships.alice += 5; // Extra points for showing concern
    }
    
    // Mark this important event as completed
    gameState.flags.heartEvents.alice = true;
    gameState.storyProgress.chapter = 'romance';
    
    await engine.jump(choice.jump_id);
  }
};
```

### Progress Tracking Events

```typescript
export default {
  id: 'chapter_transition',
  name: 'Chapter Transition',
  conditions: (state) => state.storyProgress.eventsCompleted >= 10,
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/sunset.png');
    
    await engine.showText('As the sun sets on another day...', 'Narrator');
    await engine.showText('You realize how much has changed since you arrived.');
    
    // Update chapter progress
    gameState.storyProgress.chapter = 'midgame';
    gameState.storyProgress.eventsCompleted = 0; // Reset for new chapter
    
    // Unlock new locations
    gameState.unlockedLocations.push('mysterious_forest');
    gameState.unlockedLocations.push('ancient_library');
    
    await engine.showText('New adventures await...');
    await engine.jump('chapter_2_start');
  }
};
```

## 🔍 Advanced Event Patterns

### Event Conditions

```typescript
export default {
  id: 'secret_event',
  name: 'Secret Event',
  // Complex condition checking
  conditions: (state) => {
    return state.player.level >= 10 &&
           state.flags.foundSecretKey &&
           state.relationships.mysterious_girl >= 50 &&
           state.currentTime >= 22; // After 10 PM
  },
  async execute(engine, gameState) {
    // This event only triggers when all conditions are met
    await engine.showText('The secret door finally opens...');
    await engine.jump('secret_area');
  }
};
```

### Event Chaining

```typescript
// events/sequences/morning_routine_part1.ts
export default {
  id: 'morning_routine_part1',
  name: 'Morning Routine - Part 1',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/bedroom.png');
    
    await engine.showText('Your alarm goes off at 7 AM.');
    
    const choice = await engine.showChoices([
      { text: 'Get up immediately', id: 'up', jump_id: 'morning_routine_part2a' },
      { text: 'Hit snooze', id: 'snooze', jump_id: 'morning_routine_part2b' }
    ]);
    
    gameState.morningChoice = choice.id;
    await engine.jump(choice.jump_id);
  }
};
```

### Dynamic Event Generation

```typescript
export default {
  id: 'random_encounter',
  name: 'Random Encounter',
  async execute(engine, gameState) {
    engine.setBackground('/assets/images/background/forest_path.png');
    
    // Determine encounter based on player stats and random chance
    const encounters = [
      { 
        id: 'friendly_merchant', 
        weight: 30,
        condition: () => gameState.player.money > 0 
      },
      { 
        id: 'wild_animal', 
        weight: 25,
        condition: () => gameState.player.level >= 3 
      },
      { 
        id: 'mysterious_stranger', 
        weight: 20,
        condition: () => gameState.flags.questActive 
      },
      { 
        id: 'treasure_chest', 
        weight: 15,
        condition: () => gameState.player.luck >= 50 
      },
      { 
        id: 'nothing', 
        weight: 10,
        condition: () => true 
      }
    ];
    
    // Filter valid encounters and select randomly
    const validEncounters = encounters.filter(e => e.condition());
    const totalWeight = validEncounters.reduce((sum, e) => sum + e.weight, 0);
    
    let random = Math.random() * totalWeight;
    let selectedEncounter = validEncounters[0];
    
    for (const encounter of validEncounters) {
      random -= encounter.weight;
      if (random <= 0) {
        selectedEncounter = encounter;
        break;
      }
    }
    
    await engine.jump(selectedEncounter.id);
  }
};
```

## 💡 Best Practices

### Event Design
- **Single Purpose**: Each event should have one clear purpose
- **Meaningful Choices**: Ensure choices have consequences
- **State Consistency**: Always update game state appropriately
- **Error Handling**: Use conditions to prevent impossible events

### Code Organization
- **Logical Grouping**: Group related events by location or theme
- **Consistent Naming**: Use descriptive, consistent naming conventions
- **Documentation**: Add comments for complex logic
- **Reusability**: Extract common patterns into utility functions

### Performance
- **Asset Preloading**: Reference assets that will be used
- **State Efficiency**: Avoid unnecessary state changes
- **Memory Management**: Clean up resources in long events

---

**Next**: Master the complete [Engine API](Engine-API) for advanced event development.
