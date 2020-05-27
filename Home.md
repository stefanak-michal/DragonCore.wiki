Welcome to the DragonMVC wiki!


# Installation and setup

Just copy/clone. Set all important things in "config" directory. Start developing.

* * *

# Config

For different development workspaces you can create same config file with prefix "." (.main.cfg.php) in config directory.  
To define CSS/JS config files use `assets.json`. This file is used by helpers\Assets.  
Routes definitions you can find in "config/routes.cfg.php".

## Autoconfig

Class ```\helpers\Utils``` contains method ```applyConfig```. This method accept first argument instance of any class and second argument key from config file. Main purpose is to call on class, where you want to set up different properties. You can see usage of it in abstract model ```\models\Model::__construct()```.

* * * 

# CLI running


Win
```
php.exe <path to script file in project scripts folder> <production|development>
```

Linux
```
./runcli.sh -v <script name with or without .php>
```

Argument -v is optional, means verbose output.