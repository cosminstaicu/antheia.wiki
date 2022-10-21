# init.php

The `init.php` file is not directly displayed to the end user. The script is only required by all example pages, to configure a page will all common properties. The script has two main parts:
* The first section runs when the file is required and configures the library: defines the namespaces to be used, sets up the autoload for composer and defines the cache folder location and URL;
* The second part defines a function named `init_configurePage()` that will configure a page will all common features (menus, logo, language etc.) and another one called `init_insertPageSource()` that will insert into a page a panel (the last panel in the page) with the GitHub references.