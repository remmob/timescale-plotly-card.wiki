# Timescale Plotly Card Wiki

## Table of Contents
- [Features](#features)
- [Configuration Options](#configuration-options)
- [Chart Types](#chart-types)
- [Example Configurations](#example-configurations)
- [Styling & Layout](#styling--layout)
- [Advanced Usage](#advanced-usage)
- [FAQ](#faq)
- [All Options & Styles](#all-options--styles)

---

## Features
| Feature                | Description                                                      |
|-----------------------|------------------------------------------------------------------|
| Line & Bar Charts     | Supports both line and bar chart types                            |
| Multiple Series       | Visualize multiple sensors/entities on one chart                  |
| Fill Toggle           | Enable/disable area fill per series                               |
| Right Y-Axis          | Assign series to right Y-axis                                     |
| Interactive Legend    | Show/hide series, always at least one visible                     |
| Axis Title Position   | Fully configurable via offset options                             |
| Custom Time Selector  | Flexible time range buttons, including custom, 48h, 72h           |
| Auto-Refresh          | Periodic data refresh                                             |
| Download              | Export chart as PNG, SVG, JPEG, WebP                              |
| Modebar Styling       | Customizable Plotly toolbar                                       |
| Status Text           | Optional status/tooltip line                                      |
| Advanced Styling      | Extensive color, font, and layout controls                        |

---

## Configuration Options
| Option                   | Description                                                      |
|--------------------------|------------------------------------------------------------------|
| `sensor_id`              | Single sensor entity to plot                                     |
| `entities`               | List of multiple series (see example)                            |
| `chart_type`             | `line` or `bar`                                                  |
| `fill`                   | Enable/disable area fill per series                              |
| `yaxis`                  | `left` or `right` per series                                     |
| `yaxis_title`            | Y-axis title (set to `NaN` or omit to hide)                      |
| `yaxis_title_left`       | Override left Y-axis title                                       |
| `yaxis_title_right`      | Override right Y-axis title                                      |
| `axis_title_offset_y`    | Vertical offset for axis titles                                  |
| `axis_title_offset_left` | Horizontal offset for left axis title                            |
| `axis_title_offset_right`| Horizontal offset for right axis title                           |
| `show_time_selector`     | Show/hide time range buttons                                     |
| `time_ranges`            | List of time range buttons                                       |
| `show_custom_button`     | Show/hide custom range button                                    |
| `default_range`          | Default time range                                               |
| `auto_refresh`           | Auto-refresh interval (seconds)                                  |
| ...                      | See README for full list                                         |

---

## Chart Types
- **Line Chart**: Default, smooth time series visualization.
- **Bar Chart**: Use `chart_type: bar` for column-style visualization.

---

## Example Configurations
### Single Sensor Example
```yaml
# TimescaleDB Plotly Card - Single Sensor Example
 type: custom:timescale-plotly-card
 sensor_id: sensor.temperature_woonkamer
 title: Temperature Living Room
 chart_type: line
 fill: true
 line_color: rgb(75, 192, 192)
 axis_title_offset_y: 100px
 axis_title_offset_left: 20px
 axis_title_offset_right: 40px
 time_ranges: [1h, 2h, 6h, 12h, 24h, 48h, 72h, custom]
 show_time_selector: true
 auto_refresh: 300
```

### Multiple Series Example
```yaml
# TimescaleDB Plotly Card - Multiple Series Example
 type: custom:timescale-plotly-card
 title: Living Room Climate
 entities:
   - sensor_id: sensor.temperature_woonkamer
     name: Temperature
     line_color: rgb(255, 99, 132)
     fill_color: rgba(255, 99, 132, 0.2)
     fill: true
   - sensor_id: sensor.humidity_woonkamer
     name: Humidity
     line_color: rgb(54, 162, 235)
     fill_color: rgba(54, 162, 235, 0.2)
     yaxis: right
     fill: false
 chart_type: bar
 axis_title_offset_y: 100px
 axis_title_offset_left: 20px
 axis_title_offset_right: 40px
 time_ranges: [1h, 2h, 6h, 12h, 24h, 48h, 72h, custom]
 show_time_selector: true
 auto_refresh: 300
```

---

## Database Selection

De kaart ondersteunt database keuze op kaartniveau én per serie. Dit is handig als je meerdere TimescaleDB databases hebt (bijvoorbeeld LTSS en Scribe).

### Kaartniveau

```yaml
 type: custom:timescale-plotly-card
 database: ltss  # of scribe
 sensor_id: sensor.temperature_woonkamer
```

### Seriesniveau

```yaml
 type: custom:timescale-plotly-card
 title: Klimaat woonkamer
 entities:
   - sensor_id: sensor.temperature_woonkamer
     name: Temperatuur
     database: ltss
   - sensor_id: sensor.amber_4h_average_ambient_temperature
     name: Buiten temp 4h gemiddelde
     database: scribe
```

Als zowel kaart als serie een database hebben, wint de serie-instelling.

### Opties

| Optie      | Type   | Niveau      | Beschrijving |
|-----------|--------|------------|--------------|
| database  | string | kaart/serie| Database naam zoals geconfigureerd in Timescale Database Reader |

---

## Styling & Layout
- All colors, fonts, backgrounds, and margins are configurable.
- Modebar, buttons, tooltips, and status text can be styled via YAML options.
- Axis titles are positioned using offset options for pixel-perfect placement.

---

## Advanced Usage
- Hide axis titles by setting to `NaN` or omitting.
- Always at least one legend item visible.
- Custom time selector with flexible button list.
- Download chart in multiple formats.
- Bar chart support for grouped/stacked data.

---

## FAQ
**Q: How do I hide an axis title?**
A: Set the title to `NaN` or leave it out of the config.

**Q: Can I use bar charts?**
A: Yes, set `chart_type: bar`.

**Q: How do I add a second Y-axis?**
A: Use `yaxis: right` in the series config.

**Q: How do I customize legend behavior?**
A: Legend is always interactive; at least one series remains visible.

---

## All Options & Styles

### Data Options
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| sensor_id             | string  | -       | Entity ID from TimescaleDB |
| entities              | list    | -       | List of series objects |
| downsample            | number  | auto    | Downsample interval in seconds |
| y_margin              | number  | 5       | Y-axis margin above/below values |
| height                | number  | 400     | Chart height in pixels |
| nan_as_zero           | boolean | false   | Treat NaN values as 0 |
| gap_drop_to_zero      | boolean | false   | Draw vertical drops to 0 over gaps |
| gap_drop_min_points   | number  | 2       | Minimum consecutive missing points before dropping to 0 |
| connect_gaps          | boolean | false   | Connect gaps to keep a continuous line |
| chart_type            | string  | line    | Chart type: line or bar |

### Time Selection
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| show_time_selector    | boolean | true    | Show time range buttons |
| default_range         | string  | 24h     | Initial range |
| time_ranges           | list    | [1h,2h,3h,6h,12h,24h,48h,72h,custom] | Which buttons to show |
| show_custom_button    | boolean | true    | Show/hide custom range button |
| auto_refresh          | number  | 300     | Auto-refresh interval in seconds |

### Layout & Margins
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| margin_top            | number  | 50      | Top margin |
| margin_right          | number  | 60      | Right margin |
| margin_bottom         | number  | 40      | Bottom margin |
| margin_left           | number  | 50      | Left margin |

### Axis Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| xaxis_title           | string  | Time    | X-axis title |
| yaxis_title           | string  | auto    | Left Y-axis title (set to NaN to hide) |
| yaxis_title_left      | string  | auto    | Left Y-axis title override |
| yaxis_title_right     | string  | auto    | Right Y-axis title override |
| axis_title_offset_y   | string  | 100px   | Vertical offset for axis titles |
| axis_title_offset_left| string  | 20px    | Horizontal offset for left axis title |
| axis_title_offset_right| string | 40px    | Horizontal offset for right axis title |
| grid_color            | string  | rgba    | Grid line color |

### Chart Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| line_color            | string  | rgb(75,192,192) | Line color |
| line_width            | number  | 2       | Line thickness |
| fill_color            | string  | rgba(75,192,192,0.2) | Fill color under line |
| fill                  | boolean | true    | Enable area fill under line |
| unit                  | string  | ''      | Y-axis unit label |

### Button Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| selector_background_color | string | var(--card-background-color) | Time selector background |
| button_background_color   | string | var(--primary-background-color) | Button background |
| button_border_color       | string | var(--divider-color) | Button border color |
| button_text_color         | string | var(--primary-text-color) | Button text color |
| button_active_color       | string | var(--primary-color) | Active button color |
| button_radius             | string | 4px | Button border radius |
| button_hover_color        | string | var(--secondary-background-color) | Button hover background |
| button_hover_text_color   | string | var(--primary-text-color) | Button hover text |
| button_active_text_color  | string | white | Button active text |

### Custom Range Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| custom_range_background_color | string | var(--card-background-color) | Custom range background |
| custom_range_border_color     | string | var(--divider-color) | Custom range top border |
| custom_range_text_color       | string | var(--primary-text-color) | Custom range label text |
| custom_range_label_size       | string | 13px | Custom range label size |

### Date Input Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| date_input_background_color   | string | var(--primary-background-color) | Input background |
| date_input_border_color       | string | var(--divider-color) | Input border |
| date_input_text_color         | string | var(--primary-text-color) | Input text |
| date_input_padding            | string | 4px 8px | Input padding |
| date_input_radius             | string | 4px | Input radius |
| date_input_size               | string | 13px | Input text size |
| date_input_accent_color       | string | var(--primary-color) | Input accent |
| date_input_scheme             | string | dark | Popup scheme |
| date_input_focus_color        | string | rgba(3,169,244,0.4) | Focus ring color |
| date_input_caret_color        | string | var(--primary-text-color) | Caret color |
| date_input_field_background_color | string | transparent | Inner field background |
| date_picker_icon_filter       | string | invert(0.9) | Picker icon filter |
| date_picker_icon_opacity      | string | 0.8 | Picker icon opacity |

### Apply Button Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| apply_button_padding          | string | 6px 16px | Apply button padding |
| apply_button_background_color | string | var(--primary-color) | Apply button background |
| apply_button_border_color     | string | transparent | Apply button border |
| apply_button_text_color       | string | white | Apply button text |
| apply_button_radius           | string | 4px | Apply button radius |
| apply_button_size             | string | 13px | Apply button text size |
| apply_button_hover_color      | string | var(--primary-color) | Apply button hover background |
| apply_button_hover_filter     | string | brightness(1.05) | Apply button hover filter |

### Status Text Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| show_status_text      | boolean | true    | Show/hide status text line |
| status_text_color     | string  | var(--secondary-text-color) | Status text color |
| status_text_size      | string  | 12px    | Status text size |
| status_text_padding   | string  | 8px 16px| Status text padding |
| status_text_weight    | string  | normal  | Status text weight |

### Modebar Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| show_modebar          | boolean | true    | Show Plotly modebar |
| modebar_bg_color      | string  | rgba(255,255,255,0.9) | Modebar background |
| modebar_radius        | string  | 4px     | Modebar border radius |
| modebar_icon_color    | string  | var(--primary-text-color) | Modebar icon color |
| modebar_icon_hover_color | string | var(--primary-color) | Modebar icon hover color |
| modebar_icon_active_color | string | var(--primary-color) | Modebar icon active color |

### Tooltip & Hover Styling
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| tooltip_bg_color      | string  | rgba(248, 11, 248, 0.9) | Tooltip background |
| tooltip_text_color    | string  | #ffffff | Tooltip text color |
| tooltip_border_color  | string  | rgba(255,255,255,0.2) | Tooltip border color |
| hover_line_color      | string  | rgba(120,120,120,0.8) | Vertical hover line color |

### Download Options
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| download_theme        | string  | dark    | Download theme: light or dark |
| download_format       | string  | svg     | Download format: png, svg, jpeg, webp |
| download_filename     | string  | timescale_chart | Download filename |
| download_width        | number  | 1200    | Download width in pixels |
| download_height       | number  | 600     | Download height in pixels |
| download_scale        | number  | 2       | Download scale (higher = better quality) |

### Advanced
| Option                | Type    | Default | Description |
|-----------------------|---------|---------|-------------|
| tooltip_label_text    | string  | -       | Tooltip/status label (optional) |

> **Important:** For Scribe, set the table option to `states`. For LTSS, set the table option to `ltss`. The correct table must be specified for each database in your card or series configuration:

```yaml
 type: custom:timescale-plotly-card
 database: scribe
 table: states
 sensor_id: sensor.amber_4h_average_ambient_temperature
```

```yaml
 type: custom:timescale-plotly-card
 database: ltss
 table: ltss
 sensor_id: sensor.temperature_woonkamer
```

If you use multiple databases in one card, set the `table` option for each series as needed.
