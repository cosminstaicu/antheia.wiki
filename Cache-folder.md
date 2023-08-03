# Cache folder

Antheia uses a cache folder, to ease up the processor load when outputting pages. It is used for caching pixel-based icons, CSS and JavaScript files and some other files. The library needs write permissions on the folder, and it must have a valid URL (as it is accessed by the browser).

The folder is set up, at runtime, using the PHP method:

`Globals::setCache(string $url, string $path);`

## Pixel-based icons

All raw icons used by the library are stored in two zip files (one for the 32x32 pixels version of the icon and one for the 16x16 pixels version). The zip files are stored inside the Media/Icons folder. When an icon is requested, the library will open the zip file, extract the icon and place it inside the cache folder. Any further requests for that icon will used the already cached file, without extracting it again.

The library can also create a single image, based on two icons: a 32x32 pixel one with another icon of 16x16 pixels places on the bottom right corner. When such a file is requested, the library will extract both images from the zip file, then render them into a final image. This final image will be also placed inside the cache folder. Further requests will serve the file straight from the cache folder.

## CSS and JavaScript files

To simplify the developing process, the library contains several CSS and JavaScript files, mainly one file for each item/process/entity. You can find these files inside the Scripts/Css and Script/JavaScript folder. When the library runs for the first time, it will create a single CSS file and a single JavaScript file, inside the cache folder. Using this method, the browser need only one request for the entire JavaScript environment, same for CSS also.

## Other files

On the first run, the library will create, inside the cache folder, a CSV list with all pixel-based icons, the PHP file used by the Date input selector and the PHP file used for generating the pixel based icons from javascript.
