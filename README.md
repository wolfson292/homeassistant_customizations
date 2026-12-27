# Home Assistant customizations

Automations, blueprints, templates and other pieces from my Home Assistant setups, shared in case they are useful.

## Folders

| Folder | What goes in it |
|---|---|
| [`blueprints/automation`](blueprints/automation) | Reusable automations you can import and configure in the UI |
| [`blueprints/script`](blueprints/script) | Reusable scripts |
| [`blueprints/template`](blueprints/template) | Reusable template entities |
| [`automations`](automations) | Complete automations, including examples that use the blueprints |
| [`scripts`](scripts) | Scripts |
| [`templates`](templates) | Template sensors and Jinja macros |
| [`dashboards`](dashboards) | Dashboards and cards |
| [`packages`](packages) | Bundles that need several kinds of config together |

## Blueprints

### Disarm alarm on door unlock

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwolfson292%2Fhomeassistant_customizations%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fdisarm_on_unlock.yaml)

[`blueprints/automation/disarm_on_unlock.yaml`](blueprints/automation/disarm_on_unlock.yaml) · [example](automations/disarm_on_unlock.yaml) · Home Assistant 2024.10 or later

Disarms the alarm when a door lock unlocks, then checks that it worked.

- **Retries.** If you open the door while the panel is still disarming, the alarm can trigger and the first disarm can be lost. The blueprint sends disarm again until the panel reports disarmed.
- **Reports the real result.** Separate actions run for success and failure.
- **Ignores lock jams.** An unlock within 3 minutes of arming (adjustable) leaves the alarm armed.

If your panel has no entry delay, the siren can still sound briefly when the door opens quickly. Turn on entry delay at the panel to avoid that.

Any unlock of a chosen lock disarms the alarm, including by hand from inside.

## Before using anything here

Entity IDs are placeholders. Replace them with your own.
