+++
title = "Table Screen"
weight = 3
description = "A reference for the Table screen: column headers, search and quick filter, column width, cells, grouping, the status bar."
+++

Every operation on this screen applies on top of the already-built display
and doesn't rebuild the data from scratch.

**Column header.** Holds the column name, a sort-direction indicator if one
is set, and three icons:

| Icon | What it does |
|---|---|
| magnifying glass | Search within this column: jumps to the next row below that contains the text you typed. This is navigation, not filtering -- the other rows stay put. |
| funnel | Quick filter on the column: a "contains" condition. The icon is highlighted while a filter is set on the column. |
| bars | Cycles the column's sort: ascending, descending, no sorting. |

The magnifying glass and the funnel both open the same panel under the
header: an input field, a list of the column's first unique values (click
one to fill it into the input), and a setting for how many values that list
shows.
Enter or the button on the right applies the input, `Esc` closes the panel,
and clicking outside the panel closes it too.

**Column width** changes by dragging the header's right edge; a double
click resets it to the original width. The width is saved in the preset and
carried over into the exported Excel file.

**Cells.** The full value is shown in a tooltip on hover. A `∅` marks a
value that was deleted at the source; a value that couldn't be parsed under
the field's type is highlighted, and the tooltip says which type it was
being matched against.

**Grouping in the table.** Once grouping is set (on the
[Filter](../panels/) panel), the group header rows expand and collapse; the
number of rows in each group is shown next to its header for reference, and
"expand all"/"collapse all" buttons appear above the table.

## Status Bar

The bottom bar is always visible and doesn't scroll with the page. It shows
the dataset's key parameters: the data path, the preset name, the selected
sources and when their data is as of, the column count, and the row count
-- both the number shown after all filters are applied and the dataset's
total row count.

Next: [Panels](../panels/) -- Filter, Export, and Settings.
