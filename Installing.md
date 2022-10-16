# Installation procedure for Antheia

Use [composer](https://getcomposer.org) to install Antheia into your project:

```sh
composer require antheia/antheia
```

After the installation you need to set up a cache folder for the library. This folder must have a corresponding URL path and the library needs to have write permission on it. The folder can be set up, at runtime using the dedicated method: `Globals::setCache(string $url, string $path)`.