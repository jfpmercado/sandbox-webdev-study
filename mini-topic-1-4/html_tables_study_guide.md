**Title:** HTML Tables Study Guide
**Subject:** Web Development — Phase 1: HTML Foundations
**Topics:**
  * Proper Use of HTML Tables (Tabular Data vs. CSS Layout)
  * Core Table Building Blocks (`<table>`, `<tr>`, `<td>`, `<th>`)
  * Row Grouping and Column Alignment Rules
  * Semantic Table Sections (`<thead>`, `<tbody>`, `<tfoot>`)
  * Spanning Multiple Columns and Rows (`colspan` & `rowspan`)
**Summary:** A focused review of HTML data tables—reinforcing your strong command of semantic table sections, cell alignment, and `colspan`/`rowspan` merging while clarifying the two concepts you missed on QuizFlex: reserving `<table>` elements strictly for two-dimensional tabular data rather than page layout, and understanding that `<th>` defines header cells inside a `<tr>` rather than creating a new row on its own.
**Key Concepts:**
  * **Tabular Data vs. Page Layout (Review Focus):** Modern HTML restricts `<table>` elements to displaying two-dimensional rows and columns of related data (such as comparisons, schedules, or statistics). Although 1990s websites used tables with empty cells to arrange navbars and sidebars, modern web development uses CSS for all page layout—and HTML5 places no three-column cap on tables.
  * **Header Cells (`<th>`) vs. Data Cells (`<td>`) (Review Focus):** Inside a table row (`<tr>`), `<th>` defines a header cell for a column or row (and defaults to bold text), whereas `<td>` defines a standard data cell. Importantly, `<th>` does **not** start a new horizontal row on its own—it must still be wrapped inside a `<tr>` element just like `<td>`.
  * **Table Rows (`<tr>`) and Cell Flow:** Every horizontal row in a table must be explicitly wrapped in `<tr>...</tr>`. Writing `<td>` or `<th>` elements directly inside `<table>` without `<tr>` tags causes all cells to render side by side on a single horizontal row.
  * **Column Alignment & Empty Cells:** Every row in a standard grid should account for the same total number of columns. If a middle value is unknown in one row, leaving out its `<td>` shifts subsequent cells to the left under the wrong column headers—insert an empty `<td></td>` placeholder to keep columns aligned.
  * **Semantic Table Sections (`<thead>`, `<tbody>`, `<tfoot>`):** Wrapping rows in `<thead>` (for one or more header rows), `<tbody>` (for primary data rows), and `<tfoot>` (for cumulative totals, averages, or summary rows at the bottom) improves code readability and screen reader accessibility. Note that `<thead>`, `<tbody>`, and `<tfoot>` still require `<tr>` elements around `<th>` or `<td>` cells.
  * **Merging Cells with `colspan` and `rowspan`:** Use `colspan="N"` on a `<th>` or `<td>` to stretch a cell horizontally across `N` columns, and `rowspan="N"` to stretch a cell vertically across `N` rows. When outer header cells in Row 1 use `rowspan="2"`, Row 2 of `<thead>` only needs `<th>` elements for the remaining sub-columns.
**Vocabulary List:**
  * **Tabular Data:** Information structured naturally into a two-dimensional grid of rows and columns where each intersection represents a specific data point.
  * **`<table>` Element:** The outer HTML container representing a two-dimensional data table.
  * **`<tr>` (Table Row):** The element that groups a horizontal row of `<th>` or `<td>` cells together.
  * **`<th>` (Table Header):** A cell element inside a `<tr>` that labels a column or row of data and defaults to bold styling.
  * **`<td>` (Table Data):** A standard cell element inside a `<tr>` holding a single piece of table data.
  * **`<thead>`, `<tbody>`, `<tfoot>`:** Semantic section wrappers inside `<table>` that group header rows, main body rows, and summary footer rows.
  * **`colspan` Attribute:** An attribute on `<th>` or `<td>` specifying how many columns wide a single cell should span horizontally.
  * **`rowspan` Attribute:** An attribute on `<th>` or `<td>` specifying how many rows tall a single cell should span vertically.
**Key Questions:**
  * Why is using `<table>` elements with empty cells to lay out page navigation and sidebars avoided in modern web development, and what technology handles layout instead?
  * Does a `<th>` element automatically start a new horizontal row, or what parent wrapper does it require?
  * What happens visually if you omit a `<td>` for a missing middle value in a 4-column table row, and how do you fix the alignment?
  * Which semantic wrapper (`<thead>`, `<tbody>`, or `<tfoot>`) belongs around a bottom row showing column totals and averages?
  * In a 4-column table where Row 1 of `<thead>` contains `<th rowspan="2">Animal</th>`, `<th colspan="2">Average Mass</th>`, and `<th rowspan="2">Flighted</th>`, how many `<th>` elements belong inside Row 2 of `<thead>`?