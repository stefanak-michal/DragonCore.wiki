# Debug

Development workspace has automatically turned on debug system. You can turn it off with setting up `"debug" => 0` in main config file.  
Another option to disable or enable debug system is get url parameter `?debug=0` or `?debug=1`.

Core is automatic generating debug output with loaded files, timers and queries. It's stored as html in directory `project_root/tmp/debug/`. Url on this file is also available in requested url headers as ```X-Dragon-Debug```.

Call ```\core\Debug::var_dump($param);``` to write any variable to log.

Call ```\core\Debug::timer($key);``` to measure execution time of script part. Don't forget call it second time to stop timer and write result to log.