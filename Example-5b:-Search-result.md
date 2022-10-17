# Search start example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/05_search/results.php)

![05b](https://user-images.githubusercontent.com/25685804/196236945-5327bc77-780a-4495-b50b-ed9a1d908352.png)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/05_search/results.php).

***

The search results page can display search results along with the active search filters, for further refining the result set.

The filters are placed on the upper part of the page. By default, the filters are hidden and can be toggled by clicking the link with the number of results.

![Screenshot1](https://user-images.githubusercontent.com/25685804/182012683-8819f717-d5a3-46a9-bf1b-30996b9df8fc.png)

After the link has been pressed the search filters can be refined.

![Screenshot2](https://user-images.githubusercontent.com/25685804/182012717-b7d5a075-1364-4ea5-8ea3-2c0bd20443e5.png)

The results added to the page are just data containers. Using the `setListType()` method (from the page object) the render to be used on the data container can be selected. Inside the example file, the `LIST_TYPE_ACCORDION` value is set. But, just below the line there are 2 additional commented lines, that will show the other 2 available renders.