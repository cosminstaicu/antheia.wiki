# Loading animation example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/07_loadingAnimation/)

![Loading page](https://user-images.githubusercontent.com/25685804/196240436-5811447f-3796-4554-8451-e77c77ae7b6d.png)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/07_loadingAnimation/index.php). This example also uses a JavaScript file, named [scripts.js](https://github.com/cosminstaicu/antheia/blob/main/examples/07_loadingAnimation/script.js).

***

There are 2 types of loading animations that can be shown to the end user:

## Simple loading animation

![Simple loading animation](https://user-images.githubusercontent.com/25685804/196240613-25fcd5fe-3fef-41ab-8a99-049b60930826.png)

The animation can be started by calling the JavaScript function `ant_loading_start()`. The animation can be terminated by calling the JavaScript method `ant_loading_stop()`.

## Animation with progress steps

![Loading steps animation](https://user-images.githubusercontent.com/25685804/196240725-eccddc31-3da0-4ecb-91e4-d393ff06b6d6.png)

This type of loading animation requires first the steps to be defined. After the steps have been defined, the animation can be started, just like before, using the `ant_loading_start()` function. During the animation the progress of each step can be controlled. The animation can be terminated by calling  the function `ant_loading_stop()`.
