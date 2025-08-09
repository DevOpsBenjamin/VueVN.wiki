Events receive an `engine` instance in their `execute` function. Use this
object to interact with the visual novel engine.

| Call                                 | Description                                         |
| ------------------------------------ | --------------------------------------------------- |
| `engine.setBackground(path)`         | Change the background image.                        |
| `engine.setForeground(path)`         | Overlay an image in front of the background.        |
| `await engine.showText(text, from?)` | Display dialogue or narration.                      |
| `await engine.showChoices(choices)`  | Present choices and resolve with the selected `id`. |

```ts
import type { VNEvent } from '../src/engine/runtime/types';

export const wakeUp: VNEvent = {
  id: 'wake-up',
  name: 'Wake Up',
  async execute(engine, state) {
    engine.setBackground('bedroom/day.png');
    await engine.showText('You slowly open your eyes...');
    const choice = await engine.showChoices([
      { id: 'get-up', text: 'Get out of bed' },
      { id: 'sleep', text: 'Go back to sleep' },
    ]);
    // handle choice and update state
  },
};
```
