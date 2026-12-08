+++
title = "Fields Screen"
weight = 2
description = "A reference for the Fields screen: the field card, calculation methods, data types, conditions on computed fields."
+++

While no field has been selected yet on the Data screen, this screen asks
you to do that first. If you don't configure any fields here explicitly,
the final display gets every selected source field, with the default
display settings.

Each field is one card, corresponding to one column of the resulting table;
the order of the cards sets the order of the columns. A field card holds:

- **Name** -- the column's name in the resulting table;
- **Calculation method** -- "field", "coalesce", or "formula";
- **Data type** -- text, number, date, or boolean;
- **Calculation source** -- defines the input data for computing the field
  (depends on the method, see below);
- the **hide in table** checkbox -- the field is still computed and
  available to conditions, but won't be shown in the resulting table and
  won't be exported;
- the `↑` `↓` `✕` buttons -- change the column order and remove the field.

What "Calculation source" holds depends on the calculation method:

| Method | What's configured |
|---|---|
| **field** | Pick one joined source field. |
| **coalesce** | A list of inputs, each with its own field and trust weight; the "+ input" button sets their order and lets you remove them; a toggle for how a deleted or missing value (`DELETE`) from the higher-weight source behaves. |
| **formula** | A list of inputs, each automatically assigned a letter alias (A, B, …); the formula string itself. A parse error is shown under the input, with a list of available functions next to it. |

The chosen data type adds its own value-parsing settings: for a date, the
input and output format; for a number, the decimal separator; for a
boolean, the list of "true" tokens.

Below the field list:

- **Source fields (as-is)** -- a button per selected source field: adds it
  as a column without renaming it;
- **+ field** -- adds a blank card where you can set your own settings;
- **Conditions on fields** -- a second pass of conditions, this time on the
  computed fields' names, including hidden ones;
- **Apply and open table** -- the same functionality as on the
  [Data](../data/) screen.

Next: the [Table](../table/) screen -- the finished result and working with
it.
