---
title: 'Examples'
description: 'Mark an incident with multiple saved ranges and explanatory notes.'
sidebar_position: 4
---

## Annotate an incident

Supply query results with a time field and numeric values, then select **DigitalRCS-TimeOverlay-Panel** as the visualization. Confirm the dashboard time range includes your data.

1. Select **Range** and drag from the start to the end of the interruption.
2. Repeat to mark recovery and validation intervals. Read each elapsed duration below its highlighted range.
3. Move a range or resize either edge. Enter a precise duration such as `2d 1h 14m` when needed.
4. Select **Note**, enter "Service restored", and drag its header to position it. Resize from the lower-right handle.
5. Select an unwanted range or note and use **Delete** on the toolbar.
6. Save the dashboard after edits. Dashboard save permission is required to retain the result.

Notes are positioned relative to the plot area, not attached to a data point. They stay visible without hovering.

## Explore an interval

Use **Select** and drag horizontally, or use **Zoom in**, **Zoom out**, and **Zoom all**. With **This panel only**, this changes a temporary viewport over loaded data; it does not request finer-resolution samples. Refer to [Panel options](options.md) for reset behavior and dashboard-wide zoom.

## Include overlays in a report

Save the dashboard before using your Grafana rendering or reporting facilities. The renderer needs access to the plugin and data sources. Saved overlays are panel content; the temporary zoom window is not saved or reproduced in a separate rendering session. TimeOverlay does not provide its own PDF exporter.
