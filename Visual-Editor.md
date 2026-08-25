# Visual Editor

Each Orbit card and the Orbit Status Badge include a visual editor. Most configuration can be completed without writing YAML.

YAML remains useful for:

- Large grouped cards
- Complex popup content
- Advanced Browser Mod actions
- Templates
- Advanced SVG colour overrides

## Common Editor Features

The editors support:

- Entity pickers
- Area picker for Area Card
- Name picker for Area and Status names
- Composed names using area, entity, device, floor, and custom text
- Native mode selector for Status Card
- Native child-card and badge picker/editor support for Deck Card
- Header/Badge mode, Entity/Area Count/Template states, visibility controls, Area Count hide filters, and native state-content controls for Status Badge
- Filtered entity pickers
- Segmented controls for slots/items
- Add/remove/reorder controls for grouped items
- Wrap and separate-card layout controls
- Interactions sections
- Icon source toggles
- Icon picker with Icons and Files tabs
- Colour fields with Color and Theme tabs
- Clear buttons for configurable fields
- Card version display

## Interactions Section

The Interactions section is collapsible and uses Home Assistant style action selectors.

Actions can be added as needed. Defaults are shown clearly, for example:

- `Default (More info)`
- `Default (Toggle)`
- `Default (Nothing)`

When an action has no configured value, the card uses its default behaviour.

Choosing `Nothing` intentionally disables that interaction.

Popup actions remain an advanced YAML-only feature.

Deck Card interactions are per deck item. If no Deck Card action is configured, the child card keeps its own default action behaviour.

## Name Picker

Area and Status cards use a name picker with:

- Composed
- Custom

Composed names can include Home Assistant context such as area, device, entity, and floor.

Area Card defaults to `Area` when an area is configured.

Status Card defaults to `Entity` when a main entity is configured.

## Colour Picker

Colour controls have:

- `Color` tab for direct colour values
- `Theme` tab for theme variables

After selecting a colour, the field shows a preview circle and the selected value.

Theme colours detected from the active Home Assistant theme are marked with `T`.

Built-in fallback colours are marked with `S`.

Deck Card uses the same colour controls for inactive, active, and background colours.

## Icon Picker

Icon fields support:

- MDI icons
- Orbit bundled icons
- Local SVG/image files
- Pasted text/emoji

The Files tab can show files from `/local/icons` when a local manifest exists.

See [[Shared Concepts]] for manifest examples.

## Picker Filters

Many entity pickers include quick filters inside the picker.

Examples:

- Area side buttons: All, Cameras, Lights, Switches
- Area curve buttons: All, Covers, Lights, Sensors, Switches
- Area action button: All, Automations, Buttons, Cameras, Scenes, Scripts
- Status main entity: All, Binary Sensors, Sensors
- Action Card: All, Automations, Buttons, Cameras, Scenes, Scripts

`All` always means unrestricted.

## Deck Card Editor

Deck Card has two editor tabs:

- `Setup` controls the Wrap, Tabs, or Overlay layout and its layout-wide options. Tabs settings include width mode, font size, colours, and optional dividers.
- `Card` controls the selected deck item, including tab icon, tab name, default tab, child card or badge, item style, and interactions.

The deck item toolbar can add, duplicate, delete, and reorder items. The live preview follows the selected item while editing.

The child picker has **Badges** and **Cards** tabs and uses Home Assistant's native pickers. These type tabs disappear after a child type is selected. When a child exposes a Home Assistant visual editor, Deck Card shows it inside the Card section. If the child does not expose one, Home Assistant shows the YAML editor for that child.

The Card tab heading shows the selected child's registered name. Wrap, Tabs, and secondary Overlay items expose the transparent-background switch. In Overlay layout, the first item is the main card; additional items receive precise left/top position controls, optional width/height controls, and a Crop/Resize fit selector.

## Status Badge Editor

Status Badge has Header and Badge modes.

- Header mode offers Entity, Area Count, and Template state types, plus displayed-element and native state-content controls.
- Badge mode offers Always, State, and Template visibility choices for a compact icon-only overlay badge, with an Entity picker available in every visibility mode.
- Template visibility has separate Active and Inactive templates; the badge is hidden when neither is truthy.
- Area Count's Hide control excludes Home Assistant-hidden entities and entities with selected labels.
- Area Count supports selecting multiple device classes when the selected domain exposes them.
- Area Count defaults to the Active entities tap action, which opens the entity details/control dialog.
- Template fields use Home Assistant's native template selector and show rendering errors in the editor.
- Content controls include native state colours, custom active/inactive colours and icons, and the composed Name picker.
