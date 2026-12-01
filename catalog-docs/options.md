---
title: 'Panel options'
description: 'Configure zoom, range highlights, notes, point markers, and line appearance.'
sidebar_position: 3
---

Edit the panel to configure these options.

| Option               | Type         | Default         | Purpose                                                                          |
| -------------------- | ------------ | --------------- | -------------------------------------------------------------------------------- |
| Zoom behavior        | Select       | This panel only | Zooms loaded data locally, or changes the entire dashboard time range.           |
| Time range color     | Color picker | `#FF9830`       | Sets the highlight background.                                                   |
| Time range opacity   | Slider       | `20`            | Sets background opacity from 0 to 100 percent; text and borders stay opaque.     |
| Note color           | Color picker | `#FFDB5C`       | Sets the note background.                                                        |
| Note opacity         | Slider       | `55`            | Sets note background opacity from 0 to 100 percent.                              |
| Show points          | Toggle       | On              | Draws point markers for timestamp/value hover details.                           |
| Point size           | Slider       | `5`             | Sets marker size from 1 to 15.                                                   |
| Line style           | Select       | Straight        | Uses straight segments or curved lines.                                          |
| Show legend          | Toggle       | On              | Displays series labels.                                                          |
| Show overlay toolbar | Toggle       | On              | Shows the range, note, and interaction controls; render routes hide the toolbar. |

## Zoom behavior

In the panel editor, set **Zoom behavior**:

- **This panel only** (default): drag to zoom or use the zoom buttons without changing the dashboard time picker or other panels. Zoom out is capped at the dashboard range; **Zoom all** resets to that range.
- **Entire dashboard**: retains the previous behavior, changing Grafana's shared time range and refreshing the affected panels.

Panel-only zoom uses data already loaded; it does not request finer-resolution samples. The viewport is temporary and resets when the dashboard time range changes, including a moving relative range on refresh, when the mode changes, or when the panel reloads. A panel time override, if configured, supplies the reset bounds for that panel. Existing saved panels without a zoom setting now use panel-only zoom; select Entire dashboard to retain the old behavior.

Range overlays keep their timestamps and durations while the visible portion is clipped to the zoomed window. Notes retain their position within the panel. Save the dashboard to persist the zoom behavior setting and overlays; the temporary zoom window is not saved or included in a separately rendered report.

## Field settings

The panel enables color, unit, decimals, and display name field settings. To assign a series color, add an override that matches that field and choose its color. It does not require a threshold color scheme. For Grafana's field controls, refer to [Configure standard options](https://grafana.com/docs/grafana/latest/panels-visualizations/configure-standard-options/).

Refer to [Examples](examples.md) for moving, resizing, and deleting overlays.
