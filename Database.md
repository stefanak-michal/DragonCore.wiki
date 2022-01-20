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

Let me introduce to the world of graph databases. Leading database is [Neo4j](https://neo4j.com/) and for communication with their database is used protocol specification called [Bolt](https://github.com/neo4j-php/Bolt). In directory models is wrapper `Neo4j` which provide to you basic functionality for work with this database.

## Configuration

Depends on your Neo4j instance you can specify these values in config file:

| key | default | description |
| -- | -- | -- |
| neo4j_ip | 127.0.0.1 | IP address to connect |
| neo4j_port | 7687 | Port to connect |
| neo4j_user | null | Username for login |
| neo4j_pass | null | Password for login |
| neo4j_ssl | null | https://github.com/neo4j-php/Bolt/wiki/Connection#boltconnectionstreamsocket |

## Log handler

Class `Neo4j` has public static variable `$logHandler` where you can assign callable which is invoked every time query is executed.

### Example

```php
\models\Neo4j::$logHandler = function (string $query, array $params = [], int $executionTime = 0, array $statistics = []) {
    $st = '';
    foreach (array_filter($statistics) as $key => $value) {
        $st .= '<b>' . $key . ':</b> ' . $value . '<br>';
    }

    \core\Debug::query($query, array_slice(debug_backtrace(2), 2), [
        'params' => !empty($params) ? '<pre>' . print_r($params, true) . '</pre>' : '',
        'stats' => !empty($st) ? '<pre>' . $st . '</pre>' : '',
        'time (ms)' => $executionTime
    ]);
};
```

## Custom error handler

Class `Neo4j` has public static variable `$errorHandler` where you can assign callable which is invoked on Exception. Default behaviour on error is `trigger_error` with printing out error message.

### Example

```php
\models\Neo4j::$errorHandler = function (Exception $e) {
    file_put_contents(BASE_PATH . DS . 'tmp' . DS . 'neo4j.log', '[' . date('Y-m-d H:i:s') . '] ' . $e->getMessage() . PHP_EOL, FILE_APPEND);
    http_response_code(500);
    exit('We are sorry. Database error occured.');
};
```