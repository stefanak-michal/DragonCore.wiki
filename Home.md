Welcome to the DragonMVC wiki!


# Installation and setup

Just copy/clone and set database in "main.cfg.php"  
For define CSS/JS config files use assets.cfg.php  
Routes definitions in routes.cfg.php

* * * 

# Debug

Available route redirect debugging, set "debug" key with any true value in config file.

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