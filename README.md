# Pantry for Home Assistant

[![HACS custom repository](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Receives your food list from the Pantry Android app and turns it into Home
Assistant sensors and events. What you do with them is up to you: dashboards,
reminders, a morning briefing.

![A Home Assistant dashboard with the Pantry sensors and a list of what to eat first](https://raw.githubusercontent.com/nict41/pantry-ha/main/docs/dashboard.webp)

The link is one way. The app pushes to Home Assistant, and Home Assistant never
changes anything in the app.

> [!IMPORTANT]
> The Pantry Android app is not publicly available yet, and this integration
> does nothing without something to push to it. The [push format](docs/PAYLOAD.md)
> is documented, so you can also send a list from your own app or script.

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Entities](#entities)
- [Events](#events)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Updating and removing](#updating-and-removing)
- [Privacy](#privacy)
- [Support](#support)

## Requirements

- Home Assistant 2026.10.0 or newer
- [HACS](https://hacs.xyz/), for the install steps below
- The Pantry app, or another sender that uses the [push format](docs/PAYLOAD.md)

## Installation

1. In HACS, open the three-dot menu, choose **Custom repositories**, and add
   `https://github.com/nict41/pantry-ha` with type **Integration**.
2. Download **Pantry** and restart Home Assistant.
3. Go to **Settings > Devices & services > Add integration > Pantry**.
4. Copy the link it shows into the Pantry app under **Settings > Home Assistant**,
   then press **Sync now**.

You can add Pantry once, so it holds one list.

**Configure** on the integration shows the link again. Treat it like a password:
anyone who has it can replace your list.

The link only works if your phone can reach Home Assistant, so to sync away from
home it needs to use an address that works from outside.

## Entities

| Entity | State | Attributes |
|---|---|---|
| `sensor.pantry_items` | Number of items | `items` (full list), `expiring_soon`, `expired`, `needs_date`, `frozen` |
| `sensor.pantry_expiring_soon` | Items within the app's warning period | `items` (names) |
| `sensor.pantry_expired` | Items past their date | `items` (names) |
| `sensor.pantry_needs_a_date` | Items with no date | `items` (names) |
| `sensor.pantry_frozen` | Items in the freezer | `items` (names) |
| `sensor.pantry_last_sync` | When the app last pushed | |

Each entry in `items` on `sensor.pantry_items` has the fields in
[the push format](docs/PAYLOAD.md), plus `status` (`ok`, `expiring_soon`,
`expired`, `unknown` or `frozen`) and `days_left`. The recorder doesn't keep the
`items` list in history, so a long list won't fill your database.

Statuses and days left update at midnight on their own, so they stay right if
your phone is off. Items added or finished while it's off appear at its next sync.

## Events

Nothing fires for the first sync, so setting up doesn't announce your whole pantry.

| Event | When | Data |
|---|---|---|
| `pantry_item_added` | A new item arrives | The item |
| `pantry_item_removed` | An item has gone from the list, whether eaten, binned or deleted | The item |
| `pantry_item_status_changed` | An item's status changes | The item, `old_status`, `new_status` |

## Examples

### Eat first list

A Markdown card with the items that have a date, soonest first, as in the picture above:

```yaml
type: markdown
content: |
  | Item | Where | Days left |
  |:--|:--|--:|
  {% for i in state_attr('sensor.pantry_items', 'items')
     | selectattr('days_left', 'number') | sort(attribute='days_left') | list -%}
  | {{ i.name }} | {{ (i.location or '') | title }} | {{ 'Expired' if i.days_left < 0 else i.days_left }} |
  {% endfor %}
```

### Out of date alert

```yaml
automation:
  - alias: Tell me when food has gone out of date
    triggers:
      - trigger: event
        event_type: pantry_item_status_changed
        event_data:
          new_status: expired
    actions:
      - action: notify.notify
        data:
          message: "{{ trigger.event.data.name }} has gone out of date"
```

## Troubleshooting

**The sensors don't update.** Check `sensor.pantry_last_sync`. If it's old, the
app isn't reaching Home Assistant. In the phone's browser, open the first part
of the link (everything before `/api`) to check that Home Assistant loads, then
press **Sync now** in the app.

**You want to know whether the link works without the app.** Send a test list from a
computer, as shown in [Trying it](docs/PAYLOAD.md#trying-it).

**The link starts with `/api/webhook/`.** Home Assistant doesn't know its own
address. Set it under **Settings > System > Network**, then open **Configure**
on the integration to see the full link.

**The app syncs at home but not when you're out.** The link uses an address that
only works on your home network. It needs one that is reachable from outside.

## Updating and removing

HACS shows new versions under **Settings**. After an update, restart Home Assistant.

To remove the integration, delete **Pantry** under **Settings > Devices & services**.
This also deletes the stored list and stops the link from working. Then remove the
download in HACS and restart Home Assistant. Your list in the app is not affected.

## Privacy

The integration makes no outside connections. Your list is stored in Home
Assistant, and the full list is also in the attributes of `sensor.pantry_items`,
so anyone who can see that sensor can see it.

## Support

Found a bug or have an idea? Open an
[issue](https://github.com/nict41/pantry-ha/issues). Don't include your link.

To help with code or docs, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
