# Forms example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/forms/)

![Forms](https://github.com/cosminstaicu/antheia/assets/25685804/ee48d5fa-f20b-4310-8089-161faf5c7eee)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/forms/index.php).

The example uses 3 additional files:

* [dragDropUpload.php](https://github.com/cosminstaicu/antheia/blob/main/examples/forms/dragDropUpload.php) used for the drag and drop file upload example;
* [query.php](https://github.com/cosminstaicu/antheia/blob/main/examples/forms/query.php) used for the search input processing;
* [script.js](https://github.com/cosminstaicu/antheia/blob/main/examples/forms/script.js) that manages the number input validation and the file drop upload process.

***

Antheia has many types of inputs for form elements. This page shows all of them, placed inside a panel.

Each type o element can have a validation function (written in JavaScript) that will be called when the input is changed. Based on the return value, the library will display a valid or invalid symbol near the input.

If an input value needs to be changed, please use the function `ant_forms_updateValue()` so all frontend features can be enabled. An example is shown using the "Set date to..." button, on the bottom of the example page.