# Area Card

Area Card is an area-focused dashboard card. It shows a large area icon, an area/card name, status text, optional side buttons, optional curved buttons, and optional standalone action button.

<table>
  <tr>
    <th>Light theme</th>
    <th>Dark theme</th>
  </tr>
  <tr>
    <td valign="top"><img src="images/area-card-light.png" alt="Orbit Area Card in light theme" width="300"></td>
    <td valign="top"><img src="images/area-card-dark.png" alt="Orbit Area Card in dark theme" width="300"></td>
  </tr>
</table>

```yaml
type: custom:orbit-area-card
```

## Basic Example

```yaml
type: custom:orbit-area-card
area_name: Living Room
area: living_room
color: blue
main_entity: light.living_room
tap_action:
  action: navigate
  navigation_path: /lovelace/living-room
status1: sensor.living_room_temperature
status2: sensor.living_room_humidity
status_separator: "|"
button1: light.floor_lamp
```

## Full Example

```yaml
type: custom:orbit-area-card
area_name: Living Room
area: living_room

color: theme
status_color: green

main_entity: light.living_room
icon_source: custom
icon: mdi:sofa
icon_on: mdi:lightbulb-on
icon_off: mdi:lightbulb

tap_action:
  action: navigate
  navigation_path: /lovelace/living-room

hold_action:
  action: none

double_tap_action:
  action: none

main_entity_tap_action:
  action: more-info

status1: sensor.living_room_temperature
status1_icon: mdi:thermometer
status1_decimal_places: 1

status2: sensor.living_room_humidity
status2_icon: mdi:water-percent
status2_decimal_places: 0

status3: binary_sensor.living_room_motion
status3_icon: mdi:motion-sensor

button1: light.floor_lamp
button1_icon: mdi:floor-lamp
button1_color_on: amber
button1_color_off: theme
button1_tap_action:
  action: toggle

button2: fan.living_room
button2_icon: mdi:fan
button2_tap_action:
  action: toggle

curve_buttons_lock_position: true

curve_button1: scene.movie_time
curve_button1_icon: mdi:movie-open
curve_button1_color_on: amber
curve_button1_color_off: theme
curve_button1_tap_action:
  action: call-service
  service: scene.turn_on
  service_data:
    entity_id: scene.movie_time

curve_button2: script.good_night
curve_button2_icon: mdi:weather-night
curve_button2_tap_action:
  action: call-service
  service: script.turn_on
  service_data:
    entity_id: script.good_night

action_button: script.room_shortcut
action_button_icon: mdi:dots-horizontal-circle
```

## Main Layout

Area Card has these main parts:

- Area/card name
- Status row
- Large main icon/circle
- Optional side buttons
- Optional curved buttons around the main icon
- Optional action button near the upper-right edge of the main circle

## Area And Name

```yaml
area: living_room
area_name: Living Room
```

`area` is the Home Assistant area id. It is used for area icon fallback and automatic area naming.

`area_name` is optional. It can be plain text or a composed name. When unset, the card resolves the name from the selected area, then the main entity. If no area/entity name is available, it stays empty.

`room_name` is still supported as a legacy alias, but new editor changes write `area_name`.

## Main Entity

```yaml
main_entity: light.living_room
```

The main entity drives the large icon, main icon colour, and main icon interactions.

Its optional `state_template` overrides active/inactive detection. Template results use numeric/boolean handling followed by Home Assistant's native domain rules:

```yaml
state_template: >-
  {{ states('sensor.living_room_power') | float(0) > 50 }}
```

If the main entity, a side button entity, or a curved button entity is `unavailable` or cannot be found, its normal icon remains visible with a small exclamation badge. The tooltip distinguishes **Unavailable** from **Entity not found**. Missing status-row entities use an error-coloured alert icon.

## Main Icon Source

```yaml
icon_source: area
```

Options:

- `area` uses the selected Home Assistant area icon.
- `entity` uses the main entity icon.
- `custom` uses the configured icon fields.
- `template` renders the icon from a Home Assistant Jinja template.

When unset, the card defaults to:

1. `area` when an area is configured
2. `entity` when a main entity is configured
3. the Area fallback icon (`mdi:sofa`) otherwise

Custom icon fields:

```yaml
icon: mdi:sofa
icon_on: mdi:lightbulb-on
icon_off: mdi:lightbulb
```

Template icon:

```yaml
icon_source: template
icon: >-
  {{ 'mdi:lightbulb-on' if is_state('light.living_room', 'on')
     else 'mdi:lightbulb' }}
```

## Card Interactions

```yaml
tap_action:
  action: navigate
  navigation_path: /lovelace/living-room

hold_action:
  action: none

double_tap_action:
  action: none
```

`tap_action` replaces the old Navigation Path editor field.

Legacy configs using:

```yaml
navigate:
  navigation_path: /lovelace/living-room
```

continue to work as a fallback.

## Main Entity Interactions

```yaml
main_entity_tap_action:
  action: more-info

main_entity_hold_action:
  action: none

main_entity_double_tap_action:
  action: none
```

Defaults:

- Main entity tap: `more-info`
- Main entity hold: `none`
- Main entity double tap: `none`

If main entity tap is explicitly `none`, it can fall back to the card tap action.

## Status Row

Area Card supports three status slots. Each has an **Entity / Template** toggle in the Status editor; existing configurations default to Entity:

```yaml
status1: sensor.living_room_temperature
status2: sensor.living_room_humidity
status3: binary_sensor.living_room_motion
status_separator: "|"
```

For a template-backed slot, set the corresponding source and template:

```yaml
status3_source: template
status3_template: >-
  {{ states('sensor.living_room_temperature') }}°C
```

Use the same settings for `status1` or `status2`. Templates use the shared live Home Assistant template handler and do not require a status entity. The template controls the full text, including units and precision. Switching modes preserves the saved entity and template; only the selected source supplies the status text. If an entity is retained, it remains available to the Entity prefix-icon option and as `entity` in the template.

Each slot is independent, so Entity and Template sources can be mixed in one row. Set `statusN_source: template` explicitly to use `statusN_template`; omitting the source keeps Entity mode, even if a template is saved. No migration is needed for existing entity-backed status slots.

Display precision (`statusN_decimal_places`) applies only to Entity mode and is hidden in the editor in Template mode. Use Jinja formatting for template precision. A slot with no configured template is omitted; while a configured template is waiting for a result or has a rendering error, its text is `—`. Rendered `0` and `false` are displayed as text rather than hiding the slot.

Optional status settings:

```yaml
status1_icon_source: entity
status1_icon: mdi:thermometer
status1_decimal_places: 1
```

Set `status1_icon_source: template` (or the matching status number) to render `status1_icon` as a Jinja icon template.

`status_separator` defaults to `|`. Spaces are added automatically in the rendered card.

## Side Buttons

Area Card supports four side buttons:

```yaml
button1: light.floor_lamp
button2: fan.living_room
button3: switch.living_room_socket
button4: cover.living_room_blind
```

Button icon options:

```yaml
button1_icon_source: custom
button1_icon: mdi:floor-lamp
button1_icon_on: mdi:lightbulb-on
button1_icon_off: mdi:lightbulb
```

Button colour options:

```yaml
button1_color_on: amber
button1_color_off: theme
```

For one rendered colour instead of separate active/inactive colours:

```yaml
button1_color_source: template
button1_color: >-
  {{ 'amber' if is_state('light.floor_lamp', 'on') else 'grey' }}
```

Buttons also accept `button1_icon_source: template`, with the Jinja template stored in `button1_icon`, and `button1_state_template` for active/inactive detection.

Button interactions:

```yaml
button1_tap_action:
  action: toggle

button1_hold_action:
  action: more-info

button1_double_tap_action:
  action: none
```

Defaults:

- Tap: `toggle`
- Hold: `more-info`
- Double tap: `none`

## Curved Buttons

Area Card supports six curved buttons:

```yaml
curve_button1: scene.movie_time
curve_button2: script.good_night
curve_button3: light.lamp
curve_button4: switch.socket
curve_button5: cover.blind
curve_button6: binary_sensor.motion
```

Lock positions:

```yaml
curve_buttons_lock_position: true
```

Curved button icon options:

```yaml
curve_button1_icon_source: custom
curve_button1_icon: mdi:movie-open
curve_button1_icon_on: mdi:movie-open
curve_button1_icon_off: mdi:movie-open-outline
```

Curved button colour options:

```yaml
curve_button1_color_on: amber
curve_button1_color_off: theme
```

Curved buttons use the same template pattern through `curve_button1_color_source`, `curve_button1_color`, `curve_button1_icon_source`, `curve_button1_icon`, and `curve_button1_state_template`.

Curved button interactions:

```yaml
curve_button1_tap_action:
  action: more-info

curve_button1_hold_action:
  action: none

curve_button1_double_tap_action:
  action: none
```

Defaults:

- Tap: `more-info`
- Hold: `none`
- Double tap: `none`

## Action Button

The standalone action button uses the same entity/icon/colour/action pattern as curved buttons.

```yaml
action_button: script.room_shortcut
action_button_icon_source: custom
action_button_icon: mdi:dots-horizontal-circle
action_button_color_on: amber
action_button_color_off: theme
```

The Action button supports the same colour, icon, and state template modes using the `action_button_` prefix.

Interactions:

```yaml
action_button_tap_action:
  action: call-service
  service: script.turn_on
  service_data:
    entity_id: script.room_shortcut

action_button_hold_action:
  action: none

action_button_double_tap_action:
  action: none
```

The default tap action is selected from the entity domain. Scenes, scripts, automations, buttons, and input buttons call their appropriate service.

## Entity Picker Filters

The visual editor uses quick filters inside pickers.

Side buttons:

- All
- Cameras
- Lights
- Switches

Curve buttons:

- All
- Covers
- Lights
- Sensors
- Switches

Action button:

- All
- Automations
- Buttons
- Cameras
- Scenes
- Scripts

`All` keeps the picker unrestricted.
