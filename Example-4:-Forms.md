# Forms example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/04_forms/)

![Forms](https://user-images.githubusercontent.com/25685804/196235555-23e4ae99-2f60-4a7e-ab55-458091e41f89.png)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/04_forms/index.php).

The example uses 3 additional files:

* [dragDropUpload.php](https://github.com/cosminstaicu/antheia/blob/main/examples/04_forms/dragDropUpload.php) used for the drag and drop file upload example;
* [query.php](https://github.com/cosminstaicu/antheia/blob/main/examples/04_forms/query.php) used for the search input processing;
* [script.js](https://github.com/cosminstaicu/antheia/blob/main/examples/04_forms/script.js) that manages the number input validation and the file drop upload process.

***

Antheia has many types of inputs for form elements. This page shows all of them, placed inside a panel.

Each type o element can have a validation function (written in JavaScript) that will be called when the input is changed. Based on the return value, the library will display a valid or invalid symbol near the input.

If an input value needs to be changed, please use the function `ant_forms_updateValue()` so all frontend features can be enabled. An example is shown using the "Set date to..." button, on the bottom of the example page.