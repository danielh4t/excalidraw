# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
yarn start                    # Start dev server (excalidraw-app)
yarn test:app                 # Run tests in watch mode
yarn test:app --watch=false   # Run tests once
yarn test:app path/to/file    # Run specific test file
yarn test:update              # Run tests with snapshot updates
yarn test:typecheck           # TypeScript type checking
yarn test:code                # ESLint
yarn fix                      # Auto-fix formatting and linting
yarn build:app                # Build the app
yarn build:packages           # Build all packages (common, math, element, excalidraw)
```

## Project Structure

Excalidraw is a **Yarn workspaces monorepo** with clear separation between the library and app:

- **`packages/excalidraw/`** - Main React component library (`@excalidraw/excalidraw` on npm)
- **`excalidraw-app/`** - Full web application at excalidraw.com (uses the library)
- **`packages/common/`** - Shared utilities, constants, types (`@excalidraw/common`)
- **`packages/math/`** - 2D math primitives: vectors, points, curves (`@excalidraw/math`)
- **`packages/element/`** - Element manipulation logic (`@excalidraw/element`)
- **`packages/utils/`** - Export utilities (`@excalidraw/utils`)

### Package Dependencies

```
@excalidraw/common (base - no internal deps)
    ↓
@excalidraw/math (depends on common)
    ↓
@excalidraw/element (depends on common, math)
    ↓
@excalidraw/excalidraw (depends on all above)
```

### Key Architectural Patterns

- **State Management**: Jotai for editor state (`editor-jotai.ts`), app-specific state in `excalidraw-app/app-jotai.ts`
- **Path Aliases**: Internal packages use `@excalidraw/` imports resolved via `vitest.config.mts`
- **Dual Canvas**: Static canvas for rendering elements, interactive canvas for user interactions
- **Actions System**: User operations are defined as actions in `packages/excalidraw/actions/`

## Coding Guidelines

### TypeScript
- Prefer implementations without allocation where possible
- Opt for more performant solutions; trade RAM for fewer CPU cycles
- Use optional chaining (`?.`) and nullish coalescing (`??`)

### Math Code
- Always use types from `packages/math/src/types.ts` (Point, Vector, Line, Curve, etc.)
- Use `GlobalPoint` or `LocalPoint` instead of `{ x, y }` objects

### React
- Functional components with hooks only
- CSS modules for component styling
- Keep components small and focused

### Naming
- PascalCase: components, interfaces, type aliases
- camelCase: variables, functions, methods
- ALL_CAPS: constants

## Testing

Tests use Vitest with React Testing Library. Key test utilities in `packages/excalidraw/tests/`:
- `test-utils.ts` - Rendering helpers, `GlobalTestState`
- `helpers/ui.ts` - `Pointer` and `UI` helpers for simulating interactions
- `queries/` - Custom testing-library queries

Run `yarn test:app` after modifications to verify changes.
