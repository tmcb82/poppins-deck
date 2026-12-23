# Poppins Deck

29 modern Home Assistant dashboard cards, sized for an 8" tablet. One file, no dependencies,
Poppins is embedded (no internet needed for the font). Every card has a visual editor and
the same appearance options. By default each card keeps its own colors (light color, weather
condition, thermostat mode, theme accent).

## Install

1. Copy `poppins-deck.js` to `/config/www/poppins-deck/poppins-deck.js`
2. Settings > Dashboards > ⋮ > Resources > Add resource
   URL `/local/poppins-deck/poppins-deck.js`, type **JavaScript module**
3. Hard-refresh the tablet (or clear the app cache in the HA companion app). Do the same after you replace the file with a newer copy, since browsers keep the old one cached

HACS users: add the folder as a custom repository of type *Dashboard*.
Requires a current HA release (2024.8+ recommended) and a browser from 2023 or newer.

## Options every card shares

| Option | What it does |
| --- | --- |
| `color` | The **State color** dropdown (color square beside each name). **State color is the default.** On most cards it colors only the icons, using Home Assistant's theme color for the entity's state (per item on cards that list several entities); the background fade and other accents keep the card's own color. On the Thermostat, Weather, Clock, Alarm and Light cards it colors the whole card with their own state colors (thermostat mode, weather condition, alarm state, the light's color). Or pick a fixed color for the whole card: `accent`, `amber`, `black`, `blue`, `blue-grey`, `brown`, `cyan`, `deep-orange`, `deep-purple`, `disabled`, `green`, `grey`, `indigo`, `light-blue`, `light-green`, `lime`, `orange`, `pink`, `primary`, `purple`, `red`, `teal`, `white`, `yellow` |
| `variant` | `soft` (default tint), `solid` (filled when active) or `outline` (cards with an on/off state) |
| `size` | `compact`, `regular` (default) or `large`. In an auto-height layout it scales type and touch targets. In a fixed grid cell the scale-to-fit cards fill about 82% / 92% / 100% of the cell |
| `radius` | Corner radius in px (default 24) |
| `tap_action` / `hold_action` / `double_tap_action` | Standard HA actions. Default: toggle for switchable things, more-info otherwise; hold opens more-info |

The editor shows all of these under *Appearance* and *Actions*. Per-row names and icons
in list cards (`entities`, `glance`, `picture`) are set in the code editor with
`- entity: light.x` / `name:` / `icon:`.

## Which card replaces which

| Home Assistant card | Poppins Deck card |
| --- | --- |
| Mushroom Template card | `pd-template-card` (all Mushroom Template options, drawn like the Tile card, see below) |
| Tile | `pd-tile-card` (adds a brightness / position / volume slider) |
| Button | `pd-button-card` |
| Entity | `pd-entity-card` |
| Sensor | `pd-sensor-card` (value + smooth history graph, `hours`, `graph: area/line`) |
| Gauge | `pd-gauge-card` (`min`, `max`, `severity` thresholds with colors, `show_segments`) |
| Glance | `pd-glance-card` (`columns`) |
| Entities | `pd-entities-card` (`show_header_toggle`, `max_height`, section/divider rows) |
| Entity filter | `pd-filter-card` (`domain` or `entities`, `state_filter`, `invert`) |
| Heading | `pd-heading-card` (`badges`) |
| Grid, Horizontal stack, Vertical stack | `pd-grid-card` (`mode: grid / vertical / horizontal`, `columns`, `gap`, `cards`) |
| Light | `pd-light-card` (`colors` swatch list) |
| Thermostat | `pd-thermostat-card` (`step`, `show_modes`, `show_presets`). Defaults to 12 columns × 5 rows with the mode buttons shown, 3 rows with neither mode buttons nor presets (4 with presets only, 6 with both) and scales its content to fill whatever grid size you give it (with `show_modes: false` the target temperature grows to use the space; use the HA more-info dialog or the `off` mode to power it down). Color follows the selected mode: heat orange, cool blue, heat/cool orange-to-blue, auto green, dry amber, fan teal, off grey |
| Humidifier | `pd-humidifier-card` |
| Media control | `pd-media-card` |
| Alarm panel | `pd-alarm-card` (`modes`). When the panel needs a code, Arm and Disarm open the card's own popup: a ten-key pad for numeric codes, and the tablet keyboard never opens by itself (a text code gets a field you tap to type in) |
| Weather forecast | `pd-weather-card` (`forecast_type`, `forecast_count`) |
| Clock | `pd-clock-card` (`format`, `show_seconds`, `timezone`, `greeting`, `align`, `show_weather`). With `align: left` and `show_weather: true` the current weather sits on the right side of the clock (`weather_entity` picks which one; default is your first weather entity). The option is greyed out in the editor when no weather integration is set up |
| History graph, Statistics graph | `pd-history-card` |
| Statistic | `pd-statistic-card` (`stat_type`, `period`) |
| Calendar | `pd-calendar-card` (agenda) |
| To-do list, Shopping list | `pd-todo-card` |
| Logbook | `pd-logbook-card` |
| Markdown | `pd-markdown-card` (templates supported) |
| Webpage / Iframe | `pd-webpage-card` |
| Picture, Picture entity, Picture glance, Picture elements | `pd-picture-card` (`image`, `entity`, `entities`, `elements` with `x`/`y` %) |
| Area | `pd-area-card` (`toggle_domains`, `alert_classes`, `navigation_path`) |
| Plant status | `pd-plant-card` (also `sensors:` list for any soil/plant sensors) |
| Map | `pd-map-card` (OpenStreetMap tiles; `dark_map`, `zoom`, `tile_url`) |

Not replaced: Conditional (works fine inside `pd-grid-card`), Energy cards, Badges
(use `pd-heading-card` badges or `pd-glance-card`).

## Template card (`pd-template-card`)

Every option of the Mushroom Template card, with the look of the Tile card. Text, icon, color, picture and badge
fields are Home Assistant templates, rendered by Home Assistant itself.

```yaml
type: custom:pd-template-card
entity: sensor.living_room_temperature
primary: "{{ state_attr(entity, 'friendly_name') }}"
secondary: "{{ states(entity) }} °C"
icon: mdi:thermometer
color: "{{ 'red' if states(entity) | float > 25 else 'blue' }}"
badge_icon: "{% if states(entity) | float > 25 %}mdi:alert{% endif %}"
badge_color: orange
```

| Option | What it does |
| --- | --- |
| `entity` | Optional. Used for the default text and icon, state color, actions and as `entity` in templates |
| `area` | Optional. Available as `area` in templates and passed to card features |
| `primary`, `secondary` | Template text. If you leave them out and set an `entity`, they default to its name and state (set to `""` to hide) |
| `icon` | Template, for example `mdi:home`. Empty uses the entity's own icon |
| `color` (or legacy `icon_color`) | Template. Home Assistant color names (`red`, `deep-orange`, ...), `state`, hex (`#ff7800`), `rgb(255,120,0)` or `255, 120, 0`. Without it the icon follows the entity's state color |
| `picture` | Template, an image URL shown in place of the icon |
| `badge_icon`, `badge_text`, `badge_color` | Template. A small badge on the corner of the icon: an icon, a short text (such as a count), or both. `badge_color` sets its background |
| `layout` | `default`, `horizontal` or `vertical` (legacy), or `vertical: true` |
| `multiline_secondary` | Let the secondary text wrap instead of cutting it off |
| `fill_container` | Stretch to the grid cell (on by default here, so it fits sections like the Tile card) |
| `features`, `features_position` | Home Assistant card features (for example `light-brightness`), `bottom` or `inline`. YAML only. Needs a Home Assistant that has card features |
| `entity_id` | Extra entities whose changes should refresh the templates |
| `tap_action`, `hold_action`, `double_tap_action` | Card actions. Default tap opens the entity's details |
| `icon_tap_action`, `icon_hold_action`, `icon_double_tap_action` | Actions for the icon only. If unset the icon uses the card actions |

Templates can use `entity`, `area`, `user` and `config`. Actions also support `fire-dom-event`.

## Sections grid sizes

Each card reports a default size to the sections layout (12 columns per section, rows
of 56 px) and can be resized in the dashboard editor down to the minimum shown. Cards
adapt to whatever size you choose:

* **Scale to fit** (tile, button, entity, sensor, gauge, glance, light, thermostat,
  humidifier, media, alarm, weather, clock): text, buttons and spacing scale up or down
  to fill the cell. Scaling is limited so touch targets stay usable.
* **Fill and scroll** (entities, filter, calendar, to-do, logbook, markdown, plant):
  the list grows to the cell and scrolls inside it when there is more content.
  Height `auto` (the default) shows everything.
* **Fill** (history, map, picture, webpage, area): the chart, map or image stretches to
  the cell. `height` is the size used when the layout doesn't set one.

| Card | Default (columns × rows) | Minimum |
| --- | --- | --- |
| Tile | 6 × 2 (3 with a slider) | 4 × 1 |
| Template | 6 × 2 (3 vertical or with bottom features) | 3 × 1 |
| Button | 4 × 3 | 3 × 2 |
| Entity, Statistic | 6 × 2 | 3 × 2 |
| Sensor | 6 × 3 | 3 × 2 |
| Gauge | 6 × 3 | 3 × 2 |
| Glance | 12 × 2 (3 with a title) | 4 × 1 |
| Heading | 12 × 1 | 3 × 1 |
| Light | 6 × 2 to 4, by features | 4 × 2 |
| Thermostat | 12 × 5 (3 without mode buttons or presets) | 3 × 2 |
| Humidifier | 6 × 4 | 4 × 3 |
| Media | 6 × 5 | 4 × 3 |
| Alarm | 12 × 3 | 4 × 2 |
| Weather | 12 × 4 (2 without forecast) | 6 × 2 |
| Clock | 12 × 2 | 4 × 1 |
| History | 12 × 4 | 6 × 3 |
| Picture | 12 × 4 | 3 × 2 |
| Area | 12 × 3 | 4 × 2 |
| Map | 12 × 5 | 4 × 2 |
| Webpage | 12 × 6 | 3 × 2 |
| Entities, Filter, Calendar, To-do, Logbook, Markdown, Plant | 12 × auto | 3 to 4 × 1 to 3 |
| Grid | 12 × auto | 3 × 1 |

## Examples

```yaml
type: custom:pd-light-card
entity: light.kitchen
colors: ["#ff5252", "#ffeb3b", "#2196f3", "#ffffff"]
size: large
```

```yaml
type: custom:pd-gauge-card
entity: sensor.cpu_temperature
min: 20
max: 100
show_segments: true
severity:
  - { from: 0, color: green }
  - { from: 60, color: amber }
  - { from: 80, color: red }
```

```yaml
type: custom:pd-picture-card
entity: camera.front_door
entities: [lock.front_door, binary_sensor.front_door]
```

## Good to know

- Sizes: cards are tuned for roughly 800 to 1280 px wide screens. If something feels
  small or large on your tablet, set `size: large` or `size: compact` per card.
- `pd-map-card` loads tiles from tile.openstreetmap.org, so the tablet needs internet.
  Point `tile_url` at your own tile server to stay local.
- Poppins is © The Poppins Project Authors, SIL Open Font License 1.1.
