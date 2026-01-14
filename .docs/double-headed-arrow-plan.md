# Double-Headed Arrow Feature Implementation Plan

## Summary
Add a quick toggle button to create double-headed arrows by applying the end arrowhead style to both ends.

## Files to Modify

| File | Change |
|------|--------|
| `packages/excalidraw/actions/actionProperties.tsx` | Add toggle button in arrowhead panel |
| `packages/excalidraw/components/icons.tsx` | Add DoubleArrowheadIcon |
| `packages/excalidraw/locales/en.json` | Add i18n label |

## Implementation

### 1. Add Icon (`packages/excalidraw/components/icons.tsx`)

Add a double-arrow icon (arrows pointing both directions):
```tsx
export const DoubleArrowheadIcon = createIcon(
  <g>
    <path d="M4 12 L8 8 M4 12 L8 16 M20 12 L16 8 M20 12 L16 16 M5 12 H19"
          stroke="currentColor" strokeWidth="1.5" fill="none" strokeLinecap="round"/>
  </g>,
  { width: 24, height: 24 }
);
```

### 2. Add i18n (`packages/excalidraw/locales/en.json`)

In the `labels` section:
```json
"arrowhead_both": "Double-headed"
```

### 3. Add Toggle Button (`packages/excalidraw/actions/actionProperties.tsx`)

In `actionChangeArrowhead.PanelComponent` (line ~1668), modify the panel to add a toggle:

```tsx
PanelComponent: ({ elements, appState, updateData, app }) => {
  const isRTL = getLanguage().rtl;

  // Get current arrowhead values
  const startValue = getFormValue<Arrowhead | null>(
    elements, app,
    (el) => isLinearElement(el) && canHaveArrowheads(el.type) ? el.startArrowhead : appState.currentItemStartArrowhead,
    true, appState.currentItemStartArrowhead
  );
  const endValue = getFormValue<Arrowhead | null>(
    elements, app,
    (el) => isLinearElement(el) && canHaveArrowheads(el.type) ? el.endArrowhead : appState.currentItemEndArrowhead,
    true, appState.currentItemEndArrowhead
  );

  const isDoubleHeaded = startValue === endValue && startValue !== null;

  return (
    <fieldset>
      <legend>{t("labels.arrowheads")}</legend>
      <div className="iconSelectList buttonList">
        <IconPicker label="arrowhead_start" ... />

        {/* NEW: Double-headed toggle button */}
        <button
          className={`double-arrowhead-toggle ${isDoubleHeaded ? "active" : ""}`}
          title={t("labels.arrowhead_both")}
          onClick={() => {
            if (isDoubleHeaded) {
              updateData({ position: "start", type: null });
            } else {
              updateData({ position: "start", type: endValue || "arrow" });
            }
          }}
        >
          <DoubleArrowheadIcon />
        </button>

        <IconPicker label="arrowhead_end" ... />
      </div>
    </fieldset>
  );
}
```

### 4. Add Styling (optional, in `packages/excalidraw/css/styles.scss`)

```scss
.double-arrowhead-toggle {
  // Match existing iconSelectList button styles
  &.active {
    background: var(--color-primary);
  }
}
```

## Behavior

| State | Action | Result |
|-------|--------|--------|
| Single-headed (start=null) | Click toggle | start = end arrowhead style |
| Double-headed (start=end) | Click toggle | start = null |
| End is null | Click toggle | start = "arrow" (fallback) |

## Persistence
No changes needed - `startArrowhead` and `endArrowhead` are already serialized/restored correctly.

## Verification

1. **Manual testing**:
   - `yarn start`
   - Create arrow → verify single-headed by default
   - Click double-arrow toggle → verify both ends have arrowheads
   - Click again → verify start arrowhead removed
   - Change end style → toggle → verify start matches
   - Save/load file → verify persistence

2. **Automated tests**:
   ```bash
   yarn test:typecheck
   yarn test:app
   ```
