# Tables example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/tables/)

![Tables](https://user-images.githubusercontent.com/25685804/196896824-70437a5f-2a2d-4998-9a06-ac32e3c2f590.png)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/tables/index.php).

***

The library allows fast usage for 2 types of tables:
 - a formatted table, using the selected theme colors (by using the `Table` class);
 - plain html table, with no special formatting (by using the `TablePlain` class).

Both types of tables can be inserted into any element that implements the `HtmlCode` interface (wireframe cells, panels, other table cells etc.).

The example page shows both types of tables, with different options like horizontal scroll, colspan etc.