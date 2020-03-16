# Config

Available css and js files are defined in `assets.json` file in config directory. It contains `key: value` structure where `key` is a usable name when defining assets and `value` is filename.

# Usage

In code call make a call to register assets. First argument is a `key` from config file. There is two available constants, one for CSS and one for JS files.
```php
\helpers\Assets::add('default', \helpers\Assets::TYPE_JS);
``` 

It will be rendered with call usually placed in <head> in layout file.
```php
<?= helpers\Assets::draw() ?>
```