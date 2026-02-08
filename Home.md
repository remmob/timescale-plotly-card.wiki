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
| `default_range`          | Default time range                                               