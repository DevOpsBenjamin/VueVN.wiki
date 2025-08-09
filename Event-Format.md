# Event Format

Events define interactive scenes or actions. Each event file exports an
object with specific fields.

```javascript
export default {
  id: 'wake_up',
  name: 'Wake Up',
  conditions: (state) => state.chapter === 1 && !state.flags.wokeUp,
  async execute(engine, state) {
    await engine.showText('You slowly open your eyes...');
    state.flags.wokeUp = true;
  },
};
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

## Related Pages

- [Project Structure](Project-Structure.md)
- [Installation](Installation.md)
