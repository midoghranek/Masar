# Design system foundations

MASAR uses a neutral civic palette with readable, calm hierarchy. Use safety colors only where they convey an established function, accompanied by text or icon labels. Design in semantic roles so regional or brand choices do not change status meaning.

| Token group | Proposed values or behavior |
|---|---|
| Surface | Page #F7F9FC, panel #FFFFFF, standard text #18263A, subdued text #46556A, border #68798E |
| Action | Primary background #135E55 and text #FFFFFF, focus ring #214FAD on neutral surfaces |
| Status | Success #146044, warning #714700, error #A21E2E on white or separately verified pale fills |
| Space | 4, 8, 12, 16, 24, 32 and 48 CSS px; controls use 44 CSS px primary hit area |
| Type | IBM Plex Sans Arabic for Arabic-first UI; IBM Plex Sans or system fallback for English. Test script coverage, font license and budget before bundling. |
| Scale | Body and form fields 16 CSS px, small label 14 CSS px, page title 28–32 CSS px, Arabic line height around 1.6 |
| Motion | Minimal transitions under 200 ms. Respect reduced motion and avoid motion for verification changes. |

Values are initial implementation recommendations. Verify all token pairs in their actual states with W3C contrast calculations before sign-off. Use one established icon set with license recorded in dependencies. Draw custom hazard glyphs only if existing safe icons are ambiguous. Ensure target area and tooltip copy appear with icon-only controls.

## Component contract

- Button and link differentiate navigation from mutation, expose visible keyboard focus and stable pending text, and prevent duplicate submit without blocking recovery.
- Input displays label, helper, error, optionality and accepted format. Never encode instructions only in placeholders.
- Status chip includes a stable semantic label, and public chips describe verified condition and validity.
- Map legend lists symbol, label and explanation in the same order as filters. List card shows category, approximate road name and check date.
- Dialogs trap focus, have a labeled close control, provide a secondary exit and return focus to the trigger. Reserve modal dialogs for reversible or explicitly confirmed high-impact actions.
