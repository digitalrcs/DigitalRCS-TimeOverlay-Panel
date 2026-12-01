---
title: 'Troubleshooting'
description: 'Resolve empty charts, missing overlays, zoom resets, and report differences.'
sidebar_position: 5
---

## The graph is empty

Check that the query returns a time field and numeric values and that the dashboard time range includes their timestamps. Use Grafana transformations to convert field types when needed. Configure CSV, SQL, or other queries in their data sources; the panel does not upload CSV files.

## Notes or ranges disappear after reload

Save the dashboard after creating, editing, moving, resizing, or deleting overlays. Confirm you have permission to save. Unsaved overlays are not available to another viewer or a separate reporting session.

## Zoom changes or resets

Choose **This panel only** to avoid changing the dashboard range. Local zoom resets when the time range changes, when the mode changes, or when the panel reloads. A relative range can move on refresh. **Zoom all** restores the panel's effective dashboard or override bounds.

Local zoom only uses loaded samples. For finer detail, change the query or dashboard range rather than expecting extra samples from local zoom.

## A report differs from the interactive view

Save overlays first and verify the renderer can access the plugin and data sources. The temporary local zoom is not stored with the dashboard. The overlay toolbar is hidden on render routes. Test your organization's report path before relying on it.

If these checks do not resolve the problem, [report an issue](https://github.com/digitalrcs/DigitalRCS-TimeOverlay-Panel/issues) with Grafana and plugin versions, browser details, and a sanitized reproducer. Omit credentials, customer records, and sensitive dashboard content.
