`@prt-ts/advance-data-grid` is a data grid for React. It gives a spreadsheet-like way to view, edit, group and analyse tabular data. It is built on TanStack Table v9, runs on React 18 and 19, and comes in two versions: one for shadcn/ui and one for Fluent UI v9. Both have the same features, except charts, which need the shadcn version.

Try it in the [live examples](https://prt-ts.github.io/advance-data-grid/), which show both versions.

## Start here

1. [Quick start](Quick-start): install the package and show your first Grid.
2. [Concepts](Concepts): the ideas behind the Grid, in the order to learn them.

## Guides

| Guide                                                        | What you can do with it                                            |
| ------------------------------------------------------------ | ------------------------------------------------------------------ |
| [Columns](Columns)                                 | Format, size, pin, reorder, hide, group and merge columns          |
| [Rows](Rows)                                       | Page, pin, drag and expand rows, set row heights, show Tree Data   |
| [Sorting and filtering](Sorting-and-filtering)     | Sort, filter by condition or value, search, find                   |
| [Grouping and pivoting](Grouping-and-pivoting)     | Group rows, add totals, build a pivot                              |
| [Selection and clipboard](Selection-and-clipboard) | Select rows, cells and columns, copy, paste and fill               |
| [Editing](Editing)                                 | Edit cells and rows, validate, undo, save in batches               |
| [Formulas](Formulas)                               | Let users type `=SUM(D1:D6)`                                       |
| [Export and charts](Export-and-charts)             | Download CSV and Excel files, chart a Cell Range                   |
| [Load rows from a server](Load-rows-from-a-server)             | Sort, filter, group and save on your server                        |
| [Appearance and language](Appearance-and-language)              | Colors, dark mode, density, translation, right to left             |
| [Save the layout](Save-the-layout)                     | Remember the layout, let users save views, restore where they were |
| [Build your own layout](Build-your-own-layout)             | Use the building blocks, or the logic without the UI               |
| [Data Wrangler](Data-Wrangler)                     | Clean messy data step by step, open and export Excel files         |
| [SharePoint](Use-the-Grid-in-SharePoint)                           | Use the Fluent Grid in an SPFx web part                            |
| [Keyboard shortcuts](Keyboard-shortcuts)                     | Every key the Grid understands                                     |

## Reference

- [Grid props](Grid-props): everything `<DataGrid>` accepts
- [Column options](Column-options): everything a column accepts
- [Grid methods](Grid-methods): what you can call on a Grid from code
- [Exports](Exports): every component, function and type in the package

## More

- [Glossary](https://github.com/prt-ts/advance-data-grid/blob/main/GLOSSARY.md): the exact meaning of terms such as Cell Range and Draft
- [Design decisions](https://github.com/prt-ts/advance-data-grid/tree/main/docs/adr)
- The code of the [live examples](https://prt-ts.github.io/advance-data-grid/): [`apps/web/examples`](https://github.com/prt-ts/advance-data-grid/tree/main/apps/web/examples)
