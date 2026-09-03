# Visual Editor

Each Orbit card and the Orbit Status Badge include a visual editor. Most configuration can be completed without writing YAML.

Opening a visual editor after using Home Assistant's code editor preserves the code changes; configuration is dispatched only for a real migration or user edit, not merely because keys are displayed in a different order.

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
- Native mode selector plus Entity, Area Count, and Template state types for Status Card
- Native child-card and badge picker/editor support for Deck Card
- Header/Badge mode, Entity/Area Count/Template states, visibility controls, Area Count hide filters, and native state-content controls for Status Badge
- Filtered entity pickers
- Segmented controls for slots/items
- Add/remove/reorder controls for grouped items
- Wrap and separate-card layout controls
- Interactions sections
- Icon source toggles
- Icon picker with Icons and Files tabs
- Colour fields with Picker, Theme, and Template tabs
- Clear buttons for configurable fields
- Card version display

## Interactions Section

The Interactions section is collapsible and uses Home Assistant style action selectors.

Actions can be added as needed. Defaults are shown clearly, for example:

- `Default (More info)`
- `Default (Toggle)`
- `Default (Nothing)`
- `Default (Current state)` for Area Count
- `Default (Current activity)` for the Status Card's Area Count card surface

When an action has no configured value, the card uses its default behaviour.

Choosing `Nothing` intentionally disables that interaction.

Popup actions remain an advanced YAML-only feature.

Deck Card interactions are per deck item. If no Deck Card action is configured, the child card keeps its own default action behaviour.

The Deck Card editor shows only Deck interaction overrides; it does not duplicate the child card's own action defaults.

## Name Picker

Area and Status cards use a name picker with:

- Composed
- Custom

Composed names can include Home Assistant context such as area, device, entity, and floor.

Area Card defaults to `Area` when an area is configured.

Status Card defaults to `Entity` when an entity is configured, to `Device class` for Area Count when a device class is selected, and also offers a Template name source through `name_template`.

## Colour Picker

Colour controls have:

- `Picker` tab for direct colour values
- `Theme` tab for theme variables
- `Template` tab for native Home Assistant Jinja templates

Active/inactive colour pairs can switch between Custom and Template modes. Template mode stores one rendered colour template instead of separate active and inactive values.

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

Where supported, Icon source includes Template. The rendered template can return an MDI icon, bundled Orbit icon, or local image/SVG path.

See [[Shared Concepts]] for manifest examples.

## Picker Filters

Many entity pickers include quick filters inside the picker.

Examples:

- Area side buttons: All, Cameras, Lights, Switches
- Area curve buttons: All, Covers, Lights, Sensors, Switches
- Area action button: All, Automations, Buttons, Cameras, Scenes, Scripts
- Status entity: All, Binary Sensors, Sensors
- Action Card: All, Automations, Buttons, Cameras, Scenes, Scripts

`All` always means unrestricted.

## Area Card Editor

The Area Card editor keeps card content and interactions in separate collapsible sections, with a live preview alongside the controls.

In **Status**, select one of the three slots, then use its **State: Entity / Template** toggle:

- **Entity** shows an entity picker and Display precision.
- **Template** shows a native Home Assistant Jinja editor. The result supplies the complete status text, including units and precision; no entity is required.

Each slot has its own source and prefix-icon settings. Switching sources preserves the saved entity and template, and templates update live when referenced entities change. See the Status Row section in [[Area Card]] for the YAML settings and [[Examples]] for a mixed-source configuration.

| Card settings | Interactions |
| --- | --- |
| <img src="images/area-card-editor-card-dark.png" alt="Orbit Area Card visual editor showing the Card section and live preview" width="360"> | <img src="images/area-card-editor-interactions-dark.png" alt="Orbit Area Card visual editor showing the expanded Interactions section and live preview" width="360"> |

## Deck Card Editor

Deck Card has two editor tabs:

- `Setup` controls the Wrap, Tabs, or Overlay layout and its layout-wide options. Tabs settings include width mode, font size, colours, and optional dividers.
- `Card` controls the selected deck item, including tab icon, tab name, default tab, child card or badge, item style, and interactions.

| Setup tab | Card tab |
| --- | --- |
| <img src="images/deck-card-editor-setup-dark.png" alt="Orbit Deck Card visual editor showing the Setup tab and live preview" width="360"> | <img src="images/deck-card-editor-card-dark.png" alt="Orbit Deck Card visual editor showing the Card tab and native child-card editor" width="360"> |

The deck item toolbar can add, duplicate, delete, and reorder items. Selecting an item also selects its tab in the Tabs preview, without changing the configured default tab. The live preview uses a thin outline for the selected item while editing; this marker is never written into or shown on the dashboard. In Wrap layout, a selected child that normally needs more width temporarily expands in the editor preview so its contents remain usable.

The child picker has **Badges** and **Cards** tabs and uses Home Assistant's native pickers. These type tabs disappear after a child type is selected. When a child exposes a Home Assistant visual editor, Deck Card shows it inside the Card section. If the child does not expose one, Home Assistant shows the YAML editor for that child.

The Card tab heading shows the selected child's registered name. Wrap, Tabs, and secondary Overlay items expose the transparent-background switch. In Overlay layout, the first item is the main card; additional items receive precise left/top position controls, optional width/height controls, and a Crop/Resize fit selector.

## Status Badge Editor

Status Badge has Header and Badge modes.

- Header mode offers Entity, Area Count, and Template state types, plus displayed-element and native state-content controls.
- Badge mode offers Always, State, and Template visibility choices for a compact icon-only overlay badge, with an Entity picker available in every visibility mode.
- Template visibility has separate Active and Inactive templates; the badge is hidden when neither is truthy.
- Area Count supports one area, Multiple areas, or All areas. Multiple and All selections are stored as an `area` list; All expands to the current Home Assistant area ids.
- Area Count's Hide control excludes Home Assistant-hidden entities and entities with selected labels.
- Area Count supports selecting multiple device classes when the selected domain exposes them, including the Sensor domain.
- The Unavailable domain counts unavailable entities without device-class or threshold controls.
- Numeric sensor device classes expose per-class Above/Below thresholds; signal strength uses Stronger/Weaker labels.
- Battery device class exposes a percentage threshold and an optional Low sensors exclusion for binary low-battery fallbacks.
- Area Count defaults to the Current state tap action, which opens the active-entity details/control dialog.
- Current activity can be selected for tap, hold, or double tap and initially opens a 24-hour logbook; a date/time range picker browses other periods and Area Count adds a Current/All scope selector.
- Status Badge uses the same shared Interactions editor as the cards.
- Template fields use Home Assistant's native template selector and show rendering errors in the editor.
- Content controls include native state colours, custom active/inactive colours and icons, and the composed Name picker.

## Status Card Editor

Standard and Icon only modes share the Status Badge state-source controls:

- Entity, Area Count, and Template state types
- Single, Multiple, or All Area selection
- Domain, device-class, numeric-sensor threshold, battery threshold, and Hide filters for Area Count
- Active and Inactive templates for Template state
- State and Label templates for Template state
- Native template rendering errors below affected fields
- Current activity as the default Area Count card action and Current state as its default icon action
- Custom and Template modes for colours and icons

Current activity updates its entity membership while open. Current state uses contextual threshold titles, displays associated live power where available, and shows active subtype icons and totals in its header. Grouped unavailable devices contribute their full entity count to those totals. The dialog expands for longer titles and multi-subtype summaries on desktop and uses a narrow layout on mobile.

Each grouped Icon only item stores an explicit `state_source` and its own source configuration, allowing Entity, Area Count, and Template items in the same group. Standard Status Cards also save their selected `state_source` explicitly. The selected item is outlined only in the editor preview. The editor uses Home Assistant's native labels and translations where matching frontend strings are available.
