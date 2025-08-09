Events define interactive scenes or actions. Each event file exports a
typed object implementing the `VNEvent` interface.

```typescript
import type { VNEvent } from '@/engine/runtime/types';

const wakeUp: VNEvent = {
  id: 'wake_up',
  name: 'Wake Up',
  conditions: (state) => state.chapter === 1 && !state.flags.wokeUp,
  async execute(engine, state) {
    await engine.showText('You slowly open your eyes...');
    state.flags.wokeUp = true;
  },
};

export default wakeUp;
```

## Fields

- **id**: Unique identifier.
- **name**: Human-readable name.
- **conditions(state)**: Function returning `true` when the event is
  available.
- **execute(engine, state)**: Async function running the event logic.

## Tips

- Place events under `projects/<name>/events/<location>/`.
- Use state flags to track progress.
- Keep logic modular for reusability.
