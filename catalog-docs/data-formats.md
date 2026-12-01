---
title: 'Data formats'
description: 'Supply time fields and numeric series from Grafana query results.'
sidebar_position: 2
---

The panel requires Grafana 12.3 or later. Use a data source that returns Grafana data frames containing a time field and one or more numeric fields. Multiple numeric series and multiple query frames are supported.

For example, a query could return:

| time                 | requests | errors |
| -------------------- | -------: | -----: |
| 2026-08-01T20:00:00Z |     1250 |      3 |
| 2026-08-01T20:05:00Z |     1420 |      8 |
| 2026-08-01T20:10:00Z |     1310 |      2 |

Here, `requests` and `errors` become separate plotted series. They can have any names. A field already typed as time by Grafana does not need a specific name; the panel also recognizes common `time` and `_time` fields and supports conversion of common timestamp and numeric-string values.

Configure CSV, Splunk, SQL, or other queries in their respective data sources. The panel visualizes query results; it does not upload CSV files or connect directly to those systems. If the graph is empty, check that your query returns time and numeric values and that the dashboard time range includes those timestamps. Use Grafana transformations when field types need conversion.
