# Project Structure

VueVN separates engine code from project content for clarity and
customization.

```
src/
├── editor/        # Development-only editor
├── engine/        # Core engine (do not modify)
├── generate/      # Auto-generated files
└── main.js        # Application entry

projects/
└── my-visual-novel/
    ├── events/    # Game events organized by location
    ├── assets/    # Images, sounds, etc.
    ├── stores/    # Optional game state
    ├── menu/      # Optional custom menus
    └── config.json
```

## Plugin System

Override core components by mirroring paths inside your project:

```
projects/my-visual-novel/engine/core/...
```

Higher priority files in a project replace those in `engine/core/`.

## See Also

- [Installation](Installation.md)
- [Event Format](Event-Format.md)
