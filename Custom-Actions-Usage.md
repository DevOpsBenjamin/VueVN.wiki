# 🎨 Custom Actions Usage Guide

The `runCustom` API provides an extensible system for custom functionality in VueVN events.

## 🚀 **Basic Usage**

```typescript
async execute(engine: EngineAPI, state: GameState) {
  // Simple custom actions
  await engine.runCustom({ 
    id: 'wait', 
    args: { duration: 2000 } 
  });
  
  await engine.runCustom({ 
    id: 'setFlag', 
    args: { flag: 'tutorial_complete', value: true } 
  });
  
  // Background and visual effects
  await engine.runCustom({ 
    id: 'setBackground', 
    args: { image: 'sunset.jpg', transition: 'fade' } 
  });
  
  await engine.runCustom({ 
    id: 'shake', 
    args: { intensity: 'strong', duration: 1000 } 
  });
}
```

## 🎵 **Built-in Custom Actions**

### **System Actions**
- `wait` - Pause execution
- `log` - Debug logging

### **Visual Effects**
- `setBackground` - Change background image
- `fadeBackground` - Fade between backgrounds  
- `shake` - Screen shake effect
- `flash` - Screen flash effect

### **Audio**
- `playSound` - Play sound effect
- `playMusic` - Play background music
- `stopMusic` - Stop current music

### **State Management**
- `setFlag` - Set game flags
- `incrementStat` - Modify numeric stats
- `advanceTime` - Progress game time

### **Interactive**
- `runMinigame` - Launch minigames

## 🛠️ **Usage Examples**

### **Time & Atmosphere**
```typescript
// Morning transition
await engine.runCustom({ id: 'setBackground', args: { image: 'sunrise.jpg' } });
await engine.runCustom({ id: 'playMusic', args: { music: 'peaceful_morning.mp3' } });
await engine.runCustom({ id: 'advanceTime', args: { hours: 1 } });
```

### **Dramatic Effects**
```typescript
// Thunder strike scene
await engine.runCustom({ id: 'playSound', args: { sound: 'thunder.wav' } });
await engine.runCustom({ id: 'flash', args: { color: 'white', duration: 200 } });
await engine.runCustom({ id: 'shake', args: { intensity: 'medium' } });
```

### **Minigame Integration**
```typescript
await engine.showText("Time for a cooking challenge!");
const result = await engine.runCustom({ 
  id: 'runMinigame', 
  args: { type: 'cooking', difficulty: 'easy' } 
});

if (result.success) {
  await engine.showText("Perfect! The dish is delicious!");
  state.flags.cooking_expert = true;
} else {
  await engine.showText("Oops... maybe next time!");
}
```

### **Advanced State Management**
```typescript
// Bulk stat updates
await engine.runCustom({ 
  id: 'incrementStat', 
  args: { stat: 'player.energy', amount: -10 } 
});

await engine.runCustom({ 
  id: 'setFlag', 
  args: { flag: 'visited_cafe_today', value: true } 
});
```

## 🔧 **Non-blocking Actions**

```typescript
// Fire and forget (don't wait)
await engine.runCustom({ 
  id: 'playSound', 
  args: { sound: 'ambient.wav', loop: true },
  blocking: false 
});

// Continue immediately while sound plays
await engine.showText("You continue your journey...");
```

## ⚠️ **Error Handling**

```typescript
try {
  await engine.runCustom({ id: 'unknownAction', args: {} });
} catch (error) {
  console.error('Custom action failed:', error.message);
  // Fallback behavior
}
```

## 🎯 **Custom Registration (Advanced)**

For project-specific custom actions, you can register them in your project's initialization:

```typescript
// Register custom action for this project
customRegistry.register('specialEffect', async (args, engine, state) => {
  // Your custom logic here
  await engine.showText("Special effect triggered!");
  state.flags.special_seen = true;
});

// Use in events
await engine.runCustom({ 
  id: 'specialEffect', 
  args: { power: 'maximum' } 
});
```

## 📝 **Best Practices**

1. **Descriptive IDs**: Use clear action names like `fadeToBlack` not `f2b`
2. **Type Safety**: Use well-structured `args` objects
3. **Error Handling**: Wrap risky custom actions in try-catch
4. **Performance**: Use `blocking: false` for background effects
5. **Testing**: Always test custom actions thoroughly

This system provides infinite extensibility while maintaining the clean, awaitable API style of VueVN!