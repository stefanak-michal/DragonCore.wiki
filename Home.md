Welcome to the DragonMVC wiki!


# Installation and setup

Just copy/clone and set database in "config/main.cfg.php".  
For different development configurations you can create same config file with prefix "." (.main.cfg.php) in config directory.  
For define CSS/JS config files use assets.cfg.php - This file is readed by core Router for generating asset url.  
Routes definitions in "config/routes.cfg.php".

* * * 

# Debug

Available route redirect debugging, set "debug" key with any true value in config file.

Core is automatic generating debug output with loaded files, timers and queries. It's stored as html in directory `project_root/tmp/debug/`.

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