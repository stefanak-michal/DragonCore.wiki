Development workspace has automatically turned on debug system. You can turn it off with setting up `"debug" => 0` in main config file.

Core is automatic generating debug output with loaded files, timers and queries. It's stored as html in directory `<project_root>/tmp/debug/`. Url on this file is also available in requested url headers as ```X-Dragon-Debug```.

Call ```\core\Debug::var_dump($param);``` to write any variable to log. This method has global alias `dump()`.

Call ```\core\Debug::timer($key);``` to measure execution time of script part. Don't forget call it second time to stop timer and write result to log.

# Toolbar

Debug generator collects debug informations and you can get them as html which can be inserted anywhere on your site.

```php
\core\debug\Generator::onsite()
```

## Example

```php
// controller App implements IController
public function afterMethod()
{
  $content = \Core\View::gi()->render();

  // this is core timer stopped after this method,
  // but if we want this information in debug toolbar we have to stop this timer here
  \core\Debug::timer('afterMethod');

  // insert toolbar before body closing tag
  $pos = strrpos($content, '</body>');
  echo substr_replace($content, \core\debug\Generator::onsite(), $pos, 0);
}
```
