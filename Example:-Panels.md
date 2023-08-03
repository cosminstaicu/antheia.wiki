# Panels example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/panels/)

![Panels](https://github.com/cosminstaicu/antheia/assets/25685804/bdada296-7dc4-4e85-94c1-b64a4cbf4f56)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/panels/index.php). This example also uses a JavaScript file, named [scripts.js](https://github.com/cosminstaicu/antheia/blob/main/examples/panels/script.js).

***

Almost every information displayed to the user is placed inside a panel. You can choose from different types of panels, depending on the information to be shown:

* Default panels (`Panel` class);
* Panels that are optimized for name-value pairs (`PanelInfo` class);
* Panels for form elements, with input labels, responsive label positioning etc. (`PanelInput` class);
* Panels for file browsing, with custom icons, automatically generated based on the file extension (`PanelFileBrowser` class).

Keep in mind that all special panels are just classes that are extending the default class. So, you can add almost anything inside a panel, even regular html code.