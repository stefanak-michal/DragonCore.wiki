# Config

Available css and js files are defined in `assets.json` file in config directory. It contains `key: value` structure where `key` is a usable name when defining assets and `value` is filename.

# Usage

In code call make a call to register assets. First argument is a `key` from config file. There is two available constants, one for CSS and one for JS files.
```php
\helpers\Assets::add('default', \helpers\Assets::TYPE_JS);
``` 

It will be rendered with call, usually placed in `<head>` in layout file.
```php
<?= helpers\Assets::draw() ?>
```

# Versioning

System is automatically putting file update time as a version of it. There is no need to manually update or specify it.

# Minimize

There is no automatic minize system, but it supports minimized versions. For example if you have asset file `default.js` and `default.min.js`, system will use `default.js` in development and `default.min.js` in production.