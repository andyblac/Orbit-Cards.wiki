# Examples

These examples are starting points. Replace entity ids and paths with your own Home Assistant setup.

## Screenshot Gallery

See [[Screenshots]] for the full screenshot gallery.

## Area Card: Simple Room Navigation

```yaml
type: custom:orbit-area-card
area: lounge
area_name: Lounge
accent_color: gold
main_entity: climate.lounge_heating
tap_action:
  action: navigate
  navigation_path: /dashboard-main/lounge
status1: sensor.lounge_temperature
status2: sensor.lounge_humidity
button1: light.lounge_lights
curve_button1: scene.movie_time
curve_button2: script.good_night
```

## Area Card: Light Colour Accent

```yaml
type: custom:orbit-area-card
area: kitchen
area_name: Kitchen
main_entity: light.kitchen_lights
accent_color: light
tap_action:
  action: navigate
  navigation_path: /dashboard-main/kitchen
button1: light.kitchen_cabinets
button2: switch.kitchen_sockets
```

## Area Card: Curved Button Actions

```yaml
type: custom:orbit-area-card
area: bedroom
main_entity: light.bedroom_lights
curve_buttons_lock_position: true
curve_button1: scene.bedtime
curve_button1_icon: mdi:weather-night
curve_button1_tap_action:
  action: call-service
  service: scene.turn_on
  service_data:
    entity_id: scene.bedtime
curve_button2: cover.bedroom_blind
curve_button2_tap_action:
  action: toggle
curve_button2_hold_action:
  action: more-info
```

## Status Card: Heating Status

```yaml
type: custom:orbit-status-card
mode: standard
main_entity: sensor.heating_state
status_name: Heating
accent_on_color: red
accent_off_color: theme
tap_action:
  action: navigate
  navigation_path: /dashboard-heating/heating-control
main_entity_tap_action:
  action: more-info
```

## Status Card: Collection Day Badge

```yaml
type: custom:orbit-status-card
mode: icon_only
main_entity: sensor.recycle_collection
main_entity_icon: mdi:recycle
accent_on_color: green
accent_off_color: theme
label_template: >-
  {{ state_attr('sensor.recycle_collection', 'daysTo') }}
state_template: >-
  {{ state_attr('sensor.recycle_collection', 'daysTo') | int < 2 }}
```

## Status Badge: Area Light Count

```yaml
type: custom:orbit-status-badge
state_source: area_count
area: kitchen
domain: light
hide:
  - hidden
  - label: maintenance
```

Tap uses the built-in **Active entities** dialog by default, with entity details and supported off/close/lock controls.

## Status Badge: Live Template

```yaml
type: custom:orbit-status-badge
state_source: template
name: Net power
state_template: >-
  {{ (states('sensor.consumer_unit_power') | float(0)
      - states('sensor.boiler_power') | float(0)) | round(2) }} kW
active_template: >-
  {{ states('sensor.consumer_unit_power') | float(0) > 50 }}
```

## Status Badge: Overlay Badge With Template Visibility

```yaml
type: custom:orbit-status-badge
display_style: badge
card_visibility: template
state_source: template
entity: sensor.consumer_unit_power
active_template: >-
  {{ states('sensor.consumer_unit_power') | float(0) > 50 }}
inactive_template: >-
  {{ states('sensor.consumer_unit_power') | float(0) <= 50 }}
card_color: primary-color
```

## Status Card: Icon Group

```yaml
type: custom:orbit-status-card
mode: icon_only
wrap: true
items_per_row: 6
separate_cards: true
entities:
  - entity: sensor.unavailable_entities
    main_entity_icon: mdi:alert-circle-outline
    accent_on_color: red
  - entity: sensor.number_of_lights_on
    main_entity_icon: mdi:lightbulb-group
    accent_on_color: amber
  - entity: sensor.number_of_doors_open
    main_entity_icon: mdi:door-open
    accent_on_color: blue
```

## Status Card: Person

```yaml
type: custom:orbit-status-card
mode: person
main_entity: person.andrew
tracker_entity: device_tracker.andrew_phone
eta_entity: sensor.andrew_eta
battery_entity_1: sensor.andrew_phone_battery
battery_entity_2: sensor.andrew_watch_battery
tap_action:
  action: more-info
```

## Action Card: Scene

```yaml
type: custom:orbit-action-card
main_entity: scene.movie_time
accent_color: purple
main_entity_icon: mdi:movie-open
```

## Action Card: Group

```yaml
type: custom:orbit-action-card
wrap: true
actions_per_row: 4
separate_cards: true
entities:
  - entity: scene.movie_time
    accent_color: purple
    main_entity_icon: mdi:movie-open
  - entity: script.good_night
    accent_color: blue
    main_entity_icon: mdi:weather-night
  - entity: automation.motion_lights
    accent_color: amber
    main_entity_icon: mdi:motion-sensor
  - entity: button.restart_router
    accent_color: red
    main_entity_icon: mdi:router-wireless-settings
```

## Deck Card: Wrapped Cards

Use Deck Card when you want several normal Lovelace cards to behave like one grouped layout.

```yaml
type: custom:orbit-deck-card
layout: wrap
items_per_row: 4
separate_cards: false
decks:
  - attributes: {}
    card:
      type: tile
      entity: light.kitchen_lights
      vertical: true
  - attributes: {}
    card:
      type: tile
      entity: light.office_lights
      vertical: true
  - attributes: {}
    card:
      type: tile
      entity: light.wetroom_lights
      vertical: true
```

## Deck Card: Joined Gauge Group

Use `separate_cards: false` when child cards should appear as a single grouped surface.

```yaml
type: custom:orbit-deck-card
layout: wrap
items_per_row: 4
separate_cards: false
decks:
  - attributes:
      padding_top: 5px
      padding_bottom: 0px
      padding_left: 0px
      padding_right: 0px
    card:
      type: gauge
      entity: sensor.main_import_power
      name: Electric
  - attributes: {}
    card:
      type: gauge
      entity: sensor.boiler_power
      name: Boiler
  - attributes: {}
    card:
      type: gauge
      entity: sensor.ups_battery
      name: UPS Battery
  - attributes: {}
    card:
      type: gauge
      entity: sensor.ups_runtime
      name: UPS Time
```

## Deck Card: Tabs

Tabs let you keep several cards in the same dashboard position and switch between them.

```yaml
type: custom:orbit-deck-card
layout: tabs
decks:
  - attributes:
      icon: mdi:home
      name: Home
      default: true
    card:
      type: entities
      entities:
        - light.lounge
        - light.kitchen
  - attributes:
      icon: mdi:flash
      name: Energy
    card:
      type: history-graph
      entities:
        - sensor.main_import_power
```

## Deck Card: Per-Tab Action Override

Deck Card actions live under each item's `attributes`. If no Deck Card action is configured, the child card keeps its own default action.

```yaml
type: custom:orbit-deck-card
layout: tabs
decks:
  - attributes:
      icon: mdi:flash
      name: Energy
      tap_action:
        action: navigate
        navigation_path: /dashboard-energy
    card:
      type: entities
      entities:
        - sensor.main_import_power
        - sensor.main_export_power
  - attributes:
      icon: mdi:thermometer
      name: Climate
    card:
      type: thermostat
      entity: climate.lounge
```

## Deck Card: Overlay Controls

Overlay layout uses the first item as the main card and places later cards or badges over it. Position values are pixels from the main card's top-left corner.

```yaml
type: custom:orbit-deck-card
layout: overlay
decks:
  - attributes:
      force_padding: true
      padding_right: 72px
    card:
      type: picture-entity
      entity: camera.front_door
  - attributes:
      left: 12
      top: 12
      width: 48
      height: 48
      transparent_background: true
    badge:
      type: entity
      entity: binary_sensor.front_door
  - attributes:
      left: 240
      top: 72
      width: 64
      fit: resize
      transparent_background: true
    card:
      type: button
      entity: light.porch
```

Leave `width` and `height` unset to keep the child's natural size. Use `fit: crop` when the configured dimensions should clip rather than scale the child.

## Browser Mod Popup

```yaml
type: custom:orbit-status-card
mode: icon_only
main_entity: sensor.number_of_lights_on
main_entity_icon: mdi:lightbulb-group
tap_action:
  action: popup
  popup_title: Lights
  popup_content:
    type: vertical-stack
    cards:
      - type: tile
        entity: light.living_room
      - type: tile
        entity: light.kitchen
```
