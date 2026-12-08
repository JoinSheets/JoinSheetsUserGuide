+++
title = "User Guide"
weight = 2
description = "A reference for the JoinSheets interface: the Data, Fields, and Table screens, panels, and the status bar."
+++

This is a reference for the JoinSheets interface -- the three main screens,
the pop-up panels, and the status bar at the bottom of the window.

{{< mermaid >}}
%%{init: {'block': {'padding': 40}}}%%
block-beta
columns 2
T("Table"):2
D("Data") F("Fields")
D --> F
F --> D
D --> T
T --> D
F --> T
T --> F
classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
class D,F,T stage
{{< /mermaid >}}

## Header and Navigation

The top bar is the same on every screen: the JoinSheets logo and name (the
logo links to the project's live demo). The main menu holds the buttons for
switching between the main screens, and -- furthest to the right -- the gear
icon for settings. If the current preset has a description, it's shown as a
second line in the header, the same way it appears as the table's title on
the Table screen.

Which buttons you see depends on where you are:

| Current screen | Buttons in the header |
|---|---|
| **Data** | "← To Fields", "To Table →" |
| **Fields** | "← To Table", "To Data →" |
| **Table** | "Export", "Filter", "Fields", "Data" |
| any | the gear icon -- "Settings" |

The buttons that lead to the Table screen are disabled until a table has
been built. "Export", "Filter", and "Settings" aren't screens -- they're
toggle panels on top of the current content; see [Panels](./panels/) for how
they open and close.

## Reference Sections

- [The Data Screen](./data/) -- data sources and fields, joins, and the
  filter conditions that narrow the dataset before the table is built.
- [The Fields Screen](./fields/) -- the field card, calculation methods,
  data types.
- [The Table Screen](./table/) -- column headers, cells, grouping, the
  status bar.
- [Panels](./panels/) -- the main panels: Filter, Export, Settings.

## What's Next

If this is your first time opening JoinSheets, start with the
[Quick Start](../quick-start/) -- it walks you through the whole path from
opening the app to exporting a result in a few minutes. Worked, step-by-step
examples on the demo data live in the [Cookbook](../cookbook/).
