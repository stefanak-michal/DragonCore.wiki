## Configuration

Routing works with specification in config with key "routes", usually specified in file ```/config/routes.cfg.php```. This file is autoloaded.

## How it works

Router will take first match from config file.  
Namespace word `controllers` is automatically prefixed. Available placeholders are %i (int), %d (double with dot) and %s (string).

```php
$aConfig = [
    'routes' => [
        // <project_host>/homepage/index -> controllers/Homepage->index()
        'homepage/index',
        // <project_host>/course/6-some-title -> controllers/Homepage->course(int $i, string $s)
        'course/%i-%s' => 'Homepage/course',
        // you can group routes by controller
        'OtherController' => [
             // <project_host>/do-something -> controllers/OtherController->someMethod()
             'do-something' => 'someMethod'
        ],
        // nested controller
        'admin/Dashboard' => [
             // <project_host>/admin/dashboard -> controllers/admin/Dashboard->index()
             'admin/dashboard' => 'index'
        ],

        //You can also use this style
        \controllers\admin\Dashboard::class => [
             //some routes
        ]
    ]
];
```

## String placeholder

To read string from url with placeholder `%s` default regular expression is `[\w\-]+`. You can specify own with config key `routeStringRegex`.

## Generating

Standard url generate looks like this ```\core\Router::gi()->url(Homepage::class, 'index');```. It calls ```/controllers/Homepage.php``` and public method `index()`.

For homepage url you can use shortcut ```\core\Router::gi()->homepage();```. What is homepage is specified by [[Config]].

To redirect user somewhere else you can use ```\core\Router::gi()->redirect();```. It supports message which is passed as cookie. In debug mode redirecting showing custom page with more information about call.