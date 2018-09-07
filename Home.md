Welcome to the DragonMVC wiki!


# Installation and setup

Just copy/clone. Set all important things in "config" directory. Start developing.

* * *

# Config

For different development workspaces you can create same config file with prefix "." (.main.cfg.php) in config directory.  
To define CSS/JS config files use `assets.cfg.php`. This file is used by helpers\Assets.  
Routes definitions you can find in "config/routes.cfg.php".

* * * 

# Debug

Development workspace has automatically turned on debug system. You can turn it off with setting up `"debug" => 0` in main config file.  
Another option to disable or enable debug system is get url parameter `?debug=0` or `?debug=1`.

Core is automatic generating debug output with loaded files, timers and queries. It's stored as html in directory `project_root/tmp/debug/`. Url on this file is available in requested url headers.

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