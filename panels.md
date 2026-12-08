+++
title = "Panels"
weight = 4
description = "A reference for the main JoinSheets panels: Filter, Export, and Settings."
+++

"Export", "Filter", and "Settings" aren't screens -- they're toggle panels:
they open on top of the current content, stay highlighted while open, and
close when you click their header button again.
Opening one panel closes the others.

## The Filter Panel

Opens with the **Filter** button in the header and stays above the table
without hiding the data. Holds four sections:

| Section | Contents |
|---|---|
| Filter conditions | Rows of "field, operator, value". Between rows (except the first) you pick AND or OR. Conditions added through a column header's funnel icon land here too -- it's the same underlying set. |
| Grouping | Grouping levels, in order. Each level has its own summary-row aggregates: a field and a function. The available functions depend on the field's type. |
| Sorting | Sorting levels by priority, each with its own direction. The same set of levels the column header icons toggle. |
| Other | The "hide empty columns" checkbox and a "Show all" button that clears every filter condition. |

{{% tip %}}
Filter, sort, and grouping are temporary layers on top of the selection:
they apply to the table that's already built and open, and aren't saved
into the preset's display settings.
{{% /tip %}}

## The Export Panel

Holds a format choice -- Excel or CSV -- and an export button. What goes
into the file is exactly what's on screen: filters, sorting, hidden fields,
hidden empty columns, and the set column widths, all included. The file
name is generated automatically and includes the export date and time.

## The Settings Panel

Opens with the gear icon in the top-right corner and is available from any
screen.

| Section | Contents |
|---|---|
| Theme | A choice of visual theme, including an option that follows the system setting. |
| Language | The interface language: English or Russian. Applies immediately across every open tab of the app. |
| About | The app's current version and a link to the documentation site. |

Theme and language apply as soon as you pick them; the **Apply** button
just closes the panel.

## What's Next

- [Cookbook](../../cookbook/) -- these same interface elements in action:
  worked examples on the demo data, step by step.
- [Functional Requirements](../../developers/functional-requirements/) --
  a deeper technical breakdown of the app's functionality, including the
  full logic behind each element covered here.
