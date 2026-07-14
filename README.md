# Presence Lighting with Manual Mode Reset

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTwo-Waters%2Fha-blueprint-presence-lighting-manual-mode-reset%2Fblob%2Fmain%2Fpresence_lighting_manual_mode_reset.yaml)

A Home Assistant automation blueprint by Jay Birkett.

Activates a scene when presence is detected and the selected room mode is automatic. Manual modes remain in control while the room is occupied. Once the room has stayed empty for the configured timeout, the off scenes run and the mode selector resets to its automatic option.
A separate automation can map non-automatic input_select options to scenes or scripts. The reset prevents a temporary manual mode from persisting after everyone leaves.

## Requirements

- Home Assistant 2024.10.0 or newer

## Installation

Click the import badge above, or import manually:

**Settings → Automations & Scenes → Blueprints → Import Blueprint** and paste:

```
https://github.com/Two-Waters/ha-blueprint-presence-lighting-manual-mode-reset/blob/main/presence_lighting_manual_mode_reset.yaml
```

Alternatively, copy `presence_lighting_manual_mode_reset.yaml` into `config/blueprints/automation/two_waters/`.

## Inputs

| Input | Description | Default |
|---|---|---|
| Presence sensor |  | **required** |
| Lighting mode selector | input_select containing the room's automatic and manual modes. | **required** |
| Automatic option name | Exact input_select option that gives control to presence automation. | auto |
| Occupied scene | Scene activated when presence begins in automatic mode. | **required** |
| Empty-room scenes | One or more scenes activated after the room-empty timeout. | **required** |
| Empty-room timeout | The room must continuously report empty for this long. | 5 |

## License

MIT — see [LICENSE](LICENSE).
