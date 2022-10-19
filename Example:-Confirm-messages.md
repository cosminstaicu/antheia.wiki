# Confirm messages example page

See the page live on [antheia.voipit.ro](https://antheia.voipit.ro/vendor/antheia/antheia/examples/06_confirmation/)

![182013238-2aeb7c24-20e6-4268-829d-b513f44b47b0](https://user-images.githubusercontent.com/25685804/196239730-f89f3881-9eaa-409a-a350-8bb501eb37de.png)

Check the PHP source code for the page on [Antheia repository](https://github.com/cosminstaicu/antheia/blob/main/examples/06_confirmation/index.php). This example also uses a JavaScript file, named [scripts.js](https://github.com/cosminstaicu/antheia/blob/main/examples/06_confirmation/script.js).

***

There are several types of confirmation messages that can be shown to the end user:

## Full page message

![Full page](https://user-images.githubusercontent.com/25685804/196239419-7711e538-eb8c-4123-9401-907bba1e804e.png)

This is a message that will be displayed using a full page picture as a background. The message can not be closed, the user needs to wait for the animation to finish.

The message can be set from the PHP code, to be displayed on load, before any other page content, using the `setInfoMessage` of the page object.

A message can also be triggered at runtime, by calling the JavaScript function `ant_message`.

Optionally, the message can be set to close on click, by setting the 3rd parameter of the function (either PHP or JavaScript) to true.

![Full page with close](https://user-images.githubusercontent.com/25685804/196239822-ef0ffc39-8822-4e2d-8350-27347c354fb3.png)

## Small message (toast type)

A small message, that slides to the bottom right side of the page can be triggered, using the same methods described above, but with no image parameter passed.

![Toast](https://user-images.githubusercontent.com/25685804/196239907-d6d0ff0c-eb2e-42cd-994f-35387f32d5e6.png)

## Info message (alerts and errors)

Info messages (equivalent to the alert function from JavaScript) can be triggered using the JavaScript method `ant_alert.quickInfo`. If an error message is needed, with a callback function defined, for when the user closes the message, then the JavaScript method `ant_alert.quickError` should be used.

![Alerts](https://user-images.githubusercontent.com/25685804/196240003-1757b308-4b56-4537-8095-631a706e7e17.png)

## Confirm message

For getting a user information (with a button to confirm the operation and a button to reject it) then the JavaScript method `ant_confirm.quick` should be used. The method has two callbacks, one for confirmation and one for reject.

![182013899-212d5bd9-dc4d-401a-815c-e2ec3cb68421](https://user-images.githubusercontent.com/25685804/196240080-8d68f0fe-7523-4e98-954e-d1bfd586a3d8.png)