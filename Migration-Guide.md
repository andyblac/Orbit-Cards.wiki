# Migration Guide

## Room Card To Area Card

Orbit Room Card has been renamed to Orbit Area Card.

New configs should use:

```yaml
type: custom:orbit-area-card
```

Existing configs using:

```yaml
type: custom:orbit-room-card
```

continue to work through a legacy alias.

## Editor Migration

When an old Room Card config is opened in the visual editor, the editor migrates:

```yaml
type: custom:orbit-room-card
```

to:

```yaml
type: custom:orbit-area-card
```

It also migrates:

```yaml
room_name: Lounge
```

to:

```yaml
area_name: Lounge
```

## Navigation Migration

Older Area/Room Card configs may use:

```yaml
navigate:
  navigation_path: /dashboard-main/lounge
```

This still works as a legacy fallback.

New configs should use:

```yaml
tap_action:
  action: navigate
  navigation_path: /dashboard-main/lounge
```

The visual editor writes navigation through `tap_action`.

## Main Icon Migration

Area Card now supports icon source selection:

```yaml
main_entity_icon_source: area
```

Options:

- `area`
- `entity`
- `custom`

If custom icon config exists, the editor can preserve custom mode. If no custom icon config exists, it prefers Area when an area is configured, otherwise Entity when a main entity is configured.

## Interaction Migration

Actions now live in a native-style Interactions section in the editor.

Unset actions use card defaults.

Use:

```yaml
action: none
```

only when you intentionally want to disable an interaction.

## Compatibility Summary

| Old | New |
| --- | --- |
| `custom:orbit-room-card` | `custom:orbit-area-card` |
| `room_name` | `area_name` |
| `navigate.navigation_path` | `tap_action.navigation_path` with `action: navigate` |

## Tabbed Card To Deck Card

Deck Card is compatible with the same basic item shape used by [`custom:tabbed-card`](https://github.com/kinghat/tabbed-card).

Change:

```yaml
type: custom:tabbed-card
tabs:
  - attributes:
      icon: mdi:home
      label: Home
    card:
      type: entities
      entities:
        - light.lounge
```

to:

```yaml
type: custom:orbit-deck-card
layout: tabs
decks:
  - attributes:
      icon: mdi:home
      label: Home
    card:
      type: entities
      entities:
        - light.lounge
```

Deck Card accepts `attributes.label`. When the visual editor opens the card, it saves that value back as `attributes.name`.

## Native Template Migration

Area Card button state templates and Status Card state/label templates now use Home Assistant's native Jinja renderer.

Legacy bare expressions such as:

```yaml
state_template: state_attr('fan.wetroom_extractor_fan', 'percentage') | int > 50
```

are migrated when the card is loaded in the visual editor:

```yaml
state_template: >-
  {{ state_attr('fan.wetroom_extractor_fan', 'percentage') | int > 50 }}
```

Templates that already contain Jinja delimiters are preserved unchanged.
