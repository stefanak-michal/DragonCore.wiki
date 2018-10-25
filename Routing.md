## Configuration

Routing works with config file (```/config/routes.cfg.php```) through core it calls specified controller and method. Config file contains examples and explanation comments.

Router will take first match from config file.

## Generating

Standart url generate looks like this ```\core\Router::gi()->getUrl('homepage', 'index');```. It calls ```/controllers/Homepage.php``` and public method index(). Use first lowercase letter. System will uppercase it automatically for filename.

For homepage url you can use shortcut ```\core\Router::gi()->getHomepageUrl();```.

To redirect user somewhere else you can use ```\core\Router::gi()->redirect();```. It supports message which is passed as cookie. In debug mode redirecting showing custom page with more information about call.