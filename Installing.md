# Installation procedure for Antheia

Antheia requires 2 php extensions that, in most cases, are not installed by default: `gd` and `zip`. Make sure that these extensions are installed and enabled.

Use [composer](https://getcomposer.org) to install Antheia into your project:

```sh
composer require antheia/antheia
```

After the installation you need to set up a cache folder for the library. This folder must have a corresponding URL path and the library needs to have write permission on it. The folder can be set up, at runtime using the dedicated method: `Globals::setCache(string $url, string $path)`.