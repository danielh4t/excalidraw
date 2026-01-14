# Double-Headed Arrow Feature

Adds a toggle button to create arrows with arrowheads on both ends.

## What was added

- Toggle button between start/end arrowhead pickers
- Copies end arrowhead style to start (or clears if already double-headed)
- Live sync: changing end style auto-updates start when in double-headed mode

## Files changed

- `packages/excalidraw/components/icons.tsx` - DoubleArrowheadIcon
- `packages/excalidraw/actions/actionProperties.tsx` - Toggle button logic
- `packages/excalidraw/css/styles.scss` - Button styling
- `packages/excalidraw/locales/en.json` - "Double-headed" label

## Run the project

```bash
yarn install
yarn start
```

## Test

```bash
yarn test:app
yarn test:typecheck
```
