Configuration is held at `/config` directory. Config files directly placed in this directory are respectively merged (and overwrited) by workspace files in subdirectories (production and development directories) and dot files.

You can also create config file with same name and "dot" at the beginning. These files are usually ignored by VCS. It will look like this `/config/.main.cfg.php`. There has to be standard file `/config/main.cfg.php` to load dot file. It works only on development workspace.

Config supports 3 types of configuration files. Config, lookup table and json. First 2 types are php files with array.

System is auto loading these files:
- main.cfg.php - php file with array variable named `$aConfig`
- main.lt.php - php file with array variable named `$lookUpTable`
- routes.cfg.php - Contains list of allowed routes with placeholders
- assets.json - Contains list of available js and css files

## Class Config

Is available with singleton method ```\core\Config::gi()```. Controllers also have access to this instance through object property ```$this->config```.

File extensions for config files can be changed on static properties:
- cfgAffix - default `.cfg.php`
- ltAffix - default `.lt.php`
- jsonAffix - default `.json`

<br/>

| Name | Arguments | Description |
|---|---|---|
| loadConfig | string $name | Load config file |
| loadLookuptable | string $name | Load lookup table file |
| getJson | string $name | Load, parse and return content of json file |
| set | string $key, mixed $value | Set custom config variable |
| get | string $key | Get config variable provided by `loadConfig` or `set` |
| lt | string $dotSeparatedKeys | Get value from lookup table |

## Look up table

It's for specific access to array. To store custom enumerations or required structures. Access to content of it is through dot seperated keys.

Example (of course I know you can call `pi()`):

```php
//main.lt.php
<?php
$lookUpTable = [
    'math' => [
        'pi' => 3.14159
    ]
];
```

```php
//usage somewhere
$pi = \core\Config::gi()->lt('math.pi');
```

## Auto apply config

Class ```\helpers\Utils``` contains method ```applyConfig```. This method accept first argument instance of any class and second argument key from config file. Main purpose is to call on class, where you want to set up different properties. You can see usage of it in abstract model ```\models\Model::__construct()```.