+++
title = "Data Screen"
weight = 1
description = "A reference for the Data screen: sources and fields, joins, filter conditions, presets."
+++

Where does the data come from?

| Block | What's in it |
|---|---|
| Data directory | The path to the data folder, relative to `index.html`. The **Refresh manifest** button re-reads the data at the given path, or switches to a different directory. |
| Import from Excel | A `.xlsx` file picker. Only appears if the optional [JoinSheetsImport](https://github.com/JoinSheets/JoinSheetsImport) module is wired in; without it, the block is absent. |
| Sources and fields | A list of every data source: description, row count, as-of time, a freshness flag. A checkbox adds the source to the selection; the `+`/`−` button expands the list of fields available for that source to pick from. The key field is marked "key". |
| Joins between sources | Appears once more than one source is checked: one row per source after the base one. Each row sets the join type (LEFT, RIGHT, INNER, FULL), the left-hand side, and the match fields on both sides. |
| Conditions | Filter conditions on the sources' raw fields -- field, operator, value. Applied in order with AND, right after the joins. |
| Preset name | The current settings set's name. Next to it, a reminder that changes save automatically as this tab's default preset. |

Buttons at the bottom of the screen: **Apply and open table** (build the
result), **Download preset**, **Load preset**, **Reset to base**.

{{% tip %}}
An unselected field isn't just hidden -- it's never read from the source
file at all. So narrowing the field set here is the main way to work with
data that doesn't fit in the browser's memory all at once.
{{% /tip %}}

Next: the [Fields](../fields/) screen -- which columns end up in the
resulting table, and how each one is computed and displayed.
