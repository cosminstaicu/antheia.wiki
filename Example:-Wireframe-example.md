# Wireframe example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/02_wireframe/)

![Wireframe example](https://user-images.githubusercontent.com/25685804/196057308-baefe821-3b19-4a8e-a340-f4982fb9a8fa.png)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/02_wireframe/index.php).

***

The library used the 12 column system, for items positioning. The viewport is divided into 12 virtual columns. Each item can occupy from 1 up to 12 columns, in width. Different widths can be set up, depending on the width of the viewport/device. A panel, for example can have 12 columns, when viewed on a narrow screen, like a mobile phone, but only 4 columns when viewed on a large desktop screen.

There are 2 types of structures/wireframes. A fluid wireframe will stretch within all available space (for example, the entire screen width will be divided into 12 columns). A fixed structure will have have only 4 values, depending on the viewport width.

The example shows both wireframe types, in different configuration. Try to resize the page, to check the panel resizing and reposition, depending on the viewport size.