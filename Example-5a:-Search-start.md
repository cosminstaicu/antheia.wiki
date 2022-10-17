# Search start example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/05_search/)

![Start search](https://user-images.githubusercontent.com/25685804/196236437-bdcedfff-f038-4ef8-8419-9c7c67d3b387.png)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/05_search/index.php).

***

When searching through a large result set, the user can be asked to define the filters, before starting the search. The `PageSearch` class is optimized for this procedure, as it already contains the form for the search. The inputs can be directly passed to the page (the script will insert them automatically into the form).

After the "Start search" button is pressed, the script will load the next page: "Search result".