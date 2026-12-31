# Poppins-Deck

34 modern Home Assistant dashboard cards and a Template Badge, with the original 8" tablet layout and adaptive phone layouts. One file, no dependencies,
Poppins is embedded (no internet needed for the font). Every card has a visual editor and
the same appearance options. By default each card keeps its own colors (light color, weather
condition, thermostat mode, theme accent).

## Install

1. Copy `poppins-deck.js` to `/config/www/poppins-deck/poppins-deck.js`
2. Settings > Dashboards > ⋮ > Resources > Add resource
   URL `/local/poppins-deck/poppins-deck.js`, type **JavaScript module**
3. Hard-refresh the tablet (or clear the app cache in the HA companion app). Do the same after you replace the file with a newer copy, since browsers keep the old one cached

HACS users: publish the contents of this folder at the root of a public GitHub repository named `poppins-deck`. Add that repository URL in HACS as a custom repository of type *Dashboard*, then download Poppins-Deck. If your repository uses GitHub releases, create a new release from the optimized commit so HACS can offer the update. Clear the browser or companion app cache after updating.

When migrating from an earlier differently named release, update the dashboard resource URL and replace the former custom-card prefix with `custom:poppins-deck-` in existing dashboard YAML, including nested cards.
Requires a current HA release (2024.8+ recommended) and a browser from 2023 or newer.

## Settings typography

All visual card editors use Home Assistant's default typography (Roboto, Noto,
sans-serif), including labels, inputs, dropdowns, switches, expandable sections,
helpers and nested native selectors. The editor font is locally isolated from
Poppins and inherited custom font variables; native code and long-form font
roles retain their Home Assistant defaults. The dashboard card visuals continue
using the embedded Poppins font. No global theme styling is changed.

## Name field

All 31 card editors have a native Home Assistant **Name** field. On Home Assistant
2026.4 or newer, cards with a single entity use the native entity-name selector,
including custom text and entity, device, area and floor name components.
Older Home Assistant versions and cards without a single entity use the native text
field. Leaving the field blank keeps the usual automatic name or untitled layout.

Existing YAML is unchanged: cards that used `name` still use it, and cards
that used `title` still store the Name setting as `title`. The optional Clock
name is displayed above the time. The Template name supplies the default primary
label; an explicitly configured `primary` template still takes precedence.

## Tile — Keep State Color Always

The Tile card has a native **Keep State Color Always** switch directly below
**State color**.

- **On (default):** a fixed selected color remains applied regardless of the
  entity state, including the active tint, solid fill or outline chosen by Style.
- **Off:** the selected color applies only to active states (on, open, detected,
  etc.). Inactive states (off, closed, clear, etc.) return to the card's normal
  inactive appearance.
- **State (automatic):** leaving the color picker on State continues to follow
  Home Assistant state coloring regardless of the switch.

Existing fixed-color Tile configurations default to On. The switch can also
be configured in YAML:

```yaml
type: custom:poppins-deck-tile-card
entity: binary_sensor.front_door
color: green
keep_state_color_always: false
```

## Tile and Template — optional action pill

Enable **Show Action Button** in the Tile or Template visual editor to display a small state-tinted
pill at the right of the entity name. Set **Button Label** (default: Details), **Button Color** (native color picker; State retains
the original card tint), and **Button Action**:

- **More Info** — open the selected Button Entity (including a different sensor).
  Without a target, use the card entity (if configured).
- **Navigate** — select a dashboard or view using the native Navigation Path picker.
- **Perform Action** — select a Home Assistant action, its target and data, with the
  native action editor. Confirmation is supported.
- **Toggle** — toggle a selected entity or the card entity.

The button is off by default and does not change the card's usual tap, hold, or
double-tap actions. Hidden settings are retained when switching actions or disabling
the pill. The pill fits narrow layouts without horizontal scrolling; long labels
truncate and the complete label is accessible on the button. On the Template card,
the pill appears beside the title in horizontal layouts or below the text in vertical
and very narrow layouts. Inline features wrap beneath the main row on narrow cards.
The Template Badge is unchanged.

Example:

```yaml
type: custom:poppins-deck-tile-card
entity: sensor.living_room_temperature
show_action_button: true
action_button_label: Climate
action_button_color: blue
action_button_mode: navigate
action_button_path: /dashboard-tablet/climate
```

## Alarm modes

The Alarm Card defaults to **Home** and **Away** selected in the native mode
checkboxes. Night, Vacation and Custom are unchecked unless explicitly selected.
Only modes supported by the alarm entity are displayed as arm buttons.
Existing explicit `modes` lists, including an empty list, are preserved.

## Gauge — colored segments

Minimum and Maximum still set the gauge range, but the endpoint numbers are no
longer displayed on the card. The current reading, unit and name remain visible. Both arc endpoints remain rounded when colored segments are enabled; interior color boundaries remain clean.

Enable **Show Colored Segments** to reveal the native editable segment list.
Each segment has a **Starting value** number field and **Color** picker.
Add, edit or remove rows; the selected color continues until the next threshold.
If no segments have been configured, the default is green at the minimum,
amber at 50% of the range and red at 80% of the range. Existing `severity`
lists are preserved, including when the display toggle is turned off and back on.
The segments remain configurable in YAML using the existing `severity` key.

## Heading — native Home Assistant card with Poppins

The card uses Home Assistant's actual Heading card and native visual editor.
It follows Home Assistant's title and subtitle styles, theme colors, sizing,
navigation, badge configuration and actions. The display font is Poppins;
the settings use the native Home Assistant editor's own typography.

**Show White Background** adds a white pill behind the full heading and badges,
with dark title/subtitle text and compact padding for contrast. This optional
setting defaults to off, leaving the native transparent appearance in place.
YAML: `show_white_background: true`.

**Bold Text** uses Poppins SemiBold (600) for the heading title without
changing font size, icon size or layout. No white text or icon shadows remain.
It and Show White Background are mutually exclusive: turning either on turns
the other off. Both default to off. YAML: `bold_text: true`; if both are true in
YAML, Bold Text wins. Legacy `show_shadow: true` is migrated to Bold Text unless
an explicit `bold_text` value is configured.
Each native heading badge has its own compact white pill and retains its native
icon color and actions regardless of bold mode. The navigation chevron sits
closer to the text and stays stationary when hovered.

The recommended configuration uses the native keys:

```yaml
type: custom:poppins-deck-heading-card
heading: Living room
heading_style: title
icon: mdi:sofa
badges:
  - type: entity
    entity: sensor.living_room_temperature
    show_state: true
```

Existing Poppins-Deck `title` values and legacy entity badges are migrated
automatically. Previous custom-only card background, alignment, radius, size,
color and badge-color controls are replaced by native Heading options.
The native subtitle style is available (not a separate second line).
See https://www.home-assistant.io/dashboards/heading/ for the full native options.

## Statistics graph

A dedicated card wraps Home Assistant's native Statistics Graph, separate from
the History Graph and single-value Statistic cards. It retains all native
options, data sources, interactions, energy-date selection and line, stacked
line, bar and stacked bar graphs. The wrapper uses an immediate loading placeholder during the first native module load, incremental chart discovery, zero-duration graph draw animations, and skips native reconfiguration when only the rounding setting changes. Statistics still come from the native recorder query. The native editor uses Home Assistant fonts;
the graph uses embedded Poppins, a 17 px semibold title (600 weight) matching the standard card titles, with 8 px bottom header padding, 24 px white card corners,
a soft default graph palette and subtle axis styling. Hovering or tapping a graph shows a compact white tooltip containing only the selected numeric value(s) with available units and a smaller timestamp in the Home Assistant locale/time format. Day, week, month and year use evenly spaced calendar ticks on the time axis with adaptive density on resize and zoom. Their tooltips show the date only (including the year); hour and five-minute aggregation retain the time. Entity and statistical method names are omitted from the tooltip. The upper-right header History link and chevron are hidden and non-interactive. Legend labels no longer link to History or show a chevron; series visibility toggles and other graph interactions are preserved. The native-style Data point rounding setting offers Automatic (default) or 0–5 decimal places in a dropdown for plotted values and tooltips. It does not change stored statistics. Legacy precision settings of 6–10 are capped at 5. The optional YAML key is `data_point_rounding`. Native Sections sizing
is retained with a minimum width no greater than six columns to allow two
charts side by side on a 12-column section.

```yaml
type: custom:poppins-deck-statistics-graph-card
title: Temperature history
entities:
  - entity: sensor.living_room_temperature
    name: Living room
  - entity: sensor.outside_temperature
    name: Outside
days_to_show: 7
period: day
chart_type: line
stat_types:
  - mean
```

Replace example IDs with your own statistics-capable sensors. For all native
configuration options, see https://www.home-assistant.io/dashboards/statistics-graph/

## Button — icon size and layout

The Button uses the same standard icon size as the Light Card (44 px circle,
24 px icon at regular scale). The native **Vertical layout** switch defaults to
on, placing the name and state below the icon. Turn it off to place them
beside the icon. YAML: `vertical: false` for the horizontal layout. Card size
and grid-cell fitting continue to scale the content. Horizontal Buttons use the
same 6 × 2 default and 4 × 2 minimum grid footprint as a Light Card without extra
controls, with matching natural height and icon gap. The vertical Button remains
4 × 3 by default. Explicit dashboard grid sizes may override these defaults.

## Entity and Statistic — title font size

The Entity and Statistic Cards have a native **Title Font Size (px)** setting from 8 to 32 px
(in 0.5 px steps), defaulting to 12.5 px at regular scale. Set
`title_font_size: 18` in YAML for example. Long titles are automatically
truncated with an ellipsis and the full title is available on hover. The size
applies only to the title, not the value, unit, icon or secondary text.

## Entities — individual names, colors and icons

In the Entities Card visual settings, select entities and open the **Entity Names**
section directly below the Entities picker. Each entity has its own Name field,
native State Color picker and native Icon picker;
the name fields are labeled Entity Row 1, Entity Row 2, and so on, in entity list order (excluding sections and dividers). Duplicate entities have separate fields. On current
Home Assistant versions (2026.4+), the native entity-name selector supports
custom text and entity, device, area and floor name components. Older versions
use a native text field. Clear a custom name to restore the entity's default label.

Custom colors stay visible in all states, including passive sensors; select State
to restore the card’s default color behavior. Clear an icon to restore the entity's
default icon. Editing preserves row order, actions, control options, sections and
dividers. Overrides are stored as `name`, `color` and `icon` in the existing
`entities` list. The underlying entity itself is unchanged. Show Header Toggle
is no longer in visual settings; existing `show_header_toggle` YAML is honored.

## Glance — individual names and state colors

Select entities in the Glance Card visual editor, then use **Entity Names** directly
below the Entities picker to set each Entity Row's display name and native State
Color. A fixed color applies to both the icon and its matching tinted background,
including inactive states and passive sensors. Select State to restore the original
card color behavior, or clear the name to restore the entity's default display name.
Existing per-entity icons and actions, grid sizing and visibility options are retained.
These overrides are saved in the existing `entities` list, not on the entities themselves.

Use **Entity Name Font Size (px)** and **Display Value Font Size (px)** to adjust
the name and state/value text independently for all entities on that Glance card.
Both native sliders range from 8 to 32 px (0.5 px increments) and retain the
existing responsive scaling. Defaults are 15 px and 16 px respectively.

## Options every card shares

| Option | What it does |
| --- | --- |
| `color` | The native Home Assistant **State color** picker. **State color is the default.** On most cards it colors only the icons, using Home Assistant's theme color for the entity's state (per item on cards that list several entities); the background fade and other accents keep the card's own color. On the Thermostat, Weather, Clock, Alarm and Light cards it colors the whole card with their own state colors (thermostat mode, weather condition, alarm state, the light's color). Or pick a fixed color for the whole card: `accent`, `amber`, `black`, `blue`, `blue-grey`, `brown`, `cyan`, `deep-orange`, `deep-purple`, `disabled`, `green`, `grey`, `indigo`, `light-blue`, `light-green`, `lime`, `orange`, `pink`, `primary`, `purple`, `red`, `teal`, `white`, `yellow` |
| `variant` | `soft` (default tint), `solid` (filled when active) or `outline` (cards with an on/off state) |
| `title_alignment` | Native **Title Alignment** dropdown: Left (default) or Center. Centers the heading/name in its available space, retaining adjacent icons and controls. Existing cards without this option retain their original alignment. |
| `size` | `compact`, `regular` (default) or `large`. In an auto-height layout it scales type and touch targets. In a fixed grid cell the scale-to-fit cards fill about 82% / 92% / 100% of the cell |
| `radius` | Corner radius in px (default 24) |
| `tap_action` / `hold_action` / `double_tap_action` | Standard HA actions. Default: toggle for switchable things, more-info otherwise; hold opens more-info |

The editor shows all of these under *Appearance* and *Actions*. Per-row icons and other row-specific settings, and names in Picture cards,
can still be set in the code editor with
`- entity: light.x` / `name:` / `icon:`.

## Which card replaces which

| Home Assistant card | Poppins-Deck card |
| --- | --- |
| Mushroom Template card | `poppins-deck-template-card` (all Mushroom Template options, drawn like the Tile card, see below) |
| Tile | `poppins-deck-tile-card` (adds a brightness / position / volume slider; optional action pill; adjustable top/bottom padding in Appearance) |
| Button | `poppins-deck-button-card` |
| Entity | `poppins-deck-entity-card` |
| Sensor | `poppins-deck-sensor-card` (value + smooth history graph, `hours`, `graph: area/line`) |
| Gauge | `poppins-deck-gauge-card` (`min`, `max`, `severity` thresholds with colors, `show_segments`) |
| Glance | `poppins-deck-glance-card` (`columns`) |
| Entities | `poppins-deck-entities-card` (`show_header_toggle`, `max_height`, section/divider rows) |
| Heading | `poppins-deck-heading-card` (`badges`) |
| Grid, Horizontal stack, Vertical stack | `poppins-deck-grid-card` (`mode: grid / vertical / horizontal`, `columns`, `gap`, `cards`) |
| Light | `poppins-deck-light-card` (`colors` swatch list) |
| Thermostat | `poppins-deck-thermostat-card` (`step`, `show_modes`, `show_presets`, `show_temperature_zones`, `temperature_zones_path`). Optional **Show Temperature Zones** adds a mode-tinted **All Zones** navigation pill; the conditional native Navigation Path picker selects the destination. Off by default; the chosen path is retained when disabled. Defaults to 12 columns × 5 rows with the mode buttons shown, 3 rows with neither mode buttons nor presets (4 with presets only, 6 with both) and scales its content to fill whatever grid size you give it (with `show_modes: false` the target temperature grows to use the space; use the HA more-info dialog or the `off` mode to power it down). Color follows the selected mode: heat orange, cool blue, heat/cool orange-to-blue, auto green, dry amber, fan teal, off grey |
| Humidifier | `poppins-deck-humidifier-card` |
| Media control | `poppins-deck-media-card` |
| Alarm panel | `poppins-deck-alarm-card` (`modes`). When the panel needs a code, Arm and Disarm open the card's own popup: a ten-key pad for numeric codes, and the tablet keyboard never opens by itself (a text code gets a field you tap to type in) |
| Weather forecast | `poppins-deck-weather-card` (`forecast_type`, `forecast_count`, `weather_data`) |
| Clock | `poppins-deck-clock-card` (`format`, `show_seconds`, `timezone`, `greeting`, `align`, `show_weather`). With `align: left` and `show_weather: true` the current weather sits on the right side of the clock (`weather_entity` picks which one; default is your first weather entity). The option is greyed out in the editor when no weather integration is set up. **Weather Tap Action** opens More Info by default, or choose Navigate and use the native Navigation Path selector (`weather_tap_action: navigate`, `weather_navigation_path: /dashboard-name/view`). The tap settings apply only to the weather section; the destination is retained when the action is switched back to More Info. An invalid or missing path falls back to More Info |
| History graph | `poppins-deck-history-card` |
| Statistics graph | `poppins-deck-statistics-graph-card` (native visual editor, long-term statistics) |
| Statistic | `poppins-deck-statistic-card` (`stat_type`, `period`) |
| Calendar | `poppins-deck-calendar-card` (agenda) |
| To-do list, Shopping list | `poppins-deck-todo-card` |
| Logbook | `poppins-deck-logbook-card` |
| Markdown | `poppins-deck-markdown-card` (templates supported) |
| Webpage / Iframe | `poppins-deck-webpage-card` |
| Picture, Picture entity, Picture glance, Picture elements | `poppins-deck-picture-card` (`image`, `entity`, `entities`, `elements` with `x`/`y` %) |
| Area | `poppins-deck-area-card` (`toggle_domains`, `alert_classes`, `navigation_path`) |
| Plant status | `poppins-deck-plant-card` (also `sensors:` list for any soil/plant sensors) |
| Map | `poppins-deck-map-card` (OpenStreetMap tiles; `dark_map`, `zoom`, `tile_url`) |
| Gas Price | `poppins-deck-gas-price-card` (GasBuddy regular fuel) |
| Weather Radar | `poppins-deck-radar-card` (Pirate Weather animated radar) |

Not replaced: Conditional (works fine inside `poppins-deck-grid-card`), Energy cards, Badges
(use `poppins-deck-heading-card` badges or `poppins-deck-glance-card`).

## Template card (`poppins-deck-template-card`)

The Template card uses a native text input for color so that Jinja expressions remain supported.

Every option of the Mushroom Template card, with the look of the Tile card. Text, icon, color, picture and badge
fields are Home Assistant templates, rendered by Home Assistant itself.

```yaml
type: custom:poppins-deck-template-card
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
| `padding_top`, `padding_bottom` | Independent Top Padding and Bottom Padding (0–16 px at regular scale). Default 16 preserves original spacing. Narrow phone layouts cap padding at their existing responsive limits. Also available on Tile Card (not Template Badge). |
| `features`, `features_position` | Home Assistant card features (for example `light-brightness`), `bottom` or `inline`. YAML only. Needs a Home Assistant that has card features |
| `entity_id` | Extra entities whose changes should refresh the templates |
| `tap_action`, `hold_action`, `double_tap_action` | Card actions. Default tap opens the entity's details |
| `icon_tap_action`, `icon_hold_action`, `icon_double_tap_action` | Actions for the icon only. If unset the icon uses the card actions |

Templates can use `entity`, `area`, `user` and `config`. Actions also support `fire-dom-event`.

## Weather Forecast Card

The Weather Forecast Card uses Poppins, larger medium-weight current temperature,
semibold metric values, rounded pastel weather tiles, and an adaptive forecast
strip. It grows vertically with the number of tiles and adapts from four metric
columns on wide cards to fewer columns on narrow cards. The default forecast is five
days; the editor supports daily, hourly, and twice-daily forecasts (0–8 items,
depending on the weather provider).

Forecast periods automatically display the available nonzero precipitation
probability beneath the high/low temperatures (or below the temperature in an
hourly forecast). The percentage and matching rain, snow or mixed icon use
small blue Poppins styling, with a solid-filled 12 px icon centered vertically against the percentage. A generic precipitation droplet is used when
the provider does not identify the precipitation type. If separate rain and
snow probabilities are supplied, both can be shown. Missing, invalid and
zero-percent chances are hidden. Existing text and icon sizes are unchanged.

In the visual editor, **Custom Weather Data** contains both built-in weather
measurements and custom sensor/attribute items in one list. Previously displayed
built-in measurements start enabled and additional weather attributes are offered
disabled. Toggle **Include in card** on or off for each item without losing its
settings. Expand **Customize** to change the entity, attribute, name, icon, native
State Color, unit and decimal precision. Choose a source entity or leave it blank
for the main weather entity, and choose an attribute or leave it blank for the
entity state. The arrow buttons reorder any item, including built-in
measurements, and Remove deletes it permanently. Add weather item allows any
additional sensor or weather attribute.

**Show Feels Like Temperature** (enabled by default) displays smaller text beneath
the current condition. The optional **Feels Like Entity** selector accepts a
temperature sensor or weather entity. Leave it blank to automatically detect the
main weather entity's `apparent_temperature`, `feels_like_temperature` or `feels_like`
attribute. A selected sensor takes precedence and updates as its state changes.
If its value is unavailable or nonnumeric, the line is hidden. A different source
temperature unit is shown explicitly rather than silently converting it.
Disabling the toggle retains the selected entity. **Show name** independently
controls the main current-weather heading. Missing metric values display an em dash;
unavailable provider data is not invented. Custom unit labels do not convert measurements.
Timestamp values are displayed in the Home Assistant time zone.

Existing configurations using `show_details` and `weather_data` preserve their
previous visible tiles until the list is first edited. Editing the list saves its
explicit contents with `weather_data_mode: manual`; `enabled: false` hides an item.
In manual mode the list is authoritative and removed attributes are not
automatically reinserted. Newly available provider attributes can be added from
the attribute picker. A manual empty list displays no metric tiles.

Example:

```yaml
type: custom:poppins-deck-weather-card
entity: weather.home
name: Weather
forecast_type: daily
forecast_count: 5
show_feels_like: true
# Optional: omit to detect the main weather entity attribute automatically.
feels_like_entity: sensor.apparent_temperature
weather_data_mode: manual
weather_data:
  - attribute: humidity
    name: Humidity
    icon: mdi:water-percent
    color: "#2196f3"
    decimals: 0
    enabled: true
  - attribute: pressure
    enabled: false
  - entity: sensor.outdoor_wind_gust
    name: Gusts
    icon: mdi:weather-windy
    color: "#4caf50"
    decimals: 1
  - entity: sensor.uv_index
    name: UV index
    icon: mdi:weather-sunny
    color: amber
  - entity: sun.sun
    attribute: next_rising
    name: Next sunrise
    icon: mdi:weather-sunset-up
    color: amber
```

## Gas Price Card

Requires the [GasBuddy integration](https://github.com/firstof9/ha-gasbuddy) and a
station with a standard Regular Gas price sensor. In the dashboard card picker,
select **Poppins-Deck · Gas Price**, then select the GasBuddy station. The default
Sections footprint is 12 columns × 2 rows. Only the regular standard/credit price
is displayed; cash, deal, other fuel grades and EV data are not included.

- **Price Color** is the standard Home Assistant color picker (blue by default). The selected color is mixed
  with white for the price panel and darkened for its graph line; price text stays
  dark and trend indicators use green/red/neutral.
- The station name, address, price and confirmation time are obtained from the
  integration. Street and city/state/postal code appear on separate address lines when those details are available. US ZIP codes display the first five digits only. The optional Name field replaces the station name, not a heading.
- The logo uses the station picture or logo URL supplied by the integration's
  attributes or a related logo/image sensor. If no usable logo is exposed, or the
  image cannot load, a neutral fuel icon is displayed. An optional **Station logo
  entity** override is available inside Sensor overrides.
- The graph and percentage change are enabled by default, with 168 hours of
  history and a 24-hour comparison. Both features can be switched off separately
  or their time windows changed (1–720 hours). History is requested no more than
  once every ten minutes; missing data is left blank rather than fabricated.
- Optional sensor overrides support explicitly selecting the Regular Gas and
  Last Updated entities. Use the native tap/hold/double-tap action selectors.
  The price panel opens more-info for the Regular gas sensor by default.
- If the GasBuddy integration is not loaded or registered, the card displays a message to install and configure it first. If GasBuddy is available but no station is selected, the card prompts for a station instead. The card does not poll GasBuddy directly or install the integration.

Example (normally configured through the visual editor):

```yaml
type: custom:poppins-deck-gas-price-card
device_id: YOUR_GASBUDDY_DEVICE_ID
price_color: blue
show_trend: true
trend_hours: 168
show_trend_indicator: true
trend_indicator_baseline_hours: 24
```

The station discovery, logo handling, price formatting, recorder-response
handling, color selection and actions were tested with representative GasBuddy
data fixtures. Home Assistant 2026.12.3 selector validation passed. A live
GasBuddy account and running Lovelace frontend were not available for end-to-end
verification.

## Weather Radar Card

Add the Weather Radar card from the visual card picker. Its default title
matches the Weather Forecast card at 21 px, Poppins weight 600. The radar
icon is also 21 px and sits in a smaller 30 px tinted circle. The animated
radar uses Pirate Weather's public radar feed and USGS National Map background
tiles by default. This avoids dependence on OpenStreetMap's shared tile
servers for the radar card. The browser needs internet access to both services;
coverage and update availability depend on the providers. USGS map detail
is primarily for the United States and its territories.

The native **Background map provider** setting supports USGS National Map
(default), OpenStreetMap (subject to its tile usage policy), Custom tile
provider, or No background map. For Custom, enter an authorized HTTPS
tile URL containing `{z}`, `{x}` and `{y}`, and the provider's required
attribution. The card will not load an incomplete custom configuration.
For example, a licensed CARTO or MapTiler template can be used with your
own provider-issued credentials. Credentials in a dashboard are visible
to dashboard users. No automatic retries or alternative OSM hostnames
are used to circumvent provider blocks.

Map services and data available from U.S. Geological Survey, National
Geospatial Program. USGS: https://basemap.nationalmap.gov/arcgis/rest/services/USGSTopo/MapServer
OpenStreetMap tile policy: https://operations.osmfoundation.org/policies/tiles/

- Auto-refresh is enabled by default, every 3 minutes. The visual editor
  allows 1–10 minutes or disabling automatic refresh.
- Refresh fetches the latest available radar frames without resetting
  the center, zoom or play/pause choice. The previous usable layers remain
  available during a failed refresh.
- Tap the clock button directly left of Recenter to switch between observed
  frames only and observed plus forecast frames. A highlighted clock indicates
  that forecast frames are included. The button choice is remembered locally
  in the browser across radar refreshes, configuration reapplication, layout
  changes, card recreation and dashboard reloads. The saved Include forecast
  setting remains the default; explicitly changing it resets the remembered
  choice. The dashboard card and fullscreen view share one remembered mode;
  switching either button updates the other view. The preference uses the
  dashboard path, configured card name and radar location (or the card's
  explicit ID, if present), not the zoom, styling, map source or dimensions.
  Previous-version preferences are migrated when available for the same
  configuration. Cards with the same name and radar location on the same
  view share their preference; unique names distinguish them. Preferences
  are not synchronized to other browsers or devices.
  When browser storage is unavailable the choice is retained for the current
  page session.
- Tap the Weather Radar title or the fullscreen icon to the right of Recenter
  to expand the same live radar to the entire dashboard viewport. The full
  screen view retains the forecast selection, position, zoom, animation,
  timeline, legend, attribution and automatic refresh. Tap the circular light-red X
  close icon or title again, or press Escape, to restore the dashboard card. This
  uses the browser's native modal dialog (not operating-system fullscreen);
  a modern browser with modal dialog support is required.
- Pan, pinch or zoom with the map controls, recenter, play/pause and scrub
  the timeline. Observed and forecast frames are distinguished.
- Map navigation is coalesced: while panning or rapidly zooming, the current
  map is transformed for a responsive preview and tiles redraw after a short
  125 ms idle period. Offscreen tile work is cancelled, overlapping loaded
  basemap tiles are reused, and small movements within the same tile grid
  retain radar frames. Tile loading is capped at 12 concurrent image requests
  per card, with a 10-second per-image timeout. The decoded radar frame cache
  shrinks for larger viewports; noncached frames load on demand, so initial
  playback may be slower on very large screens or slow connections. Extremely
  large viewports use a lower tile zoom and scale both the map and radar
  together, reducing image memory without changing geographic alignment.
  Closing or removing the card releases obsolete image work and timers.
- Default map height is 250 px (7 Sections rows). Adjust map height from 160 to 900 px; the map also responds to dashboard
  section sizing. Set an initial zoom, opacity, palette, snow/smoothing,
  lightning, storm arrows, legend, location marker and light/dark map theme
  using the native visual editor.
- Location defaults to Home Assistant's configured home coordinates. Select
  a location entity or supply latitude and longitude to override it.
- Familiar radar palettes have an approximate color legend; other palettes
  display the palette name rather than an unverified intensity scale.

```yaml
type: custom:poppins-deck-radar-card
name: Weather Radar
autoplay: true
auto_refresh: true
refresh_interval: 3
include_forecast: true
zoom: 8
height: 250
color_scheme: '7'
basemap_provider: usgs
```

Radar feed documentation: https://docs.pirateweather.net/en/latest/API/radar/

## Phones and tablets

The standard tablet and desktop styles, grid defaults, controls, colors and native visual editors are unchanged. Phone portrait and short touch-device landscape layouts use the available card width to wrap text, controls and weather data, rearrange the VOC and gas price panels, and keep charts and maps contained. More room is provided for touch interactions. This does not require a new setting or a new resource URL.

Content-heavy cards (including Govee, Winix and generic air purifiers, glance, light, thermostat, humidifier, media, alarm, clock and gas price) request automatic row height on phones when no fixed row count has been saved. In Sections, a previously saved explicit row count continues to take precedence. If a phone card has too little height, use automatic height or increase its rows in Home Assistant's layout editor; internally scrollable cards keep their controls accessible. The native dashboard layout determines placement, order and column widths. Other cards retain their existing sizing behavior.

## Sections grid sizes

On tablets and desktops, each card reports a default size to the sections layout (12 columns per section, rows
of 56 px) and can be resized in the dashboard editor down to the minimum shown. Cards
adapt to whatever size you choose:

* **Scale to fit** (tile, button, entity, sensor, gauge, glance, light, thermostat,
  humidifier, media, alarm, clock): text, buttons and spacing scale up or down
  to fill the cell. Scaling is limited so touch targets stay usable.
* **Template and Tile padding:** under Appearance, reduce Top Padding and/or Bottom Padding from 16 to 0 px. Reducing padding shortens the visible card without changing the icon or text scale for the same layout. Masonry and auto-row Sections use natural height. Fixed-row Sections retain their grid allocation, so there may be unused space beneath the shorter card; adjust the rows in the Layout tab if desired. Very short fixed slots scroll content inside their bounds. Icon badges retain a small top inset to avoid clipping.
* **Fill and scroll** (entities, calendar, to-do, logbook, markdown, plant):
  the list grows to the cell and scrolls inside it when there is more content.
  Height `auto` (the default) shows everything.
* **Fill** (history, map, picture, webpage, area): the chart, map or image stretches to
  the cell. `height` is the size used when the layout doesn't set one.

| Card | Default (columns × rows) | Minimum |
| --- | --- | --- |
| Tile | 6 × 2 (3 with a slider) | 4 × 1 |
| Template | 6 × 2 (3 vertical or with bottom features) | 3 × 1 |
| Button | 4 × 3 vertical / 6 × 2 horizontal | 3 × 2 vertical / 4 × 2 horizontal |
| Entity, Statistic | 6 × 2 | 3 × 2 |
| Sensor | 6 × 3 | 3 × 2 |
| Gauge | 6 × 3 | 3 × 2 |
| Glance | 12 × 2 (3 with a title) | 4 × 1 |
| Heading | Full section width × auto | 3 columns, content height |
| Light | 6 × 2 to 4, by features | 4 × 2 |
| Thermostat | 12 × 5 (3 without mode buttons or presets) | 3 × 2 |
| Humidifier | 6 × 4 | 4 × 3 |
| Media | 6 × 5 | 4 × 3 |
| Alarm | 12 × 3 | 4 × 2 |
| Weather | 12 × auto | 4 × 2 |
| Clock | 12 × 2 | 4 × 1 |
| History | 12 × 4 | 6 × 3 |
| Statistics graph | Native grid defaults | Up to 6 columns minimum, native minimum height |
| Picture | 12 × 4 | 3 × 2 |
| Area | 12 × 3 | 4 × 2 |
| Map | 12 × 5 | 4 × 2 |
| Gas Price | 12 × 2 | 6 × 2 |
| Govee Air Purifier | 12 × 2 | 6 × 2 |
| Weather Radar | 12 × 7 (adjustable height) | 4 × 5 |
| Webpage | 12 × 6 | 3 × 2 |
| Entities, Calendar, To-do, Logbook, Markdown, Plant | 12 × auto | 3 to 4 × 1 to 3 |
| Grid | 12 × auto | 3 × 1 |

## Examples

```yaml
type: custom:poppins-deck-light-card
entity: light.kitchen
colors: ["#ff5252", "#ffeb3b", "#2196f3", "#ffffff"]
size: large
```

```yaml
type: custom:poppins-deck-gauge-card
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
type: custom:poppins-deck-picture-card
entity: camera.front_door
entities: [lock.front_door, binary_sensor.front_door]
```

## Good to know

- Sizes: cards are tuned for roughly 800 to 1280 px wide screens. If something feels
  small or large on your tablet, set `size: large` or `size: compact` per card.
- `poppins-deck-map-card` loads tiles from tile.openstreetmap.org, so the tablet needs internet.
  Point `tile_url` at your own tile server to stay local.
- Poppins is © The Poppins Project Authors, SIL Open Font License 1.1.

Gas Price editor: graph history and price comparison hours support typing, pasting, and arrow controls (whole numbers from 1 to 720). Incomplete input is retained while editing; invalid values revert to the last valid value on leaving the field.


## Template Badge

Use **Edit dashboard → Add badge → Poppins-Deck · Template Badge** in the badge area at the top of a view. It uses the same JavaScript resource as the cards. All existing Template Card fields, templates, actions and YAML features also work in this badge. The visual editor additionally provides **Transparent Background**, **Bold Text**, **Badge Width (px)** and **Minimum Badge Height (px)**, **Primary Text Size (px)** and **Secondary Text Size (px)**. Text sizes default to 13 and 11.5 px respectively, with a range of 8–32 px in 0.5 px steps. The existing Size preset scales them as before. Zero width or height means automatic; the existing compact, regular and large Size presets adjust the content scale. Width is limited to the available space. The default radius of 40 produces a fully rounded pill. Width and height are set through the badge editor because badges do not use the Sections card resize grid.

```yaml
badges:
  - type: custom:poppins-deck-template-badge
    primary: "{{ states('sensor.temperature') }} °F"
    secondary: Living room
    icon: mdi:thermometer
    color: blue
    size: regular
    transparent: false
    bold_text: false
    badge_width: 0
    badge_height: 0
    primary_text_size: 13
    secondary_text_size: 11.5
```


## Air Purifier

Add **Poppins-Deck · Air Purifier** to a dashboard. Default size: 6 columns × 2 rows; additional dropdowns request extra rows. All controls and display items are editable in the native visual editor.

- Main entity: fan, switch or input_boolean. Optional Power Entity overrides it.
- Speed Control Style: Segmented, Slider or Compact Selectors. The main fan is used automatically if it supports speed. Optional Speed Entity accepts fan, number, input_number, select or input_select. Native discrete speed options are retained; long segmented controls scroll within the group. The selected control style stays in place when the purifier switches off, with the last known capability data retained. The explicit Hide Controls When Off setting still hides the control row. Numeric speed steps are configurable.
- Mode: main fan presets or a separate fan/select/input_select entity. Add or remove extra select/input_select entities.
- Air Quality: optional numeric or categorical sensor. Blue Excellent, green Good, orange Fair, red Poor. Thresholds 12, 35 and 55 are illustrative starting values only; configure them in the sensor's own units, and choose lower or higher is better. Text aliases and rating labels are customizable.
- Filter Life: select an entity reporting remaining percent (0–100). Missing data is shown as unavailable, never a fabricated reading.
- Show/hide each item, change name, icon, state color, size, dividers, card background, and actions. Hide controls while off if desired.

```yaml
type: custom:poppins-deck-air-purifier-card
entity: fan.air_purifier
name: Air Purifier
speed_style: segmented
air_quality_entity: sensor.purifier_air_quality
filter_entity: sensor.purifier_filter_life
show_mode: true
grid_options:
  columns: 6
  rows: 2
```


## Winix Air Purifier

Add **Poppins-Deck · Winix Air Purifier**. This is separate from the generic Air Purifier card and works with the [Winix integration](https://github.com/iprak/winix). The default layout is 12 columns × 2 rows. Select a main fan; available sensors on the same device are discovered automatically. Individual entity overrides and display toggles are available in the native editor.

- Header: purifier icon, name, power, air quality, remaining filter life, VOC value and history graph. The icon and its tinted background follow the actual air-quality rating; when a rating is missing the normal state icon color is used. Air quality and remaining filter life use the same larger text size. The VOC panel uses one native color for its light background, dark graph and text.
- Numeric air quality: Excellent (blue), Good (green), Fair (orange), Poor (red). The default ascending boundaries (12, 35, 55) are illustrative starting values, not a health standard. Configure the thresholds and direction for the actual sensor units. Native categorical Winix states retain their integration-specific labels and color mapping.
- VOCs: picks a matching VOC/TVOC sensor first, or a Winix gas sensor if available. A gas sensor may report an uncalibrated relative reading rather than VOC concentration. The display uses the entity's actual value and units. The native editor allows manual entity selection, graph visibility, graph duration (1–720 hours, default 24), and color.
- Main row: segmented, slider or compact speed controls and preset mode. The selected control layout stays stable when powering off.
- Optional additional sensors: PM1.0, PM10, gas sensor, gas level, CO2, RPM, purification index, maximum filter life and custom dropdowns. Features vary by model. PM2.5, PlasmaWave, brightness and lock controls and their old settings are removed from this card.
- An existing dashboard that explicitly saved its grid dimensions may need to be resized once to 12 × 2. Optional extra data can request additional rows.

```yaml
type: custom:poppins-deck-winix-air-purifier-card
entity: fan.winix
speed_style: segmented
voc_graph_hours: 24
grid_options:
  columns: 12
  rows: 2
```

## Govee Air Purifier

Add **Poppins-Deck · Govee Air Purifier** after installing and configuring the
[GoveeLife integration](https://github.com/disforw/goveelife). Select a GoveeLife
fan entity representing an air purifier. The card uses only Home Assistant entity
states and standard fan services; no additional API keys or cloud polling are required
by Poppins-Deck itself.

The native visual editor offers name, icon, State Color, power visibility, remaining
filter-life visibility and optional entity override, filter label, speed visibility and
style (Segmented, Slider or Compact Selectors), operating mode visibility, dividers,
and standard appearance and actions. Air quality, history charts, nightlights and
other brand-specific options are excluded.

If the GoveeLife purifier exposes a filterLifeTime sensor, the card automatically
finds it on the same registered device. The optional filter entity is for a sensor
reporting remaining life from 0–100%; unavailable readings display a dash.
Speed controls use the native percentage step and GoveeLife's discrete speed
mapping (for example, 33%, 66%, 100% for three speeds). Preset/work modes are read
from the fan's actual preset_modes list, not hard-coded. The mode named gearMode is displayed as Presets. In that mode, segmented speeds 1, 2 and 3 are labeled Sleep, I and II respectively; the device's original mode and speed service values are preserved. Additional speeds retain their original numbering. When a model has no
supported speed or modes those controls are omitted; when powered off, known
controls stay in the chosen layout. A missing capability while off may temporarily
disable that control until the device reports it again. Changing a speed can turn
the purifier on through GoveeLife.

The tablet default is 12 columns × 2 rows, with a 6-column minimum. Narrow phones
can request auto height and wrap controls; any manually saved grid rows retain
Home Assistant's normal precedence.

```yaml
type: custom:poppins-deck-govee-air-purifier-card
entity: fan.govee_air_purifier
speed_style: segmented
```
