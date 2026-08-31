# Shared Concepts

These behaviours are shared across Orbit Cards.

## Colours

Colour fields support Home Assistant theme colours, named colours, CSS colours, and light-derived colours where supported.

```yaml
color: theme
color: blue
color: amber
color: "#82b1ff"
color: rgb(130,177,255)
color: hsl(216,100%,75%)
```

Home Assistant theme variables are also supported:

```yaml
color: primary-color
color: accent-color
color: state-light-active-color
color: color-red
color: google-yellow
```

Short names such as `red` resolve to Home Assistant colour variables where available. Full names such as `primary-color` resolve to the matching CSS variable.

### Theme Colours In The Editor

Single colour fields have three tabs:

- `Picker` writes a hex colour.
- `Theme` writes a theme colour name.
- `Template` writes a Home Assistant Jinja template whose result is used as the colour.

Theme colours discovered from the active Home Assistant theme are marked with `T`. Built-in fallback colours are marked with `S`.

The `Theme` tab stores the selected theme colour name, while `Picker` stores a hex colour. Opening `Picker` from an existing theme colour resolves the current preview to hex so you can fine-tune it with Home Assistant's native colour picker.

Active/inactive colour pairs have **Custom** and **Template** modes. Custom stores `color_on` and `color_off` (or the matching prefixed keys). Template mode stores `color_source: template` and a Jinja template in `color`. Prefixed controls use the same pattern, such as `button1_color_source` and `button1_color`.

```yaml
color_source: template
color: >-
  {{ 'red' if is_state('binary_sensor.front_door', 'on') else 'grey' }}
```

#### Theme Picker

<table>
  <tr>
    <th>Light theme</th>
    <th>Dark theme</th>
  </tr>
  <tr>
    <td valign="top"><img src="images/color-theme-field-light.png" alt="Theme colour field in light theme" width="420"></td>
    <td valign="top"><img src="images/color-theme-field-dark.png" alt="Theme colour field in dark theme" width="420"></td>
  </tr>
  <tr>
    <td valign="top"><img src="images/color-theme-menu-light.png" alt="Theme colour picker list in light theme" width="260"></td>
    <td valign="top"><img src="images/color-theme-menu-dark.png" alt="Theme colour picker list in dark theme" width="260"></td>
  </tr>
</table>

#### Colour Picker

<table>
  <tr>
    <th>Light theme</th>
    <th>Dark theme</th>
  </tr>
  <tr>
    <td valign="top"><img src="images/color-picker-field-light.png" alt="Hex colour field in light theme" width="420"></td>
    <td valign="top"><img src="images/color-picker-field-dark.png" alt="Hex colour field in dark theme" width="420"></td>
  </tr>
  <tr>
    <td valign="top"><img src="images/color-native-picker-light.png" alt="Native colour picker in light theme" width="320"></td>
    <td valign="top"><img src="images/color-native-picker-dark.png" alt="Native colour picker in dark theme" width="320"></td>
  </tr>
</table>

#### Template Editor

<table>
  <tr>
    <th>Light theme</th>
    <th>Dark theme</th>
  </tr>
  <tr>
    <td valign="top"><img src="images/color-template-field-light.png" alt="Template colour editor in light theme" width="420"></td>
    <td valign="top"><img src="images/color-template-field-dark.png" alt="Template colour editor in dark theme" width="420"></td>
  </tr>
</table>

### Light Colour

Area Card also supports:

```yaml
color: light
```

When used with a light entity, the card uses the light's current colour when available.

## Names

Area and Status name fields can be plain text or composed from Home Assistant context.

Plain text:

```yaml
area_name: Living Room
name: Heating
```

Composed names:

```yaml
area_name:
  - type: area
  - type: text
    text: Lights

name:
  - type: entity
```

Supported composed parts include:

- `area`
- `device`
- `device_class` for Status Card Area Count names
- `entity`
- `floor`
- custom text

Area Card uses `area_name` and defaults the editor name picker to `Area` when an area is configured. Status Card uses the native `name` key and defaults its name picker to `Entity` when an entity is configured. Status Card also supports `name_template` for a live rendered name.

## Icons

Use Material Design Icons:

```yaml
icon: mdi:sofa
```

Use local SVG or image files:

```yaml
icon: motion_detected.svg
icon: /local/icons/motion_detected.svg
icon: local:motion_detected.svg
icon: orbit:shower_on.svg
```

Short filenames are resolved from `/local/icons/`.

Bundled Orbit icons use the `orbit:` prefix:

```yaml
icon: orbit:fan.svg
icon: orbit:motion_detected.svg
icon: orbit:shower_on.svg
```

With HACS, bundled icons are served from:

```text
/hacsfiles/Orbit-Cards/icons/
```

With a manual install, copy `dist/manifest.json` and the `dist/*.svg` files beside `orbit-cards.js` in `/config/www`.

The visual editor icon picker has two tabs:

- `Icons` searches Home Assistant Material Design Icons.
- `Files` searches bundled Orbit icons and local icon files.

Icon source controls offer Entity/Area/Domain where applicable, plus **Custom** and **Template**. Template mode stores `icon_source: template` and a Jinja template directly in `icon`; it may render an MDI name, an `orbit:` icon, or a supported image path.

```yaml
icon_source: template
icon: >-
  {{ 'mdi:door-open' if is_state('binary_sensor.front_door', 'on')
     else 'mdi:door-closed' }}
```

<table>
  <tr>
    <th>Light theme</th>
    <th>Dark theme</th>
  </tr>
  <tr>
    <td valign="top"><img src="images/icon-picker-field-light.png" alt="Icon picker fields in light theme" width="420"></td>
    <td valign="top"><img src="images/icon-picker-field-dark.png" alt="Icon picker fields in dark theme" width="420"></td>
  </tr>
  <tr>
    <td valign="top"><img src="images/icon-picker-mdi-light.png" alt="Material icon picker list in light theme" width="260"></td>
    <td valign="top"><img src="images/icon-picker-mdi-dark.png" alt="Material icon picker list in dark theme" width="260"></td>
  </tr>
  <tr>
    <td valign="top"><img src="images/icon-picker-files-light.png" alt="Files icon picker list in light theme" width="260"></td>
    <td valign="top"><img src="images/icon-picker-files-dark.png" alt="Files icon picker list in dark theme" width="260"></td>
  </tr>
</table>

## Local Icon Manifest

Home Assistant does not always expose local directory listings. To make local icons easier to browse in the editor, create:

```text
/config/www/icons/manifest.json
```

Simple manifest:

```json
[
  "motion_detected.svg",
  "motion_on.svg",
  "motion_off.svg"
]
```

Rich manifest:

```json
[
  {
    "name": "My Custom Icon",
    "file": "my_custom_icon.svg",
    "tags": ["custom"]
  }
]
```

## SVG Colour Override

Inline SVG icons use the configured card/icon colour by default. To preserve a multi-colour SVG's own colours, set the matching override to `false`.

```yaml
icon_svg_color_override: false
button1_icon_svg_color_override: false
curve_button1_icon_svg_color_override: false
```

## Actions

Orbit Cards support:

```yaml
tap_action:
  action: none
```

```yaml
tap_action:
  action: more-info
```

To open a different entity explicitly, set `entity` on the action. `entity_id` is also accepted for compatibility; the visual editor preserves the target and normalizes it to `entity`:

```yaml
tap_action:
  action: more-info
  entity: sensor.consumer_unit_power
```

```yaml
tap_action:
  action: toggle
```

```yaml
tap_action:
  action: navigate
  navigation_path: /lovelace/security
```

```yaml
tap_action:
  action: call-service
  service: scene.turn_on
  service_data:
    entity_id: scene.movie_time
```

Home Assistant's newer `perform-action` action name is also supported:

```yaml
tap_action:
  action: perform-action
  perform_action: script.turn_on
  target:
    entity_id: script.good_night
```

## Popups

Popup actions are an advanced YAML-only feature. Browser Mod must be installed for Browser Mod popups.

```yaml
tap_action:
  action: popup
  popup_title: Security
  popup_content:
    type: vertical-stack
    cards:
      - type: tile
        entity: alarm_control_panel.house_alarm
        vertical: true
      - type: tile
        entity: cover.garage_roller_door
        vertical: true
```

Native Browser Mod `fire-dom-event` actions are also supported:

```yaml
tap_action:
  action: fire-dom-event
  browser_mod:
    service: browser_mod.popup
    data:
      title: Security
      content:
        type: tile
        entity: alarm_control_panel.house_alarm
```

Bubble Card popups can be opened with hash navigation:

```yaml
tap_action:
  action: navigate
  navigation_path: "#security"
```

## Native Templates

Orbit components that support templates use Home Assistant's native Jinja renderer. Referenced entity changes update the rendered result automatically.

Area Card's three status-row slots also support independent Entity or Template sources. For template text, set `statusN_source: template` and `statusN_template` (where `N` is 1, 2, or 3). These display templates are separate from the main entity's `state_template`, which controls active/inactive detection, and from prefix-icon templates. See the Status Row section in [[Area Card]] for details.

Use Jinja delimiters in new YAML:

```yaml
state_template: >-
  {{ state_attr('fan.wetroom_extractor_fan', 'percentage') | int > 50 }}
```

Legacy bare expressions are migrated automatically when an affected card is loaded in the visual editor:

```yaml
# Legacy
state_template: state_attr('fan.wetroom_extractor_fan', 'percentage') | int > 50
```

Existing templates that already contain Jinja delimiters are left unchanged.

## Unavailable And Missing Entity Indicators

Area, Status, and Action Cards show a small exclamation badge when a configured entity is `unavailable` or is not present in Home Assistant. This applies to main controls and the applicable side, curved, grouped, and person-status controls without replacing their normal icon. The tooltip reports **Unavailable** or **Entity not found**; missing Area Card status-row entities use an error-coloured alert icon.
