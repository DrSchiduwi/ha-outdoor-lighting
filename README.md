**English** | [Deutsch](README.de.md)

# Outdoor lighting with special dates

A Home Assistant blueprint that switches outdoor lights at fixed times or by sunset and sunrise. Special dates such as New Year's Eve get their own switch-off time, so the lights don't go out at midnight.

## Install

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=[https%3A%2F%2Fgithub.com%2FDrSchiduwi%2Fha-outdoor-lighting%2Fblob%2Fmain%2Foutdoor_lighting_enrSchiduwi%2Fha-outdoor-lighting%2Fblob%2Fmain%2Foutdoor_lighting_en.yaml](https://github.com/DrSchiduwi/ha-outdoor-lighting/blob/main/outdoor_lighting_en.yaml))

Click the button, confirm the import, then create an automation from the blueprint and pick your lights. It needs Home Assistant 2024.10 or later.

Blueprints can't switch languages, so there is one file per language. Both work the same. [German version](README.de.md)

## Settings

| Setting | What it does | Default |
| --- | --- | --- |
| Lights | Any number of lights or switches | – |
| Switch on | At sunset or at a fixed time | Sunset |
| Switch off | At a fixed time or at sunrise | 00:00 |
| Offset | Up to 2 hours before or after sunset or sunrise | 0 minutes |
| Night break | Off during the night, then on again until the switch-off time | Off (00:00 to 04:00) |
| Special dates | A different switch-off time on certain evenings, every year | `31.12. 03:00` |

### Special dates

Write each entry as `DD.MM. HH:MM`, day first, 24-hour clock. Use the date of the evening: `31.12. 03:00` keeps the lights on until 3 a.m. on New Year's Day.

### Night break

Set "Switch off" later than the break, for example to sunrise. With the default of midnight, the lights won't come back on after the break.

On a special date, the break starts at the special time instead. If that time is at or after the end of the break, the break is skipped and the lights stay on.

## Good to know

- Turn off any other automation that controls the same lights.
- After a restart, or whenever automations are saved or reloaded, the blueprint sets the lights to what the schedule says. This can override lights you switched by hand.
