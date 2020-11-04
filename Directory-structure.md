## assets
- Contains css/js/media files.

## components
- User defined classes for specific block logic.

## config
- All configuration files.

## controllers
- Main application logic.
- Controller class needs to extend App class.

**App class provides**
- beforeMethod and afterMethod which are called before and after called public method by router.
- shortcut for core Router, View and Config classes
- help method "param" to get values from GET, POST, FILES, etc.

## core
- Core logic.

## helpers
- Helping usually static methods.

## models
- Database table models for access.
- Model class needs to extend Model class.

## scripts
- Cron/shell scripts.

## vendor
- Directory for 3rd classes.

## views
- View and element files.