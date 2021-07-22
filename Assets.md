# Config

Assets files should be located in `assets` directory.

# Usage

In code make a call to register assets. First argument is a path to asset file relative to assets directory. Helper supports css and js files.
```php
\helpers\Assets::add('css/default.css');
``` 

It will be rendered with call, usually placed in `<head>` in layout file.
```php
<?= helpers\Assets::draw() ?>
```

# Versioning

System is automatically putting file update time as a version of it. There is no need to manually update or specify it.

# Minimize

There is no automatic minize system, but it supports minimized versions. For example if you have asset file `default.js` and `default.min.js`, system will automatically use `default.min.js` in production.