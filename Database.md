# MySQL / MariaDB

Framework has support for MySQL/MariaDB database with [MeekroDB](https://meekro.com/) library. Model files should be located in `models` directory and they have to extend MySQL class.

Constructor accepts config key. This key is used with `\core\Config::apply()`. [[Config]]

## Sample configuration:

```php
//config file
'mysql' => [
    'user' => 'root',
    'password' => '',
    'dbName' => 'database_name',
    'host' => 'localhost',
    'encoding' => 'utf8'
],
```

## Model properties

Model class has to have three basic properties:
- table
- primary_key
- columns

**But you don't have to worry about them if you are following proper naming conventions.**

### table

If Model class name transfered to snake_case is equal to table name, it's configured automatically. If table name is missing in this property, you will get a error.

### primary_key

Your column name of primary key. If you don't setup primary_key, it will use first column from table.

### columns

They are automatically loaded by table name.

## Custom error handler

Standard behaviour depends on workspace. For development workspace errors are inserted into debug. For production workspace error is written into log file and website is exited with error code 500.

You can change this behaviour if you override `protected function errorHandler` from `abstract class AModel` and do what you like.

# Neo4j

Let me introduce to the world of graph databases. Leading database is [Neo4j](https://neo4j.com/) and for communication with their database is used protocol specification called [Bolt](https://github.com/neo4j-php/Bolt). Framework installs wrapper which provides basic functionality for work with this database. [Neo4j bolt Wrapper](https://github.com/stefanak-michal/neo4j-bolt-wrapper)

_Project `main.cfg.php` contains already default login and log handler setup._
